# Achievement Tracker — Schema v23 Phase 0 Decision Review

> **Governance Status:** Decision Preparation ONLY. **All six approval items (`Decision A`, `Decision B`, `Decision C`, `Decision D`, `Rev 11 Addendum B`, `Rev 11 Addendum C`) remain PENDING EXPLICIT USER APPROVAL**, and **implementation authorization remains NOT GRANTED**. `10-schema-v23-proposal-rev11.md` and the `Achievement-tracker` application codebase remain completely untouched (live SQLite schema at `v22`).

---

## 1. Documentation Baseline Verified

- **Repository:** `Dolphiny-1412/achievement-tracker-schema-proposals`
- **Baseline Remote Commit SHA (prior to narrow wording fix):** `9aa571d1c8e314b21f162f8db499a11308cb9367`
- **Authoritative Specification (untouched):** `10-schema-v23-proposal-rev11.md`
- **Implementation Plan:** `11-schema-v23-implementation-plan.md`
- **Verified Present in Baseline:**
  - Non-destructive safety-copy procedure keeping `target_path` intact in place (Section 6A).
  - Explicit non-atomic partial WAL/SHM deletion handling (`Sub-case 6b-i` / `6b-ii` / `6b-iii`) and Crash & Failure Recovery Matrix.
  - Interrupted-recovery 6-point inspection, independent artifact verification, and artifact-reuse/collision rules (Section 6A).
  - Recovery sentinel states (`.migration_recovery_state.json`) preventing automatic v23 re-migration loops.
  - Proposed R1–R11 recovery failure-injection tests (Section 7B) and independent-fixture SQLite 3.49.1 runtime tests Cases 6.1–6.6 (Section 6D).
  - All four Phase 0 decisions (`Decision A`, `Decision B`, `Decision C`, `Decision D`) and both Rev 11 wording addenda (`Addendum B`, `Addendum C`) confirmed **PENDING USER APPROVAL** in Section 11 and Section 12.

---

## 2. Final Recovery-Guarantee Wording Review

- **Finding:** The heading `"Why User Data Remains 100% Recoverable Across Every Window"` was still present at line 459 of `11-schema-v23-implementation-plan.md`.
- **Correction Applied (Narrow Wording Fix Only):**
  - Replaced the heading with **`"Recovery Guarantees and Remaining Storage-Failure Risks"`**.
  - Revised the immediately following paragraph to state accurately that the verified pre-recovery `safety_backup` + manifest, verified `backup_path` (v22) + manifest, and durable `recovery_in_progress` sentinel protect against single-process crashes, Windows sharing violations, partial `-wal`/`-shm` deletion, and interrupted replacement steps **provided the underlying storage medium and surviving backup artifacts remain intact**, while explicitly acknowledging residual risks software cannot eliminate (simultaneous hardware/storage failure, filesystem corruption/silent bit-rot, storage controllers violating `fsync`/write-through, or external deletion/corruption of both backup artifacts).
- **Nearby / Document-Wide Sweep:** Audited all other occurrences of `"100%"` and absolute recovery phrasing across the document. Remaining `"100%"` uses refer only to concrete deterministic code/test criteria (e.g., 100% of migrated sessions receiving `legacy_pre_v23`, Phase 1 backward compatibility with v22, or dry-run pass gates) rather than absolute storage-failure guarantees. No recovery architecture or safety requirement was altered or weakened.

---

## 3. Detailed Review — Decision A: Achievement-Event Immutability During Game Merges

**Classification:** Architectural Decision (**PENDING USER APPROVAL**; preserves Rev 11 unchanged).

- **Current Live-Code Behavior (`src/achievement_tracker/registry.py`, lines 377–560):**
  1. Line 379 runs `UPDATE achievement_events SET game_id = ? WHERE game_id = ?` (`source_id -> target_id`) before deleting `source_id`.
  2. Lines 390–404 run `INSERT INTO game_platform_playtime (...) ON CONFLICT(game_id, platform)` inside a bare `except sqlite3.OperationalError: pass`. Under Schema v23 (where `(game_id, platform)` is no longer a unique constraint), this would raise `OperationalError`, be silently swallowed, and risk **silent playtime loss** during a merge.
  3. Line 439 looks up target achievements using only `WHERE game_id = ? AND source = ? AND key = ?` — ignoring `ownership_origin`, `account_id`, and `device_id`. Under v23, merging duplicate games would collapse distinct accounts' or devices' achievements into one row.
  4. Lines 531–556 move `achievement_unlocks` onto the surviving `dst_aid` (or, if both source and target already had an unlock for that achievement, keep the earlier `unlocked_at` and delete the duplicate `src_aid` unlock row).
- **Why Updating `achievement_events.game_id` Conflicts with Rev 11:**
  - Rev 11 Section 2.3 defines `achievement_events_game_id_guard`, which explicitly forbids `A -> B` reassignment on `achievement_events.game_id` (along with `NULL -> A` and manual `A -> NULL` while parent `games(id=A)` still exists). Line 379 will raise a SQLite `ABORT` error on every game merge.
- **Proposed `ON DELETE SET NULL` Behavior:**
  - Remove line 379's `UPDATE achievement_events SET game_id = ?`. When `merge_games()` deletes the `source_id` row from `games`, SQLite's `REFERENCES games(id) ON DELETE SET NULL` sets `achievement_events.game_id` from `source_id` to `NULL` (subject to the mandatory Phase 2 SQLite 3.49.1 runtime verification gate `test_achievement_events_immutability_sqlite_3491`).
  - Simultaneously fix line 390 (identity-scoped `game_platform_playtime` merge without bare `except sqlite3.OperationalError: pass`) and line 439 (full identity key match `(game_id, source, ownership_origin, account_id, device_id, key)`).
