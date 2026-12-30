# Achievement Tracker — Stage 0.11: Phase 2 Decision Resolution Report

> **Authorization Status:** **DECISION PREPARATION ONLY.** Phase 2 implementation has **NOT started** and remains **NOT AUTHORIZED**. Zero application source files, zero application tests, zero SQL migrations (`023_accounts_and_devices.sql` does **not** exist), and zero bytes of the live v22 database were modified.
>
> **Purpose:** Provide complete codebase-audited evidence, isolated disposable SQLite `3.49.1` experiment results, side-by-side option comparisons, and a full cross-decision compatibility matrix so you can make informed, explicit selections on **`P2-1`**, **`P2-2`**, **`P2-3`**, and the separate **`OP-P2`** implementation gate.

---

## 1. Verified Repository State

Independently verified against both local checkouts and remote `origin/main` before running any analysis:

| Repository | Branch | Verified Local `HEAD` == `origin/main` == Remote `refs/heads/main` | Working Tree State |
|---|---|---|---|
| **Application (`Dolphiny-1412/Achievement-tracker`)** | `main` | `aca7e0c47f6730f1775e7987b589ad1b617c7c5c` (`Phase 1: harden migration backup and recovery foundations`) | Clean apart from the `8` intentionally untracked `docs/architecture/04..11*.md` drafts; `db.py` untouched; `023` absent (`22` migrations present) |
| **Documentation (`Dolphiny-1412/achievement-tracker-schema-proposals`)** | `main` | `cc1aee4641fbc515623e530c39b64d48edaed224` (`Document 36: Stage 0.10 Detailed Phase 2 Implementation Plan`) | Clean prior to adding Document `37` + `README.md` index update |

- **Confirmed Authoritative Reference:** `36-stage0-10-phase2-detailed-implementation-plan.md`, `10-schema-v23-proposal-rev11.md`, `11-schema-v23-implementation-plan.md`.
- **Next Sequential Document Number Verified:** **`37`** (`37-stage0-11-phase2-decision-resolution.md`).
- **Live Database Protection:** `%LOCALAPPDATA%\AchievementTracker\tracker.db` was **never opened or touched** during Stage 0.11; all experiments ran exclusively on disposable `:memory:` and `tempfile.TemporaryDirectory()` databases on Python `3.13.5` / SQLite `3.49.1`.

---

## 2. Decision `P2-1` — Migration `023` Staging Strategy

### 2.1 Codebase Evidence Inspected
- `src/achievement_tracker/db.py:83-102`: `discover_migrations()` uses non-recursive `directory.glob("*.sql")` and requires contiguous numbering from `001`.
- `src/achievement_tracker/backup.py:158-182`: normal user `restore_database()` computes `latest = discover_migrations()[-1][0]`, rejects backups with `ver > latest` (`SchemaTooNewError`), and calls `migrate(dst_conn)`.
- `pyproject.toml:26-27`: `[tool.setuptools.package-data]` specifies `achievement_tracker = ["migrations/*.sql", "ui/*", "rulesets/*.json"]` (non-recursive).
- `src/achievement_tracker/portable.py:272-276`: `build_portable_bundle()` copies the package directory via `shutil.copytree(pkg_src, dst_pkg, ignore=shutil.ignore_patterns("__pycache__", "*.pyc", "*.pyo"))`.
- `tests/test_db.py:22-23`: asserts `latest = db.discover_migrations()[-1][0]; assert db.schema_version(conn) == latest == 22`.
- Six live v22 writers (`sessions.py:167`, `unlocks.py:177`, `adapters/valorant.py:489`, `playtime.py:250-252`, `registry.py:379`, `registry.py:390-392`) are incompatible with v23 triggers until Phases 3–8 complete.

### 2.2 Side-by-Side Comparison

