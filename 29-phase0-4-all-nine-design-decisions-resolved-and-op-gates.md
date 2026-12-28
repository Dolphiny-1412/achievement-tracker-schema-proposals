# Achievement Tracker — Phase 0.4: All Nine Design Decisions Resolved & Operational Authorization Gates

> **Milestone Status:** **ALL NINE DESIGN DECISIONS (`9 / 9`) EXPLICITLY APPROVED BY USER.**
> - **Documents `10`–`28`:** Completely untouched.
> - **Application Repository (`Dolphiny-1412/Achievement-tracker`):** Completely untouched and unpushed (`main` at `74a04a5ba1080f0f16156608f4105fe61e67e1cf`, 149 ahead / 0 behind remote `e8ba636c`).
> - **Live SQLite Database:** Completely untouched at **`PRAGMA user_version = 22`** (`11,145,216` bytes).
> - **Operational Authorizations (`OP-1`, `OP-2`, `OP-3` / Phase 1):** **ALL THREE REMAIN NOT AUTHORIZED** — resolving the 9 design decisions does **not** automatically authorize editing Rev 11, publishing `Achievement-tracker`, or starting Phase 1 implementation.

---

## 1. Decision A Recorded — `APPROVED (Option A1)`

- **Document Confirmed:** `28-phase0-4-decision-i-resolution-and-decision-a-prompt.md` (commit `2972c7c768c11e696a729ec4d6e79e71f8cb943a`).
- **Recorded User Choice:** **Option A1 — Strict Immutable Events Using `ON DELETE SET NULL` + Identity-Scoped Merge Fixes:**
  1. Remove `src/achievement_tracker/registry.py:379` (`UPDATE achievement_events SET game_id = ? WHERE game_id = ?`) so deleting `source_id` allows SQLite's `ON DELETE SET NULL` to preserve immutable event rows (`game_id: source_id -> NULL`).
  2. Replace `registry.py:390–404` (`ON CONFLICT(game_id, platform)` inside bare `except sqlite3.OperationalError: pass`) with identity-scoped `game_platform_playtime` merge logic.
  3. Update `registry.py:439` achievement merge matching to `(game_id, source, ownership_origin, ifnull(account_id, 0), ifnull(device_id, 0), key)`.
  4. Accept the documented trade-off that rare non-unlock raw `custom_event` rows lose their direct SQL `game_id` link (`NULL`) on source-game deletion while remaining preserved in `achievement_events` and exports, and while all unlock-backed events remain 100% linked through `achievement_unlocks.event_id`.
  5. Retain the **mandatory Phase 2 SQLite `3.49.1` runtime verification gate** (`test_achievement_events_immutability_sqlite_3491`, independent fixtures Cases 6.1–6.6) with Rev 11 Section 9.2's fail-closed cascade-flag fallback if Case 6.1 aborts *(trigger ordering on SQLite `3.49.1` remains explicitly UNVERIFIED until executed in Phase 2)*.
- **Classification:** **`APPROVED`** *(explicitly chosen by user)*.

### Technical Comparison of Decision A Options (Verified Facts vs. Unverified Runtime Assumption)

