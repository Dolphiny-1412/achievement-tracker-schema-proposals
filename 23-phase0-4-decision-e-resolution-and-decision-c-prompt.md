# Achievement Tracker — Phase 0.4: Decision E Resolution & Decision C Prompt

> **Session Status:**
> - **Backup Policy Group (`3 / 3` RESOLVED):** `Decision B: APPROVED (Option B1)` · `Decision G: APPROVED (Option 1A)` · `Decision E (Addendum B): APPROVED` *(actual Rev 11 file edit remains gated on `OP-1`)*.
> - **Credential & Account Isolation Group (`0 / 3`):** `Decision C: PENDING EXPLICIT USER CHOICE` · `Decision H: Queued after C` · `Decision F: Queued after H`.
> - **Documents `10`–`22`, `Achievement-tracker` source/tests/migrations/Git history, and live SQLite DB (`v22`):** Completely untouched.
> - **`OP-1`, `OP-2`, `OP-3` (Phase 1 Implementation):** **NOT AUTHORIZED.**

---

## 1. Decision E Recorded — `APPROVED (Addendum B)` *(Backup Policy Group Complete)*

- **Document Confirmed:** `22-phase0-4-decision-g-resolution-and-decision-e-prompt.md` (commit `a55c497edd8cfec5d7f013400460de6225a2696b`).
- **Recorded User Choice:** **Approve Addendum B** — align Rev 11 Section 10.1's portable backup path from `<portable_root>/backups/` to `<portable_root>/data/backups/`.
- **Classification:** **`APPROVED`** *(explicitly chosen by user)*.
- **Important Gate Note:** Approving Decision E records wording approval **only**; `10-schema-v23-proposal-rev11.md` has **not** been modified and remains gated on separate explicit **OP-1** authorization.

---

## 2. Decision C — Credential Namespacing, Legacy Fallback & Post-Commit Cleanup *(Credential & Account Isolation Group: 1 of 3)*

*(Decisions H and F are queued separately after Decision C is resolved.)*

### 1. Current Behaviour (Verified in `src/achievement_tracker/credentials.py`, lines 19–31 & 109–183)
- Secrets are stored in **Windows Credential Manager** (DPAPI-encrypted per Windows user) using `TARGET_PREFIX = "AchievementTracker:"` and the 7 `KNOWN_SECRETS` keys (`steam_api_key`, `ra_api_key`, `psn_npsso`, `valorant_api_key`, `hoyolab_ltuid`, `hoyolab_ltoken`, `xbox_api_key`).
- Live Windows Credential Manager target names are strictly **`AchievementTracker:<secret_name>`** (for example, `AchievementTracker:steam_api_key` and `AchievementTracker:psn_npsso`) — single-tenant, with no account namespace.
- `WindowsCredentialStore` currently implements `CredReadW`, `CredWriteW`, and `CredDeleteW` (not `CredEnumerateW`).
- Zero secrets are ever stored in SQLite, JSON exports, Friend Snapshots, logs, or Git.

### 2. Available Options (Plain English)
- **Option C1 — Namespaced Keys + Default-Account-Only Legacy Fallback + Post-Commit 3-Outcome Cleanup:**
  - **New per-account format:** Store v23 credentials under **`AchievementTracker:acct:<credential_namespace>:<secret_name>`**, where each `accounts` row has its own unique `credential_namespace`.
  - **Default-account-only legacy fallback:** Allow reading the old v22 key `AchievementTracker:<secret_name>` **strictly and exclusively** when:
    1. The account is the migrated legacy default account (`is_default == 1`), **AND**
    2. No namespaced key exists yet for that account.
    - Secondary or newly added accounts (`is_default == 0`) **never** fall back to legacy keys.
  - **Post-commit 3-outcome cleanup (on Account Detach / Purge):** Never call `CredDeleteW` before SQLite `COMMIT`.
    - **Outcome A (DB fails before `COMMIT`):** SQLite rolls back; OS credentials remain **100% untouched**.
    - **Outcome B (DB commits + cleanup succeeds):** Delete all `AchievementTracker:acct:<ns>:*` entries (and delete legacy `AchievementTracker:<secret_name>` *only* when detaching/purging that legacy default account and confirming no other account relies on it).
    - **Outcome C (DB commits + `CredDeleteW` fails):** Never falsely claim DB rollback; report `completed_with_pending_credential_cleanup` (with `pending_credential_namespace` + `cleanup_error`) and provide an idempotent **Retry Credential Cleanup** action touching Windows Credential Manager only (zero DB writes).
- **Option C2 — Namespaced Keys Only (No Legacy Fallback):**
  - Same namespaced format and post-commit cleanup as Option C1, **except** ignore legacy `AchievementTracker:<secret_name>` keys completely — every upgrading v22 user must re-enter all API keys manually after upgrading to v23.
- **Modify:** Specify another credential or cleanup policy (e.g., adding lazy copy-on-read or `CredEnumerateW`).
- **Reject / Defer:** Leave unresolved for now.

### 3. Security, Compatibility, Migration & Recovery Implications
- **Security & Account Isolation:** Prevents Account #2 on Steam or PSN from ever silently inheriting Account #1's saved API key or NPSSO token (which would cross-contaminate syncs or trigger `AccountIdentityConflictError`). Zero secrets enter SQLite, exports, Friend Snapshots, `local_device_id.json`, logs, or Git.
- **Backward Compatibility:** Option C1 gives existing v22 single-account users a zero-friction upgrade; Option C2 breaks all saved credentials on upgrade.
- **Migration Implications:** The v22→v23 SQLite migration does **not** touch Windows Credential Manager, keeping schema migration and OS credential storage cleanly decoupled and rollback-safe.
- **Failure & Recovery Implications:** Executing `CredDeleteW` strictly **after** `COMMIT` guarantees a failed detach/purge rollback never destroys valid API keys, while Outcome C + idempotent Retry cleanly handles transient Windows Credential Manager errors (`ERROR_NOT_FOUND = 1168` treated as already cleaned). *(Minor note: in Outcome C, the deleted account's key stays in Windows Credential Manager until Retry succeeds or manual removal; cleanup enumerates the 7 `KNOWN_SECRETS` unless `CredEnumerateW` is added later.)*

### 4. Technical Recommendation & Rationale *(Not Approved Yet)*
- **Recommended: Option C1.**
- **Why:** Delivers seamless v22 upgrade continuity, airtight multi-account credential isolation, and rollback-safe post-commit cleanup without touching Windows Credential Manager during schema migration.

### 5. Explicit Decision Required for Decision C
- [ ] **Approve Option C1 (Recommended)** — Namespaced `AchievementTracker:acct:<ns>:<secret_name>`, default-account-only (`is_default = 1`) fallback to live `AchievementTracker:<secret_name>`, and post-`COMMIT` 3-outcome cleanup with idempotent Retry.
- [ ] **Approve Option C2** — Namespaced keys only (drop legacy fallback; require manual key re-entry after upgrade).
- [ ] **Modify** *(specify exact adjustments)*
- [ ] **Reject / Defer**

*(Next in queue after Decision C is resolved: **Decision H** — Environment-Variable Precedence, then **Decision F** — Legacy Credential Key Correction.)*
