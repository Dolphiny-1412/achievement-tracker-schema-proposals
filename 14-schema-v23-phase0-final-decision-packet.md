# Achievement Tracker — Schema v23: Phase 0 Final Decision Packet

> **Governance Status:** Documentation review and decision preparation **ONLY**.
> - **All six design approval items** remain **PENDING EXPLICIT USER APPROVAL** (no prior recommendation is treated as approval).
> - **Phase 1 implementation authorization** remains **NOT GRANTED** (approving the six design items does **not** automatically authorize Phase 1; Phase 1 requires separate, explicit authorization).
> - **Zero modifications** were made to application source code, SQL migrations, tests, dependencies, `10-schema-v23-proposal-rev11.md`, `Achievement-tracker` Git history, or the live SQLite database.

---

## 1. Executive Summary

- **Specification & Plan Alignment:** All authoritative Schema v23 design documents on `Dolphiny-1412/achievement-tracker-schema-proposals` were verified synchronized at `main` commit `0381ace7e6f0e78dbb29b1bd17c97cf8b3900de6` prior to publishing this packet. No architectural redesign is needed; the remaining Phase 0 work consists strictly of six independent user approvals (1 architectural decision, 3 implementation compatibility requirements, and 2 one-line Rev 11 wording alignments) plus three implementation nuances.
- **Application Repository Reconciliation (Verified Live):** Local `Achievement-tracker` `main` (`74a04a5ba1080f0f16156608f4105fe61e67e1cf`) is **149 commits ahead (0 behind)** of GitHub `origin/main` (`e8ba636cf29cc68b1e9d541681ee03831992b56b`, the initial project skeleton from `2026-10-19`). Commit `74a04a5...` exists **only locally** and has never been pushed to GitHub.
- **Live Test Baseline & DB Verification (Executed Directly):** Running `pytest -q` directly in `.venv` (Python `3.13.5`, SQLite `3.49.1`) verified **`349 passed in 78.28s`** across all **33 test files** (`exit code 0`), while the live user database (`%LOCALAPPDATA%\AchievementTracker\tracker.db`) remained byte-for-byte untouched at **`PRAGMA user_version = 22`** (`11,145,216` bytes, identical `mtime_ns` before and after `pytest`).
- **Phase 1 Readiness:** Phase 1's pure-foundation scope (`timeutil.py`, `sql_splitter.py`, `migration_lock.py`, `paths.py`, `backup.py`) is strictly isolated from Schema v23 DDL (`023_accounts_and_devices.sql`), `db.py` migration execution, and the live v22 database. It is ready to start **only after** the user signs off on the six pending items, resolves the three nuances, and issues separate explicit Phase 1 authorization.

---

## 2. Current Authoritative Document Versions & Links

**Repository:** `https://github.com/Dolphiny-1412/achievement-tracker-schema-proposals`  
**Verified Baseline Commit Prior to This Packet:** `0381ace7e6f0e78dbb29b1bd17c97cf8b3900de6`

| Role | Document | GitHub Link (at `0381ace`) |
|---|---|---|
| **Authoritative Schema Specification** | `10-schema-v23-proposal-rev11.md` *(untouched)* | https://github.com/Dolphiny-1412/achievement-tracker-schema-proposals/blob/0381ace7e6f0e78dbb29b1bd17c97cf8b3900de6/10-schema-v23-proposal-rev11.md |
| **Implementation Plan** | `11-schema-v23-implementation-plan.md` | https://github.com/Dolphiny-1412/achievement-tracker-schema-proposals/blob/0381ace7e6f0e78dbb29b1bd17c97cf8b3900de6/11-schema-v23-implementation-plan.md |
| **Phase 0 Decision Review** | `12-schema-v23-phase0-decision-review.md` | https://github.com/Dolphiny-1412/achievement-tracker-schema-proposals/blob/0381ace7e6f0e78dbb29b1bd17c97cf8b3900de6/12-schema-v23-phase0-decision-review.md |
| **Phase 0 Closure & Phase 1 Readiness** | `13-schema-v23-phase0-closure-and-phase1-readiness.md` | https://github.com/Dolphiny-1412/achievement-tracker-schema-proposals/blob/0381ace7e6f0e78dbb29b1bd17c97cf8b3900de6/13-schema-v23-phase0-closure-and-phase1-readiness.md |

