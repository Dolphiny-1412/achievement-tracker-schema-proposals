# Achievement Tracker — Phase 0 Decision and Publication Readiness Report

> **Governance Status:** Decision Closure & Publication Preflight **ONLY**.
> - **Reviewed Baseline Commit (`Dolphiny-1412/achievement-tracker-schema-proposals`):** `8946716694d21649863df56ff0d62afe2d6ffb33` (`10` through `15` reconciled).
> - **All Six Approval Items & Three Nuances:** **PENDING EXPLICIT USER APPROVAL** (no recommendation is treated as approval).
> - **Phase 1 Implementation & Application Publication:** **NOT AUTHORIZED / NOT STARTED**. Zero application files modified, moved, or deleted; zero `Achievement-tracker` commits or pushes; live SQLite database untouched at **`PRAGMA user_version = 22`**.

---

## 1. Six-Item Approval Register (Part 1)

| Item | Type | Current Status | Behavior | Justification | Compatibility Implications | Required Tests | Exact Approval Required |
|---|---|---|---|---|---|---|---|
| **Decision A — Event Immutability During Game Merges** | Architectural | **PENDING USER APPROVAL** *(Recommended)* | Remove `UPDATE achievement_events SET game_id = ?` in `src/achievement_tracker/registry.py` (line 379) so deleting `source_id` triggers SQLite `ON DELETE SET NULL` (`game_id: source_id -> NULL`). Replace `ON CONFLICT(game_id, platform)` inside bare `except sqlite3.OperationalError: pass` (lines 390–404) with identity-scoped `game_platform_playtime` merge logic, and match achievements strictly by `(game_id, source, ownership_origin, account_id, device_id, key)` (line 439). | Rev 11's `achievement_events_game_id_guard` forbids `A -> B` on `achievement_events.game_id` (line 379 would abort every merge). Line 390 would silently drop playtime under v23, and line 439 would collapse distinct accounts'/devices' achievements. | **Preserved:** All `achievement_events` rows stay intact & immutable; all unlock history & Timeline visibility remain 100% linked via `achievement_unlocks.event_id` (verified: no UI/API query filters `achievement_events WHERE game_id = ?`). **Tradeoff:** Non-unlock raw `custom_event` rows (`unlocks.py:244-256`) lose their SQL `game_id` link (`NULL`) when `source_id` is deleted unless captured in JSON `payload`. Depends on Phase 2 SQLite 3.49.1 Case 6.1 gate. | `test_achievement_events_immutability_sqlite_3491` (Cases 6.1–6.6 on independent SQLite 3.49.1 fixtures), `test_merge_games_v23_provenance_and_playtime`. | Explicit **Approve / Reject / Modify** on Decision A (acknowledging non-unlock `custom_event` `game_id -> NULL` tradeoff). |
| **Decision B — Backup Destinations** | Implementation Compatibility | **PENDING USER APPROVAL** *(Blocked on Nuance 1 choice; otherwise Recommended)* | Implement `migration_backups_dir()` in `src/achievement_tracker/paths.py`: **Portable** (`portable.flag`) -> `<portable_root>/data/backups/`; **Development** (`pyproject.toml`, not frozen, no `portable.flag`) -> `<project_root>/backups/`; **Installed** -> `%LOCALAPPDATA%\AchievementTracker\backups\`. Never target executable install dir; fail closed with 4-part error if unwritable. | Aligns with `paths.py:60-73`, `portable.py:131-134` (`PORTABLE-README.txt`), `installer.py:11-15` (replaces install dir on upgrade), and `.gitignore:24` (`backups/`). | Preserves all existing v22 backups untouched; keeps USB portable bundles 100% self-contained in `data\`; avoids read-only `Program Files` / install dirs. In Dev mode without `portable.flag`, migration backups land in `<project_root>/backups/` (Nuance 1 resolves `$ACHIEVEMENT_TRACKER_DB` behavior). | `test_migration_backups_dir_dev_portable_installed`, `test_migration_backup_readonly_dir_fails_closed_four_part_error`, `test_migration_backup_never_targets_install_dir`, custom-DB override tests. | Explicit **Approve / Reject / Modify** on Decision B **plus** Nuance 1 selection. |
| **Decision C — Credential Namespacing, Legacy Fallback & Post-Commit Cleanup** | Implementation Compatibility | **PENDING USER APPROVAL** *(Recommended with Nuance 2)* | Write v23 secrets to `AchievementTracker:acct:<credential_namespace>:<secret_name>`. Permit legacy read fallback to exact live `AchievementTracker:<secret_name>` **strictly for `is_default = 1` migrated accounts** with no namespaced key yet; **forbid** fallback for secondary/newly added accounts (`is_default = 0`). Restrict global single-tenant env vars (`STEAM_API_KEY`, `PSN_NPSSO`, etc.) to `is_default = 1` only (Nuance 2). Run `CredDeleteW` strictly **after** SQLite `COMMIT` under Rev 11's 3-outcome contract (Outcome A rollback leaves creds intact; Outcome B commits + cleans; Outcome C commits + reports `completed_with_pending_credential_cleanup` with idempotent zero-DB-write Retry). | Live `src/achievement_tracker/credentials.py:19-31, 114` uses `AchievementTracker:<secret_name>`, not `<provider>:<secret_name>`. Default-only gating prevents Account #2 from silently authenticating as Account #1; post-commit cleanup prevents DB rollbacks from destroying valid API keys. | Zero credential loss for existing v22 single-account users; strict per-account isolation for multi-account v23 users; zero secrets in SQLite, exports, Friend Snapshots, `local_device_id.json`, logs, or Git. | `test_legacy_credential_fallback_default_account_only`, `test_secondary_account_never_inherits_default_legacy_credential_or_env_var`, `test_credential_cleanup_three_outcomes` (Outcomes A, B, C + Retry). | Explicit **Approve / Reject / Modify** on Decision C **plus** Nuance 2 precedence choice. |
| **Decision D — Strict Event Idempotency & Caller Compatibility** | Implementation Compatibility | **PENDING USER APPROVAL** *(Recommended with Nuance 3)* | Enforce Rev 11 Section 9.2 in `src/achievement_tracker/events.py:48-70`: identical retry `(game_id, event_type, source, canonical_json(payload))` returns `(existing_id, False)`; any mismatch under an existing `idempotency_key` raises `EventIdempotencyConflictError` without modifying the stored row. Update `tests/test_db.py:211-221` to assert both paths, **and** update all 5 live caller surfaces before/alongside enabling strict enforcement: (1) `record_rule_matches()` (`rules.py` + `unlocks.py`), (2) `record_imported_achievements()` (`unlocks.py`), (3) `record_manual_achievement()` (`unlocks.py`), (4) Steam local vs. online sync (`steam_local.py` vs. `adapters/steam.py`), (5) RetroAchievements softcore/hardcore sync (`adapters/retroachievements.py`). | Prevents silent event/provenance corruption on key collisions and enforces Rev 11 Section 9.2. Live audit proved those 5 surfaces currently reuse keys with evolving payloads and would crash routine syncs/evaluations if `events.py` were tightened alone. | Safe for all internal syncs and rule evaluations once the 5 caller surfaces are updated together with `events.py`; buggy external TCP connectors/plugins reusing keys with altered payloads will fail loudly instead of silently losing evidence. | Updated `test_record_event_deduplicates_by_idempotency_key`, `test_evaluate_database_repeated_sessions_no_conflict`, `test_steam_local_then_steam_api_no_conflict`, `test_ra_softcore_then_hardcore_no_conflict`, `test_manual_achievement_retry_behavior`. | Explicit **Approve / Reject / Modify** on Decision D **plus** Nuance 3 manual-retry choice. |
| **Addendum B — Rev 11 Section 10.1 Portable Path** | Documentation-Only Alignment | **PENDING USER APPROVAL** *(Recommended)* | Update `10-schema-v23-proposal-rev11.md` Section 10.1 (lines 1153–1154) from `<portable_root>/backups/` to `<portable_root>/data/backups/`. | Aligns authoritative Rev 11 prose with verified live `paths.py:60-73` and `portable.py:131-134` (`PORTABLE-README.txt`). | Zero architectural or schema impact; eliminates spec-vs-code contradiction. | Covered by Decision B portable path tests. | Explicit **Approve / Reject** on Addendum B. |
| **Addendum C — Rev 11 Section 3.4 Legacy Credential Key** | Documentation-Only Alignment | **PENDING USER APPROVAL** *(Recommended)* | Update `10-schema-v23-proposal-rev11.md` Section 3 item 4 (line 872) from `AchievementTracker:<provider>:<secret_name>` to `AchievementTracker:<secret_name>` (default migrated account `is_default = 1` only). | Aligns authoritative Rev 11 prose with verified live `credentials.py:19-31, 114`. | Zero architectural or schema impact; eliminates spec-vs-code contradiction. | Covered by Decision C legacy fallback tests. | Explicit **Approve / Reject** on Addendum C. |

---

## 2. Unresolved Nuances Register (Exact Choices for User Decision)

| # | Nuance | Recommended Option | Alternative Option | Impact on Implementation |
|---|---|---|---|---|
| **1** | **Decision B — Custom `$ACHIEVEMENT_TRACKER_DB` path in Development Mode** | **Option 1A (Recommended):** Retain `<project_root>/backups/` for development checkouts even when `$ACHIEVEMENT_TRACKER_DB` points elsewhere, unless an explicit `override_dir` (e.g., `--backup-dir`) is supplied. Always fail closed if unwritable. | **Option 1B:** Whenever `$ACHIEVEMENT_TRACKER_DB` is explicitly set to a custom path outside the default roots, derive `<custom_db_dir>/backups/` instead. | Affects `paths.py:migration_backups_dir()` in **Phase 1**. Portable (`<portable_root>/data/backups/`) and Installed (`%LOCALAPPDATA%\AchievementTracker\backups\`) are unaffected. |
| **2** | **Decision C — Global Environment Variable Precedence (`STEAM_API_KEY`, `PSN_NPSSO`, etc.)** | **Option 2A (Recommended):** Restrict global single-tenant env vars strictly to `is_default = 1` accounts (never `is_default = 0`). Within `is_default = 1`, keep existing `credentials.py:6-9` precedence: **global env var > namespaced OS credential > legacy OS credential** (preserves CLI/CI env-var overrides for the primary account). | **Option 2B:** Restrict global env vars to `is_default = 1`, **and** make a saved namespaced OS credential take precedence over the global env var (env var used only as fallback when no namespaced key is saved). | Affects `credentials.py:resolve_account_secret()` in **Phase 3**. Under both options, secondary accounts (`is_default = 0`) read **only** `AchievementTracker:acct:<ns>:<secret_name>`. |
| **3** | **Decision D — Changed-Title Manual Achievement Retries (`record_manual_achievement()`)** | **Option 3A (Recommended):** Pair `EventIdempotencyConflictError` with updating all 5 caller surfaces in the same change/phase, **and** have `record_manual_achievement()` check existing `achievement_unlocks` before calling `record_event()` so retrying an already-unlocked `(scope_tag, clean_key)` with a changed `clean_title` returns `(existing_record, False)` cleanly (while leaving the original immutable event untouched). | **Option 3B:** Still update the other 4 caller surfaces, but let `record_manual_achievement()` call `record_event()` unconditionally so retrying an already-unlocked manual key with a different `clean_title` raises `EventIdempotencyConflictError`. | Affects `unlocks.py:record_manual_achievement()` in **Phase 4**. |

---

## 3. Verbatim Addenda B & C Proposals *(Rev 11 Currently Untouched)*

### Addendum B — `10-schema-v23-proposal-rev11.md`, Section 10.1 (lines 1153–1154)
- **Original:** `...distinct deployment roots (<project_root>/backups/, <portable_root>/backups/, <app_data_root>/backups/ under %LOCALAPPDATA%\AchievementTracker\, never read-only executable install directory)...`
- **Proposed:** `...distinct deployment roots (<project_root>/backups/, <portable_root>/data/backups/, <app_data_root>/backups/ under %LOCALAPPDATA%\AchievementTracker\, never read-only executable install directory)...` *(explicitly aligned to `paths.py` and `PORTABLE-README.txt`)*.

### Addendum C — `10-schema-v23-proposal-rev11.md`, Section 3 Item 4 (line 872)
- **Original:** `4. **Credential Namespacing:** OS Credential Manager keys use AchievementTracker:acct:<credential_namespace>:<secret_name> with read-fallback to legacy AchievementTracker:<provider>:<secret_name> for the default migrated account. Zero secrets in SQLite, exports, Friend Snapshots, logs, or Git.`
- **Proposed:** `4. **Credential Namespacing:** OS Credential Manager keys use AchievementTracker:acct:<credential_namespace>:<secret_name> with read-fallback to the actual live v22 legacy key format AchievementTracker:<secret_name> (matching credentials.py KNOWN_SECRETS) strictly for the default migrated account (is_default = 1) when no namespaced entry exists. Secondary and newly added accounts never fall back to legacy keys. Zero secrets in SQLite, exports, Friend Snapshots, logs, or Git.`

---

## 4. Phase 1 Implementation Checklist *(NOT Implemented Yet — Pure Foundation Only)*

> **Hard Phase 1 Exclusions:** Does **NOT** create or execute `migrations/023_accounts_and_devices.sql`; does **NOT** modify `db.py`'s active migration runner; does **NOT** change `PRAGMA user_version` (remains **`22`**); does **NOT** touch the live user database; **MUST** keep all **349** existing tests passing.

| Order | Target File | Exact New Functions / Classes | Upstream Dependencies | Dedicated New Test File & Coverage | Acceptance Criteria |
|---|---|---|---|---|---|
| **1** | `src/achievement_tracker/timeutil.py` *(additive)* | `is_canonical_utc_ms(text)`, `parse_canonical_utc_ms(text)`, `normalize_legacy_timestamp_to_utc_ms(text)` | Stdlib (`re`, `datetime`) | `tests/test_timeutil_v23.py` — leap (`2024`, `2000`) & non-leap (`2026`, `1900`, `2100`) Feb 29, Feb 30, Apr 31, month `00`/`13`, day `00`/`32`, `HH=24`, `mm/ss=60`, year `0000`, naive/non-UTC rejection, offset-to-UTC-ms truncation. | 100% pass; existing `utc_now`/`truncate_ms`/`to_iso`/`from_iso` unchanged; zero naive timestamps guessed. |
| **2** | `src/achievement_tracker/sql_splitter.py` *(new)* | `SqlSplitError`, `split_sql_statements(sql_text) -> list[str]` (Rev 11 Section 10.2 two-layer lexer + independent `case_depth` vs. `trigger_block_depth` state machine) | Stdlib (`sqlite3`) | `tests/test_sql_splitter.py` — `'...'` (`''`), `"..."` (`""`), `` `...` `` (`` `` ``), `[...]`, `--` & `/* ... */` comments between `CREATE`/`TEMP`/`TRIGGER`/`WHEN`/`BEGIN`/`CASE`, nested `CASE ... END` inside Rev 10/11 Gregorian triggers, multi-statement lines, fail-closed unterminated constructs & unmatched `END`, `sqlite3.complete_statement()`. | 100% pass; zero false splits on nested `CASE END`; zero unterminated SQL accepted. |
| **3** | `src/achievement_tracker/migration_lock.py` *(new)* | `MigrationLockError`, `MigrationLock` (context manager + `.acquire(timeout_seconds)` / `.release()` via Win32 `CreateFileW` share-mode `0` on Windows, `fcntl.flock` on POSIX) | Stdlib (`ctypes`, `os`, `sys`, `time`, `pathlib`) | `tests/test_migration_lock.py` — exclusive contention blocking second subprocess, clean release on exit, **abrupt subprocess crash (`proc.kill()`) automatic kernel release** allowing immediate re-acquisition. | 100% pass on Windows without stale lockfile deadlocks. |
| **4** | `src/achievement_tracker/paths.py` *(additive)* | `is_dev_checkout(app_dir)`, `migration_backups_dir(app_dir, override_dir)` *(per approved Decision B + Nuance 1)*, `local_device_id_path()` | Stdlib (`os`, `sys`, `pathlib`) | `tests/test_paths_v23.py` — Dev, Portable (`data/backups`), Installed (`%LOCALAPPDATA%\AchievementTracker\backups`), `override_dir`, custom `$ACHIEVEMENT_TRACKER_DB` per Nuance 1, host-local `local_device_id.json` even in Portable mode, never returning install dir. | 100% pass; existing `paths.py` functions unchanged. |
| **5** | `src/achievement_tracker/backup.py` *(additive)* | `MigrationBackupError` (4-part error), `MigrationRecoveryPendingError`, `MigrationRecoveryManualInterventionError`, `_atomic_move_no_replace()`, `compute_db_manifest()`, `verify_standalone_backup()`, `create_verified_migration_backup()`, sentinel helpers (`read_recovery_state`, `write_recovery_state_atomic`, `acknowledge_recovery_state`), dedicated `restore_migration_backup(..., auto_migrate=False)` | `timeutil.py`, `paths.py`, `migration_lock.py`, stdlib (`sqlite3`, `hashlib`, `json`, `ctypes`) | `tests/test_migration_backup.py` (isolated `mode=ro&immutable=1` verification, read-only dir 4-part fail-closed error, atomic no-replace filename collisions, concurrent multi-process backups) + `tests/test_migration_recovery.py` (**full R1–R11 failure-injection matrix**: non-destructive safety copy preserving live WAL target, corrupt-target forensic fallback, Step 2/3/4/6a/6b-ii/6c/7 faults, interrupted `recovery_in_progress` 6-point reuse, partial `-wal`-deleted/`-shm`-failed restart reusing verified artifacts without re-copying incomplete target, `auto_migrate=False`, `user_version == 22`, sentinel blocking auto-remigration until acknowledged). | **100% pass across all new tests + all 11 R1–R11 tests + all 349 existing baseline tests** (verified `349 passed` on disposable `tmp_path`/`:memory:` fixtures; zero live DB access). |

---

## 5. Application Repository Publication Preflight (Part 3 — Independently Verified Read-Only)

**Repository:** `https://github.com/Dolphiny-1412/Achievement-tracker`