| Dimension | Option `P2-1A` — Staged Subdirectory (`migrations/staged/023_accounts_and_devices.sql`) | Option `P2-1B` — Main `migrations/` Directory + `DEFAULT_AUTO_MIGRATE_TARGET = 22` |
|---|---|---|
| **Migration Discovery** | `discover_migrations()` stays at `001`–`022` (`latest == 22`, empirically verified in Experiment 3). Explicit `include_staged=True` / `target_version=23` loads `staged/023_accounts_and_devices.sql`. | `discover_migrations()` immediately jumps to `001`–`023` (`latest == 23`), creating a split between "discovered latest (23)" and "auto-migrate cap (22)". |
| **Startup Behavior** | `open_database()` / `migrate()` cannot see `023` at all during Phases 2–7 — zero code path can accidentally upgrade a v22 DB. | Relies on every `migrate()` / `open_database()` / `restore_database()` caller honoring `DEFAULT_AUTO_MIGRATE_TARGET = 22`. |
| **Packaging (`pyproject.toml` & `portable.py`)** | `setuptools` wheels (`migrations/*.sql`) automatically **exclude** the unfinished staged file. `portable.py`'s `copytree` would copy `staged/`, where it remains completely inert to `discover_migrations()` (and `"staged"` can optionally be added to `ignore_patterns` if desired). | Both `setuptools` wheels (`migrations/*.sql`) AND `portable.py` bundles ship `023_accounts_and_devices.sql` inside the live `migrations/` directory before v23 writers exist. |
| **Accidental Execution Risk** | **Near zero** — requires explicit `include_staged=True` AND `target_version=23`. | **Higher** — any tool/test calling `discover_migrations()` assumes `23` is active; **`backup.py:158`** (`restore_database()`) would accept a v23 backup into a v22-writer app (bypassing `SchemaTooNewError`) unless `backup.py` is also modified! |
| **Recovery Impact** | Zero edits needed in `backup.py`. `restore_database()` keeps `latest == 22`; `restore_migration_backup(..., expected_version=22)` stays unchanged. | Requires patching `backup.py:158` so `restore_database()` caps at `DEFAULT_AUTO_MIGRATE_TARGET` instead of `discover_migrations()[-1][0]`. |
| **Testing Impact** | **All `467 / 467` existing tests pass with ZERO edits** (including `test_db.py:23`, `test_migration_backup.py`, `test_migration_recovery.py`). | Breaks `tests/test_db.py:23` (`assert db.schema_version(conn) == latest == 22`), requiring edits to existing baseline tests during Phase 2. |
| **Maintainability & Phase 8 Cutover** | Single clean cutover in Phase 8: `git mv migrations/staged/023_accounts_and_devices.sql migrations/023_accounts_and_devices.sql` and remove `include_staged`. | Single constant bump (`22 -> 23`) in Phase 8, plus reverting temporary `backup.py:158` / `test_db.py` workarounds. |

### 2.3 Recommendation for `P2-1`
**Strongly Recommend `Option P2-1A` (Staged Subdirectory).** It requires zero edits to `backup.py` or existing baseline tests, prevents unfinished v23 DDL from being packaged into `setuptools` wheels, eliminates accidental `restore_database()` schema-version drift, and provides a clean one-command Phase 8 cutover.

---

## 3. Decision `P2-2` — Direct `achievement_events` Deletion Protection

### 3.1 Codebase & Schema Investigation
- **Why Direct Deletion Currently Succeeds:** Rev 11 Section 2.3 defines `14` triggers total. Triggers 5 and 6 guard `BEFORE UPDATE` on `achievement_events` (`achievement_events_immutable_fields` and `achievement_events_game_id_guard`), but Rev 11 includes **no `BEFORE DELETE ON achievement_events` trigger**. (In Plan 11 Section 6D, Case `6.6` referred to the 6-column `UPDATE` immutability checks; Stage 0.10 Task 3 explicitly added direct `DELETE FROM achievement_events` testing.)
- **Existing Application Cleanup Paths Audited:** Full-repo search across every file in `src/achievement_tracker/` and `tests/` confirmed **zero** occurrences of `DELETE FROM achievement_events` anywhere in the codebase. The sole `achievement_events` mutation is `registry.py:379` (`UPDATE achievement_events SET game_id = ?`), already scheduled for removal under approved **Decision A (`Option A1`)** in Phase 4.
- **Legitimate Foreign-Key Actions & Lifecycle Workflows Audited:**
  - `DELETE FROM games` -> triggers `ON DELETE SET NULL` on `achievement_events.game_id` (`UPDATE`, not `DELETE`) and `ON DELETE CASCADE` on `achievements` -> `achievement_unlocks`.
  - `purge_account` / `purge_standalone` -> `DELETE FROM achievements` cascades to `achievement_unlocks` (which holds `event_id REFERENCES achievement_events(id) ON DELETE SET NULL`, referencing `achievement_events` as a parent, never deleting it).
  - Pre-commit migration rollback -> SQLite `ROLLBACK` removes Trigger 15 cleanly.
  - Post-commit recovery (`restore_migration_backup()`) -> atomic file swap of the verified v22 `.db` file (zero `DELETE FROM achievement_events` SQL).

