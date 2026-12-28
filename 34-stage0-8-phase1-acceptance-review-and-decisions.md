# Achievement Tracker — Stage 0.8: Independent Phase 1 Acceptance Review & Next Authorization Decisions

> **Review Verdict:** All reported Phase 1 deliverables, file boundaries, and test counts were **independently reproduced and verified** on Python `3.13.5` / SQLite `3.49.1`: **`349 / 349`** baseline tests passed, **`98 / 98`** Phase 1 tests passed (including **`11 / 11` `R1`–`R11`**), and **`447 / 447`** combined tests passed (`exit code 0`). The live database remains untouched at **`PRAGMA user_version = 22`** (`integrity_check = ok`, `0` FK violations), `db.py` has `0` diff, `023_accounts_and_devices.sql` does not exist, and all eight untracked `docs/architecture/` drafts remain untouched.
>
> **Independent Code-Audit Findings:** Line-by-line source inspection identified **four concrete minor/moderate edge-case caveats** (1 empirically reproduced in `timeutil.py`, 2 defensive edge cases in `backup.py`, and 1 test-coverage gap for Step `6b-i` in `test_migration_recovery.py`). None break any existing test or Rev 11 primary workflow, and all four are documented transparently in Section 2 so you can choose cleanly between **A1**, **A2**, or **A3**.
>
> **Strict Boundaries Preserved:** Zero source edits, zero Phase 1 commits/pushes in `Achievement-tracker`, zero `db.py` edits, zero migration `023`, zero live DB changes, and **Phase 2 remains NOT STARTED & NOT AUTHORIZED**.

---

## 1. Repository State & Scope Verification (Task 1)

### 1.1 Documentation Repository (`Dolphiny-1412/achievement-tracker-schema-proposals`)
- **Verified Commit Prior to This Report:** `36aeadb2687f5c5fbe1d1ae3541054ebe9f3a827` (`HEAD == origin/main`, clean working tree).
- **Required Reports Read Completely:** `32-phase1-completion-report.md`, `33-stage0-7-execution-reconciliation-report.md`, plus authoritative references `10-schema-v23-proposal-rev11.md` and `11-schema-v23-implementation-plan.md`.

### 1.2 Application Repository (`Dolphiny-1412/Achievement-tracker`)
- **Branch & HEAD:** `main`, `HEAD == origin/main == 74a04a5ba1080f0f16156608f4105fe61e67e1cf`.
- **External Pre-Push Bundle:** `Achievement-tracker-pre-push-74a04a5.bundle` (`989,153` bytes) independently re-verified via `git bundle verify` (`exit code 0`, `"is okay"`, `"The bundle records a complete history."`).
- **Tracked Working-Tree Diff (`git diff --numstat`):** Strictly additive (`1,466 insertions(+), 0 deletions(-)` across 3 files; every diff hunk is `-N,0` — zero pre-existing lines deleted or edited):
  - `src/achievement_tracker/timeutil.py` (`+81 / -0`, `4,966` bytes)
  - `src/achievement_tracker/paths.py` (`+41 / -0`, `4,561` bytes)
  - `src/achievement_tracker/backup.py` (`+1,344 / -0`, `64,530` bytes)
- **New Untracked Phase 1 Foundation Modules (`2` files):**
  - `src/achievement_tracker/sql_splitter.py` (`8,593` bytes)
  - `src/achievement_tracker/migration_lock.py` (`7,025` bytes)
- **New Untracked Phase 1 Test Suites (`6` files; total test files = `39` = `33` original + `6` new):**
  - `tests/test_timeutil_v23.py` (`4,807` bytes)
  - `tests/test_sql_splitter.py` (`4,809` bytes)
  - `tests/test_migration_lock.py` (`3,468` bytes)
  - `tests/test_paths_v23.py` (`3,862` bytes)
  - `tests/test_migration_backup.py` (`6,381` bytes)
  - `tests/test_migration_recovery.py` (`24,568` bytes)
- **Confirmed Untouched & Unstaged:**
  - All `8` pre-existing untracked architecture drafts (`docs/architecture/04-schema-v23-proposal-rev5.md` through `11-schema-v23-implementation-plan.md`): untouched and unstaged.
  - `src/achievement_tracker/db.py`: `0` diff.
  - `pyproject.toml`: `0` diff (zero new dependencies).
  - All `33` original test files: `0` diff.
  - `src/achievement_tracker/migrations/`: `22` files (`001`–`022`); `023_accounts_and_devices.sql` **does not exist**.
