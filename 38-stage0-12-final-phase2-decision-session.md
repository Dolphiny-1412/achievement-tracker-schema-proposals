# Achievement Tracker — Stage 0.12: Final Phase 2 Decision Session

> **Status:** **DECISION SESSION ONLY — ALL THREE DECISIONS PENDING EXPLICIT USER CHOICE.**
> - **`P2-1` (Migration `023` Staging):** `PENDING`
> - **`P2-2` (Direct Event Deletion Protection):** `PENDING`
> - **`P2-3` (Recovery Acknowledgment Policy):** `PENDING`
> - **Phase 2 Implementation (`OP-P2`):** **NOT AUTHORIZED — SEPARATE GATE AFTER DECISIONS ARE RECORDED.**
>
> Zero application source files, zero tests, zero migrations, and zero bytes of the live v22 database have been modified.

---

## 1. Verified Repository States & Document 37 Confirmation

Independently re-verified against live local and remote `origin/main` references:

| Repository | Branch | Verified `HEAD == origin/main == remote refs/heads/main` | Working Tree |
|---|---|---|---|
| **Application (`Dolphiny-1412/Achievement-tracker`)** | `main` | `aca7e0c47f6730f1775e7987b589ad1b617c7c5c` (`Phase 1: harden migration backup and recovery foundations`) | Clean apart from the `8` intentionally untracked `docs/architecture/04..11*.md` drafts; `db.py` untouched; `023` absent |
| **Documentation (`Dolphiny-1412/achievement-tracker-schema-proposals`)** | `main` | `3be7af716800182f04ea2ef800c818fdcda506e5` (`Document 37: Stage 0.11 Phase 2 Decision Resolution Report`) | Clean prior to adding Document `38` + `README.md` index update |

- **Document 37 Verification:** Re-read in full from the verified remote-synced tip (`3be7af71`). Zero new commits or code drift have occurred in `Achievement-tracker`; all codebase line citations, packaging checks, and isolated SQLite `3.49.1` experiment results remain 100% valid.
- **Governance Clarification:** Unlike Document 37's combined ballot, Stage 0.12 strictly separates the three design decisions (**`P2-1`**, **`P2-2`**, **`P2-3`**) from **Phase 2 Implementation Authorization**. Even after you decide `P2-1`, `P2-2`, and `P2-3`, execution will **STOP** and wait for a separate explicit implementation authorization.

---

## 2. Independent Decision 1 of 3: `P2-1` — Migration `023` Staging Strategy

### Options
- **Option A — Staged Subdirectory (`src/achievement_tracker/migrations/staged/023_accounts_and_devices.sql`):**
  Keep Migration `023` inside `migrations/staged/` during Phases 2–7. `discover_migrations()` continues returning `001`–`022` (`latest == 22`). `db.py` loads `023` only when explicitly called with `include_staged=True` and `target_version=23` in Phase 2–7 tests. In Phase 8 (after all v23 write paths are updated), `git mv` moves `023` one level up into `migrations/`.
- **Option B — Main `migrations/` Directory + `DEFAULT_AUTO_MIGRATE_TARGET = 22`:**
  Place `023_accounts_and_devices.sql` directly inside `src/achievement_tracker/migrations/` while capping default `open_database()` / `migrate()` auto-migration at `22` until Phase 8.

### Comparison, Evidence & Risks
- **Advantages of Option A:**
  - Zero edits to `backup.py` or any of the `467 / 467` existing tests (including `tests/test_db.py:23` which asserts `latest == 22`).
  - `pyproject.toml` (`migrations/*.sql`, non-recursive) automatically excludes unfinished `023` from `setuptools` wheels.
  - Near-zero risk of accidental execution against a live v22 DB or `restore_database()` (`backup.py:158`) accepting a v23 backup into a v22-writer app.
  - Clean 1-command Phase 8 cutover (`git mv`).
- **Disadvantages of Option A:**
  - Adds a temporary `migrations/staged/` folder and `include_staged` parameter during Phases 2–7; `portable.py`'s `shutil.copytree` would copy `staged/` harmlessly (completely inert to `discover_migrations()`, or optionally excluded via `ignore_patterns`).
- **Advantages of Option B:**
  - `023` lives in its final path from day 1; Phase 8 cutover is a single constant change (`22 -> 23`).
- **Disadvantages & Risks of Option B:**
  - Immediately raises `discover_migrations()[-1][0]` to `23`, breaking `tests/test_db.py:23`, shipping unfinished `023` in `setuptools` wheels, and requiring a temporary patch to `backup.py:158` (`restore_database()`) so it does not accept v23 backups before v23 writers exist.