### 3.2 Isolated SQLite `3.49.1` Experiment Evidence (Experiment 1)
Tested verbatim Rev 11 Section 2.3 SQL + proposed Trigger 15 (`achievement_events_no_delete`: `BEFORE DELETE ON achievement_events BEGIN SELECT RAISE(ABORT, 'achievement_events rows are append-only and cannot be deleted'); END;`) on **both** `:memory:` and file-backed `WAL` disposable SQLite `3.49.1` databases with `PRAGMA foreign_keys = ON`:
- **Splitter Check:** `51` complete statements, **`15 / 15` triggers intact**, `all_complete = True`.
- **Case 6.1 (`DELETE FROM games WHERE id = 1` with child `achievements` + `achievement_unlocks.event_id = 10`):** **SUCCEEDED** on both `:memory:` and `WAL` (`ev10.game_id = None`, `achievements = 0`, `unlocks = 0`, `0` FK errors) — **proves Trigger 15 does NOT interfere with `ON DELETE SET NULL` or child cascades!**
- **Case 6.6 (`DELETE FROM achievement_events WHERE id = 10`):** **REJECTED** (`sqlite3.IntegrityError: achievement_events rows are append-only and cannot be deleted`, `remaining = 1`) on both `:memory:` and `WAL`.
- **Account Purge Cascade (`DELETE FROM achievements WHERE account_id = 1` + `DELETE FROM accounts WHERE id = 1`):** **SUCCEEDED** on both `:memory:` and `WAL` (`ev10_intact = True`, `ev10.game_id = 1`, `0` FK errors).
- **Pre-Commit Rollback:** Cleanly rolled back to `PRAGMA user_version = 22` with `0` triggers remaining.

### 3.3 Side-by-Side Comparison

| Dimension | Option `P2-2A` — Add Trigger 15 (`achievement_events_no_delete`) via Rev 11 Addendum D | Option `P2-2B` — Preserve Existing 14-Trigger Rev 11 Spec |
|---|---|---|
| **Append-Only Enforcement** | Enforced strictly at the SQLite layer for **both** `UPDATE` and `DELETE` (matches Stage 0.10 Task 3 Case `6.6`). | Enforced in SQLite for `UPDATE` only; `DELETE FROM achievement_events` remains permitted by raw SQL/bugs. |
| **Compatibility with `ON DELETE SET NULL` & Purges** | **Empirically verified 100% compatible** on SQLite `3.49.1` (`:memory:` & `WAL`). | Compatible (already verified in Stage 0.10). |
| **Decision A (`Option A1`) Alignment** | Strengthens Decision A without weakening any invariant. | Preserves Decision A as written in Rev 11. |
| **Documentation Update Required** | Requires explicit user authorization for a minimal **Rev 11 Addendum D** (adding Trigger 15 + updating pre-commit audit trigger count `14 -> 15` in Rev 11 / Plan 11). | Zero documentation edits to Rev 11 or Plan 11 (aligns Phase 2 tests strictly to Plan 11 Sec. 6D Cases `6.1`–`6.6`). |

### 3.4 Recommendation for `P2-2`
**Recommend `Option P2-2A` (Add Trigger 15 via Explicit Minimal Rev 11 Addendum D).** Experiment 1 proved zero compatibility conflicts with `ON DELETE SET NULL`, child cascades, account/device purges, migration rollback, or recovery, and it closes the last SQLite-layer gap in append-only event immutability.

---

## 4. Decision `P2-3` — Recovery Acknowledgment Policy

### 4.1 Codebase & Empirical Investigation (Critical Discovery!)
Inspecting all application entrypoints revealed that **every primary user entrypoint calls `open_database(db_path)` before starting any UI or service**:
- `_cmd_tray` (`cli.py:2580`): `open_database(db_path).close()` before starting the Windows System Tray, HTTP dashboard, or monitor (`Launch in System Tray.vbs` runs via silent `pythonw.exe`!).
- `_cmd_serve` (`cli.py:2221`): `open_database(db_path).close()` before binding the HTTP dashboard (`make_server()`).
- `_cmd_connector` (`cli.py:2197`): `open_database(db_path).close()` before starting the TCP connector.
- `_cmd_status` (`cli.py:1587`), `_cmd_export` (`cli.py:1624`), and `server.py:2776` (all POST write routes): call `open_database(db_path)`.
- Only `_cmd_backup` (`cli.py:1600`, calls `backup_database()`), `_cmd_restore` (`cli.py:1613`, calls `restore_database()`), and `server.py:560` (`_read_connection()`, `PRAGMA query_only = ON`) bypass `open_database()`.