- **Scope Match Verdict:** **Exact match** with Document 31 (`OP-3`) and Plan 11 Phase 1 scope.

---

## 2. Independent Line-by-Line Module Audit (Task 1)

### 2.1 `src/achievement_tracker/timeutil.py`
- **Verified Strengths:** Existing 5 symbols untouched; `is_canonical_utc_ms()`, `parse_canonical_utc_ms()`, and `normalize_legacy_timestamp_to_utc_ms()` enforce exact Gregorian calendar validity (rejecting Feb 30, non-leap Feb 29 including `1900`/`2100`, Apr/Jun/Sep/Nov 31, month `00`/`13`, day `00`/`32`, `HH=24`, `mm/ss=60`, year `0000`, year underflow/overflow), truncate sub-ms without rounding, and fail closed on naive timestamps.
- **Finding 1 (Empirically Reproduced — Moderate Edge Case):**
  - `_CANONICAL_UTC_MS_RE` and `_LEGACY_ISO_WITH_TZ_RE` use `$` (instead of `\Z`) and default Unicode `\d` (without `re.ASCII`).
  - Read-only empirical probe on Python `3.13.5` confirmed:
    - `is_canonical_utc_ms("2026-01-01T00:00:00.000Z\n")` -> **`True`** *(25 chars; Python `$` matches before a trailing `\n`!)*
    - `is_canonical_utc_ms("\u0662\u0660\u0662\u0666-\u0660\u0661-\u0660\u0661T\u0660\u0660:\u0660\u0660:\u0660\u0660.\u0660\u0660\u0660Z")` (Arabic-Indic digits) -> **`True`** *(SQLite `GLOB '[0-9]...'` rejects non-ASCII digits!)*
    - `normalize_legacy_timestamp_to_utc_ms("2026-01-01T00:00:00Z\n")` incidentally raises `ValueError` inside `datetime.fromisoformat()`, not at the regex gate.
  - **Impact:** Cannot occur with normal timestamps produced by `to_iso()`, but a malformed input containing a trailing newline or Unicode digits could slip past Python validation and later be rejected by SQLite `CHECK`/trigger constraints. Trivial 2-line fix (`\Z` + `re.ASCII`) if corrected.

### 2.2 `src/achievement_tracker/sql_splitter.py`
- **Verified Strengths:** Faithfully implements Rev 11 Section 10.2: handles all 4 SQLite quote styles (`'...'` with `''`, `"..."` with `""`, `` `...` `` with `` `` ``, `[...]`), `--` line comments (LF & CRLF), non-nesting `/* ... */` block comments treated strictly as whitespace between tokens (including between `CREATE`, `TEMP`/`TEMPORARY`, `TRIGGER`, and `BEGIN`), independent `case_depth` and `trigger_block_depth` tracking, multi-statement lines, standalone `BEGIN IMMEDIATE; ... COMMIT;`, fail-closed EOF/unterminated/unmatched `END` validation, and `sqlite3.complete_statement()` verification on every emitted statement.
- **Minor Observation (Non-Blocking):** Does not strip a leading UTF-8 BOM (`\ufeff`) if a SQL file were ever saved with BOM (`split_sql_statements("\ufeffSELECT 1;")` returns `['\ufeffSELECT 1;']`). Standard UTF-8 without BOM is used across all repository `.sql` files.

### 2.3 `src/achievement_tracker/migration_lock.py`
- **Verified Strengths:** Uses Win32 `CreateFileW` with `_SHARE_NONE = 0` (`use_last_error=True`), 64-bit safe `_INVALID_HANDLE_VALUE = ctypes.c_void_p(-1).value`, retries cleanly on `ERROR_SHARING_VIOLATION (32)` / `ERROR_LOCK_VIOLATION (33)` until monotonic deadline, fails fast on `ERROR_ACCESS_DENIED (5)`, and uses `fcntl.flock(LOCK_EX | LOCK_NB)` on POSIX with proper `fd` cleanup on exception. Empirically verified on Windows that `proc.kill()` immediately frees the kernel lock even though `.migration.lock` remains on disk.
- **Platform Audit Note:** POSIX branch (`fcntl.flock`) was verified by static code inspection only (host OS is Windows `win32`).

