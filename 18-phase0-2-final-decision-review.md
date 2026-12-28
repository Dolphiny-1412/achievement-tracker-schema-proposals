# Achievement Tracker — Phase 0.2 Final Decision Review

> **Governance Status:** Documentation, Technical Validation, and Decision Preparation **ONLY**.
> - **Schema Documentation Repository (`Dolphiny-1412/achievement-tracker-schema-proposals`):** Verified clean at commit `739925507ed88ca94cf214204d646b5dfb114806` prior to adding this document.
> - **Documents `10-schema-v23-proposal-rev11.md` and `11-schema-v23-implementation-plan.md`:** **UNTOUCHED.**
> - **Application Repository (`Dolphiny-1412/Achievement-tracker`) & Live SQLite Database (`v22`):** **UNTOUCHED & NOT PUSHED.**
> - **All Nine Independent Decision Items (A–I):** **PENDING EXPLICIT USER APPROVAL.**
> - **Phase 1 Implementation:** **NOT AUTHORIZED / NOT STARTED.**

---

## 1. Executive Summary

- **Zero Approvals Granted to Date:** Independent review of the entire repository history (`04`–`17`) confirms that **0** of the 9 Phase 0 decision items have been explicitly approved by the user; all 9 remain strictly **PENDING USER APPROVAL**.
- **Two Critical Cross-Decision Insights Identified Since Document 17:**
  1. **Nuance 2 Recommendation Refined (`Option 2B` Now Recommended Over `Option 2A`):** Cross-checking Decision C against Nuance 2 revealed a silent-override hazard under Option 2A (`global env > namespaced > legacy` for `is_default = 1`): if a user explicitly saves a new namespaced API key in the UI for their default account while a stale pre-v23 `STEAM_API_KEY` or `PSN_NPSSO` environment variable still exists in Windows, Option 2A would **silently override the explicitly saved namespaced credential**. **Option 2B** (`namespaced > global env > legacy` strictly for `is_default = 1`; `namespaced` ONLY for `is_default = 0`) eliminates unexpected override of explicitly saved credentials while still supporting legacy env-var fallback on freshly migrated accounts.
  2. **Decision D Cross-Phase Ordering Conflict Flagged:** Document `11-schema-v23-implementation-plan.md` placed `events.py` strict `EventIdempotencyConflictError` enforcement in **Phase 3**, while the 5 live callers (`unlocks.py`, `rules.py`, `steam_local.py`, `adapters/retroachievements.py`) were placed in **Phases 4–5**. Activating strict conflict checks in Phase 3 *before* updating all 5 callers would leave an intermediate broken state where routine rule evaluations and Steam/RA re-syncs crash. Updating all 5 callers **atomically alongside (or strictly prior to)** activating strict enforcement resolves this conflict cleanly.
- **Phase 1 Readiness Split:** Three of the five Phase 1 files (`timeutil.py`, `sql_splitter.py`, `migration_lock.py`) are **technically ready** with zero remaining ambiguities. The remaining two files (`paths.py`, `backup.py`) are **blocked solely by pending user decisions** (**Decision B** + **Nuance 1**, plus **Addendum B** for spec alignment) and explicit **Phase 1 authorization**.
- **Application Repository Publication Status:** Unchanged since Document 17 — local `main` (`74a04a5...`) remains strictly fast-forward **149 commits ahead, 0 behind** of remote `origin/main` (`e8ba636c...`), tracked tree clean, 8 untracked schema drafts untouched, tag-only release workflow, zero new unpublished emails, zero DB/secret/binary leaks. External `git bundle` backup remains required before any authorized push.

---

## 2. Current Repository & Document Verification (Stage 1)

### A. Verified Repository Inventory (`Dolphiny-1412/achievement-tracker-schema-proposals`)
- **Verified Local `HEAD` == Remote `origin/main` (via `git ls-remote origin`):** `739925507ed88ca94cf214204d646b5dfb114806` (working tree clean).
- **Documents Inspected:** `10-schema-v23-proposal-rev11.md`, `11-schema-v23-implementation-plan.md`, `12-schema-v23-phase0-decision-review.md`, `13-schema-v23-phase0-closure-and-phase1-readiness.md`, `14-schema-v23-phase0-final-decision-packet.md`, `15-local-remote-repository-reconciliation-audit.md`, `16-phase0-decision-and-publication-readiness-report.md`, `17-phase0-1-decision-resolution-and-phase1-readiness-report.md`.

### B. Reconciliation Audit Findings
1. **Decisions Already Explicitly Approved by User:** **None (0 of 9).** All 9 items remain pending.
2. **Contradictions / Drifts Found Across Documents `10`–`17`:**
   - **Rev 11 Section 10.1 vs. Live Code & Plan `11`:** Rev 11 wrote `<portable_root>/backups/`; live `paths.py:60-73` & `portable.py:131-134` use `<portable_root>/data/backups/` *(tracked as pending Item E / Addendum B)*.
   - **Rev 11 Section 3.4 vs. Live Code & Plan `11`:** Rev 11 wrote `AchievementTracker:<provider>:<secret_name>`; live `credentials.py:19-31, 114` uses `AchievementTracker:<secret_name>` *(tracked as pending Item F / Addendum C)*.
   - **Plan `11` Phase 3 vs. Phases 4–5 Ordering (`events.py` vs. 5 Callers):** Plan `11` places `events.py` strict `EventIdempotencyConflictError` in Phase 3 and caller updates in Phases 4–5; cross-decision review confirms all 5 callers must update **atomically with or before** activating strict conflict checks *(resolved in Section 4 below)*.
   - **Document `17` vs. Document `18` Nuance 2 Recommendation:** Document `17` recommended Option 2A (`env > namespaced > legacy` for `is_default = 1`); cross-decision review identified that Option 2A permits a stale global env var to silently override an explicitly saved namespaced credential, so Document `18` refines the technical recommendation to **Option 2B** (`namespaced > env > legacy` for `is_default = 1`).
   - **Minor Historical Notes (Not Modified):** Plan `11` lines 7/729 cite prior commit `0cc84ba`; Document `13` Section 7 omits that `Achievement-tracker` remote `origin/main` is at `e8ba636c` *(already reconciled in Documents `14`–`17`)*.
