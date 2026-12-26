# Schema v23 — Implementation Readiness & Execution Plan

> **Authoritative Specification:** `docs/architecture/10-schema-v23-proposal-rev11.md` (`Dolphiny-1412/achievement-tracker-schema-proposals`, Final Rev 11)  
> **Task Scope:** Strictly Read-Only Codebase Audit & Implementation Planning — **NO code, migrations, databases, tests, dependencies, commits, or pushes were modified or executed.**  
> **Verified Live Environment (Read-Only):** Python `3.13.5`, SQLite `3.49.1`, live database schema **v22** (`001_initial.sql`–`022_game_ratings_and_notes.sql`), repository branch `main` untouched.

---

## 1. Executive Summary

Schema v23 introduces first-class **Account** (`accounts`, `account_games`) and **Device** (`devices`) identities, immutable provenance (`achievements.ownership_origin`, `sessions.origin_scope`), full-Gregorian canonical UTC millisecond timestamp enforcement, monotonic playtime coverage watermarks, save-lineage tracking with honest lower/upper uncertainty bounds, lossless multi-lineage standalone device detachment (Branch C), `impact_digest_v2` transactional revalidation, and an atomic, backup-verified, lockfile-protected migration runner on top of the existing v22 SQLite database.

A complete read-only audit of the live Achievement Tracker codebase revealed **six concrete architectural mismatches and pre-implementation blockers** that would break existing functionality or corrupt/drop user data if migration `023_accounts_and_devices.sql` were applied naively without coordinated application changes:

