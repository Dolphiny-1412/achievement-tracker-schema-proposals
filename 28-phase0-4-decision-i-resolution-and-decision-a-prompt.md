# Achievement Tracker — Phase 0.4: Decision I Resolution & Decision A Prompt

> **Session Status (`8 / 9` Design Decisions Resolved):**
> - **Backup Policy Group (`3 / 3` RESOLVED):** `Decision B: APPROVED (Option B1)` · `Decision G: APPROVED (Option 1A)` · `Decision E (Addendum B): APPROVED` *(Rev 11 file edit gated on `OP-1`)*.
> - **Credential & Account Isolation Group (`3 / 3` RESOLVED):** `Decision C: APPROVED (Option C1)` · `Decision H: APPROVED (Option 2B)` · `Decision F (Addendum C): APPROVED` *(Rev 11 file edit gated on `OP-1`)*.
> - **Event Immutability & Idempotency Group (`2 / 3`):** `Decision D: APPROVED (Option D1)` · `Decision I: APPROVED (Option 3A)` · `Decision A: PENDING EXPLICIT USER CHOICE` *(final design decision)*.
> - **Documents `10`–`27`, `Achievement-tracker` source/tests/migrations/Git history, and live SQLite DB (`v22`):** Completely untouched.
> - **`OP-1`, `OP-2`, `OP-3` (Phase 1 Implementation):** **NOT AUTHORIZED.**

---

## 1. Decision I Recorded — `APPROVED (Option 3A)`

- **Document Confirmed:** `27-phase0-4-decision-d-resolution-and-decision-i-prompt.md` (commit `7d98a0064f9008d81d49d81b66bb91071e0985d5`).
- **Recorded User Choice:** **Option 3A** — Preserve idempotent behavior for already-unlocked manual achievements:
  - `record_manual_achievement()` checks `achievement_unlocks` before calling `record_event()`.
  - If already unlocked, it skips `record_event()` and returns `(existing_record, False)` cleanly without mutating the original immutable `achievement_events` row (even if `clean_title` changed).
  - If **not** yet unlocked, it calls `record_event()` normally — so genuine event-table key conflicts on un-unlocked rows still raise `EventIdempotencyConflictError`.
- **Classification:** **`APPROVED`** *(explicitly chosen by user)*.
- **Technical Consequences Confirmed:**
  - Keeps raw `achievement_events` 100% immutable under approved Decision D (`Option D1`).
  - Preserves `record_manual_achievement()`'s documented idempotent `(unlock_record, created)` contract for repeated CLI/UI submissions.
  - Zero schema or migration `023` changes required; implemented in `unlocks.py` atomically alongside Decision D (`Option D1`) with regression tests covering changed-title duplicate retries and genuine un-unlocked key conflicts.

---

## 2. Decision A — Achievement-Event Immutability During Game Merges *(Final Design Decision — Event Immutability & Idempotency Group: 3 of 3)*

### 1. Current Behaviour (Verified in `src/achievement_tracker/registry.py`, lines 379–556)
When merging a duplicate game (`source_id`) into a surviving game (`target_id`) and deleting `source_id`, `merge_games()` currently performs four operations:
1. **Line 379:** Runs `UPDATE achievement_events SET game_id = target_id WHERE game_id = source_id` — directly violating Rev 11's `achievement_events_game_id_guard` trigger (`A -> B` forbidden) and crashing every merge under Schema v23.
2. **Lines 390–404:** Merges `game_platform_playtime` using `ON CONFLICT(game_id, platform)` inside a bare `except sqlite3.OperationalError: pass`. Under Schema v23 (where `(game_id, platform)` is no longer a unique constraint), this raises `OperationalError`, gets silently swallowed, and risks **silent playtime loss**.
3. **Line 439:** Matches achievements using only `(game_id, source, key)` — ignoring `ownership_origin`, `account_id`, and `device_id`, risking collapsing distinct accounts' or devices' achievements into one row.
4. **Lines 531–556:** Moves `achievement_unlocks` onto the surviving target achievement (keeping `achievement_unlocks.event_id` intact), or keeps the earlier `unlocked_at` if both source and target held the same identity-scoped unlock.

### 2. Available Options (Plain English)
- **Option A1 — Strict Immutable Events via `ON DELETE SET NULL` + Identity-Scoped Merge Fixes (Preserves Rev 11 Unchanged):**
  1. Remove line `379`'s `UPDATE achievement_events SET game_id = ?`. When `merge_games()` executes `DELETE FROM games WHERE id = source_id`, SQLite's `REFERENCES games(id) ON DELETE SET NULL` transitions `achievement_events.game_id` from `source_id` to `NULL` while keeping every event row strictly immutable.
  2. Replace lines `390–404` with identity-scoped `game_platform_playtime` merge logic and remove the bare `except sqlite3.OperationalError: pass`.
  3. Update line `439` to match strictly by `(game_id, source, ownership_origin, ifnull(account_id, 0), ifnull(device_id, 0), key)`.