**Crucial Phase 1 Interaction Discovered in Experiment 2 (`backup.py:856-862`):**
In Phase 1's `acknowledge_recovery_state(db_dir, target_path=db_path)`, passing `target_path` invokes `verify_standalone_backup(target_path, expected_version=22, manifest_path=state.get("backup_manifest"))`, which checks exact byte-level **`sha256`**, `size_bytes`, `table_counts`, and `playtime_seconds_sum` against the original pre-migration backup manifest!
- **`EXP2a`:** Reopening recovered v22 DB via `connect()` + read-only `SELECT` -> `acknowledge_recovery_state(..., target_path=db_path)` **SUCCEEDED**.
- **`EXP2b`:** Reopening recovered v22 DB via `connect()` + performing **any legitimate v22 write** (e.g., adding a game or recording a play session) -> `acknowledge_recovery_state(..., target_path=db_path)` **FAILED** with `BackupError: backup manifest mismatch on 'sha256'`!
- **`EXP2c`:** Calling `acknowledge_recovery_state(..., target_path=None)` after v22 writes **SUCCEEDED**.
- **`EXP2d`:** Calling `acknowledge_recovery_state(..., target_path=db_path)` BEFORE reopening the DB **SUCCEEDED**.

### 4.2 Side-by-Side Comparison

*(Note: Under **BOTH** options, any unsafe/incomplete recovery state — `recovery_in_progress`, `recovery_failed_post_verify`, `recovery_aborted_target_untouched`, or unknown/corrupt sentinel — **ALWAYS blocks both `open_database()` and `migrate()` fail-closed**! The difference applies **solely** to the verified `recovered_pending_acknowledgment` state where Step 7 has already proven exact v22 restoration parity.)*

| Dimension | Option `P2-3A` — Allow Verified v22 Operation; Block Pending Migrations (`target_version > current`) | Option `P2-3B` — Block ALL `open_database()` Calls Until Acknowledged |
|---|---|---|
| **Startup, Tray & Web UI** | Tray (`_cmd_tray`), Dashboard (`_cmd_serve`), Monitor, Connector, `status`, and `export` all start and work immediately at verified `v22` while any `v23` upgrade remains paused (`MigrationRecoveryPendingError`). | **Blocks Tray, Dashboard, Connector, `status`, and `export` from starting at all** until acknowledged (`Launch in System Tray.vbs` exits silently via `pythonw.exe`!). |
| **Background Services** | Safe — background monitor & connector continue recording v22 activity without triggering a v23 re-migration loop. | Blocked completely until manual CLI acknowledgment (no UI can start to show a recovery banner). |
| **Read-Only Access & Backup** | `server.py:_read_connection` and `_cmd_backup` work normally; dashboard is reachable to display a recovery banner (Phase 8). | `_cmd_backup` still works, but `server.py` cannot start because `_cmd_serve` fails at `cli.py:2221` before binding HTTP. |
| **Retry & Acknowledgment Contract** | **Requires one small, clean Phase 2 adjustment to `backup.py:acknowledge_recovery_state()`:** when `target_path` is passed after v22 operation, verify live v22 health (`PRAGMA integrity_check == ok`, `PRAGMA foreign_key_check == []`, `PRAGMA user_version == expected_version` via `?mode=ro`) rather than requiring unchanged pre-write `backup_manifest` SHA-256 (keeping optional `require_exact_backup_parity: bool = False` for immediate pre-open verification). | Zero change needed to `backup.py:acknowledge_recovery_state()` (exact `backup_manifest` SHA-256 holds because zero writes occurred), **but** requires adding an explicit CLI recovery-acknowledgment command (and/or special-casing `_cmd_serve`/`_cmd_tray` startup) so Windows users are never locked out! |
| **Safety Against Re-Migration Loop** | **100% protected** — `migrate()` blocks any `target_version > current` until explicitly acknowledged, and unsafe/incomplete sentinels always block `open_database()`. | **100% protected** — blocks both `open_database()` and `migrate()` until acknowledged. |