3. **Recommendations Depending on Unverified Assumptions (Explicitly Flagged):**
   - **Decision A:** Assumes SQLite `3.49.1` deletes the parent `games` row before firing child `BEFORE UPDATE OF game_id` triggers during `ON DELETE SET NULL` (Case 6.1). **Cannot be proven statically**; gated by the mandatory Phase 2 runtime test `test_achievement_events_immutability_sqlite_3491` with Rev 11 Section 9.2 fail-closed cascade-flag fallback.
   - **Decision C:** Assumes all secrets stored under a namespace belong to `KNOWN_SECRETS` (7 keys) because `WindowsCredentialStore` currently implements `CredReadW`/`CredWriteW`/`CredDeleteW` without `CredEnumerateW`.
   - **Decision D:** Unknown whether any external user-installed third-party plugin (`plugins.py:353`) or custom TCP connector mutates `payload` across retries of the same `idempotency_key`.

---

## 3. Nine-Item Final Decision Packet & Matrix (Stage 2)

> **Independence Rule:** Every item A through I below requires its **own** explicit user decision. Approving one item does not implicitly approve another, and approving design items does not authorize Phase 1 implementation.

### Quick-Reference Nine-Item Matrix

| ID | Decision Item | Type | Current Status | Recommended Option | Rev 11 Edit? | Blocks Phase 1? |
|---|---|---|---|---|---|---|
| **A** | Event immutability during game merges (`ON DELETE SET NULL`) | Architectural | **PENDING** | Approve proposed behavior | No | No (Phase 4) |
| **B** | Backup destination architecture (Dev / Portable / Installed) | Impl. Compatibility | **PENDING** | Approve 3-root policy | Paired w/ **E** | **YES** (`paths.py`, `backup.py`) |
| **C** | Credential namespacing, default-only legacy fallback & post-commit cleanup | Impl. Compatibility | **PENDING** | Approve proposed contract | Paired w/ **F** | No (Phase 3 / 7) |
| **D** | Strict `EventIdempotencyConflictError` & atomic 5-caller updates | Impl. Compatibility | **PENDING** | Approve with atomic 5-caller pairing | No | No (Phase 3–5) |
| **E** | Rev 11 Addendum B: portable backup path (`<portable_root>/data/backups/`) | Documentation-Only | **PENDING** | Approve 1-line alignment | **Yes** (Sec. 10.1) | Spec alignment w/ **B** |
| **F** | Rev 11 Addendum C: legacy credential key (`AchievementTracker:<secret_name>`) | Documentation-Only | **PENDING** | Approve 1-line alignment (+ approved Nuance 2 note) | **Yes** (Sec. 3.4) | No (Phase 3 alignment) |
| **G** | Nuance 1: custom `$ACHIEVEMENT_TRACKER_DB` backup destination (`1A` vs `1B`) | Impl. Nuance | **PENDING** | **Option 1A** (deployment root unless explicit `override_dir`) | No | **YES** (`paths.py`) |
| **H** | Nuance 2: env-var & saved credential precedence (`2A` vs `2B`) | Impl. Nuance | **PENDING** | **Option 2B** (`is_default=1`: `namespaced > env > legacy`; `is_default=0`: `namespaced` only) | Reflected in **F** | No (Phase 3) |
| **I** | Nuance 3: duplicate manual achievement with changed title (`3A` vs `3B`) | Impl. Nuance | **PENDING** | **Option 3A** (already-unlocked manual retry returns `(existing, False)`) | No | No (Phase 4) |

---

### Item A — Event Immutability During Game Merges
1. **Exact Proposed Behavior:** Remove `UPDATE achievement_events SET game_id = ?` in `registry.py:merge_games()` so deleting `source_id` triggers SQLite `ON DELETE SET NULL` (`game_id: source_id -> NULL`); replace `ON CONFLICT(game_id, platform)` inside bare `except sqlite3.OperationalError: pass` with identity-scoped `game_platform_playtime` merge logic; match merged achievements strictly by `(game_id, source, ownership_origin, ifnull(account_id, 0), ifnull(device_id, 0), key)`.
2. **Current Implementation Behavior:** Rewrites `achievement_events.game_id` (`source_id -> target_id`), merges playtime with v22 `ON CONFLICT(game_id, platform)` swallowing `OperationalError`, and deduplicates achievements on `(game_id, source, key)` ignoring account/device identity.
3. **Verified Source Files & Line References:** `src/achievement_tracker/registry.py:379` (`UPDATE achievement_events`), `390–404` (`ON CONFLICT(game_id, platform)` + bare `except`), `439` (achievement lookup), `531–556` (`achievement_unlocks` migration); `src/achievement_tracker/events.py:68` & `backup.py:257` (sole direct `achievement_events` readers); `unlocks.py:244–256` (`custom_event`) & `755–765` (UI/Timeline unlock queries).
4. **Data-Integrity & Backward-Compatibility Implications:** Zero row loss; prevents silent v23 playtime loss and cross-account achievement collapse; all unlock-backed history remains 100% linked via `achievement_unlocks.event_id`. *Tradeoff:* Non-unlock raw `custom_event` rows lose their SQL `game_id` link (`NULL`) when `source_id` is deleted unless game metadata was captured in `payload`.
5. **Failure Scenarios & Recovery Behavior:** If SQLite `3.49.1` unexpectedly fires `achievement_events_game_id_guard` before deleting parent `games(id=1)` (Case 6.1), Phase 2 halts at the mandatory hard-stop runtime gate and applies Rev 11 Section 9.2's fail-closed cascade-flag trigger mechanism (never weakening immutability).
6. **Recommended Option:** Approve Item A as proposed.
7. **Technical Justification:** Preserves Rev 11's append-only event architecture untouched while fixing two confirmed v23 data-corruption bugs in `merge_games()`, with zero UI/Timeline regression.
8. **Consequences of Rejecting or Modifying:** Rejecting requires either (a) weakening `achievement_events_game_id_guard` with a merge-bypass exception (compromising immutability) or (b) adding soft-deleted `games.merged_into_game_id` tombstones across the entire app (expanding scope beyond Rev 11).
9. **Explicit Approval Question:** **Do you APPROVE, REJECT, or wish to MODIFY Decision A** (accepting `ON DELETE SET NULL` and the non-unlock `custom_event` attribution tradeoff)?