### Minor Proposed Documentation Corrections Identified *(NOT Applied)*
1. `11-schema-v23-implementation-plan.md` (lines 7 and 729) still references `"prior revision at commit 0cc84ba"` in its audit note; this historical SHA has since been superseded by `9aa571d` -> `fa84826` -> `0381ace`.
2. `13-schema-v23-phase0-closure-and-phase1-readiness.md` (Section 7) cites local `Achievement-tracker` `HEAD` `74a04a5...` without noting that remote `origin/main` on GitHub is still at `e8ba636c` (`149` commits behind local `main`).
3. Eight untracked local draft files exist in `Achievement-tracker/docs/architecture/04..11*.md` (including an older pre-correction draft of `11-schema-v23-implementation-plan.md`); those untracked copies should be treated as stale local artifacts, not authoritative specs.

---

## 3. Application Repository Reconciliation

Inspected local `Achievement-tracker` strictly read-only (`git remote -v`, `git branch -vv`, `git rev-parse HEAD`, `git ls-remote origin`, `git rev-list --left-right --count`, `git status -sb` — zero mutations to refs or history):

| Field | Verified State |
|---|---|
| **Origin URL** | `https://github.com/Dolphiny-1412/Achievement-tracker` |
| **Local Branch** | `main` (tracking `origin/main`) |
| **Local `HEAD`** | `74a04a5ba1080f0f16156608f4105fe61e67e1cf` — *"Refresh README, ignore local UI prototypes, and publish Setup.exe + SHA-256 in release workflow"* |
| **Remote `origin/main` (via live `git ls-remote origin`)** | `e8ba636cf29cc68b1e9d541681ee03831992b56b` — *"Add README, .gitignore and project skeleton"* (`2026-10-19 21:54:55 +0300`) |
| **Ancestry / Divergence** | **`0` behind, `149` ahead** (`e8ba636c` is a direct ancestor of `74a04a5`; pure fast-forward history, no remote divergence) |
| **Unpushed Commits** | **149 local commits** on `main` (including v1–v22 migrations, Setup Wizard/installer, save scanners, Replay Runs, Screen Watcher, HoYoLAB/Xbox/PSN/Steam/RA adapters, and all 349 tests). **Commit `74a04a5...` does NOT exist remotely on GitHub.** |
| **Tracked Working Tree** | **Clean** (`git diff --stat` empty; 0 staged or unstaged modifications to tracked files) |
| **Untracked Files** | 8 untracked local draft copies under `docs/architecture/`: `04-schema-v23-proposal-rev5.md` through `11-schema-v23-implementation-plan.md` |
| **Migrations Present Locally** | 22 SQL files (`001` through `022_game_ratings_and_notes.sql`); zero `023` file exists |

---

## 4. Six-Item Approval Register (Independent Review)

> **Status Legend:** Every item below is **Pending** (not approved by the user). Each item is tagged with its independent review disposition: `Pending — Recommended for approval` or `Pending — Blocked pending clarification`.

---

### Item A — Achievement-Event Immutability During Game Merges
- **Type:** Architectural Decision
- **Status:** **`Pending`** — **`Recommended for approval`** *(subject to explicit acknowledgment of the non-unlock custom-event tradeoff below and mandatory Phase 2 SQLite 3.49.1 Case 6.1 gate)*
- **Exact Proposed Behavior:**
  - In `src/achievement_tracker/registry.py` (`merge_games()`, lines 379–445):
    1. Remove line 379 (`UPDATE achievement_events SET game_id = ? WHERE game_id = ?`) so deleting `source_id` triggers SQLite's `ON DELETE SET NULL` (`achievement_events.game_id: source_id -> NULL`).
    2. Replace lines 390–404 (`ON CONFLICT(game_id, platform)` inside bare `except sqlite3.OperationalError: pass`) with identity-scoped `game_platform_playtime` merge logic.
    3. Update line 439's achievement lookup to match strictly on `(game_id, source, ownership_origin, account_id, device_id, key)`.
- **Why It Is Needed:**
  - *Verified fact:* Line 379 executes `A -> B` on `achievement_events.game_id`, which directly violates Rev 11's `achievement_events_game_id_guard` trigger and would crash every game merge. Line 390's `ON CONFLICT(game_id, platform)` would raise `OperationalError` under v23's identity-scoped playtime schema and be silently swallowed by line 403, dropping playtime. Line 439 would merge distinct accounts'/devices' achievements together.