- **Option A2 — Merge-Scoped Trigger Bypass Exception (`A -> B` Permitted During Merges):**
  - Weaken Rev 11's `achievement_events_game_id_guard` with an internal merge-flag bypass so `merge_games()` can rewrite `achievement_events.game_id` (`source_id -> target_id`). *(Requires modifying Rev 11 and weakens append-only event immutability.)*
- **Option A3 — Soft-Deleted Game Tombstones (`games.merged_into_game_id`):**
  - Stop deleting `source_id` from `games`; mark it as a hidden merged tombstone pointing to `target_id` so `achievement_events.game_id` stays non-NULL forever. *(Requires a new schema column, index, and `WHERE merged_into_game_id IS NULL` filters across the entire application — expanding scope beyond Rev 11.)*
- **Modify / Reject / Defer:** Specify another approach or defer.

### 3. What Historical Attribution Is Preserved vs. Lost Under Option A1
- **100% Preserved:**
  - Every `achievement_events` row stays physically intact and immutable (`idempotency_key`, `event_type`, `source`, `payload`, `occurred_at`, `received_at` untouched).
  - Every **unlock-backed event** remains 100% linked to the surviving game through `achievement_unlocks.event_id -> achievement_events.id`. Verified across the entire live codebase (`events.py:68`, `backup.py:257`, `unlocks.py:755-765`): **zero** UI, Timeline, or `/api/v1/events` queries filter `achievement_events WHERE game_id = ?` — they all query `achievement_unlocks` joined with `achievements`. Users lose **zero** visibility of unlocked achievements or Timeline history.
  - All `achievement_events` rows remain present in full JSON exports (`backup.py:257`, with `"game_id": null` for events whose source game was merged away).
- **Explicitly Lost Tradeoff:**
  - For rare **non-unlock raw `custom_event` rows** (logged by a TCP connector via `unlocks.py:244-256` without creating an `achievement_unlocks` row), setting `game_id = NULL` permanently severs their SQL `game_id` link to `target_id`. Those rows remain preserved in `achievement_events`, but cannot be queried by `WHERE game_id = target_id` unless the game name/identifier was stored inside their JSON `payload`.

### 4. Runtime Gate, Migration & Compatibility Implications
- **Mandatory SQLite `3.49.1` Runtime Gate (Unverified Statically):** Whether SQLite `3.49.1` deletes parent `games(id=1)` before evaluating `EXISTS(...)` in `achievement_events_game_id_guard` during `ON DELETE SET NULL` (Case 6.1) **cannot be proven statically**. It remains gated by Phase 2's mandatory hard-stop runtime test (`test_achievement_events_immutability_sqlite_3491`, independent fixtures Cases 6.1–6.6), with Rev 11 Section 9.2's fail-closed cascade-flag fallback if Case 6.1 aborts.
- **Migration Impact:** Zero changes to migration `023` or Rev 11 under Option A1; implemented in `registry.py` during Phase 4.

### 5. Technical Recommendation & Rationale *(Not Approved Yet)*
- **Recommended: Option A1 (`ON DELETE SET NULL` + identity-scoped playtime & achievement merge fixes).**
- **Why:** Preserves Rev 11's strict append-only event architecture untouched, eliminates two confirmed v23 bugs in `merge_games()` (silent playtime loss + cross-account achievement collision), and causes zero visibility loss in any existing UI or Timeline query.

### 6. Explicit Decision Required for Decision A
- [ ] **Approve Option A1 (Recommended)** — Remove `UPDATE achievement_events`, let `ON DELETE SET NULL` preserve immutable events (accepting the non-unlock `custom_event` attribution tradeoff), and fix identity-scoped playtime/achievement merges.
- [ ] **Approve Option A2** — Add a merge-scoped bypass exception to `achievement_events_game_id_guard` (requires Rev 11 change).
- [ ] **Approve Option A3** — Introduce soft-deleted `games.merged_into_game_id` tombstones (major scope expansion beyond Rev 11).
- [ ] **Modify / Reject / Defer**

*(Once Decision A is resolved, all 9 design decisions will be complete and we move to the three separate operational authorizations: **OP-1**, **OP-2**, and **OP-3**.)*
