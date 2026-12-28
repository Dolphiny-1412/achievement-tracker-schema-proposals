# Achievement Tracker — Phase 0.4: Decision D Resolution & Decision I Prompt

> **Session Status (`7 / 9` Design Decisions Resolved):**
> - **Backup Policy Group (`3 / 3` RESOLVED):** `Decision B: APPROVED (Option B1)` · `Decision G: APPROVED (Option 1A)` · `Decision E (Addendum B): APPROVED` *(Rev 11 edit gated on `OP-1`)*.
> - **Credential & Account Isolation Group (`3 / 3` RESOLVED):** `Decision C: APPROVED (Option C1)` · `Decision H: APPROVED (Option 2B)` · `Decision F (Addendum C): APPROVED` *(Rev 11 edit gated on `OP-1`)*.
> - **Event Immutability & Idempotency Group (`1 / 3`):** `Decision D: APPROVED (Option D1)` · `Decision I: PENDING EXPLICIT USER CHOICE` · `Decision A: Queued after I`.
> - **Documents `10`–`26`, `Achievement-tracker` source/tests/migrations/Git history, and live SQLite DB (`v22`):** Completely untouched.
> - **`OP-1`, `OP-2`, `OP-3` (Phase 1 Implementation):** **NOT AUTHORIZED.**

---

## 1. Decision D Recorded — `APPROVED (Option D1)`

- **Document Confirmed:** `26-phase0-4-decision-f-resolution-and-decision-d-prompt.md` (commit `8ee2cfe21b93324b56091eda426a7ce48c12bf45`).
- **Recorded User Choice:** **Option D1** — Strict Event Idempotency with Atomic Five-Caller Updates:
  - Identical retry `(game_id, event_type, source, canonical_json(payload))` returns `(existing_id, False)` leaving the stored row untouched.
  - Conflicting retry under the same `idempotency_key` raises **`EventIdempotencyConflictError`** without modifying the original immutable row (rolling back cleanly).
  - All **five** verified live caller surfaces (`record_rule_matches()`/`rules.py`, `record_imported_achievements()`, Steam local vs. online sync, RetroAchievements softcore/hardcore sync, and `record_manual_achievement()`) MUST be updated **strictly prior to or in the exact same atomic commit/phase** as enabling strict conflict checks in `events.py`.
- **Classification:** **`APPROVED`** *(explicitly chosen by user)*.
- **Technical Consequences Confirmed:**
  - **Schema / Migration `023` Impact:** **None** — purely application-layer enforcement matching Rev 11 Section 9.2 (existing v22 `achievement_events` rows already have unique `idempotency_key`s).
  - **Required Tests:** Updated `test_record_event_deduplicates_by_idempotency_key` (identical retry, key-reordered JSON retry, and conflicting `game_id`/`event_type`/`source`/`payload` raising `EventIdempotencyConflictError`) plus caller regression tests across all 5 surfaces.
  - **Third-Party Plugins & TCP Connectors:** Any external client sending a mutated payload under a recycled `idempotency_key` receives an explicit `EventIdempotencyConflictError` rather than silent data loss.

---

## 2. Decision I — Duplicate Manual Achievement Retries When Title Changes *(Event Immutability & Idempotency Group: 2 of 3)*

*(Decision A — Event Immutability During Game Merges — remains queued separately after Decision I is resolved.)*

### 1. Current Behaviour (Verified in `src/achievement_tracker/unlocks.py`, lines 303–369)
- `record_manual_achievement(conn, game_id=..., key=..., title=...)` is documented as an idempotent helper returning `(unlock_record, created)` — `True` on the first unlock and `False` on subsequent calls for the same manual achievement.
- Line `334` currently calls `record_event(idempotency_key=f"manual:{scope_tag}:{clean_key}", event_type="manual_unlock", source=MANUAL_ORIGIN, game_id=game_id, payload={"key": clean_key, "title": clean_title})` unconditionally.
- Under approved **Decision D (`Option D1`)**, retrying an already-unlocked manual key with a tweaked `clean_title` (e.g., `"Beat Boss"` -> `"Beat Boss!"`) would pass a differing `payload` under the same `idempotency_key` and raise `EventIdempotencyConflictError` if called unconditionally.

### 2. Available Options (Plain English)
- **Option 3A — Preserve Idempotent Return for Already-Unlocked Manual Achievements:**
  - Check whether that manual achievement is **already unlocked** in `achievement_unlocks` before calling `record_event()`.
  - If already unlocked: skip `record_event()` and cleanly return `(existing_record, False)` without modifying the original immutable `achievement_events` row (even if `clean_title` changed).
  - If **not** yet unlocked, proceed to `record_event()` normally — so any genuine event-table key collision on an un-unlocked row still raises `EventIdempotencyConflictError`.
- **Option 3B — Raise `EventIdempotencyConflictError` on Changed Title:**
  - Call `record_event()` unconditionally in `record_manual_achievement()` so retrying an already-unlocked manual key with the exact same `clean_title` returns `(existing_record, False)`, while retrying with any changed `clean_title` raises `EventIdempotencyConflictError`.
- **Modify:** Specify another exact rule.
- **Reject / Defer:** Leave unresolved for now.

### 3. Data-Integrity, Compatibility & Failure Implications
- **Event Immutability:** Both options keep the original `achievement_events` row 100% immutable.
- **Caller & UI Compatibility:**
  - **Option 3A** preserves `record_manual_achievement()`'s documented idempotent `(record, created)` contract and matches `record_rule_matches()` and `record_imported_achievements()` (all skipping redundant `record_event()` calls when already unlocked).
  - **Option 3B** causes duplicate CLI/UI manual submissions to raise an error whenever capitalization or punctuation in `title` differs from the original entry.
- **Schema / Migration `023` Impact:** **None** — application-layer logic in `unlocks.py` (Phase 4, atomic with Decision D).
- **Required Tests:** `test_manual_achievement_duplicate_key_changed_title_behavior` + updated `test_record_event_deduplicates_by_idempotency_key`.

### 4. Technical Recommendation & Rationale *(Not Approved Yet)*
- **Recommended: Option 3A.**
- **Why:** Preserves both strict raw-event immutability (Decision D `Option D1`) and the documented idempotent UX of `record_manual_achievement()`, consistent with the other four caller updates while still catching genuine un-unlocked key collisions.

### 5. Explicit Decision Required for Decision I
- [ ] **Approve Option 3A (Recommended)** — Already-unlocked manual achievement retries return `(existing_record, False)` cleanly without mutating the original immutable event.
- [ ] **Approve Option 3B** — Retrying an already-unlocked manual key with a changed `title` raises `EventIdempotencyConflictError`.
- [ ] **Modify** *(specify exact behaviour)*
- [ ] **Reject / Defer**

*(Last design decision queued after Decision I: **Decision A** — Event Immutability During Game Merges.)*
