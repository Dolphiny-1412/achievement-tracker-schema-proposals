# Achievement Tracker — Phase 0.4: Decision F Resolution & Decision D Prompt

> **Session Status (`6 / 9` Design Decisions Resolved):**
> - **Backup Policy Group (`3 / 3` RESOLVED):** `Decision B: APPROVED (Option B1)` · `Decision G: APPROVED (Option 1A)` · `Decision E (Addendum B): APPROVED` *(Rev 11 file edit gated on `OP-1`)*.
> - **Credential & Account Isolation Group (`3 / 3` RESOLVED):** `Decision C: APPROVED (Option C1)` · `Decision H: APPROVED (Option 2B)` · `Decision F (Addendum C): APPROVED` *(Rev 11 file edit gated on `OP-1`)*.
> - **Event Immutability & Idempotency Group (`0 / 3`):** `Decision D: PENDING EXPLICIT USER CHOICE` · `Decision I: Queued after D` · `Decision A: Queued after I`.
> - **Documents `10`–`25`, `Achievement-tracker` source/tests/migrations/Git history, and live SQLite DB (`v22`):** Completely untouched.
> - **`OP-1`, `OP-2`, `OP-3` (Phase 1 Implementation):** **NOT AUTHORIZED.**

---

## 1. Decision F Recorded — `APPROVED (Addendum C)` *(Credential & Account Isolation Group Complete)*

- **Document Confirmed:** `25-phase0-4-decision-h-resolution-and-decision-f-prompt.md` (commit `1e559f2a7d0ee9f917933a567919c3c9eb7e2ba1`).
- **Recorded User Choice:** **Approve Addendum C** — replace Rev 11 Section 3 item 4 with the exact Document 25 wording specifying:
  - Namespaced OS keys `AchievementTracker:acct:<credential_namespace>:<secret_name>`
  - Migrated default account (`is_default = 1`) precedence: `namespaced OS credential` > `global single-tenant environment variable` > live v22 legacy key `AchievementTracker:<secret_name>`
  - Secondary / newly added accounts (`is_default = 0`): `namespaced OS credential` ONLY (no global env-var or legacy fallback)
  - Zero secrets in SQLite, exports, Friend Snapshots, logs, or Git
- **Classification:** **`APPROVED`** *(explicitly chosen by user)*.
- **Important Gate Note:** Approving Decision F records wording approval **only**; `10-schema-v23-proposal-rev11.md` has **not** been edited and remains gated on separate explicit **OP-1** authorization.

---

## 2. Decision D — Strict Event Idempotency & Atomic Five-Caller Updates *(Event Immutability & Idempotency Group: 1 of 3)*

*(Decisions I and A are queued separately after Decision D is resolved.)*

### 1. Current Behaviour (Verified Across Live Source & Tests)
- `src/achievement_tracker/events.py:48-70`: `record_event()` inserts into `achievement_events` with `ON CONFLICT (idempotency_key) DO NOTHING` and returns `(existing_id, False)` **without checking** whether `(game_id, event_type, source, canonical_json(payload))` matches the already-stored event.
- `tests/test_db.py:211-221`: `test_record_event_deduplicates_by_idempotency_key` inserts `payload={"n": 1}` and then `payload={"n": 2}` under the same `idempotency_key="abc"` and asserts `(first[0], False)`.
- Live codebase audit proved **five live caller surfaces** currently reuse an `idempotency_key` with legitimately evolving payloads:
  1. **`record_rule_matches()` (`rules.py:293-315` -> `unlocks.py:610-619`):** `observed_total_seconds` and `qualifying_sessions` grow after every new play session while reusing `rule:{scope_tag}:{rule.key}`.
  2. **`record_imported_achievements()` (`unlocks.py:444-451`):** Re-calls `record_event()` on every sync even when an achievement is already verified-unlocked, and lacks `account_id`/`device_id` key scoping.
  3. **Steam local cache vs. Steam online API (`steam_local.py:387` vs. `adapters/steam.py:1010, 1129`):** Both pass `adapter_id="steam"` (producing identical `import:steam:game:{gid}:{key}`) with different payloads (`{"steam_appid": aid, "source_method": "local_steam_cache"}` vs. `{"steam_appid": aid}`).
  4. **RetroAchievements (`adapters/retroachievements.py:118-123`):** Embeds mutable `"hardcore"` and `"points"` inside `payload` under `import:retroachievements:game:{gid}:ra_{id}` (changes on softcore->hardcore upgrade or RA point edits).
  5. **`record_manual_achievement()` (`unlocks.py:334-341`):** Embeds `clean_title` inside `payload` under `manual:{scope_tag}:{clean_key}` (exact duplicate-title behavior is Decision I next).

