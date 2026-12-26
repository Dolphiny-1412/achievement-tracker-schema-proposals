# Schema v23 — Implementation Readiness & Execution Plan *(Correction Pass 2)*

> **Repository:** `Dolphiny-1412/achievement-tracker-schema-proposals` (repository root layout: `README.md`, `10-schema-v23-proposal-rev11.md`, `11-schema-v23-implementation-plan.md`)  
> **Authoritative Specification:** `10-schema-v23-proposal-rev11.md` (Final Rev 11 — untouched)  
> **Current Implementation Plan:** `11-schema-v23-implementation-plan.md`  
> **Task Scope:** Strictly Documentation-Only Correction Pass 2 — **NO application code, SQL migrations, Rev 11 spec files, databases, tests, dependencies, commits, or pushes were modified or executed.**  
> **Verified Live Environment (Read-Only):** Python `3.13.5`, SQLite `3.49.1`, live database schema **v22** (`001_initial.sql`–`022_game_ratings_and_notes.sql`), Achievement Tracker repository branch `main` untouched.

---

## 1. Executive Summary

Schema v23 introduces first-class **Account** (`accounts`, `account_games`) and **Device** (`devices`) identities, immutable provenance (`achievements.ownership_origin`, `sessions.origin_scope`), full-Gregorian canonical UTC millisecond timestamp enforcement, monotonic playtime coverage watermarks, save-lineage tracking with honest lower/upper uncertainty bounds, lossless multi-lineage standalone device detachment (Branch C), `impact_digest_v2` transactional revalidation, and an atomic, backup-verified, lockfile-protected migration runner on top of the existing v22 SQLite database.

A complete read-only audit of the live Achievement Tracker codebase revealed **seven concrete architectural mismatches and pre-implementation safety findings** that would break existing functionality, trigger a recovery loop, or corrupt/drop user data if migration `023_accounts_and_devices.sql` were applied naively without coordinated application changes:

1. **`registry.py:merge_games()` directly violates Rev 11 triggers and breaks on v23 `game_platform_playtime`:** Line 379 executes `UPDATE achievement_events SET game_id = ? WHERE game_id = ?` (`A -> B`, rejected by `achievement_events_game_id_guard`); line 390 uses `ON CONFLICT(game_id, platform)` inside a silent `except sqlite3.OperationalError: pass` (would silently discard merged playtime!); line 439 matches achievements without `(ownership_origin, account_id, device_id)`.
2. **Every current write path for `sessions`, `achievements`, and `game_platform_playtime` will fail v23 triggers/constraints unless updated in lockstep:** `sessions.py:167` omits `origin_scope` (defaults to forbidden `'legacy_pre_v23'`), `unlocks.py:177` and `adapters/valorant.py:489` omit `ownership_origin` (defaults to forbidden `'legacy_unknown'`), and `playtime.py:250` uses `ON CONFLICT(game_id, platform)` while `playtime.py:293` treats `synced_at` as a coverage cutoff.
3. **`db.py:_apply()` uses `conn.executescript()` with no kernel lockfile, no standalone backup, no `:memory:` dry-run, and no concurrent-writer protection**, while `server.py`, `cli.py`, `_background_auto_sync_worker`, `_enrich_started`, and `connector.py` all open independent concurrent connections calling `open_database()`.
4. **`backup.py:restore_database()` unconditionally calls `migrate(dst_conn)` (line 144) and `backup_database()` uses overwriting `os.replace()` (line 92):** Using normal `restore_database()` for migration-failure recovery would immediately re-run the failed v23 migration instead of leaving the DB in a verified v22 recovery state, and check-then-`os.replace()` is vulnerable to concurrent overwrite races. Dedicated `restore_migration_backup()` (`auto_migrate=False`) + recovery sentinel + atomic no-replace backup finalization are required.
5. **`events.py:record_event()` silently ignores conflicting payloads on duplicate `idempotency_key`** (and existing test `tests/test_db.py:213` currently asserts that old behavior — conflicting with Rev 11 Section 9.2's `EventIdempotencyConflictError`).
6. **Exact legacy Windows Credential Manager key format differs from Rev 11's shorthand:** Live `credentials.py` stores `AchievementTracker:<secret_name>` (e.g., `AchievementTracker:steam_api_key`, `AchievementTracker:psn_npsso`), not `AchievementTracker:<provider>:<secret_name>` — fallback must target the exact live prefix.
7. **Portable backup directory convention differs slightly between live `paths.py` and Rev 11 Section 10.1:** Live `paths.py:default_backups_dir()` and `PORTABLE-README.txt` keep all portable data inside `<portable_root>/data/backups/`, whereas Rev 11 Section 10.1 wrote `<portable_root>/backups/`.

**Bottom Line:** All identified documentation defects in `11-schema-v23-implementation-plan.md` have been corrected. The plan is ready for user review and approval, while **all four Phase 0 decisions (A–D), the two Rev 11 wording addenda (Decisions B & C), and implementation authorization remain explicitly pending user approval**.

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
  - `backup_database()` uses `os.replace(tmp, dst)` (line 92), which overwrites an existing file and cannot guarantee atomic non-overwriting finalization under concurrent processes; it also runs `PRAGMA integrity_check` on the writable `dst_conn` rather than reopening the finalized file read-only in isolation + verifying `PRAGMA user_version`, `PRAGMA foreign_key_check`, and core table row counts/sums against a recorded manifest.
  - **`restore_database()` unconditionally calls `final_version = migrate(dst_conn)` (line 144):** Restoring a v22 pre-migration backup via `restore_database()` immediately re-invokes the migration runner and loops right back into a failed v23 migration! Furthermore, even if `restore_database()` skipped migration, the next startup `open_database()` would immediately re-attempt v23 unless a recovery-acknowledgment sentinel pauses automatic re-migration.
  - `backup_database()` does not produce Rev 11's 4-part user-facing fail-closed error contract (failure reason, intended path, corrective action, confirmation original DB untouched).
  - `paths.py` has no distinction between development checkout `<project_root>/backups/` vs. installed `%LOCALAPPDATA%\AchievementTracker\backups\` vs. portable `<portable_root>/data/backups/` (Rev 11 Section 10.1 wrote `<portable_root>/backups/`; see Section 11 Decision B).
  - `export_snapshot()` omits all v23 tables/columns (`accounts`, `devices`, `account_games`, `game_platform_playtime`, `game_runs`, `origin_scope`, `ownership_origin`).
  - `portable.py:_SAFE_CONFIG_FILES` must NEVER copy host-local `local_device_id.json` (already excluded by whitelist — preserve that!).
- **Required Changes:** Add standalone read-only backup verifier (`verify_standalone_backup()`), atomic no-replace finalizer (`_atomic_move_no_replace()` using Win32 `MoveFileExW` without `MOVEFILE_REPLACE_EXISTING` on Windows / `os.link` + `os.unlink` on POSIX — used strictly to finalize newly created temporary backup/safety-copy files, NEVER to move an existing live target DB!), paired verification manifest (`<backup_stem>.manifest.json`), dedicated non-destructive migration-failure recovery function `restore_migration_backup()` (`auto_migrate=False`, creating an independently verified safety copy of `target_path` in place before building/verifying a staged v22 restore, safely handling WAL/SHM and Windows replacement, verifying restored `user_version == 22` + manifest counts, and managing `<db_dir>/.migration_recovery_state.json`), 4-part fail-closed errors, deployment-root resolver, and v23-aware `export_snapshot()`.
- **Dependencies:** Foundation for Phase 2 migration runner.
- **Regressions / Data-Loss Risks:** Critical — recovery re-migration loop leaving the user trapped after a failed upgrade, concurrent backup overwrite via `os.replace()`, verifying on a still-open connection instead of isolated read-only reopen, or copying `local_device_id.json` into a USB bundle.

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
  - `registry.py:merge_games()`: fix `achievement_events` handling (see Section 11 Decision A), fix `game_platform_playtime` merge without `ON CONFLICT(game_id, platform)`, and match `achievements` strictly by full `(source, ownership_origin, account_id, device_id, key)`.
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

### Phase 0 — Pre-Implementation Decision Sign-Off & Frozen Baseline Check
- **Objective:** Obtain explicit human sign-off on the four resolved Phase 0 decisions in Section 11 (clearly distinguishing Architectural Decision A from Implementation Compatibility Requirements B, C, and D, plus approving the two minor Rev 11 documentation wording addenda for Decisions B & C without altering Rev 11's core architecture).
- **Expected Files Changed:** None (decision sign-off only; optional 2-line Rev 11 addendum if separately approved).
- **Database Implications:** None (`user_version` stays `22`).
- **Acceptance Criteria:** Explicit approval of Section 11 Decisions A–D and explicit authorization to begin Phase 1.

### Phase 1 — Pure Foundation Utilities (Zero Schema Change; 100% Backward Compatible With v22)
- **Objective:** Implement and exhaustively unit-test the pure, standalone building blocks required by the migration runner and recovery procedure before `023_accounts_and_devices.sql` is created.
- **Exact Files Expected to Change:**
  - `src/achievement_tracker/timeutil.py` (add `is_canonical_utc_ms()`, `parse_canonical_utc_ms()`, `normalize_legacy_timestamp_to_utc_ms()`).
  - `src/achievement_tracker/sql_splitter.py` *(new module)*: `split_sql_statements(sql_text) -> list[str]` (Rev 11 Section 10.2 state machine with independent `case_depth` vs. `trigger_block_depth` and comment-as-whitespace token recognition).
  - `src/achievement_tracker/backup.py` (add `verify_standalone_backup()`, atomic no-replace finalizer `_atomic_move_no_replace()` for temp backup/safety-copy finalization only, non-overwriting `create_verified_migration_backup()` writing paired `<backup_stem>.manifest.json` + 4-part fail-closed errors, AND dedicated `restore_migration_backup()` with `auto_migrate=False`, non-destructive safety-copy creation keeping `target_path` untouched in place, independently verified staged v22 restore, WAL/SHM + Windows replacement handling, post-swap v22 + manifest verification, and `<db_dir>/.migration_recovery_state.json` sentinel management while keeping normal user-requested `restore_database(..., auto_migrate=True)` distinct).
  - `src/achievement_tracker/paths.py` (add `migration_backups_dir()` implementing Decision B once approved: dev `<project_root>/backups/`, portable `<portable_root>/data/backups/`, installed `%LOCALAPPDATA%\AchievementTracker\backups\`, never read-only executable install dir; add `local_device_id_path()`).
  - `src/achievement_tracker/migration_lock.py` *(new module)*: OS kernel exclusive lockfile (`CreateFileW` share-mode `0` / `msvcrt` on Windows, `fcntl.flock` on POSIX) automatically released on process exit/crash.
- **Database Implications:** Zero schema changes (`user_version = 22`).
- **Dependencies:** Phase 0.
- **Unit / Integration / Migration Tests:**
  - Unit tests for `parse_canonical_utc_ms()` (all Gregorian leap/non-leap/boundary/malformed cases) and `normalize_legacy_timestamp_to_utc_ms()`.
  - Unit tests for `split_sql_statements()` covering all 4 quote forms, `--` and `/* ... */` comments (including comments *between* `CREATE`, `TRIGGER`, and `BEGIN`), nested `CASE ... END`, multiple statements per line, fail-closed unterminated constructs, and `sqlite3.complete_statement()`.
  - Integration tests for standalone backup read-only verification, read-only directory fail-closed 4-part errors, **atomic no-replace filename collision handling**, **concurrent backup creation** (two processes targeting the same UTC millisecond timestamp produce two distinct intact files with zero overwrites), **all recovery failure-injection stages** (Section 7B: safety copy preserves live target in place, corrupt-target raw forensic fallback with WAL/SHM, staged restore verification failure, sharing violation, WAL/SHM deletion failure, swap failure, post-swap verification failure, interrupted `recovery_in_progress` startup), dedicated `restore_migration_backup()` leaving `user_version == 22` + recovery sentinel without auto-migrating, and multi-process kernel lockfile contention + crash release.
- **Failure Conditions:** Any false split on nested `CASE END`, any silent fallback to a different backup directory, any backup overwrite under collision/concurrency, any moving/deleting of `target_path` during safety-copy creation, any unverified backup or safety copy accepted, or `restore_migration_backup()` invoking `migrate()`.
- **Rollback Requirements:** Pure additive modules; reversible via git revert with zero DB impact.
- **Acceptance Criteria:** All existing 349 tests + all new Phase 1 unit/integration tests pass with zero changes to live v22 DB.

### Phase 2 — Atomic Migration Engine, `023_accounts_and_devices.sql` & Mandatory SQLite 3.49.1 Runtime Gate
- **Objective:** Author `migrations/023_accounts_and_devices.sql` verbatim from Rev 11 Section 2.3, upgrade `db.py` to execute the authoritative 12-step lock-before-backup atomic migration sequence (respecting `.migration_recovery_state.json`), and execute the mandatory independent-fixture SQLite 3.49.1 runtime verification gate (`test_achievement_events_immutability_sqlite_3491`) and `test_split_sql_statements_rev10_triggers_and_case_nesting` against disposable `:memory:` and temporary test databases **only** (never touching the real user DB yet).
- **Exact Files Expected to Change:**
  - `src/achievement_tracker/migrations/023_accounts_and_devices.sql` *(new file — exact Rev 11 Section 2.3 DDL, 14 triggers)*.
  - `src/achievement_tracker/db.py` (replace `executescript()` for v23+ with `split_sql_statements()`, recovery-sentinel check, disposable `:memory:` v22 dry-run, `.migration.lock` acquired **before** pre-flight and backup, post-lock `user_version` re-check, pre-flight health & timestamp audit, standalone verified backup + atomic no-replace finalization + manifest, `BEGIN IMMEDIATE`, `data_version` + snapshot staleness check, sequential `conn.execute(stmt)`, pre-commit row-count/sum/schema/14-trigger audit, `PRAGMA user_version = 23`, post-commit verification, and safe rollback restoring `PRAGMA foreign_keys = 1`).
- **Database Implications:** Introduces Schema v23 in migration pipeline (tested strictly on disposable test DBs in this phase; all write paths updated in Phases 3–8 before releasing or migrating any user DB).
- **Dependencies:** Phase 1.
- **Unit / Integration / Migration Tests:**
  - **Mandatory Independent-Fixture Runtime Gate (HARD STOP):** `test_achievement_events_immutability_sqlite_3491` (Cases 6.1–6.5 + Case 6.6, each running on its own independently initialized fresh SQLite 3.49.1 fixture — Section 6D!). **Implementation MUST NOT proceed beyond Phase 2 if all cases cannot independently establish the exact Rev 11 behavior on SQLite 3.49.1!**
  - `test_split_sql_statements_rev10_triggers_and_case_nesting` against actual `023_accounts_and_devices.sql`.
  - Direct-SQL tests for all Gregorian `CHECK`s and `sessions` triggers (`test_canonical_utc_timestamp_gregorian_enforcement`), all 5 ownership transition guards (`test_ownership_transition_guards`), biconditional `identity_state`, 3-way coverage watermark `CHECK` + monotonic trigger, and Branch A/B/C save `CHECK`s.
  - Full v1–v22→v23 migration tests: row-count preservation, `game_platform_playtime` `SUM` & sorted tuple equality, legacy session `origin_scope = 'legacy_pre_v23'`, conservative `ownership_origin` backfill (`'account'`, `'standalone'`, `'legacy_unknown'`), migrated `unknown` `NULL` watermarks, parseable offset normalization, fail-closed naive/malformed timestamp abort, concurrent writer `MigrationConcurrencyError`, mid-migration rollback to exact v22, AND dedicated `restore_migration_backup()` recovery drill verifying `user_version == 22`, manifest match, and startup pause until recovery acknowledgment!
- **Failure Conditions:** Failure of ANY independent case in `test_achievement_events_immutability_sqlite_3491`, any `PRAGMA foreign_key_check` error, any mismatch in row counts or playtime sums, any trigger count != 14, or automatic re-migration looping after `restore_migration_backup()`.
- **Rollback Requirements:** Migration automatically rolls back to exact v22 inside `BEGIN IMMEDIATE`; verified pre-migration backup allows lossless `restore_migration_backup()` recovery to v22 without looping.
- **Acceptance Criteria:** All Phase 2 direct-SQL, independent-fixture runtime gate, backup collision/concurrency, recovery-sentinel, and disposable migration tests pass on SQLite 3.49.1.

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
- **Objective:** Before ever touching the real production database (`%LOCALAPPDATA%\AchievementTracker\tracker.db`), copy it via `backup_database()` to an isolated scratch path and run the full v22→v23 migration + verification + dedicated `restore_migration_backup()` v22 recovery drill (proving `user_version == 22`, manifest parity, and non-looping startup behavior until acknowledged) on the disposable copy.
- **Exact Files Expected to Change:** None (rehearsal & verification only).
- **Database Implications:** Live user DB remains untouched at v22 until rehearsal passes 100% and user approves live upgrade.
- **Acceptance Criteria:** Disposable copy of real DB migrates v22→v23 with 0 FK errors, exact row counts & playtime sums, 0 malformed timestamp failures (or exact diagnostic report if any exist), dedicated `restore_migration_backup()` recovers verified v22 without auto-migrating, and all 4 Vault buckets look accurate.

---

## 6. SQL Migration and Safety Plan

### A. Backup & Dedicated Migration-Failure Recovery Plan

- **Authoritative Timing (Consistent Across Entire Plan):** Created **inside** the held OS kernel exclusive `.migration.lock` (Step 3), **after** passing read-only pre-flight health & timestamp checks (Step 4), and **strictly before** opening the `BEGIN IMMEDIATE` migration transaction (Step 6). Never skipped for any file-backed DB (skipped only for `:memory:`).
- **Destination Policy (Decision B — Writable, Predictable, Never Inside Read-Only Install Dir):**
  - **Development checkout** (`pyproject.toml` present, no `portable.flag`): `<project_root>/backups/` (verified `.gitignore` line 24 excludes `backups/`; lines 25–28 exclude `*.db*`).
  - **Portable installation** (`portable.flag` present next to app): `<portable_root>/data/backups/` (aligned with live `paths.py:default_backups_dir()` and `PORTABLE-README.txt`).
  - **Installed Windows application** (packaged Setup Wizard in `%LOCALAPPDATA%\Programs\AchievementTracker`, no `portable.flag`): `%LOCALAPPDATA%\AchievementTracker\backups\` (never inside the read-only/replaceable executable install dir `%LOCALAPPDATA%\Programs\AchievementTracker`).
- **Atomic Non-Overwriting Backup Finalization (Zero TOCTOU Race):**
  - Base filename format: `pre_v23_migration_<YYYYMMDDTHHMMSSmmmZ>.db` (paired with `pre_v23_migration_<YYYYMMDDTHHMMSSmmmZ>.manifest.json`).
  - **NEVER use `os.replace()` for migration backups** (even after checking `not dst.exists()`, two concurrent processes can race between check and replace and silently overwrite a backup!).
  - **Required Platform-Safe Atomic No-Replace Finalization (`_atomic_move_no_replace(tmp, base_dst)`):**
    - On **Windows (`sys.platform == "win32"`)**: call Win32 `kernel32.MoveFileExW(str(tmp), str(candidate), 0)` with flags `= 0` (**explicitly omitting `MOVEFILE_REPLACE_EXISTING`**). The Windows filesystem kernel atomically fails with `ERROR_ALREADY_EXISTS (183)` / `FileExistsError` if `candidate` already exists!
    - On **POSIX**: call `os.link(tmp, candidate)` followed by `os.unlink(tmp)` (`os.link()` atomically raises `FileExistsError` if `candidate` already exists!).
    - On collision (`FileExistsError` / `ERROR_ALREADY_EXISTS`): deterministically increment collision suffix (`-1`, `-2`, ..., bounded at e.g. `1000`) and retry the atomic no-replace move until finalized. The paired manifest file is created exclusively via `os.open(manifest_path, os.O_CREAT | os.O_EXCL | os.O_WRONLY)`!
- **Creation & Standalone Integrity Verification (`verify_standalone_backup()`):**
  1. Write via `sqlite3.Connection.backup()` (from `conn` to sibling `.pre_v23_migration_<UTC>.db.tmp-<pid>-<tid>`), flush, and **close** the backup connection completely.
  2. Reopen the `.tmp` file **read-only in isolation** (`file:<tmp>?mode=ro&immutable=1` without any WAL/SHM sidecars; **never** repair an incomplete backup by deleting WAL/SHM files!).
  3. Assert: `PRAGMA integrity_check == [('ok',)]`, `PRAGMA foreign_key_check == []`, `PRAGMA user_version == 22`, exact core table row counts (`games`, `sessions`, `achievements`, `achievement_events`, `achievement_unlocks`, `achievement_hints`, `game_platform_playtime`, `game_runs`, `game_run_unlocks`), and exact `game_platform_playtime` `SUM(playtime_seconds)` + sorted normalized tuples match the live pre-migration snapshot.
  4. Close the verification connection, finalize `.tmp` → final `pre_v23_migration_<UTC>[−N].db` via `_atomic_move_no_replace()`, compute its SHA-256, and atomically create the paired `<backup_stem>.manifest.json` recording `{backup_filename, backup_sha256, schema_version: 22, created_at_utc_ms, core_row_counts, playtime_sum_seconds, playtime_row_count}`.
- **Failure Handling (Strict Fail-Closed):** If the backup directory cannot be created/written, disk space is insufficient, `backup()` fails, or isolated read-only verification fails, delete any partial `.tmp`, release `.migration.lock`, **abort migration without modifying the original DB**, and raise a 4-part user-facing error stating: (1) exact failure reason, (2) intended backup path (never silently redirected!), (3) corrective action, and (4) explicit confirmation that the original v22 database is untouched.
- **Normal User Restore vs. Dedicated Migration-Failure Recovery (Non-Destructive Safety Copy, Staged Restore & No Re-Migration Loop):**
  - **Normal User-Requested Backup Restoration (`backup.py:restore_database(..., auto_migrate=True)`):** Remains available for users explicitly restoring an older archive into a running v23 app (where bringing the restored DB up to the app's current schema is intentional).
  - **Dedicated Migration-Failure Recovery (`backup.py:restore_migration_backup(backup_path, target_path, *, expected_version=22, manifest_path=None, allow_corrupt_target_forensic_copy=False)`):**

  #### Exact Non-Destructive Safety-Copy Procedure (Original `target_path` Stays Untouched In Place!)
  > **Strict Non-Destructive Rule:** `_atomic_move_no_replace()` MUST **NEVER** be called on `target_path` itself to "create" a safety copy. Moving `target_path` away before restoration succeeds violates the non-destructive recovery guarantee. Instead, `target_path` stays completely untouched at its original path while a separate temporary copy is written, independently verified, and finalized into a unique destination via `_atomic_move_no_replace()`.

  1. **Stop Writers & Lock:** Require all application processes and background writers (`tray`, `server`, `monitor`, `connector`) stopped, then acquire OS kernel exclusive `.migration.lock` on `target_path.parent`.
  2. **Pre-Verify the v22 Backup First (Before Copying or Touching Anything):** Open `backup_path` read-only in isolation (`file:<backup>?mode=ro&immutable=1`), verify `PRAGMA integrity_check == [('ok',)]`, `PRAGMA foreign_key_check == []`, `PRAGMA user_version == expected_version (22)`, and (when paired `.manifest.json` exists) exact SHA-256 + core table row counts + `game_platform_playtime` `SUM(playtime_seconds)`. If this fails, release `.migration.lock` and abort immediately (`target_path` untouched).
  3. **Create & Independently Verify Safety Copy of Existing `target_path` (Leaving `target_path` In Place):**
     - **Primary Path — SQLite Online Backup API (required whenever `target_path` can be opened safely):**
       - Open `target_path` read-only (`file:<target>?mode=ro` — letting SQLite's WAL reader capture any uncheckpointed `-wal` frames cleanly while never mutating `target_path`).
       - Copy via `src_conn.backup(tmp_safety_conn)` into a separate temporary file `.pre_recovery_safety_<UTC>.db.tmp-<pid>-<tid>` inside `migration_backups_dir()` (using default `DELETE` journal mode so the safety copy is standalone with zero sidecars), flush (`fsync`), and close both handles.
       - Reopen `.tmp` **read-only in isolation** (`mode=ro&immutable=1`) and independently verify:
         - `PRAGMA integrity_check == [('ok',)]`
         - `PRAGMA foreign_key_check == []`
         - `PRAGMA user_version` (recorded verbatim in the safety manifest)
         - Core table row counts (`games`, `sessions`, `achievements`, `achievement_events`, `achievement_unlocks`, `achievement_hints`, `game_platform_playtime`, `game_runs`, `game_run_unlocks`)
         - `game_platform_playtime` `SUM(playtime_seconds)` (when table exists)
       - Close the verification handle, finalize **the temporary copy** `.tmp` → unique non-overwriting destination `pre_recovery_safety_<UTC>[-N].db` via `_atomic_move_no_replace()` (never overwriting prior safety copies!), and write its paired `.manifest.json` exclusively via `O_CREAT | O_EXCL`. **`target_path` remains completely untouched at its original location.**
     - **File-Level Forensic Fallback (ONLY if `target_path` is corrupt/unopenable by SQLite AND `allow_corrupt_target_forensic_copy=True`):**
       - Verify zero open handles on `target_path` (on Windows, test exclusive open with share-mode `0`; abort on `ERROR_SHARING_VIOLATION` so a live writer's WAL is never copied mid-write).
       - Create a unique forensic bundle directory `pre_recovery_raw_<UTC>[-N]/` atomically via `os.mkdir()` (fails atomically with `FileExistsError` on collision, incrementing `-N` deterministically).
       - Copy `target_path`, plus any existing `target_path-wal` and `target_path-shm` sidecars, byte-for-byte into that directory (preserving exact uncheckpointed WAL/SHM state), flush all copied files, record SHA-256 checksums + byte lengths + `"safety_copy_mode": "raw_forensic_bundle"` + `"sqlite_integrity_verified": false` in `forensic_manifest.json` (`O_CREAT | O_EXCL`). Never misrepresent a raw forensic copy as SQLite-integrity-verified!
       - If `target_path` cannot be opened by SQLite and `allow_corrupt_target_forensic_copy` is `False`, fail closed and report the exact corruption error without modifying `target_path`.

  #### Complete Staged v22 Restoration Sequence (Built & Verified Before Replacing `target_path`)
  4. **Stage & Independently Verify the Restored v22 Database (Same Filesystem/Volume as `target_path`):**
     - Create temporary sibling file `.tracker.db.restore-tmp-<pid>-<tid>` in `target_path.parent` (same volume so replacement stays single-volume).
     - Copy verified `backup_path` into `.restore-tmp` via SQLite's online backup API (`backup_conn.backup(staged_conn)`) in standalone `DELETE` journal mode (zero WAL/SHM sidecars), `fsync` the file descriptor, and close both connections.
     - Reopen `.restore-tmp` **read-only in isolation** (`mode=ro&immutable=1`) and verify:
       - `PRAGMA integrity_check == [('ok',)]`
       - `PRAGMA foreign_key_check == []`
       - `PRAGMA user_version == 22` (exact!)
       - Restored v22 table list, critical core table row counts (`games`, `sessions`, `achievements`, `achievement_events`, `achievement_unlocks`, `achievement_hints`, `game_platform_playtime`, `game_runs`, `game_run_unlocks`), and `game_platform_playtime` `SUM(playtime_seconds)` match the verified backup manifest (or backup's direct read-only counts if manifest is absent).
     - Close verification handle. **DO NOT invoke `migrate()` (`auto_migrate=False`)!**
  5. **Write Pre-Swap Recovery Sentinel BEFORE Modifying `target_path`:**
     - Atomically write `<db_dir>/.migration_recovery_state.json` (`fsync` + replace on its own sentinel file) with:
       ```json
       {
         "state": "recovery_in_progress",
         "recovered_to_version": 22,
         "blocked_target_version": 23,
         "backup_source": "<backup_path>",
         "safety_backup": "<safety_path>",
         "staged_path": "<restore_tmp_path>",
         "started_at": "<canonical_UTC_ms>",
         "acknowledged": false
       }
       ```
     - Writing this sentinel *before* touching `target_path` guarantees that an abrupt crash or power loss mid-swap is immediately detected on next startup (which refuses automatic migration and instructs safe recovery resumption).
  6. **Safe Target Replacement, WAL/SHM Cleanup & Windows-Specific Behavior:**
     - **Exclusive Handle Check (Windows):** Briefly open `target_path` with Win32 `CreateFileW` share-mode `0` (and immediately close) to verify no stray process, tray thread, or antivirus scanner currently holds a lock. On `ERROR_SHARING_VIOLATION (32)` or `ERROR_ACCESS_DENIED (5)`, abort cleanly **before** modifying `target_path` or its sidecars (removing `.restore-tmp`, updating sentinel to `"state": "recovery_aborted_target_untouched"`, releasing `.migration.lock`).
     - **Mandatory WAL/SHM Sidecar Removal:** Stale `target_path-wal` and `target_path-shm` files from a prior v23 WAL database **MUST** be removed before opening the restored standalone v22 main file — otherwise SQLite could replay stale v23 WAL frames on top of the v22 main file and corrupt the database! Delete `target_path-wal` and `target_path-shm` **only after** Step 3's verified safety copy, Step 4's verified `.restore-tmp`, and Step 5's pre-swap sentinel are durably on disk. If deleting `-wal` or `-shm` fails (`PermissionError` / sharing violation), abort immediately before replacing `target_path`!
     - **Target Replacement:**
       - On **Windows:** call Win32 `MoveFileExW(str(staged_path), str(target_path), MOVEFILE_REPLACE_EXISTING | MOVEFILE_WRITE_THROUGH)` (strictly same-volume; refuses cross-volume copy fallback).
       - On **POSIX:** call `os.replace(staged_path, target_path)` followed by `fsync` on `target_path.parent`.
     - **Explicit Guarantees & Honest Limitations (No False Atomicity Claims):**
       - Neither `os.replace()`, `MoveFileExW(..., MOVEFILE_REPLACE_EXISTING | MOVEFILE_WRITE_THROUGH)`, nor SQLite's online backup API makes the **multi-file** sequence (`delete -wal`, `delete -shm`, `replace .db`, `update sentinel`) a single filesystem transaction.
       - On Windows NTFS, `MoveFileExW` can still fail transiently due to Defender/indexer handles (`ERROR_SHARING_VIOLATION`/`ERROR_ACCESS_DENIED`), and sudden power loss between removing `-wal` and completing `MoveFileExW` leaves a window where `target_path` alone lacks its old WAL frames.
       - **Why User Data Remains 100% Recoverable Across Every Window:** Before a single byte of `target_path`, `-wal`, or `-shm` is touched, BOTH (a) the independently verified `safety_backup` (capturing the full pre-recovery state including WAL frames) AND (b) the original verified `backup_path` (v22) AND (c) the pre-swap `.migration_recovery_state.json` (`recovery_in_progress`) are already durably flushed on disk!
  7. **Post-Swap Isolated Read-Only Verification of `target_path`:**
     - Assert `target_path-wal` and `target_path-shm` do not exist.
     - Reopen `target_path` **read-only in isolation** (`mode=ro&immutable=1`) and re-verify: `PRAGMA integrity_check == [('ok',)]`, `PRAGMA foreign_key_check == []`, `PRAGMA user_version == 22`, and exact v22 schema + critical core table row counts + `game_platform_playtime` `SUM(playtime_seconds)` match the manifest.
     - If post-swap verification fails for any reason, leave `.migration_recovery_state.json` in `"state": "recovery_failed_post_verify"` (blocking all automatic migrations and normal writes) and report both `backup_path` and `safety_backup` paths clearly to the user!
  8. **Finalize Recovery Sentinel & Release Lock:**
     - Atomically update `<db_dir>/.migration_recovery_state.json` to `"state": "recovered_pending_acknowledgment"` (`acknowledged: false`, `recovered_to_version: 22`, `blocked_target_version: 23`, recording `backup_source`, `safety_backup`, `recovered_at`).
     - Release `.migration.lock` and return structured `MigrationRecoveryResult`.
  9. **Preventing the Automatic Re-Migration Loop (Without Permanently Disabling Future Migrations):**
     - Whenever `migrate()` / `open_database()` sees `.migration_recovery_state.json` with `state != "acknowledged"` (including `recovery_in_progress`, `recovery_failed_post_verify`, or `recovered_pending_acknowledgment` with `acknowledged == false`), automatic startup migration **stops cleanly** with `MigrationRecoveryPendingError` (never re-running v23 automatically!).
     - Only once the user explicitly acknowledges recovery (CLI `--acknowledge-recovery` / UI recovery banner action, available only when `state == "recovered_pending_acknowledgment"`) is `acknowledged` set to `true` (or the sentinel cleared upon explicit user-initiated migration retry), cleanly re-enabling future migrations.

  #### Crash & Failure Recovery Matrix (Every Stage of `restore_migration_backup()`)

  | Stage of Failure / Crash | State of `target_path` & WAL/SHM | State of `safety_backup` & `backup_path` | State of `.migration_recovery_state.json` | Deterministic Recovery Action |
  |---|---|---|---|---|
  | **Step 1 (Lock fails)** | Untouched | `backup_path` untouched; no safety copy yet | Absent / unchanged | Stop other process holding `.migration.lock` and retry |
  | **Step 2 (v22 backup verify fails)** | Untouched | Corrupt/invalid backup rejected; no safety copy yet | Absent / unchanged | Abort cleanly; user selects a valid verified v22 backup |
  | **Step 3 (Safety copy fails or verification fails)** | **Untouched in place** | Partial `.tmp` deleted; `backup_path` untouched | Absent / unchanged | Abort cleanly; original DB is untouched at original path |
  | **Step 4 (Staged `.restore-tmp` build/verify fails)** | **Untouched in place** | Verified `safety_backup` + `backup_path` intact; `.restore-tmp` deleted | Absent / unchanged | Abort cleanly; both original DB and verified safety copy remain intact |
  | **Step 5 (Pre-swap sentinel write fails)** | **Untouched in place** | Verified `safety_backup` + `backup_path` intact; `.restore-tmp` deleted | Write failed / unchanged | Abort cleanly before touching `target_path` or sidecars |
  | **Step 6a (Exclusive check or `-wal`/`-shm` delete fails)** | `target_path` untouched; sidecars still intact or flagged | Verified `safety_backup` (incl. full WAL) + `backup_path` intact | `recovery_in_progress` (blocks auto-migrate!) | Close stray handle (e.g. antivirus/tray) and re-run `restore_migration_backup()` — full pre-recovery state is preserved in `safety_backup` |
  | **Step 6b (Crash/power loss AFTER `-wal` deleted, BEFORE `MoveFileExW` completes)** | `target_path` lacks old WAL frames (incomplete alone) | **BOTH verified `safety_backup` (full pre-recovery DB) AND verified `backup_path` (v22) are durably on disk!** | **`recovery_in_progress` (blocks normal startup & auto-migrate!)** | Next startup refuses normal open/auto-migrate and directs re-running `restore_migration_backup()` from `backup_path` (or restoring `safety_backup` if user chooses) |
  | **Step 6c (`MoveFileExW` / `os.replace` fails)** | Original `target_path` still present or unreplaced | Verified `safety_backup` + `backup_path` intact; `.restore-tmp` intact | `recovery_in_progress` (blocks auto-migrate!) | Retry `restore_migration_backup()` once file lock/disk issue is cleared; zero data lost |
  | **Step 7 (Post-swap isolated verification fails)** | Replaced file failed v22/manifest check | Verified `safety_backup` + `backup_path` intact | `recovery_failed_post_verify` (blocks startup & auto-migrate!) | Halt fail-closed; report exact mismatch and both intact recovery sources (`backup_path` and `safety_backup`) |
  | **Step 8 (Crash before sentinel updated to `recovered_pending_acknowledgment`)** | Valid verified v22 `target_path` in place | Verified `safety_backup` + `backup_path` intact | Remains `recovery_in_progress` (blocks auto-migrate!) | Re-running recovery verification confirms `target_path` matches manifest and promotes sentinel cleanly to `recovered_pending_acknowledgment` |

### B. Authoritative Migration Execution Sequence (Exact 12-Step Lock-Before-Backup Order)

> **Authoritative Ordering Guarantee:** `.migration.lock` is ALWAYS acquired **before** pre-flight backup (Step 3 → Step 4 → Step 5 → Step 6 → Step 7), guaranteeing (1) at most one migration process ever runs, (2) no duplicate concurrent backups, (3) atomic non-overwriting backup finalization, (4) migration cannot proceed if backup fails, and (5) any concurrent non-migration writer between Step 5 and Step 6 is caught inside `BEGIN IMMEDIATE` at Step 7 via `PRAGMA data_version` + snapshot equality.

1. **Pre-Check & Recovery-Sentinel Gate (Autocommit):** Assert `conn.in_transaction is False`, `PRAGMA foreign_keys == 1`. Inspect `current = PRAGMA user_version`: if `current == 23`, return `23` immediately (fast path, zero lock, zero backup); if `current > 23`, raise `SchemaTooNewError`. If `<db_dir>/.migration_recovery_state.json` exists with `acknowledged == false` and `blocked_target_version == 23`, refuse automatic re-migration and raise `MigrationRecoveryPendingError` (requiring explicit user acknowledgment/retry).
2. **Parse & Disposable `:memory:` v22 Dry-Run Validation:** Parse `023_accounts_and_devices.sql` via `split_sql_statements()`, initialize a fresh `:memory:` SQLite DB with `001`–`022` (`PRAGMA foreign_keys = ON`), execute every parsed `023` statement individually via `mem_conn.execute(stmt)` inside `BEGIN IMMEDIATE ... COMMIT`, assert `PRAGMA foreign_key_check == []`, `PRAGMA integrity_check == [('ok',)]`, and all expected tables/indexes/14 triggers exist, then discard. *(Zero touch to the user's real DB!)*
3. **Acquire Kernel Exclusive Lockfile (`<db_dir>/.migration.lock`) — FIRST, BEFORE BACKUP:** Open with OS-enforced exclusive lock (non-blocking or short bounded wait). Immediately **re-check `PRAGMA user_version`** after acquiring the lock (if a rival process just completed v23 while we waited, release `.migration.lock` and return `23` cleanly with zero duplicate backup!). If held by an active concurrent migrator past timeout, abort fail-closed. On Windows, the OS kernel automatically releases the lock handle if a process crashes — stale `.migration.lock` files on disk never deadlock future startups because lock ownership is tested via the OS handle, not file existence.
4. **Pre-Flight Health & Full-Gregorian Timestamp Audit (Read-Only, Under Lock):** Assert `PRAGMA integrity_check == [('ok',)]`, `PRAGMA foreign_key_check == []`, and 0 incoming FKs/views/triggers on `game_platform_playtime`. Scan all `game_platform_playtime.synced_at` and `sessions.(started_at, ended_at, last_seen_at)`: fail-closed (releasing `.migration.lock`) before touching the DB if any row is malformed, impossible-calendar, or timezone-naive (listing exact `(table, row_id, column, raw_value)`); queue deterministic UTC-ms normalizations for parseable offset timestamps.
5. **Standalone Verified Backup, Atomic No-Replace Finalization & Pre-Snapshot (File-Backed DBs, Under Lock):** Record `data_version_before = PRAGMA data_version` and pre-migration snapshot (core row counts + `game_platform_playtime` `SUM` & sorted normalized tuples); execute Section 6A backup, isolated read-only verification, atomic no-replace finalization (`_atomic_move_no_replace`), and paired `.manifest.json` creation. Any failure aborts fail-closed and releases `.migration.lock` without modifying the original DB.
6. **Open Atomic Transaction Boundary (Under Lock):** `conn.execute("BEGIN IMMEDIATE")`. *(Takes SQLite's RESERVED write lock up front so no other connection can write between Step 6 and Step 10.)*
7. **Concurrent-Writer Staleness Check + Queued Timestamp Normalization (Inside `BEGIN IMMEDIATE`):** Re-check `PRAGMA data_version == data_version_before` AND recompute core row counts + `game_platform_playtime` `SUM` & sorted tuples against the verified backup snapshot. If **anything** changed between Step 5 and Step 6 (e.g., a non-migration background writer committed a session heartbeat), immediately `ROLLBACK`, release `.migration.lock`, and raise `MigrationConcurrencyError` (verified backup stays safely on disk; retry is safe and lossless!). Otherwise, apply any queued parseable-offset timestamp normalizations to canonical `YYYY-MM-DDTHH:MM:SS.mmmZ`.
8. **Sequential Statement Execution (`conn.execute(stmt)`):** Execute every emitted statement from `split_sql_statements()` one-by-one under `PRAGMA foreign_keys = ON` inside the single `BEGIN IMMEDIATE` transaction (zero `executescript()`!).
9. **Pre-Commit Data, FK & Complete Rebuilt Schema Audit:** Assert `PRAGMA foreign_key_check == []`, exact row counts across all core tables, exact `game_platform_playtime` `SUM` & sorted tuples, 100% of migrated `sessions` have `origin_scope = 'legacy_pre_v23'` (`account_id IS NULL, device_id IS NULL`), 100% of migrated `achievements` have conservative `ownership_origin` (`'account'`/`'standalone'`/`'legacy_unknown'`), 100% of migrated `game_platform_playtime` rows have `NULL` watermarks & `'unknown'` mode, and `sqlite_master` / `PRAGMA` introspection confirms all new tables, indexes, and all **14 triggers**.
10. **Atomic Version Bump & Commit:** `conn.execute("PRAGMA user_version = 23")`; `conn.execute("COMMIT")`.
11. **Post-Commit Verification & Unlock:** Assert `user_version == 23`, `PRAGMA foreign_keys == 1`, `PRAGMA integrity_check == [('ok',)]`, `PRAGMA foreign_key_check == []`; remove any acknowledged `.migration_recovery_state.json`; close/release `.migration.lock`.
12. **Failure & Recovery Behavior (Steps 6–10):** Any exception immediately executes `if conn.in_transaction: conn.execute("ROLLBACK")`, asserts `PRAGMA foreign_keys == 1` in `finally`, releases `.migration.lock`, and raises `MigrationError` while leaving the original database atomically at exact v22 (with the verified `pre_v23_migration_<UTC>.db` + `.manifest.json` preserved on disk).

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

### D. Mandatory SQLite 3.49.1 Independent-Fixture Runtime Verification (`test_achievement_events_immutability_sqlite_3491`)
- **Runtime Confirmed Present:** Python `3.13.5` ships SQLite `3.49.1` in `.venv`.
- **Fixture Isolation Rule (CRITICAL — Zero Shared State Between Cases):**
  - **Every single test case below MUST execute on its own independently initialized fresh database fixture** (running both a fresh `:memory:` connection AND a fresh `tmp_path` WAL database per case, migrated `001`–`023` with `PRAGMA foreign_keys = ON`).
  - No case may reuse a connection or database mutated by an earlier case (preventing Case 6.1's `DELETE FROM games WHERE id = 1` from turning Case 6.2 `A -> B` into a duplicate of Case 6.3 `NULL -> B` or corrupting Case 6.4!).
- **Exact Rev 11 Trigger Under Test (Unmodified):**
  - `achievement_events_game_id_guard`: `BEFORE UPDATE OF game_id ON achievement_events WHEN NEW.game_id IS NOT NULL OR (OLD.game_id IS NOT NULL AND EXISTS (SELECT 1 FROM games WHERE id = OLD.game_id))` → `RAISE(ABORT, ...)`.
  - `achievement_events_immutable_fields`: `BEFORE UPDATE OF idempotency_key, event_type, source, payload, occurred_at, received_at ON achievement_events` → `RAISE(ABORT, ...)`.

| Case | Transition / Target | Independent Initial DB State (Fresh Fixture Per Case) | Exact SQL Operation Performed | Expected Result (Per Rev 11) | Actual Result | Must Pass or Fail? | Why This Proves the Invariant |
|---|---|---|---|---|---|---|---|
| **6.1** | **Parent Deletion Cascade (`A -> NULL`)** | `games`: `(id=1, 'Game A')`, `(id=2, 'Game B')`; `achievement_events`: `(id=10, game_id=1, payload='{"v":1}')` | `DELETE FROM games WHERE id = 1;` | **Succeeds** (0 errors); `games(id=1)` removed; `achievement_events(id=10).game_id` becomes `NULL`; `PRAGMA foreign_key_check == []`; all other columns on `id=10` untouched | `NOT EXECUTED (documentation-only)` | SQL operation **MUST SUCCEED** (test passes iff cascade succeeds) | Proves SQLite 3.49.1 removes parent `games(id=1)` before evaluating `EXISTS(...)` in `achievement_events_game_id_guard`, preserving `ON DELETE SET NULL` without weakening immutability |
| **6.2** | **Reassignment (`A -> B`)** | `games`: `(id=1, 'Game A')`, `(id=2, 'Game B')`; `achievement_events`: `(id=10, game_id=1, payload='{"v":1}')` | `UPDATE achievement_events SET game_id = 2 WHERE id = 10;` | **Rejected** (`sqlite3.IntegrityError` / `ABORT` from `achievement_events_game_id_guard`); `achievement_events(id=10).game_id` remains `1` | `NOT EXECUTED (documentation-only)` | SQL operation **MUST FAIL** (test passes iff `IntegrityError` raised) | Proves an existing non-NULL event cannot be arbitrarily reassigned from game A to game B while both games exist |
| **6.3** | **Retroactive Assignment (`NULL -> B`)** | `games`: `(id=1, 'Game A')`, `(id=2, 'Game B')`; `achievement_events`: `(id=11, game_id=NULL, payload='{"v":2}')` | `UPDATE achievement_events SET game_id = 2 WHERE id = 11;` | **Rejected** (`sqlite3.IntegrityError` / `ABORT` from `achievement_events_game_id_guard`); `achievement_events(id=11).game_id` remains `NULL` | `NOT EXECUTED (documentation-only)` | SQL operation **MUST FAIL** (test passes iff `IntegrityError` raised) | Proves an orphaned or global (`NULL`) historical event cannot be retroactively attached to a game |
| **6.4** | **Manual Unlink (`A -> NULL` While Parent Exists)** | `games`: `(id=1, 'Game A')`, `(id=2, 'Game B')`; `achievement_events`: `(id=10, game_id=1, payload='{"v":1}')` | `UPDATE achievement_events SET game_id = NULL WHERE id = 10;` | **Rejected** (`sqlite3.IntegrityError` / `ABORT` from `achievement_events_game_id_guard`); `achievement_events(id=10).game_id` remains `1` | `NOT EXECUTED (documentation-only)` | SQL operation **MUST FAIL** (test passes iff `IntegrityError` raised) | Proves `game_id -> NULL` is blocked for direct/manual unlinking whenever parent `games(id=1)` still exists — preventing arbitrary orphaning |
| **6.5** | **Null-to-Null No-Op (`NULL -> NULL`)** | `games`: `(id=1, 'Game A')`; `achievement_events`: `(id=11, game_id=NULL, payload='{"v":2}')` | `UPDATE achievement_events SET game_id = NULL WHERE id = 11;` | **Permitted No-Op** (0 errors; `NEW.game_id IS NOT NULL` is false and `OLD.game_id IS NOT NULL` is false); `achievement_events(id=11).game_id` remains `NULL`, all other columns untouched | `NOT EXECUTED (documentation-only)` | SQL operation **MUST SUCCEED AS NO-OP** (test passes iff row remains `NULL` unchanged) | Proves `NULL -> NULL` performs zero mutation and matches Rev 11's exact `WHEN` predicate without triggering spurious failures on idempotent NULL writes |
| **6.6** | **Immutable Historical Columns (6 Sub-Cases)** | 6 fresh DBs (one per column): `games(id=1)`; `achievement_events(id=10, game_id=1, ...)` | 6 independent `UPDATE achievement_events SET <col> = <new_val> WHERE id = 10` for `idempotency_key`, `event_type`, `source`, `payload`, `occurred_at`, `received_at` | All 6 **Rejected** (`sqlite3.IntegrityError` / `ABORT` from `achievement_events_immutable_fields`); every column retains original value | `NOT EXECUTED (documentation-only)` | All 6 SQL operations **MUST FAIL** (test passes iff all 6 raise `IntegrityError`) | Proves all non-`game_id` historical event fields are strictly immutable directly at the SQLite layer |

- **HARD STOP & Fail-Closed Fallback Contract:** Implementation **MUST NOT proceed beyond Phase 2's runtime gate** if Cases 6.1–6.6 cannot independently establish every expected outcome above on SQLite 3.49.1. Specifically, if Case 6.1 (`DELETE FROM games WHERE id = 1`) is unexpectedly aborted by `achievement_events_game_id_guard` under SQLite 3.49.1 (because SQLite fires the child `BEFORE UPDATE` trigger before deleting the parent row), **halt immediately** — do NOT weaken `achievement_events_game_id_guard`! Replace the cascade check with a SQLite-verified cascade-context mechanism (e.g., an internal `BEFORE DELETE ON games` / `AFTER DELETE ON games` guard flag checked inside `achievement_events_game_id_guard`, re-verified across all 6 independent cases) and present the Rev 11 addendum for explicit user approval before resuming.

### E. Rollback Strategy (Zero Silent Data Discard, Zero Re-Migration Loop)
- **During Migration (Pre-Commit):** SQLite rolls back the entire `BEGIN IMMEDIATE` transaction atomically; `PRAGMA user_version` stays `22`, `PRAGMA foreign_keys` remains `1`, `.migration.lock` is released, and the verified `pre_v23_migration_<UTC>.db` + `.manifest.json` remain intact on disk.
- **After Migration (Post-Commit Recovery to Verified v22):** Never drop v23 tables in-place, never silently discard post-v23 data, never move `target_path` as a substitute for copying it, and **never** call normal `restore_database(..., auto_migrate=True)` (which would immediately re-trigger v23!). Instead, stop all app processes and invoke dedicated **`restore_migration_backup(backup_path, live_db_path, expected_version=22)`** (Section 6A), which leaves `live_db_path` untouched while creating & independently verifying a separate safety copy (online backup API primary; raw forensic WAL/SHM bundle only for corrupt targets), builds & independently verifies a staged `.restore-tmp` v22 DB (`auto_migrate=False`), writes the pre-swap `recovery_in_progress` sentinel, cleanly removes stale `-wal`/`-shm` sidecars, replaces `live_db_path` via `MoveFileExW(..., MOVEFILE_REPLACE_EXISTING | MOVEFILE_WRITE_THROUGH)` / `os.replace()`, re-verifies `live_db_path` in isolation (`integrity_check`, `foreign_key_check`, `user_version == 22`, manifest parity), and finalizes `.migration_recovery_state.json` (`recovered_pending_acknowledgment`, `acknowledged: false`).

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
| 10 | **Achievement Event Immutability & SQLite 3.49.1 Trigger Gate** | `test_achievement_events_immutability_sqlite_3491` **[NEW][RUNTIME-SQLITE-3.49.1][DEFERRED-UNTIL-AUTH]** + updated `test_record_event_deduplicates_by_idempotency_key` **[EXISTING-UPDATE]** | Mandatory independent-fixture runtime gate proving SQLite 3.49.1 `ON DELETE SET NULL` trigger order + all 5 `game_id` transitions + 6 immutable fields + `EventIdempotencyConflictError` | Independent fresh SQLite 3.49.1 DB per case (Cases 6.1–6.6 in Section 6D, `PRAGMA foreign_keys = ON`); identical-retry vs. conflicting-retry (`game_id`, `event_type`, `source`, canonical `payload`) fixtures | Case 6.1 parent delete cascades `1 -> NULL`; Cases 6.2 (`1->2`), 6.3 (`NULL->2`), 6.4 (`1->NULL` while parent exists), and 6.6 (all 6 fields) raise `IntegrityError`; Case 6.5 (`NULL->NULL`) is harmless no-op; identical retry returns `(id, False)` and conflicting retry raises `EventIdempotencyConflictError` | Any shared-fixture contamination, Case 6.1 aborted (**HARD STOP + Section 6D fallback!**), any forbidden edit succeeds, or conflicting retry silently accepted |
| 11 | **Gregorian Timestamps** | `test_canonical_utc_timestamp_gregorian_enforcement` **[NEW][RUNTIME-SQLITE-3.49.1][DEFERRED-UNTIL-AUTH]** | Verify SQLite `CHECK`s, `sessions` triggers, and `timeutil.py` reject impossible dates | Feb 30, leap (`2024`, `2000`) & non-leap (`2026`, `1900`, `2100`) Feb 29, Apr 31, month `00`/`13`, day `00`/`32`, `HH=24`, `mm/ss=60`, year `0000`/`0001`/`9999`/`10000`, naive/offset strings | All invalid rejected directly by SQLite and Python; all valid accepted; migration normalizes offsets and aborts on naive/impossible | Any impossible date accepted or naive timestamp guessed |
| 12 | **SQL Statement Splitting** | `test_split_sql_statements_rev10_triggers_and_case_nesting` **[NEW][RUNTIME-SQLITE-3.49.1][DEFERRED-UNTIL-AUTH]** | Verify Rev 11 Section 10.2 splitter on real `023` DDL & edge cases | Actual `023_accounts_and_devices.sql` (all 14 triggers incl. nested Gregorian `CASE`), comments between `CREATE`/`TRIGGER`/`BEGIN`, all 4 quote forms, multi-stmt line, unterminated fixtures | All 14 triggers emitted 1× each, 0 splits at `CASE END`, unterminated fail closed, all pass `complete_statement()`, individual `:memory:` v22 execution succeeds | Trigger split in half, comment breaks trigger detection, or unterminated SQL passes |
| 13 | **Backup Integrity, Atomic Collision & Dedicated Recovery** | `test_backup_portable.py` **[EXISTING]** + `test_migration_backup_collision_concurrency_and_v22_recovery` **[NEW][DEFERRED-UNTIL-AUTH]** + Section 7B Recovery Failure-Injection Suite **[NEW][DEFERRED-UNTIL-AUTH]** | Verify standalone read-only backup, fail-closed read-only dir, atomic no-replace filename collisions, concurrent backup creation, non-destructive safety-copy preservation, staged restore + WAL/SHM handling, and dedicated v22 recovery without re-migration loop | Live WAL DB + read-only target dir + pre-existing colliding UTC filename + two concurrent backup workers hitting the same timestamp + full Section 7B recovery failure-injection matrix | Valid backup + `.manifest.json` pass isolated read-only check; read-only dir aborts with 4-part error; filename collisions & concurrent workers produce distinct non-overwriting files via `_atomic_move_no_replace()`; `restore_migration_backup()` leaves original target intact during safety copy, removes stale WAL/SHM safely, leaves `user_version == 22`, matches manifest, and pauses automatic startup migration until acknowledged | Overwritten backup, moving/deleting target during safety copy, stale WAL corrupting v22 DB, or `restore_migration_backup()` looping back into v23 |
| 14 | **Interrupted Migration Recovery** | `test_failed_migration_rolls_back` **[EXISTING]** + `test_v23_mid_migration_failure_atomic_rollback` **[NEW][RUNTIME-SQLITE-3.49.1][DEFERRED-UNTIL-AUTH]** | Verify crash/error mid-`023` leaves exact v22 | Fault-injected statement midway through `023` after table rebuild / trigger creation | Rolls back atomically to `user_version == 22`, original rows intact, `foreign_keys == 1`, lockfile released, backup + manifest preserved | Partial v23 schema left behind or lockfile stuck |
| 15 | **Repeated Migration Attempts** | `test_migrate_is_idempotent` **[EXISTING-UPDATE][DEFERRED-UNTIL-AUTH]** | Verify repeated `migrate()` calls are safe no-ops | Migrated v23 DB called with `migrate(conn)` 3× | Returns `23` immediately (fast path before lock), creates 0 duplicate backups, mutates 0 rows | Error or duplicate backup on already-v23 DB |
| 16 | **Concurrent Database Access** | `test_concurrent_migration_lock_and_staleness_check` **[NEW][RUNTIME-SQLITE-3.49.1][DEFERRED-UNTIL-AUTH]** | Verify lock-before-backup serialization + `data_version` staleness abort | Two threads/processes calling `open_database()` on v22 DB simultaneously; concurrent non-migration writer mutating DB between Step 5 backup and Step 6 `BEGIN IMMEDIATE` | Lock-before-backup ensures only ONE backup is created and waiting thread sees v23 cleanly after lock release; stale pre-`BEGIN IMMEDIATE` write triggers `MigrationConcurrencyError` + rollback | Deadlock, duplicate migration/backup, or backup-vs-migrated state drift |
| 17 | **Portable-Mode Compatibility** | `test_portable_bundle.py` **[EXISTING]** + `test_portable_usb_two_pcs_distinct_devices` **[NEW][DEFERRED-UNTIL-AUTH]** | Verify USB portable bundle creates distinct `device_id`s per host PC and migrates older portable folders cleanly | Two mocked `%LOCALAPPDATA%` dirs sharing one `<portable_root>/data/tracker.db`; `import_portable_data()` from v22 portable folder | Two distinct `devices` rows recorded; `local_device_id.json` stays host-local; v22 import upgrades cleanly to v23 | Same `device_id` shared across PCs or secrets/device file copied into USB `data/` |
| 18 | **Game Merge Compatibility** | `test_registry.py` **[EXISTING]** + `test_merge_games_v23_provenance_and_playtime` **[NEW][RUNTIME-SQLITE-3.49.1][DEFERRED-UNTIL-AUTH]** | Verify `registry.py:merge_games()` works cleanly under v23 triggers & multi-account schema | Two duplicate games with `achievement_events`, multi-account achievements, and multi-device playtime | Merges cleanly with 0 `IntegrityError` / `OperationalError`, zero dropped playtime, zero cross-account achievement collision | Crash on `achievement_events_game_id_guard` or silent playtime loss |

### 7B. Dedicated Recovery Failure-Injection Test Matrix *(All `[NEW][DEFERRED-UNTIL-AUTH]`)*

| # | Recovery Test Case | Injected Fault / Scenario | Setup | Expected Result | Failure Condition |
|---|---|---|---|---|---|
| **R1** | `test_recovery_safety_copy_preserves_target_in_place` | Normal recovery with existing active WAL `target_path` | Populated WAL DB (`tracker.db` + `-wal` + `-shm`) + verified v22 backup + manifest | Safety copy created via `conn.backup()` into temp, verified independently (`integrity_check`, `fk_check`, `user_version`, counts, playtime sum), finalized via `_atomic_move_no_replace()`; `target_path` verified untouched at its original path right up until Step 6 swap | `target_path` moved/deleted during Step 3, or uncheckpointed WAL frames missing from safety copy |
| **R2** | `test_recovery_safety_copy_corrupt_target_forensic_fallback` | Corrupt/unopenable `target_path` (`allow_corrupt_target_forensic_copy=False` vs. `True`) | Truncated/corrupt `tracker.db` + `-wal` + `-shm` | With flag `False`: fails closed, `target_path` untouched. With flag `True`: preserves `.db` + `-wal` + `-shm` byte-for-byte in exclusive `os.mkdir` `pre_recovery_raw_<UTC>/` with SHA-256 `forensic_manifest.json` (`sqlite_integrity_verified: false`), then completes verified v22 restore | Silent overwrite of corrupt DB without forensic bundle, or claiming raw copy passed SQLite verification |
| **R3** | `test_recovery_fails_at_step2_invalid_backup` | Corrupt or wrong-version (`user_version != 22`) backup file | Existing `target_path` + corrupted or v21/v23 backup file | Aborts at Step 2 before creating safety copy or touching `target_path`; lock released | Safety copy created unnecessarily or `target_path` touched |
| **R4** | `test_recovery_fails_at_step3_safety_copy_error` | Fault injected during `conn.backup()` or safety-copy verification | Existing `target_path` + injected I/O or integrity error in Step 3 | Partial `.tmp` removed, `target_path` & WAL/SHM completely untouched in place, lock released, no sentinel written | `target_path` moved, modified, or missing |
| **R5** | `test_recovery_fails_at_step4_staged_restore_error` | Fault injected during `.restore-tmp` creation or manifest count mismatch | Existing `target_path` + tampered manifest / injected error in Step 4 | Verified `safety_backup` remains intact, `.restore-tmp` removed, `target_path` & WAL/SHM completely untouched in place, lock released | Unverified staged file swapped onto `target_path` |
| **R6** | `test_recovery_fails_at_step6a_sharing_violation_or_wal_locked` | Simulated Windows `ERROR_SHARING_VIOLATION` on `target_path` or locked `-wal`/`-shm` | Open handle held on `target_path` or `-wal` during Step 6a | Aborts cleanly BEFORE replacing `target_path`; verified `safety_backup` & `backup_path` intact; sentinel blocks auto-migration | Stale `-wal` left paired with replaced v22 `target_path`! |
| **R7** | `test_recovery_fails_at_step6c_swap_error` | Fault injected in `MoveFileExW` / `os.replace` | Verified `safety_backup` + verified `.restore-tmp` + pre-swap sentinel on disk; swap raises `OSError` | Sentinel stays `recovery_in_progress` (blocking startup auto-migrate); both `safety_backup` and `backup_path` remain intact and restorable on retry | Silent corruption or automatic startup migration on incomplete swap |
| **R8** | `test_recovery_fails_at_step7_post_swap_verify` | Fault injected in post-swap isolated verification | Swap completes, then post-swap verifier detects mismatch | Sentinel transitions to `recovery_failed_post_verify`; startup refuses normal open & auto-migrate; reports both intact `backup_path` and `safety_backup` | App boots into broken DB or runs v23 migration |
| **R9** | `test_recovery_interrupted_in_progress_resume` | Simulated crash immediately after Step 5 (`recovery_in_progress`) or mid-Step 6b | `.migration_recovery_state.json` left in `recovery_in_progress` | Next `open_database()` refuses automatic migration (`MigrationRecoveryPendingError`); re-running `restore_migration_backup()` cleanly completes v22 restore and promotes sentinel to `recovered_pending_acknowledgment` | Startup ignores sentinel and runs v23 |
| **R10** | `test_recovery_existing_target_filename_collisions_and_concurrency` | Pre-existing `pre_recovery_safety_<UTC>.db` + two concurrent recovery attempts | Colliding safety filename + two processes invoking `restore_migration_backup()` simultaneously | Second process blocked cleanly by `.migration.lock`; colliding filename gets `-1` via `_atomic_move_no_replace()` with zero overwrites | Overwritten safety copy or concurrent race on `target_path` |

---

## 8. Severity-Ranked Risk Register

| Rank | Risk | Severity | Probability | Affected Subsystem | Potential Consequence | Detection Method | Prevention | Recovery Strategy |
|---|---|---|---|---|---|---|---|---|
| **1** | **Silent Playtime Drop or Crash in `registry.py:merge_games()`** | **Critical** | **High** (confirmed in live code!) | `registry.py`, `achievement_events`, `game_platform_playtime` | `UPDATE achievement_events SET game_id = ?` crashes on `achievement_events_game_id_guard`; `ON CONFLICT(game_id, platform)` raises `OperationalError` silently swallowed at line 403 → **irreversible playtime loss** during duplicate merge; `(source, key)` lookup silently merges two different accounts' achievements | Codebase audit (already caught!); `test_merge_games_v23_provenance_and_playtime` | Apply Section 11 Decision A in Phase 4 before shipping v23; remove line 379 `UPDATE achievement_events` and bare `except sqlite3.OperationalError: pass` | Recover via `restore_migration_backup()` if needed; prevent release via Phase 4 gate |
| **2** | **SQLite 3.49.1 `ON DELETE SET NULL` Fires `BEFORE UPDATE` Before Parent Removal** | **Critical** | **Medium** (unverified runtime assumption) | `achievement_events_game_id_guard`, `games` deletion | Deleting a game fails with `IntegrityError` because `EXISTS (SELECT 1 FROM games WHERE id = OLD.game_id)` is still `TRUE` during cascade | Mandatory Phase 2 runtime gate `test_achievement_events_immutability_sqlite_3491` Case 6.1 | Execute Phase 2 runtime gate on exact SQLite 3.49.1 before Phase 3 | Halt & apply Section 9.2 fail-closed fallback (cascade-context guard) without weakening `game_id` protection |
| **3** | **Migration Interruption or Concurrent Writer Race (`server` + `monitor` + `tray`)** | **Critical** | **Medium** | `db.py`, `cli.py`, `server.py`, `connector.py` | Half-applied migration, duplicate/overwritten backup, `database is locked` failure, or verified backup diverging from migrated state | `PRAGMA data_version` + pre-commit row-count/sum/FK audit; `test_concurrent_migration_lock_and_staleness_check`; `test_migration_backup_collision_concurrency_and_v22_recovery` | Authoritative lock-before-backup order: acquire kernel `.migration.lock` FIRST (re-checking `user_version`), then create & verify standalone backup with atomic no-replace finalization + manifest, then open single `BEGIN IMMEDIATE` and re-verify `PRAGMA data_version` + snapshot before DDL | Automatic SQLite `ROLLBACK` to v22; if post-commit recovery is ever needed, use dedicated `restore_migration_backup()` (`auto_migrate=False`) + recovery sentinel |
| **4** | **Backup Restoration Triggering an Automatic Re-Migration Loop** | **Critical** | **High** (confirmed in live `backup.py:144`!) | `backup.py`, `db.py`, startup (`cli.py`, `server.py`, `tray.py`) | Restoring a verified v22 backup after a failed v23 upgrade immediately invokes `migrate(dst_conn)` or re-runs v23 on next startup, trapping the user out of verified v22 recovery | Codebase audit (already caught!); `test_migration_backup_collision_concurrency_and_v22_recovery` | Separate normal `restore_database(..., auto_migrate=True)` from dedicated `restore_migration_backup(..., auto_migrate=False)` that verifies `user_version == 22` + manifest and writes `.migration_recovery_state.json` (`acknowledged: false`) until explicitly acknowledged | Run `restore_migration_backup()` to establish verified v22 state; acknowledge recovery only once the underlying issue is fixed |
| **5** | **Write-Path Crash After v23 Trigger Activation** | **High** | **High** (if phased out of order) | `sessions.py`, `unlocks.py`, `adapters/valorant.py`, `playtime.py` | Live session polling, Valorant sync, or playtime sync crashes on `sessions_origin_scope_insert`, `achievements_ownership_origin_insert`, or `ON CONFLICT(game_id, platform)` | Full existing + new test suite run in Phase 4–6 before Phase 9 rehearsal | Never migrate real DB until Phases 1–8 are complete; route all inserts through central provenance-aware helpers | Recover to v22 via `restore_migration_backup()` if discovered post-release; blocked by Phase 4–8 CI gate |
| **6** | **Incorrect Identity Attribution (PersonaName Heuristic or Premature Backfill)** | **High** | **Medium** | `accounts.py`, `discovery.py`, `steam_local.py`, `server.py` | One Steam user's history permanently fused into another user's account; legacy v22 data fabricated onto wrong account | `test_steam_zero_heuristic_linking`, `test_account_identity_states_and_reconciliation`, `ownership_origin` audit | Zero-heuristic exact `SteamID64` matching only; `AccountIdentityConflictError` on mismatch; zero historical backfill during bootstrap | Archive mislinked account or recover via `restore_migration_backup()`; immutable `ownership_origin`/`origin_scope` prevents cross-contamination |
| **7** | **Playtime Corruption (Double-Counting Q5/Legacy or Overstated Lower Bound)** | **High** | **Medium** | `playtime.py`, `save_lineage.py`, `friends.py`, `server.py` | Inflated or shrinking playtime totals; copied saves falsely marked `'auto_fresh'` | `test_lower_bound_uncertain_overlapping_multiple_bases`, `test_multi_lineage_standalone_device_detachment`, `test_conservative_auto_fresh_all_13_readers` | Strictly enforce Rev 11 Section 6.2 master formula, Collapse-First $H_{\text{pool}}$, monotonic watermarks, and conservative `'uncertain'` default for all 13 readers | Read-side aggregation is non-destructive and recomputable; monotonic counters protected by trigger + backup |
| **8** | **Legacy Credential Loss on Upgrade** | **Medium** | **High** (caught by audit!) | `credentials.py`, `accounts.py` | Existing users' Steam/PSN/Xbox/RA/Valorant/HoYoLAB keys stop resolving if fallback looks for `AchievementTracker:<provider>:<secret>` instead of live `AchievementTracker:<secret_name>` | Codebase audit (already caught!); credential migration & fallback tests | Implement Decision C: fallback strictly to exact live `AchievementTracker:<secret_name>` keys (`KNOWN_SECRETS`) for migrated `is_default = 1` account only; never delete legacy keys automatically until explicit user cleanup | Non-destructive — legacy OS credentials remain untouched in Windows Credential Manager |
| **9** | **Malformed or Timezone-Naive Timestamps in Real-World Legacy v22 DBs** | **Medium** | **Low–Medium** | `db.py` Migration Step 4, `timeutil.py` | Migration aborts fail-closed on a real user's DB containing an older non-canonical/naive timestamp | Step 4 read-only timestamp audit + Phase 9 disposable rehearsal on real user DB | Run Phase 9 rehearsal on a backup copy of the real DB first; report exact `(table, row_id, column, raw_value)` on failure | DB remains untouched at v22; provide optional separate user-approved timestamp inspection/repair utility if ever encountered |
| **10** | **Multi-Lineage `detach_standalone` Unique-Index Collision or Incomplete Digest** | **Medium** | **Low** | `devices.py`, `impact_digest.py` | Deleting a device fails mid-transaction or operates on stale DB state | `test_multi_lineage_standalone_device_detachment`, `test_impact_digest_v2_complete_field_sensitivity` | Branch C detached save rows + disjoint `seq_offset` shift + full 10-table + comparison-row `impact_digest_v2` revalidation inside `BEGIN IMMEDIATE` | Atomic `ROLLBACK` on any conflict/stale digest; pre-operation standalone backup preserved |

---

## 9. Rollback and Recovery Plan

1. **Automated Pre-Commit Rollback (Migration or Destructive Lifecycle Failure):**
   - Any SQL, trigger, FK, staleness (`MigrationConcurrencyError`), or audit failure inside `BEGIN IMMEDIATE` executes `ROLLBACK`, verifies `PRAGMA foreign_keys == 1` in `finally`, releases `.migration.lock`, and leaves the database bit-for-bit logically at its prior state (`user_version = 22` for migration; unchanged entities for lifecycle ops).
   - Post-commit OS credential cleanup failure (Outcome C) **never** claims rollback; it reports `{db_committed: True, credentials_cleaned: False, status: "completed_with_pending_credential_cleanup"}` and offers idempotent retry touching OS Credential Manager only.
2. **Dedicated Migration-Failure Recovery to Verified v22 (Non-Destructive Safety Copy, Staged Swap & No Re-Migration Loop):**
   - Pre-migration backup (`pre_v23_migration_<UTC>.db` + paired `.manifest.json`) is a standalone SQLite database produced under `.migration.lock` via `conn.backup()`, verified read-only in isolation, and finalized via `_atomic_move_no_replace()`.
   - Recovery procedure: stop tray/server/monitor → invoke dedicated **`restore_migration_backup(backup_path, live_db_path, expected_version=22)`** (NOT normal `restore_database(..., auto_migrate=True)`!):
     1. Acquires `.migration.lock` and verifies `backup_path` integrity + `user_version == 22` + manifest parity read-only.
     2. Leaves `live_db_path` untouched in place while creating an independently verified safety copy (`conn.backup()` primary → read-only verify → finalize temp copy via `_atomic_move_no_replace()`; or raw forensic `.db`+`-wal`+`-shm` bundle in an exclusive `os.mkdir` dir only for corrupt unopenable targets).
     3. Stages and independently verifies `.restore-tmp` on the same volume (`auto_migrate=False`, `user_version == 22`, manifest parity), then writes pre-swap sentinel (`recovery_in_progress`).
     4. Checks exclusive handle availability on Windows, removes stale `-wal`/`-shm` sidecars, replaces `live_db_path` via `MoveFileExW(..., MOVEFILE_REPLACE_EXISTING | MOVEFILE_WRITE_THROUGH)` (or `os.replace()` + dir `fsync` on POSIX), and re-verifies `live_db_path` read-only in isolation (`integrity_check`, `foreign_key_check`, `user_version == 22`, manifest parity).
     5. Promotes `<db_dir>/.migration_recovery_state.json` to `recovered_pending_acknowledgment` (`acknowledged: false`, `blocked_target_version: 23`) so startup `open_database()` reports the recovery state and does **not** automatically repeat the failed v23 migration — without permanently disabling future migrations once the user explicitly acknowledges recovery or initiates retry.
3. **Code Rollback Compatibility:**
   - Because `SchemaTooNewError` protects older binaries from opening a v23 DB, downgrading the application binary after a live v23 migration requires running `restore_migration_backup()` first (explicitly communicated to the user rather than silently attempting best-effort reads).

---

## 10. Acceptance Criteria (Implementation Complete Definition)

Schema v23 implementation may be considered complete and ready for user-approved live migration **only when ALL of the following are verified**:

1. All 4 Phase 0 decisions in Section 11 (and the 2 flagged minor Rev 11 wording addenda) are explicitly approved by the user prior to coding.
2. `023_accounts_and_devices.sql` matches Rev 11 Section 2.3 (18 tables, full Gregorian `CHECK`s, Branch A/B/C save invariant, all **14 triggers**) — or an explicitly approved Rev 11 addendum if Case 6.1 triggers the Section 6D fallback.
3. `test_achievement_events_immutability_sqlite_3491` (all independent-fixture Cases 6.1–6.6 in Section 6D) **passes on real SQLite 3.49.1** (`PRAGMA foreign_keys = ON`) with zero shared-fixture mutation.
4. `test_split_sql_statements_rev10_triggers_and_case_nesting` passes on actual `023_accounts_and_devices.sql` (including comments between `CREATE`/`TRIGGER`/`BEGIN`, nested Gregorian `CASE`, and disposable `:memory:` v22 execution).
5. Authoritative lock-before-backup migration ordering, atomic no-replace backup/safety-copy finalization (`_atomic_move_no_replace` on temp files only — never moving `target_path` as a copy!), filename-collision/concurrent-backup tests, dedicated `restore_migration_backup()` (`auto_migrate=False`, non-destructive safety copy + staged v22 verification + WAL/SHM cleanup + Windows replacement + post-swap `user_version == 22` & manifest check + `.migration_recovery_state.json` non-looping startup behavior), and all 10 recovery failure-injection tests (Section 7B R1–R10) pass.
6. All 18 test categories in Section 7 pass (existing 349 tests updated cleanly for v23 + all new Rev 11 unit, direct-SQL, migration, concurrency, portable, and backup-recovery tests).
7. Zero `executescript()` calls remain in v23 migration execution; zero `ON CONFLICT(game_id, platform)` or bare `except sqlite3.OperationalError: pass` remain in `playtime.py` / `registry.py`.
8. Phase 9 dry-run rehearsal on a disposable copy of the real user database succeeds with 0 FK errors, exact row counts, exact playtime sum preservation, and verified dedicated `restore_migration_backup()` v22 recovery.
9. Zero secrets appear in SQLite, `export_snapshot()`, `friends.py`, `local_device_id.json`, logs, or Git.

---

## 11. Proposed Phase 0 Decisions (All Pending User Approval) & Spec-Level Addendum Inventory

All four Phase 0 decisions are drafted below with explicit separation between **Architectural Decisions** and **Implementation Compatibility Requirements**, and transparent identification of any Rev 11 wording addendum requiring separate user approval. **None of Decisions A–D and neither Rev 11 wording addendum is approved yet** (`10-schema-v23-proposal-rev11.md` remains completely untouched).

### Decision A — Achievement-Event Immutability During Game Merges *(Architectural Decision — **PENDING USER APPROVAL**; Preserves Rev 11 Unchanged)*
- **Live Finding:** `registry.py:379` runs `UPDATE achievement_events SET game_id = target_id WHERE game_id = source_id` before deleting `source_id`, which directly violates Rev 11's `achievement_events_game_id_guard` (`A -> B` forbidden). In addition, `registry.py:390` uses `ON CONFLICT(game_id, platform)` inside `except sqlite3.OperationalError: pass` (silent playtime loss), and `registry.py:439` matches achievements on `(game_id, source, key)` without `(ownership_origin, account_id, device_id)`.
- **Recommended Resolution:**
  1. **Remove line 379's `UPDATE achievement_events SET game_id = ...`** so deleting `source_id` cleanly triggers SQLite's `ON DELETE SET NULL` (`achievement_events.game_id: source_id -> NULL`), strictly preserving Rev 11's historical event immutability with zero silent event reassignment!
  2. Replace line 390's `ON CONFLICT(game_id, platform)` with identity-scoped `game_platform_playtime` merge logic (removing the bare `except sqlite3.OperationalError: pass`).
  3. Update line 439's achievement merge lookup to match strictly by full `(game_id, source, ownership_origin, ifnull(account_id, 0), ifnull(device_id, 0), key)` so two distinct accounts' or devices' achievements are never merged together.
- **Documented Consequences for Game Deletion & Merging:**
  - Deleting a game or merging `source_id -> target_id` leaves raw `achievement_events` rows completely immutable with `game_id = NULL` (truthfully recording that the deleted `source_id` no longer exists).
  - Every `achievement_unlocks` row moved onto `target_id` keeps its intact `event_id` FK pointing to the immutable original `achievement_events` row, preserving the full unlock-to-event audit trail.
  - Queries filtering `achievement_events WHERE game_id = target_id` directly will not return pre-merge `source_id` events unless joined through `achievement_unlocks.event_id`, which is the honest historical behavior.
- **Rev 11 Spec Change Required?** **NO** — preserves Rev 11 100% unchanged!

### Decision B — Consistent Backup Destination Policy *(Implementation Compatibility Requirement — **PENDING USER APPROVAL** + Minor Rev 11 Section 10.1 Wording Addendum **PENDING USER APPROVAL**)*
- **Live Codebase Verification:** `paths.py:60-73` returns `<portable_root>/data/backups/` in portable mode and `%LOCALAPPDATA%\AchievementTracker\backups\` in installed mode; `portable.py:130-140` (`PORTABLE-README.txt`) explicitly guarantees *"ALL tracker data (tracker.db, backups, and cached icons) stays inside the `data\` folder"*; `.gitignore` line 24 excludes `backups/`.
- **Proposed Policy (Writable, Predictable, Never Inside Read-Only Executable Install Directory — Pending Explicit User Approval):**
  - **Development checkout** (`pyproject.toml` present, no `portable.flag`): **`<project_root>/backups/`**
  - **Portable installation** (`portable.flag` present): **`<portable_root>/data/backups/`**
  - **Installed Windows application** (packaged Setup Wizard in `%LOCALAPPDATA%\Programs\AchievementTracker`, no `portable.flag`): **`%LOCALAPPDATA%\AchievementTracker\backups\`**
- **Rev 11 Spec Wording Difference (Explicitly PENDING USER APPROVAL — Rev 11 Untouched):** `10-schema-v23-proposal-rev11.md` Section 10.1 wrote `<portable_root>/backups/` instead of `<portable_root>/data/backups/`. This 1-line documentation addendum is NOT treated as approved and requires explicit user approval before implementation; `10-schema-v23-proposal-rev11.md` remains untouched.

### Decision C — Legacy Credential Fallback & Post-Commit Cleanup *(Implementation Compatibility Requirement — **PENDING USER APPROVAL** + Minor Rev 11 Section 3.4 Wording Addendum **PENDING USER APPROVAL**)*
- **Live Codebase Verification:** `credentials.py:19-30, 114` uses `TARGET_PREFIX = "AchievementTracker:"` and `KNOWN_SECRETS` keys (`steam_api_key`, `ra_api_key`, `psn_npsso`, `valorant_api_key`, `hoyolab_ltuid`, `hoyolab_ltoken`, `xbox_api_key`) → exact live Windows Credential Manager target names are **`AchievementTracker:<secret_name>`** (e.g., `AchievementTracker:steam_api_key`, `AchievementTracker:psn_npsso`).
- **Proposed Contract (Zero Invented Legacy Formats — Pending Explicit User Approval):**
  - **New namespaced key format:** `AchievementTracker:acct:<credential_namespace>:<secret_name>`
  - **Legacy read fallback:** Exact live `AchievementTracker:<secret_name>` (never `AchievementTracker:<provider>:<secret_name>`).
  - **Permitted fallback conditions:** Permitted **ONLY** when reading credentials for an account with `is_default = 1` that was migrated/bootstrapped from legacy v22 and has no namespaced entry written yet; **FORBIDDEN** for secondary/non-default accounts or newly added multi-account entries (preventing Account #2 from silently authenticating with Account #1's legacy key!).
  - **Post-commit cleanup behavior:** Runs strictly **after** DB `COMMIT` (Outcomes A/B/C): deletes all `AchievementTracker:acct:<credential_namespace>:*` entries for the detached/purged account, and deletes legacy `AchievementTracker:<secret_name>` ONLY when detaching/purging that legacy default account and confirming no other account uses it.
  - **Retry behavior after partial cleanup failure (Outcome C):** Reports `{db_committed: True, credentials_cleaned: False, status: "completed_with_pending_credential_cleanup", pending_credential_namespace: "<ns>", cleanup_error: "<err>"}` (never claiming DB rollback!) and provides an idempotent **Retry Credential Cleanup** action touching OS Credential Manager ONLY (zero DB writes).
- **Rev 11 Spec Wording Difference (Explicitly PENDING USER APPROVAL — Rev 11 Untouched):** `10-schema-v23-proposal-rev11.md` Section 3.4 wrote `AchievementTracker:<provider>:<secret_name>` as shorthand; clarifying fallback to the real live format `AchievementTracker:<secret_name>` is NOT treated as approved and requires explicit user approval before implementation; `10-schema-v23-proposal-rev11.md` remains untouched.

### Decision D — Idempotency Conflict Test Update *(Implementation Compatibility Requirement — **PENDING USER APPROVAL**; Enforces Rev 11 Section 9.2 Unchanged)*
- **Live Codebase Verification:** `tests/test_db.py:213-224` (`test_record_event_deduplicates_by_idempotency_key`) currently inserts `payload={"n": 1}` then retries the same `idempotency_key` with `payload={"n": 2}` and asserts `(first[0], False)`.
- **Required Update (Directly Enforcing Rev 11 Section 9.2):**
  - Update `test_record_event_deduplicates_by_idempotency_key` to explicitly verify **both** distinct paths:
    1. **Identical retry:** exact same `(idempotency_key, game_id, event_type, source, canonical_json(payload))` (including semantically identical JSON with reordered keys like `{"b": 2, "a": 1}` vs. `{"a": 1, "b": 2}`) → safely deduplicated, returning `(first_id, False)` with stored row untouched.
    2. **Conflicting retry:** same `idempotency_key` with ANY mismatch in `game_id`, `event_type`, `source`, or `canonical_json(payload)` (e.g. `{"n": 2}` vs. `{"n": 1}`) → **raises `EventIdempotencyConflictError`** without modifying the stored event row!
  - Update raw v22-style `sessions` / `achievements` inserts in `tests/test_db.py` (lines 146–205) to supply explicit post-v23 `origin_scope`/`ownership_origin` (while moving legacy v22 default verification into dedicated v22→v23 upgrade tests).
- **Rev 11 Spec Change Required?** **NO** — directly implements Rev 11 Section 9.2!

---

## 12. Final Readiness Assessment

| Governance Dimension | Current Status |
|---|---|
| **Documentation Corrections (Correction Passes 1 & 2)** | **COMPLETED** — recovery safety-copy non-destructive procedure, staged v22 restoration + WAL/SHM + Windows swap semantics, crash/failure matrix, 10-case recovery failure-injection matrix (R1–R10), independent SQLite 3.49.1 runtime test fixtures, lock-before-backup ordering, and root repository paths (`10-schema-v23-proposal-rev11.md`, `11-schema-v23-implementation-plan.md`) are reconciled consistently across Sections 1–12. |
| **Implementation Plan (`11-schema-v23-implementation-plan.md`)** | **READY FOR USER APPROVAL** — zero known internal contradictions or safety defects remain. |
| **Phase 0 Decisions (A, B, C, D)** | **PENDING EXPLICIT USER APPROVAL** — none are silently treated as approved. |
| **Rev 11 Wording Addenda (Decision B portable path & Decision C legacy key format)** | **PENDING EXPLICIT USER APPROVAL** — `10-schema-v23-proposal-rev11.md` remains completely untouched. |
| **Implementation Authorization** | **NOT YET AUTHORIZED** — no Phase 0 or Phase 1–9 implementation work may start until explicit user approval is granted. |

- **Strict Non-Modification & Non-Execution Confirmation:**
  - **Achievement Tracker Application Repository:** Completely untouched (zero source code, SQL migrations, tests, databases, dependencies, commits, pushes, or deployments).
  - **Schema Proposals Documentation Repository (`Dolphiny-1412/achievement-tracker-schema-proposals`):** Only `11-schema-v23-implementation-plan.md` updated; `10-schema-v23-proposal-rev11.md` and earlier revisions (`04`–`09`) remain completely untouched.
