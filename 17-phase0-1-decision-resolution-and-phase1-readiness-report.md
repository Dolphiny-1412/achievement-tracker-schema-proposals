# Achievement Tracker — Phase 0.1 Decision Resolution and Phase 1 Readiness Report

> **Governance Status:** Documentation & Analysis **ONLY**.
> - **Verified Docs Baseline (`Dolphiny-1412/achievement-tracker-schema-proposals`):** `main` at `0f3626876a6568f2b164f79a2073fb877e57fc1f` prior to adding this document.
> - **Repository Filename Reconciliation (Verified):** The actual files on `main` are `10-schema-v23-proposal-rev11.md`, `11-schema-v23-implementation-plan.md`, `12-schema-v23-phase0-decision-review.md`, `13-schema-v23-phase0-closure-and-phase1-readiness.md`, `14-schema-v23-phase0-final-decision-packet.md`, `15-local-remote-repository-reconciliation-audit.md`, and `16-phase0-decision-and-publication-readiness-report.md` (note: earlier draft prompt titles `12-schema-v23-implementation-plan-review.md`, `13-schema-v23-implementation-plan-corrections.md`, and `14-phase0-final-decision-packet.md` do not exist as filenames in the repo).
> - **All Six Approval Items & Three Nuances:** **PENDING EXPLICIT USER APPROVAL** (no recommendation is treated as approval).
> - **Phase 1 Implementation, Rev 11 Editing, & Application Publication:** **NOT AUTHORIZED / NOT STARTED**. Live SQLite database verified untouched at **`PRAGMA user_version = 22`**.

---

## 1. Completed Decision Register (All 9 Items)

Every item below is independently evaluated with verified source-code evidence. **Every item remains PENDING EXPLICIT USER APPROVAL.**

---

### DECISION A — Achievement-Event Immutability During Game Merges
- **Status:** `PENDING USER APPROVAL` *(Recommended)*
- **Problem:** Merging duplicate games in `registry.py:merge_games()` currently rewrites `achievement_events.game_id` (`source_id -> target_id`), violating Rev 11's `achievement_events_game_id_guard` trigger (`A -> B` forbidden). In the same function, `game_platform_playtime` uses `ON CONFLICT(game_id, platform)` inside a bare `except sqlite3.OperationalError: pass` (causing silent playtime loss under v23), and `achievements` matches on `(game_id, source, key)` without ownership identity (risking cross-account achievement collapse).
- **Current Implementation (Verified in `src/achievement_tracker/registry.py`):**
  - Line `379`: `UPDATE achievement_events SET game_id = ? WHERE game_id = ?` (`target_id, source_id`).
  - Lines `390–404`: `INSERT INTO game_platform_playtime (...) ON CONFLICT(game_id, platform)` wrapped in `except sqlite3.OperationalError: pass`.
  - Line `439`: `SELECT id FROM achievements WHERE game_id = ? AND source = ? AND key = ?`.
  - Lines `531–556`: Moves `achievement_unlocks` to `dst_aid` (retaining `event_id`), or keeps earlier `unlocked_at` and deletes duplicate unlock row.
- **Proposed Behavior:**
  1. Remove line `379`'s `UPDATE achievement_events SET game_id = ?` so `DELETE FROM games WHERE id = source_id` invokes SQLite's `REFERENCES games(id) ON DELETE SET NULL` (`game_id: source_id -> NULL`).
  2. Replace lines `390–404` with identity-scoped `game_platform_playtime` merge logic and remove the bare `except sqlite3.OperationalError: pass`.
  3. Update line `439` to match strictly on `(game_id, source, ownership_origin, ifnull(account_id, 0), ifnull(device_id, 0), key)`.
- **Compatibility Risks:**
  - *Unlock-backed events:* Zero visibility loss — UI, Timeline, and `/api/v1/events` read `achievement_unlocks` joined with `achievements` (`unlocks.py:755-765`), and every surviving unlock retains its intact `event_id` FK.
  - *Non-unlock `custom_event` rows (`unlocks.py:244-256`):* Setting `game_id = NULL` permanently removes the SQL FK back to `target_id`; rows remain in `achievement_events` and JSON exports (`backup.py:257`) with `"game_id": null` but are not returned by `WHERE game_id = target_id` unless game metadata is inside `payload`.
  - *Runtime dependency:* Relies on SQLite 3.49.1 firing `ON DELETE SET NULL` cleanly without `achievement_events_game_id_guard` rejecting Case 6.1 (unverified statically; gated by Phase 2 hard-stop runtime test + Rev 11 Section 9.2 fail-closed cascade-flag fallback).
- **Affected Source Files:** `src/achievement_tracker/registry.py` (Phase 4).
- **Required Tests:** `test_achievement_events_immutability_sqlite_3491` (Cases 6.1–6.6 on independent SQLite 3.49.1 fixtures), `test_merge_games_v23_provenance_and_playtime`.
- **Alternatives:**
  1. *Merge-scoped trigger bypass allowing `A -> B`:* Weakens Rev 11 immutability and rewrites provenance.
  2. *Soft-deleted game tombstones (`games.merged_into_game_id`):* Preserves `game_id` on non-unlock custom events but adds new schema columns and app-wide query filters outside Rev 11 scope.
- **Recommendation & Technical Reasoning:** **Recommend APPROVE.** Preserves Rev 11 unchanged, eliminates silent v23 playtime loss and cross-account achievement collision, and verified live code has zero readers querying `achievement_events WHERE game_id = ?`.
- **Exact Approval Required:** Explicit **Approve / Reject / Modify** on Decision A (acknowledging the non-unlock `custom_event` `game_id -> NULL` tradeoff).