### 2. Available Options (Plain English)
- **Option D1 — Enforce Rev 11 Section 9.2 Strictly + Atomic Five-Caller Updates:**
  - In `events.py:record_event()`:
    - **Identical retry** (exact same `game_id`, `event_type`, `source`, and `canonical_json(payload)`, including reordered JSON keys like `{"b": 2, "a": 1}` vs. `{"a": 1, "b": 2}`): cleanly deduplicate and return `(existing_id, False)` leaving the stored row untouched.
    - **Conflicting retry** (same `idempotency_key` with ANY mismatch in `game_id`, `event_type`, `source`, or `canonical_json(payload)`): raise **`EventIdempotencyConflictError`** without modifying the stored row.
  - Update `tests/test_db.py:211-221` to verify both identical deduplication and `EventIdempotencyConflictError` on mismatch.
  - **Mandatory Atomic Ordering Rule:** Update all **five** live caller surfaces **strictly prior to or in the exact same atomic commit/phase** as enabling `EventIdempotencyConflictError` in `events.py` (closing Plan 11's Phase 3 vs. Phases 4–5 ordering gap): skip redundant `record_event()` calls when already verified-unlocked, freeze threshold-crossing rule evidence, differentiate `steam_local` vs. `steam` and multi-account keys, and emit distinct `:hardcore` event keys on RA mode upgrades.
- **Option D2 — Log a Warning Instead of Raising `EventIdempotencyConflictError`:**
  - Keep `ON CONFLICT DO NOTHING` returning `(existing_id, False)` on payload mismatch and only emit a log warning. *(Directly weakens Rev 11 Section 9.2.)*
- **Modify:** Specify custom idempotency rules or caller handling.
- **Reject / Defer:** Leave unresolved for now.

### 3. Data-Integrity, Migration, Recovery & Compatibility Implications
- **Data Integrity:** Option D1 catches real idempotency-key collisions loudly (preventing silent discarding of conflicting provenance or spoofing of connector events under recycled keys) while rolling back cleanly and leaving the original immutable `achievement_events` row untouched.
- **Migration & Recovery:** Zero impact on the v22->v23 schema migration (existing `achievement_events` rows already have unique `idempotency_key`s).
- **Compatibility:**
  - **Internal callers:** Zero breakage once all 5 live callers are updated atomically with (or before) activating `EventIdempotencyConflictError`. Without that atomic pairing, routine `evaluate_database()`, Steam local+online syncs, and RA softcore->hardcore syncs **would crash**.
  - **External plugins / TCP connectors:** Any third-party plugin (`plugins.py:353`) or external TCP connector sending a *different* payload under a previously used `idempotency_key` will receive an explicit `EventIdempotencyConflictError` instead of silent data loss (intended Rev 11 safety guarantee).

### 4. Technical Recommendation & Rationale *(Not Approved Yet)*
- **Recommended: Option D1 (Strict `EventIdempotencyConflictError` + Atomic Five-Caller Updates).**
- **Why:** Enforces Rev 11 Section 9.2 verbatim with zero weakening of event integrity, while the atomic 5-caller rule guarantees no intermediate broken phase and zero crashes on legitimate repeated syncs or rule evaluations.

### 5. Explicit Decision Required for Decision D
- [ ] **Approve Option D1 (Recommended)** — Enforce `EventIdempotencyConflictError` on mismatched retries, update `tests/test_db.py`, and require atomic updates to all 5 live caller surfaces before/alongside activation.
- [ ] **Approve Option D2** — Log a warning only instead of raising `EventIdempotencyConflictError` (weakens Rev 11 Section 9.2).
- [ ] **Modify** *(specify exact rules)*
- [ ] **Reject / Defer**

*(Next in queue after Decision D is resolved: **Decision I** — Duplicate Manual Achievement Retries When Title Changes, then **Decision A** — Event Immutability During Game Merges.)*