### A. Independent Verification Results
| Preflight Check | Verified Result |
|---|---|
| **Local `HEAD`** | `74a04a5ba1080f0f16156608f4105fe61e67e1cf` (*matches previously reported SHA*) |
| **Remote `origin/main` (`git ls-remote origin`)** | `e8ba636cf29cc68b1e9d541681ee03831992b56b` (*matches previously reported SHA*) |
| **Commit Ancestry (`git merge-base`)** | `e8ba636cf29cc68b1e9d541681ee03831992b56b` — strictly linear fast-forward chain (`7bba39c` -> `e8ba636c` -> `fda401b` -> ... -> `74a04a5`; `0` merges, `0` divergence) |
| **Unpublished Commits** | **`149` ahead, `0` behind** (`151` total local commits; *matches previously reported count*) |
| **Working-Tree Status** | Clean tracked tree (`0` staged, `0` unstaged modified files) |
| **8 Untracked Schema Drafts** | `docs/architecture/04-schema-v23-proposal-rev5.md` through `11-schema-v23-implementation-plan.md` (`04`–`10` identical to schema repo; `11` is a **stale older draft**, `119,162 B` vs. authoritative `155,891 B`). **Not tracked and will NOT be pushed by `git push origin main`**, provided they are never staged (`git add`). |
| **Author Email Privacy (Verified)** | Remote history (`7bba39c`, `e8ba636c`) already contains the GitHub noreply identity and the exact same personal commit author identity used across all 149 unpushed local commits -> **`NEW_UNPUBLISHED_IDENTITIES = []`** (zero new email addresses exposed beyond what is already public on `origin/main` since `2026-10-19`). Zero `.db`/`.exe`/`.env`/secret literals/local Windows user paths exist in any of the 149 commit diffs. |
| **Release Workflow Triggers (Verified)** | Inspected `.github/workflows/release-portable.yml` verbatim: triggers **ONLY** on `push.tags: ["v*"]` and manual `workflow_dispatch` (and `softprops/action-gh-release@v2` is further gated by `if: startsWith(github.ref, 'refs/tags/v')`). Local repo has **0 tags**. Therefore, a plain `git push origin main` will **NOT** trigger any GitHub Actions build or create a public GitHub Release. |

