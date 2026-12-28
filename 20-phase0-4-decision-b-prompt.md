# Achievement Tracker — Phase 0.4: User Decision Session (Decision B)

> **Session Status:** Backup Policy Group — **1 of 3 (`Decision B`)**.
> - **Decision B Status:** **PENDING EXPLICIT USER CHOICE** (nothing marked approved).
> - **Documents `10`–`19`, `Achievement-tracker` source/tests/migrations/Git history, and live SQLite DB (`v22`):** Completely untouched.

---

## Decision B — Backup Destination Policy *(Backup Policy Group: 1 of 3)*

### 1. Current Behaviour
Right now, the app only has one general backup folder helper (`paths.py:default_backups_dir()`), which chooses between two places:
- **Portable mode** (when `portable.flag` sits next to the app): `<portable_root>\data\backups\` — and `PORTABLE-README.txt` (`portable.py:131-134`) explicitly promises users that *all* tracker data (`tracker.db`, backups, cached icons) stays inside the `data\` folder.
- **Everything else** (both installed Windows builds and running from a source checkout without `portable.flag`): `%LOCALAPPDATA%\AchievementTracker\backups\`.

Meanwhile:
- The Windows Setup Wizard (`installer.py:11-15`) installs the app binaries to `%LOCALAPPDATA%\Programs\AchievementTracker` and replaces that folder during upgrades while preserving `%LOCALAPPDATA%\AchievementTracker`.
- `.gitignore` (line 24) already excludes `<project_root>/backups/` so local dev backups cannot be accidentally committed to Git.
- There is currently no separate `migration_backups_dir()` helper, and the unedited Rev 11 spec (Section 10.1) wrote `<portable_root>/backups/` (outside `data\`) instead of `<portable_root>/data/backups/`.

---

### 2. Available Options (Plain English)

- **Option B1 — Three Environment-Matched Writable Paths:**
  - **Portable mode** (`portable.flag` present): `<portable_root>\data\backups\`
  - **Development checkout** (`pyproject.toml` present, not a frozen `.exe`, no `portable.flag`): `<project_root>\backups\`
  - **Installed Windows app** (packaged Setup Wizard, no `portable.flag`): `%LOCALAPPDATA%\AchievementTracker\backups\`
  - Never writes into the executable install directory; if the chosen backup folder cannot be created, written to, or verified, migration aborts immediately without touching your database.

- **Option B2 — Match Unedited Rev 11 Literally (Portable Backups Outside `data\`):**
  - Same Development (`<project_root>\backups\`) and Installed (`%LOCALAPPDATA%\AchievementTracker\backups\`) paths as Option B1, **except** Portable mode writes migration backups to `<portable_root>\backups\` instead of `<portable_root>\data\backups\`.

*(You can also reject both or propose a custom path policy.)*

---

### 3. Advantages & Disadvantages

- **Option B1**
  - *Pros:* Keeps Portable USB bundles 100% self-contained inside `data\` (matching `paths.py` and `PORTABLE-README.txt`); keeps dev migration backups safely inside `.gitignore`'d `<project_root>\backups\`; never fails on read-only install directories (`Program Files` or `%LOCALAPPDATA%\Programs\AchievementTracker`); leaves all existing v22 backups untouched in place.
  - *Cons:* Requires a 1-line wording correction in Rev 11 Section 10.1 (handled separately as Decision E). Also, in a dev checkout without `portable.flag`, normal UI backups (`default_backups_dir()`) go to `%LOCALAPPDATA%\AchievementTracker\backups\` while migration backups go to `<project_root>\backups\` (Decision G will next clarify custom `$ACHIEVEMENT_TRACKER_DB` handling).

- **Option B2**
  - *Pros:* Matches the unedited Rev 11 Section 10.1 text with zero doc edit.
  - *Cons:* Splits portable user data across **two** folders (`data\` for `tracker.db` + normal backups, and root `backups\` for migration backups), breaking `PORTABLE-README.txt`'s promise and risking lost backups if a user copies only their `data\` folder to another USB drive.

---

### 4. Data Integrity & Recovery Implications
- **Fail-closed protection:** Regardless of environment, if the designated backup folder is read-only, missing permissions, or out of disk space, the migration aborts cleanly before modifying a single byte of the database (never silently redirecting backups to `%TEMP%`).
- **Existing backups preserved:** All existing v22 backups already in `%LOCALAPPDATA%\AchievementTracker\backups\` or `<portable_root>\data\backups\` remain untouched alongside new `pre_v23_migration_<UTC>.db` snapshots.
- **Upgrade & USB safety:** Separating Installed backups into `%LOCALAPPDATA%\AchievementTracker\backups\` ensures Setup Wizard upgrades (which replace `%LOCALAPPDATA%\Programs\AchievementTracker`) can never delete pre-migration backups; keeping Portable backups in `data\backups\` ensures backing up or moving `data\` always brings recovery snapshots along.

---

### 5. Technical Recommendation & Rationale *(Not Approved Yet)*
- **Recommended: Option B1.**
- **Why:** It is the only option that matches the live codebase (`paths.py`, `PORTABLE-README.txt`, `installer.py`, `.gitignore`), keeps USB portability intact, and avoids read-only executable directories with strict fail-closed safety.

---

### 6. Explicit Decision Required

Which do you choose for **Decision B**?
- [ ] **Approve Option B1** (Dev `<project_root>\backups\`, Portable `<portable_root>\data\backups\`, Installed `%LOCALAPPDATA%\AchievementTracker\backups\`)
- [ ] **Approve Option B2** (Portable at `<portable_root>\backups\` outside `data\`)
- [ ] **Modify** *(specify exact path policy)*
- [ ] **Reject / Defer**

*(Next in queue after your Decision B answer: **Decision G**, then **Decision E**.)*