- **Experimental Evidence (Exp 3, Stage 0.11):** Verified `db.discover_migrations()` on a temp directory containing `001_a.sql`, `002_b.sql`, and `staged/003_c.sql` returned strictly `[(1, '001_a.sql'), (2, '002_b.sql')]`.
- **Architecture Compatibility:** Both preserve all 9 approved Phase 0 decisions and protect the 6 verified v22 writers (`sessions.py:167`, `unlocks.py:177`, `adapters/valorant.py:489`, `playtime.py:250`, `registry.py:379,390`).
- **Recommendation:** **Option A** — strictly lower blast radius, zero baseline-test/backup churn, and eliminates accidental v23 discovery or packaging before Phase 8.

---

## 3. Independent Decision 2 of 3: `P2-2` — Direct `achievement_events` Deletion Protection

### Options
- **Option A — Add Trigger 15 (`achievement_events_no_delete`) via Explicit Minimal Rev 11 Addendum D:**
  Add `CREATE TRIGGER achievement_events_no_delete BEFORE DELETE ON achievement_events BEGIN SELECT RAISE(ABORT, 'achievement_events rows are append-only and cannot be deleted'); END;` (updating trigger count `14 -> 15` in Rev 11 / Plan 11 once authorized).
- **Option B — Preserve Existing 14-Trigger Rev 11 Specification Unchanged:**
  Keep `achievement_events` protected by Triggers 5 & 6 (`BEFORE UPDATE` only) with no `BEFORE DELETE` trigger; align Phase 2's test suite strictly to Plan 11 Sec. 6D Cases `6.1`–`6.6` (6-column `UPDATE` immutability).

### Comparison, Evidence & Risks
- **Advantages of Option A:**
  - Enforces append-only immutability for **both** `UPDATE` and `DELETE` directly at the SQLite layer, closing Stage 0.10 Task 3 Case `6.6`.
  - Zero conflict with any existing or planned code (codebase-wide search confirmed **0** `DELETE FROM achievement_events` statements in `src/` or `tests/`).
- **Disadvantages of Option A:**
  - Requires a minimal explicit **Rev 11 Addendum D** updating the trigger list/count from `14` to `15` (and noting that even raw SQL admins must drop the trigger if they ever want to purge historical events manually).
- **Advantages of Option B:**
  - Zero edits to `10-schema-v23-proposal-rev11.md` or `11-schema-v23-implementation-plan.md`.
- **Disadvantages & Risks of Option B:**
  - Leaves direct `DELETE FROM achievement_events` unblocked at the SQLite layer (a bug or stray SQL statement could erase immutable audit history).
- **Experimental Evidence (Exp 1, Stage 0.11 — SQLite `3.49.1`, `:memory:` & `WAL`):**
  - `split_sql_statements()` emitted `51` complete statements and `15 / 15` triggers (`all_complete = True`).
  - Case `6.1` (`DELETE FROM games WHERE id = 1` with child `achievements` + `achievement_unlocks.event_id = 10`) **SUCCEEDED** (`ev10.game_id = None`, `ach = 0`, `unl = 0`, `0` FK violations) — proving Trigger 15 does NOT interfere with `ON DELETE SET NULL` or child cascades.
  - Case `6.6` (`DELETE FROM achievement_events WHERE id = 10`) **REJECTED** (`IntegrityError`, `remaining = 1`).
  - Account Purge cascade (`DELETE FROM achievements`, `DELETE FROM accounts`) **SUCCEEDED** (`ev10_intact = True`, `0` FK violations).
  - Pre-commit `ROLLBACK` cleanly removed Trigger 15 (`user_version = 22`, `0` triggers remaining).
- **Architecture Compatibility:** Strengthens approved **Decision A (`Option A1`)** without weakening any invariant; post-commit recovery swaps the `.db` file wholesale (zero `DELETE` SQL).
- **Recommendation:** **Option A** — empirically proven 100% compatible with all FK cascades, purges, rollback, and recovery, and completes SQLite-layer append-only enforcement.

---

## 4. Independent Decision 3 of 3: `P2-3` — Recovery Acknowledgment Policy

*(Under **BOTH** Option A and Option B, any unsafe, interrupted, failed, or malformed sentinel state — `recovery_in_progress`, `recovery_failed_post_verify`, `recovery_aborted_target_untouched`, or corrupt/unknown JSON — **ALWAYS blocks both `open_database()` and `migrate()` fail-closed**. This decision applies ONLY to the verified `recovered_pending_acknowledgment` state after Step 7 has confirmed exact v22 restoration parity.)*

