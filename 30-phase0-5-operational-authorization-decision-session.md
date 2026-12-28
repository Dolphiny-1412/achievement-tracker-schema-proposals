# Achievement Tracker — Phase 0.5: Operational Authorization Decision Session

> **Governance Status:**
> - **All Nine Design Decisions (`9 / 9`):** **`APPROVED`** (`B=Option B1`, `G=Option 1A`, `E=Addendum B`, `C=Option C1`, `H=Option 2B`, `F=Addendum C`, `D=Option D1`, `I=Option 3A`, `A=Option A1`).
> - **Operational Authorization Gates (`OP-1`, `OP-2`, `OP-3`):** **ALL THREE REMAIN `NOT AUTHORIZED`** — awaiting independent explicit user decisions.
> - **Documents `10`–`29`, `Achievement-tracker` source/tests/migrations/Git history, and live SQLite DB (`v22`):** Completely untouched.

---

## 1. Milestone & Independent State Verification

### Schema Documentation Repository (`Dolphiny-1412/achievement-tracker-schema-proposals`)
- **Latest Verified Decision Record:** `29-phase0-4-all-nine-design-decisions-resolved-and-op-gates.md`
- **Verified Local `HEAD` == Remote `origin/main` (prior to this document):** `892e6369afc8afdc6e134b30b125dc4bf205d07e` (working tree clean).
- **All Nine Design Decisions Confirmed Explicitly `APPROVED`:** `B (Option B1)`, `G (Option 1A)`, `E (Addendum B)`, `C (Option C1)`, `H (Option 2B)`, `F (Addendum C)`, `D (Option D1)`, `I (Option 3A)`, **`A (Option A1)`**.
- **All Three Operational Gates Confirmed `NOT AUTHORIZED`:** `OP-1`, `OP-2`, `OP-3`.

### Application Repository (`Dolphiny-1412/Achievement-tracker`) & Live Database *(Independently Re-Verified Read-Only)*
- **Local `HEAD`:** `74a04a5ba1080f0f16156608f4105fe61e67e1cf` (`main`)
- **Remote `origin/main` (`git ls-remote origin`):** `e8ba636cf29cc68b1e9d541681ee03831992b56b` *(unchanged — local changes have NOT been published)*
- **Ahead / Behind:** **`149` ahead, `0` behind** (linear fast-forward; zero divergence)
- **Working Tree:** Tracked tree clean (`0` staged, `0` unstaged); **8 untracked drafts** (`docs/architecture/04..11*.md`) untouched
- **Live SQLite Database (`?mode=ro&immutable=1`):** `%LOCALAPPDATA%\AchievementTracker\tracker.db` -> `11,145,216` bytes, **`PRAGMA user_version = 22`** (untouched)

---

## 2. `OP-1`: Apply Approved Wording Addenda to Rev 11 *(Documentation-Only)*

- **Exact Documents Affected (in `Dolphiny-1412/achievement-tracker-schema-proposals` ONLY):**
  1. `10-schema-v23-proposal-rev11.md`:
     - **Section 10.1 (lines 1153–1154):** Apply approved **Addendum B (`Decision E`)** — align `<portable_root>/backups/` -> `<portable_root>/data/backups/`.
     - **Section 3 item 4 (line 872):** Apply approved **Addendum C (`Decision F`)** — align `AchievementTracker:<provider>:<secret_name>` -> exact live `AchievementTracker:<secret_name>` + approved `Option 2B` precedence (`is_default = 1`: `namespaced > global env > legacy`; `is_default = 0`: `namespaced` ONLY).
  2. *(Optional sub-choice within OP-1)* `11-schema-v23-implementation-plan.md`:
     - Record the approved **Decision D (`Option D1`) atomic 5-caller ordering rule** (updating `record_rule_matches()`, `record_imported_achievements()`, `record_manual_achievement()`, Steam local vs. online, and RetroAchievements softcore/hardcore strictly prior to or atomically with enabling `EventIdempotencyConflictError` in `events.py`) and update Section 11/12 approval status from `PENDING` to `APPROVED (9/9)`.
- **Why Needed:** Eliminates the two verified spec-vs-code contradictions in Rev 11 and removes Plan `11`'s Phase 3 vs. Phases 4–5 ordering gap before implementation starts.
- **What Remains Unchanged:** Every SQL `CREATE TABLE`, `CHECK` constraint, index, all 14 triggers, playtime math, `impact_digest_v2`, migration sequence, R1–R11 recovery matrix, SQLite `3.49.1` runtime gate, and the entire `Achievement-tracker` repository and live v22 database.
- **Verification Plan:** Exact `git diff` review verifying only the targeted lines changed, zero unintended diff across DDL/triggers/formulas, and clean git status.

---

## 3. `OP-2`: Publish the Application Repository (`Dolphiny-1412/Achievement-tracker`)