### 2.4 `src/achievement_tracker/paths.py`
- **Verified Strengths:** Existing 7 functions untouched. `migration_backups_dir()` implements approved **Decision B (`Option B1`)** and **Decision G (`Option 1A`)** with exact deterministic precedence: `override_dir` -> Portable `<portable_root>/data/backups/` (`portable.flag` beats `pyproject.toml`) -> Dev checkout `<project_root>/backups/` -> Installed `%LOCALAPPDATA%\AchievementTracker\backups\`, never targeting the executable install directory and never altered by `$ACHIEVEMENT_TRACKER_DB`. `local_device_id_path()` remains strictly host-PC local even in Portable USB mode.
- **Minor Observation (Non-Blocking):** Passing an empty string `override_dir=""` would resolve `Path("")` to the current working directory (normal callers pass `None` or a non-empty `Path`).

### 2.5 `src/achievement_tracker/backup.py`
- **Verified Strengths:**
  - All existing functions (`backup_database`, `restore_database`, `export_snapshot`, `write_export_json`) are 100% untouched.
  - `MigrationBackupError` enforces the exact 4-part fail-closed contract (`cause`, `intended_backup_dir`, `corrective_action`, `database_status="unmodified"`) with zero silent directory redirection.
  - `_atomic_move_no_replace()` uses non-overwriting Win32 `MoveFileExW(..., 0)` / POSIX `os.link()` + `os.unlink()` with `-1`/`-2` collision suffixes (verified across same-ms concurrent subprocesses) and is used strictly for finalizing temp files — never as a substitute for copying a live DB.
  - `compute_db_manifest()` / `verify_standalone_backup()` open strictly read-only in isolation via `Path.as_uri() + "?mode=ro&immutable=1"` (safe even with spaces/`#`/`?` in paths), check `PRAGMA integrity_check` + `PRAGMA foreign_key_check` + exact `user_version` + SHA-256 + core table counts + `playtime_seconds_sum`, and never delete sidecars to "repair" a backup.
  - `restore_migration_backup(..., auto_migrate=False)` rejects `auto_migrate=True` (`ValueError`), never invokes `migrate()`, acquires `MigrationLock` first, creates an independently verified non-destructive safety copy keeping `target_path` intact in place (plus explicit opt-in raw forensic `.db`+`-wal`+`-shm` fallback), builds and verifies a staged `.restore-tmp`, writes a durable atomic `.migration_recovery_state.json` sentinel before touching sidecars, explicitly tracks partial `-wal`/`-shm` deletion, verifies post-swap parity read-only in isolation, and blocks startup auto-migration until explicit `acknowledge_recovery_state()`.
- **Finding 2 (Moderate Defensive Edge Case — Unknown Sentinel State Fallthrough):**
  - While `check_recovery_blocks_migration()` fails closed on any non-acknowledged sentinel state, `restore_migration_backup()` (`backup.py:1173–1405`) checks only the four known non-acknowledged states (`recovered_pending_acknowledgment`, `recovery_in_progress`, `recovery_failed_post_verify`, `recovery_aborted_target_untouched`). If `.migration_recovery_state.json` exists with an unrecognized/corrupt `"state"` value, `restore_migration_backup()` falls through to Fresh Recovery instead of failing closed with `MigrationRecoveryManualInterventionError`.
- **Finding 3 (Minor Edge Cases in Recovery Retry Paths):**
  - In `recovery_aborted_target_untouched` (`backup.py:1344–1361`), `can_reuse_safety` compares `user_version` and `table_counts`, but not `playtime_seconds_sum` (so an in-place `UPDATE` preserving row counts between abort and retry would reuse the pre-update safety copy).
  - In `recovery_failed_post_verify` (`backup.py:1293–1306`), `restore_migration_backup()` unconditionally uses `sentinel["backup_source"]` and does not raise `MigrationRecoveryManualInterventionError` if the caller passed a different `backup_path` without `override_backup_source=True` (unlike `recovery_in_progress`).