1. **`registry.py:merge_games()` directly violates Rev 11 triggers and breaks on v23 `game_platform_playtime`:** Line 379 executes `UPDATE achievement_events SET game_id = ? WHERE game_id = ?` (`A -> B`, rejected by `achievement_events_game_id_guard`); line 390 uses `ON CONFLICT(game_id, platform)` inside a silent `except sqlite3.OperationalError: pass` (would silently discard merged playtime!); line 439 matches achievements without `(ownership_origin, account_id, device_id)`.
2. **Every current write path for `sessions`, `achievements`, and `game_platform_playtime` will fail v23 triggers/constraints unless updated in lockstep:** `sessions.py:167` omits `origin_scope` (defaults to forbidden `'legacy_pre_v23'`), `unlocks.py:177` and `adapters/valorant.py:489` omit `ownership_origin` (defaults to forbidden `'legacy_unknown'`), and `playtime.py:250` uses `ON CONFLICT(game_id, platform)` while `playtime.py:293` treats `synced_at` as a coverage cutoff.
3. **`db.py:_apply()` uses `conn.executescript()` with no kernel lockfile, no standalone backup, no `:memory:` dry-run, and no concurrent-writer protection**, while `server.py`, `cli.py`, `_background_auto_sync_worker`, `_enrich_started`, and `connector.py` all open independent concurrent connections calling `open_database()`.
4. **`events.py:record_event()` silently ignores conflicting payloads on duplicate `idempotency_key`** (and existing test `tests/test_db.py:213` currently asserts that old behavior — conflicting with Rev 11 Section 9.2's `EventIdempotencyConflictError`).
5. **Exact legacy Windows Credential Manager key format differs from Rev 11's shorthand:** Live `credentials.py` stores `AchievementTracker:<secret_name>` (e.g., `AchievementTracker:steam_api_key`, `AchievementTracker:psn_npsso`), not `AchievementTracker:<provider>:<secret_name>` — fallback must target the real live prefix.
6. **Portable backup directory convention differs slightly between `paths.py` and Rev 11 Section 10.1:** Live `paths.py:default_backups_dir()` returns `<portable_root>/data/backups/` in portable mode, whereas Rev 11 Section 10.1 references `<portable_root>/backups/`. This needs an explicit confirmation before Phase 2.

**Bottom Line:** The specification (Final Rev 11) is technically sound and ready to guide implementation, **subject to resolving the explicit blocker decisions in Section 11 first** and executing Phases 0–9 strictly in dependency order with the mandatory SQLite 3.49.1 runtime gate (`test_achievement_events_immutability_sqlite_3491`).

---

## 2. Rev 11 Requirements Inventory

Every mandatory requirement from `10-schema-v23-proposal-rev11.md` is tracked below so none can be simplified or omitted:

| Area | Rev 11 Section(s) | Mandatory Requirements |
|---|---|---|
| **Core Model & Vault** | 1.1–1.2 | Canonical `games` identity; independent nullable `accounts` & `devices`; zero fabrication; immutable `achievements.ownership_origin IN ('account', 'standalone', 'legacy_unknown')`; 4-way Trophy Vault SQL classification (Account Vaults, Unassigned/Detached Account Records, Standalone PC Archive, Legacy Unverified Origin); `ownership_origin = 'account'` implies `achievements.device_id IS NULL`; `achievement_unlocks.device_id` records observed-on-PC provenance only. |
| **Canonical Timestamps** | 2.1, 2.3, 5.1 | Fixed-width 24-char UTC millisecond `YYYY-MM-DDTHH:MM:SS.mmmZ`; full deterministic Gregorian calendar validation (`0001..9999`, month-specific days, leap-year math, `HH` `00..23`, `mm`/`ss` `00..59`) in SQLite `CHECK`s (`accounts`, `account_games`, `devices`, `game_platform_playtime`) AND `sessions` insert/update triggers AND `timeutil.py:parse_canonical_utc_ms()`; migration normalizes parseable offset timestamps and fails closed on naive/malformed/impossible dates. |
| **Ownership Transition Guards** | 2.2, 2.3 | Complete 14-trigger DDL enforcing permitted (`X -> NULL` detach; narrow `NULL -> A`/`NULL -> D` on `achievements` only) vs. forbidden (`A -> B`, `D1 -> D2`, unauthorized `NULL -> X`, cross-origin, mutable provenance) transitions across `achievements`, `achievement_unlocks`, `sessions`, `game_runs`, `game_platform_playtime`. |
| **Account Identity & Credentials** | 3 | Biconditional `identity_state` `CHECK`; unverified bootstrap (no historical backfill); exact API-verified reconciliation (`AccountIdentityConflictError` on conflict); zero-heuristic Steam `loginusers.vdf` discovery (no PersonaName matching); namespaced OS Credential Manager keys (`AchievementTracker:acct:<ns>:<secret_name>`) with default-account legacy fallback; zero secrets in SQLite/exports/snapshots. |
| **Device Identity** | 4 | Random UUIDv4 in host-local `%LOCALAPPDATA%\AchievementTracker\local_device_id.json` (no `MachineGuid`/`COMPUTERNAME`); Portable USB auto-separates per host PC; Unknown Device mode (`device_id = NULL`, honest `origin_scope`); OS Reinstall Recovery re-binds `device_uid`. |
| **Session Provenance & Intervals** | 5.1–5.2 | Immutable `sessions.origin_scope IN ('legacy_pre_v23', 'account', 'standalone')` via column default (no backfill `UPDATE`); insert/immutability/update triggers; half-open `[start, end)` union/clipping/boundary splitting; 5-category Q1–Q5 routing (detached account sessions never enter standalone; detached standalone never enters `legacy_pre_v23`). |
| **Playtime Bounds & Uncertainty** | 6.1–6.4 | Strictly disjoint partition ($\mathcal{C}_{\text{indep}}$, $\mathcal{B}_{\text{indep}}$ with Collapse-First $H_{\text{pool}}$, $\mathcal{L}_{\text{unc}}$); master bounds $T_{\text{lower}} = T_{\text{indep\_lo}} + \max(B_{\text{lo\_sum}}, U_{\text{lo\_max}})$ and $T_{\text{upper}} = T_{\text{indep\_hi}} + B_{\text{hi\_sum}} + U_{\text{hi\_sum}}$; Branch C detached save lineage participation + Q5 overlap safety; uniform uncertainty API/UI contract across all views. |
| **Save Lineage & `auto_fresh`** | 7.1–7.3 | Authoritative genesis provenance ONLY for `'auto_fresh'`; all **13 built-in read-only save readers** (12 game-specific parsers + 1 Generic Scanner) default unmatched saves conservatively to `'uncertain'` until `'user_confirmed'`; deterministic cross-device Tier 1 matching (`|M| == 1` → `'auto_fingerprint'`, `|M| > 1` → `'uncertain'`); `lineage_seq` allocated inside `BEGIN IMMEDIATE` (bounded retry); `+1ms` supersession ordering safeguard. |
| **Coverage Watermarks** | 8.1–8.2 | Strict exact-coverage qualification contract (disqualifies `now()`, `synced_at`, cumulative APIs, cold/copied saves); monotonic delta-consumption algorithm; 3-way coverage `CHECK` + `game_platform_playtime_watermarks_monotonic` trigger; migrated v22 rows initialized with `NULL` watermarks and `'unknown'`. |
| **Event Immutability & SQLite Gate** | 9.2, 11, 12.3 | `achievement_events_immutable_fields` + `achievement_events_game_id_guard`; `record_event()` compares `(game_id, event_type, source, canonical_json(payload))` and raises `EventIdempotencyConflictError` on mismatch; mandatory SQLite 3.49.1 runtime gate `test_achievement_events_immutability_sqlite_3491` with fail-closed fallback. |
| **Lifecycle, Digest & Deletion** | 9.1, 9.3–9.4 | Archive/Disconnect as recommended default; `impact_digest_v2` deterministic typed big-endian framing covering all 10 tables (all 13 `accounts` cols, all 8 `devices` cols, comparison rows, `canonical_mode_flags`, 4 sorted collision/re-index sections); 3-outcome post-commit credential cleanup; FK-safe & unique-index-safe ordered workflows (`detach_account`, `purge_account`, `detach_standalone` with Branch C + deterministic `seq_offset`, `purge_standalone`). |
| **Migration, Backup & Splitter** | 10.1–10.3 | Standalone `conn.backup()` verified read-only in isolation (fail-closed 4-part error, no WAL/SHM deletion hacks); OS kernel exclusive lockfile; token-aware `split_sql_statements()` with independent `case_depth` vs. `trigger_block_depth`, comment-as-whitespace token recognition, all 4 quote forms, fail-closed EOF, `complete_statement()` check + disposable `:memory:` v22 dry-run; exact 12-step atomic migration sequence under `PRAGMA foreign_keys = ON`. |

---

## 3. Existing Codebase Audit (Repository-Verified Read-Only)

All facts below were verified directly against live repository files. Missing implementations are explicitly stated — nothing is invented.

### 3.1 SQLite Initialization, Connection Management & Migrations
- **Files & Responsibilities:**
  - `src/achievement_tracker/db.py`: `connect()`, `transaction()`, `schema_version()`, `discover_migrations()`, `migrate()`, `_apply()`, `open_database()`, `MigrationError`, `SchemaTooNewError`.
  - `src/achievement_tracker/migrations/001_initial.sql` through `022_game_ratings_and_notes.sql` (22 contiguous SQL files; 15 tables).
- **Current Behavior:**
  - `connect()` opens with `isolation_level=None`, `timeout=30.0`, `check_same_thread=True`, `PRAGMA foreign_keys = ON`, `PRAGMA busy_timeout = 30000`, `PRAGMA journal_mode = WAL` (file DBs).
  - `discover_migrations()` requires contiguous `001`..`N` naming (`^(\d{3})_[a-z0-9_]+\.sql$`).
  - `_apply()` wraps raw SQL in `BEGIN IMMEDIATE; <sql>; PRAGMA user_version = N; COMMIT;` and calls `conn.executescript(script)`.
  - `open_database()` unconditionally calls `migrate(conn)` on every connection open.
- **Differences From Rev 11:**
  - Uses `executescript()` instead of token-aware `split_sql_statements()` + sequential `conn.execute(stmt)`.
  - No disposable `:memory:` v22 dry-run syntax/schema check.
  - No OS kernel exclusive `.migration.lock` lockfile.
  - No pre-migration standalone verified backup, no `PRAGMA data_version` / row-count / playtime-sum staleness check inside `BEGIN IMMEDIATE`, no legacy timestamp pre-flight audit/normalization, and no post-DDL schema/trigger/FK pre-commit audit.
  - No `023_accounts_and_devices.sql` file exists yet.
- **Required Changes:** Build `split_sql_statements()`, disposable `:memory:` validator, Windows/POSIX kernel lockfile helper, and the full 12-step migration orchestrator for v22→v23 (while preserving v1–v22 fresh-DB compatibility cleanly).
- **Dependencies:** Depends on `timeutil.py` (Gregorian parser/normalizer), `backup.py` (standalone verified backup), `paths.py` (backup root resolution).
- **Regressions / Data-Loss Risks:** High — concurrent `open_database()` calls from dashboard/monitor/connector racing during migration, or silent failure of `executescript()` breaking `PRAGMA foreign_keys` or transaction boundaries.

### 3.2 Paths, Backups, Recovery & Portable/Installer Compatibility
- **Files & Responsibilities:**
  - `src/achievement_tracker/paths.py`: `app_root()`, `is_portable()`, `installed_data_dir()`, `default_data_dir()`, `default_db_path()`, `default_backups_dir()`, `default_icons_dir()`.
  - `src/achievement_tracker/backup.py`: `backup_database()`, `restore_database()`, `export_snapshot()`, `write_export_json()`, `_check_integrity()`.
  - `src/achievement_tracker/portable.py`: `build_portable_bundle()`, `import_portable_data()`, `_SAFE_CONFIG_FILES`.
  - `src/achievement_tracker/installer.py`: builds Inno/C# Setup Wizard installing code to `%LOCALAPPDATA%\Programs\AchievementTracker` while preserving user data in `%LOCALAPPDATA%\AchievementTracker`.
- **Current Behavior:**
  - `backup_database()` already uses `sqlite3.Connection.backup()` via `mode=ro` URI into sibling `.tmp-<pid>`, runs `PRAGMA integrity_check`, closes handles, and `os.replace()`s atomically.
  - `restore_database()` checks integrity + `user_version`, creates optional pre-restore safety backup, restores via online backup API, and runs `migrate(dst_conn)`.
  - `export_snapshot()` exports only `games`, `sessions`, `achievements`, `achievement_events`, `achievement_unlocks` (v1–v2 columns only).
  - `paths.py:default_backups_dir()` returns `default_data_dir() / "backups"` (`<portable_root>/data/backups` in portable mode, `%LOCALAPPDATA%\AchievementTracker\backups` in installed mode).
- **Differences From Rev 11:**
  - `backup_database()` uses `os.replace()` (which overwrites existing destination files if the same name is passed; Rev 11 requires non-overwriting UTC filenames like `pre_v23_migration_<UTC>.db` with uniqueness suffix/guard) and runs `PRAGMA integrity_check` on the writable `dst_conn` rather than reopening the finished file read-only in isolation + verifying `PRAGMA user_version`, `PRAGMA foreign_key_check`, and core table row counts/sums.
  - `backup_database()` does not produce Rev 11's 4-part user-facing fail-closed error contract (failure reason, intended path, corrective action, confirmation original DB untouched).
  - `paths.py` has no distinction between development checkout `<project_root>/backups/` vs. installed `%LOCALAPPDATA%\AchievementTracker\backups\` vs. portable `<portable_root>/backups/` (currently `<portable_root>/data/backups/`).
  - `export_snapshot()` omits all v23 tables/columns (`accounts`, `devices`, `account_games`, `game_platform_playtime`, `game_runs`, `origin_scope`, `ownership_origin`).
  - `portable.py:_SAFE_CONFIG_FILES` must NEVER copy host-local `local_device_id.json` (already excluded by whitelist, which is good — preserve that!).
- **Required Changes:** Add standalone read-only backup verifier (`verify_standalone_backup()`), non-overwriting pre-migration backup helper with 4-part error messages, deployment-root resolver, and v23-aware `export_snapshot()` (bumping `EXPORT_VERSION` or adding backward-compatible optional keys).
- **Dependencies:** Foundation for Phase 2 migration runner.
- **Regressions / Data-Loss Risks:** High — overwriting an earlier backup, verifying on a still-open connection instead of isolated read-only reopen, or accidentally copying `local_device_id.json` into a USB bundle.

### 3.3 Canonical Timestamps (`timeutil.py`)
- **Files & Responsibilities:** `src/achievement_tracker/timeutil.py`: `utc_now()`, `truncate_ms()`, `to_iso()`, `from_iso()`.
- **Current Behavior:** `to_iso()` already produces exact 24-char `YYYY-MM-DDTHH:MM:SS.mmmZ` and rejects naive datetimes. However, `from_iso()` only checks `text.endswith("Z")` and delegates to `datetime.fromisoformat(text[:-1])`, accepting missing milliseconds (`2026-01-01T00:00:00Z`), microseconds (`2026-01-01T00:00:00.123456Z`), and non-canonical widths.
- **Differences From Rev 11:** Missing `parse_canonical_utc_ms()` (strict 24-char regex + full Gregorian calendar check) and missing `normalize_legacy_timestamp_to_utc_ms()` (for migration Step 4/7 normalization of parseable offset timestamps vs. fail-closed rejection of naive/malformed timestamps).
- **Required Changes:** Add strict `parse_canonical_utc_ms()`, `is_canonical_utc_ms()`, and `normalize_to_canonical_utc_ms()` (while auditing all callers of `from_iso()` so external API inputs normalize cleanly before DB write).
- **Dependencies:** Zero upstream dependencies; must land in Phase 1 before migration and all writers.
- **Regressions / Data-Loss Risks:** Medium — existing `tests/test_db.py` inserts `'x'` into non-session v22 tables; strict `from_iso()` on legacy external JSON (e.g. `friend_profiles`, `settings.json`) must normalize external inputs rather than crashing readers.

### 3.4 Account & External Identity Handling + Credentials
- **Files & Responsibilities:**
  - **Missing:** No `accounts.py` module or SQLite `accounts` / `account_games` tables exist yet!
  - `src/achievement_tracker/credentials.py`: `WindowsCredentialStore`, `MemoryCredentialStore`, `resolve_secret()`, `KNOWN_SECRETS`, `TARGET_PREFIX = "AchievementTracker:"`.
  - `src/achievement_tracker/server.py` (lines 375–460, 2439, 3802, 4039, 4398): `_ACCOUNT_PROFILES_FILE = "account_profiles.json"`, `_load_account_profiles()`, `_save_account_profile()`, `_read_local_steam_persona()`, `_resolve_account_label()`.
  - `src/achievement_tracker/discovery.py` (line 936): `find_local_steam_id()` (returns single `MostRecent` SteamID64 from `loginusers.vdf`).
  - `src/achievement_tracker/steam_local.py`: `_detect_account_id()`, `_resolve_user_bin()`, `read_local_steam_achievements()`.
  - `src/achievement_tracker/adapters/` (`steam.py`, `psn.py`, `xbox.py`, `retroachievements.py`, `hoyolab.py`, `valorant.py`), `gog_local.py`, `settings.py` (`ra_username`).
- **Current Behavior:**
  - Single implicit account per platform; credentials stored globally as `AchievementTracker:<secret_name>` (e.g. `AchievementTracker:steam_api_key`, `AchievementTracker:psn_npsso`).
  - Account display labels stored loosely in `<data_dir>/account_profiles.json` (`{"steam": "...", "psn": "..."}`).
  - `discovery.py:find_local_steam_id()` returns only one SteamID64; `server.py:_read_local_steam_persona()` reads `PersonaName` from `loginusers.vdf`.
- **Differences From Rev 11:**
  - No first-class `accounts` / `account_games` CRUD, no `identity_state` (`unverified` / `local_detected` / `verified`), no `AccountIdentityConflictError`, no multi-account Steam `loginusers.vdf` enumeration, no zero-heuristic Steam linking, no `AchievementTracker:acct:<credential_namespace>:<secret_name>` credential namespacing, no archive/disconnect/detach/purge workflows, and no `impact_digest_v2`.
- **Required Changes:** Create `src/achievement_tracker/accounts.py` (account CRUD, unverified bootstrap, exact API reconciliation, zero-heuristic Steam offline discovery, archive/disconnect, `detach_account`, `purge_account`), extend `credentials.py` with namespaced keys + legacy `AchievementTracker:<secret_name>` default-account fallback + 3-outcome post-commit cleanup, and pass explicit `account_id` through all adapters (`steam.py`, `psn.py`, `xbox.py`, `retroachievements.py`, `hoyolab.py`, `valorant.py`, `gog_local.py`).
- **Dependencies:** Depends on Phase 2 (Schema v23 DDL) and Phase 1 (`timeutil.py`).
- **Regressions / Data-Loss Risks:** Critical — accidentally auto-linking by `PersonaName`, fabricating `account_id` onto v22 rows, breaking legacy `AchievementTracker:steam_api_key` lookup for upgraded users, or failing credential cleanup and misreporting DB rollback.

### 3.5 Device Registration & Ownership
- **Files & Responsibilities:**
  - **Missing:** No `devices.py` module, no `local_device_id.json` persistence, and no `devices` SQLite table exist yet!
  - Existing `games.devices` column (`011_game_devices.sql`) is a user-facing platform/console tag list (e.g. `["PS5", "PC"]`), NOT first-class `devices` identity.
- **Current Behavior:** Local PC sessions, unlocks, runs, and saves have no `device_id`.
- **Differences From Rev 11:** Missing host-local `%LOCALAPPDATA%\AchievementTracker\local_device_id.json` UUIDv4 generation/load, Unknown Device mode fallback (`device_id = NULL` when unwritable), OS Reinstall Recovery (`Link to Existing PC`), device archiving, and `detach_standalone` / `purge_standalone` FK-safe & unique-index-safe deletion workflows.
- **Required Changes:** Create `src/achievement_tracker/devices.py` implementing host-local `local_device_id.json` management (explicitly outside `<portable_root>/data/` so Portable USB separates PCs automatically!), Unknown Device mode state, `devices` CRUD, archive, OS Reinstall link, and complete `detach_standalone` / `purge_standalone` ordered transactions.
- **Dependencies:** Depends on Phase 2 (Schema v23 DDL), Phase 1 (`timeutil.py`), and `impact_digest_v2` module.
- **Regressions / Data-Loss Risks:** High — storing `local_device_id.json` inside portable `data/` would collapse two PCs into one device; omitting `seq_offset` in `detach_standalone` would fail `UNIQUE` indexes or lose save lineages.

### 3.6 Session Recording & Playtime Calculations
- **Files & Responsibilities:**
  - `src/achievement_tracker/sessions.py`: `SessionTracker` (`recover()`, `poll()`), `playtime_seconds()`.
  - `src/achievement_tracker/playtime.py`: `local_seconds_after()`, `combine_game_playtime()`, `set_game_platform_playtime()`, `upsert_monotonic_platform_playtime()`, `load_all_platform_playtime_with_synced()`, `sync_psn_playtime()`, `sync_steam_playtime()`, `sync_save_playtime()`.
  - `src/achievement_tracker/server.py` (line 838+) & `src/achievement_tracker/friends.py` (line 97+): consume `combine_game_playtime()` and `load_all_platform_playtime_with_synced()`.
- **Current Behavior:**
  - `sessions.py:167` inserts `(game_id, started_at, last_seen_at, pid, process_create_time)` with no `origin_scope`, `account_id`, or `device_id`.
  - `playtime.py:250` uses `ON CONFLICT(game_id, platform)` (will crash on v23!).
  - `playtime.py:293` computes `effective_old = old_sec + local_seconds_after(sess_rows, old_synced)` — using `synced_at` as a coverage cutoff and summing raw sessions without half-open interval union!
  - `combine_game_playtime()` returns a single scalar `(total, breakdown)` with no `[T_lower, T_upper]` uncertainty range, no Collapse-First pool, no Q1–Q5 provenance partitioning, and no save-lineage awareness.
- **Differences From Rev 11:** Complete divergence on session provenance, watermark separation (`synced_at` vs. `counter_covered_until` vs. `exact_covered_until` + `coverage_mode`), interval union `[start, end)`, and master bounds `[T_lower, T_upper]`.
- **Required Changes:**
  - Update `SessionTracker` to accept current `device_id` (nullable in Unknown Device mode) and active `account_id` resolver, setting explicit `origin_scope = 'account'` or `'standalone'` on every insert.
  - Refactor `playtime.py`: implement half-open interval algebra (`merge_intervals`, `clip_after`, `clip_window`), strict exact-coverage qualification contract, monotonic delta-consumption watermark updater (replacing `ON CONFLICT(game_id, platform)` with identity-scoped lookup/upsert inside `BEGIN IMMEDIATE`), Q1–Q5 session partitioning, Branch A/B/C save-lineage aggregation, Collapse-First $H_{\text{pool}}$, and the Rev 11 master bounds formula returning `{playtime_seconds, playtime_lower_bound_seconds, playtime_upper_bound_seconds, playtime_uncertain, uncertain_game_count}`.
- **Dependencies:** Depends on Phase 2 (Schema v23 DDL), Phase 3 (`accounts.py` & `devices.py`), and Phase 5 (save-lineage metadata).
- **Regressions / Data-Loss Risks:** Critical — double-counting legacy sessions + imported playtime, losing playtime on `ON CONFLICT` mismatch, regressing coverage watermarks, or breaking existing `server.py`/`friends.py` callers expecting scalar playtime.

### 3.7 Save Scanning, Watchers & Lineage Detection
- **Files & Responsibilities:**
  - `src/achievement_tracker/game_saves.py`: 11 game-specific parsers (Stardew Valley, Vampire Survivors, Cuphead, Celeste, Minecraft Java, Balatro, Undertale, Subnautica, Risk of Rain 2, Slay the Spire, Brotato) + 1 Generic Unencrypted Save-Flag Scanner (`parse_generic_unencrypted_save_files`, `sync_generic_unencrypted_game_saves`).
  - `src/achievement_tracker/elden_ring_save.py`: 12th game-specific parser (`sync_elden_ring_saves`, `.sl2`/`.co2`). Total verified: **13 built-in read-only save readers**.
  - `src/achievement_tracker/watchers.py`: `LiveWatcherManager`, file/folder watchers calling `sync_known_game_saves()`, `sync_elden_ring_saves()`, `record_imported_achievements()`, `record_active_run_unlocks_by_keys()`.
  - `src/achievement_tracker/connector.py` & `verification.py`: loopback TCP connector (`ping`, `custom_event`, `achievement_unlock`; no `save_created` event yet).
- **Current Behavior:**
  - `game_saves.py:152` and `elden_ring_save.py:710` call `upsert_monotonic_platform_playtime(conn, gid, "save", secs)` with no `device_id`, no `lineage_id`, no `lineage_confidence`, no `save_fingerprint`, no `first_observed_seconds`, no `lineage_seq`, and no supersession handling.
  - None of the 13 built-in read-only save readers extract an authoritative immutable creation-genesis timestamp.
- **Differences From Rev 11:** No save-lineage module exists yet; no Tier 1 structural fingerprint extraction (Stardew `<uniqueIDForThisGame>`, RoR2 profile UUID, Minecraft `level.dat` seed+name+UUID); no cross-device `|M| == 1` vs. `|M| > 1` matching; no `BEGIN IMMEDIATE` `lineage_seq` allocation with `+1ms` supersession; no conservative `'uncertain'` default / `'user_confirmed'` resolution workflow.
- **Required Changes:** Create `src/achievement_tracker/save_lineage.py` (Tier 1 fingerprint extractors for Stardew/RoR2/Minecraft only, cross-device matching, `BEGIN IMMEDIATE` `lineage_seq` allocation with bounded retry `max_retries = 3`, `+1ms` supersession, conservative `'uncertain'` default for all 13 built-in readers, `'user_confirmed'` same-lineage/separate-playthrough actions) and wire `game_saves.py`, `elden_ring_save.py`, `playtime.py:sync_save_playtime()`, and `watchers.py` through it.
- **Dependencies:** Depends on Phase 2 (Schema v23 DDL), Phase 3 (`devices.py`), and Phase 4 (playtime watermarks).
- **Regressions / Data-Loss Risks:** High — silently merging distinct lineages on `|M| > 1` fingerprint match, misclassifying copied saves as `'auto_fresh'`, or racing two concurrent save scans on `lineage_seq`.

### 3.8 Achievement Ownership, Unlock Events, Deduplication, Replay Runs & Game Merge
- **Files & Responsibilities:**
  - `src/achievement_tracker/events.py`: `record_event()`.
  - `src/achievement_tracker/unlocks.py`: `_ensure_achievement()`, `record_connector_event()`, `record_manual_achievement()`, `record_imported_achievements()`, `sync_derived_platinums()`, `record_rule_matches()`, `manual_toggle_achievement_unlock()`.
  - `src/achievement_tracker/adapters/valorant.py`: direct `INSERT INTO achievements` (line 489) and `INSERT INTO achievement_unlocks` (line 647).
  - `src/achievement_tracker/dedup.py`: `deduplicate_catalog_rows()`, `load_deduplicated_achievements()`.
  - `src/achievement_tracker/runs.py`: `start_game_run()`, `list_game_runs()`, `toggle_run_unlock()`, `record_active_run_unlocks_by_keys()`.
  - `src/achievement_tracker/registry.py`: `merge_games()` (lines 350–575).
- **Current Behavior:**
  - `events.py:record_event()` returns `(existing_id, False)` on conflict without checking `(game_id, event_type, source, canonical_json(payload))`.
  - `unlocks.py:_ensure_achievement()` queries `(game_id, source, key)` and inserts without `ownership_origin`, `account_id`, or `device_id`.
  - `adapters/valorant.py:489` bypasses `_ensure_achievement()` with raw SQL `INSERT INTO achievements`.
  - `dedup.py` merges `platform_import` across platforms per `game_id` with no `account_id` / `ownership_origin` scoping.
  - `runs.py` inserts `game_runs` without `account_id` / `device_id`.
  - `registry.py:merge_games()` updates `achievement_events.game_id` (`source_id -> target_id`), runs `ON CONFLICT(game_id, platform)` inside `except sqlite3.OperationalError: pass`, and deduplicates `achievements` on `(game_id, source, key)` only!
- **Differences From Rev 11:** All 6 files diverge directly from Rev 11 triggers and provenance invariants.
- **Required Changes:**
  - `events.py`: add `EventIdempotencyConflictError` and payload/field equality check on `idempotency_key` conflict.
  - `unlocks.py` & `adapters/valorant.py`: route ALL achievement writes through `_ensure_achievement(..., ownership_origin=..., account_id=..., device_id=...)` matching `achievements_identity`, stamp `achievement_unlocks.device_id` where known, and scope `sync_derived_platinums()` per vault/account context.
  - `dedup.py`: preserve Global Vault cross-platform deduplication (retaining account/device provenance metadata) AND add account-scoped / vault-bucket-scoped queries (`account_id = :A`, Unassigned/Detached `ownership_origin = 'account'`, Standalone `ownership_origin = 'standalone'`, Legacy `ownership_origin = 'legacy_unknown'`).
  - `runs.py`: stamp `account_id` / `device_id` on new runs and scope `record_active_run_unlocks_by_keys()`.
  - `registry.py:merge_games()`: fix `achievement_events` handling (see Blocker #1 in Section 11!), fix `game_platform_playtime` merge without `ON CONFLICT(game_id, platform)`, and match `achievements` strictly by full `(source, ownership_origin, account_id, device_id, key)`.
- **Dependencies:** Depends on Phase 2 (Schema v23 DDL) and Phase 3 (`accounts.py`, `devices.py`).
- **Regressions / Data-Loss Risks:** Critical — `merge_games()` crashing or silently dropping playtime; `valorant.py` crashing on `achievements_ownership_origin_insert`; `dedup.py` mixing two Steam accounts' unlocks into one Account Vault.

### 3.9 Background Monitoring, Server & Concurrent Database Access
- **Files & Responsibilities:**
  - `src/achievement_tracker/cli.py`: `run_monitor()`, `_background_auto_sync_worker()`, `_enrich_started()` background threads — each opens its own `open_database(db_path)` connection!
  - `src/achievement_tracker/server.py`: `DashboardServer(ThreadingHTTPServer)` — opens `open_database(self.server.db_path)` on HTTP worker threads (line 2776), plus read-only `PRAGMA query_only = ON` connections.
  - `src/achievement_tracker/connector.py`: `ConnectorServer(ThreadingTCPServer)` — opens `open_database(self.server.db_path)` per incoming message (line 138).
  - `src/achievement_tracker/tray.py`: system tray process launching server/monitor.
- **Current Behavior:** Up to 5+ concurrent threads/processes can invoke `open_database(db_path)` simultaneously at startup or during runtime.
- **Differences From Rev 11:** No startup single-writer migration barrier / `.migration.lock` coordination; if `server.py` and `cli.py` monitor start concurrently against a v22 DB, both currently race into `migrate()` simultaneously!
- **Required Changes:**
  - `open_database()` checks `schema_version(conn)` fast-path first; only acquires `.migration.lock` when `current < latest` (and re-checks `schema_version(conn)` after acquiring the lock so a waiting thread sees v23 already committed and proceeds cleanly without double-migrating!).
  - Surface clear fail-closed `MigrationError` / `MigrationConcurrencyError` diagnostics in CLI, Tray, and Server startup instead of silently looping reconnects.
- **Dependencies:** Depends on Phase 2 (kernel lockfile + atomic migration runner).
- **Regressions / Data-Loss Risks:** High — race condition between server thread, monitor thread, and tray startup during v22→v23 upgrade.

### 3.10 Existing Tests & Test Fixtures
- **Files & Responsibilities:** `tests/conftest.py` (`FakeClock`, `db_path`, `conn` via `open_database`) and 33 test files (349 tests verified prior to design phase), including `tests/test_db.py`, `tests/test_backup_portable.py`, `tests/test_sessions.py`, `tests/test_settings_playtime_progress.py`, `tests/test_steam_local.py`, `tests/test_dedup.py`, `tests/test_registry.py`, `tests/test_connector.py`, `tests/test_server.py`, `tests/test_valorant.py`, `tests/test_xbox_hoyolab_saves_reviews.py`.
- **Current Behavior & Expected v23 Impact:**
  - `tests/test_db.py:24` asserts `latest == 22` and `test_migrate_is_idempotent` asserts `== 22` → must update to `23` while adding v1–v22→v23 upgrade tests.
  - `tests/test_db.py:146, 155, 164` insert raw `sessions` without `origin_scope` → will fail `sessions_origin_scope_insert` unless updated to pass `'standalone'` (or moved to v22 upgrade fixture).
  - `tests/test_db.py:173, 181, 189, 200` insert raw `achievements` without `ownership_origin` → will fail `achievements_ownership_origin_insert` unless updated to pass `'standalone'`.
  - `tests/test_db.py:213` (`test_record_event_deduplicates_by_idempotency_key`) sends `payload={"n": 2}` with the same `idempotency_key` and expects `(first[0], False)` → conflicts with Rev 11 Section 9.2 (`EventIdempotencyConflictError` on payload mismatch)!

---

## 4. Rev 11 vs. Current Implementation Gap Analysis

| Subsystem | Current v22 State (Verified) | Rev 11 Target State | Gap Severity |
|---|---|---|---|
| **SQL Migration Runner (`db.py`)** | `conn.executescript()`, no lockfile, no backup, no dry-run, no pre/post audits | Token-aware `split_sql_statements()` (`case_depth` vs `trigger_block_depth`), `:memory:` v22 dry-run, kernel `.migration.lock`, standalone verified backup, 12-step atomic `BEGIN IMMEDIATE` | **Critical** |
| **Database Schema (`001`–`022`)** | 15 tables, `user_version = 22`, `game_platform_playtime` PK `(game_id, platform)` | 18 tables (`+accounts`, `+account_games`, `+devices`), rebuilt `game_platform_playtime` (Branch A/B/C), 14 triggers, Gregorian timestamp `CHECK`s, `user_version = 23` | **Critical** |
| **Game Merge (`registry.py`)** | `UPDATE achievement_events SET game_id = ?`, `ON CONFLICT(game_id, platform)` inside swallowed `except`, `(source, key)` dedup | Compatible with `achievement_events_game_id_guard`, identity-safe playtime merge, `(source, ownership_origin, account_id, device_id, key)` dedup | **Critical** |
| **Session & Achievement Writers** | `sessions.py`, `unlocks.py`, `valorant.py` omit `origin_scope`, `ownership_origin`, `account_id`, `device_id` | Explicit provenance + account/device stamping on every post-v23 insert; zero raw bypassing inserts | **Critical** |
| **Playtime Engine (`playtime.py`)** | Scalar `combine_game_playtime()`, `synced_at` used as cutoff, `ON CONFLICT(game_id, platform)` | Half-open `[start, end)` algebra, Q1–Q5 partitioning, 3-mode monotonic watermarks, Collapse-First $H_{\text{pool}}$, master `[T_lower, T_upper]` bounds | **Critical** |
| **Event Ingestion (`events.py`)** | Silent ignore on `idempotency_key` conflict regardless of payload | Field/canonical-JSON comparison; `EventIdempotencyConflictError` on mismatch; DB immutability triggers + SQLite 3.49.1 runtime gate | **High** |
| **Account & Device Lifecycle** | Flat `account_profiles.json`, global `AchievementTracker:<secret_name>`, no `devices` | `accounts.py`, `devices.py` (`local_device_id.json`), namespaced credentials + legacy fallback, `impact_digest_v2`, FK-safe & unique-index-safe ordered deletion workflows | **High** |
| **Save Lineage (`game_saves.py` etc.)** | 13 read-only save readers calling scalar `upsert_monotonic_platform_playtime(..., "save")` | `save_lineage.py` with Tier 1 fingerprints (Stardew/RoR2/Minecraft), conservative `'uncertain'` for all 13 readers, `BEGIN IMMEDIATE` `lineage_seq`, `+1ms` supersession, Branch C detachment | **High** |
| **Timestamps (`timeutil.py`)** | `to_iso()` exact 24-char; `from_iso()` accepts loose `Z` formats | Strict `parse_canonical_utc_ms()` + deterministic legacy offset normalizer + fail-closed naive/impossible calendar rejection | **Medium** |
| **Vault Dedup, Runs, Export, Friends** | Global-only dedup, unscoped `game_runs`, v1–v2 `export_snapshot()`, scalar `friends.py` | 4-bucket Vault queries, account-scoped dedup, scoped `game_runs`, v23-aware `export_snapshot()`, uncertainty-safe `friends.py` & `server.py` payloads | **Medium** |

---

## 5. Dependency-Ordered Implementation Phases

Every phase below is strictly ordered so no schema trigger or constraint breaks an unupdated caller, and no user data is ever migrated without backup, lockfile, dry-run, and runtime-gate protection in place first.

### Phase 0 — Pre-Implementation Blocker Resolution & Frozen Baseline Check
- **Objective:** Obtain explicit human sign-off on the 4 unresolved codebase-vs-spec decisions in Section 11 (especially `registry.py:merge_games()` vs. `achievement_events_game_id_guard`, portable backup path, legacy credential fallback naming, and `test_record_event_deduplicates_by_idempotency_key`).
- **Expected Files Changed:** None (decision sign-off only; optional Rev 11 addendum if any decision adjusts spec wording).
- **Database Implications:** None (`user_version` stays `22`).
- **Acceptance Criteria:** Written approval of all Section 11 blocker decisions and explicit authorization to begin Phase 1.

### Phase 1 — Pure Foundation Utilities (Zero Schema Change; 100% Backward Compatible With v22)
- **Objective:** Implement and exhaustively unit-test the pure, standalone building blocks required by the migration runner before `023_accounts_and_devices.sql` is even created.
- **Exact Files Expected to Change:**
  - `src/achievement_tracker/timeutil.py` (add `is_canonical_utc_ms()`, `parse_canonical_utc_ms()`, `normalize_legacy_timestamp_to_utc_ms()`).
  - `src/achievement_tracker/sql_splitter.py` *(new module)*: `split_sql_statements(sql_text) -> list[str]` (Rev 11 Section 10.2 state machine with independent `case_depth` vs. `trigger_block_depth` and comment-as-whitespace token recognition).
  - `src/achievement_tracker/backup.py` (add `verify_standalone_backup()`, non-overwriting `create_verified_migration_backup()` with 4-part error contract).
  - `src/achievement_tracker/paths.py` (add `migration_backups_dir()` distinguishing dev checkout, portable root, and installed `%LOCALAPPDATA%\AchievementTracker\`, never returning read-only executable install dir; add `local_device_id_path()`).
  - `src/achievement_tracker/migration_lock.py` *(new module)*: OS kernel exclusive lockfile (`msvcrt`/Win32 `CreateFileW` share-mode `0` on Windows, `fcntl.flock` on POSIX) automatically released on process exit/crash.
- **Database Implications:** Zero schema changes (`user_version = 22`).
- **Dependencies:** Phase 0.
- **Unit / Integration / Migration Tests:**
  - Unit tests for `parse_canonical_utc_ms()` (all Gregorian leap/non-leap/boundary/malformed cases) and `normalize_legacy_timestamp_to_utc_ms()`.
  - Unit tests for `split_sql_statements()` covering all 4 quote forms, `--` and `/* ... */` comments (including comments *between* `CREATE`, `TRIGGER`, and `BEGIN`), nested `CASE ... END`, multiple statements per line, fail-closed unterminated constructs, and `sqlite3.complete_statement()`.
  - Integration tests for standalone backup read-only verification, read-only directory fail-closed 4-part errors, non-overwriting UTC filenames, and multi-process kernel lockfile contention + crash release.
- **Failure Conditions:** Any false split on nested `CASE END`, any silent fallback to a different backup directory, or any unverified backup accepted.
- **Rollback Requirements:** Pure additive modules; reversible via git revert with zero DB impact.
- **Acceptance Criteria:** All existing 349 tests + all new Phase 1 unit/integration tests pass with zero changes to live v22 DB.

### Phase 2 — Atomic Migration Engine, `023_accounts_and_devices.sql` & Mandatory SQLite 3.49.1 Runtime Gate
- **Objective:** Author `migrations/023_accounts_and_devices.sql` verbatim from Rev 11 Section 2.3, upgrade `db.py` to execute the exact 12-step atomic migration sequence, and execute the mandatory SQLite 3.49.1 runtime verification gate (`test_achievement_events_immutability_sqlite_3491`) and `test_split_sql_statements_rev10_triggers_and_case_nesting` against disposable `:memory:` and temporary test databases **only** (never touching the real user DB yet).
- **Exact Files Expected to Change:**
  - `src/achievement_tracker/migrations/023_accounts_and_devices.sql` *(new file — exact Rev 11 Section 2.3 DDL, 14 triggers)*.
  - `src/achievement_tracker/db.py` (replace `executescript()` for v23+ with `split_sql_statements()`, disposable `:memory:` v22 dry-run, `.migration.lock`, pre-flight health & timestamp audit, standalone backup + `data_version`/snapshot staleness check, sequential `conn.execute(stmt)` inside `BEGIN IMMEDIATE`, pre-commit row-count/sum/schema/14-trigger audit, `PRAGMA user_version = 23`, post-commit verification, and safe rollback restoring `PRAGMA foreign_keys = 1`).
- **Database Implications:** Introduces Schema v23 in migration pipeline (tested strictly on disposable test DBs in this phase; all write paths updated in Phases 3–7 before releasing or migrating any user DB).
- **Dependencies:** Phase 1.
- **Unit / Integration / Migration Tests:**
  - **Mandatory Runtime Gate:** `test_achievement_events_immutability_sqlite_3491` (Cases 6.1–6.5 on real SQLite 3.49.1!). **HARD STOP if Case 6.1 aborts** — must implement the Section 9.2 fail-closed fallback before proceeding!
  - `test_split_sql_statements_rev10_triggers_and_case_nesting` against actual `023_accounts_and_devices.sql`.
  - Direct-SQL tests for all Gregorian `CHECK`s and `sessions` triggers (`test_canonical_utc_timestamp_gregorian_enforcement`), all 5 ownership transition guards (`test_ownership_transition_guards`), biconditional `identity_state`, 3-way coverage watermark `CHECK` + monotonic trigger, and Branch A/B/C save `CHECK`s.
  - Full v1–v22→v23 migration tests: row-count preservation, `game_platform_playtime` `SUM` & sorted tuple equality, legacy session `origin_scope = 'legacy_pre_v23'`, conservative `ownership_origin` backfill (`'account'`, `'standalone'`, `'legacy_unknown'`), migrated `unknown` `NULL` watermarks, parseable offset normalization, fail-closed naive/malformed timestamp abort, concurrent writer `MigrationConcurrencyError`, mid-migration rollback to exact v22, and backup restoration drill.
- **Failure Conditions:** Failure of `test_achievement_events_immutability_sqlite_3491` Case 6.1, any `PRAGMA foreign_key_check` error, any mismatch in row counts or playtime sums, or any trigger count != 14.
- **Rollback Requirements:** Migration automatically rolls back to exact v22 inside `BEGIN IMMEDIATE`; verified pre-migration backup allows full file-level restore.
- **Acceptance Criteria:** All Phase 2 direct-SQL and disposable migration tests pass on SQLite 3.49.1, including Case 6.1–6.5 of `test_achievement_events_immutability_sqlite_3491`.

### Phase 3 — First-Class Accounts, Devices, Namespaced Credentials & Event Immutability
- **Objective:** Implement core `accounts`, `devices`, namespaced `credentials`, and strict `events.py` idempotency verification.
- **Exact Files Expected to Change:**
  - `src/achievement_tracker/accounts.py` *(new module)*: account CRUD, unverified bootstrap from legacy creds/`account_profiles.json` (zero historical backfill), exact API reconciliation (`AccountIdentityConflictError`), zero-heuristic Steam `loginusers.vdf` multi-account discovery, archive/disconnect.
  - `src/achievement_tracker/devices.py` *(new module)*: host-local `%LOCALAPPDATA%\AchievementTracker\local_device_id.json` UUIDv4 management, Unknown Device mode (`device_id = NULL`), OS Reinstall Recovery (`Link to Existing PC`), device CRUD & archive.
  - `src/achievement_tracker/credentials.py`: add `AchievementTracker:acct:<credential_namespace>:<secret_name>` resolution with read-fallback to live legacy `AchievementTracker:<secret_name>` for the default migrated account, plus 3-outcome post-commit cleanup + idempotent retry helper.
  - `src/achievement_tracker/events.py`: add `EventIdempotencyConflictError`; compare `(game_id, event_type, source, canonical_json(payload))` on `idempotency_key` conflict.
  - `src/achievement_tracker/discovery.py`: add `list_local_steam_accounts()` (all `loginusers.vdf` entries with `SteamID64`, `PersonaName`, `MostRecent`) while keeping `find_local_steam_id()` backward compatible.
- **Database Implications:** Populates `accounts`, `account_games`, and `devices`; enforces event immutability at both Python and SQLite layers.
- **Dependencies:** Phase 2.
- **Unit / Integration Tests:** Unverified bootstrap, API verification conflict (`AccountIdentityConflictError`), zero-heuristic Steam linking (no PersonaName matching), credential namespace isolation + legacy fallback + 3-outcome cleanup, Portable USB multi-PC distinct `device_id`s, Unknown Device mode, OS Reinstall re-bind, and `EventIdempotencyConflictError` vs. identical-payload retry.
- **Failure Conditions:** Any automatic PersonaName linking, any legacy historical row backfilled onto a bootstrapped account, or any secret leaked into SQLite/logs/exports.
- **Rollback Requirements:** `accounts` / `devices` writes run inside `transaction(conn)`; OS credential cleanup runs strictly post-`COMMIT` under the 3-outcome contract.
- **Acceptance Criteria:** All Phase 3 tests pass; existing `test_db.py:test_record_event_deduplicates_by_idempotency_key` cleanly updated to cover both identical retry and mismatch error.

### Phase 4 — Core Write-Path Provenance Alignment (`sessions`, `unlocks`, `valorant`, `runs`, `registry`)
- **Objective:** Update every existing writer of `sessions`, `achievements`, `achievement_unlocks`, `game_runs`, and `merge_games()` so 100% of post-v23 writes comply with v23 triggers and provenance invariants.
- **Exact Files Expected to Change:**
  - `src/achievement_tracker/sessions.py`: stamp explicit `origin_scope` (`'account'` or `'standalone'`), `account_id`, and `device_id` (nullable in Unknown Device mode) on every `INSERT INTO sessions`; validate canonical UTC ms timestamps.
  - `src/achievement_tracker/unlocks.py`: update `_ensure_achievement()`, `record_connector_event()`, `record_manual_achievement()`, `record_imported_achievements()`, `record_rule_matches()`, `manual_toggle_achievement_unlock()`, and `sync_derived_platinums()` to require explicit `ownership_origin`, `account_id`, `device_id` (for standalone) and stamp `achievement_unlocks.device_id` where known.
  - `src/achievement_tracker/adapters/valorant.py`: replace raw `INSERT INTO achievements` (line 489) and `INSERT INTO achievement_unlocks` (line 647) with `_ensure_achievement()` / account-scoped helpers (`ownership_origin = 'account'`, `account_id = :A`, `device_id = NULL`).
  - `src/achievement_tracker/adapters/{steam,psn,xbox,retroachievements,hoyolab}.py`, `gog_local.py`, `shadps4.py`, `rpcs3.py`, `steam_local.py`: pass explicit `account_id` + `ownership_origin = 'account'` (online platforms/RA) or `ownership_origin = 'standalone'` + `device_id` (shadPS4/RPCS3/local saves), and populate `account_games`.
  - `src/achievement_tracker/runs.py`: stamp `account_id`/`device_id` on `start_game_run()` and scope `record_active_run_unlocks_by_keys()`.
  - `src/achievement_tracker/registry.py`: refactor `merge_games()` per Phase 0 resolution — stop mutating `achievement_events.game_id`, fix `game_platform_playtime` merge without `ON CONFLICT(game_id, platform)` (no silent `except OperationalError: pass`!), and key achievement dedup by `(source, ownership_origin, account_id, device_id, key)`.
- **Database Implications:** Every live write path now satisfies all 14 v23 triggers without errors.
- **Dependencies:** Phase 2 & Phase 3.
- **Unit / Integration Tests:** Full existing test suites (`test_sessions.py`, `test_rules.py`, `test_connector.py`, `test_adapters.py`, `test_steam_local.py`, `test_psn_and_icons.py`, `test_valorant.py`, `test_registry.py`, `test_shadps4_and_watchers.py`) passing on Schema v23 + new provenance/multi-account/merge tests.
- **Failure Conditions:** Any `IntegrityError` from v23 insert/update triggers during normal gameplay, syncing, or merging; any cross-account merge inside `merge_games()`.
- **Rollback Requirements:** Every operation uses `transaction(conn)` for atomic rollback.
- **Acceptance Criteria:** Zero v23 trigger violations across all adapters, watchers, connectors, session polls, replay runs, and game merges.

### Phase 5 — Save Lineage Engine & Conservative 13-Reader Integration
- **Objective:** Implement `save_lineage.py` and wire all 13 built-in read-only save readers + `watchers.py` into Rev 11's save-lineage, Tier 1 fingerprint, and supersession model.
- **Exact Files Expected to Change:**
  - `src/achievement_tracker/save_lineage.py` *(new module)*: Tier 1 fingerprint extractors (Stardew Valley `<uniqueIDForThisGame>` + `<farmName>`, Risk of Rain 2 profile UUID, Minecraft Java `level.dat` seed + `LevelName` + `player_uuid`; all other 10 readers emit `save_fingerprint = NULL`), deterministic cross-device matching (`|M| == 1` → `'auto_fingerprint'`, `|M| > 1` → `'uncertain'`), conservative `'uncertain'` default for all 13 built-in read-only save readers, authoritative `'auto_fresh'` gate (connector `save_created` genesis event only), `BEGIN IMMEDIATE` `lineage_seq` allocation with bounded retry (`max_retries = 3`), `+1ms` supersession ordering, and `'user_confirmed'` same-lineage / separate-playthrough actions.
  - `src/achievement_tracker/game_saves.py`, `src/achievement_tracker/elden_ring_save.py`, `src/achievement_tracker/watchers.py`: pass `device_id` and Tier 1 fingerprint (when supported) into `save_lineage.py` instead of calling legacy `upsert_monotonic_platform_playtime(..., "save")`.
- **Database Implications:** Populates Branch B (`device_id IS NOT NULL`) and Branch A (Unknown Device mode) `platform = 'save'` rows obeying all 3 unique indexes.
- **Dependencies:** Phase 2, Phase 3, Phase 4.
- **Unit / Integration Tests:** `test_conservative_auto_fresh_all_13_readers`, `test_tier1_cross_device_fingerprint_matching` (`|M| == 1`, `|M| > 1`, superseded-only `L`), `test_save_fingerprint_collisions` (Tier 2 `NULL`), `test_concurrent_save_scan_sequence_allocation`, `test_session_crossing_supersession_boundary`, `test_superseded_timestamp_ordering` (`+1ms` total duration invariance).
- **Failure Conditions:** Any copied/imported save misclassified as `'auto_fresh'`, any silent lineage merge on `|M| > 1`, or any `UNIQUE` failure under concurrent save scans.
- **Rollback Requirements:** Per-scan `BEGIN IMMEDIATE` transactions with bounded retry; failed scans leave existing active save row untouched.
- **Acceptance Criteria:** All 13 save readers pass conservative lineage and concurrency tests.

### Phase 6 — Playtime Reconciliation Engine & Monotonic Coverage Watermarks
- **Objective:** Replace scalar v22 playtime calculations with Rev 11's exact half-open interval algebra, 3-mode monotonic coverage watermarks, Q1–Q5 session routing, Collapse-First $H_{\text{pool}}$, Branch C detached save participation, and master bounds $[T_{\text{lower}}, T_{\text{upper}}]$.
- **Exact Files Expected to Change:**
  - `src/achievement_tracker/playtime.py`: implement half-open interval union/clipping (`[start, end)`), strict `source_exact_cutoff` qualification contract, monotonic delta-consumption updater (eliminating `ON CONFLICT(game_id, platform)` and `synced_at`-as-cutoff), Q1–Q5 session loader, Collapse-First $H_{\text{pool}}$, master bounds engine returning `{playtime_seconds, playtime_lower_bound_seconds, playtime_upper_bound_seconds, playtime_uncertain, uncertain_game_count}` at Game, Account, Device, Standalone, and Global scopes.
- **Database Implications:** Reads/writes `game_platform_playtime` strictly via identity-scoped queries honoring `game_platform_playtime_watermarks_monotonic` and 3-way coverage `CHECK`.
- **Dependencies:** Phase 4 & Phase 5.
- **Unit / Integration Tests:** `test_lower_bound_uncertain_overlapping_multiple_bases` (`B1=20h, B2=15h, U=22h` → `35.0h – 57.0h`), `test_multiple_uncertain_lineage_updates` (Baseline, Growth 1/2, Scenarios A–D), `test_migrated_unknown_coverage_sessions_before_and_after_synced_at` (`15–25h`), `test_playtime_delta_unknown_coverage` (`52–54h`), `test_backward_exact_cutoff_monotonicity` (unchanged & increased counters), `test_detached_session_playtime` (3A/3B/3C), and idempotent repeat-sync checks.
- **Failure Conditions:** Any double-counted session, any `T_lower` overstating true guaranteed union, any backward watermark movement, or any `playtime_uncertain = True` total rendered as exact.
- **Rollback Requirements:** Pure deterministic read-aggregation + transactional monotonic watermark updates.
- **Acceptance Criteria:** Every worked example in Rev 11 Section 6.3 and every Section 8 watermark rule verified by automated tests.

### Phase 7 — `impact_digest_v2` & FK-Safe / Unique-Index-Safe Destructive Lifecycle Workflows
- **Objective:** Implement deterministic binary `impact_digest_v2` serialization/revalidation and the 4 ordered destructive workflows (`detach_account`, `purge_account`, `detach_standalone` with lossless Branch C + `seq_offset`, `purge_standalone`).
- **Exact Files Expected to Change:**
  - `src/achievement_tracker/impact_digest.py` *(new module)*: `compute_impact_report_and_digest(conn, workflow, target_id, mode_flags)` covering all 10 audited tables (including all 13 `accounts` cols, all 8 `devices` cols, comparison rows on `game_platform_playtime` and `achievements`, `canonical_mode_flags`, and all 4 sorted collision/re-index sections), typed big-endian UTF-8 framing, SHA-256, and `"impact_digest_v2"` version binding.
  - `src/achievement_tracker/accounts.py`: add `detach_account()` and `purge_account()` (mandatory pre-operation backup, `BEGIN IMMEDIATE`, `impact_digest_v2` revalidation, ordered SQL, `PRAGMA foreign_key_check`, `COMMIT`, 3-outcome post-commit credential cleanup).
  - `src/achievement_tracker/devices.py`: add `detach_standalone()` (Steps 1–9 including lossless Branch C + `seq_offset` re-indexing across all 5 cases) and `purge_standalone()` (Steps 1–9).
- **Database Implications:** Executes destructive account/device operations strictly under `PRAGMA foreign_keys = ON` and `ON DELETE RESTRICT`.
- **Dependencies:** Phase 3, Phase 4, Phase 5, Phase 6.
- **Unit / Integration Tests:** `test_impact_digest_v2_complete_field_sensitivity` (including `accounts.(created_at, last_synced_at)`, `devices.(created_at, last_seen_at)`, `achievements.(title, grade, pinned, platform, ownership_origin)`, `sessions.last_seen_at`, comparison rows, and confirming non-dependencies do not spuriously invalidate), `test_multi_lineage_standalone_device_detachment` (all 5 cases + non-save collision block + Q5 playtime check), `test_device_deletion_purge_fk_safe_workflow`, `test_achievement_ownership_origin_after_detach`, `test_account_purge_event_dependencies`, `test_credential_cleanup_three_outcomes`.
- **Failure Conditions:** Any `UNIQUE` or `FOREIGN KEY` violation during detachment/purge, any silent merge on collision, any stale report accepted, or any post-detach misclassification into Standalone PC Archive.
- **Rollback Requirements:** Full SQLite `ROLLBACK` on any pre-`COMMIT` failure (credentials untouched); pre-operation standalone backup available on disk.
- **Acceptance Criteria:** All 4 workflows pass end-to-end with `PRAGMA foreign_key_check == []` and zero lost provenance.

### Phase 8 — Vault Queries, Deduplication, Export/Backup, Friends, Server API & Monitor Integration
- **Objective:** Expose v23 data cleanly across `dedup.py`, `backup.py`, `friends.py`, `server.py`, `cli.py`, and `portable.py` while maintaining full backward compatibility for existing API v1, CLI, Playnite/Heroic/TCP connector, and Portable/Installer upgrades.
- **Exact Files Expected to Change:**
  - `src/achievement_tracker/dedup.py`: preserve Global Vault cross-platform dedup (exposing provenance metadata) and add 4-bucket Vault filters (`account_id`, Unassigned/Detached `ownership_origin='account'`, Standalone `ownership_origin='standalone'`, Legacy `ownership_origin='legacy_unknown'`).
  - `src/achievement_tracker/backup.py`: extend `export_snapshot()` with v23 tables & columns (zero secrets).
  - `src/achievement_tracker/friends.py`: update `export_profile_snapshot()` to consume reconciled v23 playtime bounds without double-counting.
  - `src/achievement_tracker/server.py`: wire accounts/devices/vault/save-lineage/impact-report/destructive-action/credential-retry endpoints (all POST actions CSRF-protected), expose uniform playtime uncertainty payload across all summary/game/account/device endpoints, and ensure startup migration runs cleanly under `.migration.lock`.
  - `src/achievement_tracker/cli.py`: pass resolved `device_id` + active `account_id` into `SessionTracker` and `LiveWatcherManager`, surface 4-part migration/backup errors cleanly, and support account/device CLI inspection.
  - `src/achievement_tracker/portable.py`: verify `import_portable_data()` restores & migrates v22→v23 cleanly without copying host-local `local_device_id.json`.
- **Database Implications:** Read/write API integration over v23 schema; zero further schema changes.
- **Dependencies:** Phases 3–7.
- **Unit / Integration Tests:** `test_dedup.py` (multi-account isolation vs. Global Vault), `test_server.py` (all API v1 & new v23 endpoints + CSRF + uncertainty payloads), `test_backup_portable.py` + `test_portable_bundle.py` (v22 portable import → v23 upgrade + multi-PC USB test), `test_cli.py`, `test_collections_friends_saves_updater.py`.
- **Failure Conditions:** Breaking any existing API v1 / CLI / connector / portable contract, or leaking secrets in JSON export/Friend Snapshot.
- **Rollback Requirements:** Standard transactional rollback; UI redesign remains cleanly separated as a later phase after Schema v23 backend is 100% verified.
- **Acceptance Criteria:** Entire existing test suite + entire new Rev 11 regression suite green on Python 3.13.5 / SQLite 3.49.1.

### Phase 9 — End-to-End Dry-Run Rehearsal on a Disposable Copy of Real User Data
- **Objective:** Before ever touching the real production database (`%LOCALAPPDATA%\AchievementTracker\tracker.db`), copy it via `backup_database()` to an isolated scratch path and run the full v22→v23 migration + verification + backup-restore drill on the disposable copy.
- **Exact Files Expected to Change:** None (rehearsal & verification only).
- **Database Implications:** Live user DB remains untouched at v22 until rehearsal passes 100% and user approves live upgrade.
- **Acceptance Criteria:** Disposable copy of real DB migrates v22→v23 with 0 FK errors, exact row counts & playtime sums, 0 malformed timestamp failures (or exact diagnostic report if any exist), verified backup restore passes, and all 4 Vault buckets look accurate.

---

## 6. SQL Migration and Safety Plan

### A. Backup Plan
- **When Created:** Strictly **before** acquiring the write transaction (`BEGIN IMMEDIATE`) and after pre-flight read-only health + timestamp audit passes (Migration Step 5). Never skipped for any file-backed DB (skipped only for `:memory:`).
- **Destination & Non-Overwriting Naming:**
  - Dedicated backup directory resolved by deployment root (development checkout `<project_root>/backups/`, installed `%LOCALAPPDATA%\AchievementTracker\backups/`, portable mode — see Section 11 Blocker #2; **never** inside a read-only executable install directory like `%LOCALAPPDATA%\Programs\AchievementTracker`).
  - Filename format: `pre_v23_migration_<YYYYMMDDTHHMMSSmmmZ>.db` (if a file with the exact name already exists, append `-1`, `-2`, ... — **never overwrite or delete previous backups**).
  - Verified `.gitignore` line 24 already excludes `backups/` and lines 25–28 exclude `*.db*`.
- **Creation & Standalone Integrity Verification (`verify_standalone_backup()`):**
  1. Write via `sqlite3.Connection.backup()` (from `conn` to sibling `.pre_v23_migration_<UTC>.db.tmp-<pid>`), flush, and **close** the backup connection completely.
  2. Reopen the `.tmp` file **read-only in isolation** (`file:<tmp>?mode=ro&immutable=1` or copied read-only without any WAL/SHM sidecars; **never** repair an incomplete backup by deleting WAL/SHM files!).
  3. Assert: `PRAGMA integrity_check == [('ok',)]`, `PRAGMA foreign_key_check == []`, `PRAGMA user_version == 22`, exact core table row counts (`games`, `sessions`, `achievements`, `achievement_events`, `achievement_unlocks`, `achievement_hints`, `game_platform_playtime`, `game_runs`, `game_run_unlocks`), and exact `game_platform_playtime` `SUM(playtime_seconds)` + sorted normalized tuples match the live pre-migration snapshot.
  4. Close the verification connection and atomically rename `.tmp` → final `pre_v23_migration_<UTC>.db` via `os.replace()` (only after confirming final target does not exist).
- **Failure Handling (Strict Fail-Closed):** If the backup directory cannot be created/written, disk space is insufficient, `backup()` fails, or isolated read-only verification fails, delete any partial `.tmp`, release `.migration.lock`, **abort migration without modifying the original DB**, and raise a 4-part user-facing error stating: (1) exact failure reason, (2) intended backup path (never silently redirected!), (3) corrective action, and (4) explicit confirmation that the original v22 database is untouched.
- **Restoration Procedure:** Stop background monitor/server/tray, run `restore_database(backup_path, live_db_path, safety_backup=True)` (which verifies integrity & `user_version` on the backup, copies via SQLite online backup API into the live DB, verifies `integrity_check` and `foreign_key_check`, and confirms reopening cleanly).

### B. Migration Execution Plan (Exact 12-Step Ordered Sequence)
1. **Pre-Check (Autocommit):** Assert `conn.in_transaction is False`, `PRAGMA foreign_keys == 1`, `PRAGMA user_version == 22`. (If already `>= 23`, return immediately; if `> 23`, raise `SchemaTooNewError`.)
2. **Parse & Disposable `:memory:` v22 Dry-Run Validation:** Parse `023_accounts_and_devices.sql` via `split_sql_statements()`, initialize a fresh `:memory:` SQLite DB with `001`–`022` (`PRAGMA foreign_keys = ON`), execute every parsed `023` statement individually via `mem_conn.execute(stmt)` inside `BEGIN IMMEDIATE ... COMMIT`, assert `PRAGMA foreign_key_check == []`, `PRAGMA integrity_check == [('ok',)]`, and all expected tables/indexes/14 triggers exist, then discard. *(Zero touch to the user's real DB!)*
3. **Acquire Kernel Exclusive Lockfile (`<db_dir>/.migration.lock`):** Open with OS-enforced exclusive lock (non-blocking or short bounded wait). Re-check `PRAGMA user_version` after acquiring the lock (if another process just finished migrating to v23, release lock and return `23` cleanly!). If held by an active concurrent migrator past timeout, abort fail-closed. On Windows, the OS kernel automatically releases the lock handle if the process crashes — stale `.migration.lock` files on disk never deadlock future startups because lock ownership is tested via the OS handle, not file existence.
4. **Pre-Flight Health & Full-Gregorian Timestamp Audit (Read-Only):** Assert `PRAGMA integrity_check == [('ok',)]`, `PRAGMA foreign_key_check == []`, and 0 incoming FKs/views/triggers on `game_platform_playtime`. Scan all `game_platform_playtime.synced_at` and `sessions.(started_at, ended_at, last_seen_at)`: fail-closed before touching the DB if any row is malformed, impossible-calendar, or timezone-naive (listing exact `(table, row_id, column, raw_value)`); queue deterministic UTC-ms normalizations for parseable offset timestamps.
5. **Standalone Verified Backup & Pre-Snapshot (File-Backed DBs):** Record `data_version_before = PRAGMA data_version` and pre-migration snapshot (all core row counts + `game_platform_playtime` `SUM` & sorted normalized tuples); execute Section 6A backup & isolated read-only verification.
6. **Open Atomic Transaction Boundary:** `conn.execute("BEGIN IMMEDIATE")`. *(Takes SQLite's RESERVED write lock up front so no other connection can write between Step 6 and Step 10.)*
7. **Concurrent-Writer Staleness Check + Queued Timestamp Normalization:** Inside `BEGIN IMMEDIATE`, re-check `PRAGMA data_version == data_version_before` AND recompute core row counts + `game_platform_playtime` `SUM` & sorted tuples against the verified backup snapshot. If **anything** changed between backup and lock acquisition, immediately `ROLLBACK`, release `.migration.lock`, and raise `MigrationConcurrencyError` (user retries safely without data loss!). Otherwise, apply any queued parseable-offset timestamp normalizations to canonical `YYYY-MM-DDTHH:MM:SS.mmmZ`.
8. **Sequential Statement Execution (`conn.execute(stmt)`):** Execute every emitted statement from `split_sql_statements()` one-by-one under `PRAGMA foreign_keys = ON` inside the single `BEGIN IMMEDIATE` transaction (zero `executescript()`!).
9. **Pre-Commit Data, FK & Complete Rebuilt Schema Audit:** Assert `PRAGMA foreign_key_check == []`, exact row counts across all core tables, exact `game_platform_playtime` `SUM` & sorted tuples, 100% of migrated `sessions` have `origin_scope = 'legacy_pre_v23'` (`account_id IS NULL, device_id IS NULL`), 100% of migrated `achievements` have conservative `ownership_origin` (`'account'`/`'standalone'`/`'legacy_unknown'`), 100% of migrated `game_platform_playtime` rows have `NULL` watermarks & `'unknown'` mode, and `sqlite_master` / `PRAGMA` introspection confirms all new tables, indexes, and all **14 triggers**.
10. **Atomic Version Bump & Commit:** `conn.execute("PRAGMA user_version = 23")`; `conn.execute("COMMIT")`.
11. **Post-Commit Verification & Unlock:** Assert `user_version == 23`, `PRAGMA foreign_keys == 1`, `PRAGMA integrity_check == [('ok',)]`, `PRAGMA foreign_key_check == []`; close/release `.migration.lock`.
12. **Failure & Recovery Behavior (Steps 6–10):** Any exception immediately executes `if conn.in_transaction: conn.execute("ROLLBACK")`, asserts `PRAGMA foreign_keys == 1` in `finally`, releases `.migration.lock`, and raises `MigrationError` while leaving the original database atomically at exact v22 (and preserving the verified pre-migration backup on disk).

### C. SQL Splitter Implementation Plan (`split_sql_statements()`)
- **Two-Layer Design (Lexer + Independent Nesting State Machine):**
  1. **Lexical Scanner (Protected Constructs — never split on `;`, never match keywords inside):**
     - `'...'` single-quoted string literal: doubled `''` stays inside string; EOF before closing `'` → `MigrationError("unterminated single-quoted string")`.
     - `"..."` double-quoted identifier: doubled `""` stays inside identifier; EOF before closing `"` → `MigrationError("unterminated double-quoted identifier")`.
     - `` `...` `` backtick-quoted identifier: doubled `` `` `` stays inside identifier; EOF before closing `` ` `` → `MigrationError("unterminated backtick identifier")`.
     - `[...]` bracket-quoted identifier: ends at next `]`; EOF before `]` → `MigrationError("unterminated bracket identifier")`.
     - `--` line comment: consumes to `\n` or EOF; ignored by keyword/semicolon parser (treated as **whitespace** between tokens!).
     - `/* ... */` block comment: non-nesting, consumes to first `*/`; EOF before `*/` → `MigrationError("unterminated block comment")`; treated as **whitespace** between tokens!
  2. **Comment-As-Whitespace Token Recognition:**
     - Because `--` and `/* ... */` comments are treated identically to whitespace by the keyword recognizer, constructs with intervening comments — such as `CREATE /* comment */ TRIGGER ...`, `CREATE TEMP -- note\n TRIGGER ...`, `WHEN (...) /* comment */ BEGIN`, or `CASE /* note */ WHEN ... END` — are recognized with 100% accuracy!
     - Maintain a small sliding window of the non-comment/non-whitespace SQL keyword tokens at the start of the current statement so `CREATE TRIGGER`, `CREATE TEMP TRIGGER`, and `CREATE TEMPORARY TRIGGER` are detected reliably even with arbitrary interleaved comments and newlines.
  3. **Independent Nesting Counters:**
     - `in_create_trigger_header: bool = False`
     - `trigger_block_depth: int = 0`
     - `case_depth: int = 0`
     - `CASE` (keyword outside protected constructs): `case_depth += 1`.
     - `BEGIN` (keyword outside protected constructs): if `in_create_trigger_header` and `case_depth == 0`: `trigger_block_depth = 1`, `in_create_trigger_header = False`. (Standalone `BEGIN [IMMEDIATE];` outside `CREATE TRIGGER` keeps `trigger_block_depth == 0`.)
     - `END` (keyword outside protected constructs):
       - **If `case_depth > 0`:** `case_depth -= 1` (**NEVER** touches `trigger_block_depth` and **NEVER** ends a trigger block!).
       - **Else if `trigger_block_depth > 0`:** `trigger_block_depth -= 1`.
       - **Else:** fail closed (`MigrationError("unexpected unmatched END")`).
  4. **Statement Emission & Fail-Closed EOF:**
     - `;` outside protected constructs splits **if and only if** `trigger_block_depth == 0 and case_depth == 0` (handling multiple statements on one line cleanly!).
     - Skip whitespace-only/comment-only segments; emit exactly **one** complete SQL statement per list element; assert `sqlite3.complete_statement(stmt) is True`.
     - At EOF, fail closed (`MigrationError`) if any quote/comment is open, `case_depth != 0`, `in_create_trigger_header is True`, `trigger_block_depth != 0`, or non-comment trailing text exists without `;`.
     - Remember: `sqlite3.complete_statement()` proves completeness **only**; actual SQL syntax and schema validity are proven by Step 2's disposable `:memory:` v22 execution.

### D. Mandatory SQLite 3.49.1 Runtime Verification (`test_achievement_events_immutability_sqlite_3491`)
- **Runtime Confirmed Present:** Python `3.13.5` ships SQLite `3.49.1` in `.venv`.
- **Execution Protocol (Phase 2 Gate — Disposable DB Only):**
  - Open fresh disposable `:memory:` (and `tmp_path` WAL) SQLite 3.49.1 DB, migrate `001`–`023` with `PRAGMA foreign_keys = ON`.
  - Insert `games` rows `id = 1`, `id = 2`; insert `achievement_events` row `id = 10` (`game_id = 1`) and row `id = 11` (`game_id = NULL`).
  - Execute exact 5 cases:
    - **Case 6.1:** `DELETE FROM games WHERE id = 1` → MUST succeed; `row 10.game_id` MUST become `NULL`; `PRAGMA foreign_key_check == []`; all other columns untouched.
    - **Case 6.2:** `UPDATE achievement_events SET game_id = 2 WHERE id = 10` (before parent deletion) → MUST raise `sqlite3.IntegrityError`.
    - **Case 6.3:** `UPDATE achievement_events SET game_id = 2 WHERE id = 11` (`NULL -> 2`) → MUST raise `sqlite3.IntegrityError`.
    - **Case 6.4:** `UPDATE achievement_events SET game_id = NULL WHERE id = 10` while `games(id=1)` exists → MUST raise `sqlite3.IntegrityError`.
    - **Case 6.5:** `UPDATE` on each of `idempotency_key`, `event_type`, `source`, `payload`, `occurred_at`, `received_at` → MUST raise `sqlite3.IntegrityError`.
- **Fail-Closed Fallback Contract:** If Case 6.1 fails on SQLite 3.49.1 (because SQLite fires the child `BEFORE UPDATE` trigger before deleting the parent `games` row), **STOP Phase 2 immediately** — do NOT weaken `achievement_events_game_id_guard`! Replace the cascade check with a SQLite-verified mechanism (for example, a dedicated internal `BEFORE DELETE ON games` / `AFTER DELETE ON games` cascade-context table checked inside `achievement_events_game_id_guard`, re-verified by all 5 cases of `test_achievement_events_immutability_sqlite_3491`) and record an addendum to Rev 11 before resuming.

### E. Rollback Strategy (Zero Silent Data Discard)
- **During Migration (Pre-Commit):** SQLite rolls back the entire `BEGIN IMMEDIATE` transaction atomically; `PRAGMA user_version` stays `22`, `PRAGMA foreign_keys` remains `1`, `.migration.lock` is released, and the verified `pre_v23_migration_<UTC>.db` backup remains intact on disk.
- **After Migration (Post-Commit Issue Discovered):** Never drop v23 tables in-place or silently discard post-v23 rows. To revert to v22: stop all app processes, create a safety backup of the current v23 DB (`restore_database(..., safety_backup=True)`), and restore from the verified `pre_v23_migration_<UTC>.db` snapshot via SQLite's online backup API (preserving both snapshots so zero user data is ever silently discarded).

---

## 7. Complete Testing Matrix

> **Status Legend:**  
> - **[EXISTING]** = Exists in `tests/` today (needs compatibility check / update where noted).  
> - **[NEW]** = New test to author during implementation.  
> - **[RUNTIME-SQLITE-3.49.1]** = Requires real SQLite 3.49.1 direct-SQL runtime verification (cannot be proven statically).  
> - **[DEFERRED-UNTIL-AUTH]** = Cannot safely run until implementation is authorized (all v23 schema/migration/rehearsal tests).

| # | Area | Test(s) & Category | Purpose | Setup | Expected Result | Failure Condition |
|---|---|---|---|---|---|---|
| 1 | **v1–v22 Compatibility** | `test_migrate_v2_to_v3_preserves_existing_data`, `test_db.py` **[EXISTING]** + `test_v1_through_v22_sequential` **[NEW][DEFERRED-UNTIL-AUTH]** | Ensure older DBs migrate seamlessly through v22→v23 without regression | Disposable DB migrated to v2 / v15 / v22 with realistic rows | Reaches `user_version == 23` with 0 lost rows and exact data preservation | Any error, missing column/table, or row drop |
| 2 | **Fresh DB Creation** | `test_migrate_fresh_database_reaches_latest_version` **[EXISTING-UPDATE][DEFERRED-UNTIL-AUTH]** | Verify fresh install creates full v23 schema cleanly | Empty `tmp_path / "tracker.db"` opened via `open_database()` | `user_version == 23`, 18 tables, all indexes, all 14 triggers, `foreign_keys == 1`, `integrity_check == ok` | Missing table/index/trigger or wrong version |
| 3 | **v22 → v23 Migration** | `test_v22_to_v23_full_migration_audit` **[NEW][RUNTIME-SQLITE-3.49.1][DEFERRED-UNTIL-AUTH]** | Verify lossless upgrade of populated v22 DB | Populated v22 DB (`games`, `sessions`, `achievements` across all 7 `source` values + RA/shadPS4/RPCS3, `game_platform_playtime`, `game_runs`) | Exact row counts & `SUM(playtime_seconds)`; `sessions.origin_scope = 'legacy_pre_v23'`; truthful `ownership_origin`; `NULL` watermarks + `'unknown'` mode | Fabricated account/device/origin, wrong sum, or FK error |
| 4 | **Legacy Session Preservation** | `test_session_origin_scope` & `test_legacy_10h_plus_3h_new_save` **[NEW][RUNTIME-SQLITE-3.49.1][DEFERRED-UNTIL-AUTH]** | Verify legacy sessions stay unattributed and combine accurately with new saves | Migrated DB with `10h` legacy sessions + post-v23 `3h` save | `10h` stays `legacy_pre_v23 (NULL, NULL)`; confirmed separate → `13.0h`, unconfirmed file-parser save → `10.0h – 13.0h` | Legacy session altered or double-counted |
| 5 | **Playtime Reconciliation** | `test_lower_bound_uncertain_overlapping_multiple_bases`, `test_multiple_uncertain_lineage_updates`, `test_migrated_unknown_coverage_sessions_before_and_after_synced_at`, `test_playtime_delta_unknown_coverage`, `test_backward_exact_cutoff_monotonicity` **[NEW][RUNTIME-SQLITE-3.49.1][DEFERRED-UNTIL-AUTH]** | Prove master bounds, Collapse-First, and monotonic watermarks | Counterexample (`B1=20h, B2=15h, U=22h`), Growth 1/2 + Scenarios A–D, unknown coverage (`15h` + `10h`), off-tracker `+2h` (`52–54h`), stale exact cutoff | `35.0h – 57.0h` (never `37.0h`); exact Scenario A–D bounds; `15–25h`; `52–54h`; monotonic watermarks never move backward | Any `T_lower` overstatement, double-count, or backward watermark |
| 6 | **Account Identity Conflicts** | `test_account_identity_states_and_reconciliation`, `test_steam_zero_heuristic_linking` **[NEW][RUNTIME-SQLITE-3.49.1][DEFERRED-UNTIL-AUTH]** | Verify biconditional `CHECK`, exact API conflict refusal, and zero PersonaName auto-linking | Unverified + `local_detected` + `verified` accounts; Steam `loginusers.vdf` matching PersonaName | Invalid state/ID combos rejected by SQLite; conflict raises `AccountIdentityConflictError`; PersonaName never auto-links | Duplicate verified ID, silent merge, or invalid DB state |
| 7 | **Device & Ownership Transitions** | `test_ownership_transition_guards` **[NEW][RUNTIME-SQLITE-3.49.1][DEFERRED-UNTIL-AUTH]** | Verify all permitted (`X -> NULL`) and forbidden (`A -> B`, `D1 -> D2`, unauthorized `NULL -> X`) transitions directly in SQLite | Direct SQL `UPDATE`s on `achievements`, `achievement_unlocks`, `sessions`, `game_runs`, `game_platform_playtime` | Legitimate detachments succeed with immutable provenance; all forbidden transitions raise `IntegrityError` | Any arbitrary reassignment or provenance mutation succeeds |
| 8 | **Save Lineage Preservation** | `test_conservative_auto_fresh_all_13_readers`, `test_tier1_cross_device_fingerprint_matching`, `test_concurrent_save_scan_sequence_allocation`, `test_session_crossing_supersession_boundary` **[NEW][RUNTIME-SQLITE-3.49.1][DEFERRED-UNTIL-AUTH]** | Verify 13-reader `'uncertain'` default, Tier 1 `|M|==1` vs `|M|>1`, `BEGIN IMMEDIATE` `lineage_seq`, and `[start, end)` supersession split | Fixtures for all 13 readers, copied low-playtime save, multi-lineage Tier 1 conflict, concurrent threads, boundary-crossing session | All 13 readers → `'uncertain'`; `|M|>1` → `'uncertain'`; 0 `UNIQUE` crashes; exact split with `+1ms` total invariance | Copied save marked `'auto_fresh'`, silent lineage merge, or dropped ms |
| 9 | **Detached Device & Account History** | `test_multi_lineage_standalone_device_detachment`, `test_device_deletion_purge_fk_safe_workflow`, `test_achievement_ownership_origin_after_detach`, `test_detached_session_playtime`, `test_impact_digest_v2_complete_field_sensitivity`, `test_credential_cleanup_three_outcomes` **[NEW][RUNTIME-SQLITE-3.49.1][DEFERRED-UNTIL-AUTH]** | Verify lossless Branch C detachment (all 5 cases), FK-safe ordering, digest sensitivity, and 3-outcome credential cleanup | Device with active + superseded + shared lineages + Branch A + prior detached `D_old` collision; Account with `platform_import`/`game_connector`/`tracker_auto` | 0 FK/UNIQUE errors; `seq_offset` shifts cleanly; Q5 yields honest `14–28h`; detached account achievements keep `ownership_origin='account'`; every audited field mutation invalidates `impact_digest_v2`; Outcome C leaves DB committed and retryable | Key collapse, FK violation, account ach entering Standalone Archive, stale report accepted |
| 10 | **Achievement Event Immutability & SQLite 3.49.1 Trigger Gate** | `test_achievement_events_immutability_sqlite_3491` **[NEW][RUNTIME-SQLITE-3.49.1][DEFERRED-UNTIL-AUTH]** + updated `test_record_event_deduplicates_by_idempotency_key` **[EXISTING-UPDATE]** | Mandatory runtime gate proving SQLite 3.49.1 `ON DELETE SET NULL` trigger order + field immutability + `EventIdempotencyConflictError` | Real SQLite 3.49.1 with `PRAGMA foreign_keys = ON`, `games(1,2)`, `achievement_events(10: gid=1, 11: gid=NULL)` | Case 6.1 parent delete cascades `1 -> NULL` cleanly; Cases 6.2–6.5 all raise `IntegrityError`; mismatched retry raises `EventIdempotencyConflictError` | Case 6.1 aborted by trigger (**triggers Section 9.2 fail-closed fallback!**) or any forbidden edit succeeds |
| 11 | **Gregorian Timestamps** | `test_canonical_utc_timestamp_gregorian_enforcement` **[NEW][RUNTIME-SQLITE-3.49.1][DEFERRED-UNTIL-AUTH]** | Verify SQLite `CHECK`s, `sessions` triggers, and `timeutil.py` reject impossible dates | Feb 30, leap (`2024`, `2000`) & non-leap (`2026`, `1900`, `2100`) Feb 29, Apr 31, month `00`/`13`, day `00`/`32`, `HH=24`, `mm/ss=60`, year `0000`/`0001`/`9999`/`10000`, naive/offset strings | All invalid rejected directly by SQLite and Python; all valid accepted; migration normalizes offsets and aborts on naive/impossible | Any impossible date accepted or naive timestamp guessed |
| 12 | **SQL Statement Splitting** | `test_split_sql_statements_rev10_triggers_and_case_nesting` **[NEW][RUNTIME-SQLITE-3.49.1][DEFERRED-UNTIL-AUTH]** | Verify Rev 11 Section 10.2 splitter on real `023` DDL & edge cases | Actual `023_accounts_and_devices.sql` (all 14 triggers incl. nested Gregorian `CASE`), comments between `CREATE`/`TRIGGER`/`BEGIN`, all 4 quote forms, multi-stmt line, unterminated fixtures | All 14 triggers emitted 1× each, 0 splits at `CASE END`, unterminated fail closed, all pass `complete_statement()`, individual `:memory:` v22 execution succeeds | Trigger split in half, comment breaks trigger detection, or unterminated SQL passes |
| 13 | **Backup Integrity & Restoration** | `test_backup_portable.py` **[EXISTING]** + `test_migration_backup_verification_and_restore_drill` **[NEW][DEFERRED-UNTIL-AUTH]** | Verify standalone read-only backup, fail-closed read-only dir, non-overwriting UTC names, and full restore drill | Live WAL DB + read-only target dir + truncated/corrupt backup + disposable restore target | Valid backup passes isolated read-only check; read-only dir aborts with 4-part error & untouched DB; restore recovers exact v22 schema/rows/FKs | Overwritten backup, silent fallback dir, or incomplete backup accepted |
| 14 | **Interrupted Migration Recovery** | `test_failed_migration_rolls_back` **[EXISTING]** + `test_v23_mid_migration_failure_atomic_rollback` **[NEW][RUNTIME-SQLITE-3.49.1][DEFERRED-UNTIL-AUTH]** | Verify crash/error mid-`023` leaves exact v22 | Fault-injected statement midway through `023` after table rebuild / trigger creation | Rolls back atomically to `user_version == 22`, original rows intact, `foreign_keys == 1`, lockfile released, backup preserved | Partial v23 schema left behind or lockfile stuck |
| 15 | **Repeated Migration Attempts** | `test_migrate_is_idempotent` **[EXISTING-UPDATE][DEFERRED-UNTIL-AUTH]** | Verify repeated `migrate()` calls are safe no-ops | Migrated v23 DB called with `migrate(conn)` 3× | Returns `23` immediately, creates 0 duplicate backups, mutates 0 rows | Error or duplicate backup on already-v23 DB |
| 16 | **Concurrent Database Access** | `test_concurrent_migration_lock_and_staleness_check` **[NEW][RUNTIME-SQLITE-3.49.1][DEFERRED-UNTIL-AUTH]** | Verify `.migration.lock` serialization + `data_version` staleness abort | Two threads/processes calling `open_database()` on v22 DB simultaneously; concurrent writer mutating DB between backup and `BEGIN IMMEDIATE` | Waiting thread sees v23 cleanly after lock release; stale pre-lock write triggers `MigrationConcurrencyError` + rollback | Deadlock, double migration, or backup-vs-migrated state drift |
| 17 | **Portable-Mode Compatibility** | `test_portable_bundle.py` **[EXISTING]** + `test_portable_usb_two_pcs_distinct_devices` **[NEW][DEFERRED-UNTIL-AUTH]** | Verify USB portable bundle creates distinct `device_id`s per host PC and migrates older portable folders cleanly | Two mocked `%LOCALAPPDATA%` dirs sharing one `<portable_root>/data/tracker.db`; `import_portable_data()` from v22 portable folder | Two distinct `devices` rows recorded; `local_device_id.json` stays host-local; v22 import upgrades cleanly to v23 | Same `device_id` shared across PCs or secrets/device file copied into USB `data/` |
| 18 | **Game Merge Compatibility** | `test_registry.py` **[EXISTING]** + `test_merge_games_v23_provenance_and_playtime` **[NEW][RUNTIME-SQLITE-3.49.1][DEFERRED-UNTIL-AUTH]** | Verify `registry.py:merge_games()` works cleanly under v23 triggers & multi-account schema | Two duplicate games with `achievement_events`, multi-account achievements, and multi-device playtime | Merges cleanly with 0 `IntegrityError` / `OperationalError`, zero dropped playtime, zero cross-account achievement collision | Crash on `achievement_events_game_id_guard` or silent playtime loss |

---

## 8. Severity-Ranked Risk Register

| Rank | Risk | Severity | Probability | Affected Subsystem | Potential Consequence | Detection Method | Prevention | Recovery Strategy |
|---|---|---|---|---|---|---|---|---|
| **1** | **Silent Playtime Drop or Crash in `registry.py:merge_games()`** | **Critical** | **High** (confirmed in live code!) | `registry.py`, `achievement_events`, `game_platform_playtime` | `UPDATE achievement_events SET game_id = ?` crashes on `achievement_events_game_id_guard`; `ON CONFLICT(game_id, platform)` raises `OperationalError` silently swallowed at line 403 → **irreversible playtime loss** during duplicate merge; `(source, key)` lookup silently merges two different accounts' achievements | Codebase audit (already caught!); `test_merge_games_v23_provenance_and_playtime` | Resolve Blocker #1 in Phase 0; refactor `merge_games()` in Phase 4 before shipping v23; remove bare `except sqlite3.OperationalError: pass` | Restore from pre-merge/pre-migration backup; prevent release via Phase 4 gate |
| **2** | **SQLite 3.49.1 `ON DELETE SET NULL` Fires `BEFORE UPDATE` Before Parent Removal** | **Critical** | **Medium** (unverified runtime assumption) | `achievement_events_game_id_guard`, `games` deletion | Deleting a game fails with `IntegrityError` because `EXISTS (SELECT 1 FROM games WHERE id = OLD.game_id)` is still `TRUE` during cascade | Mandatory Phase 2 runtime gate `test_achievement_events_immutability_sqlite_3491` Case 6.1 | Execute Phase 2 runtime gate on exact SQLite 3.49.1 before Phase 3 | Halt & apply Section 9.2 fail-closed fallback (cascade-context guard) without weakening `game_id` protection |
| **3** | **Migration Interruption or Concurrent Writer Race (`server` + `monitor` + `tray`)** | **Critical** | **Medium** | `db.py`, `cli.py`, `server.py`, `connector.py` | Half-applied migration, `database is locked` failure, or verified backup diverging from migrated state | `PRAGMA data_version` + pre-commit row-count/sum/FK audit; `test_concurrent_migration_lock_and_staleness_check` | Single `BEGIN IMMEDIATE`, kernel `.migration.lock`, fast-path `user_version` re-check after lock, standalone verified backup before lock | Automatic SQLite `ROLLBACK` to v22; fallback to verified `pre_v23_migration_<UTC>.db` via `restore_database()` |
| **4** | **Write-Path Crash After v23 Trigger Activation** | **High** | **High** (if phased out of order) | `sessions.py`, `unlocks.py`, `adapters/valorant.py`, `playtime.py` | Live session polling, Valorant sync, or playtime sync crashes on `sessions_origin_scope_insert`, `achievements_ownership_origin_insert`, or `ON CONFLICT(game_id, platform)` | Full existing + new test suite run in Phase 4–6 before Phase 9 rehearsal | Never migrate real DB until Phases 1–8 are complete; route all inserts through central provenance-aware helpers | Roll back to v22 backup if discovered post-release; blocked by Phase 4–8 CI gate |
| **5** | **Incorrect Identity Attribution (PersonaName Heuristic or Premature Backfill)** | **High** | **Medium** | `accounts.py`, `discovery.py`, `steam_local.py`, `server.py` | One Steam user's history permanently fused into another user's account; legacy v22 data fabricated onto wrong account | `test_steam_zero_heuristic_linking`, `test_account_identity_states_and_reconciliation`, `ownership_origin` audit | Zero-heuristic exact `SteamID64` matching only; `AccountIdentityConflictError` on mismatch; zero historical backfill during bootstrap | Archive mislinked account or restore from pre-migration backup; immutable `ownership_origin`/`origin_scope` prevents cross-contamination |
| **6** | **Playtime Corruption (Double-Counting Q5/Legacy or Overstated Lower Bound)** | **High** | **Medium** | `playtime.py`, `save_lineage.py`, `friends.py`, `server.py` | Inflated or shrinking playtime totals; copied saves falsely marked `'auto_fresh'` | `test_lower_bound_uncertain_overlapping_multiple_bases`, `test_multi_lineage_standalone_device_detachment`, `test_conservative_auto_fresh_all_13_readers` | Strictly enforce Rev 11 Section 6.2 master formula, Collapse-First $H_{\text{pool}}$, monotonic watermarks, and conservative `'uncertain'` default for all 13 readers | Read-side aggregation is non-destructive and recomputable; monotonic counters protected by trigger + backup |
| **7** | **Legacy Credential Loss on Upgrade** | **Medium** | **High** (caught by audit!) | `credentials.py`, `accounts.py` | Existing users' Steam/PSN/Xbox/RA/Valorant/HoYoLAB keys stop resolving if fallback looks for `AchievementTracker:<provider>:<secret>` instead of live `AchievementTracker:<secret_name>` | Codebase audit (already caught!); credential migration & fallback tests | Implement exact fallback to live `AchievementTracker:<secret_name>` keys (`KNOWN_SECRETS`) for default migrated account; never delete legacy keys automatically until explicit user cleanup | Non-destructive — legacy OS credentials remain untouched in Windows Credential Manager |
| **8** | **Malformed or Timezone-Naive Timestamps in Real-World Legacy v22 DBs** | **Medium** | **Low–Medium** | `db.py` Migration Step 4, `timeutil.py` | Migration aborts fail-closed on a real user's DB containing an older non-canonical/naive timestamp | Step 4 read-only timestamp audit + Phase 9 disposable rehearsal on real user DB | Run Phase 9 rehearsal on a backup copy of the real DB first; report exact `(table, row_id, column, raw_value)` on failure | DB remains untouched at v22; provide optional separate user-approved timestamp inspection/repair utility if ever encountered |
| **9** | **Multi-Lineage `detach_standalone` Unique-Index Collision or Incomplete Digest** | **Medium** | **Low** | `devices.py`, `impact_digest.py` | Deleting a device fails mid-transaction or operates on stale DB state | `test_multi_lineage_standalone_device_detachment`, `test_impact_digest_v2_complete_field_sensitivity` | Branch C detached save rows + disjoint `seq_offset` shift + full 10-table + comparison-row `impact_digest_v2` revalidation inside `BEGIN IMMEDIATE` | Atomic `ROLLBACK` on any conflict/stale digest; pre-operation standalone backup preserved |

---

## 9. Rollback and Recovery Plan

1. **Automated Pre-Commit Rollback (Migration or Destructive Lifecycle Failure):**
   - Any SQL, trigger, FK, staleness (`MigrationConcurrencyError`), or audit failure inside `BEGIN IMMEDIATE` executes `ROLLBACK`, verifies `PRAGMA foreign_keys == 1` in `finally`, releases `.migration.lock`, and leaves the database bit-for-bit logically at its prior state (`user_version = 22` for migration; unchanged entities for lifecycle ops).
   - Post-commit OS credential cleanup failure (Outcome C) **never** claims rollback; it reports `{db_committed: True, credentials_cleaned: False, status: "completed_with_pending_credential_cleanup"}` and offers idempotent retry touching OS Credential Manager only.
2. **File-Level Recovery From Verified Standalone Backup:**
   - Pre-migration backup (`pre_v23_migration_<UTC>.db`) and pre-destructive-op backup are standalone SQLite databases produced via `conn.backup()` and verified read-only in isolation.
   - Recovery procedure: stop tray/server/monitor → invoke `restore_database(backup_path, live_db_path, safety_backup=True)` (which first saves a timestamped snapshot of the current DB so zero post-migration data is silently discarded!) → verify `PRAGMA integrity_check == ok`, `PRAGMA foreign_key_check == []`, and `PRAGMA user_version` → restart app.
3. **Code Rollback Compatibility:**
   - Because `SchemaTooNewError` protects older binaries from opening a v23 DB, downgrading the application binary after a live v23 migration requires restoring the pre-v23 backup first (explicitly communicated to the user rather than silently attempting best-effort reads).

---

## 10. Acceptance Criteria (Implementation Complete Definition)

Schema v23 implementation may be considered complete and ready for user-approved live migration **only when ALL of the following are verified**:

1. All 4 Section 11 blockers are explicitly decided by the user prior to coding.
2. `023_accounts_and_devices.sql` matches Rev 11 Section 2.3 (18 tables, full Gregorian `CHECK`s, Branch A/B/C save invariant, all **14 triggers**) — or an explicitly approved Rev 11 addendum if Case 6.1 triggers the Section 9.2 fallback.
3. `test_achievement_events_immutability_sqlite_3491` (Cases 6.1–6.5) **passes on real SQLite 3.49.1** (`PRAGMA foreign_keys = ON`).
4. `test_split_sql_statements_rev10_triggers_and_case_nesting` passes on actual `023_accounts_and_devices.sql` (including comments between `CREATE`/`TRIGGER`/`BEGIN`, nested Gregorian `CASE`, and disposable `:memory:` v22 execution).
5. All 18 test categories in Section 7 pass (existing 349 tests updated cleanly for v23 + all new Rev 11 unit, direct-SQL, migration, concurrency, portable, and backup-restore tests).
6. Zero `executescript()` calls remain in v23 migration execution; zero `ON CONFLICT(game_id, platform)` or bare `except sqlite3.OperationalError: pass` remain in `playtime.py` / `registry.py`.
7. Phase 9 dry-run rehearsal on a disposable copy of the real user database succeeds with 0 FK errors, exact row counts, exact playtime sum preservation, and verified backup restoration.
8. Zero secrets appear in SQLite, `export_snapshot()`, `friends.py`, `local_device_id.json`, logs, or Git.

---

## 11. Outstanding Questions and Blockers (Must Be Decided Before Phase 1)

1. **BLOCKER 1 — `registry.py:merge_games()` vs. `achievement_events_game_id_guard`:**
   - Live `registry.py:379` runs `UPDATE achievement_events SET game_id = target_id WHERE game_id = source_id` before deleting `source_id`. Under Rev 11, `A -> B` on `achievement_events.game_id` is forbidden by trigger!
   - **Decision Required:** When merging duplicate game `source_id` into `target_id`, should we:
     - **(Recommended — Strictly Preserves Rev 11 Immutability):** Remove line 379's `UPDATE achievement_events` so deleting `source_id` cleanly cascades `achievement_events.game_id -> NULL` via `ON DELETE SET NULL` (preserving the immutable historical event untouched while keeping `achievement_unlocks.event_id` linked to the moved achievement), **OR**
     - Define a separately authorized game-merge exception in a Rev 11 addendum?
2. **BLOCKER 2 — Portable Mode Migration Backup Path (`paths.py` vs. Rev 11 Section 10.1):**
   - Live `paths.py:default_backups_dir()` returns `<portable_root>/data/backups/` in portable mode (so all portable user data stays inside `data/`), whereas Rev 11 Section 10.1 references `<portable_root>/backups/`.
   - **Decision Required:** In portable mode, should pre-v23 migration backups go to `<portable_root>/data/backups/` (consistent with `paths.py` and `PORTABLE-README.txt`) or `<portable_root>/backups/`? *(Dev checkout remains `<project_root>/backups/`; installed Windows app remains `%LOCALAPPDATA%\AchievementTracker\backups\`.)*
3. **BLOCKER 3 — Legacy Credential Fallback Key Format (`credentials.py`):**
   - Live `credentials.py` stores `AchievementTracker:<secret_name>` (e.g., `AchievementTracker:steam_api_key`, `AchievementTracker:psn_npsso`), NOT `AchievementTracker:<provider>:<secret_name>`.
   - **Confirmation Required:** Confirm fallback reads `AchievementTracker:acct:<credential_namespace>:<secret_name>` first, then falls back to the real live legacy key `AchievementTracker:<secret_name>` for the default migrated account.
4. **BLOCKER 4 — Existing Unit Test `tests/test_db.py:test_record_event_deduplicates_by_idempotency_key`:**
   - Live test (line 213) currently passes `payload={"n": 1}` then `payload={"n": 2}` with the same `idempotency_key` and asserts `(first[0], False)`. Rev 11 Section 9.2 requires raising `EventIdempotencyConflictError` on payload mismatch while returning `(first[0], False)` for identical retries.
   - **Confirmation Required:** Confirm updating that test into two assertions (identical payload returns `(first[0], False)`; mismatched payload raises `EventIdempotencyConflictError`) and updating raw v22-style test inserts in `test_db.py` to supply explicit post-v23 `origin_scope`/`ownership_origin`.

---

## 12. Final Readiness Assessment

- **Specification Readiness:** **READY.** Final Rev 11 is mathematically consistent, complete, and verified against the live codebase (Python 3.13.5, SQLite 3.49.1, live Schema v22).
- **Implementation Readiness:** **CONDITIONALLY READY — BLOCKED ON SECTION 11 DECISIONS & EXPLICIT USER APPROVAL.** Once the 4 concrete codebase blockers in Section 11 are confirmed and implementation is explicitly authorized, execution can proceed safely through Phases 1–9 with Phase 2's mandatory `test_achievement_events_immutability_sqlite_3491` runtime gate and Phase 9's disposable copy rehearsal protecting all existing user data.
- **Strict Non-Modification & Non-Execution Confirmation:**
  - Zero application source files, SQL migrations, databases (`PRAGMA user_version` remains `22`), tests, or dependencies were modified or executed.
  - Nothing was committed, pushed, or deployed.