### Options
- **Option A — Allow Verified v22 Operation; Block Pending Migrations (`target_version > current`) Until Acknowledged:**
  Allow `open_database()` to operate normally at `v22` while `migrate()` strictly blocks any pending upgrade (`target_version > current`) with `MigrationRecoveryPendingError` until `acknowledge_recovery_state()` is executed. Includes updating `backup.py:acknowledge_recovery_state()` so post-recovery v22 writes are verified for live DB health (`PRAGMA integrity_check == ok`, `PRAGMA foreign_key_check == []`, `PRAGMA user_version == 22`) rather than asserting unchanged pre-write `backup_manifest` SHA-256 (keeping `require_exact_backup_parity` opt-in).
- **Option B — Block ALL `open_database()` Calls Until Recovery Is Acknowledged:**
  Refuse every `open_database()` call (even at `v22`) while `recovered_pending_acknowledgment` is present, until explicit acknowledgment is completed.

### Comparison, Evidence & Risks
- **Advantages of Option A:**
  - Windows System Tray (`cli.py:2580`), Web Dashboard (`cli.py:2221`), TCP Connector (`cli.py:2197`), `status`, and `export` remain immediately usable at verified `v22` after recovery — zero user lockout and zero silent `pythonw.exe` tray crashes.
  - Still 100% prevents accidental v23 re-migration loops (`target_version > current` raises `MigrationRecoveryPendingError`) and still blocks all incomplete/failed recovery states.
- **Disadvantages & Risks of Option A (Mitigated):**
  - Post-recovery v22 writes advance the DB beyond the original `backup_manifest` SHA-256 (proven in Exp 2b). Mitigated cleanly by updating `acknowledge_recovery_state()` to check live v22 integrity + FK + `user_version` (since Step 7 already proved exact backup parity at restore time).
- **Advantages of Option B:**
  - Maximum strictness: guarantees zero writes occur to the recovered v22 DB before explicit acknowledgment, preserving exact pre-open `backup_manifest` SHA-256 with zero change to `acknowledge_recovery_state()`.
- **Disadvantages & Risks of Option B:**
  - **UI & Tray Lockout Risk:** Because `_cmd_tray`, `_cmd_serve`, `_cmd_connector`, `_cmd_status`, and `_cmd_export` all call `open_database()` before binding any UI or server, Windows users launching via Tray (`Launch in System Tray.vbs` -> silent `pythonw.exe`) or Dashboard are completely blocked until an explicit CLI acknowledge command is added and run.
- **Experimental Evidence (Exp 2, Stage 0.11 — SQLite `3.49.1`):**
  - `2a` (read-only WAL reopen + ack w/ `target_path`): **SUCCEEDED**.
  - `2b` (WAL reopen + new v22 game write + ack w/ `target_path`): **FAILED** (`BackupError: backup manifest mismatch on 'sha256'`).
  - `2c` (after v22 write, ack w/ `target_path=None`): **SUCCEEDED**.
  - `2d` (immediate ack before reopen w/ `target_path`): **SUCCEEDED**.
- **Recommendation:** **Option A** — preserves full safety against re-migration loops and incomplete recoveries while preventing Windows Tray/Dashboard lockout.

---

## 5. Dependencies Between the Three Decisions

You may choose **any** combination of `P2-1`, `P2-2`, and `P2-3` independently (all 8 combinations are technically feasible):
- **`P2-1` × `P2-2`:** Independent at runtime. Selecting `P2-2A` requires an explicit minimal Rev 11 Addendum D (`14 -> 15` triggers) before Batch `2A` regardless of `P2-1`.
- **`P2-1` × `P2-3`:** Under `P2-1B` + `P2-3A`, `backup.py:158` (`restore_database()`) must also honor `DEFAULT_AUTO_MIGRATE_TARGET = 22` and `check_recovery_blocks_migration()`. Under `P2-1A` + `P2-3A`, `restore_database()` naturally remains at `22`. Under either `P2-1A/B` + `P2-3B`, a CLI recovery-acknowledge command becomes operationally needed so recovered users aren't locked out of Tray/Dashboard startup.
- **`P2-2` × `P2-3`:** Completely orthogonal (Trigger 15 never interacts with file-swap recovery or sentinel acknowledgment).

---

## 6. Independent User Decision Ballot (Choose Each Independently)

Please reply with your explicit selection for each of the three decisions below. **Phase 2 implementation will NOT start automatically after you answer** — it requires its own separate explicit authorization once your choices are recorded.

```text
P2-1 (Migration 023 Staging):             [ Option A (Recommended) | Option B ]
P2-2 (Event DELETE Trigger 15):           [ Option A (Recommended) | Option B ]
P2-3 (Recovery Acknowledgment Policy):    [ Option A (Recommended) | Option B ]
```
