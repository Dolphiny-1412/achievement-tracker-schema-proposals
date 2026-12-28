# Achievement Tracker — Phase 0.4: Decision H Resolution & Decision F Prompt

> **Session Status:**
> - **Backup Policy Group (`3 / 3` RESOLVED):** `Decision B: APPROVED (Option B1)` · `Decision G: APPROVED (Option 1A)` · `Decision E (Addendum B): APPROVED` *(Rev 11 file edit gated on `OP-1`)*.
> - **Credential & Account Isolation Group (`2 / 3`):** `Decision C: APPROVED (Option C1)` · `Decision H: APPROVED (Option 2B)` · `Decision F (Addendum C): PENDING EXPLICIT USER CHOICE`.
> - **Event Immutability & Idempotency Group (`0 / 3`):** Queued next (`Decision D -> Decision I -> Decision A`).
> - **Documents `10`–`24`, `Achievement-tracker` source/tests/migrations/Git history, and live SQLite DB (`v22`):** Completely untouched.
> - **`OP-1`, `OP-2`, `OP-3` (Phase 1 Implementation):** **NOT AUTHORIZED.**

---

## 1. Decision H Recorded — `APPROVED (Option 2B)`

- **Document Confirmed:** `24-phase0-4-decision-c-resolution-and-decision-h-prompt.md` (commit `a121119b7ad427548ffc63b0bcc80b022d5b1e64`).
- **Recorded User Choice:** **Option 2B** —
  - For migrated default accounts (**`is_default = 1`**): **`namespaced OS credential` > `global env var` > `legacy OS credential`** (`AchievementTracker:acct:<ns>:<secret_name>` > `STEAM_API_KEY` / `PSN_NPSSO` / etc. > `AchievementTracker:<secret_name>`).
  - For secondary / newly added accounts (**`is_default = 0`**): **`namespaced OS credential` ONLY** (never global single-tenant env vars, never legacy keys).
- **Classification:** **`APPROVED`** *(explicitly chosen by user)*.
- **Consequences & Dependencies:**
  - Eliminates both cross-account credential leakage and unexpected silent overriding of explicitly saved per-account UI credentials by stale Windows environment variables.
  - Unlocks the final item in the Credential & Account Isolation Group: **Decision F (Rev 11 Addendum C)** below.

---

## 2. Decision F — Rev 11 Addendum C: Legacy Credential Key & Precedence Correction *(Credential & Account Isolation Group: 3 of 3)*

### 1. Current Situation
With **Decision C (`Option C1`)** and **Decision H (`Option 2B`)** both approved, the exact v23 credential contract is finalized and matches live `src/achievement_tracker/credentials.py` (`AchievementTracker:<secret_name>`).

However, `10-schema-v23-proposal-rev11.md` (Section 3, item 4, line 872) still uses the inaccurate shorthand `AchievementTracker:<provider>:<secret_name>` and does not document the approved `Option 2B` global environment-variable precedence:

- **Exact Original Wording (Rev 11 Section 3, item 4, line 872):**
  > `4. **Credential Namespacing:** OS Credential Manager keys use AchievementTracker:acct:<credential_namespace>:<secret_name> with read-fallback to legacy AchievementTracker:<provider>:<secret_name> for the default migrated account. Zero secrets in SQLite, exports, Friend Snapshots, logs, or Git.`

- **Exact Proposed Wording (Addendum C — Incorporating Approved Decision C `Option C1` & Decision H `Option 2B`):**
  > `4. **Credential Namespacing:** OS Credential Manager keys use AchievementTracker:acct:<credential_namespace>:<secret_name>. For the migrated default account (is_default = 1), resolution precedence is namespaced OS credential > global single-tenant environment variable > live v22 legacy key AchievementTracker:<secret_name> (matching credentials.py KNOWN_SECRETS). Secondary and newly added accounts (is_default = 0) read exclusively AchievementTracker:acct:<credential_namespace>:<secret_name> and never fall back to global environment variables or legacy keys. Zero secrets in SQLite, exports, Friend Snapshots, logs, or Git.`

### 2. Available Options (Plain English)
- **Approve Addendum C:** Approve replacing Section 3 item 4 with the exact wording above so Rev 11 matches live `credentials.py`, approved Decision C (`Option C1`), and approved Decision H (`Option 2B`). *(Approving Decision F records wording approval **only** — actually editing `10-schema-v23-proposal-rev11.md` remains gated on separate explicit **OP-1** authorization.)*
- **Modify:** Request different wording for Section 3 item 4.
- **Reject / Defer:** Leave Rev 11 Section 3 item 4 unedited (retaining the inaccurate `AchievementTracker:<provider>:<secret_name>` shorthand).

### 3. Advantages, Disadvantages & Compatibility Impact
- **Pros of Approving:** Pure documentation alignment; zero schema, SQL, or architectural changes; prevents any implementer from coding a broken `AchievementTracker:<provider>:<secret_name>` fallback or forgetting Option 2B's precedence rule.
- **Cons:** None.
- **Security & Recovery Impact:** Keeps Rev 11 100% consistent with approved cross-account isolation and anti-shadowing rules.

### 4. Technical Recommendation & Rationale *(Not Approved Yet)*
- **Recommended: Approve Addendum C.**
- **Why:** Brings Rev 11 Section 3.4 into exact agreement with approved Decisions C (`Option C1`) and H (`Option 2B`) and verified live `credentials.py`.

### 5. Explicit Decision Required for Decision F (Addendum C)
- [ ] **Approve Addendum C (Recommended)** — Align Rev 11 Section 3.4 to exact live `AchievementTracker:<secret_name>` + approved Option 2B precedence (file edit stays gated on **OP-1**).
- [ ] **Modify** *(specify preferred wording)*
- [ ] **Reject / Defer**

*(Next group after Decision F closes Credential & Account Isolation Group: **Event Immutability & Idempotency Group** — Decisions **D -> I -> A**.)*
