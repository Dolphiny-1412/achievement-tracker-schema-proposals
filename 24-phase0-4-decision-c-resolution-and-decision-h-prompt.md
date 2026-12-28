# Achievement Tracker — Phase 0.4: Decision C Resolution & Decision H Prompt

> **Session Status:**
> - **Backup Policy Group (`3 / 3` RESOLVED):** `Decision B: APPROVED (Option B1)` · `Decision G: APPROVED (Option 1A)` · `Decision E (Addendum B): APPROVED` *(actual Rev 11 file edit remains gated on `OP-1`)*.
> - **Credential & Account Isolation Group (`1 / 3`):** `Decision C: APPROVED (Option C1)` · `Decision H: PENDING EXPLICIT USER CHOICE` · `Decision F (Addendum C): Queued after H`.
> - **Documents `10`–`23`, `Achievement-tracker` source/tests/migrations/Git history, and live SQLite DB (`v22`):** Completely untouched.
> - **`OP-1`, `OP-2`, `OP-3` (Phase 1 Implementation):** **NOT AUTHORIZED.**

---

## 1. Decision C Recorded — `APPROVED (Option C1)`

- **Document Confirmed:** `23-phase0-4-decision-e-resolution-and-decision-c-prompt.md` (commit `5628184aad94f1bcfd16e4518f1cda045398a6db`).
- **Recorded User Choice:** **Option C1** — Namespaced `AchievementTracker:acct:<credential_namespace>:<secret_name>`, default-account-only (`is_default = 1`) legacy fallback to exact live `AchievementTracker:<secret_name>` when no namespaced key exists, strict prohibition against secondary/new accounts (`is_default = 0`) using legacy keys, and post-`COMMIT` 3-outcome credential cleanup (`completed_with_pending_credential_cleanup` + idempotent zero-DB-write Retry).
- **Classification:** **`APPROVED`** *(explicitly chosen by user)*.
- **Consequences & Dependencies:**
  - Unlocks **Decision H** (global environment-variable precedence below) and subsequently **Decision F** (Rev 11 Addendum C wording alignment, queued separately after Decision H).

---

## 2. Decision H — Environment-Variable & Saved Credential Precedence *(Credential & Account Isolation Group: 2 of 3)*

*(Decision F — Rev 11 Addendum C — is queued separately after Decision H is resolved.)*

### 1. Current Behaviour (Verified in `src/achievement_tracker/credentials.py`, lines 6–9 & 168–183)
- `resolve_secret()` reads global process environment variables (`STEAM_API_KEY`, `RA_API_KEY`, `PSN_NPSSO`, `VALORANT_API_KEY`, `HOYOLAB_LTUID`, `HOYOLAB_LTOKEN`, `XBOX_API_KEY`) **first**, before checking Windows Credential Manager.
- Because v22 is single-tenant, any sync call reads those global environment variables unconditionally without account awareness.

### 2. Available Options (Plain English)
Under **both** options below, **secondary and newly added accounts (`is_default == 0`) NEVER read global single-tenant environment variables** — they read **exclusively** their own `AchievementTracker:acct:<credential_namespace>:<secret_name>` entry (preventing Account #2 from silently authenticating with Account #1's `STEAM_API_KEY` or `PSN_NPSSO` env var).

The choice is strictly about **precedence for the migrated default account (`is_default == 1`)**:

- **Option 2B — Saved Namespaced Credential Wins Over Global Environment Variable (`namespaced > global env > legacy`):**
  1. First, check `AchievementTracker:acct:<ns>:<secret_name>` in Windows Credential Manager. If present, use it.
  2. Otherwise (migrated default account with no namespaced key saved yet), check the global environment variable (`STEAM_API_KEY`, `PSN_NPSSO`, etc.).
  3. Otherwise, fall back to the legacy Windows Credential Manager key `AchievementTracker:<secret_name>`.

- **Option 2A — Global Environment Variable Wins Over Saved Namespaced Credential (`global env > namespaced > legacy`):**
  1. First, check the global environment variable (`STEAM_API_KEY`, `PSN_NPSSO`, etc.) for `is_default == 1`. If set, it overrides any saved key in Windows Credential Manager.
  2. Otherwise, check `AchievementTracker:acct:<ns>:<secret_name>`.
  3. Otherwise, fall back to legacy `AchievementTracker:<secret_name>`.

- **Modify:** Specify another precedence rule (e.g., disallowing global env vars once migrated or requiring per-account env vars).
- **Reject / Defer:** Leave unresolved for now.

### 3. Security, Compatibility & Failure Implications
- **Cross-Account Isolation:** Both options completely block cross-account leakage (`is_default == 0` never reads global env vars or legacy keys).
- **Stale Environment-Variable Footgun (Option 2B vs. Option 2A):**
  - Under **Option 2A**, a forgotten/stale Windows environment variable (`STEAM_API_KEY`, `PSN_NPSSO`) **silently overrides** a brand-new key explicitly saved in Settings for the default account — causing confusing auth failures or `AccountIdentityConflictError`.
  - Under **Option 2B**, an explicitly saved namespaced credential always takes effect immediately, while freshly migrated v22 default accounts (with no namespaced key yet) and clean CI/test environments (with an empty OS store) still work seamlessly with global env vars.
- **CLI / CI Override Tradeoff:** Under Option 2B, a CLI user who already has a saved namespaced key in Windows Credential Manager cannot override it solely via a global env var (they would update/clear the saved key or pass an explicit per-command flag). Under Option 2A, global env-var overrides keep working for `is_default == 1` at the cost of the stale-env-var shadowing risk.

### 4. Technical Recommendation & Rationale *(Not Approved Yet)*
- **Recommended: Option 2B (`namespaced > global env > legacy` for `is_default = 1`; `namespaced` ONLY for `is_default = 0`).**
- **Why:** Eliminates both cross-account credential leakage AND unexpected silent overriding of explicitly saved per-account credentials while preserving default-account migration fallback.

### 5. Explicit Decision Required for Decision H
- [ ] **Approve Option 2B (Recommended)** — For `is_default = 1`: `namespaced OS credential > global env var > legacy OS credential` (`is_default = 0`: `namespaced` only).
- [ ] **Approve Option 2A** — For `is_default = 1`: `global env var > namespaced OS credential > legacy OS credential` (`is_default = 0`: `namespaced` only).
- [ ] **Modify** *(specify exact precedence rule)*
- [ ] **Reject / Defer**

*(Next in queue after Decision H is resolved: **Decision F** — Rev 11 Addendum C: Legacy Credential Key Correction.)*