### B. Safe Publication Checklist *(DO NOT Execute Until Explicitly Authorized)*
1. **Confirm Option Choice:** Confirm **Option B** (fast-forward push of `74a04a5` — zero history rewrite, zero new email exposure, zero workflow trigger) vs. **Option D** (clean squashed baseline) vs. **deferring publication**.
2. **Verify Untracked Safety:** Confirm none of the 8 untracked `docs/architecture/04..11*.md` files are staged (`git diff --cached --stat` empty).
3. **Create External Git Bundle Backup (Outside Repo):**
   ```powershell
   git -C "<Achievement-tracker-root>" bundle create "<backup-dir>\Achievement-tracker-pre-push-74a04a5.bundle" --all
   git -C "<Achievement-tracker-root>" bundle verify "<backup-dir>\Achievement-tracker-pre-push-74a04a5.bundle"
   ```
4. **Re-Verify Remote Tip Immediately Before Push:**
   ```powershell
   git -C "<Achievement-tracker-root>" ls-remote origin refs/heads/main
   # Must still equal e8ba636cf29cc68b1e9d541681ee03831992b56b
   ```
5. **Execute Fast-Forward Push Only (No `--force`, No `--tags`):**
   ```powershell
   git -C "<Achievement-tracker-root>" push origin main
   ```