---

### Item B — Backup Destination Architecture
1. **Exact Proposed Behavior:** Add `migration_backups_dir()` returning strictly by deployment root: **Portable** (`portable.flag`) -> `<portable_root>/data/backups/`; **Development** (`pyproject.toml`, not frozen, no `portable.flag`) -> `<project_root>/backups/`; **Installed** -> `%LOCALAPPDATA%\AchievementTracker\backups\`. Never target executable install directories; abort fail-closed with Rev 11's 4-part error if unwritable.
2. **Current Implementation Behavior:** `paths.py:default_backups_dir()` returns `<portable_root>/data/backups/` in portable mode and `%LOCALAPPDATA%\AchievementTracker\backups\` in both Dev and Installed modes; no `migration_backups_dir()` exists.
3. **Verified Source Files & Line References:** `src/achievement_tracker/paths.py:25–78`, `src/achievement_tracker/portable.py:131–134` (`PORTABLE-README.txt`), `src/achievement_tracker/installer.py:11–15`, `.gitignore:24` (`backups/`).
4. **Data-Integrity & Backward-Compatibility Implications:** Keeps USB portable bundles 100% self-contained inside `data\`; preserves all existing v22 backups untouched; avoids read-only `Program Files` / install directories (`installer.py` replaces install dir on upgrade).
5. **Failure Scenarios & Recovery Behavior:** If the designated backup directory cannot be created, written to, or verified (e.g., read-only volume, disk full, ACL denial), migration aborts before touching the database with a 4-part `MigrationBackupError` (cause, intended path, corrective action, DB unmodified) — zero silent redirection to `%TEMP%`.
6. **Recommended Option:** Approve Item B (paired with Addendum B and Nuance 1 Option 1A).
7. **Technical Justification:** Unifies `paths.py`, `PORTABLE-README.txt`, `.gitignore`, and Windows installed-app permissions under one fail-closed rule.
8. **Consequences of Rejecting or Modifying:** Rejecting `<portable_root>/data/backups/` splits portable user data outside `data\` and violates `PORTABLE-README.txt`; removing Dev `<project_root>/backups/` contradicts Rev 5–11's approved project-folder backup policy.
9. **Explicit Approval Question:** **Do you APPROVE, REJECT, or wish to MODIFY Decision B?**

---

### Item C — Credential Namespacing, Legacy Fallback & Post-Commit Cleanup
1. **Exact Proposed Behavior:** Store v23 secrets at `AchievementTracker:acct:<credential_namespace>:<secret_name>`; permit legacy read fallback to exact live `AchievementTracker:<secret_name>` **strictly for `is_default = 1` migrated accounts** with no namespaced key written yet (forbidding fallback for `is_default = 0`); execute OS credential deletion strictly **after** SQLite `COMMIT` under Rev 11's 3-outcome contract (Outcomes A/B/C + idempotent zero-DB-write Retry).
2. **Current Implementation Behavior:** Stores single-tenant keys at `AchievementTracker:<secret_name>` via Win32 `CredReadW`/`CredWriteW`/`CredDeleteW` (`CredEnumerateW` not implemented); `resolve_secret()` reads global env vars unconditionally before OS store.
3. **Verified Source Files & Line References:** `src/achievement_tracker/credentials.py:19–31` (`TARGET_PREFIX`, `KNOWN_SECRETS`), `109–158` (`WindowsCredentialStore`), `168–183` (`resolve_secret()`).
4. **Data-Integrity & Backward-Compatibility Implications:** Seamless credential continuity for upgrading v22 users; strict isolation preventing Account #2 from authenticating as Account #1; zero secrets in SQLite, exports, Friend Snapshots, `local_device_id.json`, logs, or Git.
5. **Failure Scenarios & Recovery Behavior:** Outcome A (DB fails before `COMMIT`): rollback leaves OS credentials untouched. Outcome B (DB commits + cleanup succeeds): all namespace keys (and unused legacy key if detaching/purging legacy default account) deleted. Outcome C (DB commits + `CredDeleteW` fails): reports `completed_with_pending_credential_cleanup` with `pending_credential_namespace` + `cleanup_error` and exposes idempotent **Retry Credential Cleanup** (OS store only, treating `ERROR_NOT_FOUND=1168` as already cleaned).
6. **Recommended Option:** Approve Item C (paired with Addendum C and Nuance 2 Option 2B).
7. **Technical Justification:** Matches real live Windows Credential Manager keys, prevents multi-account credential leakage, and avoids non-transactional credential destruction on SQLite rollback.
8. **Consequences of Rejecting or Modifying:** Dropping legacy fallback breaks all existing v22 users' API keys on upgrade; allowing secondary-account fallback causes cross-account identity conflicts; deleting before `COMMIT` risks permanent API-key loss on DB rollback.
9. **Explicit Approval Question:** **Do you APPROVE, REJECT, or wish to MODIFY Decision C?**

---

### Item D — Strict `EventIdempotencyConflictError` & Atomic Five-Caller Updates
1. **Exact Proposed Behavior:** Enforce Rev 11 Section 9.2 in `events.py:record_event()`: identical `(game_id, event_type, source, canonical_json(payload))` retry returns `(existing_id, False)`; any mismatch under an existing `idempotency_key` raises `EventIdempotencyConflictError` without modifying the stored row. Update `tests/test_db.py:211–221` to verify both paths, **and atomically update all 5 live caller surfaces alongside (or prior to) enabling strict conflict detection**: (1) `record_rule_matches()` (`rules.py` + `unlocks.py`), (2) `record_imported_achievements()` (`unlocks.py`), (3) `record_manual_achievement()` (`unlocks.py`), (4) Steam local vs. online sync (`steam_local.py` vs. `adapters/steam.py`), (5) RetroAchievements softcore/hardcore sync (`adapters/retroachievements.py`).
2. **Current Implementation Behavior:** `events.py` uses `ON CONFLICT (idempotency_key) DO NOTHING` and silently returns `(existing_id, False)` even when `payload` differs; `test_db.py:211–221` asserts `{"n": 2}` silently deduplicates against `{"n": 1}`; all 5 caller surfaces currently reuse keys with evolving payloads.
3. **Verified Source Files & Line References:** `events.py:48–70`, `tests/test_db.py:211–221`, `rules.py:293–315`, `unlocks.py:334–341, 444–451, 610–619`, `steam_local.py:387`, `adapters/steam.py:1010, 1129`, `adapters/retroachievements.py:118–123`.
4. **Data-Integrity & Backward-Compatibility Implications:** Prevents silent payload/provenance loss on key collisions; zero internal regression once all 5 callers are updated atomically with `events.py`. External plugins/TCP connectors mutating payloads under recycled keys will now receive an explicit conflict error.
5. **Failure Scenarios & Recovery Behavior:** If a true key collision occurs, transaction rolls back cleanly with `EventIdempotencyConflictError`, leaving the original immutable `achievement_events` row intact. If `events.py` were tightened *before* updating the 5 callers, routine `evaluate_database()`, Steam local+online sync, and RA softcore->hardcore sync would crash — prevented by the atomic-update rule.
6. **Recommended Option:** Approve Item D strictly paired with atomic 5-caller updates and Nuance 3 Option 3A.
7. **Technical Justification:** Directly enforces Rev 11 Section 9.2 while eliminating four verified live-code sync/rule crash vectors.
8. **Consequences of Rejecting or Modifying:** Rejecting violates Rev 11 Section 9.2 and masks key collisions; omitting the atomic 5-caller rule breaks routine syncs and rule evaluations.
9. **Explicit Approval Question:** **Do you APPROVE, REJECT, or wish to MODIFY Decision D** (including atomic 5-caller update ordering)?

---

### Item E — Rev 11 Addendum B: Portable Backup Path
1. **Exact Proposed Behavior:** Update `10-schema-v23-proposal-rev11.md` Section 10.1 (lines 1153–1154) portable root path from `<portable_root>/backups/` to `<portable_root>/data/backups/`.
2. **Current Implementation Behavior:** `paths.py:60–73` and `portable.py:131–134` already use `<portable_root>/data/backups/`.
3. **Verified Source Files & Line References:** `10-schema-v23-proposal-rev11.md:1153–1154`; `paths.py:60–73`; `portable.py:131–134`.
4. **Data-Integrity & Backward-Compatibility Implications:** Documentation-only alignment; zero schema or runtime risk.
5. **Failure Scenarios & Recovery Behavior:** N/A (prose correction only).
6. **Recommended Option:** Approve Item E.
7. **Technical Justification:** Eliminates a verified 1-line contradiction between Rev 11 and the live codebase/Decision B.
8. **Consequences of Rejecting or Modifying:** Leaves authoritative Rev 11 contradicting `paths.py`, `PORTABLE-README.txt`, and Decision B.
9. **Explicit Approval Question:** **Do you APPROVE or REJECT Addendum B** (and authorize editing that single line in `10-schema-v23-proposal-rev11.md`)?

---

### Item F — Rev 11 Addendum C: Legacy Credential Key Format
1. **Exact Proposed Behavior:** Update `10-schema-v23-proposal-rev11.md` Section 3 item 4 (line 872) legacy key fallback from `AchievementTracker:<provider>:<secret_name>` to exact live `AchievementTracker:<secret_name>` strictly for `is_default = 1` migrated accounts when no namespaced entry exists (plus reflecting the user's approved Nuance 2 global env-var rule).
2. **Current Implementation Behavior:** Live Windows Credential Manager target names are `AchievementTracker:<secret_name>` (e.g., `AchievementTracker:steam_api_key`).
3. **Verified Source Files & Line References:** `10-schema-v23-proposal-rev11.md:872`; `credentials.py:19–31, 109–114`.
4. **Data-Integrity & Backward-Compatibility Implications:** Documentation-only alignment; prevents broken credential fallback if an implementer followed Rev 11 literally.
5. **Failure Scenarios & Recovery Behavior:** N/A (prose correction only).
6. **Recommended Option:** Approve Item F.
7. **Technical Justification:** Aligns Rev 11 Section 3.4 with verified live `credentials.py` behavior, Decision C, and Nuance 2.
8. **Consequences of Rejecting or Modifying:** Leaves authoritative Rev 11 documenting a nonexistent Windows Credential Manager key format.
9. **Explicit Approval Question:** **Do you APPROVE or REJECT Addendum C** (and authorize editing that single item in `10-schema-v23-proposal-rev11.md`)?

---

### Item G — Nuance 1: Custom `$ACHIEVEMENT_TRACKER_DB` Backup Destination (`Option 1A` vs. `Option 1B`)
1. **Exact Proposed Behavior:**
   - **Option 1A (Recommended):** `migration_backups_dir()` resolves strictly by explicit `override_dir` -> Portable (`<portable_root>/data/backups/`) -> Dev (`<project_root>/backups/`) -> Installed (`%LOCALAPPDATA%\AchievementTracker\backups\`), **even when `$ACHIEVEMENT_TRACKER_DB` points elsewhere**.
   - **Option 1B:** Whenever `$ACHIEVEMENT_TRACKER_DB` is set, derive `<custom_db_dir>/backups/` (requires explicitly specifying whether Portable mode still wins over `$ACHIEVEMENT_TRACKER_DB`).
2. **Current Implementation Behavior:** `paths.py:66–73` overrides only `default_db_path()` via `ACHIEVEMENT_TRACKER_DB`; `default_backups_dir()` ignores `ACHIEVEMENT_TRACKER_DB`.
3. **Verified Source Files & Line References:** `src/achievement_tracker/paths.py:60–73`; `.gitignore:24`.
4. **Data-Integrity & Backward-Compatibility Implications:** Option 1A guarantees deterministic paths in all 3 modes, keeps Portable USB isolation airtight, and matches `.gitignore` (`backups/`). Option 1B risks writing backups outside `data\` if a user combines Portable mode with `$ACHIEVEMENT_TRACKER_DB`, or failing on a custom DB sitting in a restricted directory.
5. **Failure Scenarios & Recovery Behavior:** Under both options, if the resolved backup directory is unwritable, migration fails closed with the 4-part `MigrationBackupError` without touching the DB.
6. **Recommended Option:** **Option 1A.**
7. **Technical Justification:** Strictly deterministic across Dev, Portable, and Installed modes; matches existing `default_backups_dir()` independence from `$ACHIEVEMENT_TRACKER_DB`; honors explicit `override_dir` when a caller intentionally wants a custom backup directory.
8. **Consequences of Rejecting or Modifying:** Choosing Option 1B requires an extra precedence rule (`portable.flag` vs. `$ACHIEVEMENT_TRACKER_DB`) and diverges from Dev `<project_root>/backups/` when testing custom DB paths locally.
9. **Explicit Approval Question:** **For Nuance 1, do you choose Option 1A (Recommended) or Option 1B?**

---

### Item H — Nuance 2: Environment-Variable & Saved Credential Precedence (`Option 2A` vs. `Option 2B`)
1. **Exact Proposed Behavior:**
   - **Both options:** Secondary / newly added accounts (`is_default == 0`) read **exclusively** `AchievementTracker:acct:<credential_namespace>:<secret_name>` (NEVER global single-tenant env vars, NEVER legacy `AchievementTracker:<secret_name>`).
   - **Option 2B (Updated Recommendation):** For `is_default == 1`, precedence is **`namespaced OS credential` > `global env var` > `legacy OS credential`**.
   - **Option 2A:** For `is_default == 1`, precedence is **`global env var` > `namespaced OS credential` > `legacy OS credential`**.
2. **Current Implementation Behavior:** `credentials.py:168–183` (`resolve_secret()`) checks global env var first, then `WindowsCredentialStore.get(name)` unconditionally (single-tenant).
3. **Verified Source Files & Line References:** `src/achievement_tracker/credentials.py:6–9, 19–31, 168–183`.
4. **Data-Integrity & Backward-Compatibility Implications:**
   - **Option 2B** guarantees that once a user explicitly saves a namespaced API key for their default account in the UI/CLI, a forgotten/stale Windows environment variable (`STEAM_API_KEY`, `PSN_NPSSO`) **cannot silently override it**, while freshly migrated v22 default accounts with no namespaced key yet still seamlessly inherit their global env var (and then legacy OS key).
   - **Option 2A** preserves CLI/CI env-var override semantics for `is_default = 1`, **but** allows a stale global env var to silently override an explicitly saved namespaced credential.
5. **Failure Scenarios & Recovery Behavior:** Under Option 2A, a stale env var holding an expired or different account's key causes mysterious sync failures or `AccountIdentityConflictError` even after the user updates their key in Settings! Under Option 2B, updating the key in Settings immediately takes effect; CLI/CI overrides work cleanly when no namespaced key is saved (or via explicit CLI flag/per-account env var).
6. **Recommended Option:** **Option 2B** *(refined from Document 17 after Stage 3 consistency audit)*.
7. **Technical Justification:** Eliminates both cross-account credential leakage AND unexpected silent overrides of explicitly saved namespaced credentials.
8. **Consequences of Rejecting or Modifying:** Choosing Option 2A preserves legacy env-var-first override for `is_default = 1` at the cost of allowing stale global env vars to shadow explicitly saved UI credentials (requiring a UI warning banner whenever a global env var overrides a saved key).
9. **Explicit Approval Question:** **For Nuance 2, do you choose Option 2B (Recommended — namespaced wins over global env var for `is_default = 1`) or Option 2A (global env var wins over namespaced for `is_default = 1`)?**

---

### Item I — Nuance 3: Duplicate Manual Achievement Behavior When Title Changes (`Option 3A` vs. `Option 3B`)
1. **Exact Proposed Behavior:**
   - **Option 3A (Recommended):** `record_manual_achievement()` checks whether `achievement_unlocks` already has a row for that manual achievement *before* calling `record_event()`. If already unlocked, return `(existing_record, False)` without modifying the original immutable `achievement_events` row (even if `clean_title` changed). If not yet unlocked and a conflicting event already occupies the key, `EventIdempotencyConflictError` still fires.
   - **Option 3B:** Always call `record_event()` so retrying an already-unlocked manual `(scope_tag, clean_key)` with a different `clean_title` raises `EventIdempotencyConflictError`.
2. **Current Implementation Behavior:** `unlocks.py:334–369` calls `record_event(idempotency_key=f"manual:{scope_tag}:{clean_key}", payload={"key": clean_key, "title": clean_title})` unconditionally and returns `(existing_record, False)` on duplicate.
3. **Verified Source Files & Line References:** `src/achievement_tracker/unlocks.py:303–369` (`record_manual_achievement()`).
4. **Data-Integrity & Backward-Compatibility Implications:** Option 3A preserves the documented idempotent `(record, created)` return contract of `record_manual_achievement()` while keeping raw `achievement_events` immutable. Option 3B breaks callers expecting idempotent `(existing, False)` when a user resubmits the same manual key with edited capitalization/wording.
5. **Failure Scenarios & Recovery Behavior:** Under Option 3A, duplicate UI/CLI submits return `(existing_record, False)` safely; genuine event-table key conflicts on un-unlocked rows still fail closed with `EventIdempotencyConflictError`.
6. **Recommended Option:** **Option 3A.**
7. **Technical Justification:** Consistent with how `record_rule_matches()` and `record_imported_achievements()` skip redundant event inserts for already-unlocked achievements, preserving both event immutability and caller idempotency.
8. **Consequences of Rejecting or Modifying:** Choosing Option 3B makes duplicate manual submissions fail with an exception whenever the user tweaks the title string.
9. **Explicit Approval Question:** **For Nuance 3, do you choose Option 3A (Recommended) or Option 3B?**

---

## 4. Cross-Decision Consistency Review (Stage 3)

| Consistency Check | Verdict | Technical Findings & Hidden Dependencies |
|---|---|---|
| **1. Decision A — Immutable provenance & unlock continuity** | **CONSISTENT** *(with runtime gate)* | Removing `registry.py:379` preserves immutable `achievement_events` rows while `registry.py:531–556` keeps `achievement_unlocks.event_id` intact on `target_id`. All UI/Timeline views query `achievement_unlocks` (`unlocks.py:755–765`). **Hidden dependency:** SQLite `3.49.1` Case 6.1 trigger ordering remains an unverified runtime dependency gated in Phase 2. |
| **2. Decision B + Nuance 1 — Deterministic backup paths across Dev, Portable, Installed** | **CONSISTENT under Option 1A** *(conflict risk under Option 1B)* | Under **Option 1A**, priority is strictly `override_dir` -> `Portable (<portable_root>/data/backups/)` -> `Dev (<project_root>/backups/)` -> `Installed (%LOCALAPPDATA%\AchievementTracker\backups\)`, which is 100% deterministic and never leaks portable data outside `data\`. Under **Option 1B**, combining Portable mode with `$ACHIEVEMENT_TRACKER_DB` would require an extra tie-breaker rule to prevent breaking USB isolation. |
| **3. Decision C + Nuance 2 — Zero cross-account leakage & no unexpected override of namespaced credentials** | **CONFLICT FOUND under Option 2A; CONSISTENT under Option 2B** | Both options block cross-account leakage (`is_default == 0` reads ONLY `AchievementTracker:acct:<ns>:<secret_name>`). However, **Option 2A** (`env > namespaced`) allows a stale global env var to **unexpectedly override an explicitly saved namespaced credential** on `is_default == 1`. **Option 2B** (`namespaced > env > legacy` for `is_default == 1`) resolves this conflict cleanly. |
| **4. Decision D + Nuance 3 — Documented manual-unlock idempotency contract** | **CONSISTENT under Option 3A** *(breaks contract under Option 3B)* | `unlocks.py:303–310` documents `record_manual_achievement()` as returning `(unlock_record, created)` idempotently. **Option 3A** preserves that contract while leaving `achievement_events` immutable and enforcing `EventIdempotencyConflictError` on genuine event collisions. |
| **5. Decision D — Atomic five-caller update without intermediate broken window** | **HIDDEN PHASE-ORDERING CONFLICT CAUGHT IN PLAN `11`** | Plan `11` placed `events.py` strict conflict enforcement in **Phase 3** and caller updates in **Phases 4–5**. Because `rules.py`, `unlocks.py`, `steam_local.py`, and `retroachievements.py` currently reuse keys with evolving payloads, tightening `events.py` in Phase 3 *before* updating the 5 callers would break routine rule evaluations and syncs between phases. **Required fix:** Update all 5 callers **strictly before or in the exact same atomic commit/phase** as enabling `EventIdempotencyConflictError` in `events.py`. |
| **6. Addenda B & C — Exact alignment with final approved behavior** | **CONSISTENT** *(minor Nuance 2 wording sync needed for Addendum C)* | Addendum B matches Decision B verbatim (`<portable_root>/data/backups/`). Addendum C matches Decision C (`AchievementTracker:<secret_name>` for `is_default = 1` only) and should include one clause reflecting whichever Nuance 2 option (`2B` or `2A`) the user approves so Rev 11 Section 3.4 matches the implemented precedence verbatim. |

---

## 5. Phase 1 Readiness Matrix (Stage 4 — NOT Implemented)

> **Explicit Separation:**
> - **Technically Ready (0 Design Blockers; awaiting Phase 1 authorization only):** `timeutil.py`, `sql_splitter.py`, `migration_lock.py`
> - **Blocked by Pending User Decisions (Decision B + Nuance 1, plus Phase 1 authorization):** `paths.py`, `backup.py`

| Phase 1 File | Readiness Status | Confirmed Prerequisites | Remaining Ambiguities | Required Tests (`tmp_path` / `:memory:` Only) | Windows-Specific Risks | Expected Compatibility Impact | Can Be Implemented Independently? |
|---|---|---|---|---|---|---|---|
| **`1. timeutil.py`** *(additive)* | **TECHNICALLY READY** *(awaiting Phase 1 auth)* | Existing `timeutil.py` (`43` lines) verified; zero upstream deps. | **None.** | `tests/test_timeutil_v23.py`: leap/non-leap Feb 29 (`2024`, `2000`, `2026`, `1900`, `2100`), Feb 30, Apr 31, month `00`/`13`, day `00`/`32`, `HH=24`, `mm/ss=60`, year `0000`, naive/non-UTC rejection, offset-to-UTC-ms truncation. | None. | **Zero** breaking impact; existing 5 symbols untouched. | **Yes** — 100% independent. |
| **`2. sql_splitter.py`** *(new)* | **TECHNICALLY READY** *(awaiting Phase 1 auth)* | Rev 11 Section 10.2 spec finalized; stdlib `sqlite3` only. | **None.** | `tests/test_sql_splitter.py`: 4 SQLite quote forms (`'`, `"`, `` ` ``, `[...]`), `--`/`/* */` comments between `CREATE`/`TEMP`/`TRIGGER`/`WHEN`/`BEGIN`/`CASE`, nested `CASE ... END` in Rev 10/11 Gregorian triggers, multi-statement lines, fail-closed unterminated constructs & unmatched `END`, `sqlite3.complete_statement()`. | CRLF (`\r\n`) vs. LF (`\n`) handling in `--` comments and whitespace. | **Zero** impact on v22 (`db.py` stays untouched in Phase 1). | **Yes** — 100% independent. |
| **`3. migration_lock.py`** *(new)* | **TECHNICALLY READY** *(awaiting Phase 1 auth)* | Win32 `ctypes` + POSIX `fcntl` stdlib design verified. | **None.** | `tests/test_migration_lock.py`: multi-process exclusive contention timeout, normal release, **abrupt `proc.kill()` crash-release** immediate re-acquisition, unwritable directory error. | Must use Win32 `CreateFileW` share-mode `0` (exclusive handle) so OS kernel auto-releases on crash and Defender/other processes cannot share-open; proper `CloseHandle` cleanup. | **Zero** impact on v22. | **Yes** — 100% independent. |
| **`4. paths.py`** *(additive)* | **BLOCKED BY DECISION B + NUANCE 1** | Existing `paths.py` (`78` lines), `portable.py`, `installer.py`, `.gitignore` verified. | Exact behavior of `migration_backups_dir()` when `$ACHIEVEMENT_TRACKER_DB` is set (**Nuance 1: Option 1A vs. 1B**). | `tests/test_paths_v23.py`: Dev, Portable (`data/backups`), Installed (`%LOCALAPPDATA%\AchievementTracker\backups`), `override_dir`, custom `$ACHIEVEMENT_TRACKER_DB`, host-local `local_device_id.json` even in Portable mode, never install dir. | Spaces in Windows paths (`D:\New folder\...`); `%LOCALAPPDATA%` fallback. | **Zero** breaking impact; all 7 existing `paths.py` functions stay unchanged. | **Yes** (stdlib only), once **Decision B + Nuance 1** are approved. |
| **`5. backup.py`** *(additive)* | **BLOCKED BY DECISION B + NUANCE 1 & FILES 1, 3, 4** | Existing `backup.py` (`305` lines) & R1–R11 matrix verified. | Inherits **Decision B + Nuance 1** via `paths.py` default destination wiring. | `tests/test_migration_backup.py` (isolated `mode=ro&immutable=1` verify, read-only dir 4-part error, `_atomic_move_no_replace()` collisions, concurrent same-ms backups) + `tests/test_migration_recovery.py` (**all 11 R1–R11 failure-injection cases** incl. partial `-wal`-deleted/`-shm`-failed restart, `auto_migrate=False`, `user_version == 22`, sentinel blocking auto-remigration until acknowledged). | `CreateFileW` share-mode `0` pre-destructive handle check (`ERROR_SHARING_VIOLATION=32` / `ERROR_ACCESS_DENIED=5`), `MoveFileExW` no-replace vs. `MOVEFILE_REPLACE_EXISTING \| MOVEFILE_WRITE_THROUGH`, explicit handle close before `unlink`/move, URI escaping for paths with spaces. | **Zero** breaking impact; existing `backup_database()`, `restore_database()`, `export_snapshot()` remain untouched; `db.py` stays at v22 (`PRAGMA user_version = 22`); **349/349 existing tests** preserved. | **No** — depends on `timeutil.py`, `migration_lock.py`, and `paths.py`. |

