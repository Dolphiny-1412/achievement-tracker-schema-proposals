# Achievement Tracker — Phase 0.4: Decision B Resolution & Decision G Prompt

> **Session Status:** Backup Policy Group — **Decision B: `APPROVED (Option B1)`** · **Decision G: `PENDING EXPLICIT USER CHOICE`** · **Decision E: Queued after Decision G**.
> - **Documents `10`–`20`, `Achievement-tracker` source/tests/migrations/Git history, and live SQLite DB (`v22`):** Completely untouched.

---

## 1. Decision B Recorded — `APPROVED (Option B1)`

- **Document Confirmed:** `20-phase0-4-decision-b-prompt.md` (commit `475d29c80a93190a23a6f0e9a5fdf0be6d8b217b`).
- **Recorded User Choice:** **Option B1** — Three environment-matched writable backup paths:
  - **Development:** `<project_root>/backups/`
  - **Portable:** `<portable_root>/data/backups/`
  - **Installed:** `%LOCALAPPDATA%\AchievementTracker\backups\`
  - Never targets the executable installation directory; aborts fail-closed with Rev 11's 4-part error if unwritable.
- **Classification:** **`APPROVED`** *(explicitly chosen by user)*.
- **Consequences & Dependencies:**
  - Preserves Portable USB self-containment inside `data\` (`PORTABLE-README.txt`), `.gitignore` exclusion (`backups/`), and all existing v22 backups untouched.
  - **Still pending before Phase 1 (`paths.py` / `backup.py`) can be implemented:** **Decision G** (custom `$ACHIEVEMENT_TRACKER_DB` rule below), **Decision E** (1-line Rev 11 Section 10.1 alignment — queued after Decision G), and separate explicit **OP-3 (Authorize Phase 1)**.

---

## 2. Decision G — Custom `$ACHIEVEMENT_TRACKER_DB` Backup Destination *(Backup Policy Group: 2 of 3)*

### 1. Current Behaviour
In `src/achievement_tracker/paths.py` (lines 60–73):
- Setting the environment variable `ACHIEVEMENT_TRACKER_DB` overrides **only** `default_db_path()` (where `tracker.db` is opened).
- `default_backups_dir()` completely ignores `ACHIEVEMENT_TRACKER_DB` and always resolves by deployment mode (`<portable_root>/data/backups/` in Portable mode, or `%LOCALAPPDATA%\AchievementTracker\backups\` otherwise).

### 2. Available Options (Plain English)
- **Option 1A — Deployment Root Always Wins (Unless an Explicit Backup Directory Override Is Passed):**
  - `migration_backups_dir()` always resolves strictly by:
    1. Explicit caller `override_dir` (e.g., an intentional `--backup-dir` flag), if provided; otherwise
    2. **Portable** (`portable.flag` present): `<portable_root>/data/backups/`
    3. **Development** (`pyproject.toml` present, not frozen, no `portable.flag`): `<project_root>/backups/`
    4. **Installed**: `%LOCALAPPDATA%\AchievementTracker\backups\`
  - Even if `$ACHIEVEMENT_TRACKER_DB` points to a custom database path elsewhere on disk (for example `E:\Testing\tracker.db`), pre-migration backups still go to the mode's standard backup root (e.g., `<project_root>/backups/` in Dev mode).
- **Option 1B — Follow the Custom Database Directory:**
  - Whenever `$ACHIEVEMENT_TRACKER_DB` is set to a custom path, `migration_backups_dir()` derives `<custom_db_dir>/backups/` (next to the custom database file) instead of using the deployment root — unless `override_dir` is passed. *(If chosen, requires explicitly specifying whether `portable.flag` still overrides `$ACHIEVEMENT_TRACKER_DB` or whether `$ACHIEVEMENT_TRACKER_DB` wins in Portable mode too.)*
- **Modify:** Specify another exact rule.
- **Reject / Defer:** Leave unresolved for now *(keeps `paths.py` and `backup.py` blocked for Phase 1)*.

### 3. Backup Destination Implications When a Custom Database Path Is Configured
- Under **Option 1A**, setting `$ACHIEVEMENT_TRACKER_DB` never creates surprise `backups/` folders inside arbitrary directories (such as a Desktop folder, cloud-synced folder, or another Git repo); every migration backup lands in one predictable, `.gitignore`-protected location, and the exact path is logged/displayed.
- Under **Option 1B**, backups live physically next to the custom database file (convenient if isolating a standalone test folder like `E:\TestRun\tracker.db` -> `E:\TestRun\backups\`), **but** if the custom DB lives inside a read-only folder or another tracked folder without `.gitignore`, migration either fails closed or writes backups into an unexpected directory.

### 4. Development, Portable & Installed Mode Interactions
| Mode | Option 1A (With `$ACHIEVEMENT_TRACKER_DB` Set) | Option 1B (With `$ACHIEVEMENT_TRACKER_DB` Set) |
|---|---|---|
| **Development** (`pyproject.toml`, no `portable.flag`) | `<project_root>/backups/` *(gitignored; deterministic)* | `<custom_db_dir>/backups/` *(leaves project `backups/` unused)* |
| **Portable** (`portable.flag` present) | `<portable_root>/data/backups/` *(100% preserves USB `data\` isolation)* | Ambiguous unless tie-broken: either breaks USB `data\` isolation or requires a Portable-only exception |
| **Installed** (packaged app) | `%LOCALAPPDATA%\AchievementTracker\backups\` *(guaranteed per-user writable dir)* | `<custom_db_dir>/backups/` *(fails closed if custom DB sits in a restricted folder)* |

### 5. Failure & Recovery Behaviour
- Under **both** options, if the resolved backup directory cannot be created, written to, or independently verified (`mode=ro&immutable=1`), migration aborts **fail-closed** with Rev 11's 4-part `MigrationBackupError` without modifying a single byte of the database (zero silent fallback to `%TEMP%`).
- During recovery (`restore_migration_backup()`), the exact verified backup path and `.manifest.json` path are explicitly passed and recorded in `.migration_recovery_state.json`, so recovery works deterministically under either option.

### 6. Technical Recommendation & Rationale *(Not Approved Yet)*
- **Recommended: Option 1A.**
- **Why:** It is 100% deterministic across Development, Portable, and Installed modes, matches `paths.py:default_backups_dir()`'s existing independence from `$ACHIEVEMENT_TRACKER_DB`, preserves Portable `data\` isolation with zero edge-case ambiguity, respects `.gitignore:24` (`backups/`), and still gives CLI/advanced users an explicit `override_dir` (`--backup-dir`) when they intentionally want a different backup folder.

### 7. Explicit Decision Required for Decision G
- [ ] **Approve Option 1A (Recommended)** — Deployment root always wins unless explicit `override_dir` is passed.
- [ ] **Approve Option 1B** — Derive `<custom_db_dir>/backups/` whenever `$ACHIEVEMENT_TRACKER_DB` is set *(specify Portable-mode tie-breaker)*.
- [ ] **Modify** *(specify exact rule)*
- [ ] **Reject / Defer**

*(Next in queue after Decision G is resolved: **Decision E** — Rev 11 Section 10.1 portable backup path alignment.)*