6. **Post-Push Verification:**
   ```powershell
   git -C "<Achievement-tracker-root>" status -sb
   git -C "<Achievement-tracker-root>" ls-remote origin refs/heads/main
   # Must equal 74a04a5ba1080f0f16156608f4105fe61e67e1cf
   ```

---

## 6. Database Safety & Strict Non-Modification Confirmation (Part 4)

- **Live Database Verified Read-Only (`?mode=ro&immutable=1`):** `%LOCALAPPDATA%\AchievementTracker\tracker.db` -> `SIZE = 11,145,216` bytes, **`PRAGMA user_version = 22`** (completely untouched).
- **Non-Modification Confirmation:**
  - **0** application source files modified; **0** tests or migrations created/modified; **0** dependencies changed.
  - **`10-schema-v23-proposal-rev11.md`:** untouched.
  - **8 untracked drafts in `Achievement-tracker/docs/architecture/`:** untouched (none deleted, moved, or staged).
  - **`Achievement-tracker` Git history & remote:** **0** commits, **0** pushes, **0** history rewrites.
  - **Phase 1:** **NOT started.**

---

## 7. Pending User Approvals Required

1. [ ] **Six Approval Items:** Decision A, Decision B, Decision C, Decision D, Addendum B, Addendum C.
2. [ ] **Three Nuances:** Nuance 1 (`Option 1A` vs. `1B`), Nuance 2 (`Option 2A` vs. `2B`), Nuance 3 (`Option 3A` vs. `3B`).
3. [ ] **Separate Authorizations (Independent):**
   - Applying approved Addenda B & C to `10-schema-v23-proposal-rev11.md`.
   - Executing **Option B** (external bundle backup + fast-forward `git push origin main` on `Dolphiny-1412/Achievement-tracker`) vs. deferring publication.
   - Explicit **`Authorize Phase 1`** (5 pure foundation utilities + Phase 1 tests only; no `023` migration; live DB untouched at v22).