- **Effect on Custom Events Without Unlock Records (Preserved vs. Lost Attribution):**
  - **Preserved:**
    - Every `achievement_events` row stays physically intact and immutable (`idempotency_key`, `event_type`, `source`, `payload`, `occurred_at`, `received_at` untouched).
    - Every unlock-backed event remains fully linked to `target_id` through `achievement_unlocks.event_id -> achievement_events.id` (verified: all UI, Timeline, and `/api/v1/events` views query `achievement_unlocks` joined with `achievements`, not `achievement_events WHERE game_id = ?`).
    - All `achievement_events` rows remain present in `backup.py:export_snapshot()` (with `"game_id": null` for events whose source game was merged away).
  - **Lost:**
    - For **non-unlock raw `custom_event` rows** (created by `unlocks.py:244-256` with no corresponding `achievement_unlocks` row), `ON DELETE SET NULL` permanently severs the SQL `game_id` foreign-key link to the merged game. Unless the event's JSON `payload` independently contains game-identifying metadata (or a separate merge log exists), SQL queries filtering `WHERE achievement_events.game_id = target_id` cannot attribute those pre-merge non-unlock custom events back to `target_id`.
- **Alternatives Considered:**
  1. *Merge-scoped trigger exception allowing `A -> B` during merges:* Weakens Rev 11's append-only guarantee, introduces a trigger bypass path, and rewrites historical provenance.
  2. *Soft-deleted game records (`games.merged_into_game_id` tombstone instead of `DELETE FROM games`):* Keeps `achievement_events.game_id` non-NULL even for non-unlock custom events, but expands scope beyond Rev 11 (new column, index, and filtering across every game/library/stats/export query).
- **Data-Integrity Implications:** Zero row loss; eliminates silent v23 playtime loss and cross-account achievement collapse during merges; truthfully records that `source_id` no longer exists (`game_id = NULL`).
- **Compatibility Implications:** Zero UI/API regression for existing callers (verified: only `events.py:68` and `backup.py:257` read `achievement_events`). External scripts querying `achievement_events WHERE game_id = target_id` directly will need to join through `achievement_unlocks.event_id` for unlock-backed events.
- **Required Tests:** `test_achievement_events_immutability_sqlite_3491` (Cases 6.1–6.6 on independent SQLite 3.49.1 fixtures), `test_merge_games_v23_provenance_and_playtime`.
- **Facts vs. Assumptions vs. Recommendation:**
  - *Verified facts:* Live `registry.py:379, 390, 403, 439, 543` behavior; live `achievement_events` reader inventory (`events.py:68`, `backup.py:257` only).
  - *Unverified runtime assumption:* Whether SQLite 3.49.1 removes parent `games(id=1)` before firing child `BEFORE UPDATE OF game_id` during `ON DELETE SET NULL` (Case 6.1) — **cannot be proven statically**; gated by the mandatory Phase 2 runtime check with Rev 11 Section 9.2 fail-closed fallback.
  - *Recommendation:* **Approve Item A** as proposed (preserving Rev 11 unchanged).
- **Remaining Uncertainty / Question:** Confirm that losing SQL `game_id` attribution on rare *non-unlock* `custom_event` rows during game merges is acceptable rather than introducing soft-deleted game tombstones.

---