---

## 6. Application Repository Publication Status (Stage 5 — Independently Verified Read-Only)

Local checkout access (`D:\New folder\Miscellaneous\Projects\Achievement-tracker`) **is available** and was independently re-verified read-only against live `origin` (`https://github.com/Dolphiny-1412/Achievement-tracker`):

| Publication Preflight Check | Verified Current Status |
|---|---|
| **Local Branch & `HEAD`** | `main` at `74a04a5ba1080f0f16156608f4105fe61e67e1cf` (unchanged) |
| **Remote `origin/main` (`git ls-remote origin`)** | `e8ba636cf29cc68b1e9d541681ee03831992b56b` (**remote has NOT changed since previous preflight**) |
| **Ahead / Behind & Ancestry** | **`149` ahead, `0` behind** (`merge-base == e8ba636c`; strictly linear, zero merges, zero divergence) |
| **8 Untracked Schema Drafts** | Still **untracked** (`docs/architecture/04-schema-v23-proposal-rev5.md` .. `11-schema-v23-implementation-plan.md`); tracked working tree completely clean (`0` staged, `0` unstaged) |
| **Sensitive Files / Credentials Exposure** | **0** new commits since prior scan; verified **0** `.db`/`.exe`/`.env`/secret literals/local Windows user paths across all 149 unpushed commits; `NEW_UNPUBLISHED_IDENTITIES = []` (same author email already public on remote `e8ba636c`) |
| **Release Workflow Triggers** | `.github/workflows/release-portable.yml` triggers **ONLY** on `push.tags: ["v*"]` and `workflow_dispatch`; local repo has `0` tags -> plain `git push origin main` will **NOT** trigger CI or create a Release |
| **Proposed Publication Method** | Remains a clean **fast-forward** (`git push origin main`, zero `--force`, zero `--tags`) |
| **External Git Bundle Backup Required?** | **YES — still required** (`git bundle create ... --all` + `git bundle verify` outside the repo) prior to any authorized push |
| **Live SQLite Database (`?mode=ro&immutable=1`)** | `%LOCALAPPDATA%\AchievementTracker\tracker.db` — `SIZE = 11,145,216` bytes, **`PRAGMA user_version = 22`** (untouched) |

