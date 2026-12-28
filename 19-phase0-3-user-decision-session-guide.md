# Achievement Tracker — Phase 0.3: User Decision Session Guide

> **How to Use This Guide:** This is a plain-English, self-contained decision walkthrough reconciled directly against Documents `10`–`18` (`main` at `0ac64a4d1c08966008a80ac9633abd6f91ae4cfd`) and the live local `Achievement-tracker` codebase (`74a04a5ba1080f0f16156608f4105fe61e67e1cf`).
>
> - **Recommendations are NOT approvals.** All **9 design decisions (A–I)** and all **3 operational authorizations (OP-1 to OP-3)** remain **PENDING EXPLICIT USER APPROVAL**.
> - **Nothing has been modified or started:** Documents `10`–`18`, application source code, tests, migrations, Git remotes, and the live v22 SQLite database (`PRAGMA user_version = 22`, `11,145,216` bytes) are completely untouched.

---

## 1. Executive Summary

Before any Schema v23 code is written, twelve clear choices need your sign-off:
- **9 Design & Nuance Decisions (A–I):**
  - **2 decisions unblock Phase 1 (`B`, `G`)** (plus **1-line spec alignment `E`**).
  - **6 decisions finalize later phases (`A`, `C`, `D`, `F`, `H`, `I`)** so Phase 2–7 never hit hidden contradictions.
- **3 Independent Operational Authorizations (`OP-1`, `OP-2`, `OP-3`):**
  - Whether to apply approved 1-line wording alignments to Rev 11 (`OP-1`).
  - Whether to publish your 149 local commits to public `Dolphiny-1412/Achievement-tracker` (`OP-2`).
  - Whether to authorize coding **Phase 1 only** — 5 pure foundation utility files + tests, zero schema migration, live DB untouched at `v22` (`OP-3`).

At the end of this guide (Section 7), there is a **12-line Copy-Paste Decision Ballot** you can fill out to approve, modify, or reject each item independently in one message.

---

## 2. Recommended Decision Order

Deciding in this order resolves dependencies cleanly from Phase 1 outward:

1. **Backup Policy Group (Unblocks Phase 1):** `B` (3-root backup paths) -> `G` (custom `$ACHIEVEMENT_TRACKER_DB` rule) -> `E` (Rev 11 Section 10.1 wording alignment)
2. **Credential & Account Isolation Group (Unblocks Phase 3 & 7):** `C` (namespaced keys, default-only fallback, post-commit cleanup) -> `H` (env-var vs. saved-key precedence) -> `F` (Rev 11 Section 3.4 wording alignment)
3. **Event Immutability & Idempotency Group (Unblocks Phase 3–5):** `D` (strict `EventIdempotencyConflictError` + atomic 5-caller updates) -> `I` (duplicate manual achievement with changed title) -> `A` (game merge `ON DELETE SET NULL` + playtime/identity fixes)
4. **Separate Operational Authorizations:** `OP-1` (Rev 11 doc edit) -> `OP-2` (App repo publication) -> `OP-3` (Authorize Phase 1)

---

## 3. Dependency Map

```text
PHASE 1 (Pure Foundation — Zero DB Schema Change)
  ├── timeutil.py        (no design blockers — ready on OP-3)
  ├── sql_splitter.py    (no design blockers — ready on OP-3)
  ├── migration_lock.py  (no design blockers — ready on OP-3)
  ├── paths.py           <-- depends on [B] + [G] (+ [E] for Rev 11 spec alignment)
  └── backup.py          <-- depends on timeutil.py + migration_lock.py + paths.py ([B] + [G])

PHASE 2 (023 DDL + Mandatory SQLite 3.49.1 Runtime Gate)
  └── 023_accounts_and_devices.sql & db.py <-- depends on Phase 1 + runtime proof of [A] Case 6.1

PHASE 3–5 (Accounts, Credentials, Idempotency, Writers & Adapters)
  ├── credentials.py     <-- depends on [C] + [H] (+ [F] for Rev 11 spec alignment)
  ├── events.py + 5 callers <-- depends on [D] + [I] (MUST update atomically together!)
  └── registry.py merge  <-- depends on [A] + Phase 2 Case 6.1 runtime gate

OPERATIONAL AUTHORIZATIONS (Strictly Independent)
  ├── OP-1: Edit 10-schema-v23-proposal-rev11.md <-- requires approved [E] and/or [F]
  ├── OP-2: Publish Achievement-tracker (74a04a5) <-- independent of Schema v23 decisions
  └── OP-3: Start Phase 1 coding <-- requires [B] + [G] (and optionally [E])
```