| Dimension | Option A1 (`APPROVED`) | Option A2 (Merge Trigger Bypass) | Option A3 (Soft-Deleted Tombstones) |
|---|---|---|---|
| **Event Immutability** | **Strictest** — zero rewriting of `achievement_events` fields; only FK `ON DELETE SET NULL` on parent delete. | **Weakened** — permits `A -> B` mutation via bypass flag in `achievement_events_game_id_guard`. | **Strict** — `source_id` never deleted so `game_id` never changes. |
| **Historical Attribution** | Truthfully shows `source_id` was deleted (`game_id = NULL`); unlock chain preserved via `achievement_unlocks.event_id`. | Rewrites original `source_id` to `target_id` (erasing original game ID). | Preserves original `source_id` tombstone pointing to `target_id`. |
| **Unlock & Timeline Visibility** | **100% preserved** *(verified fact: all UI/Timeline/API views read `achievement_unlocks` joined with `achievements`)*. | 100% preserved. | 100% preserved (requires filtering tombstones everywhere). |
| **Non-Unlock `custom_event` Visibility** | Rows & payloads preserved in `achievement_events` & JSON exports (`game_id = NULL`), but not returned by `WHERE game_id = target_id`. | Returned by `WHERE game_id = target_id`. | Queryable via transitive `merged_into_game_id` join. |
| **Account/Device Isolation & Playtime** | Fixes confirmed v23 silent playtime drop (`registry.py:390–404`) and cross-account achievement collision (`registry.py:439`). | Same fixes required. | Same fixes required. |
| **Schema & Rev 11 Impact** | **Zero** changes to Rev 11 or migration `023`. | Requires modifying Rev 11's trigger specification. | Major schema/app expansion (`games.merged_into_game_id`, index, app-wide `WHERE` filters). |
| **Runtime Compatibility (Unverified Assumption)** | **Unverified statically:** SQLite `3.49.1` Case 6.1 `ON DELETE SET NULL` trigger ordering MUST be proven in Phase 2 (with Rev 11 Section 9.2 fail-closed fallback). | Removes `ON DELETE SET NULL` dependency for merges only (direct `DELETE FROM games` still needs Case 6.1 gate). | Direct `DELETE FROM games` still needs Case 6.1 gate. |
| **Complexity & Maintenance** | **Lowest** — isolated to `registry.py:merge_games()` in Phase 4. | Medium — trigger bypass flag & cleanup discipline. | **High** — every game/stats/library/export query must filter merged tombstones forever. |

---

## 2. Final Master Design Decision Record (`9 / 9` APPROVED)