- **What Happens to `achievement_unlocks` and Event History:**
  - All `achievement_events` rows remain physically intact and immutable (`idempotency_key`, `event_type`, `source`, `payload`, `occurred_at`, `received_at` untouched); only `game_id` transitions to `NULL` because `source_id` no longer exists.
  - Every `achievement_unlocks` row moved to `target_id` retains its `event_id` foreign key pointing to the original immutable `achievement_events` row.
- **Verified Consequences for Queries, Historical Reporting & User Visibility:**
  - **Live codebase audit of every `achievement_events` reader in `src/achievement_tracker/`:**
    - `events.py:68`: deduplication lookup by `idempotency_key` only (unaffected by `game_id = NULL`).
    - `backup.py:257`: `export_snapshot()` exports all rows with `SELECT ... FROM achievement_events ORDER BY id` (unaffected; exports `"game_id": null`).
    - **User-facing UI/timeline/API visibility:** The dashboard, `/api/v1/events`, and Timeline read from `achievement_unlocks` joined with `achievements` (`unlocks.py:755-765`), **not** `SELECT ... FROM achievement_events WHERE game_id = ?`. Therefore, users **do not lose visibility** of unlocked achievements or timeline entries for the merged game.
    - **Subtle caveat for non-unlock raw events & future queries:** Custom connector events that did *not* create an `achievement_unlocks` row (e.g., `custom_event` recorded by `unlocks.py:244-256`) have no `achievement_unlocks.event_id` link. After `source_id` is deleted, those non-unlock raw events remain in `achievement_events` with `game_id = NULL` and can no longer be attributed back to `target_id` via SQL alone unless the original game ID or name was captured inside `payload` or a separate merge-audit record. Additionally, any future direct query `WHERE achievement_events.game_id = target_id` will omit pre-merge `source_id` events unless joined via `achievement_unlocks.event_id`.
- **Historical Provenance Preservation:** Yes — `achievement_events` truthfully reflects that the event originally targeted a now-deleted game row (`game_id = NULL`) while `achievement_unlocks.event_id` preserves the audit chain from every surviving unlock back to its immutable source event.
- **Risks & Alternatives:**
  - *Alternative 1 (Allow merge-scoped `A -> B` updates):* Would require weakening `achievement_events_game_id_guard` via an explicit merge-context bypass trigger — increases schema complexity and weakens the append-only guarantee.
  - *Alternative 2 (Soft-delete merged games via `merged_into_game_id` instead of `DELETE FROM games`):* Keeps `source_id` alive as a tombstone so `achievement_events.game_id` never becomes `NULL`, preserving 100% attribution even for non-unlock `custom_event` rows — but requires a new schema column and widespread `WHERE merged_into_game_id IS NULL` filtering (an architectural change beyond Rev 11).

---

## 4. Detailed Review — Decision B: Consistent Backup Destination Policy

**Classification:** Implementation Compatibility Requirement (**PENDING USER APPROVAL**) + Separate Rev 11 Section 10.1 Wording Addendum (**Addendum B — PENDING USER APPROVAL**).