---

## 4. The Nine Pending Design Decisions (A–I)

> **Reminder:** Every recommendation below is technical advice only — **NOT** user approval.

---

### Decision A — Event Immutability During Game Merges
*Plain-English question: When you merge duplicate Game 1 into Game 2 and delete Game 1, should raw historical event rows stay strictly immutable (`game_id -> NULL` via SQLite `ON DELETE SET NULL`), or should we weaken immutability / keep deleted games as tombstones?*

- **Current Implementation:** `src/achievement_tracker/registry.py:379` runs `UPDATE achievement_events SET game_id = target_id WHERE game_id = source_id`, lines `390–404` merge `game_platform_playtime` using `ON CONFLICT(game_id, platform)` inside a bare `except sqlite3.OperationalError: pass`, and line `439` deduplicates `achievements` on `(game_id, source, key)` without account/device identity.
- **Available Options:**
  - **Option A1 (Proposed / Recommended):** Remove line `379` so deleting `source_id` lets SQLite `ON DELETE SET NULL` transition `achievement_events.game_id` to `NULL`; simultaneously fix lines `390–404` (identity-scoped playtime merge, no swallowed `OperationalError`) and line `439` (full identity-scoped achievement matching).
  - **Option A2:** Add a merge-only bypass exception to Rev 11's `achievement_events_game_id_guard` trigger to allow `A -> B` reassignment during merges.
  - **Option A3:** Soft-delete merged games using a new `games.merged_into_game_id` tombstone column instead of `DELETE FROM games`.
- **Recommended Option & Rationale:** **Option A1.** Keeps Rev 11's append-only event model 100% intact, fixes two real v23 data-loss/collision bugs in `merge_games()`, and verified live code (`events.py:68`, `backup.py:257`, `unlocks.py:755–765`) shows zero UI or Timeline queries filter `achievement_events WHERE game_id = ?`.
- **Advantages & Disadvantages:**
  - *Pros:* Zero Rev 11 changes; zero UI/Timeline visibility loss (every unlock keeps its `achievement_unlocks.event_id` link); prevents silent v23 playtime loss and cross-account achievement merging.
  - *Cons:* Rare **non-unlock** raw `custom_event` rows (`unlocks.py:244–256`) that have no `achievement_unlocks` row lose their SQL `game_id` link (`NULL`) once `source_id` is deleted, unless the game name/ID was stored inside their JSON `payload`.
- **Data Integrity & Compatibility Risks:** Zero rows deleted from `achievement_events`. Relies on the **unverified runtime assumption** that SQLite `3.49.1` deletes the parent `games` row before evaluating `achievement_events_game_id_guard` during `ON DELETE SET NULL` (Case 6.1) — enforced by Phase 2's mandatory hard-stop runtime test and Rev 11 Section 9.2 fail-closed cascade-flag fallback.
- **Dependencies:** Phase 2 mandatory SQLite `3.49.1` runtime gate (`test_achievement_events_immutability_sqlite_3491`); implemented in Phase 4 (`registry.py`).
- **Exact Approval Question:** **Do you APPROVE Option A1 (Recommended), prefer Option A2/A3, or REJECT Decision A?**

---

### Decision B — Backup Destination Policy
*Plain-English question: Where should pre-migration safety backups live in Development, Portable USB, and Installed Windows modes?*