| Group | ID | Decision | Final Status | Approved Choice | Target Phase |
|---|---|---|---|---|---|
| **Backup Policy** | **B** | Backup destination architecture | **`APPROVED`** | **Option B1** — Dev `<project_root>/backups/`, Portable `<portable_root>/data/backups/`, Installed `%LOCALAPPDATA%\AchievementTracker\backups\` (fail-closed, never install dir) | Phase 1 (`paths.py`, `backup.py`) |
| **Backup Policy** | **G** | Custom `$ACHIEVEMENT_TRACKER_DB` backup destination | **`APPROVED`** | **Option 1A** — Deployment root always wins unless explicit `override_dir` is passed | Phase 1 (`paths.py`, `backup.py`) |
| **Backup Policy** | **E** | Rev 11 Addendum B (Section 10.1 portable path) | **`APPROVED`** | **Addendum B** — `<portable_root>/backups/` -> `<portable_root>/data/backups/` *(edit gated on `OP-1`)* | Doc edit (`OP-1`) |
| **Credentials** | **C** | Credential namespacing, legacy fallback & cleanup | **`APPROVED`** | **Option C1** — `AchievementTracker:acct:<ns>:<secret_name>`, `is_default = 1` fallback to live `AchievementTracker:<secret_name>`, post-`COMMIT` 3-outcome cleanup + idempotent Retry | Phase 3 & 7 (`credentials.py`) |
| **Credentials** | **H** | Global env-var & saved credential precedence | **`APPROVED`** | **Option 2B** — `is_default = 1`: `namespaced > global env > legacy`; `is_default = 0`: `namespaced` ONLY | Phase 3 (`credentials.py`) |
| **Credentials** | **F** | Rev 11 Addendum C (Section 3.4 legacy key & precedence) | **`APPROVED`** | **Addendum C** — Live `AchievementTracker:<secret_name>` + approved Option 2B precedence *(edit gated on `OP-1`)* | Doc edit (`OP-1`) |
| **Events** | **D** | Strict `EventIdempotencyConflictError` & 5 callers | **`APPROVED`** | **Option D1** — Enforce Rev 11 Section 9.2 strictly + update all 5 live caller surfaces atomically before/with activation | Phases 3–5 (`events.py` + 5 callers) |
| **Events** | **I** | Duplicate manual achievement with changed title | **`APPROVED`** | **Option 3A** — Already-unlocked manual retry returns `(existing_record, False)` without mutating immutable event | Phase 4 (`unlocks.py`, atomic w/ D) |
| **Events** | **A** | Event immutability during game merges | **`APPROVED`** | **Option A1** — `ON DELETE SET NULL` + identity-scoped playtime/achievement merges + mandatory Phase 2 SQLite `3.49.1` runtime gate | Phase 4 (`registry.py`) + Phase 2 gate |

---

## 3. Separate Future Operational Authorization Gates (`OP-1`, `OP-2`, `OP-3` — ALL NOT AUTHORIZED)

All nine architectural and compatibility decisions are now closed. None of the operational actions below may begin until you explicitly authorize each gate independently:

### Gate `OP-1` — Apply Approved Wording Addenda to `10-schema-v23-proposal-rev11.md` *(Optional Plan `11` Ordering Note)*
- **Status:** **`NOT AUTHORIZED`**
- **Scope:**
  1. Apply approved **Addendum B** (`Decision E`) to `10-schema-v23-proposal-rev11.md` Section 10.1 (`<portable_root>/data/backups/`).
  2. Apply approved **Addendum C** (`Decision F`) to `10-schema-v23-proposal-rev11.md` Section 3 item 4 (live `AchievementTracker:<secret_name>` + approved Option 2B precedence).
  3. *(Optional, if included in OP-1):* Record the approved atomic 5-caller ordering requirement (`Decision D / Option D1`) in `11-schema-v23-implementation-plan.md` so Plan `11` no longer splits `events.py` (Phase 3) from its 5 callers (Phases 4–5).
- **Consequences:** Modifies **documentation only** in `Dolphiny-1412/achievement-tracker-schema-proposals`. Zero impact on `Achievement-tracker` code, tests, migrations, or live DB.

### Gate `OP-2` — Publish `Dolphiny-1412/Achievement-tracker` Application Repository
- **Status:** **`NOT AUTHORIZED`**
- **Scope:**
  - **Option B (Recommended):** Create & verify an external offline `git bundle` backup outside the repository (`Achievement-tracker-pre-push-74a04a5.bundle`), re-verify remote tip is still `e8ba636c`, and execute clean fast-forward `git push origin main` (149 local v22 commits, zero `--force`, zero `--tags`, zero workflow/release trigger, zero new unpublished author emails, leaving the 8 untracked `docs/architecture/` drafts completely unstaged and untouched).
  - **Option D:** Create external `.bundle` + local archive branch, squash into a single clean v22 public baseline commit on top of `e8ba636c`.
  - **Defer:** Keep `Achievement-tracker` local-only for now.
- **Consequences:** Makes the existing v22 codebase publicly visible on GitHub. Zero impact on live SQLite DB (`v22`). Completely independent of Schema v23 Phase 1.

### Gate `OP-3` — Authorize Phase 1 Foundation Implementation
- **Status:** **`NOT AUTHORIZED`**
- **Scope (Strictly 5 Pure Foundation Files + Phase 1 Tests ONLY):**
  1. `src/achievement_tracker/timeutil.py` *(additive canonical UTC ms & Gregorian validation)*
  2. `src/achievement_tracker/sql_splitter.py` *(new Rev 11 Section 10.2 token-aware SQLite splitter)*
  3. `src/achievement_tracker/migration_lock.py` *(new OS kernel exclusive lockfile)*
  4. `src/achievement_tracker/paths.py` *(additive `is_dev_checkout()`, `migration_backups_dir()` implementing approved B1 + 1A, `local_device_id_path()`)*
  5. `src/achievement_tracker/backup.py` *(additive standalone verification, `_atomic_move_no_replace()`, `create_verified_migration_backup()`, recovery sentinel helpers, dedicated `restore_migration_backup(..., auto_migrate=False)`)*
  6. New isolated `tmp_path` / `:memory:` Phase 1 test suites (including full **R1–R11** recovery failure-injection matrix) while preserving **349 / 349** existing baseline tests.
- **Hard Guardrails Preserved in Phase 1:**
  - **NO** `migrations/023_accounts_and_devices.sql` created or executed.
  - **NO** changes to `db.py`'s active migration runner or `PRAGMA user_version` (remains **`22`**).
  - **NO** modifications to the live user SQLite database.
  - **STOP after Phase 1 completes and passes all tests** — Phase 2 (creating `023` and running the mandatory SQLite `3.49.1` runtime gate) requires its own separate later authorization!

---

## 4. Non-Modification & Stop Confirmation

- **Documents `10`–`28`:** Completely untouched.
- **Application Repository (`Achievement-tracker`):** **0** files modified, **0** commits, **0** pushes, **0** history changes; 8 untracked drafts untouched.
- **Live SQLite Database:** Untouched at **`PRAGMA user_version = 22`**.
- **Stopping here** — waiting for your explicit instructions on `OP-1`, `OP-2`, and `OP-3`.