### 4.3 Recommendation for `P2-3`
**Recommend `Option P2-3A` (Allow Verified v22 Operation While Blocking Pending Upgrades, Paired With Live-Health Acknowledgment Verification in `backup.py`).** It guarantees zero accidental v23 re-migration loops AND strict fail-closed blocking on every interrupted/failed recovery state, while never bricking the Windows System Tray or Web Dashboard on a verified v22 database.

---

## 5. Cross-Decision Compatibility Matrix (`P2-1` × `P2-2` × `P2-3`)

All eight combinations were evaluated across migration discovery, schema integrity, `backup.py` scope, baseline test impact, and user recovery ergonomics:

| Combo | `P2-1` | `P2-2` | `P2-3` | Compatible? | Required Extra Scope in Phase 2 | Key Risks / Notes |
|---|---|---|---|---|---|---|
| **1 *(Recommended)*** | **`P2-1A`** (Staged) | **`P2-2A`** (Trigger 15) | **`P2-3A`** (Allow v22, block `>22`) | **YES — Optimal** | Minimal **Rev 11 Addendum D** (Trigger 15, count `14 -> 15`) + small `acknowledge_recovery_state()` live-health check update in `backup.py` (with regression test). | Zero baseline test edits (`467/467` untouched); zero accidental v23 execution; SQLite enforces full append-only non-deletion; Tray/UI never bricked post-recovery. |
| **2** | **`P2-1A`** (Staged) | **`P2-2B`** (14 triggers) | **`P2-3A`** (Allow v22, block `>22`) | **YES** | `acknowledge_recovery_state()` live-health check update in `backup.py`. Zero Rev 11 edits. | Direct `DELETE FROM achievement_events` remains unblocked at SQLite layer. |
| **3** | **`P2-1A`** (Staged) | **`P2-2A`** (Trigger 15) | **`P2-3B`** (Block all `open_database`) | **YES (with UX caveat)** | Minimal Rev 11 Addendum D. Zero `backup.py` ack edits. | **UX Risk:** `_cmd_tray`/`_cmd_serve`/`_cmd_status` refuse to start post-recovery until a CLI acknowledge command is added (Phase 2 or Phase 8). |
| **4** | **`P2-1A`** (Staged) | **`P2-2B`** (14 triggers) | **`P2-3B`** (Block all `open_database`) | **YES (with UX caveat)** | Zero Rev 11 edits; zero `backup.py` edits. | Both direct `DELETE` gap AND Tray/UI post-recovery lockout risk. |
| **5** | **`P2-1B`** (Main dir + cap) | **`P2-2A`** (Trigger 15) | **`P2-3A`** (Allow v22, block `>22`) | **YES (extra edits)** | Rev 11 Addendum D + `backup.py:158` cap guard + `backup.py` ack health update + edit `tests/test_db.py:23`. | Unfinished `023` packaged into `setuptools` wheels (`migrations/*.sql`); baseline test `test_db.py:23` must be altered. |
| **6** | **`P2-1B`** (Main dir + cap) | **`P2-2B`** (14 triggers) | **`P2-3A`** (Allow v22, block `>22`) | **YES (extra edits)** | `backup.py:158` cap guard + `backup.py` ack health update + edit `tests/test_db.py:23`. | Same `P2-1B` packaging/test trade-off + direct `DELETE` gap. |
| **7** | **`P2-1B`** (Main dir + cap) | **`P2-2A`** (Trigger 15) | **`P2-3B`** (Block all `open_database`) | **YES (highest friction)** | Rev 11 Addendum D + `backup.py:158` cap guard + edit `tests/test_db.py:23`. | Combines `P2-1B` packaging/discovery risk with `P2-3B` Tray/UI lockout. |
| **8** | **`P2-1B`** (Main dir + cap) | **`P2-2B`** (14 triggers) | **`P2-3B`** (Block all `open_database`) | **YES (highest friction)** | `backup.py:158` cap guard + edit `tests/test_db.py:23`. | Highest combined risk across all three dimensions. |

### Genuinely Necessary Sub-Implications Surfaced by Cross-Decision Analysis
1. **If `P2-2A` is selected:** Explicitly authorizes **Rev 11 Addendum D** (adding Trigger 15 `achievement_events_no_delete` to `10-schema-v23-proposal-rev11.md` and updating trigger count `14 -> 15` in `10` & `11`) before Batch `2A`.
2. **If `P2-3A` is selected:** Explicitly includes updating `backup.py:acknowledge_recovery_state()` (plus a regression test) so post-recovery v22 writes do not cause a false `sha256` manifest mismatch when the user later acknowledges recovery (while retaining `require_exact_backup_parity=True` as an opt-in mode when verifying an untouched restored file).
3. **If `P2-3B` is selected:** Notes that a CLI recovery-acknowledgment entrypoint (e.g., `achievement-tracker acknowledge-recovery`) becomes operationally necessary before v23 ships so Windows users are not locked out of Tray/Dashboard startup after a v22 recovery.