---

## 7. Outstanding Risks

1. **Unverified SQLite `3.49.1` Runtime Trigger Ordering (Critical — Deferred to Phase 2 Gate):** Case 6.1 (`DELETE FROM games WHERE id = 1` under `achievement_events_game_id_guard`) cannot be proven statically; Phase 2 must run the independent-fixture runtime gate and halt/apply Rev 11's fallback if aborted.
2. **Phase 3 vs. Phases 4–5 Idempotency Ordering (High — Mitigated by Stage 3 Rule):** Enabling `EventIdempotencyConflictError` before updating the 5 live caller surfaces would break routine syncs and rule evaluations; mitigated by enforcing atomic caller updates.
3. **Stale Global Env Var Shadowing Saved Keys (Medium — Mitigated by Option 2B):** Choosing Option 2A instead of Option 2B risks silent shadowing of explicitly saved UI credentials on `is_default = 1`.
4. **Custom Secret Names Outside `KNOWN_SECRETS` (Low):** `WindowsCredentialStore` lacks `CredEnumerateW`; cleanup currently relies on enumerating `KNOWN_SECRETS` (7 keys).
5. **External Third-Party Plugins / TCP Connectors (Low):** Unknown if any user-written plugin reuses `idempotency_key` with varying payloads.
6. **Stale Local Untracked Drafts in `Achievement-tracker/docs/architecture/` (Low):** Local `11-schema-v23-implementation-plan.md` is stale (`119,162 B` vs. `155,891 B`); must never be staged or mistaken for authoritative.