---

### DECISION B — Backup Destinations
- **Status:** `PENDING USER APPROVAL` *(Recommended, paired with Nuance 1 & Addendum B)*
- **Problem:** Live `paths.py` has no `migration_backups_dir()` and does not distinguish development checkouts (`<project_root>/backups/`) from installed builds (`%LOCALAPPDATA%\AchievementTracker\backups\`), while Rev 11 Section 10.1 wrote `<portable_root>/backups/` instead of `paths.py`'s actual `<portable_root>/data/backups/`.
- **Current Implementation (Verified in `paths.py:60-73`, `portable.py:131-134`, `installer.py:11-15`, `.gitignore:24`):**
  - `default_data_dir()` returns `<app_root>/data` if `portable.flag` exists, else `%LOCALAPPDATA%\AchievementTracker` on Windows.
  - `default_backups_dir()` returns `default_data_dir() / "backups"`.
  - `PORTABLE-README.txt` guarantees *"ALL tracker data (tracker.db, backups, and cached icons) stays inside the `data\` folder."*
  - `installer.py` installs executables to `%LOCALAPPDATA%\Programs\AchievementTracker` (replaced on upgrade) while preserving `%LOCALAPPDATA%\AchievementTracker`.
  - `.gitignore` line 24 excludes `backups/`.
- **Proposed Behavior:** Add `migration_backups_dir()` resolving strictly by deployment root:
  - **Portable** (`portable.flag` present): `<portable_root>/data/backups/`
  - **Development** (`pyproject.toml` present, not frozen, no `portable.flag`): `<project_root>/backups/`
  - **Installed** (packaged app, no `portable.flag`): `%LOCALAPPDATA%\AchievementTracker\backups\`
  - Never write into the executable installation directory; fail closed with Rev 11's 4-part error if destination is unwritable.
- **Compatibility Risks:** Existing v22 backups remain untouched in Portable and Installed modes. In Dev mode without `portable.flag`, `default_backups_dir()` resolves to `%LOCALAPPDATA%\AchievementTracker\backups\` while `migration_backups_dir()` resolves to `<project_root>/backups/` (clarified by Nuance 1).
- **Affected Source Files:** `src/achievement_tracker/paths.py`, `src/achievement_tracker/backup.py` (Phase 1).
- **Required Tests:** `test_migration_backups_dir_dev_portable_installed`, `test_migration_backup_readonly_dir_fails_closed_four_part_error`, `test_migration_backup_never_targets_install_dir`, custom `$ACHIEVEMENT_TRACKER_DB` / `override_dir` tests.
- **Alternatives:** (1) Put portable migration backups at `<portable_root>/backups/` (breaks `PORTABLE-README.txt` and USB `data\` self-containment); (2) Always place backups next to DB file even when inside a read-only directory.
- **Recommendation & Technical Reasoning:** **Recommend APPROVE.** Preserves USB portability, avoids read-only install directories, matches `.gitignore`, and enforces strict fail-closed backup creation.
- **Exact Approval Required:** Explicit **Approve / Reject / Modify** on Decision B.

---

### DECISION C — Credential Namespacing, Legacy Fallback & Post-Commit Cleanup
- **Status:** `PENDING USER APPROVAL` *(Recommended, paired with Nuance 2 & Addendum C)*
- **Problem:** v22 stores single-tenant credentials under `AchievementTracker:<secret_name>`. Multi-account v23 needs isolated per-account namespaces without breaking existing users' saved keys, without letting secondary accounts inherit default credentials, and without deleting OS credentials if a SQLite transaction rolls back.
- **Current Implementation (Verified in `src/achievement_tracker/credentials.py:19-31, 109-183`):**
  - `TARGET_PREFIX = "AchievementTracker:"` + `KNOWN_SECRETS` (`steam_api_key`, `ra_api_key`, `psn_npsso`, `valorant_api_key`, `hoyolab_ltuid`, `hoyolab_ltoken`, `xbox_api_key`) -> Windows Credential Manager target names are strictly `AchievementTracker:<secret_name>`.
  - `WindowsCredentialStore` implements `CredReadW`, `CredWriteW`, `CredDeleteW` (not `CredEnumerateW`).
  - `resolve_secret()` checks global process env vars (`STEAM_API_KEY`, etc.) first, then `WindowsCredentialStore.get(name)`.
- **Proposed Behavior:**
  - Store v23 credentials at `AchievementTracker:acct:<credential_namespace>:<secret_name>`.
  - Permit fallback read to exact live `AchievementTracker:<secret_name>` **strictly when `is_default == 1` (migrated default account) and no namespaced key exists yet**; forbid fallback for `is_default == 0`.
  - Delete OS credentials strictly **after** SQLite `COMMIT` under Rev 11's 3-outcome contract:
    - **Outcome A (DB fails before `COMMIT`):** `ROLLBACK`; OS credentials untouched.
    - **Outcome B (DB commits + cleanup succeeds):** Delete `AchievementTracker:acct:<ns>:*` (and legacy `AchievementTracker:<secret_name>` only when detaching/purging that legacy default account and confirming no other account relies on it).
    - **Outcome C (DB commits + cleanup fails):** Return `{db_committed: True, credentials_cleaned: False, status: "completed_with_pending_credential_cleanup", pending_credential_namespace, cleanup_error}` and offer idempotent **Retry Credential Cleanup** (OS Credential Manager only, zero DB writes).
- **Compatibility Risks:** Zero credential breakage for upgrading v22 users; strict isolation for secondary accounts. Note: in Outcome C, deleted accounts' OS credentials remain in Windows Credential Manager until Retry succeeds or manual removal.
- **Affected Source Files:** `src/achievement_tracker/credentials.py` (Phase 3), detach/purge workflows (Phase 7).
- **Required Tests:** `test_legacy_credential_fallback_default_account_only`, `test_secondary_account_never_inherits_default_legacy_credential_or_env_var`, `test_credential_cleanup_three_outcomes`.
- **Alternatives:** (1) Eagerly move/delete legacy credentials inside DB migration (unsafe on rollback); (2) Lazy-copy legacy key into namespace on first read while leaving legacy untouched until explicit cleanup (safe optional enhancement).
- **Recommendation & Technical Reasoning:** **Recommend APPROVE.** Eliminates upgrade credential loss, enforces strict multi-account isolation, and prevents destructive OS credential loss during DB rollback.
- **Exact Approval Required:** Explicit **Approve / Reject / Modify** on Decision C.

---

### DECISION D — Strict Event Idempotency & Caller Compatibility
- **Status:** `PENDING USER APPROVAL` *(Recommended, strictly paired with Nuance 3)*
- **Problem:** Live `events.py:record_event()` silently accepts differing payloads under a reused `idempotency_key` (violating Rev 11 Section 9.2), and `tests/test_db.py:211-221` explicitly asserts that behavior. However, five live caller surfaces currently reuse `idempotency_key`s with legitimately evolving payloads and would crash routine syncs/evaluations if `events.py` were tightened alone.
- **Current Implementation (Verified across 6 live files):**
  - `events.py:48-70`: `INSERT ... ON CONFLICT (idempotency_key) DO NOTHING` -> returns `(existing_id, False)` without checking `(game_id, event_type, source, canonical_json(payload))`.
  - `tests/test_db.py:211-221`: inserts `payload={"n": 1}` then `payload={"n": 2}` with same key `"abc"` and asserts `(first[0], False)`.
  - **5 verified live caller conflict surfaces:**
    1. `rules.py:293-315` -> `unlocks.py:610` (`record_rule_matches()`): `observed_total_seconds` and `qualifying_sessions` grow after every new session under the same `rule:{scope}:{key}`.
    2. `unlocks.py:444-451` (`record_imported_achievements()`): re-calls `record_event()` on every sync for already-unlocked achievements, without `account_id`/`device_id` scoping.
    3. `steam_local.py:387` vs. `adapters/steam.py:1010, 1129`: both use `adapter_id="steam"` (same key `import:steam:game:{gid}:{key}`) with different payloads (`{"steam_appid": aid, "source_method": "local_steam_cache"}` vs. `{"steam_appid": aid}`).
    4. `adapters/retroachievements.py:118-123`: embeds mutable `"hardcore"` and `"points"` in `payload` under `import:retroachievements:game:{gid}:ra_{id}`.
    5. `unlocks.py:334-341` (`record_manual_achievement()`): embeds `clean_title` in `payload` under `manual:{scope}:{clean_key}`.
- **Proposed Behavior:** Enforce Rev 11 Section 9.2 (`EventIdempotencyConflictError` on mismatched `(game_id, event_type, source, canonical_json(payload))`; identical/key-reordered retries return `(existing_id, False)`), update `tests/test_db.py:211-221`, **and** update all 5 caller surfaces before/alongside activating strict conflict detection (skipping redundant `record_event()` for already-verified unlocks, freezing threshold-crossing rule evidence, differentiating `steam_local` vs. `steam` and multi-account keys, and emitting distinct `:hardcore` keys on RA mode upgrades).
- **Compatibility Risks:** **Critical crash risk** if `events.py` is tightened without the paired caller updates; **zero internal regression** once paired. External third-party connectors/plugins that mutate payloads under recycled keys will now receive `EventIdempotencyConflictError` (intended Rev 11 safety behavior).
- **Affected Source Files:** `src/achievement_tracker/events.py`, `tests/test_db.py` (Phase 3); `src/achievement_tracker/unlocks.py`, `src/achievement_tracker/rules.py`, `src/achievement_tracker/steam_local.py`, `src/achievement_tracker/adapters/retroachievements.py` (Phases 4–5 — atomic with activation).
- **Required Tests:** Updated `test_record_event_deduplicates_by_idempotency_key`, `test_evaluate_database_repeated_sessions_no_conflict`, `test_steam_local_then_steam_api_no_conflict`, `test_ra_softcore_then_hardcore_no_conflict`, `test_manual_achievement_retry_behavior`.
- **Alternatives:** Log a warning instead of raising `EventIdempotencyConflictError` (violates Rev 11 Section 9.2 and hides real key collisions).
- **Recommendation & Technical Reasoning:** **Recommend APPROVE WITH MANDATORY CALLER PAIRING.** Enforces Rev 11 Section 9.2 cleanly while preventing four verified live-code sync/rule crashes.
- **Exact Approval Required:** Explicit **Approve / Reject / Modify** on Decision D.

---

### ADDENDUM B — Portable Backup Path Correction in Rev 11
- **Status:** `PENDING USER APPROVAL` *(Recommended)*
- **Problem:** `10-schema-v23-proposal-rev11.md` Section 10.1 (lines 1153–1154) states `<portable_root>/backups/`, contradicting `paths.py:60-73` and `portable.py:131-134` (`<portable_root>/data/backups/`).
- **Current Implementation:** `paths.py:default_backups_dir()` returns `<portable_root>/data/backups/` in portable mode.
- **Proposed Behavior:** Change the single portable-root path string in Rev 11 Section 10.1 from `<portable_root>/backups/` to `<portable_root>/data/backups/`.
- **Compatibility Risks:** None — pure 1-line documentation alignment; zero schema or architectural impact.
- **Affected Files:** `10-schema-v23-proposal-rev11.md` (only after explicit documentation-update authorization).
- **Required Tests:** Covered by Decision B portable-mode path tests.
- **Alternatives:** Leave Rev 11 inconsistent with live code (causes spec drift).
- **Recommendation & Technical Reasoning:** **Recommend APPROVE.** Eliminates a verified spec-vs-code contradiction.
- **Exact Approval Required:** Explicit **Approve / Reject** on Addendum B + authorization to edit `10-schema-v23-proposal-rev11.md`.

---

### ADDENDUM C — Legacy Credential Key Correction in Rev 11
- **Status:** `PENDING USER APPROVAL` *(Recommended)*
- **Problem:** `10-schema-v23-proposal-rev11.md` Section 3 item 4 (line 872) wrote legacy shorthand `AchievementTracker:<provider>:<secret_name>`, whereas live `credentials.py:19-31, 114` uses `AchievementTracker:<secret_name>`.
- **Current Implementation:** Windows Credential Manager targets are `AchievementTracker:steam_api_key`, `AchievementTracker:psn_npsso`, etc.
- **Proposed Behavior:** Update Rev 11 Section 3 item 4 to specify read-fallback to exact live `AchievementTracker:<secret_name>` strictly for `is_default = 1` migrated accounts when no namespaced entry exists (never for secondary/new accounts).
- **Compatibility Risks:** None — pure 1-line documentation alignment; zero schema or architectural impact.
- **Affected Files:** `10-schema-v23-proposal-rev11.md` (only after explicit documentation-update authorization).
- **Required Tests:** Covered by Decision C legacy-fallback tests.
- **Alternatives:** Leave Rev 11 inaccurate (breaks upgrade credential fallback if implemented verbatim).
- **Recommendation & Technical Reasoning:** **Recommend APPROVE.** Eliminates a verified spec-vs-code contradiction.
- **Exact Approval Required:** Explicit **Approve / Reject** on Addendum C + authorization to edit `10-schema-v23-proposal-rev11.md`.

---

### NUANCE 1 — Custom `$ACHIEVEMENT_TRACKER_DB` Backup Destination Behavior
- **Status:** `PENDING USER APPROVAL` *(Blocks exact `paths.py:migration_backups_dir()` behavior in Phase 1)*
- **Problem:** When running from a development checkout (`pyproject.toml` present, no `portable.flag`) with `$ACHIEVEMENT_TRACKER_DB` pointing to an arbitrary custom database path outside the repo, should `migration_backups_dir()` still target `<project_root>/backups/` or follow the custom DB's parent folder?
- **Current Implementation:** `paths.py:66-73` overrides only `default_db_path()` via `ACHIEVEMENT_TRACKER_DB`; `default_backups_dir()` ignores `ACHIEVEMENT_TRACKER_DB`.
- **Proposed Behavior (Option 1A — Recommended):** Retain `<project_root>/backups/` in development checkouts (even with custom `$ACHIEVEMENT_TRACKER_DB`) unless an explicit `override_dir` (e.g., `--backup-dir`) is passed; Portable stays `<portable_root>/data/backups/`, Installed stays `%LOCALAPPDATA%\AchievementTracker\backups\`, and unwritable destinations always fail closed.
- **Compatibility Risks:** Minor developer-UX split if running from source against a personal DB (`default_backups_dir()` in `%LOCALAPPDATA%`, `migration_backups_dir()` in `<project_root>/backups/`), mitigated by printing exact backup path in logs/UI.
- **Affected Source Files:** `src/achievement_tracker/paths.py` (Phase 1).
- **Required Tests:** `test_migration_backups_dir_custom_env_db_and_override`.
- **Alternatives:** **Option 1B** — derive `<custom_db_dir>/backups/` whenever `$ACHIEVEMENT_TRACKER_DB` is explicitly set.
- **Recommendation & Technical Reasoning:** **Recommend Option 1A.** Matches Rev 5–11's project-folder backup contract, `.gitignore` line 24 (`backups/`), and strict fail-closed predictability.
- **Exact Approval Required:** Select **Option 1A** or **Option 1B**.

---

### NUANCE 2 — Global Environment-Variable & Saved Credential Precedence
- **Status:** `PENDING USER APPROVAL`
- **Problem:** Live `credentials.py:168-183` reads global single-tenant env vars (`STEAM_API_KEY`, `PSN_NPSSO`, etc.) unconditionally before Windows Credential Manager. Under multi-account v23, two questions arise: (1) scoping to `is_default = 1` only, and (2) precedence between global env var and saved namespaced OS credential for `is_default = 1`.
- **Current Implementation:** `resolve_secret()` returns `os.environ.get(var)` first, then `store.get(name)` — zero account awareness.
- **Proposed Behavior (Option 2A — Recommended):**
  - For **`is_default == 0`** (secondary/new accounts): read **exclusively** `AchievementTracker:acct:<ns>:<secret_name>` (never global env vars, never legacy keys).
  - For **`is_default == 1`** (migrated default account): preserve existing `credentials.py:6-9` CLI/CI override precedence: **global env var > namespaced OS credential > legacy OS credential**.
- **Compatibility Risks:** Option 2A preserves existing CLI/CI env-var overrides for the primary account while guaranteeing zero credential leakage to secondary accounts.
- **Affected Source Files:** `src/achievement_tracker/credentials.py` (Phase 3).
- **Required Tests:** `test_global_env_var_scoped_to_default_account_only`, `test_default_account_credential_precedence`.
- **Alternatives:** **Option 2B** — restrict global env vars to `is_default == 1`, AND make a saved namespaced OS credential override the global env var (env var used only as fallback when no namespaced key exists).
- **Recommendation & Technical Reasoning:** **Recommend Option 2A.** Preserves documented `credentials.py` CLI/CI override semantics for the default account while enforcing airtight isolation for all secondary accounts.
- **Exact Approval Required:** Select **Option 2A** or **Option 2B**.

---

### NUANCE 3 — Manual Achievement Retry Behavior When Title Changes
- **Status:** `PENDING USER APPROVAL`
- **Problem:** `unlocks.py:334-341` (`record_manual_achievement()`) embeds `clean_title` inside `payload={"key": clean_key, "title": clean_title}` under `idempotency_key=f"manual:{scope_tag}:{clean_key}"`. Under strict `EventIdempotencyConflictError`, retrying the same `clean_key` with a modified `clean_title` would raise an error unless handled explicitly.
- **Current Implementation:** Inserts `achievement_events` with `ON CONFLICT DO NOTHING` (silently keeping first payload) and returns `(existing_record, False)`.
- **Proposed Behavior (Option 3A — Recommended):** Check existing `achievement_unlocks` for that manual achievement before calling `record_event()`. If already unlocked, return `(existing_record, False)` cleanly without mutating the original immutable event; if not unlocked but a conflicting event already occupies the key, `EventIdempotencyConflictError` still fires. Also enforce atomic caller-update ordering across all 5 surfaces before/with activating strict conflict checks.
- **Compatibility Risks:** Preserves idempotent UI/CLI behavior on duplicate manual submissions without weakening `events.py` conflict enforcement.
- **Affected Source Files:** `src/achievement_tracker/unlocks.py` (Phase 4).
- **Required Tests:** `test_manual_achievement_duplicate_key_changed_title_returns_existing_without_mutating_event`.
- **Alternatives:** **Option 3B** — always call `record_event()` so retrying an already-unlocked manual key with a different `clean_title` raises `EventIdempotencyConflictError`.
- **Recommendation & Technical Reasoning:** **Recommend Option 3A.** Matches `record_manual_achievement()`'s documented idempotent `(record, created)` contract while keeping raw `achievement_events` immutable.
- **Exact Approval Required:** Select **Option 3A** or **Option 3B** (and confirm atomic 5-caller ordering).

---

## 2. Recommended Resolutions Summary & Technical Justification

1. **Decision A — Approve:** Preserves Rev 11's append-only event architecture, fixes confirmed v23 silent playtime loss (`registry.py:390-404`) and cross-account achievement collision (`registry.py:439`), with zero UI/Timeline loss (all unlock links stay intact via `achievement_unlocks.event_id`).
2. **Decision B + Addendum B + Nuance 1 (Option 1A) — Approve:** Aligns spec and code on `<portable_root>/data/backups/`, isolates Dev migration backups in `.gitignore`'d `<project_root>/backups/`, protects read-only install dirs, and fails closed.
3. **Decision C + Addendum C + Nuance 2 (Option 2A) — Approve:** Aligns spec with real Windows Credential Manager keys (`AchievementTracker:<secret_name>`), prevents cross-account credential inheritance (including env vars), and guarantees DB rollback never destroys API keys.
4. **Decision D + Nuance 3 (Option 3A) — Approve:** Enforces Rev 11 Section 9.2 strictly while pairing mandatory fixes across all 5 verified live caller surfaces so routine syncs and rule evaluations never crash.

*(None of the above recommendations is treated as user approval.)*

---

## 3. Remaining Questions Requiring User Approval

Please explicitly reply on each independent item:
1. [ ] **Decision A** — Approve / Reject / Modify
2. [ ] **Decision B** — Approve / Reject / Modify
3. [ ] **Decision C** — Approve / Reject / Modify
4. [ ] **Decision D** — Approve / Reject / Modify
5. [ ] **Addendum B** — Approve / Reject
6. [ ] **Addendum C** — Approve / Reject
7. [ ] **Nuance 1** — **Option 1A** (`<project_root>/backups/` in Dev unless explicit override) or **Option 1B** (`<custom_db_dir>/backups/` when `$ACHIEVEMENT_TRACKER_DB` is set)
8. [ ] **Nuance 2** — **Option 2A** (`is_default = 1` only: env > namespaced > legacy) or **Option 2B** (`is_default = 1` only: namespaced > env > legacy)
9. [ ] **Nuance 3** — **Option 3A** (already-unlocked manual retry returns `(existing, False)`) or **Option 3B** (changed title raises `EventIdempotencyConflictError`), plus confirm atomic 5-caller pairing
10. [ ] **Separate Authorization — Rev 11 Wording Update:** Authorize applying approved Addenda B & C to `10-schema-v23-proposal-rev11.md`? *(Yes / No)*
11. [ ] **Separate Authorization — Application Repo Publication:** Authorize **Option B** (external `.bundle` backup + fast-forward `git push origin main` on `Dolphiny-1412/Achievement-tracker`), **Option D** (clean squashed baseline), or **Defer**?
12. [ ] **Separate Authorization — Phase 1 Implementation:** Explicitly state **`Authorize Phase 1`** (5 pure foundation utility files + Phase 1 tests only; zero `023` migration; live DB untouched at v22) when ready.

---

## 4. Independent Source-Code Verification Findings

All findings below were **independently verified directly from the local `Achievement-tracker` checkout (`74a04a5ba1080f0f16156608f4105fe61e67e1cf`)** on Python `3.13.5` / SQLite `3.49.1`:

| Subsystem | Verified File & Lines | Confirmed Live Fact |
|---|---|---|
| **SQLite Connection & Migration Runner** | `db.py:39-142` | `connect()` sets `isolation_level=None`, `PRAGMA foreign_keys = ON`, `PRAGMA busy_timeout = 30000`, `PRAGMA journal_mode = WAL`. `_apply()` (`lines 121-130`) runs `conn.executescript(f"BEGIN IMMEDIATE;\n{sql}\n;\nPRAGMA user_version = {version};\nCOMMIT;")` — confirming why Phase 1 must build `sql_splitter.py` so Phase 2 can replace `executescript()` with statement-by-statement `conn.execute()` inside a single Python-managed `BEGIN IMMEDIATE` transaction. `migrations/` has exactly `22` files (`001`–`022_game_ratings_and_notes.sql`); zero `023` file exists. |
| **Backup & Restore** | `backup.py:48-151` | `backup_database()` uses `sqlite3.Connection.backup()` + `PRAGMA integrity_check` + `os.replace()`. `restore_database()` (`line 137`) directly invokes `final_version = migrate(dst_conn)` — confirming the re-migration loop hazard and the need for dedicated `restore_migration_backup(..., auto_migrate=False)` + `.migration_recovery_state.json`. |
| **Game Merge** | `registry.py:379, 390-404, 439, 531-556` | Confirmed `UPDATE achievement_events SET game_id = ?`, `ON CONFLICT(game_id, platform)` inside bare `except sqlite3.OperationalError: pass`, and `(game_id, source, key)` achievement match without ownership identity. Only `events.py:68` and `backup.py:257` query `achievement_events` directly. |
| **Event Idempotency & 5 Callers** | `events.py:48-70`, `tests/test_db.py:211-221`, `rules.py:293-315`, `unlocks.py:334-341, 444-451, 610-619`, `steam_local.py:387`, `adapters/steam.py:1010, 1129`, `adapters/retroachievements.py:118-123` | Confirmed silent mismatch ignore in `events.py`, conflicting payload assertion in `test_db.py`, and all 5 live caller surfaces emitting evolving payloads under reused keys. |
| **Credentials** | `credentials.py:19-31, 109-183` | Confirmed `TARGET_PREFIX = "AchievementTracker:"`, 7 `KNOWN_SECRETS` keys, `CredReadW`/`CredWriteW`/`CredDeleteW` only (no `CredEnumerateW`), and unconditional global env-var precedence in `resolve_secret()`. |
| **Paths, Portable & Installer** | `paths.py:25-78`, `portable.py:131-134`, `installer.py:11-15`, `.gitignore:24-28` | Confirmed `<portable_root>/data/backups/`, `%LOCALAPPDATA%\AchievementTracker\backups\`, `PORTABLE-README.txt` `data\` guarantee, install dir `%LOCALAPPDATA%\Programs\AchievementTracker`, and `.gitignore` `backups/` + `*.db*`. |
| **Existing Test Baseline** | `tests/` (`33` `test_*.py` + `conftest.py`) | **Actually executed** in prior turn (`pytest -q`): **`349 passed in 78.28s`**, `exit code 0`, live DB byte-for-byte unchanged (`11,145,216` bytes, `user_version = 22`). |
| **Unverified Runtime Assumption (Explicitly Flagged)** | SQLite `3.49.1` `ON DELETE SET NULL` trigger ordering | **NOT executed / NOT proven statically:** whether `achievement_events_game_id_guard` allows Case 6.1 (`DELETE FROM games WHERE id = 1`) on SQLite 3.49.1 remains gated by Phase 2's mandatory hard-stop runtime test (`test_achievement_events_immutability_sqlite_3491`). |

---

## 5. Phase 1 Dependency Map & Test Plan *(Implementation NOT Started)*

### Dependency Graph (Strict Build Order)
```text
[1] timeutil.py (stdlib only)
[2] sql_splitter.py (stdlib sqlite3 only)
[3] migration_lock.py (stdlib ctypes/os/fcntl only)
[4] paths.py (stdlib os/sys/pathlib only)  <-- awaits Decision B + Nuance 1
         \       |        /
          v      v       v
[5] backup.py (depends on timeutil.py, paths.py, migration_lock.py)
```

### Detailed Per-File Readiness Matrix

| File | Dependencies | Public APIs (New / Preserved) | Required Test Cases (`tmp_path` / `:memory:` Only) | Failure Behavior | Windows-Specific Concerns | Compatibility Constraints | Acceptance Criteria |
|---|---|---|---|---|---|---|---|
| **`timeutil.py`** *(modify)* | Stdlib (`re`, `datetime`) | **New:** `is_canonical_utc_ms(text)`, `parse_canonical_utc_ms(text)`, `normalize_legacy_timestamp_to_utc_ms(text)`. **Preserved:** `Clock`, `utc_now`, `truncate_ms`, `to_iso`, `from_iso`. | `tests/test_timeutil_v23.py`: leap (`2024`, `2000`) & non-leap (`2026`, `1900`, `2100`) Feb 29, Feb 30, Apr 31, month `00`/`13`, day `00`/`32`, `HH=24`, `mm/ss=60`, year `0000`, naive/non-UTC rejection, offset conversion (`+02:00`, `-05:30`) truncated to ms. | Raises `ValueError` on any naive, malformed, or impossible Gregorian date; never guesses local timezone. | None (pure UTC string/datetime logic). | 100% additive; zero signature changes to existing helpers. | All new tests + 349 baseline tests pass. |
| **`sql_splitter.py`** *(new)* | Stdlib (`sqlite3`) | `SqlSplitError`, `split_sql_statements(sql_text) -> list[str]` (Rev 11 Section 10.2 two-layer lexer + independent `case_depth` vs. `trigger_block_depth`). | `tests/test_sql_splitter.py`: `'...'`/`''`, `"..."`/`""`, `` `...` ``/`` `` ``, `[...]`, `--` & `/* */` comments between `CREATE`/`TEMP`/`TRIGGER`/`WHEN`/`BEGIN`/`CASE`, nested `CASE ... END` in Rev 10/11 Gregorian triggers, multi-statement lines, unterminated strings/identifiers/comments/`CASE`/triggers, unmatched `END`, trailing text without `;`, `sqlite3.complete_statement()`. | Fail-closed `SqlSplitError` on any unterminated construct, unmatched `END`, or non-complete emitted statement. | Handles both `\r\n` (CRLF) and `\n` (LF) line endings identically in `--` comments and whitespace. | Standalone module; `db.py` stays untouched in Phase 1. | All splitter tests pass; zero false splits at `CASE END`; zero unterminated SQL accepted. |
| **`migration_lock.py`** *(new)* | Stdlib (`ctypes`, `os`, `sys`, `time`, `pathlib`; `fcntl` on POSIX) | `MigrationLockError`, `MigrationLock(db_dir, timeout_seconds=...)` (context manager, `.acquire()`, `.release()`). | `tests/test_migration_lock.py`: concurrent subprocess contention raising `MigrationLockError` on timeout, normal release allowing re-acquisition, **abrupt subprocess `proc.kill()` crash-release** allowing immediate re-acquisition, unwritable lock dir failure. | Raises `MigrationLockError` with lockfile path on timeout or permission failure; never deletes another live process's lock. | Must use Win32 `CreateFileW` with share-mode `0` (exclusive handle) so Windows Defender/other processes cannot share-open and OS kernel automatically releases handle immediately on process crash; must close handle cleanly before exit. | Zero external packages; POSIX `fcntl.flock` fallback for non-Windows tests. | Multi-process contention & abrupt crash-release tests pass reliably on Windows. |
| **`paths.py`** *(modify)* | Stdlib (`os`, `sys`, `pathlib`) | **New:** `is_dev_checkout(app_dir)`, `migration_backups_dir(app_dir, override_dir)`, `local_device_id_path()`. **Preserved:** all 7 existing functions untouched. | `tests/test_paths_v23.py`: Dev (`pyproject.toml`), Portable (`portable.flag` -> `data/backups`), Installed (`%LOCALAPPDATA%\AchievementTracker\backups`), `override_dir`, custom `$ACHIEVEMENT_TRACKER_DB` (per Nuance 1), host-local `local_device_id.json` even in Portable mode, never returning executable install dir. | Pure path resolution (never creates directories silently; callers handle fail-closed creation). | Respects `%LOCALAPPDATA%` with fallback to `~/AppData/Local`; handles spaces in Windows paths (`D:\New folder\...`). | Existing `default_backups_dir()` & `default_db_path()` remain 100% unchanged. | All path tests pass once Decision B + Nuance 1 are finalized. |
| **`backup.py`** *(modify)* | `timeutil.py`, `paths.py`, `migration_lock.py`, stdlib (`sqlite3`, `hashlib`, `json`, `ctypes`, `os`, `shutil`) | **New:** `MigrationBackupError` (4-part error), `MigrationRecoveryPendingError`, `MigrationRecoveryManualInterventionError`, `VerifiedMigrationBackupResult`, `MigrationRecoveryResult`, `_atomic_move_no_replace()`, `compute_db_manifest()`, `verify_standalone_backup()`, `create_verified_migration_backup()`, sentinel helpers (`read_recovery_state`, `write_recovery_state_atomic`, `acknowledge_recovery_state`), `restore_migration_backup(..., auto_migrate=False)`. **Preserved:** `backup_database()`, `restore_database()`, `export_snapshot()`, `write_export_json()`. | `tests/test_migration_backup.py` (isolated `mode=ro&immutable=1` verify, read-only dir 4-part fail-closed error, atomic no-replace filename collisions, concurrent multi-process same-ms backups) + `tests/test_migration_recovery.py` (**R1–R11 failure-injection matrix**: non-destructive safety copy preserving live WAL target, corrupt-target forensic fallback, Step 2/3/4/6a/6b-ii/6c/7 faults, interrupted `recovery_in_progress` 6-point independent verification & reuse, partial `-wal`-deleted/`-shm`-failed restart without re-copying incomplete target, `auto_migrate=False`, `user_version == 22`, sentinel blocking auto-remigration until acknowledged). | Strict fail-closed at every step; never silently redirects backup dir, never overwrites existing backups/safety copies, never moves `target_path` as a copy, never copies incomplete `target_path` after partial sidecar deletion, never calls `migrate()` during `restore_migration_backup()`. | Must use `CreateFileW` share-mode `0` pre-destructive handle check (`ERROR_SHARING_VIOLATION=32` / `ERROR_ACCESS_DENIED=5`), `MoveFileExW(..., 0)` for `_atomic_move_no_replace()` (no replace flag, same-volume), `MoveFileExW(..., MOVEFILE_REPLACE_EXISTING \| MOVEFILE_WRITE_THROUGH)` for Step 6c swap, explicit handle close before `unlink`/`MoveFileExW`, and SQLite URI escaping for Windows paths with spaces. | Existing `restore_database()` remains untouched for normal user restores; `db.py` stays at v22 (`PRAGMA user_version = 22`). | All backup/collision/concurrency tests + **11/11 R1–R11 tests** + **349/349 existing tests** pass; zero live DB access. |

### Remaining Ambiguity Blocking Phase 1 Implementation
- **`timeutil.py`, `sql_splitter.py`, `migration_lock.py`:** Zero remaining ambiguity.
- **`paths.py` & `backup.py`:** Blocked solely on user sign-off of **Decision B + Nuance 1** (exact `$ACHIEVEMENT_TRACKER_DB` backup-dir rule in Dev mode) plus explicit **Phase 1 implementation authorization**.

---

## 6. Updated Application Repository Publication Preflight (`Dolphiny-1412/Achievement-tracker`)

Re-verified read-only right now against local checkout and live GitHub remote:

| Check | Independently Verified Result |
|---|---|
| **Local `HEAD`** | `74a04a5ba1080f0f16156608f4105fe61e67e1cf` (`main`) |
| **Remote `origin/main` (`git ls-remote origin`)** | `e8ba636cf29cc68b1e9d541681ee03831992b56b` (`main`) |
| **Commit Ancestry (`git merge-base`)** | `e8ba636cf29cc68b1e9d541681ee03831992b56b` (strictly linear fast-forward chain: `7bba39c` -> `e8ba636c` -> `fda401b` -> ... -> `74a04a5`; `0` merges, `0` divergence) |
| **Ahead / Behind** | **`149` ahead, `0` behind** (`151` total local commits) |
| **Tracked Working Tree** | **Clean** (`0` staged, `0` unstaged modified files) |
| **Untracked Files (8 Schema Drafts)** | `docs/architecture/04-schema-v23-proposal-rev5.md` .. `11-schema-v23-implementation-plan.md` (`04`–`10` identical to schema repo; `11` is stale: `119,162 B` vs. authoritative `155,891 B`). Must **never** be staged or committed into `Achievement-tracker`. |
| **Release Workflow Triggers (`.github/workflows/release-portable.yml`)** | Verified verbatim: triggers **ONLY** on `push.tags: ["v*"]` and `workflow_dispatch` (`softprops/action-gh-release@v2` further gated by `startsWith(github.ref, 'refs/tags/v')`). Local repo has `0` tags -> plain `git push origin main` triggers **zero** workflows and publishes **zero** GitHub Releases. |
| **Author Identity Exposure** | Remote `e8ba636c` already contains the exact same author identity used across all 149 unpushed commits (`NEW_UNPUBLISHED_IDENTITIES = []`). Pushing `main` exposes **zero** new email addresses beyond what has been public since `2026-10-19`. |
| **DB / Secret / Binary Exposure** | Verified across `e8ba636c..74a04a5`: **0** `.db`/`.sqlite`/`.exe`/`.dll`/`.zip`/`.env`/`.key`/`.pem`/`backups/` files, **0** API key literals, **0** local Windows user paths in any commit diff. Largest blob: `279 KB`. |

### Safe Publication Checklist *(DO NOT Execute Until Explicitly Authorized)*
1. Confirm **Option B** (fast-forward push `74a04a5`) vs. **Option D** (clean squashed baseline) vs. **Defer**.
2. Confirm `git diff --cached --stat` is empty (none of the 8 untracked `docs/architecture/04..11*.md` files staged).
3. Create & verify an external offline `git bundle` backup outside the repository:
   ```powershell
   git -C "<Achievement-tracker-root>" bundle create "<backup-dir>\Achievement-tracker-pre-push-74a04a5.bundle" --all
   git -C "<Achievement-tracker-root>" bundle verify "<backup-dir>\Achievement-tracker-pre-push-74a04a5.bundle"
   ```
4. Re-verify remote tip is still `e8ba636cf29cc68b1e9d541681ee03831992b56b` (`git ls-remote origin refs/heads/main`).
5. Push strictly fast-forward with zero `--force` and zero `--tags`: `git push origin main`.
6. Verify `git ls-remote origin refs/heads/main` == `74a04a5ba1080f0f16156608f4105fe61e67e1cf` and `git status -sb` shows `## main...origin/main`.

---

## 7. Explicit List of Actions That Remain Unauthorized & Live DB Confirmation

### Live Database Safety Confirmation *(Verified Read-Only `?mode=ro&immutable=1`)*
- **Path:** `%LOCALAPPDATA%\AchievementTracker\tracker.db`
- **Size:** `11,145,216` bytes
- **Schema Version:** **`PRAGMA user_version = 22`** (completely untouched)

### Actions That Remain Strictly UNAUTHORIZED (Not Performed)
1. **Implementing Phase 1** (`timeutil.py`, `sql_splitter.py`, `migration_lock.py`, `paths.py`, `backup.py`, or any Phase 1 tests).
2. **Modifying any `Achievement-tracker` application source file, test file, or dependency.**
3. **Creating or executing migration `023_accounts_and_devices.sql` or changing `db.py`'s migration runner.**
4. **Modifying the live SQLite database or changing `PRAGMA user_version`.**
5. **Modifying `10-schema-v23-proposal-rev11.md`** (Addenda B & C remain pending explicit authorization).
6. **Publishing/pushing `Dolphiny-1412/Achievement-tracker` (`74a04a5`), rewriting its Git history, or staging/deleting/moving its 8 untracked `docs/architecture/` draft files.**
7. **Starting Phase 2 or any later implementation phase.**