- **Current Implementation:** `paths.py:60–73` returns `<portable_root>/data/backups/` when `portable.flag` exists, and `%LOCALAPPDATA%\AchievementTracker\backups\` otherwise. `portable.py:131–134` (`PORTABLE-README.txt`) promises all portable data stays inside `data\`. `installer.py:11–15` installs executables to `%LOCALAPPDATA%\Programs\AchievementTracker` (replaced on upgrade). `.gitignore:24` excludes `backups/`.
- **Available Options:**
  - **Option B1 (Proposed / Recommended):** Resolve `migration_backups_dir()` strictly by deployment root:
    - **Portable** (`portable.flag` present): `<portable_root>/data/backups/`
    - **Development** (`pyproject.toml` present, not frozen, no `portable.flag`): `<project_root>/backups/`
    - **Installed** (packaged app, no `portable.flag`): `%LOCALAPPDATA%\AchievementTracker\backups\`
    - Never write to the executable install directory; abort fail-closed with 4-part error if unwritable.
  - **Option B2:** Use `<portable_root>/backups/` (outside `data\`) in Portable mode to match Rev 11 Section 10.1's unedited text.
- **Recommended Option & Rationale:** **Option B1.** Preserves Portable USB self-containment inside `data\`, keeps Dev backups inside `.gitignore`'d `<project_root>/backups/`, protects read-only Windows install directories, and preserves all existing v22 backups untouched.
- **Advantages & Disadvantages:**
  - *Pros:* Consistent with `paths.py`, `PORTABLE-README.txt`, `installer.py`, and `.gitignore`; fail-closed without silent `%TEMP%` fallback.
  - *Cons:* Requires 1-line Rev 11 wording alignment (Decision **E** / Addendum B); in Dev checkouts without `portable.flag`, normal UI backups (`default_backups_dir()`) go to `%LOCALAPPDATA%` while migration backups go to `<project_root>/backups/`.
- **Data Integrity & Compatibility Risks:** Fail-closed guarantees migration never runs without a verified standalone backup; zero breaking changes to existing backups.
- **Dependencies:** Paired with Decision **G** (Nuance 1) and Decision **E** (Addendum B). **Directly gates Phase 1 (`paths.py`, `backup.py`).**
- **Exact Approval Question:** **Do you APPROVE Option B1 (Recommended), prefer Option B2, or REJECT Decision B?**

---

### Decision C — Credential Namespacing, Legacy Fallback & Post-Commit Cleanup
*Plain-English question: How should v23 store per-account API keys in Windows Credential Manager, keep existing single-account v22 keys working on upgrade, isolate secondary accounts, and clean up credentials when an account is detached/purged?*

- **Current Implementation:** `credentials.py:19–31, 109–183` stores keys under `AchievementTracker:<secret_name>` (7 `KNOWN_SECRETS`: `steam_api_key`, `ra_api_key`, `psn_npsso`, `valorant_api_key`, `hoyolab_ltuid`, `hoyolab_ltoken`, `xbox_api_key`) via Win32 `CredReadW`/`CredWriteW`/`CredDeleteW` (`CredEnumerateW` not implemented).
- **Available Options:**
  - **Option C1 (Proposed / Recommended):** Store v23 credentials at `AchievementTracker:acct:<credential_namespace>:<secret_name>`; allow fallback read to exact live `AchievementTracker:<secret_name>` **strictly for `is_default = 1` migrated accounts** with no namespaced key yet (forbidding fallback for `is_default = 0`); delete OS credentials strictly **after** SQLite `COMMIT` under Rev 11's 3-outcome contract (Outcome A rollback leaves creds intact; Outcome B commits + cleans; Outcome C commits + reports `completed_with_pending_credential_cleanup` with idempotent zero-DB-write Retry).
  - **Option C2:** Drop legacy fallback (force all upgrading v22 users to re-enter every API key manually).
- **Recommended Option & Rationale:** **Option C1.** Gives existing users a seamless upgrade, guarantees Account #2 can never silently authenticate with Account #1's keys, and ensures a failed SQLite transaction never destroys valid Windows Credential Manager secrets.
- **Advantages & Disadvantages:**
  - *Pros:* Zero upgrade breakage; airtight multi-account isolation; zero secrets in SQLite/exports/logs/Git; safe against DB rollback.
  - *Cons:* Requires 1-line Rev 11 wording alignment (Decision **F** / Addendum C); in Outcome C (Windows Credential Manager error after DB `COMMIT`), deleted account's key remains in OS store until user clicks Retry.
- **Data Integrity & Compatibility Risks:** None for DB data. Cleanup currently iterates `KNOWN_SECRETS` (7 keys); if custom secret names are ever added later, `CredEnumerateW` would be needed.
- **Dependencies:** Paired with Decision **H** (Nuance 2) and Decision **F** (Addendum C); implemented in Phase 3 (`credentials.py`) and Phase 7 (detach/purge).
- **Exact Approval Question:** **Do you APPROVE Option C1 (Recommended), prefer Option C2, or REJECT Decision C?**

---

### Decision D — Strict Event Idempotency & Atomic Five-Caller Updates
*Plain-English question: Should `record_event()` raise `EventIdempotencyConflictError` if a reused `idempotency_key` carries a different payload/field — paired with atomically updating the 5 live code paths that currently reuse keys with changing payloads?*

- **Current Implementation:** `events.py:48–70` silently ignores payload mismatches on `ON CONFLICT (idempotency_key) DO NOTHING`; `tests/test_db.py:211–221` asserts that `{"n": 2}` silently deduplicates against `{"n": 1}`. Five verified live callers currently reuse keys with evolving payloads:
  1. `record_rule_matches()` (`rules.py:293–315` -> `unlocks.py:610`): `observed_total_seconds` / `qualifying_sessions` grow every session.
  2. `record_imported_achievements()` (`unlocks.py:444–451`): re-emits `record_event()` on every sync for already-unlocked rows without account/device scoping.
  3. Steam local vs. online sync (`steam_local.py:387` vs. `adapters/steam.py:1010, 1129`): both pass `adapter_id="steam"` with differing payloads.
  4. RetroAchievements (`adapters/retroachievements.py:118–123`): mutable `"hardcore"` and `"points"` in `payload`.
  5. `record_manual_achievement()` (`unlocks.py:334–341`): `clean_title` inside `payload`.
- **Available Options:**
  - **Option D1 (Proposed / Recommended):** Enforce Rev 11 Section 9.2 (`EventIdempotencyConflictError` on mismatched `(game_id, event_type, source, canonical_json(payload))`; identical/key-reordered retries return `(existing_id, False)`), update `tests/test_db.py:211–221`, **and require updating all 5 live caller surfaces atomically alongside (or strictly prior to) enabling strict enforcement** (closing Plan 11's Phase 3 vs. Phases 4–5 gap).
  - **Option D2:** Log a warning instead of raising `EventIdempotencyConflictError` (weakens Rev 11 Section 9.2).
- **Recommended Option & Rationale:** **Option D1.** Enforces Rev 11 Section 9.2 strictly without breaking any internal sync, rule evaluation, or existing test.
- **Advantages & Disadvantages:**
  - *Pros:* Catches real key collisions loudly instead of silently corrupting provenance; eliminates 4 verified live-code sync/rule crash traps.
  - *Cons:* Any external third-party plugin or custom TCP connector that mutates payloads under a recycled `idempotency_key` will now fail with `EventIdempotencyConflictError` (intended safety behavior).
- **Data Integrity & Compatibility Risks:** High crash risk *only* if `events.py` were tightened before the 5 callers are updated — completely prevented by the atomic-update constraint.
- **Dependencies:** Paired with Decision **I** (Nuance 3); implemented atomically across Phases 3–5.
- **Exact Approval Question:** **Do you APPROVE Option D1 (Recommended, with atomic 5-caller updates), prefer Option D2, or REJECT Decision D?**

---

### Decision E — Rev 11 Addendum B: Portable Backup Path Correction
*Plain-English question: Should we fix the single typo in `10-schema-v23-proposal-rev11.md` Section 10.1 from `<portable_root>/backups/` to `<portable_root>/data/backups/`?*

- **Current Implementation:** `paths.py:60–73` and `portable.py:131–134` already use `<portable_root>/data/backups/`; `10-schema-v23-proposal-rev11.md:1153–1154` says `<portable_root>/backups/`.
- **Available Options:** **Option E1 (Recommended):** Approve the 1-line wording alignment. **Option E2:** Reject (leave Rev 11 contradicting live code).
- **Recommended Option & Rationale:** **Option E1.** Pure documentation alignment; zero schema or architectural change.
- **Advantages & Disadvantages:** *Pros:* Authoritative spec matches live code and Decision B verbatim. *Cons:* None.
- **Data Integrity & Compatibility Risks:** None.
- **Dependencies:** Follows Decision **B**; actual file edit gated separately by **OP-1**.
- **Exact Approval Question:** **Do you APPROVE or REJECT Addendum B (Decision E)?**

---

### Decision F — Rev 11 Addendum C: Legacy Credential Key Correction
*Plain-English question: Should we fix the legacy key shorthand in `10-schema-v23-proposal-rev11.md` Section 3 item 4 from `AchievementTracker:<provider>:<secret_name>` to the real live format `AchievementTracker:<secret_name>` (plus reflect your approved Nuance 2 env-var rule)?*

- **Current Implementation:** `credentials.py:19–31, 114` stores keys as `AchievementTracker:<secret_name>`; `10-schema-v23-proposal-rev11.md:872` wrote `AchievementTracker:<provider>:<secret_name>`.
- **Available Options:** **Option F1 (Recommended):** Approve the 1-line wording alignment (+ approved Nuance 2 global env-var clause). **Option F2:** Reject (leave Rev 11 referencing a nonexistent key format).
- **Recommended Option & Rationale:** **Option F1.** Pure documentation alignment preventing broken credential fallback.
- **Advantages & Disadvantages:** *Pros:* Authoritative spec matches live `credentials.py` and Decisions C & H verbatim. *Cons:* None.
- **Data Integrity & Compatibility Risks:** None.
- **Dependencies:** Follows Decisions **C** and **H**; actual file edit gated separately by **OP-1**.
- **Exact Approval Question:** **Do you APPROVE or REJECT Addendum C (Decision F)?**

---

### Decision G (Nuance 1) — Custom `$ACHIEVEMENT_TRACKER_DB` Backup Destination
*Plain-English question: When you run from a development checkout with `$ACHIEVEMENT_TRACKER_DB` pointed at a custom database path elsewhere on disk, should migration backups still go to `<project_root>/backups/` (Option 1A) or next to that custom DB file (Option 1B)?*

- **Current Implementation:** `paths.py:66–73` overrides only `default_db_path()` via `ACHIEVEMENT_TRACKER_DB`; `default_backups_dir()` ignores `ACHIEVEMENT_TRACKER_DB`.
- **Available Options:**
  - **Option 1A (Recommended):** Always resolve `migration_backups_dir()` deterministically by explicit `override_dir` -> Portable (`<portable_root>/data/backups/`) -> Dev (`<project_root>/backups/`) -> Installed (`%LOCALAPPDATA%\AchievementTracker\backups\`), even when `$ACHIEVEMENT_TRACKER_DB` is set.
  - **Option 1B:** Whenever `$ACHIEVEMENT_TRACKER_DB` is set, derive `<custom_db_dir>/backups/` instead (requiring a tie-breaker rule if `portable.flag` is also present).
- **Recommended Option & Rationale:** **Option 1A.** 100% deterministic across all 3 modes, keeps Portable USB isolation airtight, matches `.gitignore:24` (`backups/`), and still honors an explicit `override_dir` (`--backup-dir`) when a caller intentionally requests a custom backup location.
- **Advantages & Disadvantages:**
  - *Option 1A Pros:* Zero ambiguity; zero risk of breaking Portable `data\` isolation; matches existing `paths.py` pattern. *Cons:* In Dev mode against an external DB, backups sit in `<project_root>/backups/` rather than beside that external DB file (printed clearly in logs).
  - *Option 1B Pros:* Keeps custom-DB backups adjacent to the custom DB. *Cons:* Risks breaking Portable `data\` isolation or writing into a non-gitignored / read-only custom folder.
- **Data Integrity & Compatibility Risks:** Both options fail closed with the 4-part error if the destination is unwritable.
- **Dependencies:** Refines Decision **B**; **directly gates Phase 1 (`paths.py`, `backup.py`).**
- **Exact Approval Question:** **For Decision G (Nuance 1), do you choose Option 1A (Recommended) or Option 1B?**

---

### Decision H (Nuance 2) — Environment-Variable & Saved Credential Precedence
*Plain-English question: Under both options, secondary accounts (`is_default = 0`) NEVER see global env vars (`STEAM_API_KEY`, `PSN_NPSSO`, etc.). For your primary migrated default account (`is_default = 1`), if you explicitly save a namespaced API key in Settings AND also have a global env var set in Windows, which one should win?*

- **Current Implementation:** `credentials.py:168–183` checks global env vars first unconditionally (single-tenant).
- **Available Options:**
  - **Option 2B (Recommended — Refined in Document 18):** For `is_default = 1`: **`namespaced OS credential` > `global env var` > `legacy OS credential`**. (For `is_default = 0`: `namespaced OS credential` ONLY.)
  - **Option 2A:** For `is_default = 1`: **`global env var` > `namespaced OS credential` > `legacy OS credential`**. (For `is_default = 0`: `namespaced OS credential` ONLY.)
- **Recommended Option & Rationale:** **Option 2B.** Prevents a forgotten/stale Windows environment variable from silently overriding an API key you explicitly saved in Settings, while freshly migrated v22 default accounts (with no namespaced key saved yet) still inherit their env var seamlessly.
- **Advantages & Disadvantages:**
  - *Option 2B Pros:* Zero unexpected shadowing of explicitly saved UI credentials; zero cross-account leakage. *Cons:* CLI/CI scripts cannot override an already-saved default account key solely via a global env var (would pass an explicit CLI flag or clear the saved key).
  - *Option 2A Pros:* Preserves legacy CLI/CI env-var override semantics for `is_default = 1`. *Cons:* A stale Windows env var silently shadows a newly saved UI credential, causing confusing sync failures or `AccountIdentityConflictError`.
- **Data Integrity & Compatibility Risks:** Option 2B is strictly safer against accidental credential shadowing; both options prevent cross-account leakage.
- **Dependencies:** Refines Decision **C** and Decision **F** (Addendum C); implemented in Phase 3 (`credentials.py`).
- **Exact Approval Question:** **For Decision H (Nuance 2), do you choose Option 2B (Recommended — saved namespaced key wins) or Option 2A (global env var wins)?**

---

### Decision I (Nuance 3) — Duplicate Manual Achievement Retries When Title Changes
*Plain-English question: If you already logged a manual achievement under key `boss_1` titled `"Beat Boss"`, and later submit `boss_1` again with a slightly tweaked title `"Beat Boss!"`, should the app quietly return the existing unlock `(existing, False)` (Option 3A) or raise `EventIdempotencyConflictError` (Option 3B)?*

- **Current Implementation:** `unlocks.py:303–369` documents `record_manual_achievement()` as returning `(unlock_record, created)` idempotently and currently returns `(existing_record, False)` on duplicate keys.
- **Available Options:**
  - **Option 3A (Recommended):** Check existing `achievement_unlocks` before calling `record_event()`; if already unlocked, return `(existing_record, False)` without modifying the original immutable event. (Genuine un-unlocked event collisions still raise `EventIdempotencyConflictError`.)
  - **Option 3B:** Call `record_event()` unconditionally so retrying an already-unlocked manual key with a different title raises `EventIdempotencyConflictError`.
- **Recommended Option & Rationale:** **Option 3A.** Preserves `record_manual_achievement()`'s documented idempotent `(record, created)` contract and stays consistent with how `record_rule_matches()` and `record_imported_achievements()` skip redundant event inserts for already-unlocked rows.
- **Advantages & Disadvantages:**
  - *Option 3A Pros:* Smooth UX on accidental duplicate manual submissions; raw `achievement_events` stays 100% immutable. *Cons:* Does not throw an error if a user intentionally tried to reuse an old manual key with a different title (title stays as originally recorded).
  - *Option 3B Pros:* Strictly fails on any title change for a reused manual key. *Cons:* Breaks callers expecting idempotent `(existing, False)` behavior.
- **Data Integrity & Compatibility Risks:** Zero data corruption under Option 3A; original immutable event untouched.
- **Dependencies:** Refines Decision **D**; implemented in Phase 4 (`unlocks.py`) atomically with `events.py`.
- **Exact Approval Question:** **For Decision I (Nuance 3), do you choose Option 3A (Recommended) or Option 3B?**

---

## 5. Three Separate Operational Authorizations (Rechecked Git State)

> **Independence Rule:** Approving Decisions A–I above does **NOT** automatically authorize any of the three operational actions below. Each requires its own explicit sign-off.

### Verified Local & Remote Git States (Rechecked Read-Only Right Now)
- **Schema Documentation Repo (`Dolphiny-1412/achievement-tracker-schema-proposals`):**
  - Local `HEAD` == Remote `origin/main` == `0ac64a4d1c08966008a80ac9633abd6f91ae4cfd` (`10`–`18` clean; `19` created locally uncommitted per restrictions).
- **Application Repo (`Dolphiny-1412/Achievement-tracker`):**
  - Local `HEAD`: `74a04a5ba1080f0f16156608f4105fe61e67e1cf` (`main`)
  - Remote `origin/main` (`git ls-remote origin`): `e8ba636cf29cc68b1e9d541681ee03831992b56b` (unchanged)
  - Ancestry: **`149` commits ahead, `0` behind** (strictly linear fast-forward; zero merges; zero divergence)
  - Tracked tree: clean (`0` staged, `0` unstaged); **8 untracked schema drafts** untouched (`docs/architecture/04..11*.md`, with `11` stale)
  - Hygiene: zero DB/secret/binary/local-path leaks; `NEW_UNPUBLISHED_IDENTITIES = []`; `.github/workflows/release-portable.yml` triggers **only** on `v*` tags or `workflow_dispatch` (0 tags exist -> plain `main` push triggers no workflow/release)
- **Live SQLite Database (`?mode=ro&immutable=1`):** `%LOCALAPPDATA%\AchievementTracker\tracker.db` -> `11,145,216` bytes, **`PRAGMA user_version = 22`** (untouched).

### Operational Authorization Items

| ID | Operational Action | Prerequisites | Options | Exact Authorization Required |
|---|---|---|---|---|
| **OP-1** | **Update `10-schema-v23-proposal-rev11.md` Wording & Addenda** | Approval of **E** (Addendum B) and/or **F** (Addendum C) (+ **H** for exact env-var wording). | **Authorize** (apply approved 1-line edits to Rev 11, plus optional atomic 5-caller note in Plan 11) vs. **Defer** (keep Rev 11 frozen as-is). | Explicit **Authorize OP-1 / Defer OP-1** |
| **OP-2** | **Publish `Dolphiny-1412/Achievement-tracker` Application Repo** | External `git bundle` backup created & verified outside the repo; never stage the 8 untracked drafts. | **Option B (Recommended):** External `.bundle` + fast-forward `git push origin main` (`74a04a5`, zero history rewrite) · **Option D:** External `.bundle` + clean squashed baseline commit · **Defer:** Keep local-only for now. | Explicit **Authorize OP-2 (Option B / Option D) / Defer OP-2** |
| **OP-3** | **Start Phase 1 Foundation Implementation** | Approval of **B** + **G** (and ideally **E** for spec parity). | **Authorize Phase 1** (5 pure foundation utility files + Phase 1 tests ONLY; zero `023` migration; live DB stays `v22`; stop after Phase 1 for review) vs. **Hold**. | Explicit **`Authorize Phase 1` / Hold** |

---

## 6. Phase 1 Foundation Scope Reassessment

### Strict Phase 1 Guardrails (All Preserved)
- **No migration `023_accounts_and_devices.sql`** created or executed.
- **No database schema changes** (`PRAGMA user_version` remains **`22`**).
- **No changes to `db.py`'s active migration runner.**
- **No live database modifications** (100% of tests run strictly on disposable `tmp_path` / `:memory:` fixtures).
- **Preserve the verified `349`-test baseline** (`349 passed` with zero modifications to existing tests).
- **SQLite `3.49.1` trigger-ordering (`achievement_events_game_id_guard` Case 6.1) remains explicitly UNVERIFIED** until Phase 2 executes the mandatory independent-fixture runtime test `test_achievement_events_immutability_sqlite_3491`.

### Per-File Dependency & Risk Summary

| Order | File | Readiness | Dependencies | Key Risks & Mitigations |
|---|---|---|---|---|
| **1** | `src/achievement_tracker/timeutil.py` *(additive)* | **Ready** *(on OP-3)* | Stdlib (`re`, `datetime`) | Leap-year / invalid-date edge cases (`1900-02-29`, `2026-02-30`, year `0000`, naive timestamps) -> covered by `tests/test_timeutil_v23.py`. |
| **2** | `src/achievement_tracker/sql_splitter.py` *(new)* | **Ready** *(on OP-3)* | Stdlib (`sqlite3`) | Nested `CASE ... END` mistaken for trigger `END`, comments between `CREATE`/`TRIGGER`/`BEGIN`, CRLF line endings -> mitigated by independent `case_depth` vs. `trigger_block_depth`, comment-as-whitespace tokenization, `sqlite3.complete_statement()`, and `tests/test_sql_splitter.py`. |
| **3** | `src/achievement_tracker/migration_lock.py` *(new)* | **Ready** *(on OP-3)* | Stdlib (`ctypes`, `os`, `sys`, `time`; `fcntl` POSIX) | Stale lockfile deadlock after crash or Windows handle sharing -> mitigated by Win32 `CreateFileW` share-mode `0` (OS kernel auto-releases on crash) + abrupt subprocess `proc.kill()` test in `tests/test_migration_lock.py`. |
| **4** | `src/achievement_tracker/paths.py` *(additive)* | **Blocked on `B` + `G`** | Stdlib (`os`, `sys`, `pathlib`) | Spaces in Windows paths (`D:\New folder\...`), `%LOCALAPPDATA%` fallback, Portable USB isolation -> covered by `tests/test_paths_v23.py`. |
| **5** | `src/achievement_tracker/backup.py` *(additive)* | **Blocked on `B` + `G` & files 1, 3, 4** | `timeutil.py`, `migration_lock.py`, `paths.py`, stdlib (`sqlite3`, `hashlib`, `json`, `ctypes`) | Windows sharing violations (`ERROR_SHARING_VIOLATION=32`), partial `-wal`/`-shm` deletion, backup overwrite under same-ms collisions, accidental `migrate()` re-entry -> mitigated by non-destructive `conn.backup()` safety copy, `_atomic_move_no_replace()`, `MoveFileExW(..., MOVEFILE_REPLACE_EXISTING \| MOVEFILE_WRITE_THROUGH)`, `restore_migration_backup(..., auto_migrate=False)`, `.migration_recovery_state.json`, and full **R1–R11** failure-injection suite (`tests/test_migration_backup.py`, `tests/test_migration_recovery.py`). |

---

## 7. Quick Copy-Paste User Decision Ballot

You can reply by filling in or editing this short ballot:

```text
DESIGN DECISIONS (A–I):
- Decision A (Game merge ON DELETE SET NULL): [Approve Option A1 / Option A2 / Option A3 / Reject]
- Decision B (3-root backup paths):           [Approve Option B1 / Option B2 / Reject]
- Decision C (Credential namespacing):        [Approve Option C1 / Option C2 / Reject]
- Decision D (Strict event idempotency):      [Approve Option D1 / Option D2 / Reject]
- Decision E (Rev 11 Addendum B):             [Approve / Reject]
- Decision F (Rev 11 Addendum C):             [Approve / Reject]
- Decision G (Nuance 1 custom DB backups):    [Option 1A / Option 1B]
- Decision H (Nuance 2 env-var precedence):   [Option 2B / Option 2A]
- Decision I (Nuance 3 manual title retry):   [Option 3A / Option 3B]

SEPARATE OPERATIONAL AUTHORIZATIONS (OP-1 to OP-3):
- OP-1 (Apply approved Addenda B/C to Rev 11): [Authorize / Defer]
- OP-2 (Publish Achievement-tracker repo):     [Option B (bundle + ff push) / Option D / Defer]
- OP-3 (Phase 1 implementation):               [Authorize Phase 1 / Hold]
```