---

## 6. Summary of Isolated Disposable Experiment Evidence

All three experiments executed read-only on Python `3.13.5` / SQLite `3.49.1` using `:memory:` and `tempfile.TemporaryDirectory()` fixtures (zero live DB access, zero repo edits):

| Experiment | What Was Tested | Observed Output | Exit Code |
|---|---|---|---|
| **Exp 1 (`P2-2`)** | Rev 11 Sec. 2.3 + Trigger 15 through `split_sql_statements()`, Case `6.1` (`DELETE games` w/ child `achievements` + `unlocks -> event 10`), Case `6.6` (`DELETE achievement_events`), Account Purge cascade, pre-commit `ROLLBACK` (both `:memory:` & `wal_tmp`) | `51` statements, `15/15` triggers, `all_complete=True`; Case `6.1` **SUCCEEDED** (`fks=0`); Case `6.6` **REJECTED** (`IntegrityError`, `remaining=1`); Account Purge **SUCCEEDED** (`ev10_intact=True`, `fks=0`); `ROLLBACK` -> `v22`, `0` triggers | **`0`** |
| **Exp 2 (`P2-3`)** | `restore_migration_backup()` -> `recovered_pending_acknowledgment`, followed by: (a) WAL read-only reopen + ack w/ `target_path`, (b) WAL reopen + v22 write + ack w/ `target_path`, (c) after v22 write ack w/ `target_path=None`, (d) immediate ack before reopen w/ `target_path` | `2a` **SUCCEEDED**; `2b` **FAILED** (`BackupError: backup manifest mismatch on 'sha256'`); `2c` **SUCCEEDED**; `2d` **SUCCEEDED** | **`0`** |
| **Exp 3 (`P2-1`)** | `db.discover_migrations()` on temp `migrations/` containing `001_a.sql`, `002_b.sql`, and `staged/003_c.sql` | Returned `[(1, '001_a.sql'), (2, '002_b.sql')]` — `staged/` is 100% invisible to normal discovery | **`0`** |

---

## 7. Exact Decisions Required From You

Please submit your explicit choices below. Recommendations are **not** approvals.

```text
Decision P2-1 (Migration 023 Staging):
  [ P2-1A (Recommended: staged subdirectory migrations/staged/023_accounts_and_devices.sql)
  | P2-1B (Main migrations/ dir + DEFAULT_AUTO_MIGRATE_TARGET = 22 + backup.py/test_db.py edits) ]

Decision P2-2 (Direct achievement_events DELETE Protection):
  [ P2-2A (Recommended: Approve minimal Rev 11 Addendum D adding Trigger 15 achievement_events_no_delete)
  | P2-2B (Preserve existing 14-trigger Rev 11 spec without BEFORE DELETE trigger) ]

Decision P2-3 (Recovery Acknowledgment Policy):
  [ P2-3A (Recommended: Allow verified v22 operation while blocking >22 upgrades + update acknowledge_recovery_state() live-health check)
  | P2-3B (Block ALL open_database() calls until acknowledged — requires CLI recovery-acknowledge flow) ]

Operational Gate OP-P2 (Separate Explicit Phase 2 Implementation Authorization):
  [ OP-P2-APPROVE (Authorize executing Batches 2A–2E on disposable test DBs only; live DB stays untouched at v22)
  | OP-P2-DEFER   (Record P2-1/P2-2/P2-3 decisions only; do not begin Phase 2 implementation yet) ]
```

---

## 8. Implementation Authorization Status

- **Stage 0.11 (Phase 2 Decision Resolution):** **COMPLETED.**
- **Phase 2 Implementation:** **NOT STARTED & NOT AUTHORIZED.**
- **Application Repository (`Dolphiny-1412/Achievement-tracker`):** **UNTOUCHED AT `aca7e0c47f6730f1775e7987b589ad1b617c7c5c`.**
- **Live Database (`%LOCALAPPDATA%\AchievementTracker\tracker.db`):** **UNTOUCHED AT `PRAGMA user_version = 22`.**
