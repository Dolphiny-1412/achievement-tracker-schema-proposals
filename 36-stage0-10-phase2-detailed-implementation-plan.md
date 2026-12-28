# Achievement Tracker — Stage 0.10: Detailed Phase 2 Implementation Plan

> **Authorization Status:** **PLANNING ONLY (`Decision C2`).** Phase 2 implementation has **NOT started** and remains **NOT AUTHORIZED**. Zero application source files, zero application test files, zero migrations (`023_accounts_and_devices.sql` does **not** exist), and zero database bytes were modified.
>
> **Headline SQLite `3.49.1` Empirical Result:** Isolated disposable testing on Python `3.13.5` / SQLite `3.49.1` (both `:memory:` and file-backed WAL databases, independent fresh fixtures per case) **empirically verified** that:
> 1. Phase 1's `split_sql_statements()` parses the complete Rev 11 Section 2.3 DDL into **50 complete statements** with **14 / 14 triggers intact** and zero false splits on nested `CASE ... END`.
> 2. **Case 6.1 (`DELETE FROM games WHERE id = 1` -> `ON DELETE SET NULL`) SUCCEEDS cleanly on SQLite `3.49.1`** (`achievement_events.game_id` becomes `NULL`, `PRAGMA foreign_key_check == []`) — proving SQLite `3.49.1` deletes the parent row before evaluating `EXISTS(...)` in `achievement_events_game_id_guard`. No cascade-flag workaround is needed for Case 6.1.
> 3. **Cases 6.2, 6.3, 6.4, and all 6 protected-column `UPDATE` sub-cases REJECT with `sqlite3.IntegrityError`** (and Plan 11's `NULL -> NULL` no-op succeeds).
> 4. **Critical Specification Gap Identified for Direct Event Deletion (Stage 0.10 Task 3 Case 6.6):** Under Rev 11 Section 2.3's current 14-trigger DDL, `DELETE FROM achievement_events WHERE id = 10` **SUCCEEDS** because Rev 11 does not include a `BEFORE DELETE ON achievement_events` trigger. This is surfaced transparently as **Decision `P2-2`** without silently modifying Rev 11.
> 5. **Critical Phase 2 Staging Boundary Identified (`Decision P2-1`):** Six existing v22 write paths (`sessions.py`, `unlocks.py`, `playtime.py`, `registry.py`, `adapters/valorant.py`, plus `test_db.py:23` asserting `latest == 22`) are incompatible with v23 triggers until Phases 3–8 complete; Phase 2 must therefore stage `023` behind an explicit opt-in boundary so all `467 / 467` existing tests and the live v22 database remain 100% protected.

---

## 1. Executive Summary

Stage 0.10 delivers an independently audited, codebase-verified technical blueprint for **Phase 2** (Migration `023_accounts_and_devices.sql` + `db.py` atomic 12-step lock-before-backup migration engine + SQLite `3.49.1` direct-SQL verification suite).

Every claim in this plan is grounded in live read-only inspection of both repositories and isolated disposable SQLite `3.49.1` testing. Implementation is broken into **five small, independently verifiable batches (`2A`–`2E`)**, preceded by **three explicit pre-implementation user decisions (`P2-1`, `P2-2`, `P2-3`)** and a separate explicit **Phase 2 Implementation Authorization (`OP-P2`)**.

---

## 2. Repository Verification (Task 1)

### 2.1 Application Repository (`Dolphiny-1412/Achievement-tracker`)
- **Branch:** `main`
- **Verified Local `HEAD` == `origin/main` == Remote `refs/heads/main`:** `aca7e0c47f6730f1775e7987b589ad1b617c7c5c` (`Phase 1: harden migration backup and recovery foundations`)
- **Changes Since Document 35:** **None** (exact match).
- **Working Tree:** Completely clean apart from the `8` intentionally untracked `docs/architecture/04..11*.md` draft files.
- **Migrations Present (`src/achievement_tracker/migrations/`):** Exactly `22` files (`001_initial.sql` through `022_game_ratings_and_notes.sql`); `023_accounts_and_devices.sql` **does not exist**.
- **Runtime Confirmed:** Python `3.13.5` / SQLite `3.49.1` in `.venv`.

### 2.2 Documentation Repository (`Dolphiny-1412/achievement-tracker-schema-proposals`)
- **Branch:** `main`
- **Verified Local `HEAD` == `origin/main` == Remote `refs/heads/main` (prior to this document):** `e35af081b1af5ece90403f45ce64a97ea83b3758` (Document 35).
- **Documents Reviewed:** `10-schema-v23-proposal-rev11.md`, `11-schema-v23-implementation-plan.md`, and Documents `32`–`35` (`32-phase1-completion-report.md`, `33-stage0-7-execution-reconciliation-report.md`, `34-stage0-8-phase1-acceptance-review-and-decisions.md`, `35-stage0-9-phase1-hardening-and-publication-report.md`).
- **Stage 0.10 Existence Check:** Did not previously exist; next available sequential document number verified as **`36`** (`36-stage0-10-phase2-detailed-implementation-plan.md`).

### 2.3 Read-Only Live Database Verification (Task 5)
Inspected strictly read-only via SQLite URI `?mode=ro&immutable=1` (never opened via `open_database()` or startup path):
- **Path:** `%LOCALAPPDATA%\AchievementTracker\tracker.db`
- **Size:** `11,145,216` bytes | **`PRAGMA user_version`:** **`22`** | **`PRAGMA integrity_check`:** `[('ok',)]` | **`PRAGMA foreign_key_check`:** **`0`** violations
- **Core Row Counts:** `games=405`, `sessions=52`, `achievements=17,392`, `achievement_events=1,849`, `achievement_unlocks=1,553`, `game_platform_playtime=138`, `game_runs=0`

---

## 3. Phase 1 Verified Baseline (`aca7e0c47f6730f1775e7987b589ad1b617c7c5c`)

All five pure foundation modules and six isolated test suites are committed and verified (`467 / 467` combined tests: `349 / 349` baseline + `118 / 118` Phase 1 incl. `20 / 20` recovery matrix and all 4 Stage 0.8 hardening fixes):
1. `timeutil.py`: strict `\Z` + `re.ASCII` Gregorian UTC-ms validation (`is_canonical_utc_ms`, `parse_canonical_utc_ms`, `normalize_legacy_timestamp_to_utc_ms`).
2. `sql_splitter.py`: Rev 11 Sec. 10.2 two-layer lexical + independent `case_depth` / `trigger_block_depth` statement splitter (`SqlSplitError`, `split_sql_statements`).
3. `migration_lock.py`: OS-kernel exclusive lock (`MigrationLock`, `MigrationLockError`) using Win32 `CreateFileW` share-mode `0` (64-bit safe) / POSIX `fcntl.flock(LOCK_EX | LOCK_NB)`.
4. `paths.py`: `is_dev_checkout()`, `migration_backups_dir()` (Decision B `Option B1` + Decision G `Option 1A`), `local_device_id_path()`.
5. `backup.py`: 4-part `MigrationBackupError`, `_atomic_move_no_replace()`, `compute_db_manifest()`, `verify_standalone_backup()`, `create_verified_migration_backup()`, atomic `.migration_recovery_state.json` sentinel helpers (`check_recovery_blocks_migration`, `acknowledge_recovery_state`), and hardened non-destructive `restore_migration_backup(..., auto_migrate=False)`.

---

## 4. Compliance With All Nine Approved Architectural Decisions

Phase 2 preserves all nine explicitly approved Phase 0 decisions without modification:

| Decision | Approved Choice | Phase 2 Impact |
|---|---|---|
| **A** | `Option A1` — Strict immutable `achievement_events` with `ON DELETE SET NULL` | Enforced in `023` via Triggers 5 & 6 (and optional Trigger 15 per `P2-2`); `registry.py` merge refactor deferred to Phase 4. |
| **B** | `Option B1` — Environment-matched writable backup roots (Dev `<project_root>/backups/`, Portable `<portable_root>/data/backups/`, Installed `%LOCALAPPDATA%\AchievementTracker\backups\`) | Consumed by `db.py` via Phase 1 `paths.migration_backups_dir()` + fail-closed `backup.create_verified_migration_backup()`. |
| **C** | `Option C1` — Namespaced OS credentials + default-only legacy fallback + post-commit cleanup | Schema supplies `accounts.credential_namespace` (`UNIQUE`) and `accounts.is_default`; runtime `credentials.py` deferred to Phase 3. |
| **D** | `Option D1` — Strict `EventIdempotencyConflictError` + **mandatory atomic five-caller ordering** | **Deferred strictly out of Phase 2** (into Phase 3/4 atomic cutover) so no live caller breaks before all 5 surfaces are updated together. |
| **E** | `Addendum B` — Rev 11 Sec. 10.1 portable path `<portable_root>/data/backups/` | Already published in Rev 11 (`8f67f0c6`) and implemented in `paths.py`. |
| **F** | `Addendum C` — Rev 11 Sec. 3 item 4 legacy key + Option 2B precedence | Already published in Rev 11 (`8f67f0c6`); runtime deferred to Phase 3. |
| **G** | `Option 1A` — Deployment root wins over `$ACHIEVEMENT_TRACKER_DB` unless `override_dir` passed | Already implemented in `paths.migration_backups_dir()`; `db.py` passes explicit `backup_dir` override only when caller requests it. |
| **H** | `Option 2B` — `is_default=1`: `namespaced > global env > legacy`; `is_default=0`: `namespaced ONLY` | Runtime `credentials.py` deferred to Phase 3. |
| **I** | `Option 3A` — Already-unlocked manual achievement retries return `(existing_record, False)` cleanly | Runtime `unlocks.py` deferred with Decision D atomic caller update. |

---

## 5. Current Architecture Audit (Task 1)

### 5.1 Current `db.py` Lifecycle (`142` lines)
- `connect(path)`: opens `sqlite3.connect(..., timeout=30.0, isolation_level=None, check_same_thread=True)`, sets `row_factory = sqlite3.Row`, `PRAGMA foreign_keys = ON`, `PRAGMA busy_timeout = 30000`, and `PRAGMA journal_mode = WAL` (for file-backed DBs).
- `discover_migrations(directory=MIGRATIONS_DIR)`: discovers `^(\d{3})_[a-z0-9_]+\.sql$`, enforces contiguous numbering from `001`.
- `migrate(conn, directory=MIGRATIONS_DIR)`: refuses `current > latest` (`SchemaTooNewError`), applies each pending migration via `_apply()`.
- `_apply(conn, version, path)`: wraps raw file text in `BEGIN IMMEDIATE;\n{sql}\n;\nPRAGMA user_version = {version};\nCOMMIT;` and calls `conn.executescript(script)`. **Zero** `split_sql_statements()`, **zero** `.migration.lock`, **zero** recovery-sentinel check, **zero** pre-migration verified backup, **zero** `data_version` staleness check, **zero** `:memory:` dry-run, **zero** pre-commit audit.
- `open_database(path)`: calls `connect(path)` then `migrate(conn)`.

### 5.2 Audited Source Callers of `db.py`
- **`cli.py`:** `42` calls to `open_database(db_path)` (including `serve`, `tray`, `monitor`, `sync`, `import-portable-data`, `backup`, `restore`).
- **`server.py`:** `server.py:2776` calls `open_database(self.server.db_path)` on HTTP write routes; `server.py:560` `_read_connection(db_path)` opens raw `sqlite3.connect(..., query_only=ON)` without migrating (safe for read-only views).
- **`connector.py`:** `connector.py:138` calls `open_database(self.server.db_path)`.
- **`backup.py`:** `backup.py:158,179,182` (`restore_database()`): reads `latest = discover_migrations()[-1][0]`, connects, restores, and calls `migrate(dst_conn)` (normal user restore). Phase 1's `restore_migration_backup(..., auto_migrate=False)` NEVER calls `migrate()`.
- **`portable.py`:** delegates to `backup_database` / `restore_database` (no direct `db.py` import).
- **All other modules (`collections`, `discovery`, `friends`, `game_icons`, `guides`, `hints`, `icons`, `playtime`, `registry`, `rpcs3`, `runs`, `sessions`, `shadps4`, `unlocks`, `adapters/{psn,steam,valorant}`):** import `transaction` only.

### 5.3 Verified v22 Writers Incompatible With v23 Triggers (Why Phase 2 Needs a Staging Gate!)
Direct inspection confirmed six live code locations that **will fail immediately** if `open_database()` auto-migrates to `v23` before Phases 3–8 execute:
1. `sessions.py:167` — `INSERT INTO sessions` without `origin_scope` (defaults to `'legacy_pre_v23'` -> rejected by Trigger 7 `sessions_origin_scope_insert`).
2. `unlocks.py:177` — `INSERT INTO achievements` without `ownership_origin` (defaults to `'legacy_unknown'` -> rejected by Trigger 1 `achievements_ownership_origin_insert`).
3. `adapters/valorant.py:489` — raw `INSERT INTO achievements` without `ownership_origin` (rejected by Trigger 1).
4. `playtime.py:250-252` — `INSERT INTO game_platform_playtime ... ON CONFLICT(game_id, platform) DO UPDATE` (fails with `OperationalError` because v23 replaces `PRIMARY KEY (game_id, platform)` with `id INTEGER PRIMARY KEY` + expression unique index).
5. `registry.py:379` — `UPDATE achievement_events SET game_id = ? WHERE game_id = ?` inside `merge_games()` (rejected by Trigger 6 `achievement_events_game_id_guard`).
6. `registry.py:390-392` — `ON CONFLICT(game_id, platform) DO UPDATE` inside `merge_games()` (fails with `OperationalError`).
7. Plus `tests/test_db.py:23` (`latest = db.discover_migrations()[-1][0]; assert db.schema_version(conn) == latest == 22`), `test_migration_backup.py:21`, and `test_migration_recovery.py:23` expect `open_database()` to produce `user_version == 22`.

---

## 6. Complete Migration `023` & Engine Technical Blueprint (Task 2 — All 13 Topics)

### 6.1 Migration `023` Exact Schema Changes (Verbatim From Rev 11 Section 2.3)
- **New Tables (`3`):**
  1. `accounts` (13 cols): `id`, `account_uid` (`UNIQUE`), `platform` (11-value `CHECK`), `external_account_id`, `identity_state` (`'unverified'|'local_detected'|'verified'` with strict biconditional `CHECK`), `display_name`, `handle`, `credential_namespace` (`UNIQUE`), `is_default`, `status` (`'active'|'disconnected'|'archived'`), and full-Gregorian canonical UTC-ms `CHECK`s on `created_at`, `last_synced_at`, `archived_at`. Partial unique indexes: `accounts_platform_external`, `accounts_one_default_per_platform`.
  2. `account_games` (4 cols): `account_id REFERENCES accounts(id) ON DELETE RESTRICT`, `game_id REFERENCES games(id) ON DELETE CASCADE`, full-Gregorian `first_seen_at`, `last_synced_at`, `PRIMARY KEY (account_id, game_id)`, index `account_games_game`.
  3. `devices` (8 cols): `id`, `device_uid` (`UNIQUE`), `kind` (11-value `CHECK`), `label`, `status` (`'active'|'archived'`), full-Gregorian `created_at`, `last_seen_at`, `archived_at`.
- **Altered Existing Tables (`4`):**
  4. `achievements`: add `account_id REFERENCES accounts(id) ON DELETE RESTRICT`, `device_id REFERENCES devices(id) ON DELETE RESTRICT`, `ownership_origin NOT NULL DEFAULT 'legacy_unknown'`; conservative backfill (`platform_import` or RA -> `'account'`; `shadps4`/`rpcs3` -> `'standalone'`; all others stay `'legacy_unknown'`); rebuild `achievements_identity` to `(ifnull(game_id,0), source, ownership_origin, ifnull(account_id,0), ifnull(device_id,0), key)` + 3 partial/composite indexes; Triggers 1–3.
  5. `achievement_unlocks`: add `device_id REFERENCES devices(id) ON DELETE RESTRICT`, partial index `achievement_unlocks_device`, Trigger 4.
  6. `achievement_events`: unchanged columns; add Trigger 5 (`achievement_events_immutable_fields`), Trigger 6 (`achievement_events_game_id_guard`), and optional Trigger 15 (`achievement_events_no_delete`, gated on `Decision P2-2`).
  7. `sessions`: add `device_id` (`ON DELETE RESTRICT`), `account_id` (`ON DELETE RESTRICT`), `origin_scope NOT NULL DEFAULT 'legacy_pre_v23'`; 3 indexes; Triggers 7–11 (incl. nested-`CASE` full-Gregorian timestamp guards).
  8. `game_runs`: add `account_id`, `device_id` (`ON DELETE RESTRICT`); Trigger 12.
- **Rebuilt Table (`1`):**
  9. `game_platform_playtime` (verified `0` incoming FKs, `0` views, `0` triggers across `001`–`022`): create `game_platform_playtime_v23` (16 cols, full-Gregorian `CHECK`s on all 4 timestamp cols, strict 3-way coverage watermark `CHECK`, Branch A/B/C save `CHECK`), lossless copy with `account_id = NULL, device_id = NULL, counter_covered_until = NULL, exact_covered_until = NULL, coverage_mode = 'unknown'`, `DROP TABLE game_platform_playtime`, `ALTER TABLE ... RENAME`, Triggers 13–14, 3 unique indexes (`identity`, `one_active_save_per_device`, `save_seq`) + `game_platform_playtime_account`.

### 6.2 Event Immutability & Foreign-Key Behavior
- `achievement_events.game_id` retains `REFERENCES games(id) ON DELETE SET NULL`.
- Trigger 5 blocks any `UPDATE` on `idempotency_key`, `event_type`, `source`, `payload`, `occurred_at`, `received_at`.
- Trigger 6 blocks `A -> B`, `NULL -> B`, and manual `A -> NULL` while parent `games(id=A)` exists, while allowing `ON DELETE SET NULL` when `games(id=A)` is deleted (empirically proven on SQLite `3.49.1` in Section 7).
- Optional Trigger 15 (`BEFORE DELETE ON achievement_events`) awaits explicit user decision (`Decision P2-2`).

### 6.3 Account & Identity Relationships
- `accounts` enforces the biconditional `CHECK`: `'unverified' <=> external_account_id IS NULL`; `'local_detected'|'verified' <=> external_account_id IS NOT NULL AND length(trim(external_account_id)) > 0`.
- All child FKs to `accounts(id)` and `devices(id)` use `ON DELETE RESTRICT` so no raw SQL `DELETE` can silently orphan or destroy owned records; only ordered Phase 7 lifecycle workflows may detach or purge.

### 6.4 Database Initialization & 12-Step Migration Execution (`db.py`)
- `db.py` retains fast `executescript()` compatibility for historical `001`–`022` migrations (or optionally routes all migrations through `split_sql_statements()`, keeping `001`–`022` behavior 100% identical).
- For **v23 (`023_accounts_and_devices.sql`)**, `db.py` executes the authoritative **12-step atomic sequence** (Rev 11 Sec. 10.3 + Plan 11 Sec. 6):
  1. **Pre-Check (Autocommit):** Assert `conn.in_transaction is False`, `PRAGMA foreign_keys == 1`, `PRAGMA user_version == 22`. For file-backed DBs, inspect recovery sentinel first (`check_recovery_blocks_migration`).
  2. **Parse & Disposable `:memory:` v22 Dry-Run:** Split `023` via `sql_splitter.split_sql_statements()` (converting `SqlSplitError` -> `MigrationError`), build fresh `:memory:` v22 (`001`–`022`), run every statement via `mem_conn.execute(stmt)` inside `BEGIN IMMEDIATE ... COMMIT`, assert `integrity_check == [('ok',)]`, `foreign_key_check == []`, and exact expected trigger count (`14` or `15` per `P2-2`), then discard.
  3. **Acquire OS-Kernel Exclusive Lock (`file-backed` only):** `with MigrationLock(db_dir):` acquired **before** pre-flight, backup, and transaction.
  4. **Post-Lock Re-Check & Pre-Flight Health/Timestamp Audit (Read-Only):**
     - Re-check recovery sentinel and `PRAGMA user_version` (if another process already migrated to `23` while waiting for lock, return `23` idempotently!).
     - Assert `PRAGMA integrity_check == [('ok',)]`, `PRAGMA foreign_key_check == []`, and `0` incoming FKs/views/triggers on `game_platform_playtime`.
     - Audit every timestamp in `game_platform_playtime.synced_at` and `sessions.(started_at, ended_at, last_seen_at)` using Phase 1's `is_canonical_utc_ms()` / `normalize_legacy_timestamp_to_utc_ms()`: queue deterministic UTC-ms normalization for parseable offset timestamps; fail closed (`MigrationError`) on any malformed, impossible-calendar, or naive timestamp.
  5. **Verified Standalone Pre-Migration Backup (`file-backed` only):** Record `data_version_before = PRAGMA data_version` and pre-migration snapshot (core table counts + `game_platform_playtime` `SUM(playtime_seconds)` & sorted normalized tuples); call `backup.create_verified_migration_backup(db_path, resolved_backup_dir, target_version=23)` (resolving `resolved_backup_dir = paths.migration_backups_dir(app_dir=app_dir, override_dir=backup_dir)`). Fails closed with 4-part `MigrationBackupError` on any error.
  6. **Open Atomic Boundary:** `conn.execute("BEGIN IMMEDIATE")`.
  7. **Concurrent-Writer Staleness Check & Timestamp Normalization (Inside `BEGIN IMMEDIATE`):**
     - For file-backed DBs: verify `PRAGMA data_version == data_version_before` **AND** live snapshot counts/sums/tuples match Step 5 identically — else `ROLLBACK`, release lock, raise `MigrationConcurrencyError`.
     - Apply any queued parseable-offset timestamp normalizations to canonical `YYYY-MM-DDTHH:MM:SS.mmmZ`.
  8. **Sequential Statement Execution:** Execute each emitted statement from `split_sql_statements()` via `conn.execute(stmt)` under `PRAGMA foreign_keys = ON` inside the single `BEGIN IMMEDIATE` transaction (zero `executescript()`).
  9. **Pre-Commit Data, FK & Complete Rebuilt Schema Audit:**
     - Assert `PRAGMA foreign_key_check == []`.
     - Assert exact row counts across all 7 core tables, exact `game_platform_playtime` `SUM` & sorted normalized tuples.
     - Assert `0` migrated `sessions` with `origin_scope != 'legacy_pre_v23'`.
     - Assert truthful conservative `achievements.ownership_origin` backfill (`'account'` for `platform_import`/RA, `'standalone'` for `shadps4`/`rpcs3`, `'legacy_unknown'` for all others) and `0` fabricated `account_id`/`device_id`.
     - Assert all migrated `game_platform_playtime` rows have `account_id IS NULL, device_id IS NULL, counter_covered_until IS NULL, exact_covered_until IS NULL, coverage_mode = 'unknown'`.
     - Audit `sqlite_master`, `PRAGMA table_info`, `PRAGMA foreign_key_list`, `PRAGMA index_list` for all new/rebuilt tables, indexes, and exact trigger names (`14` or `15` per `P2-2`).
  10. **Version Bump & Commit:** `conn.execute("PRAGMA user_version = 23")`, `conn.execute("COMMIT")`.
  11. **Post-Commit Verification & Unlock:** Assert `user_version == 23`, `foreign_keys == 1`, `integrity_check == [('ok',)]`, `foreign_key_check == []`; exit `MigrationLock`.
  12. **Atomic Rollback & Cleanup (On Any Error in Steps 6–10):** `ROLLBACK` to exact v22; assert `PRAGMA foreign_keys == 1` in `finally`; release `MigrationLock`; raise `MigrationError` / `MigrationConcurrencyError`.

### 6.5 Migration Locking & Concurrency
- `MigrationLock(db_dir)` guards Steps 4–11 on file-backed DBs.
- Post-lock `PRAGMA user_version` re-check guarantees two processes racing into migration never double-run `023` (second process sees `user_version == 23` after lock acquisition and returns cleanly).
- `PRAGMA data_version` + snapshot staleness check inside `BEGIN IMMEDIATE` detects any non-lock-aware writer that mutated the DB between Step 5 backup and Step 6 write lock (`MigrationConcurrencyError`), ensuring the verified backup on disk ALWAYS matches the exact pre-migration state.

### 6.6 Verified Backup Creation
- Uses Phase 1's `paths.migration_backups_dir(app_dir=app_dir, override_dir=backup_dir)` and `backup.create_verified_migration_backup()` verbatim — fail-closed 4-part `MigrationBackupError`, zero silent redirection, non-overwriting `-1`/`-2` atomic finalization, isolated `?mode=ro&immutable=1` manifest verification.

### 6.7 Recovery Sentinel Handling (`Decision P2-3`)
Exact sentinel-state policy in `db.py` (for file-backed DBs):

| `.migration_recovery_state.json` State | `open_database()` when `current == target` (no pending migration) | `migrate()` when `target > current` (pending migration) |
|---|---|---|
| Absent or `acknowledged` (`acknowledged: true`) | Allowed normally | Allowed normally |
| `recovered_pending_acknowledgment` | **Recommended (`P2-3A`):** Allowed for `v22` operation (or read-only) while strictly blocking `> 22` upgrades; **Strict (`P2-3B`):** Block `open_database()` too until acknowledged | **ALWAYS BLOCKED** (`MigrationRecoveryPendingError`) — prevents automatic v23 re-migration loop! |
| `recovery_in_progress`, `recovery_failed_post_verify`, `recovery_aborted_target_untouched`, or unknown/corrupt JSON | **ALWAYS BLOCKED** (`MigrationRecoveryPendingError` / `MigrationRecoveryManualInterventionError`) — prevents opening a potentially incomplete/interrupted target DB! | **ALWAYS BLOCKED** |

### 6.8 Transaction Boundaries & Rollback
- Single `BEGIN IMMEDIATE ... COMMIT` wraps normalization, DDL, conservative backfill, `game_platform_playtime` rebuild, trigger creation, pre-commit audit, and `PRAGMA user_version = 23`.
- Pre-commit failure -> atomic SQLite `ROLLBACK` to exact v22 (`PRAGMA foreign_keys == 1` restored).
- Post-commit rollback -> dedicated `backup.restore_migration_backup(..., expected_version=22, auto_migrate=False)` leaves DB at verified v22 with `.migration_recovery_state.json` pausing automatic v23 re-migration until `acknowledge_recovery_state()`.

### 6.9–6.12 Application Integration, Event Idempotency, Playtime/Merges, Backup/Recovery Integration
- **Phase 2 Integrates ONLY:** `db.py` <-> Phase 1 foundations (`timeutil.py`, `sql_splitter.py`, `migration_lock.py`, `paths.py`, `backup.py`) + `023_accounts_and_devices.sql`.
- **Explicitly Deferred Out of Phase 2 (Per Plan 11 & Approved Decisions):**
  - `events.py` strict `EventIdempotencyConflictError` + atomic 5-caller updates (`Decision D Option D1` + `Decision I Option 3A`) -> **Phase 3/4 atomic cutover**.
  - `accounts.py`, `devices.py`, `credentials.py`, `discovery.py` -> **Phase 3**.
  - `sessions.py`, `unlocks.py`, `adapters/valorant.py`, other adapters, `runs.py`, `registry.py` (`merge_games()`) -> **Phase 4**.
  - `save_lineage.py`, `game_saves.py`, `elden_ring_save.py`, `watchers.py` -> **Phase 5**.
  - `playtime.py` interval algebra & monotonic coverage watermarks -> **Phase 6**.
  - `impact_digest.py` & destructive workflows -> **Phase 7**.
  - `dedup.py`, `friends.py`, `server.py`, `cli.py`, `portable.py`, `backup.py:export_snapshot()` & v23 auto-migration cutover -> **Phase 8**.
  - Disposable copy of real user DB rehearsal -> **Phase 9**.

### 6.13 Testing & Regression Coverage
Detailed in Section 10 below (isolated `:memory:` and `tmp_path` fixtures only; zero live DB access).

---

## 7. SQLite `3.49.1` Compatibility Investigation (Task 3 — Empirically Tested!)

### 7.1 Test Method (Zero Modifications to Application Repo or Live DB)
Executed an isolated read-only Python `3.13.5` / SQLite `3.49.1` probe extracting the **exact verbatim Section 2.3 SQL DDL** from `10-schema-v23-proposal-rev11.md`, parsing it through Phase 1's `sql_splitter.split_sql_statements()`, and applying `001`–`022` + `023` sequentially inside `BEGIN IMMEDIATE ... COMMIT` onto **completely independent fresh databases per case** in **both** `:memory:` and file-backed WAL (`tempfile.TemporaryDirectory()`) modes with `PRAGMA foreign_keys = ON`.

### 7.2 Splitter Verification on Exact Rev 11 Section 2.3 SQL
- **Status:** **EMPIRICALLY TESTED & PASSED** on SQLite `3.49.1`.
- **Result:** `50` complete SQL statements emitted, **`14 / 14`** exact Rev 11 triggers emitted as single intact statements (including `sessions_canonical_timestamps_insert` and `sessions_canonical_timestamps_update` with nested Gregorian `CASE ... END`), `50 / 50` passed `sqlite3.complete_statement()`, executed cleanly inside `BEGIN IMMEDIATE ... COMMIT` with `PRAGMA integrity_check == [('ok',)]` and `PRAGMA foreign_key_check == []`.

### 7.3 Independent-Fixture Results for Cases `6.1`–`6.6` on SQLite `3.49.1`

| Case | SQL Operation (Independent Fresh DB Per Case) | `:memory:` Result (SQLite `3.49.1`) | File-Backed `WAL` Result (SQLite `3.49.1`) | Status vs. Rev 11 / Task 3 |
|---|---|---|---|---|
| **6.1** | `DELETE FROM games WHERE id = 1;` (`ON DELETE SET NULL`) | **SUCCEEDED** (`games(id=1)` deleted; `row 10.game_id = None`; `payload = '{"v":1}'`; `0` FK errors) | **SUCCEEDED** (`games(id=1)` deleted; `row 10.game_id = None`; `payload = '{"v":1}'`; `0` FK errors) | **PASSED** — Proves SQLite `3.49.1` deletes parent before firing child `BEFORE UPDATE` trigger; **no cascade-flag fallback required!** |
| **6.2** | `UPDATE achievement_events SET game_id = 2 WHERE id = 10;` (`1 -> 2`) | **REJECTED** (`IntegrityError` from `achievement_events_game_id_guard`; `game_id` stays `1`) | **REJECTED** (`IntegrityError`; `game_id` stays `1`) | **PASSED** |
| **6.3** | `UPDATE achievement_events SET game_id = 2 WHERE id = 11;` (`NULL -> 2`) | **REJECTED** (`IntegrityError` from `achievement_events_game_id_guard`; `game_id` stays `None`) | **REJECTED** (`IntegrityError`; `game_id` stays `None`) | **PASSED** |
| **6.4** | `UPDATE achievement_events SET game_id = NULL WHERE id = 10;` (manual `1 -> NULL` while parent exists) | **REJECTED** (`IntegrityError` from `achievement_events_game_id_guard`; `game_id` stays `1`) | **REJECTED** (`IntegrityError`; `game_id` stays `1`) | **PASSED** |
| **6.5 (Plan 11)** | `UPDATE achievement_events SET game_id = NULL WHERE id = 11;` (`NULL -> NULL` no-op) | **SUCCEEDED** (`game_id` stays `None`) | **SUCCEEDED** (`game_id` stays `None`) | **PASSED** (matches Plan 11 Sec. 6D Case 6.5) |
| **6.5 (Task 3) / 6.6 (Plan 11)** | 6 independent `UPDATE achievement_events SET <col> = ...` (`idempotency_key`, `event_type`, `source`, `payload`, `occurred_at`, `received_at`) | **6 / 6 REJECTED** (`IntegrityError` from `achievement_events_immutable_fields`) | **6 / 6 REJECTED** (`IntegrityError`) | **PASSED (6 / 6)** |
| **6.6 (Task 3)** | `DELETE FROM achievement_events WHERE id = 10;` (Direct event deletion) | **SUCCEEDED (`remaining = 0`)** — *NOT blocked by Rev 11's 14 triggers!* | **SUCCEEDED (`remaining = 0`)** — *NOT blocked by Rev 11's 14 triggers!* | **SPEC GAP IDENTIFIED -> `Decision P2-2`** (Rev 11 Sec. 2.3 has no `BEFORE DELETE` trigger; Plan 11 Sec. 6D had labeled the 6-column `UPDATE` suite as Case 6.6) |

### 7.4 Tested Facts vs. Remaining Untested Assumptions
- **Now Empirically Proven on SQLite `3.49.1`:** `ON DELETE SET NULL` trigger ordering for Case 6.1, all `achievement_events` `UPDATE` guards (Cases 6.2–6.5 & all 6 historical columns), and exact Rev 11 Section 2.3 DDL parsing & execution via `split_sql_statements()`.
- **Still Untested (To Be Verified in Phase 2 Execution):** Multi-row `UPDATE` intermediate uniqueness behavior during Phase 7's `seq_offset` shift, all remaining 12 triggers' full edge-case matrices (Gregorian `CHECK`s/triggers, ownership transition guards, watermark monotonicity, Branch A/B/C save `CHECK`s), and real-data v22 timestamp hygiene (strictly Phase 9 on a disposable backup copy).

---

## 8. File-by-File Blueprint (Phase 2 vs. Explicitly Deferred)

Zero invented files or functions — every entry maps to verified files in `Dolphiny-1412/Achievement-tracker`:

| File | Current Responsibility | Intended Phase 2 Changes | Dependencies | Required Tests | Risks | Phase Assignment |
|---|---|---|---|---|---|---|
| `src/achievement_tracker/migrations/staged/023_accounts_and_devices.sql` *(under `P2-1A`)* OR `migrations/023_accounts_and_devices.sql` *(under `P2-1B`)* | Does not yet exist | Author verbatim Rev 11 Section 2.3 DDL (`14` triggers, or `15` triggers if `P2-2A` approved). | Phase 1 `sql_splitter.py`; Decisions `P2-1` & `P2-2` | Splitter test, SQLite `3.49.1` Cases 6.1–6.6, direct-SQL invariant tests | Premature auto-migration if placed directly in `migrations/` without staging guard | **Phase 2 (Batch `2A`)** |
| `src/achievement_tracker/db.py` | Connection setup, `discover_migrations()`, `migrate()`, `_apply()` (`executescript`), `open_database()` | Add `MigrationConcurrencyError`, `DEFAULT_AUTO_MIGRATE_TARGET = 22`, staged v23 loader (`include_staged` / explicit `target_version`), and 12-step atomic v23 runner integrating `sql_splitter`, `timeutil`, `migration_lock`, `paths`, and `backup` (with recovery-sentinel checks per `P2-3`). Keep `001`–`022` behavior 100% intact. | Phase 1 (`timeutil`, `sql_splitter`, `migration_lock`, `paths`, `backup`), Batch `2A` | Full disposable v22→v23 migration, concurrency, timestamp normalization/abort, rollback, recovery sentinel & non-looping drill | Regressing `001`–`022` tests, leaking `PRAGMA foreign_keys = 0` on rollback, or triggering migration on live v22 DB | **Phase 2 (Batch `2C`)** |
| `src/achievement_tracker/backup.py` | Live backup, `restore_database()`, Phase 1 verified migration backup & recovery | **Zero required edits** under `P2-1A` (`discover_migrations()` remains `22`). Under `P2-1B`, verify `restore_database()` respects `DEFAULT_AUTO_MIGRATE_TARGET` so v22 restore doesn't auto-migrate to v23 during Phases 2–7. | `db.py` | Existing `test_backup.py`, `test_migration_backup.py`, `test_migration_recovery.py` | Accidental v23 jump during user restore under `P2-1B` | **Phase 2 (Read-only under `P2-1A` / minor guard under `P2-1B`)** |
| `src/achievement_tracker/{timeutil,sql_splitter,migration_lock,paths}.py` | Hardened Phase 1 utilities | **None** — consumed directly by `db.py` as-is. | None | Existing 118 Phase 1 tests | None | **Phase 1 (Complete)** |
| `tests/test_migration_023_sql_gate.py` *(new)* | Does not yet exist | Permanent pytest suite for `test_split_sql_statements_rev10_triggers_and_case_nesting`, `test_achievement_events_immutability_sqlite_3491` (Cases 6.1–6.6 on independent `:memory:` & `wal_tmp` fixtures), Gregorian timestamp checks, ownership transition guards, `identity_state`, watermarks, and Branch A/B/C save constraints. | Batches `2A`, `2B` | Direct-SQL verification on SQLite `3.49.1` | Shared fixture state across cases (prevented by fresh fixture per case) | **Phase 2 (Batches `2A`–`2B`)** |
| `tests/test_migration_023_engine.py` *(new)* | Does not yet exist | Permanent pytest suite for `db.py`'s 12-step v22→v23 engine: populated data & playtime tuple preservation, conservative `ownership_origin` backfill, legacy session `origin_scope`, offset timestamp normalization, fail-closed naive/impossible timestamp abort, concurrent writer `MigrationConcurrencyError`, lock race idempotency, mid-migration rollback to v22, and `restore_migration_backup()` non-looping recovery drill. | Batch `2C` | Disposable `tmp_path` & `:memory:` fixtures only | Touching live DB (strictly forbidden; all paths under `tmp_path`) | **Phase 2 (Batch `2D`)** |
| `src/achievement_tracker/events.py` | `record_event()` (`ON CONFLICT DO NOTHING`) | None in Phase 2 — strict `EventIdempotencyConflictError` MUST ship atomically with all 5 callers (`Decision D Option D1`). | Phase 3/4 | Phase 3/4 | Breaking live callers if enabled early | **Deferred (Phase 3/4 Atomic)** |
| `src/achievement_tracker/credentials.py`, `discovery.py` | OS Credential Manager, Steam VDF discovery | None in Phase 2. | Phase 2 | Phase 3 | N/A | **Deferred (Phase 3)** |
| `src/achievement_tracker/{sessions,unlocks,runs,registry}.py`, `adapters/*.py` | v22 writers (6 trigger-incompatible sites audited in Sec. 5.3) | None in Phase 2 (protected by Phase 2 staging gate `P2-1`). | Phases 2 & 3 | Phase 4 | Breaking 349 baseline tests if v23 auto-migrated early | **Deferred (Phase 4)** |
| `src/achievement_tracker/{game_saves,elden_ring_save,watchers}.py` | Save parsers & watchers | None in Phase 2. | Phase 4 | Phase 5 | N/A | **Deferred (Phase 5)** |
| `src/achievement_tracker/playtime.py` | v22 scalar playtime | None in Phase 2 (protected by staging gate `P2-1`). | Phases 4 & 5 | Phase 6 | N/A | **Deferred (Phase 6)** |
| `src/achievement_tracker/{dedup,friends,server,cli,connector,portable}.py` | Queries, HTTP/TCP APIs, CLI, portable bundle | None in Phase 2 (`server.py:560` read-only connection verified safe). Final v23 auto-migration cutover occurs in Phase 8 once all writers are aligned. | Phases 3–7 | Phase 8 | N/A | **Deferred (Phase 8)** |

---

## 9. Independently Verifiable Implementation Batches (Task 4)

Each batch is small, atomic, and independently verifiable before moving to the next:

### Batch `2A` — Migration `023` SQL Asset & SQLite `3.49.1` Runtime Gate
- **Objective:** Author `023_accounts_and_devices.sql` verbatim from Rev 11 Section 2.3 (staged per `P2-1`, 14 or 15 triggers per `P2-2`) and codify the permanent splitter + SQLite `3.49.1` runtime gate tests.
- **Exact Expected Files:** `src/achievement_tracker/migrations/staged/023_accounts_and_devices.sql` *(if `P2-1A`)* or `src/achievement_tracker/migrations/023_accounts_and_devices.sql` *(if `P2-1B`)*; `tests/test_migration_023_sql_gate.py`.
- **Dependencies:** Phase 1 (`aca7e0c`), Decisions `P2-1` & `P2-2`, and `OP-P2`.
- **Tests:** `test_split_sql_statements_rev10_triggers_and_case_nesting`; `test_achievement_events_immutability_sqlite_3491` (Cases `6.1`–`6.6` on independent `:memory:` and `tmp_path` WAL fixtures).
- **Acceptance Criteria:** `50` (or `51` with Trigger 15) complete statements, `14/14` (or `15/15`) triggers intact, every independent Case `6.1`–`6.6` matches expected outcome on SQLite `3.49.1`, `467 / 467` existing tests untouched and passing.
- **Risks / Failure Conditions:** Any false split inside `CASE ... END`; any Case `6.1`–`6.6` failure; any accidental regression to `discover_migrations()` under `P2-1A`.
- **User Decisions Required:** `P2-1`, `P2-2`, `OP-P2`.

### Batch `2B` — Direct-SQL Schema Invariant Test Suite
- **Objective:** Verify every database-level `CHECK`, `UNIQUE`, `FK`, and `TRIGGER` in `023` directly against SQLite `3.49.1` independent of Python helpers.
- **Exact Expected Files:** `tests/test_migration_023_sql_gate.py` *(extended)*.
- **Dependencies:** Batch `2A`.
- **Tests:** `test_canonical_utc_timestamp_gregorian_enforcement` (all timestamp columns + `sessions` Triggers 10–11), `test_ownership_transition_guards` (all 5 guarded tables: Triggers 1–4, 7–9, 12, 13), biconditional `identity_state`, 3-way coverage watermark `CHECK` + Trigger 14 monotonicity, and Branch A/B/C save `CHECK`s + 3 unique indexes.
- **Acceptance Criteria:** 100% of permitted transitions pass and 100% of forbidden transitions raise `sqlite3.IntegrityError` on disposable SQLite `3.49.1` DBs.
- **Risks / Failure Conditions:** Any impossible calendar date (Feb 30, 1900-02-29, Apr 31) accepted; any `A -> B` or `D1 -> D2` reassignment allowed; any backward watermark accepted.

### Batch `2C` — `db.py` 12-Step Atomic Migration Engine
- **Objective:** Upgrade `db.py` with `MigrationConcurrencyError`, staging gate (`DEFAULT_AUTO_MIGRATE_TARGET = 22`), recovery-sentinel enforcement (`P2-3`), disposable `:memory:` v22 dry-run, lock-before-backup (`MigrationLock`), pre-flight health & Gregorian timestamp audit/normalization, `create_verified_migration_backup()`, `BEGIN IMMEDIATE` + `data_version`/snapshot staleness check, sequential `conn.execute(stmt)`, pre-commit full schema/data/trigger audit, `PRAGMA user_version = 23`, post-commit verification, and safe rollback.
- **Exact Expected Files:** `src/achievement_tracker/db.py` *(plus `backup.py:158` guard only if `P2-1B` is selected)*.
- **Dependencies:** Batches `2A` & `2B`, Decision `P2-3`.
- **Tests:** All existing `test_db.py`, `test_backup.py`, `test_migration_backup.py`, `test_migration_recovery.py` tests remain 100% green (`467 / 467`).
- **Acceptance Criteria:** `open_database()` stays safely at `v22` by default; explicit `migrate(..., target_version=23)` executes all 12 steps cleanly on both `:memory:` and `tmp_path` file-backed DBs.
- **Risks / Failure Conditions:** Breaking `001`–`022` custom-directory tests in `test_db.py`; leaving `PRAGMA foreign_keys = 0` after rollback; failing to release `MigrationLock` on exception; silently redirecting backups.

### Batch `2D` — End-to-End Disposable Migration, Concurrency, Rollback & Recovery Drill Suite
- **Objective:** Exhaustively test the complete `db.py` v22→v23 engine against realistic populated disposable databases, injected faults, concurrent writers, and post-commit v22 recovery.
- **Exact Expected Files:** `tests/test_migration_023_engine.py`.
- **Dependencies:** Batch `2C`.
- **Tests:** Full populated v22→v23 upgrade (row counts, playtime `SUM` & sorted tuples, conservative `ownership_origin` backfill, `legacy_pre_v23` sessions, `NULL` unknown watermarks), parseable offset timestamp normalization (`+02:00` -> UTC ms), fail-closed naive/impossible timestamp abort (DB stays exact v22), unwritable backup dir fail-closed 4-part `MigrationBackupError`, concurrent writer `MigrationConcurrencyError`, lock-race second-process idempotency (`23`), mid-migration injected failure atomic rollback to exact v22 (`foreign_keys == 1`), AND post-commit `restore_migration_backup(..., expected_version=22, auto_migrate=False)` proving `open_database(..., target_version=23)` raises `MigrationRecoveryPendingError` until `acknowledge_recovery_state()`.
- **Acceptance Criteria:** Every positive and fault-injection test passes 100% in `tmp_path` / `:memory:` with zero live DB access.
- **Risks / Failure Conditions:** Any lost/mutated row, any false-positive or missed staleness detection, any automatic re-migration loop after v22 recovery.

### Batch `2E` — Complete Regression Verification & Live-DB Non-Modification Sign-Off
- **Objective:** Execute full verification matrix (`py_compile`, `349` original baseline, `118` Phase 1, all new Phase 2 suites, full combined suite) and read-only live DB check before reporting Phase 2 completion for acceptance review.
- **Exact Expected Files:** None (verification & reporting only).
- **Dependencies:** Batches `2A`–`2D`.
- **Acceptance Criteria:** 100% pass rate (`exit code 0`), live DB verified read-only untouched at `PRAGMA user_version = 22`, Phase 3 remains not started.

---

## 10. Complete Phase 2 Test Matrix

| Suite File | Test Group | Fixture Scope | Must Verify |
|---|---|---|---|
| `tests/test_migration_023_sql_gate.py` | Splitter on actual `023` SQL | `:memory:` | All 8 Rev 11 Sec. 11 conditions; 14 (or 15) triggers intact; 0 nested-`CASE` splits |
| `tests/test_migration_023_sql_gate.py` | `test_achievement_events_immutability_sqlite_3491` | Fresh `:memory:` + fresh `tmp_path` WAL per case | Independent Cases `6.1`–`6.6` (zero shared state) |
| `tests/test_migration_023_sql_gate.py` | Gregorian `CHECK`s & `sessions` triggers | `:memory:` | Leap/non-leap Feb 29 (`1900`/`2000`/`2024`/`2026`/`2100`), Feb 30, Apr/Jun/Sep/Nov 31, year `0000`/`0001`/`9999`/`10000`, `HH=24`, `mm/ss=60` |
| `tests/test_migration_023_sql_gate.py` | Ownership transition guards (5 tables) | `:memory:` | All permitted `X -> NULL` / origin-scoped links pass; all `A -> B`, `D1 -> D2`, cross-origin, retroactive links fail |
| `tests/test_migration_023_sql_gate.py` | `accounts`, watermarks & Branch A/B/C save `CHECK`s | `:memory:` | Biconditional `identity_state`, 3-way coverage watermark + Trigger 14 monotonic guard, Branch A/B/C save exclusivity & 3 unique indexes |
| `tests/test_migration_023_engine.py` | Populated v22→v23 lossless migration | `tmp_path` WAL + `:memory:` | Exact row counts, playtime `SUM` & sorted tuples, conservative `ownership_origin` backfill, `legacy_pre_v23` sessions, `NULL` watermarks, all triggers/indexes |
| `tests/test_migration_023_engine.py` | Timestamp hygiene pre-flight | `tmp_path` WAL | Parseable offsets normalized to UTC ms; naive/impossible timestamps abort cleanly at v22 |
| `tests/test_migration_023_engine.py` | Locking, backup & concurrency faults | `tmp_path` WAL + subprocess | Unwritable backup dir 4-part error; concurrent writer `MigrationConcurrencyError`; lock-race idempotency; mid-migration `ROLLBACK` to exact v22 |
| `tests/test_migration_023_engine.py` | Post-commit v22 recovery & non-looping sentinel | `tmp_path` WAL | `restore_migration_backup(..., auto_migrate=False)` restores verified v22; subsequent v23 migration raises `MigrationRecoveryPendingError` until `acknowledge_recovery_state()` |
| Existing `39` test files | Unmodified baseline + Phase 1 | Isolated `tmp_path` / `:memory:` | **`467 / 467` PASS** (zero regressions) |

---

## 11. Backup & Recovery Strategy

1. **Pre-Migration Backup:** Mandatory fail-closed `create_verified_migration_backup()` inside `MigrationLock` before `BEGIN IMMEDIATE`, writing to `paths.migration_backups_dir()` (Decision B `Option B1` + Decision G `Option 1A`) with non-overwriting `-1`/`-2` finalization and isolated `?mode=ro&immutable=1` manifest verification.
2. **Pre-Commit Failure:** Atomic SQLite `ROLLBACK` returns DB to exact `v22`, `PRAGMA foreign_keys == 1` verified in `finally`, lock released, verified backup preserved on disk.
3. **Post-Commit Recovery:** Dedicated `backup.restore_migration_backup(..., expected_version=22, auto_migrate=False)` creates a non-destructive safety copy of the v23 DB, swaps in the verified v22 backup safely across Windows WAL/SHM states, verifies post-swap v22 parity in isolation, and leaves `.migration_recovery_state.json` in `recovered_pending_acknowledgment` so startup never re-triggers v23 automatically until explicit user acknowledgment.

---

## 12. Risks, Mitigations & Unresolved Technical Questions

| Risk / Question | Severity | Mitigation / Resolution Path |
|---|---|---|
| **1. Premature v23 Auto-Migration Breaking v22 Writers & Baseline Tests** | **Critical** | Resolved cleanly by **Decision `P2-1`** (staging `023` behind `P2-1A` or `P2-1B` so `open_database()` stays at `v22` until Phase 8 completes all writers). |
| **2. Direct `DELETE FROM achievement_events` Unblocked Under Rev 11's 14 Triggers** | **Moderate** | Empirically confirmed in Section 7.3; resolved explicitly via **Decision `P2-2`** (optional Rev 11 Addendum D adding Trigger 15 `achievement_events_no_delete`). |
| **3. Sentinel Blocking Behavior for `open_database()` on Verified Recovered v22 DB** | **Moderate** | Resolved explicitly via **Decision `P2-3`** (`P2-3A` allows v22 operation while blocking `>22` upgrades vs. `P2-3B` blocking `open_database()` until acknowledged). |
| **4. `db.py` `discover_migrations()` Custom-Directory Compatibility** | **Low** | Preserve full migration to `latest` whenever callers pass a custom `directory != MIGRATIONS_DIR` so `test_db.py`'s synthetic migration tests remain 100% compatible. |
| **5. Real User Live v22 DB Timestamp Hygiene** | **Low (Deferred to Phase 9)** | Never test live DB in Phase 2; audit a disposable `backup_database()` copy during Phase 9 rehearsal before any live upgrade authorization. |
| **6. Unrelated `server.py:560` Direct Read Connection During Recovery** | **Low** | `_read_connection` sets `PRAGMA query_only = ON` and never runs migrations; during active recovery, all application processes are stopped per Plan 11 Sec. 6A. |

---

## 13. Required User Decisions Before Phase 2 Implementation

### Decision `P2-1` — Phase 2 Migration `023` Staging Boundary
- **`P2-1A` *(Recommended)* — Staged Subdirectory (`src/achievement_tracker/migrations/staged/023_accounts_and_devices.sql`):** `discover_migrations()` continues returning `001`–`022` (`latest == 22`), preserving **all `467 / 467` existing tests with zero edits** and guaranteeing zero accidental auto-migration of the live v22 DB during Phases 2–7. `db.py` loads `023` explicitly via `migrate(..., target_version=23, include_staged=True)` in Phase 2–7 tests, and Phase 8 moves the single file up one directory into `migrations/` for final cutover.
- **`P2-1B` — Direct Placement (`migrations/023_accounts_and_devices.sql`) + `DEFAULT_AUTO_MIGRATE_TARGET = 22`:** Places `023` directly in `migrations/`, caps default `open_database()` / `migrate()` / `restore_database()` at `22` until Phase 8, and updates `tests/test_db.py:23` to separate `latest_discovered (23)` from `default_auto_migrate_target (22)`.

### Decision `P2-2` — Direct `DELETE FROM achievement_events` (Stage 0.10 Task 3 Case `6.6`)
- **`P2-2A` *(Recommended)* — Approve Minimal Rev 11 Addendum D (Trigger 15: `achievement_events_no_delete`):** Add `BEFORE DELETE ON achievement_events` raising `ABORT` (updating trigger count `14 -> 15` in Rev 11 / Plan 11). Zero conflict with any workflow (even account/device purges preserve `achievement_events`), and makes SQLite directly enforce append-only non-deletion (Task 3 Case `6.6`).
- **`P2-2B` — Keep Exact 14 Triggers From Rev 11 Untouched:** Do not add a `BEFORE DELETE` trigger; keep `test_achievement_events_immutability_sqlite_3491` strictly aligned with Plan 11 Sec. 6D Cases `6.1`–`6.6` (6-column `UPDATE` immutability).

### Decision `P2-3` — `open_database()` Behavior Under `recovered_pending_acknowledgment` Sentinel
- **`P2-3A` *(Recommended)* — Block Pending Migrations Only (`target_version > current`), Always Block Interrupted/Failed Recovery States:** If `.migration_recovery_state.json` is `recovery_in_progress`, `recovery_failed_post_verify`, `recovery_aborted_target_untouched`, or malformed, block BOTH `open_database()` and `migrate()`. If it is `recovered_pending_acknowledgment`, block any pending migration (`target_version > current`) with `MigrationRecoveryPendingError` while still allowing the user to run the verified v22 app until they explicitly acknowledge recovery.
- **`P2-3B` — Strictly Block All `open_database()` Calls Until Acknowledged:** Require explicit `acknowledge_recovery_state()` before even v22 `open_database()` succeeds.

### Operational Gate `OP-P2` — Phase 2 Implementation Authorization (Separate Explicit Gate)
- **`OP-P2-APPROVE`:** Authorize executing Batches `2A`–`2E` on disposable test databases only (live DB strictly untouched at `v22`, Phase 3 not started).
- **`OP-P2-DEFER`:** Keep Phase 2 planning-only for now while reviewing Document 36.

```text
Decision P2-1 (023 Staging Boundary):        [ P2-1A | P2-1B ]
Decision P2-2 (Event DELETE Trigger 15):     [ P2-2A | P2-2B ]
Decision P2-3 (Recovery Sentinel Policy):    [ P2-3A | P2-3B ]
Gate OP-P2   (Authorize Phase 2 Execution):  [ OP-P2-APPROVE | OP-P2-DEFER ]
```

---

## 14. Explicit Authorization Status

- **Stage 0.10 (`Decision C2` — Detailed Phase 2 Planning):** **COMPLETED.**
- **Phase 2 Implementation (`023_accounts_and_devices.sql`, `db.py` changes, application tests):** **NOT STARTED & NOT AUTHORIZED.**
- **Live Database (`%LOCALAPPDATA%\AchievementTracker\tracker.db`):** **UNTOUCHED AT `PRAGMA user_version = 22`.**
- **Application Repository (`Dolphiny-1412/Achievement-tracker`):** **UNMODIFIED AT `aca7e0c47f6730f1775e7987b589ad1b617c7c5c`.**