- **Finding 4 (Minor Test-Coverage Gap in `R6`):**
  - `tests/test_migration_recovery.py::test_r6_fails_at_step6a_sharing_violation_and_step6bi_wal_locked` injects the Step `6a` fault (`_windows_check_exclusive_handle` raising `PermissionError`) and verifies `recovery_aborted_target_untouched` + clean retry reuse, but does not separately inject a Step `6b-i` fault (`_unlink_sidecar` raising `PermissionError` on `-wal` before removal), even though the Step `6b-i` handler is implemented at `backup.py:1577–1595`.

---

## 3. Independently Reproduced Verification Results (Task 2)

Every check below was freshly executed during Stage 0.8 on **Windows (`win32`)**, **Python `3.13.5`**, **SQLite `3.49.1`**, **pytest `9.2.0`** using `.venv\Scripts\python.exe`:

| # | Check | Exact Command (run inside `Achievement-tracker`) | Observed Result | Exit Code |
|---|---|---|---|---|
| **1** | **Static Bytecode Check (`py_compile`)** | `python -m py_compile src/achievement_tracker/{timeutil,sql_splitter,migration_lock,paths,backup}.py tests/test_{timeutil_v23,sql_splitter,migration_lock,paths_v23,migration_backup,migration_recovery}.py` | Clean compile (0 syntax/AST errors across all 11 files) | **`0`** |
| **2** | **External Linters Check** | Check for `ruff`, `mypy`, `flake8` globally and in `.venv\Scripts\` | Not installed in environment or `.venv` (honestly reported; not run) | N/A |
| **3** | **Phase 1 Isolated Suites (`6` files)** | `.\.venv\Scripts\python.exe -m pytest -q tests/test_timeutil_v23.py tests/test_sql_splitter.py tests/test_migration_lock.py tests/test_paths_v23.py tests/test_migration_backup.py tests/test_migration_recovery.py` | **`98 passed in 10.42s`** | **`0`** |
| **4** | **`R1`–`R11` Recovery Matrix Verbose** | `.\.venv\Scripts\python.exe -m pytest -v tests/test_migration_recovery.py` | **`12 passed in 14.04s`** (`test_restore_migration_backup_rejects_auto_migrate_true` + all **`11 / 11` `R1`–`R11`** PASSED) | **`0`** |
| **5** | **Original Baseline Suite (`33` files)** | `.\.venv\Scripts\python.exe -m pytest -q --ignore=tests/test_timeutil_v23.py --ignore=tests/test_sql_splitter.py --ignore=tests/test_migration_lock.py --ignore=tests/test_paths_v23.py --ignore=tests/test_migration_backup.py --ignore=tests/test_migration_recovery.py` | **`349 passed in 117.50s (0:01:57)`** | **`0`** |
| **6** | **Full Combined Suite (`39` files)** | `.\.venv\Scripts\python.exe -m pytest -q` | **`447 passed in 102.42s (0:01:42)`** | **`0`** |
| **7** | **Read-Only Audit Probe (`timeutil.py`)** | Read-only Python snippet probing `is_canonical_utc_ms` / `normalize_legacy_timestamp_to_utc_ms` | Confirmed `trailing_newline_is_canonical: True` and `arabic_digits_is_canonical: True` (Finding 1) | **`0`** |

*(Note: During the full 447-test run, an existing baseline server test logged a benign `Exception occurred during processing of request from ('127.0.0.1', 58922)` disconnect message; all 447 tests passed with exit code `0`.)*

---

## 4. Read-Only Live Database Safety Review (Task 3)

Inspected strictly read-only via SQLite URI `?mode=ro&immutable=1` both **before** and **after** running all test suites (never via `open_database()` or any startup migration path):

| Check | Pre-Test Read-Only Check | Post-Test Read-Only Check | Status |
|---|---|---|---|
| **Live Database Path** | `%LOCALAPPDATA%\AchievementTracker\tracker.db` | `%LOCALAPPDATA%\AchievementTracker\tracker.db` | Identical |
| **File Size** | `11,145,216` bytes | `11,145,216` bytes | **Unchanged** |
| **`PRAGMA user_version`** | **`22`** | **`22`** | **Unchanged** |
| **`PRAGMA integrity_check`** | `[('ok',)]` | `[('ok',)]` | **OK** |
| **`PRAGMA foreign_key_check`** | `0` violations | `0` violations | **0 violations** |
| **`games` Row Count** | `405` | `405` | **Unchanged** |
| **`sessions` Row Count** | `52` | `52` | **Unchanged** |
| **`achievements` Row Count** | `17,392` | `17,392` | **Unchanged** |
| **`achievement_events` / `unlocks` / `playtime` / `runs`** | `1,849` / `1,553` / `138` / `0` | *(same DB file, size & version unchanged)* | **Verified** |
| **`migrations/023_accounts_and_devices.sql`** | Does not exist (`False`) | Does not exist (`False`) | **Absent** |
| **`src/achievement_tracker/db.py`** | `0` diff | `0` diff | **Untouched** |

---

## 5. Remaining Risks & Unverified SQLite `3.49.1` Assumption (Task 4)

### 5.1 Outstanding SQLite `3.49.1` `ON DELETE SET NULL` Trigger-Ordering Assumption
- **Why It Remains Unverified:** `achievement_events_game_id_guard` (`BEFORE UPDATE OF game_id ON achievement_events WHEN NEW.game_id IS NOT NULL OR (OLD.game_id IS NOT NULL AND EXISTS (SELECT 1 FROM games WHERE id = OLD.game_id))`) is part of `migrations/023_accounts_and_devices.sql` (Phase 2), which has **not** been created or authorized. Static analysis cannot guarantee SQLite `3.49.1`'s internal order between parent row removal in `games` and firing the child `BEFORE UPDATE` trigger during `ON DELETE SET NULL`.
- **What the Phase 2 Runtime Test Will Establish:** `test_achievement_events_immutability_sqlite_3491` runs **Cases 6.1–6.6** on **six independent fresh SQLite `3.49.1` fixtures**:
  - **Case 6.1 (MUST SUCCEED):** `DELETE FROM games WHERE id = 1` cascades `achievement_events.game_id` `1 -> NULL` with `0` errors and `PRAGMA foreign_key_check == []`.
  - **Cases 6.2–6.6 (MUST FAIL / `IntegrityError`):** Direct reassignment (`A -> B`), retroactive assignment (`NULL -> B`), manual unlink (`A -> NULL` while parent exists), non-`game_id` column `UPDATE`, and `DELETE FROM achievement_events`.
  - **Mandatory HARD STOP & Fallback Contract:** If Case 6.1 unexpectedly aborts under SQLite `3.49.1`, Phase 2 **must halt immediately** and replace the cascade predicate with a SQLite-verified cascade-scoped guard flag (`BEFORE DELETE`/`AFTER DELETE` on `games`) + user-approved Rev 11 addendum — never weakening `game_id` protection.
- **Does It Affect Phase 1 Acceptance?** **No.** Phase 1 consists purely of standalone v22-compatible utility modules with zero schema, trigger, or migration-runner changes. This assumption gates Phase 2, not Phase 1.

### 5.2 Other Risks Remaining Before Migration `023`
1. **Phase 1 Audit Edge Cases (Findings 1–4 above):** Specifically, Finding 1 (`timeutil.py` `\Z` + `re.ASCII`) and Finding 2 (`backup.py` unrecognized sentinel state fail-closed) are small, low-risk hardening items worth resolving before Phase 2 wires `timeutil.py` and `backup.py` into `db.py`'s pre-flight and recovery gates.
2. **Replacing `db.py`'s `executescript()` Engine:** Current `db.py:_apply()` wraps SQL in `executescript()` with no lockfile, no recovery-sentinel check, no pre-migration verified backup, and no `data_version` staleness check. Phase 2 must replace that cleanly without regressing migrations `001`–`022`.
3. **Real-World v22 Timestamp Hygiene:** Live user data has not yet been dry-run audited against canonical UTC ms normalization (reserved strictly for Phase 9 on a disposable backup copy — never on the live DB).
4. **Atomic Five-Caller Rule (Future Phases 3–5):** Enabling `EventIdempotencyConflictError` requires updating all five live caller surfaces prior to or atomically with activation (approved Decision D `Option D1` + Decision I `Option 3A`).
5. **POSIX Lock/Link Code Paths:** Verified statically only; not yet executed on a Linux/macOS host.

---

## 6. Independent Decisions Required From You (Task 5)

No code changes, commits, pushes to `Achievement-tracker`, or Phase 2 actions will occur until you submit your explicit choices below.

### DECISION A — PHASE 1 ACCEPTANCE

- **A1. Accept Phase 1 as verified** — Accept all 5 foundation modules and 6 test suites as-is (`447 / 447` tests passing, `11 / 11` R1–R11 passing).
- **A2. Accept Phase 1 with specifically documented caveats** — Accept Phase 1 now while formally logging Findings 1–4 (`timeutil.py` `\Z`/`re.ASCII`, `backup.py` unknown-sentinel fail-closed & retry edge cases, Step `6b-i` explicit test, POSIX static-only check) as tracked hardening items to address before Phase 2 migration execution.
- **A3. Request targeted Phase 1 corrections and additional tests first** — Authorize a small, strictly scoped Phase 1 hardening pass fixing Findings 1–4 in `timeutil.py`, `backup.py`, `test_timeutil_v23.py`, and `test_migration_recovery.py`, then re-running the full verification suite before accepting/committing Phase 1.

> **Technical Recommendation:** **`A3`** (a tiny, low-risk ~30-line hardening pass fixing Findings 1–4 before committing Phase 1) — or **`A2`** if you prefer keeping Phase 1 frozen and rolling Findings 1–4 into a pre-Phase-2 ticket.

---

### DECISION B — PHASE 1 PUBLICATION (`Dolphiny-1412/Achievement-tracker`)

**Exact 11 files in scope for `B1` or `B2`:**
- Modified tracked (`3`): `src/achievement_tracker/timeutil.py`, `src/achievement_tracker/paths.py`, `src/achievement_tracker/backup.py`
- New foundation modules (`2`): `src/achievement_tracker/sql_splitter.py`, `src/achievement_tracker/migration_lock.py`
- New isolated test suites (`6`): `tests/test_timeutil_v23.py`, `tests/test_sql_splitter.py`, `tests/test_migration_lock.py`, `tests/test_paths_v23.py`, `tests/test_migration_backup.py`, `tests/test_migration_recovery.py`
- **Explicitly EXCLUDED (never staged/committed):** all `8` untracked `docs/architecture/04..11*.md` drafts, `db.py` (untouched), `migrations/` (untouched).

Options:
- **B1. Authorize a local commit only** — Stage only the 11 Phase 1 files above and create a single clean local commit on `main` (not pushed to GitHub; easy to inspect or revert locally).
- **B2. Authorize commit and push to `Dolphiny-1412/Achievement-tracker`** — Create the clean commit containing only the 11 Phase 1 files and normal fast-forward push to `origin/main` (no `--force`, no `--tags`, zero release workflow triggers).
- **B3. Keep Phase 1 local and uncommitted** — Leave all 11 files in the local working tree for now (natural pairing if you select `A3`, until hardening fixes are re-verified).

---

### DECISION C — PHASE 2 PREPARATION

> **Important Governance Rule:** Regardless of whether you choose `C1`, `C2`, or `C3`, **Phase 2 implementation (`migrations/023_accounts_and_devices.sql`, `db.py` migration engine, and running the SQLite `3.49.1` runtime gate) requires its own separate explicit authorization** and will NOT start automatically.

- **C1. Request a read-only Phase 2 implementation readiness and risk review** — Audit `db.py`, existing migrations `001`–`022`, every `open_database()`/`migrate()` caller, and all Rev 11 Sec. 2.3 DDL/triggers/pre-flight checks in read-only mode to verify exact Phase 2 entry readiness.
- **C2. Request a more detailed Phase 2 implementation plan** — Produce a file-by-file, function-by-function Phase 2 blueprint covering `023_accounts_and_devices.sql`, `db.py`'s 12-step lock-before-backup runner, the exact 6 independent fixtures for `test_achievement_events_immutability_sqlite_3491`, fallback trigger design if Case 6.1 aborts, and exact Phase 2 test matrix.
- **C3. Do not proceed with Phase 2 preparation yet** — Pause Phase 2 preparation until Phase 1 acceptance/publication is completely closed.

---

## 7. Quick Reply Ballot

```text
Decision A (Phase 1 Acceptance):   [ A1 | A2 | A3 ]
Decision B (Phase 1 Publication):  [ B1 | B2 | B3 ]
Decision C (Phase 2 Preparation):  [ C1 | C2 | C3 ]
```