### Item B — Backup Destinations
- **Type:** Implementation Compatibility Requirement
- **Status:** **`Pending`** — **`Blocked pending clarification`** *(on Nuance 1: custom `$ACHIEVEMENT_TRACKER_DB` behavior in Development mode; otherwise **Recommended for approval**)*
- **Exact Proposed Behavior:**
  - Add `migration_backups_dir()` in `src/achievement_tracker/paths.py`:
    - **Portable** (`portable.flag` present at `app_root()`): `<portable_root>/data/backups/`
    - **Development** (`pyproject.toml` present, not frozen, no `portable.flag`): `<project_root>/backups/`
    - **Installed** (packaged app, no `portable.flag`): `%LOCALAPPDATA%\AchievementTracker\backups\` (OS per-user data dir)
    - Never target the executable installation directory; fail closed with Rev 11's 4-part error if destination is unwritable.
- **Why It Is Needed:**
  - *Verified facts:* `paths.py:60-73` already places portable backups in `<portable_root>/data/backups/` and installed backups in `%LOCALAPPDATA%\AchievementTracker\backups\`; `portable.py:131-134` (`PORTABLE-README.txt`) explicitly guarantees all portable data stays inside `data\`; `installer.py:11-15` replaces the app install dir on upgrade; `.gitignore` line 24 excludes `backups/`.
- **Alternatives Considered:**
  1. Putting portable backups at `<portable_root>/backups/` (splits USB data outside `data\` and breaks `PORTABLE-README.txt`).
  2. Deriving `<custom_db_dir>/backups/` whenever `$ACHIEVEMENT_TRACKER_DB` is set (see Nuance 1).
- **Data-Integrity Implications:** Strong fail-closed protection — migration aborts before touching the DB if backup creation/verification fails; zero silent redirection to `%TEMP%`; existing backups untouched.
- **Compatibility Implications:** 100% aligned with existing Portable and Installed paths. In Development mode without `portable.flag`, normal UI backups (`default_backups_dir()`) currently resolve to `%LOCALAPPDATA%\AchievementTracker\backups\` whereas `migration_backups_dir()` resolves to `<project_root>/backups/`.
- **Required Tests:** `test_migration_backups_dir_dev_portable_installed`, `test_migration_backup_readonly_dir_fails_closed_four_part_error`, `test_migration_backup_never_targets_install_dir`, custom `$ACHIEVEMENT_TRACKER_DB` / `override_dir` tests.
- **Facts vs. Assumptions vs. Recommendation:**
  - *Verified facts:* `paths.py`, `portable.py`, `installer.py`, `.gitignore` line 24.
  - *Assumption:* No separately configured backup-dir env var exists today (`paths.py` has only `ACHIEVEMENT_TRACKER_DB` and `ACHIEVEMENT_TRACKER_APP_DIR`).
  - *Recommendation:* **Approve Item B** once Nuance 1 is confirmed.
- **Remaining Uncertainty / Question:** Confirm Nuance 1 (keep `<project_root>/backups/` in dev checkouts even when `$ACHIEVEMENT_TRACKER_DB` points elsewhere, unless an explicit `override_dir` is supplied).

---

### Item C — Legacy Credential Fallback & Post-Commit Cleanup
- **Type:** Implementation Compatibility Requirement
- **Status:** **`Pending`** — **`Recommended for approval`** *(paired with Nuance 2 confirmation on global env-var scoping)*
- **Exact Proposed Behavior:**
  - Store v23 credentials under `AchievementTracker:acct:<credential_namespace>:<secret_name>`.
  - Permit fallback read to exact live legacy key `AchievementTracker:<secret_name>` **strictly for `is_default = 1` migrated accounts** with no namespaced key written yet; **forbid** fallback for secondary/newly added accounts (`is_default = 0`).
  - Run OS credential deletion (`CredDeleteW`) strictly **after** SQLite `COMMIT` under Rev 11's 3-outcome contract:
    - **Outcome A (DB fails before `COMMIT`):** `ROLLBACK`; OS credentials untouched.
    - **Outcome B (DB commits + cleanup succeeds):** Delete all `AchievementTracker:acct:<ns>:*` entries (and legacy `AchievementTracker:<secret_name>` only when detaching/purging that legacy default account and confirming no other account depends on it).
    - **Outcome C (DB commits + cleanup fails):** Never claim DB rollback; return `completed_with_pending_credential_cleanup` with `pending_credential_namespace` + `cleanup_error` and expose an idempotent **Retry Credential Cleanup** action touching Windows Credential Manager only (zero DB writes).
- **Why It Is Needed:**
  - *Verified fact:* Live `src/achievement_tracker/credentials.py:19-31, 109-114` stores keys strictly as `AchievementTracker:<secret_name>` (`steam_api_key`, `ra_api_key`, `psn_npsso`, `valorant_api_key`, `hoyolab_ltuid`, `hoyolab_ltoken`, `xbox_api_key`). Without this fallback, existing v22 users lose saved credentials on upgrade; without `is_default = 1` gating, Account #2 would silently authenticate as Account #1; without post-commit cleanup, a SQLite rollback could destroy valid credentials.
- **Alternatives Considered:**
  1. Eagerly migrating/deleting legacy keys during DB migration (dangerous — mixes non-transactional OS credential mutations with SQLite migration rollback).
  2. Lazy copy on first read into `AchievementTracker:acct:<ns>:<secret_name>` while leaving legacy key untouched until explicit cleanup (viable optional enhancement; preserves safety).
- **Data-Integrity Implications:** Zero credential destruction on DB rollback; zero secrets in SQLite, exports, Friend Snapshots, `local_device_id.json`, logs, or Git.
- **Compatibility Implications:** Seamless upgrade for single-account v22 users; strict isolation for multi-account v23 users.
- **Required Tests:** `test_legacy_credential_fallback_default_account_only`, `test_secondary_account_never_inherits_default_legacy_credential_or_env_var`, `test_credential_cleanup_three_outcomes` (Outcomes A, B, C + idempotent Retry).
- **Facts vs. Assumptions vs. Recommendation:**
  - *Verified facts:* Live `credentials.py` target prefix, `KNOWN_SECRETS`, `resolve_secret()` env-first lookup, and Win32 API set (`CredReadW`/`CredWriteW`/`CredDeleteW`; `CredEnumerateW` is not currently implemented).
  - *Assumption:* Deleting per-namespace secrets can iterate `KNOWN_SECRETS` unless custom secret names are introduced (if custom secret names are ever added, `CredEnumerateW` will be needed).
  - *Recommendation:* **Approve Item C** together with Nuance 2 (`is_default = 1` scoping for global env vars).
- **Remaining Uncertainty / Question:** Confirm Nuance 2 (scoping global env vars to `is_default = 1` only) and confirm whether iterating `KNOWN_SECRETS` is sufficient for namespace cleanup or `CredEnumerateW` should be added in Phase 3.

---

### Item D — Event Idempotency
- **Type:** Implementation Compatibility Requirement
- **Status:** **`Pending`** — **`Recommended for approval`** *(strictly paired with Nuance 3's mandatory caller compatibility fixes across all 5 surfaces)*
- **Exact Proposed Behavior:**
  - Enforce Rev 11 Section 9.2 in `src/achievement_tracker/events.py:48-70`: on `idempotency_key` conflict (`rowcount == 0`), compare `(game_id, event_type, source, canonical_json(payload))`. Identical match (including reordered JSON keys) returns `(existing_id, False)`; any mismatch raises `EventIdempotencyConflictError` without modifying the stored row.
  - Update `tests/test_db.py:211-221` (`test_record_event_deduplicates_by_idempotency_key`) to assert both identical deduplication and `EventIdempotencyConflictError` on mismatched retries.
  - Update all **five** verified live caller surfaces before/with enabling strict enforcement (see Nuance 3): `record_rule_matches()` (`rules.py` + `unlocks.py`), `record_imported_achievements()` (`unlocks.py`), `record_manual_achievement()` (`unlocks.py`), Steam local vs. online sync (`steam_local.py` vs. `adapters/steam.py`), and RetroAchievements softcore/hardcore sync (`adapters/retroachievements.py`).
- **Why It Is Needed:**
  - *Verified facts:* Live `events.py` silently ignores payload/field mismatches under a reused key, and `tests/test_db.py:211-221` asserts that `{"n": 2}` silently deduplicates against `{"n": 1}`. Simultaneously, live code audit proved 4 real callers currently reuse keys with evolving payloads (`rules.py:293-315`, `steam_local.py:387` vs. `steam.py:1010/1129`, `retroachievements.py:118-123`, `unlocks.py:334-341`).
- **Alternatives Considered:**
  1. Logging a warning instead of raising `EventIdempotencyConflictError` (violates Rev 11 Section 9.2 and masks real key collisions).
  2. Tightening `events.py` without fixing the 5 caller surfaces (rejected — guaranteed crashes on routine rule evaluation, Steam local+online sync, and RA softcore->hardcore sync).
- **Data-Integrity Implications:** Eliminates silent event/provenance loss on key collisions while preserving original immutable events.
- **Compatibility Implications:** Safe once paired with the 5 caller updates; external third-party plugins/TCP connectors that reuse an `idempotency_key` with altered payloads will now receive an explicit conflict error (intended Rev 11 behavior).
- **Required Tests:** Updated `test_record_event_deduplicates_by_idempotency_key` + `test_evaluate_database_repeated_sessions_no_conflict`, `test_steam_local_then_steam_api_no_conflict`, `test_ra_softcore_then_hardcore_no_conflict`, `test_manual_achievement_retry_behavior`.
- **Facts vs. Assumptions vs. Recommendation:**
  - *Verified facts:* Exact lines in `events.py`, `tests/test_db.py`, `rules.py`, `unlocks.py`, `steam_local.py`, `adapters/steam.py`, `adapters/retroachievements.py`.
  - *Assumption:* Unknown whether any external user-written plugin (`plugins.py:353`) or third-party TCP connector mutates payloads under reused keys.
  - *Recommendation:* **Approve Item D** strictly paired with Nuance 3.
- **Remaining Uncertainty / Question:** Confirm Nuance 3 (all 5 affected callers updated before/alongside enabling strict `EventIdempotencyConflictError` so no intermediate commit breaks routine syncs or tests).

---

### Addendum B — Portable Backup Path Correction (Rev 11 Section 10.1)
- **Type:** Documentation-Only Alignment
- **Status:** **`Pending`** — **`Recommended for approval`**
- **Exact Proposed Behavior:** Update `10-schema-v23-proposal-rev11.md` Section 10.1 (lines 1153–1154) from `<portable_root>/backups/` to `<portable_root>/data/backups/`.
- **Why It Is Needed:** *Verified fact:* `paths.py:60-73` returns `<app_root>/data/backups` when `portable.flag` is present, and `portable.py:131-134` (`PORTABLE-README.txt`) promises all backups stay inside `data\`.
- **Alternatives Considered:** Leaving Rev 11 mismatched with code (creates spec drift) or moving portable backups out of `data\` (breaks existing portable bundles and `PORTABLE-README.txt`).
- **Data-Integrity & Compatibility Implications:** Zero risk; eliminates spec-vs-code contradiction.
- **Required Tests:** Covered by Item B portable-mode path tests.
- **Facts vs. Assumptions vs. Recommendation:** *Verified fact* from `paths.py` & `portable.py`; zero assumptions. **Recommend approval.**
- **Remaining Uncertainty / Question:** None (once Item B is approved).

---

### Addendum C — Legacy Credential Key Correction (Rev 11 Section 3.4)
- **Type:** Documentation-Only Alignment
- **Status:** **`Pending`** — **`Recommended for approval`**
- **Exact Proposed Behavior:** Update `10-schema-v23-proposal-rev11.md` Section 3 item 4 (line 872) from `AchievementTracker:<provider>:<secret_name>` to `AchievementTracker:<secret_name>` (strictly for the default migrated account `is_default = 1` when no namespaced key exists).
- **Why It Is Needed:** *Verified fact:* Live `credentials.py:19-31, 114` constructs Windows Credential Manager target names as `AchievementTracker:<secret_name>`.
- **Alternatives Considered:** Leaving Rev 11 inaccurate (causes broken credential fallback if implemented verbatim).
- **Data-Integrity & Compatibility Implications:** Zero risk; aligns authoritative spec with real v22 Windows Credential Manager keys.
- **Required Tests:** Covered by Item C legacy-fallback tests.
- **Facts vs. Assumptions vs. Recommendation:** *Verified fact* from `credentials.py`; zero assumptions. **Recommend approval.**
- **Remaining Uncertainty / Question:** None (once Item C is approved).

---

## 5. Three-Nuance Resolution Register

| # | Nuance | Verified Facts | Recommendation | Remaining Ambiguity Requiring User Decision |
|---|---|---|---|---|
| **1** | **Custom `$ACHIEVEMENT_TRACKER_DB` backup destination** | `paths.py:66-73` overrides DB path via `ACHIEVEMENT_TRACKER_DB`, while `default_backups_dir()` ignores `ACHIEVEMENT_TRACKER_DB` and follows `is_portable()` vs. `installed_data_dir()`. `.gitignore` line 24 excludes `<project_root>/backups/`. | **Retain `<project_root>/backups/`** in development checkouts (even when `$ACHIEVEMENT_TRACKER_DB` points elsewhere) unless an explicit `override_dir` / future dedicated backup-dir setting is supplied; keep `<portable_root>/data/backups/` for Portable and `%LOCALAPPDATA%\AchievementTracker\backups\` for Installed; always fail closed. | Prefer **(a) keeping `<project_root>/backups/` in dev checkouts** (recommended, matches Rev 11 & `.gitignore`), or **(b) deriving `<custom_db_dir>/backups/`** whenever `$ACHIEVEMENT_TRACKER_DB` is set? |
| **2** | **Restricting global single-tenant env vars to default account** | Live `credentials.py:173-177` reads `STEAM_API_KEY`, `PSN_NPSSO`, `RA_API_KEY`, `VALORANT_API_KEY`, `HOYOLAB_LTUID`, `HOYOLAB_LTOKEN`, `XBOX_API_KEY` unconditionally before OS store lookup. | **Restrict global single-tenant env vars strictly to `is_default = 1` accounts** (matching legacy Windows Credential Manager fallback). Secondary/newly added accounts (`is_default = 0`) must read **only** `AchievementTracker:acct:<credential_namespace>:<secret_name>` and never inherit global env vars. | Within `is_default = 1`, should a saved namespaced key override the global env var, or should the global env var still take precedence over OS Credential Manager for `is_default = 1` (preserving existing CLI/CI override semantics)? |
| **3** | **Updating all 5 affected callers before enabling strict event idempotency** | Live audit proved 4 real callers emit differing payloads under reused keys: `rules.py:293-315` -> `unlocks.py:610`, `steam_local.py:387` vs. `steam.py:1010/1129`, `retroachievements.py:118-123`, `unlocks.py:334-341`. | **Update all 5 caller surfaces BEFORE (or in the exact same atomic phase/PR as) activating `EventIdempotencyConflictError` in `events.py`** so no intermediate state breaks routine rule evaluations, Steam local+online syncs, RA softcore/hardcore syncs, or duplicate manual unlocks. | Confirm this ordering constraint (no standalone `events.py` strict-conflict activation without paired caller fixes) and confirm whether duplicate `record_manual_achievement()` on an already-unlocked key with a changed `title` should return `(existing_record, False)` or raise `EventIdempotencyConflictError`. |

---

## 6. Phase 1 Readiness Assessment

### Scope Verification (Strict Isolation Confirmed)
- **Exact Files in Phase 1 Scope (5 files only):**
  1. `src/achievement_tracker/timeutil.py` *(additive UTC/Gregorian validators & offset normalizer)*
  2. `src/achievement_tracker/sql_splitter.py` *(new module — Rev 11 Section 10.2 token-aware splitter)*
  3. `src/achievement_tracker/migration_lock.py` *(new module — Win32 `CreateFileW` share-mode `0` / POSIX `flock` kernel lockfile)*
  4. `src/achievement_tracker/paths.py` *(additive `is_dev_checkout()`, `migration_backups_dir()`, `local_device_id_path()`)*
  5. `src/achievement_tracker/backup.py` *(additive `verify_standalone_backup()`, `_atomic_move_no_replace()`, `create_verified_migration_backup()`, recovery sentinel helpers, and dedicated non-destructive `restore_migration_backup()` with `auto_migrate=False`; existing `restore_database()` untouched)*
- **Explicitly EXCLUDED from Phase 1:**
  - `migrations/023_accounts_and_devices.sql` *(NOT created, NOT executed)*
  - Active migration-runner changes in `db.py` *(NOT modified)*
  - Any SQLite `PRAGMA user_version` change *(stays `22`)*
  - Any modification or write access to the live user database
  - Any Phase 2 implementation or runtime gate execution against `023`

### Test Verification Status: Actually Executed vs. Proposed / Not Executed

| Test Group | Execution Status | Exact Evidence |
|---|---|---|
| **Existing v22 Baseline Suite (`33` files under `tests/`)** | **ACTUALLY EXECUTED** | **`349 passed in 78.28s (0:01:18)`**, `exit code 0` on Python `3.13.5` / SQLite `3.49.1`; live DB `size` (`11,145,216`) & `mtime_ns` (`1798393175320336800`) unchanged byte-for-byte. |
| **Phase 1 New Unit & Integration Suites** *(UTC/Gregorian validation, SQL splitter across comments/quotes/`CASE`/trigger bodies, kernel lockfile concurrency + crash release, backup destination resolution, standalone read-only backup verification, atomic no-replace collisions & concurrency, R1–R11 recovery failure-injection matrix, `restore_migration_backup(..., auto_migrate=False)`)* | **PROPOSED — NOT EXECUTED** *(reported from plan/design; not authored until Phase 1 authorization)* | All 8 test categories are well-specified, use disposable `tmp_path` / `:memory:` fixtures exclusively, and require zero live DB access. |
| **Phase 2 Runtime Gate (`test_achievement_events_immutability_sqlite_3491` Cases 6.1–6.6) & Phases 3–9 Tests** | **PROPOSED — NOT EXECUTED** *(deferred to Phase 2+)* | Remains a hard stop after Phase 1 completes. |

### Phase 1 Readiness Verdict
- **Technically Ready (Conditional):** `timeutil.py`, `sql_splitter.py`, and `migration_lock.py` have zero open ambiguities. `paths.py:migration_backups_dir()` (and therefore `backup.py`'s default destination wiring) awaits final sign-off on **Item B + Nuance 1**.

---

## 7. Exact Outstanding Decisions Required From User

*(Approving Group A does NOT automatically authorize Group C.)*

### Group A — Six Independent Design Approval Items
1. [ ] **Item A** *(Event immutability via `ON DELETE SET NULL` during game merges + playtime/identity merge fixes; non-unlock `custom_event` attribution tradeoff acknowledged)* — **Approve / Reject / Modify**
2. [ ] **Item B** *(Dev `<project_root>/backups/`, Portable `<portable_root>/data/backups/`, Installed `%LOCALAPPDATA%\AchievementTracker\backups\`)* — **Approve / Reject / Modify**
3. [ ] **Item C** *(Namespaced OS credentials + default-only legacy `AchievementTracker:<secret_name>` fallback + post-commit 3-outcome cleanup)* — **Approve / Reject / Modify**
4. [ ] **Item D** *(Strict `EventIdempotencyConflictError` enforcement + `tests/test_db.py` update + 5-surface caller compatibility)* — **Approve / Reject / Modify**
5. [ ] **Addendum B** *(1-line Rev 11 Section 10.1 wording alignment: `<portable_root>/backups/` -> `<portable_root>/data/backups/`)* — **Approve / Reject**
6. [ ] **Addendum C** *(1-line Rev 11 Section 3.4 wording alignment: `AchievementTracker:<provider>:<secret_name>` -> `AchievementTracker:<secret_name>`)* — **Approve / Reject**

### Group B — Three Nuance Clarifications
7. [ ] **Nuance 1 (Custom `$ACHIEVEMENT_TRACKER_DB` in Dev Mode):** Keep `<project_root>/backups/` in dev checkouts unless an explicit override is supplied, OR derive `<custom_db_dir>/backups/`?
8. [ ] **Nuance 2 (Global Single-Tenant Env Vars):** Restrict global env vars strictly to `is_default = 1`? Within `is_default = 1`, should global env vars still override a saved namespaced OS credential (existing CLI/CI behavior) or should a saved namespaced credential win?
9. [ ] **Nuance 3 (Strict Idempotency Caller Ordering):** Confirm updating all 5 affected callers before/alongside enabling `EventIdempotencyConflictError`, and confirm whether duplicate `record_manual_achievement()` with a changed `title` should return `(existing_record, False)` or raise `EventIdempotencyConflictError`.

### Group C — Separate Explicit Authorizations
10. [ ] **Documentation Update Authorization:** Explicitly state whether to apply approved Addenda B & C to `10-schema-v23-proposal-rev11.md` (and any minor doc alignment notes).
11. [ ] **Separate Phase 1 Implementation Authorization:** Explicitly state **`Authorize Phase 1`** (pure foundation utilities only: `timeutil.py`, `sql_splitter.py`, `migration_lock.py`, `paths.py`, `backup.py` + Phase 1 tests, zero schema migration, live DB untouched at v22) when ready to begin Phase 1.

---

## 8. Non-Modification Confirmation

- **Application Source Code, SQL Migrations, Tests, Dependencies:** **0 files modified** (`Achievement-tracker` `git diff --stat` empty; `HEAD` unchanged at `74a04a5ba1080f0f16156608f4105fe61e67e1cf`, 149 unpushed commits untouched).
- **Authoritative Rev 11 Specification (`10-schema-v23-proposal-rev11.md`):** **Completely untouched.**
- **Live SQLite Database (`%LOCALAPPDATA%\AchievementTracker\tracker.db`):**
  - Pre-`pytest` check (read-only `mode=ro&immutable=1`): `SIZE = 11,145,216`, `MTIME_NS = 1798393175320336800`, **`PRAGMA user_version = 22`**.
  - Post-`pytest` check (read-only `mode=ro&immutable=1`): `SIZE = 11,145,216`, `MTIME_NS = 1798393175320336800`, **`PRAGMA user_version = 22`**.