---

## 8. Exact Approvals Still Required

### Group 1 — Nine Independent Design & Nuance Approvals (All Pending)
1. [ ] **Item A (Decision A):** Event immutability during game merges (`ON DELETE SET NULL` + playtime/identity merge fixes) — **Approve / Reject / Modify**
2. [ ] **Item B (Decision B):** Three-root backup destination policy (Dev / Portable / Installed) — **Approve / Reject / Modify**
3. [ ] **Item C (Decision C):** Credential namespacing, default-only legacy fallback & post-commit 3-outcome cleanup — **Approve / Reject / Modify**
4. [ ] **Item D (Decision D):** Strict `EventIdempotencyConflictError` + atomic 5-caller updates — **Approve / Reject / Modify**
5. [ ] **Item E (Addendum B):** Rev 11 Section 10.1 portable path alignment (`<portable_root>/data/backups/`) — **Approve / Reject**
6. [ ] **Item F (Addendum C):** Rev 11 Section 3.4 legacy credential key alignment (`AchievementTracker:<secret_name>` + approved Nuance 2 rule) — **Approve / Reject**
7. [ ] **Item G (Nuance 1):** Custom `$ACHIEVEMENT_TRACKER_DB` backup destination — **Option 1A (Recommended)** or **Option 1B**
8. [ ] **Item H (Nuance 2):** Global env-var & saved credential precedence — **Option 2B (Recommended)** or **Option 2A**
9. [ ] **Item I (Nuance 3):** Duplicate manual achievement with changed title — **Option 3A (Recommended)** or **Option 3B**

