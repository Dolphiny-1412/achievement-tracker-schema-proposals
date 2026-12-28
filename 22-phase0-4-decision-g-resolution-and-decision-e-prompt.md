# Achievement Tracker — Phase 0.4: Decision G Resolution & Decision E Prompt

> **Session Status:** Backup Policy Group — **Decision B: `APPROVED (Option B1)`** · **Decision G: `APPROVED (Option 1A)`** · **Decision E (Addendum B): `PENDING EXPLICIT USER CHOICE`**.
> - **Documents `10`–`21`, `Achievement-tracker` source/tests/migrations/Git history, and live SQLite DB (`v22`):** Completely untouched.
> - **Phase 1 Implementation:** **NOT AUTHORIZED** (all 5 Phase 1 files now have zero design ambiguities; coding still awaits separate explicit **OP-3** authorization).

---

## 1. Decision G Recorded — `APPROVED (Option 1A)`

- **Document Confirmed:** `21-phase0-4-decision-b-resolution-and-decision-g-prompt.md` (commit `efb507766587271e5faad4cd756f5c560ceee626`).
- **Recorded User Choice:** **Option 1A** — Deployment root always wins (unless an explicit `override_dir` is passed):
  - **Portable** (`portable.flag` present): `<portable_root>/data/backups/`
  - **Development** (`pyproject.toml` present, not frozen, no `portable.flag`): `<project_root>/backups/`
  - **Installed** (packaged app): `%LOCALAPPDATA%\AchievementTracker\backups\`
  - Setting `$ACHIEVEMENT_TRACKER_DB` changes only the database file path and does **not** alter `migration_backups_dir()`.
- **Classification:** **`APPROVED`** *(explicitly chosen by user)*.
- **Consequences & Dependencies:**
  - `paths.py:migration_backups_dir()` and `backup.py`'s default destination wiring are now **100% unambiguous** across Development, Portable, and Installed modes.
  - All five Phase 1 files (`timeutil.py`, `sql_splitter.py`, `migration_lock.py`, `paths.py`, `backup.py`) now have **zero remaining design blockers** (implementation itself remains blocked strictly on separate explicit **OP-3** authorization).
  - Unlocks the final item in the Backup Policy Group: **Decision E (Rev 11 Addendum B)** below.

---

## 2. Decision E — Rev 11 Addendum B: Portable Backup Path Correction *(Backup Policy Group: 3 of 3)*

### 1. Current Situation
With **Decision B (`Option B1`)** and **Decision G (`Option 1A`)** both approved, the Portable-mode backup destination is confirmed as **`<portable_root>/data/backups/`** — matching live `paths.py:60-73` and `PORTABLE-README.txt` (`portable.py:131-134`).

However, `10-schema-v23-proposal-rev11.md` (Section 10.1, lines 1153–1154) still contains a 1-line discrepancy:

- **Exact Original Wording (Rev 11 Section 10.1, lines 1153–1154):**
  > `Preserved identically from Rev 9: distinct deployment roots (<project_root>/backups/, <portable_root>/backups/, <app_data_root>/backups/ under %LOCALAPPDATA%\AchievementTracker\, never read-only executable install directory), strict fail-closed with 4-part error contract, standalone sqlite3.Connection.backup() verified read-only in isolation (never repairing incomplete backups by deleting WAL/SHM), non-overwriting UTC filenames, verified .gitignore exclusion, and OS kernel exclusive handle lock (<db_dir>/.migration.lock, automatically released by Windows on crash).`

- **Exact Proposed Wording (Addendum B):**
  > `Preserved identically from Rev 9, with portable-mode path aligned to paths.py and PORTABLE-README.txt: distinct deployment roots (<project_root>/backups/, <portable_root>/data/backups/, <app_data_root>/backups/ under %LOCALAPPDATA%\AchievementTracker\, never read-only executable install directory), strict fail-closed with 4-part error contract, standalone sqlite3.Connection.backup() verified read-only in isolation (never repairing incomplete backups by deleting WAL/SHM), non-overwriting UTC filenames, verified .gitignore exclusion, and OS kernel exclusive handle lock (<db_dir>/.migration.lock, automatically released by Windows on crash).`

### 2. Available Options (Plain English)
- **Approve Addendum B:** Approve aligning that single portable path string in Rev 11 Section 10.1 from `<portable_root>/backups/` to `<portable_root>/data/backups/`. *(Approving Decision E records your decision; actually editing `10-schema-v23-proposal-rev11.md` remains gated on separate operational authorization **OP-1**.)*
- **Modify:** Request different wording for Section 10.1.
- **Reject / Defer:** Leave Rev 11 Section 10.1 unedited (retaining a known 1-line discrepancy with approved Decision B and live `paths.py`).

### 3. Advantages, Disadvantages & Compatibility Impact
- **Pros of Approving:** Pure 1-line documentation alignment; zero schema, SQL, or architectural change; prevents future spec-vs-code contradiction.
- **Cons:** None.
- **Data Integrity / Recovery Impact:** Zero risk — aligns Rev 11 with the fail-closed `<portable_root>/data/backups/` policy approved in Decision B.

### 4. Technical Recommendation & Rationale *(Not Approved Yet)*
- **Recommended: Approve Addendum B.**
- **Why:** Brings Rev 11 Section 10.1 into 100% agreement with approved Decision B (`Option B1`), Decision G (`Option 1A`), and live `paths.py`.

### 5. Explicit Decision Required for Decision E (Addendum B)
- [ ] **Approve Addendum B (Recommended)** — Align Rev 11 Section 10.1 portable path to `<portable_root>/data/backups/` (file edit deferred until **OP-1**).
- [ ] **Modify** *(specify preferred wording)*
- [ ] **Reject / Defer**

*(Next group after Backup Policy Group closes: **Credential & Account Isolation Group** — Decisions **C -> H -> F**.)*