- **Option B — Fast-Forward Publication of All 149 Local Commits *(Recommended)*:**
  - *Exact Steps:* Create & verify an external offline `git bundle` backup outside the repo (`Achievement-tracker-pre-push-74a04a5.bundle`); re-verify remote `origin/main` is still `e8ba636c`; confirm tracked working tree is clean and the 8 untracked `docs/architecture/` drafts are NOT staged; run plain fast-forward `git push origin main` (no `--force`, no `--tags`); confirm remote `origin/main == 74a04a5ba1080f0f16156608f4105fe61e67e1cf`.
  - *Consequences:*
    - **Visibility:** Makes the full v22 application (`131` tracked files, `22` migrations, `349` tests) and all 149 local commits public on GitHub. Zero new unpublished author emails (`NEW_UNPUBLISHED_IDENTITIES = []`), zero DB/secret/binary/local-path leaks, and zero GitHub Actions/Release triggers (`release-portable.yml` fires only on `v*` tags or manual dispatch; 0 tags exist).
    - **History:** Zero history rewrite; preserves exact SHA `74a04a5...` referenced across Documents `11`–`29`.
    - **Backup & Rollback:** Offline `.bundle` preserves full local snapshot prior to push. Once pushed publicly, public visibility cannot be reliably "un-seen" even if reverted later.
- **Option D — Clean Squashed v22 Public Baseline Commit:**
  - *Exact Steps:* Create & verify external `.bundle` backup + local archive branch `archive/local-151-commits` at `74a04a5`; build a single clean squashed commit of the v22 tree on top of `e8ba636c` (fast-forward, no `--force`) and push that single commit.
  - *Consequences:* Publishes exact v22 files without exposing 149 intermediate commits; changes `main` SHA away from `74a04a5` while keeping full 151-commit history locally in `.bundle` and `archive/local-151-commits`.
- **Option Defer — Keep Local-Only for Now:**
  - *Consequences:* GitHub stays at the 3-file skeleton (`e8ba636c`); zero public exposure until later; does **not** block Phase 1.

*(None of Option B, Option D, or Defer touches the live SQLite v22 database.)*

---

## 4. `OP-3`: Authorize Phase 1 Foundation Implementation

- **Strict Scope (5 Pure Foundation Files + Isolated Phase 1 Tests ONLY):**
  1. `src/achievement_tracker/timeutil.py` *(additive)* — `is_canonical_utc_ms()`, `parse_canonical_utc_ms()`, `normalize_legacy_timestamp_to_utc_ms()` (full Gregorian calendar + UTC ms validation, zero naive guessing).
  2. `src/achievement_tracker/sql_splitter.py` *(new)* — Rev 11 Section 10.2 token-aware `split_sql_statements()` with independent `case_depth` vs. `trigger_block_depth`, all 4 SQLite quote styles, comment-as-whitespace tokenization, CRLF handling, fail-closed unterminated constructs, and `sqlite3.complete_statement()`.
  3. `src/achievement_tracker/migration_lock.py` *(new)* — OS kernel exclusive lockfile (`CreateFileW` share-mode `0` on Windows, `fcntl.flock` on POSIX) with automatic kernel release on abrupt process crash.
  4. `src/achievement_tracker/paths.py` *(additive)* — `is_dev_checkout()`, `migration_backups_dir()` implementing approved **Decision B (`Option B1`) + Decision G (`Option 1A`)**, and host-local `local_device_id_path()`.
  5. `src/achievement_tracker/backup.py` *(additive)* — 4-part fail-closed `MigrationBackupError`, `_atomic_move_no_replace()`, `compute_db_manifest()`, isolated read-only `verify_standalone_backup()`, non-overwriting `create_verified_migration_backup()`, atomic `.migration_recovery_state.json` sentinel helpers, and dedicated non-destructive `restore_migration_backup(..., auto_migrate=False)` (leaving existing `restore_database()` untouched).
  6. **Isolated Phase 1 Test Suites (`tmp_path` / `:memory:` ONLY):** `tests/test_timeutil_v23.py`, `tests/test_sql_splitter.py`, `tests/test_migration_lock.py` (incl. `proc.kill()` crash release), `tests/test_paths_v23.py`, `tests/test_migration_backup.py` (incl. read-only fail-closed, collisions, concurrent backups), and `tests/test_migration_recovery.py` (**full R1–R11 recovery failure-injection matrix**).
- **Mandatory Guardrails & Acceptance Criteria:**
  - **NO** creation or execution of `migrations/023_accounts_and_devices.sql`.
  - **NO** modification of `db.py`'s active migration runner or `PRAGMA user_version` (remains **`22`**).
  - **NO** modification of the live user SQLite database.
  - **Acceptance Gate:** **349 / 349** existing baseline tests + **100%** of new Phase 1 tests (including **11 / 11 R1–R11**) pass on disposable fixtures.
  - **Hard Stop After Phase 1:** Stops cleanly for Phase 1 review — **Phase 2** (creating `023` and running the mandatory SQLite `3.49.1` runtime gate) requires separate future authorization.

---

## 5. Independent Operational Authorization Ballot *(All Pending)*

*(User may authorize any subset independently; approving one gate does NOT authorize any other.)*

- [ ] **`OP-1` (Documentation Addenda):**
  - `Authorize OP-1 (Rev 11 Addenda B & C only)` / `Authorize OP-1 (Rev 11 Addenda B & C + Plan 11 atomic 5-caller/status update)` / `Defer OP-1`
- [ ] **`OP-2` (Publish `Achievement-tracker` Application Repo):**
  - `Authorize Option B (Recommended — external .bundle + fast-forward push 74a04a5)` / `Authorize Option D (external .bundle + clean squashed baseline)` / `Defer OP-2`
- [ ] **`OP-3` (Phase 1 Foundation Implementation):**
  - `Authorize Phase 1 (OP-3)` / `Hold / Defer OP-3`