### Group 2 — Three Separate Operational Authorizations (Independent of Group 1)
10. [ ] **Rev 11 Wording Update Authorization:** Authorize editing `10-schema-v23-proposal-rev11.md` to apply approved Addenda B & C? *(Yes / No)*
11. [ ] **Application Publication Authorization:** Authorize creating an external `.bundle` backup and running fast-forward `git push origin main` on `Dolphiny-1412/Achievement-tracker` (Option B), Option D, or **Defer**?
12. [ ] **Separate Phase 1 Implementation Authorization:** Explicitly state **`Authorize Phase 1`** (5 pure foundation files `timeutil.py`, `sql_splitter.py`, `migration_lock.py`, `paths.py`, `backup.py` + Phase 1 tests only; zero `023` migration; live DB stays at `v22`).

---

## 9. Recommended Next Stage

1. **User signs off** on Items A–I (Group 1) and states separate choices for Group 2 items 10–12.
2. **If Item 10 is authorized:** Apply the approved 1-line Addenda B & C to `10-schema-v23-proposal-rev11.md` and record the atomic 5-caller ordering note in `11-schema-v23-implementation-plan.md` (in `achievement-tracker-schema-proposals`).
3. **If Item 11 is authorized:** Create & verify the external `Achievement-tracker` `.bundle` backup and execute fast-forward `git push origin main` (leaving the 8 untracked drafts untouched).
4. **If Item 12 is authorized:** Execute **Phase 1 only** (implementing the 5 pure foundation utility files + all Phase 1 unit/integration/R1–R11 tests on disposable fixtures, preserving all 349 baseline tests and leaving the live DB untouched at `PRAGMA user_version = 22`), then **stop for Phase 1 review** before Phase 2 ever creates `023_accounts_and_devices.sql`.