- **Proposed Backup Destinations:**
  - **Development checkout** (`pyproject.toml` present at `app_root()`, no `portable.flag`): `<project_root>/backups/`
  - **Portable installation** (`portable.flag` present at `app_root()`): `<portable_root>/data/backups/`
  - **Installed Windows application** (packaged Setup Wizard in `%LOCALAPPDATA%\Programs\AchievementTracker`, no `portable.flag`): `%LOCALAPPDATA%\AchievementTracker\backups\`
- **Why Three Environments Need Distinct Paths:**
  - **Development:** Developers expect migration backups isolated inside the local project directory (already excluded by `.gitignore` line 24: `backups/`), separate from their personal installed `%LOCALAPPDATA%\AchievementTracker\` data.
  - **Portable:** Must keep all mutable state self-contained on the removable folder/USB drive so nothing leaks onto a host PC's `%LOCALAPPDATA%`.
  - **Installed:** Separates executable/application binaries (`%LOCALAPPDATA%\Programs\AchievementTracker`, or a read-only `Program Files` directory) from mutable user data (`%LOCALAPPDATA%\AchievementTracker`).
- **Why Portable Backups Belong Inside `data/` & USB Portability Impact:**
  - Verified in `src/achievement_tracker/paths.py:60-73`: `default_data_dir()` returns `<app_root>/data` when `portable.flag` is present, and `default_backups_dir()` returns `default_data_dir() / "backups"` -> `<portable_root>/data/backups/`.
  - Verified in `src/achievement_tracker/portable.py:131-134` (`_PORTABLE_README`): explicitly promises users *"ALL tracker data (tracker.db, backups, and cached icons) stays inside the `data\` folder."*
  - Putting migration backups in `<portable_root>/backups/` instead would split user data across two top-level folders, violating the published portable contract and breaking users who back up or sync only `data\` across USB drives.
- **Behavior When Executable Install Directory Is Read-Only:**
  - Installed mode targets `%LOCALAPPDATA%\AchievementTracker\backups\` and never writes to `%LOCALAPPDATA%\Programs\AchievementTracker` or `C:\Program Files\...`. Furthermore, `installer.py:11-15` replaces the executable/app directory on upgrade while preserving `%LOCALAPPDATA%\AchievementTracker`.
  - If the designated writable backup directory itself is read-only or unwritable, migration **aborts fail-closed** with the Rev 11 4-part error message (never silently redirecting to `%TEMP%` or another location).
- **Existing Backup Files (Preservation vs. Migration):**
  - Existing v22 backups created by `backup.py` already reside in `paths.py:default_backups_dir()` (`<portable_root>/data/backups/` in portable mode and `%LOCALAPPDATA%\AchievementTracker\backups\` in installed mode). No existing backup files need to be moved, renamed, or deleted; all existing backups remain preserved untouched alongside new `pre_v23_migration_<UTC>.db` files.
  - *Subtle nuance for Development Mode:* Currently in a dev checkout without `portable.flag`, `paths.py:default_backups_dir()` resolves to `%LOCALAPPDATA%\AchievementTracker\backups\` (installed data dir), whereas `migration_backups_dir()` under Decision B resolves to `<project_root>/backups/`.
- **Alignment with `PORTABLE-README` and `paths.py`:** Matches `PORTABLE-README` and `paths.py` for Portable and Installed modes; adds explicit Development-checkout recognition (`pyproject.toml` present, no `portable.flag`) consistent with Rev 11 Section 10.1.
- **Separate Rev 11 Wording Addendum:** See **Section 7 (Addendum B)** below.

---

## 5. Detailed Review — Decision C: Legacy Credential Fallback & Post-Commit Cleanup

**Classification:** Implementation Compatibility Requirement (**PENDING USER APPROVAL**) + Separate Rev 11 Section 3.4 Wording Addendum (**Addendum C — PENDING USER APPROVAL**).

*(No real credential values or secrets were accessed or are exposed below.)*

- **Existing Windows Credential Manager Key Format (Verified in `src/achievement_tracker/credentials.py:19-31, 109-114`):**
  - `TARGET_PREFIX = "AchievementTracker:"`
  - `KNOWN_SECRETS` keys: `steam_api_key`, `ra_api_key`, `psn_npsso`, `valorant_api_key`, `hoyolab_ltuid`, `hoyolab_ltoken`, `xbox_api_key`.
  - `_target(name)` formats targets strictly as **`AchievementTracker:<secret_name>`** (e.g., `AchievementTracker:steam_api_key`, `AchievementTracker:psn_npsso`), **not** `AchievementTracker:<provider>:<secret_name>`.
  - `resolve_secret()` checks environment variables (`STEAM_API_KEY`, etc.) first, then `WindowsCredentialStore.get(name)`.
- **Proposed Namespaced Credential Format:**
  - **`AchievementTracker:acct:<credential_namespace>:<secret_name>`** (where `<credential_namespace>` is a unique per-account token stored in `accounts.credential_namespace`).
- **Default-Account-Only Legacy Fallback:**
  - Fallback read to `AchievementTracker:<secret_name>` is permitted **strictly and exclusively** when:
    1. The target `accounts` row has `is_default = 1` (bootstrapped/migrated from legacy v22), **AND**
    2. No namespaced entry `AchievementTracker:acct:<credential_namespace>:<secret_name>` exists yet for that account.
  - **Environment Variable Nuance (Audit Catch):** In live `credentials.py:173-177`, `resolve_secret()` reads global process env vars (`STEAM_API_KEY`, `PSN_NPSSO`, etc.) *before* the OS store. For multi-account safety in v23, global single-tenant env vars must ALSO follow the same default-account-only scoping so secondary accounts can never silently authenticate with Account #1's env var.
- **Why Secondary Accounts Must Never Silently Use Default Credentials:**
  - If Account #2 on Steam or PSN fell back to Account #1's legacy `AchievementTracker:steam_api_key` or `AchievementTracker:psn_npsso`, syncing Account #2 would authenticate against Account #1's external identity — triggering `AccountIdentityConflictError` at best, or cross-contaminating sync state/rate limits or leaking Account #1's token scope to an account the user intentionally left unauthenticated.
- **When Credentials Are Deleted & Why Cleanup Occurs Strictly After Database `COMMIT`:**
  - Credentials are deleted during Account Detach or Account Purge workflows.
  - Windows Credential Manager (`CredDeleteW`) cannot participate in SQLite transactions (`BEGIN IMMEDIATE ... COMMIT`). Deleting credentials *before* `COMMIT` would permanently destroy valid user credentials if the SQLite transaction later rolled back. Running credential cleanup strictly **after** SQLite `COMMIT` guarantees DB rollback leaves OS credentials untouched (**Outcome A**).
- **What Happens If Cleanup Fails After Database `COMMIT` & How Retry Works (Rev 11 3-Outcome Contract):**
  - **Outcome A (DB fails before `COMMIT`):** `ROLLBACK`; OS credentials untouched; returns `{db_committed: False, credentials_cleaned: False, status: "failed"}`.
  - **Outcome B (DB commits + credential cleanup succeeds):** All `AchievementTracker:acct:<ns>:*` entries (and legacy `AchievementTracker:<secret_name>` *only* when detaching/purging that legacy default account and confirming no other account depends on it) are deleted; returns `{db_committed: True, credentials_cleaned: True, status: "completed"}`.
  - **Outcome C (DB commits + credential cleanup fails, e.g., Win32 error):** Never falsely claims the DB rolled back. Returns `{db_committed: True, credentials_cleaned: False, status: "completed_with_pending_credential_cleanup", pending_credential_namespace: "<ns>", cleanup_error: "<err>"}` and exposes an idempotent **Retry Credential Cleanup** action that invokes `CredDeleteW` only (treating `ERROR_NOT_FOUND (1168)` as already cleaned) with **zero DB writes**.
- **Security & Account-Isolation Implications:**
  - Zero secrets ever enter SQLite, JSON exports, Friend Snapshots, `local_device_id.json`, logs, or Git.
  - Strict namespace isolation prevents cross-account credential leakage.
  - Windows Generic Credentials are DPAPI-encrypted per logged-in Windows user account, and `CredDeleteW` is idempotent.
- **Separate Rev 11 Wording Addendum:** See **Section 8 (Addendum C)** below.

---

## 6. Detailed Review — Decision D: Idempotency Conflict Test Update

**Classification:** Implementation Compatibility Requirement (**PENDING USER APPROVAL**; directly enforces Rev 11 Section 9.2 unchanged).

- **Current Test Behavior (`tests/test_db.py:211-221`):**
  - `test_record_event_deduplicates_by_idempotency_key` inserts `idempotency_key="abc"` with `payload={"n": 1}`, then calls `record_event()` a second time with the exact same `idempotency_key="abc"` and **different** `payload={"n": 2}`, asserting `second == (first[0], False)` and that `{"n":1}` stayed stored.
  - Live `src/achievement_tracker/events.py:48-70` uses `INSERT ... ON CONFLICT (idempotency_key) DO NOTHING` and returns `(existing_id, False)` without comparing `(game_id, event_type, source, canonical_json(payload))`.
- **Identical Retry vs. Conflicting Retry:**
  - **Identical retry:** Same `idempotency_key` AND identical `(game_id, event_type, source, canonical_json(payload))` (including semantically identical JSON with reordered keys like `{"b": 2, "a": 1}` vs. `{"a": 1, "b": 2}`). Safely deduplicated -> returns `(existing_id, False)`, leaving the stored row untouched.
  - **Conflicting retry:** Same `idempotency_key` with **any** mismatch in `game_id`, `event_type`, `source`, or `canonical_json(payload)` (e.g., `{"n": 2}` vs. `{"n": 1}`). Raises `EventIdempotencyConflictError` without modifying the stored event.
- **Why Silently Accepting a Different Payload Under the Same Key Is Dangerous:**
  - It masks idempotency-key collisions (e.g., two different accounts, games, or achievement events accidentally hashing to the same key), silently discards the second event's provenance/payload, and links the wrong historical event row (`event_id`) to an unlock or silently drops an audit record with zero error signal.
- **Proposed `EventIdempotencyConflictError` Behavior & Rev 11 Alignment:**
  - Does **NOT** change Rev 11 architecture — directly enforces Rev 11 Section 9.2 (`record_event()` contract).
  - Updates `test_record_event_deduplicates_by_idempotency_key` to explicitly test both identical retries (including key-order canonicalization) and conflicting retries (`pytest.raises(EventIdempotencyConflictError)`), plus updates raw v22-style `sessions`/`achievements` test fixtures in `tests/test_db.py:146-205` for post-v23 explicit provenance columns.
- **CRITICAL Live-Caller Compatibility Audit (Verified Live Code Findings):**
  Auditing every caller of `record_event()` across `src/achievement_tracker/` revealed **four real live call paths** that will raise `EventIdempotencyConflictError` on normal repeated operation if `events.py` is tightened without updating those callers in Phase 4/5:
  1. **Rules Engine (`rules.py:293-315` -> `unlocks.py:610-619`):**
     - `evaluate_database()` re-evaluates all rules on every run and calls `record_rule_matches()` for every satisfied rule, which calls `record_event(idempotency_key=f"rule:{scope_tag}:{match.rule.key}", payload=match.evidence)` *before* checking if the achievement is already unlocked.
     - `_eval_total_playtime()` sets `observed_total_seconds` to the **cumulative sum of all sessions**, and `_eval_session_count()` sets `qualifying_sessions` to `len(qualifying)` across **all sessions**. Playing one additional session after unlocking a playtime or session-count rule changes `match.evidence` -> **guaranteed `EventIdempotencyConflictError` crash** unless `record_rule_matches()` skips `record_event()` for already-unlocked rules (or `_eval_*` freezes evidence at the threshold-crossing session).
  2. **Steam Local Cache vs. Steam Online API (`steam_local.py:387` vs. `adapters/steam.py:1010, 1129` -> `unlocks.py:444-451`):**
     - Both callers pass `adapter_id="steam"` to `record_imported_achievements()`, producing the **exact same `idempotency_key`** (`import:steam:game:{game_id}:{item.key}`), while `steam_local.py` sets `payload={"steam_appid": aid, "source_method": "local_steam_cache"}` and `steam.py` sets `payload={"steam_appid": aid}`. Unlocking via local `.bin` cache and later syncing online (or vice versa) will raise `EventIdempotencyConflictError` unless `record_imported_achievements()` skips re-recording events for already-verified unlocks or uses distinct method/account-scoped keys.
  3. **RetroAchievements Softcore -> Hardcore / Points Change (`adapters/retroachievements.py:118-123`):**
     - Includes `"hardcore": bool(hardcore_raw)` and `"points": int(points)` in `payload` under `import:retroachievements:game:{game_id}:ra_{ach_id}`. Earning an achievement in softcore and later in hardcore (or RA updating point values) changes `payload` under the same key -> raises `EventIdempotencyConflictError` on re-sync.
  4. **Manual Achievements (`unlocks.py:334-341`):**
     - Uses `idempotency_key=f"manual:{scope_tag}:{clean_key}"` with `payload={"key": clean_key, "title": clean_title}`. Calling `record_manual_achievement()` again for the same key with a modified `title` raises `EventIdempotencyConflictError` instead of silently returning `(record, False)`.
  - **Conclusion:** Decision D's `EventIdempotencyConflictError` contract is architecturally sound — it exposed 4 real latent idempotency-key collisions in the live codebase — and Phase 4/5 MUST update these 4 callers alongside Phase 3's `events.py` change.

---

## 7. Separate Review — Rev 11 Wording Addendum B (Section 10.1 Portable Backup Path)

*(Independent approval item — `10-schema-v23-proposal-rev11.md` has NOT been modified.)*

- **Location:** `10-schema-v23-proposal-rev11.md`, Section 10.1 (lines 1153–1154)
- **Exact Original Wording:**
  > `Preserved identically from Rev 9: distinct deployment roots (<project_root>/backups/, <portable_root>/backups/, <app_data_root>/backups/ under %LOCALAPPDATA%\AchievementTracker\, never read-only executable install directory), strict fail-closed with 4-part error contract, standalone sqlite3.Connection.backup() verified read-only in isolation (never repairing incomplete backups by deleting WAL/SHM), non-overwriting UTC filenames, verified .gitignore exclusion, and OS kernel exclusive handle lock (<db_dir>/.migration.lock, automatically released by Windows on crash).`
- **Exact Proposed Wording:**
  > `Preserved identically from Rev 9, with portable-mode path aligned to paths.py and PORTABLE-README.txt: distinct deployment roots (<project_root>/backups/, <portable_root>/data/backups/, <app_data_root>/backups/ under %LOCALAPPDATA%\AchievementTracker\, never read-only executable install directory), strict fail-closed with 4-part error contract, standalone sqlite3.Connection.backup() verified read-only in isolation (never repairing incomplete backups by deleting WAL/SHM), non-overwriting UTC filenames, verified .gitignore exclusion, and OS kernel exclusive handle lock (<db_dir>/.migration.lock, automatically released by Windows on crash).`
- **Why the Correction Is Needed:** `paths.py:60-73` and `portable.py:131-134` (`PORTABLE-README.txt`) both place portable backups inside `<portable_root>/data/backups/`. Implementing `<portable_root>/backups/` literally from Rev 11 would split portable user data across two directories and break the documented portable contract.
- **Architectural Change or Documentation Alignment?** Pure **documentation alignment** with verified live behavior. Zero schema, SQL, or architectural impact.
- **Implementation Consequences:** `paths.py:migration_backups_dir()` returns `<portable_root>/data/backups/` in portable mode, matching `default_backups_dir()` and keeping all portable user data inside `data/`.

---

## 8. Separate Review — Rev 11 Wording Addendum C (Section 3.4 Legacy Credential Key Format)

*(Independent approval item — `10-schema-v23-proposal-rev11.md` has NOT been modified.)*

- **Location:** `10-schema-v23-proposal-rev11.md`, Section 3, item 4 (line 872)
- **Exact Original Wording:**
  > `4. **Credential Namespacing:** OS Credential Manager keys use AchievementTracker:acct:<credential_namespace>:<secret_name> with read-fallback to legacy AchievementTracker:<provider>:<secret_name> for the default migrated account. Zero secrets in SQLite, exports, Friend Snapshots, logs, or Git.`
- **Exact Proposed Wording:**
  > `4. **Credential Namespacing:** OS Credential Manager keys use AchievementTracker:acct:<credential_namespace>:<secret_name> with read-fallback to the actual live v22 legacy key format AchievementTracker:<secret_name> (matching credentials.py KNOWN_SECRETS) strictly for the default migrated account (is_default = 1) when no namespaced entry exists. Secondary and newly added accounts never fall back to legacy keys. Zero secrets in SQLite, exports, Friend Snapshots, logs, or Git.`
- **Why the Correction Is Needed:** Verified live `credentials.py:19-31, 114` stores keys under `AchievementTracker:<secret_name>` (e.g., `AchievementTracker:steam_api_key`). Using Rev 11's shorthand `AchievementTracker:<provider>:<secret_name>` would fail to find any existing user's saved Windows Credential Manager keys on upgrade.
- **Architectural Change or Documentation Alignment?** Pure **documentation alignment** with verified live behavior (plus explicit reinforcement of the default-only restriction). Zero schema or SQL impact.
- **Implementation Consequences:** `credentials.py` fallback logic looks up exact `AchievementTracker:<secret_name>` keys for `is_default = 1` migrated accounts only, guaranteeing zero credential breakage on v22->v23 upgrade.

---

## 9. User-Facing Decision Matrix

| Item | Type | Proposed Resolution | Main Benefit | Main Risk | Rev 11 Change? | Approval Required |
|------|------|--------------------|--------------|-----------|----------------|-------------------|
| **Decision A** | Architectural Decision | Remove `UPDATE achievement_events SET game_id = ...` in `registry.py:merge_games()`, letting `ON DELETE SET NULL` preserve immutable events; also fix `game_platform_playtime` merge (removing bare `except`) and scope achievement merge lookup by full `(ownership_origin, account_id, device_id)` identity. | Preserves strict Rev 11 event immutability and prevents silent playtime loss and cross-account achievement merging during game merges. | Non-unlock raw `custom_event` rows from the deleted source game lose their `game_id` link (`NULL`), and direct `achievement_events WHERE game_id = target_id` queries will not include pre-merge source events unless joined through `achievement_unlocks.event_id`. Also depends on SQLite 3.49.1 runtime gate Case 6.1 passing. | **No** (preserves Rev 11 unchanged) | **PENDING USER APPROVAL** |
| **Decision B** | Implementation Compatibility Requirement | Use `<project_root>/backups/` (Dev), `<portable_root>/data/backups/` (Portable), and `%LOCALAPPDATA%\AchievementTracker\backups\` (Installed), fail-closed if unwritable, never writing to the executable install dir. | Keeps portable bundles 100% self-contained in `data/`, respects read-only install dirs, and isolates dev backups inside `.gitignore`'d `backups/`. | Minor split in Dev mode if a developer runs from a source checkout against their personal `%LOCALAPPDATA%` DB (normal backups in `%LOCALAPPDATA%`, migration backups in `<project_root>/backups/`). | **No directly** (requires Addendum B for portable path wording) | **PENDING USER APPROVAL** |
| **Decision C** | Implementation Compatibility Requirement | Store v23 secrets at `AchievementTracker:acct:<credential_namespace>:<secret_name>`, allow fallback to exact live `AchievementTracker:<secret_name>` (and global env vars) strictly for `is_default = 1` migrated accounts with no namespaced key yet, and run post-`COMMIT` credential cleanup with 3-outcome contract + idempotent Retry. | Zero credential loss for existing v22 users on upgrade, strict multi-account isolation, and zero destructive credential loss on DB rollback. | Residual orphaned OS credentials in Outcome C if cleanup fails and user never clicks Retry; must also scope global env vars (`STEAM_API_KEY`, etc.) to `is_default = 1` to avoid cross-account leakage. | **No directly** (requires Addendum C for legacy key wording) | **PENDING USER APPROVAL** |
| **Decision D** | Implementation Compatibility Requirement | Enforce Rev 11 Section 9.2 `EventIdempotencyConflictError` on mismatched retries in `events.py`, update `tests/test_db.py` to test both identical and conflicting retries, **and** update the 4 live callers (`rules.py`/`record_rule_matches`, `steam_local` vs. `steam`, `retroachievements`, `record_manual_achievement`) so routine re-syncs/re-evaluations never emit conflicting payloads under reused keys. | Eliminates silent payload/provenance loss on key collisions and directly enforces Rev 11 Section 9.2. | If implemented in `events.py` without updating the 4 live callers in Phase 4/5, routine `evaluate_database()`, Steam local+online sync, and RA softcore->hardcore sync **will crash** with `EventIdempotencyConflictError`. | **No** (directly enforces Rev 11 Section 9.2) | **PENDING USER APPROVAL** |
| **Addendum B** | Rev 11 Wording Addendum | Update Rev 11 Section 10.1 portable path wording from `<portable_root>/backups/` to `<portable_root>/data/backups/`. | Keeps authoritative Rev 11 spec 100% consistent with `paths.py`, `PORTABLE-README.txt`, and Decision B. | None (1-line documentation alignment only). | **Yes (1-line wording clarification in Section 10.1)** | **PENDING USER APPROVAL** |
| **Addendum C** | Rev 11 Wording Addendum | Update Rev 11 Section 3.4 legacy fallback wording from `AchievementTracker:<provider>:<secret_name>` to `AchievementTracker:<secret_name>` (default migrated account only). | Keeps authoritative Rev 11 spec 100% accurate to live `credentials.py` behavior and Decision C. | None (1-line documentation alignment only). | **Yes (1-line wording clarification in Section 3.4)** | **PENDING USER APPROVAL** |

### Technical Recommendations (For User Consideration — Nothing Approved)

- **Decision A — Recommend APPROVE**, with explicit runtime verification of Case 6.1 on SQLite 3.49.1 at the Phase 2 gate (applying Rev 11's fail-closed fallback if SQLite trigger ordering aborts `ON DELETE SET NULL`).
- **Decision B & Addendum B — Recommend APPROVE**, with explicit clarification of `$ACHIEVEMENT_TRACKER_DB` custom-path override behavior.
- **Decision C & Addendum C — Recommend APPROVE**, extending the default-account-only scoping rule to global environment variables (`STEAM_API_KEY`, `PSN_NPSSO`, etc.) in `resolve_secret()`.
- **Decision D — Recommend APPROVE WITH CALLER-COMPATIBILITY MANDATE**, pairing `EventIdempotencyConflictError` with mandatory Phase 4/5 caller updates for `record_rule_matches()`, `record_imported_achievements()`, and `record_manual_achievement()`.

---

## 10. Independent Risk & Consistency Assessment

### Decision A — Event Immutability During Game Merges
1. **Data-Loss Risks:** Zero loss of `achievement_events` or `achievement_unlocks` rows. However, for *non-unlock* `custom_event` rows tied to `source_id`, setting `game_id = NULL` permanently severs the SQL link to `target_id` unless the game identifier was also recorded inside `payload`. Also note `registry.py:554`: when two achievements share the exact same identity key on both `source` and `target` and both are unlocked, `merge_games()` keeps the earlier `unlocked_at` and deletes the duplicate `achievement_unlocks` row (the underlying `achievement_events` row still remains intact, unreferenced).
2. **Backward-Compatibility Risks:** Any external script or future query running `SELECT * FROM achievement_events WHERE game_id = ?` after merging two games will not see pre-merge events from `source_id`. Verified: no existing code in `src/achievement_tracker/` runs that query.
3. **User-Visible Behavioral Changes:** None in the current UI/Timeline (which reads `achievement_unlocks` joined with `achievements`). JSON exports (`backup.py:257`) will show `"game_id": null` for events whose source game was merged away.
4. **Migration Implications:** None during v22->v23 migration itself; applies only to post-v23 `merge_games()` calls.
5. **Security Implications:** Preserves append-only audit integrity; prevents silent tampering with historical event ownership.
6. **Unresolved Assumptions:** **Cannot be validated statically:** whether SQLite 3.49.1 deletes the parent `games` row before firing child `BEFORE UPDATE OF game_id` triggers during `ON DELETE SET NULL` (Case 6.1). Explicitly deferred to the mandatory Phase 2 runtime gate.
7. **Alternatives:** (a) Soft-delete merged games via `merged_into_game_id` instead of `DELETE FROM games` (requires schema changes beyond Rev 11); (b) Add a merge-scoped exception to `achievement_events_game_id_guard` (weakens Rev 11 immutability).
8. **Reversibility After Implementation:** Partially reversible at the code level, but `game_id` values already transitioned to `NULL` by past merges cannot be reconstructed unless logged elsewhere.
9. **Required Proving Tests:** `test_achievement_events_immutability_sqlite_3491` (Cases 6.1–6.6), `test_merge_games_v23_preserves_immutable_events_and_unlock_links`, `test_merge_games_v23_preserves_identity_scoped_playtime_without_swallowing_errors`, `test_merge_games_v23_does_not_collapse_distinct_accounts_achievements`.

### Decision B & Addendum B — Backup Destination Policy
1. **Data-Loss Risks:** Very low. Strict fail-closed aborts migration before touching the DB if the backup directory cannot be created, written, or verified.
2. **Backward-Compatibility Risks:** Low for Portable and Installed modes (matches `paths.py:default_backups_dir()`). In **Development mode**, `paths.py` currently routes `default_backups_dir()` to `%LOCALAPPDATA%\AchievementTracker\backups\` when `portable.flag` is absent, while `migration_backups_dir()` will route to `<project_root>/backups/` — creating two distinct backup folders on a developer's machine unless clarified.
3. **User-Visible Behavioral Changes:** Portable users continue seeing all backups in `<portable_root>/data/backups/`; installed users in `%LOCALAPPDATA%\AchievementTracker\backups\`; developers see migration backups in `<project_root>/backups/`.
4. **Migration Implications:** Directly controls where `pre_v23_migration_<UTC>.db` and its `.manifest.json` are written and verified during Step 5 of the migration sequence.
5. **Security Implications:** `.gitignore` line 24 excludes `backups/`, preventing accidental commits of personal databases in dev checkouts. `%LOCALAPPDATA%\AchievementTracker\backups\` inherits Windows per-user ACLs.
6. **Unresolved Assumptions:** **Cannot be fully validated from code/docs:** desired backup destination when `$ACHIEVEMENT_TRACKER_DB` explicitly points to an arbitrary custom path outside all three default roots (e.g., `E:\CustomPath\tracker.db`).
7. **Alternatives:** Derive `<custom_db_dir>/backups/` when `ACHIEVEMENT_TRACKER_DB` is explicitly set while using the 3 deployment roots otherwise; or unify Dev `default_backups_dir()` with `<project_root>/backups/`.
8. **Reversibility After Implementation:** High — changing a path helper later does not affect the database schema, though older backups remain in the prior folder.
9. **Required Proving Tests:** Unit/integration tests for `migration_backups_dir()` across Dev (`pyproject.toml`), Portable (`portable.flag`), Installed (`sys.frozen` / no `pyproject.toml`), read-only install dir, unwritable backup dir (verifying 4-part fail-closed error and zero silent redirection), and custom `ACHIEVEMENT_TRACKER_DB` override behavior.

### Decision C & Addendum C — Legacy Credential Fallback & Post-Commit Cleanup
1. **Data-Loss Risks:** Low for DB data. Post-commit cleanup guarantees DB rollback never deletes valid credentials. Risk of deleting a shared legacy key during detach/purge is mitigated by checking that no other account relies on that legacy key before calling `CredDeleteW`.
2. **Backward-Compatibility Risks:** Eliminates upgrade breakage (existing v22 keys in `AchievementTracker:<secret_name>` continue working for the default migrated account). Audit catch: live `resolve_secret()` (`credentials.py:173-177`) prioritizes global env vars unconditionally — must be updated so global env vars also apply ONLY to `is_default = 1`.
3. **User-Visible Behavioral Changes:** Existing single-account users see seamless continuity; users adding a 2nd account on the same platform must supply its own credentials and will never silently authenticate as Account #1. Detaching/purging with an OS Credential Manager error surfaces a clear "completed with pending credential cleanup" banner with a Retry button.
4. **Migration Implications:** Migration does not read or mutate Windows Credential Manager directly; legacy fallback happens at runtime when an unverified/bootstrapped default account (`is_default = 1`) syncs before re-saving credentials into its namespace.
5. **Security Implications:** High positive impact (strict per-account credential isolation; zero secrets in SQLite/exports/logs). Residual note: in **Outcome C** (cleanup fails after DB `COMMIT`), the deleted account's API key remains in Windows Credential Manager until the user runs Retry Credential Cleanup or removes it manually.
6. **Unresolved Assumptions:** **Cannot be validated from code/docs:** how Windows Credential Manager handles enumeration/cleanup if future secret names are added outside `KNOWN_SECRETS` (currently `WindowsCredentialStore` only implements `CredReadW`/`CredWriteW`/`CredDeleteW`, not `CredEnumerateW`).
7. **Alternatives:** Lazy-copy legacy `AchievementTracker:<secret_name>` into `AchievementTracker:acct:<ns>:<secret_name>` on first read while keeping the legacy key until explicit user cleanup; or implement `CredEnumerateW` for complete namespace sweeps.
8. **Reversibility After Implementation:** High for fallback/naming logic (as long as old keys aren't prematurely deleted); irreversible once a user's OS credential is deleted via `CredDeleteW` (user would re-enter their API key).
9. **Required Proving Tests:** `test_legacy_credential_fallback_default_account_only`, `test_secondary_account_never_inherits_default_legacy_credential_or_env_var`, `test_credential_cleanup_three_outcomes` (Outcome A rollback leaves creds untouched; Outcome B commits + cleans; Outcome C commits + reports pending cleanup + idempotent Retry succeeds with zero DB writes).

### Decision D — Idempotency Conflict Enforcement & Test Update
1. **Data-Loss Risks:** Zero data loss — prevents silent discarding of conflicting event payloads.
2. **Backward-Compatibility Risks:** **HIGH if implemented naively in `events.py` alone.** Four live call paths currently reuse an `idempotency_key` with legitimately evolving payloads (`rules.py:293-315` -> `unlocks.py:610`; `steam_local.py:387` vs. `steam.py:1010/1129`; `retroachievements.py:118-123`; `unlocks.py:334-341`).
3. **User-Visible Behavioral Changes:** Zero breakage once the 4 live callers are updated; buggy external TCP connectors sending different payloads under a recycled `idempotency_key` will receive an explicit conflict error instead of silent corruption.
4. **Migration Implications:** None during v22->v23 schema migration (existing `achievement_events` rows already have unique `idempotency_key`s).
5. **Security Implications:** Prevents silent spoofing or overwriting of recorded event evidence under a reused connector `idempotency_key`.
6. **Unresolved Assumptions:** **Cannot be validated from existing external clients/plugins:** whether any user-installed third-party plugin (`plugins.py:353`) or external TCP connector reuses an `idempotency_key` while varying `payload` fields across retries.
7. **Alternatives:**
   - **Recommended Pair with Decision D:** Keep strict `EventIdempotencyConflictError` in `events.py` (preserving Rev 11 Section 9.2), AND update `record_rule_matches()`, `record_imported_achievements()`, and `record_manual_achievement()` in Phase 4/5 so already-unlocked achievements do not redundantly re-call `record_event()` with updated payloads, separate `steam_local` vs. `steam` keys (plus multi-account scoping), and keep threshold-crossing evidence deterministic.
   - *Weaker alternative (not recommended):* Log a warning instead of raising `EventIdempotencyConflictError` — violates Rev 11 Section 9.2.
8. **Reversibility After Implementation:** High — purely application-layer logic in `events.py` and callers; zero schema dependency.
9. **Required Proving Tests:** Updated `test_record_event_deduplicates_by_idempotency_key` (identical retry + key-reordered JSON retry + conflicting `payload`/`game_id`/`event_type`/`source` raising `EventIdempotencyConflictError`), `test_evaluate_database_twice_after_new_session_no_idempotency_conflict`, `test_steam_local_then_steam_api_sync_no_idempotency_conflict`, `test_retroachievements_softcore_then_hardcore_no_idempotency_conflict`, `test_manual_achievement_duplicate_key_behavior`.

---

## 11. Phase 1 Implementation Preview & Dependency Readiness

If the user explicitly approves all six pending items and grants Phase 1 authorization, **only Phase 1 (Pure Foundation Utilities)** would begin:

- **Exact Phase 1 Files Expected to Be Added / Modified:**
  1. `src/achievement_tracker/timeutil.py`: `is_canonical_utc_ms()`, `parse_canonical_utc_ms()`, `normalize_legacy_timestamp_to_utc_ms()`.
  2. `src/achievement_tracker/sql_splitter.py` *(new module)*: Rev 11 Section 10.2 token-aware `split_sql_statements()`.
  3. `src/achievement_tracker/migration_lock.py` *(new module)*: OS kernel exclusive lockfile (`CreateFileW` share-mode `0` on Windows, `fcntl.flock` on POSIX).
  4. `src/achievement_tracker/paths.py`: `migration_backups_dir()` (implementing Decision B) and `local_device_id_path()`.
  5. `src/achievement_tracker/backup.py`: `verify_standalone_backup()`, `_atomic_move_no_replace()`, `create_verified_migration_backup()`, and dedicated non-destructive `restore_migration_backup()` (`auto_migrate=False`, `.migration_recovery_state.json` sentinel), keeping existing `restore_database()` distinct.
- **Internal Implementation Order:** `timeutil.py` -> `sql_splitter.py` -> `paths.py` + `migration_lock.py` -> `backup.py`.
- **Tests Added in Phase 1:** Canonical Gregorian timestamp tests, SQL splitter tests (4 quote styles, comments between `CREATE`/`TRIGGER`/`BEGIN`, nested `CASE`, fail-closed unterminated constructs, `sqlite3.complete_statement()`), standalone backup verification, read-only fail-closed 4-part error tests, atomic no-replace filename collision & concurrent backup tests, kernel lockfile contention/crash-release tests, and all 11 recovery failure-injection tests (**R1–R11**).
- **Why Phase 1 Requires Zero Schema Migration:** Every Phase 1 module is an additive pure utility or standalone backup/lock helper; `migrations/023_accounts_and_devices.sql` is not created in Phase 1, and `db.py` stays at v22.
- **Live v22 Database Protection:** `PRAGMA user_version` stays `22`; all tests run strictly against `tmp_path` / `:memory:` fixtures; all 349 existing tests must continue passing.
- **Preconditions Before Phase 2 Creates `023_accounts_and_devices.sql`:**
  1. Explicit user approval of Decisions A–D and Addenda B–C.
  2. 100% pass rate across all existing 349 tests + all new Phase 1 unit/integration/R1–R11 tests.
  3. Phase 2 then runs the mandatory **Hard-Stop Runtime Gate** (`test_achievement_events_immutability_sqlite_3491` Cases 6.1–6.6 on independent SQLite 3.49.1 fixtures + `test_split_sql_statements_rev10_triggers_and_case_nesting` on disposable `:memory:` DBs only).
- **Separate Approval Before Any Live Database Migration:** Required after Phase 9 completes a dry-run migration + recovery rehearsal on a disposable copy of the real user v22 database.

---

## 12. Outstanding Questions Requiring User Input

1. **Formal Sign-Off on All Six Pending Items:**
   - [ ] **Decision A** (Event immutability via `ON DELETE SET NULL` during game merges + playtime/identity merge fixes)
   - [ ] **Decision B** (Dev/Portable/Installed backup destination policy)
   - [ ] **Decision C** (Namespaced credentials + default-only legacy `AchievementTracker:<secret_name>` fallback + post-commit 3-outcome cleanup)
   - [ ] **Decision D** (`EventIdempotencyConflictError` enforcement + test update + mandatory live-caller fixes)
   - [ ] **Rev 11 Addendum B** (Section 10.1 `<portable_root>/data/backups/` wording alignment)
   - [ ] **Rev 11 Addendum C** (Section 3.4 `AchievementTracker:<secret_name>` wording alignment)
2. **Nuance 1 (Decision B — Custom `$ACHIEVEMENT_TRACKER_DB` & Dev Mode):** When `$ACHIEVEMENT_TRACKER_DB` points to an explicit custom path outside all three default roots, should `migration_backups_dir()` still write to `<project_root>/backups/`, or derive `<custom_db_dir>/backups/`?
3. **Nuance 2 (Decision C — Global Environment Variable Scoping):** Confirm that global single-tenant environment variables (`STEAM_API_KEY`, `PSN_NPSSO`, etc. in `credentials.py:resolve_secret()`) should follow the exact same **default-account-only (`is_default = 1`)** fallback rule as legacy Windows Credential Manager keys.
4. **Nuance 3 (Decision D — Handling the 4 Live Callers):** Confirm that Phase 4/5 should pair Decision D's `EventIdempotencyConflictError` with updating `record_rule_matches()`, `record_imported_achievements()`, and `record_manual_achievement()` so routine syncs and rule evaluations never raise false-positive conflicts.

---

## 13. Governance Stop Confirmation

- All six approval items remain **PENDING EXPLICIT USER APPROVAL**.
- **Implementation authorization remains NOT GRANTED.**
- No application source code, SQL migrations, tests, dependencies, `10-schema-v23-proposal-rev11.md`, or live SQLite database were modified.
