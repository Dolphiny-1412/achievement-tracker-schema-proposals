# Schema v23 Proposal — Final Rev 9 (First-Class Accounts, Devices & Multi-History Archive)

> **Document Status:** Documentation-Only Technical Specification (Rev 9) — Ready for Separate Implementation Review  
> **Baseline Schema (Repository-Verified Read-Only):** Live SQLite Schema v22 (`001_initial.sql` through `022_game_ratings_and_notes.sql`; `PRAGMA user_version = 22`, untouched)  
> **Strict Verification Separation:**
> - **Repository-Verified Facts:** Inspected read-only from `src/achievement_tracker/migrations/001`–`022`, `db.py`, `timeutil.py`, `events.py`, `unlocks.py`, `playtime.py`, `game_saves.py`, `elden_ring_save.py`, and `.gitignore`.
> - **Design Verification:** All proposed DDL, triggers, formulas, algorithms, serialization contracts, and workflows are verified by static design analysis only.
> - **Executed Tests:** **NONE.** Every test in Section 11 is **PROPOSED — NOT RUN**. No source code, SQL migration, database, configuration, or test file was modified or executed.

---

## 0. Revision Summary (Rev 8 → Rev 9)

Rev 9 preserves the approved Schema v23 architecture from Rev 8 and resolves all eight technical findings identified during the Rev 8 review:
1. **Finding 1 (Master Lower-Bound Formula):** Replaced the invalid `(B_lo_sum - B_lo_max) + max(B_lo_max, U_lo_max)` formula with the exact measure-monotonic lower bound $T_{\text{lower}} = T_{\text{indep\_lo}} + \max(B_{\text{lo\_sum}}, U_{\text{lo\_max}})$ so an uncertain lineage overlapping multiple mutually independent bases (e.g., `B1=20h, B2=15h, U=22h`) produces `35.0h` rather than overstating `37.0h`.
2. **Finding 2 (Complete Impact-Report Digest `impact_digest_v2`):** Audited every field read by report generation, collision checks, workflows, and revalidation across all 10 affected tables (including `sessions.last_seen_at`, `game_platform_playtime.first_observed_seconds`/`save_fingerprint`/`synced_at`, `achievements.platform`/`ownership_origin`), formalized `canonical_mode_flags` and all 4 collision-tuple serializations, and bound confirmation to `"impact_digest_v2"`.
3. **Finding 3 (Genuine `achievement_events` Immutability):** Protected `achievement_events.game_id` with `achievement_events_game_id_guard`, permitting ONLY `non-NULL -> NULL` via parent game deletion (`ON DELETE SET NULL`) while rejecting `A -> B`, `NULL -> A`, and manual `A -> NULL` while the parent game exists.
4. **Finding 4 (Durable Achievement Ownership Origin):** Added immutable `achievements.ownership_origin IN ('account', 'standalone', 'legacy_unknown')` + 3 triggers + updated `achievements_identity` so detaching an account never misclassifies `game_connector`/`tracker_auto` account achievements into Standalone PC Archive, and ambiguous v22 records remain honestly `'legacy_unknown'`.
5. **Finding 5 (Complete FK-Safe Ordered Device Deletion Workflows):** Replaced the high-level summary with two explicit, SQL-ordered `BEGIN IMMEDIATE ... COMMIT` transactions (`detach_standalone` and `purge_standalone`) covering all 5 device-referencing tables under `PRAGMA foreign_keys = ON` and `ON DELETE RESTRICT`.
6. **Finding 6 (Canonical Timestamp Representation & Enforcement):** Enforced fixed-width 24-char UTC millisecond format `YYYY-MM-DDTHH:MM:SS.mmmZ` via application normalization, SQLite `CHECK`/trigger predicates, and explicit migration-time validation (normalizing parseable noncanonical offsets; failing closed on malformed or timezone-naive timestamps).
7. **Finding 7 (Conservative `auto_fresh` Classification):** Removed weak progression heuristics (`<= 120s` + multi-write growth) after repository inspection confirmed none of the 12 current built-in read-only file parsers extract an authoritative immutable creation-genesis timestamp; all 12 current file parsers now default conservatively to `'uncertain'` unless authoritative genesis provenance (e.g., connector `save_created` event) or `user_confirmed` exists.
8. **Finding 8 (SQLite Statement Completeness vs. Syntax Validation):** Corrected `sqlite3.complete_statement()` claims (completeness only, not syntax validation), added token-aware multi-statement-per-line splitting, and specified dry-run syntax/schema validation on a disposable `:memory:` v22 database prior to touching the user's real DB.

---

## 1. Product Model, Repository-Verified v22 Facts & Core Invariants

Schema v23 adds first-class **Account** and **Device** identities onto the existing canonical **Game** model without collapsing independent play histories or fabricating historical ownership.

### 1.1 Repository-Verified Live v22 Schema & Implementation Facts
Verified directly (read-only) from the live repository:
- **Live v22 tables (15 total, `001`–`022`):** `games`, `game_executables`, `game_aliases`, `game_external_ids`, `sessions`, `achievements`, `achievement_events`, `achievement_unlocks`, `achievement_hints`, `game_platform_playtime`, `game_runs`, `game_run_unlocks`, `game_collections`, `game_collection_items`, `friend_profiles`.
- **Verified `achievements.source` domain (`001_initial.sql`):** `CHECK (source IN ('platform_import', 'community', 'emulator', 'game_connector', 'tracker_auto', 'tracker_manual', 'unknown'))`. `'retroachievements'` is stored in `achievements.platform` (`004_metadata_and_platforms.sql`), not `achievements.source`.
- **Verified `achievement_events` schema & ingestion (`001_initial.sql`, `events.py`):**
  - `idempotency_key TEXT NOT NULL UNIQUE`, `game_id INTEGER REFERENCES games(id) ON DELETE SET NULL`, `event_type`, `source`, `payload TEXT NOT NULL DEFAULT '{}' CHECK (json_valid(payload))`, `occurred_at`, `received_at`.
  - Zero FKs on `achievement_events` reference `achievements` or `achievement_unlocks`. Reverse FK: `achievement_unlocks.event_id INTEGER REFERENCES achievement_events(id) ON DELETE SET NULL`.
  - Current `events.py:record_event()` uses `INSERT ... ON CONFLICT (idempotency_key) DO NOTHING` and returns `(existing_id, False)` without checking payload/field compatibility, and no immutability trigger exists in v22.
- **Verified `achievements` incoming child FKs:** `achievement_unlocks(achievement_id) ON DELETE CASCADE`, `achievement_hints(achievement_id) ON DELETE CASCADE`, `game_run_unlocks(achievement_id) ON DELETE CASCADE`.
- **Verified `game_platform_playtime` (`015_progress_and_playtime.sql`):** `PRIMARY KEY (game_id, platform)`, `game_id REFERENCES games(id) ON DELETE CASCADE`, **zero incoming child FKs, zero views, zero triggers** across all 22 migrations.
- **Verified `sessions` (`001_initial.sql`, `002_session_heartbeat.sql`):** `CHECK (ended_at IS NULL OR ended_at >= started_at)`, `CHECK ((ended_at IS NULL) = (end_reason IS NULL))`, `sessions_one_active_per_game UNIQUE(game_id) WHERE ended_at IS NULL`.
- **Verified `timeutil.py`:** `to_iso(dt)` produces fixed-width 24-char UTC millisecond timestamps (`YYYY-MM-DDTHH:MM:SS.mmmZ`), rejecting naive datetimes; however, `from_iso(text)` currently checks only `text.endswith("Z")` without enforcing fixed-width millisecond formatting.
- **Verified `game_saves.py` & `elden_ring_save.py`:** All 12 built-in save readers currently read save progress/playtime counters and OS `st_mtime`; **none** currently extract an authoritative immutable real-world creation-genesis timestamp proving zero-origin save creation.
- **Verified `db.py`:** `connect()` sets `isolation_level=None`, `PRAGMA foreign_keys = ON`, `PRAGMA busy_timeout = 30000`, `PRAGMA journal_mode = WAL`; `_apply()` currently runs migrations via `conn.executescript()`.
- **Verified `.gitignore`:** Line 24 excludes `backups/`; lines 25–28 exclude `*.db`, `*.db-journal`, `*.db-wal`, `*.db-shm`.

### 1.2 Preserved Architectural Invariants & Ownership-Origin Trophy Vault Classification (Finding 4)
1. **Canonical Game Identity (`games`):** One canonical game row across platforms, accounts, and devices.
2. **Independent Account & Device Dimensions:** Account (`accounts`) and Device (`devices`) are independent nullable dimensions; standalone `.exe` games never receive a synthetic launcher account.
3. **Zero Fabrication:** Never invent missing historical `account_id`, `device_id`, `lineage_id`, `ownership_origin`, coverage watermarks, or overlap relationships.
4. **Durable Achievement Ownership Origin (`achievements.ownership_origin` — Finding 4):**
   - Every achievement carries an immutable `ownership_origin IN ('account', 'standalone', 'legacy_unknown')`.
   - **New post-v23 records:** Account-owned inserts MUST set `ownership_origin = 'account'` (with `account_id IS NOT NULL, device_id IS NULL`); standalone inserts MUST set `ownership_origin = 'standalone'` (with `account_id IS NULL`). Inserting `'legacy_unknown'` post-v23 is forbidden by trigger.
   - **Migration backfill of v22 records (Zero Fabrication for Ambiguous Rows):**
     - `source = 'platform_import'` OR `(source = 'emulator' AND lower(coalesce(platform, '')) = 'retroachievements')` → unambiguously originated from an online platform account → backfilled to `ownership_origin = 'account'`.
     - `source = 'emulator' AND lower(coalesce(platform, '')) IN ('shadps4', 'rpcs3')` → unambiguously local offline console emulators with no platform account → backfilled to `ownership_origin = 'standalone'`.
     - All remaining v22 rows (`game_connector`, `tracker_manual`, `tracker_auto`, `community`, `unknown`, and unspecified `emulator`) → origin between account-linked play vs. standalone copy cannot be proven from v22 alone → remain honestly **`ownership_origin = 'legacy_unknown'`**!
   - **Account Detachment (`account_id: A -> NULL`):** Preserves `ownership_origin = 'account'` permanently — detaching an account **never** reclassifies `game_connector`, `tracker_auto`, or any other account-originated achievement into **Standalone PC Archive**.
5. **Strict Provenance-Driven Trophy Vault Classification:**

| Vault Bucket | Authoritative SQL Classification (Mutually Exclusive & Exhaustive) | Examples |
|---|---|---|
| **Account Vaults** | `achievements.account_id IS NOT NULL` *(always `ownership_origin = 'account'`)* | Active/archived Steam, PSN, Xbox, RetroAchievements, HoYoLAB, GOG, Epic, Valorant accounts |
| **Unassigned Platform / Detached Account Records** | `achievements.account_id IS NULL AND achievements.ownership_origin = 'account'` | (a) Legacy v22 `platform_import`/RA records before account linking, AND (b) **any** achievement detached from an account regardless of `source` (`platform_import`, `game_connector`, `tracker_auto`, etc.) |
| **Standalone PC Archive** | `achievements.account_id IS NULL AND achievements.ownership_origin = 'standalone'` | Confirmed post-v23 standalone `.exe`, local save-tracker, manual, and local shadPS4/RPCS3 records |
| **Legacy Unverified Origin (Shown Separately / Explicitly Badged Inside Archive)** | `achievements.account_id IS NULL AND achievements.ownership_origin = 'legacy_unknown'` | Ambiguous pre-v23 `game_connector`, `tracker_manual`, `tracker_auto`, `community`, `unknown` rows — displayed with an explicit *Legacy / Unverified Origin* badge, never silently claimed as confirmed standalone or account-owned |

6. **Achievement vs. Unlock Device Provenance Split:**
   - `ownership_origin = 'account'` **always** implies `achievements.device_id IS NULL` (even after account detachment!).
   - `achievements.device_id` scopes per-PC progress histories only when `ownership_origin != 'account'` and `account_id IS NULL`.
   - `achievement_unlocks.device_id` records where an unlock was observed/earned (nullable when unknown).

---

## 2. Complete Proposed SQL DDL (`migrations/023_accounts_and_devices.sql`)

> **Design specification only — NOT created or executed.** Parsed with a token-aware SQLite splitter, dry-run validated on a disposable `:memory:` v22 DB (Section 10.2), and executed sequentially via `conn.execute(stmt)` inside one Python-managed `BEGIN IMMEDIATE ... COMMIT` transaction under `PRAGMA foreign_keys = ON`.

### 2.1 Canonical UTC Millisecond Timestamp Predicate (Finding 6)
All new v23 timestamp columns and post-v23 `sessions` writes enforce fixed-width 24-character UTC millisecond format **`YYYY-MM-DDTHH:MM:SS.mmmZ`** (`length(col) = 24`, exact `GLOB` mask, valid month `01..12`, day `01..31`, hour `00..23`), guaranteeing that SQLite lexicographical text ordering equals exact chronological ordering. Application-side `timeutil.py` additionally validates exact calendar dates (rejecting e.g. Feb 30, missing milliseconds, >3 fractional digits, and naive timestamps without timezone).

```sql
-- ============================================================================
-- 023_accounts_and_devices.sql (DESIGN SPECIFICATION — NOT CREATED OR APPLIED)
-- ============================================================================

-- 1. First-class Account identities (supports multiple accounts per platform)
CREATE TABLE accounts (
    id                    INTEGER PRIMARY KEY,
    account_uid           TEXT NOT NULL UNIQUE CHECK (length(trim(account_uid)) > 0),
    platform              TEXT NOT NULL CHECK (platform IN (
                              'steam', 'psn', 'xbox', 'retroachievements',
                              'gog', 'epic', 'hoyolab', 'valorant',
                              'shadps4', 'rpcs3', 'other'
                          )),
    external_account_id   TEXT,
    identity_state        TEXT NOT NULL DEFAULT 'unverified' CHECK (identity_state IN (
                              'unverified',      -- Bootstrapped from legacy creds/labels or manual entry
                              'local_detected',  -- External ID read from local client files (no cloud check yet)
                              'verified'         -- External ID confirmed by an authenticated platform API response
                          )),
    display_name          TEXT NOT NULL CHECK (length(trim(display_name)) > 0),
    handle                TEXT,
    credential_namespace  TEXT UNIQUE,
    is_default            INTEGER NOT NULL DEFAULT 0 CHECK (is_default IN (0, 1)),
    status                TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'disconnected', 'archived')),
    created_at            TEXT NOT NULL CHECK (
                              length(created_at) = 24
                              AND created_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
                              AND substr(created_at, 6, 2) BETWEEN '01' AND '12'
                              AND substr(created_at, 9, 2) BETWEEN '01' AND '31'
                              AND substr(created_at, 12, 2) BETWEEN '00' AND '23'
                          ),
    last_synced_at        TEXT CHECK (
                              last_synced_at IS NULL OR (
                                  length(last_synced_at) = 24
                                  AND last_synced_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
                                  AND substr(last_synced_at, 6, 2) BETWEEN '01' AND '12'
                                  AND substr(last_synced_at, 9, 2) BETWEEN '01' AND '31'
                                  AND substr(last_synced_at, 12, 2) BETWEEN '00' AND '23'
                              )
                          ),
    archived_at           TEXT CHECK (
                              archived_at IS NULL OR (
                                  length(archived_at) = 24
                                  AND archived_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
                                  AND substr(archived_at, 6, 2) BETWEEN '01' AND '12'
                                  AND substr(archived_at, 9, 2) BETWEEN '01' AND '31'
                                  AND substr(archived_at, 12, 2) BETWEEN '00' AND '23'
                              )
                          ),

    -- Strict biconditional identity-state constraint
    CHECK (
        (identity_state = 'unverified' AND external_account_id IS NULL)
        OR
        (identity_state IN ('local_detected', 'verified')
         AND external_account_id IS NOT NULL
         AND length(trim(external_account_id)) > 0)
    )
);

CREATE UNIQUE INDEX accounts_platform_external
    ON accounts(platform, external_account_id)
    WHERE external_account_id IS NOT NULL;

CREATE UNIQUE INDEX accounts_one_default_per_platform
    ON accounts(platform)
    WHERE is_default = 1;

CREATE TABLE account_games (
    account_id     INTEGER NOT NULL REFERENCES accounts(id) ON DELETE RESTRICT,
    game_id        INTEGER NOT NULL REFERENCES games(id)    ON DELETE CASCADE,
    first_seen_at  TEXT NOT NULL CHECK (
                       length(first_seen_at) = 24
                       AND first_seen_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
                       AND substr(first_seen_at, 6, 2) BETWEEN '01' AND '12'
                       AND substr(first_seen_at, 9, 2) BETWEEN '01' AND '31'
                       AND substr(first_seen_at, 12, 2) BETWEEN '00' AND '23'
                   ),
    last_synced_at TEXT NOT NULL CHECK (
                       length(last_synced_at) = 24
                       AND last_synced_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
                       AND substr(last_synced_at, 6, 2) BETWEEN '01' AND '12'
                       AND substr(last_synced_at, 9, 2) BETWEEN '01' AND '31'
                       AND substr(last_synced_at, 12, 2) BETWEEN '00' AND '23'
                   ),
    PRIMARY KEY (account_id, game_id)
);
CREATE INDEX account_games_game ON account_games(game_id);

-- 2. First-class Device identities (random per-PC UUIDv4; zero hardware IDs)
CREATE TABLE devices (
    id           INTEGER PRIMARY KEY,
    device_uid   TEXT NOT NULL UNIQUE CHECK (length(trim(device_uid)) > 0),
    kind         TEXT NOT NULL CHECK (kind IN (
                     'pc', 'ps5', 'ps4', 'ps3', 'psvita',
                     'xbox', 'switch', 'steam_deck', 'mobile', 'retro', 'other'
                 )),
    label        TEXT NOT NULL CHECK (length(trim(label)) > 0),
    status       TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'archived')),
    created_at   TEXT NOT NULL CHECK (
                     length(created_at) = 24
                     AND created_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
                     AND substr(created_at, 6, 2) BETWEEN '01' AND '12'
                     AND substr(created_at, 9, 2) BETWEEN '01' AND '31'
                     AND substr(created_at, 12, 2) BETWEEN '00' AND '23'
                 ),
    last_seen_at TEXT CHECK (
                     last_seen_at IS NULL OR (
                         length(last_seen_at) = 24
                         AND last_seen_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
                         AND substr(last_seen_at, 6, 2) BETWEEN '01' AND '12'
                         AND substr(last_seen_at, 9, 2) BETWEEN '01' AND '31'
                         AND substr(last_seen_at, 12, 2) BETWEEN '00' AND '23'
                     )
                 ),
    archived_at  TEXT CHECK (
                     archived_at IS NULL OR (
                         length(archived_at) = 24
                         AND archived_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
                         AND substr(archived_at, 6, 2) BETWEEN '01' AND '12'
                         AND substr(archived_at, 9, 2) BETWEEN '01' AND '31'
                         AND substr(archived_at, 12, 2) BETWEEN '00' AND '23'
                     )
                 )
);

-- 3. Extend achievements with account_id, device_id, and durable ownership_origin (Finding 4)
ALTER TABLE achievements ADD COLUMN account_id       INTEGER REFERENCES accounts(id) ON DELETE RESTRICT;
ALTER TABLE achievements ADD COLUMN device_id        INTEGER REFERENCES devices(id)  ON DELETE RESTRICT;
ALTER TABLE achievements ADD COLUMN ownership_origin TEXT NOT NULL DEFAULT 'legacy_unknown'
    CHECK (ownership_origin IN ('account', 'standalone', 'legacy_unknown'));

-- Conservative backfill of ONLY unambiguous v22 records BEFORE creating immutability triggers.
-- Ambiguous v22 rows (game_connector, tracker_manual, tracker_auto, community, unknown,
-- unspecified emulator) remain honestly 'legacy_unknown' (zero fabrication!).
UPDATE achievements
SET ownership_origin = 'account'
WHERE source = 'platform_import'
   OR (source = 'emulator' AND lower(coalesce(platform, '')) = 'retroachievements');

UPDATE achievements
SET ownership_origin = 'standalone'
WHERE source = 'emulator'
  AND lower(coalesce(platform, '')) IN ('shadps4', 'rpcs3');

-- Post-v23 insert guard: reject 'legacy_unknown' and enforce exact initial ownership invariants
CREATE TRIGGER achievements_ownership_origin_insert
BEFORE INSERT ON achievements
WHEN NEW.ownership_origin = 'legacy_unknown'
  OR (NEW.ownership_origin = 'account' AND (NEW.account_id IS NULL OR NEW.device_id IS NOT NULL))
  OR (NEW.ownership_origin = 'standalone' AND NEW.account_id IS NOT NULL)
BEGIN
    SELECT RAISE(ABORT, 'invalid achievements.ownership_origin or account_id/device_id combination on insert');
END;

-- Immutability of ownership_origin (Account Detach and Device Delete NEVER change origin!)
CREATE TRIGGER achievements_ownership_origin_immutable
BEFORE UPDATE OF ownership_origin ON achievements
WHEN NEW.ownership_origin != OLD.ownership_origin
BEGIN
    SELECT RAISE(ABORT, 'achievements.ownership_origin is immutable');
END;

-- Ownership-update guard (allows Account Detach account_id -> NULL, linking account to unassigned
-- ownership_origin='account', and Device Delete device_id -> NULL, while blocking cross-origin corruption)
CREATE TRIGGER achievements_ownership_update_guard
BEFORE UPDATE OF account_id, device_id ON achievements
WHEN (NEW.account_id IS NOT NULL AND NEW.device_id IS NOT NULL)
  OR (NEW.ownership_origin = 'account' AND NEW.device_id IS NOT NULL)
  OR (NEW.ownership_origin = 'standalone' AND NEW.account_id IS NOT NULL)
  OR (NEW.ownership_origin = 'legacy_unknown' AND NEW.account_id IS NOT NULL)
BEGIN
    SELECT RAISE(ABORT, 'achievements ownership update violates ownership_origin invariant');
END;

DROP INDEX achievements_identity;
CREATE UNIQUE INDEX achievements_identity
    ON achievements(
        ifnull(game_id, 0),
        source,
        ownership_origin,
        ifnull(account_id, 0),
        ifnull(device_id, 0),
        key
    );
CREATE INDEX achievements_account ON achievements(account_id) WHERE account_id IS NOT NULL;
CREATE INDEX achievements_device  ON achievements(device_id)  WHERE device_id IS NOT NULL;
CREATE INDEX achievements_origin  ON achievements(ownership_origin, account_id);

ALTER TABLE achievement_unlocks ADD COLUMN device_id INTEGER REFERENCES devices(id) ON DELETE RESTRICT;
CREATE INDEX achievement_unlocks_device ON achievement_unlocks(device_id) WHERE device_id IS NOT NULL;

-- 3b. Genuine achievement_events immutability (Finding 3):
--     Blocks all mutation of historical fields AND blocks arbitrary game_id reassignment,
--     permitting ONLY non-NULL -> NULL when the parent game row has been deleted (ON DELETE SET NULL).
CREATE TRIGGER achievement_events_immutable_fields
BEFORE UPDATE OF idempotency_key, event_type, source, payload, occurred_at, received_at ON achievement_events
BEGIN
    SELECT RAISE(ABORT, 'achievement_events historical fields are immutable');
END;

CREATE TRIGGER achievement_events_game_id_guard
BEFORE UPDATE OF game_id ON achievement_events
WHEN NEW.game_id IS NOT NULL
  OR (OLD.game_id IS NOT NULL AND EXISTS (SELECT 1 FROM games WHERE id = OLD.game_id))
BEGIN
    SELECT RAISE(ABORT, 'achievement_events.game_id cannot be reassigned and may only become NULL via parent game deletion');
END;

-- 4. Extend sessions with immutable origin_scope + canonical UTC timestamp guards (Findings 4 & 6)
ALTER TABLE sessions ADD COLUMN device_id    INTEGER REFERENCES devices(id)  ON DELETE RESTRICT;
ALTER TABLE sessions ADD COLUMN account_id   INTEGER REFERENCES accounts(id) ON DELETE RESTRICT;
ALTER TABLE sessions ADD COLUMN origin_scope TEXT NOT NULL DEFAULT 'legacy_pre_v23'
    CHECK (origin_scope IN ('legacy_pre_v23', 'account', 'standalone'));

CREATE TRIGGER sessions_origin_scope_insert
BEFORE INSERT ON sessions
WHEN NEW.origin_scope = 'legacy_pre_v23'
  OR (NEW.origin_scope = 'account' AND NEW.account_id IS NULL)
  OR (NEW.origin_scope = 'standalone' AND NEW.account_id IS NOT NULL)
BEGIN
    SELECT RAISE(ABORT, 'invalid sessions.origin_scope or initial account_id ownership on insert');
END;

CREATE TRIGGER sessions_origin_scope_immutable
BEFORE UPDATE OF origin_scope ON sessions
WHEN NEW.origin_scope != OLD.origin_scope
BEGIN
    SELECT RAISE(ABORT, 'sessions.origin_scope is immutable');
END;

CREATE TRIGGER sessions_origin_scope_update_guard
BEFORE UPDATE OF account_id, device_id ON sessions
WHEN (NEW.origin_scope = 'legacy_pre_v23' AND (NEW.account_id IS NOT NULL OR NEW.device_id IS NOT NULL))
  OR (NEW.origin_scope = 'standalone' AND NEW.account_id IS NOT NULL)
BEGIN
    SELECT RAISE(ABORT, 'sessions ownership update violates origin_scope invariant');
END;

-- Canonical UTC millisecond timestamp guard on all post-v23 session inserts & updates (Finding 6)
CREATE TRIGGER sessions_canonical_timestamps_insert
BEFORE INSERT ON sessions
WHEN NOT (
         length(NEW.started_at) = 24
         AND NEW.started_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
         AND substr(NEW.started_at, 6, 2) BETWEEN '01' AND '12'
         AND substr(NEW.started_at, 9, 2) BETWEEN '01' AND '31'
         AND substr(NEW.started_at, 12, 2) BETWEEN '00' AND '23'
     )
  OR (NEW.ended_at IS NOT NULL AND NOT (
         length(NEW.ended_at) = 24
         AND NEW.ended_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
         AND substr(NEW.ended_at, 6, 2) BETWEEN '01' AND '12'
         AND substr(NEW.ended_at, 9, 2) BETWEEN '01' AND '31'
         AND substr(NEW.ended_at, 12, 2) BETWEEN '00' AND '23'
     ))
  OR (NEW.last_seen_at IS NOT NULL AND NOT (
         length(NEW.last_seen_at) = 24
         AND NEW.last_seen_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
         AND substr(NEW.last_seen_at, 6, 2) BETWEEN '01' AND '12'
         AND substr(NEW.last_seen_at, 9, 2) BETWEEN '01' AND '31'
         AND substr(NEW.last_seen_at, 12, 2) BETWEEN '00' AND '23'
     ))
BEGIN
    SELECT RAISE(ABORT, 'sessions timestamps must use canonical UTC millisecond format YYYY-MM-DDTHH:MM:SS.mmmZ');
END;

CREATE TRIGGER sessions_canonical_timestamps_update
BEFORE UPDATE OF started_at, ended_at, last_seen_at ON sessions
WHEN NOT (
         length(NEW.started_at) = 24
         AND NEW.started_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
         AND substr(NEW.started_at, 6, 2) BETWEEN '01' AND '12'
         AND substr(NEW.started_at, 9, 2) BETWEEN '01' AND '31'
         AND substr(NEW.started_at, 12, 2) BETWEEN '00' AND '23'
     )
  OR (NEW.ended_at IS NOT NULL AND NOT (
         length(NEW.ended_at) = 24
         AND NEW.ended_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
         AND substr(NEW.ended_at, 6, 2) BETWEEN '01' AND '12'
         AND substr(NEW.ended_at, 9, 2) BETWEEN '01' AND '31'
         AND substr(NEW.ended_at, 12, 2) BETWEEN '00' AND '23'
     ))
  OR (NEW.last_seen_at IS NOT NULL AND NOT (
         length(NEW.last_seen_at) = 24
         AND NEW.last_seen_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
         AND substr(NEW.last_seen_at, 6, 2) BETWEEN '01' AND '12'
         AND substr(NEW.last_seen_at, 9, 2) BETWEEN '01' AND '31'
         AND substr(NEW.last_seen_at, 12, 2) BETWEEN '00' AND '23'
     ))
BEGIN
    SELECT RAISE(ABORT, 'sessions timestamps must use canonical UTC millisecond format YYYY-MM-DDTHH:MM:SS.mmmZ');
END;

CREATE INDEX sessions_device       ON sessions(device_id)  WHERE device_id IS NOT NULL;
CREATE INDEX sessions_account      ON sessions(account_id) WHERE account_id IS NOT NULL;
CREATE INDEX sessions_origin_scope ON sessions(game_id, origin_scope);

ALTER TABLE game_runs ADD COLUMN account_id INTEGER REFERENCES accounts(id) ON DELETE RESTRICT;
ALTER TABLE game_runs ADD COLUMN device_id  INTEGER REFERENCES devices(id)  ON DELETE RESTRICT;

-- 5. Rebuild game_platform_playtime (verified 0 incoming FKs, 0 views, 0 triggers;
--    enforces canonical UTC millisecond timestamps on all 4 timestamp columns)
CREATE TABLE game_platform_playtime_v23 (
    id                      INTEGER PRIMARY KEY,
    game_id                 INTEGER NOT NULL REFERENCES games(id)    ON DELETE CASCADE,
    platform                TEXT NOT NULL CHECK (length(trim(platform)) > 0),
    account_id              INTEGER          REFERENCES accounts(id) ON DELETE RESTRICT,
    device_id               INTEGER          REFERENCES devices(id)  ON DELETE RESTRICT,
    playtime_seconds        REAL NOT NULL DEFAULT 0 CHECK (playtime_seconds >= 0),
    synced_at               TEXT NOT NULL CHECK (
                                length(synced_at) = 24
                                AND synced_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
                                AND substr(synced_at, 6, 2) BETWEEN '01' AND '12'
                                AND substr(synced_at, 9, 2) BETWEEN '01' AND '31'
                                AND substr(synced_at, 12, 2) BETWEEN '00' AND '23'
                            ),
    counter_covered_until   TEXT CHECK (
                                counter_covered_until IS NULL OR (
                                    length(counter_covered_until) = 24
                                    AND counter_covered_until GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
                                    AND substr(counter_covered_until, 6, 2) BETWEEN '01' AND '12'
                                    AND substr(counter_covered_until, 9, 2) BETWEEN '01' AND '31'
                                    AND substr(counter_covered_until, 12, 2) BETWEEN '00' AND '23'
                                )
                            ),
    exact_covered_until     TEXT CHECK (
                                exact_covered_until IS NULL OR (
                                    length(exact_covered_until) = 24
                                    AND exact_covered_until GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
                                    AND substr(exact_covered_until, 6, 2) BETWEEN '01' AND '12'
                                    AND substr(exact_covered_until, 9, 2) BETWEEN '01' AND '31'
                                    AND substr(exact_covered_until, 12, 2) BETWEEN '00' AND '23'
                                )
                            ),
    coverage_mode           TEXT NOT NULL DEFAULT 'unknown' CHECK (coverage_mode IN (
                                'exact', 'inferred_delta', 'unknown'
                            )),
    lineage_id              TEXT CHECK (lineage_id IS NULL OR length(trim(lineage_id)) > 0),
    lineage_confidence      TEXT CHECK (lineage_confidence IS NULL OR lineage_confidence IN (
                                'auto_fresh', 'auto_fingerprint', 'user_confirmed', 'uncertain'
                            )),
    first_observed_seconds  REAL CHECK (
                                first_observed_seconds IS NULL
                                OR (first_observed_seconds >= 0 AND first_observed_seconds <= playtime_seconds)
                            ),
    save_fingerprint        TEXT CHECK (save_fingerprint IS NULL OR length(trim(save_fingerprint)) > 0),
    superseded_at           TEXT CHECK (
                                superseded_at IS NULL OR (
                                    length(superseded_at) = 24
                                    AND superseded_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
                                    AND substr(superseded_at, 6, 2) BETWEEN '01' AND '12'
                                    AND substr(superseded_at, 9, 2) BETWEEN '01' AND '31'
                                    AND substr(superseded_at, 12, 2) BETWEEN '00' AND '23'
                                )
                            ),
    lineage_seq             INTEGER CHECK (lineage_seq IS NULL OR lineage_seq >= 1),

    -- Strict 3-way coverage watermark invariant (explicitly NULL-safe)
    CHECK (
        (coverage_mode = 'unknown'
         AND counter_covered_until IS NULL
         AND exact_covered_until IS NULL)
        OR
        (coverage_mode = 'inferred_delta'
         AND counter_covered_until IS NOT NULL
         AND (exact_covered_until IS NULL OR exact_covered_until <= counter_covered_until))
        OR
        (coverage_mode = 'exact'
         AND counter_covered_until IS NOT NULL
         AND exact_covered_until = counter_covered_until)
    ),

    CHECK ((lineage_id IS NULL) = (lineage_confidence IS NULL)),
    CHECK (
        lineage_confidence IS NULL
        OR lineage_confidence != 'auto_fingerprint'
        OR save_fingerprint IS NOT NULL
    ),
    CHECK (
        (
            platform != 'save'
            AND lineage_id IS NULL
            AND lineage_confidence IS NULL
            AND first_observed_seconds IS NULL
            AND save_fingerprint IS NULL
            AND superseded_at IS NULL
            AND lineage_seq IS NULL
        )
        OR
        (
            platform = 'save'
            AND account_id IS NULL
            AND (
                (
                    device_id IS NULL
                    AND lineage_id IS NULL
                    AND lineage_confidence IS NULL
                    AND first_observed_seconds IS NULL
                    AND save_fingerprint IS NULL
                    AND superseded_at IS NULL
                    AND lineage_seq IS NULL
                )
                OR
                (
                    device_id IS NOT NULL
                    AND lineage_id IS NOT NULL
                    AND lineage_confidence IS NOT NULL
                    AND first_observed_seconds IS NOT NULL
                    AND lineage_seq IS NOT NULL
                )
            )
        )
    )
);

-- Lossless v22 -> v23 copy (synced_at pre-validated/normalized in Migration Step 7b;
-- counter_covered_until and exact_covered_until are NULL with coverage_mode = 'unknown')
INSERT INTO game_platform_playtime_v23 (
    game_id, platform, account_id, device_id,
    playtime_seconds, synced_at, counter_covered_until, exact_covered_until, coverage_mode
)
SELECT
    game_id, platform, NULL, NULL,
    playtime_seconds, synced_at, NULL, NULL, 'unknown'
FROM game_platform_playtime;

DROP TABLE game_platform_playtime;
ALTER TABLE game_platform_playtime_v23 RENAME TO game_platform_playtime;

CREATE TRIGGER game_platform_playtime_watermarks_monotonic
BEFORE UPDATE OF counter_covered_until, exact_covered_until ON game_platform_playtime
WHEN (OLD.counter_covered_until IS NOT NULL
      AND (NEW.counter_covered_until IS NULL OR NEW.counter_covered_until < OLD.counter_covered_until))
  OR (OLD.exact_covered_until IS NOT NULL
      AND (NEW.exact_covered_until IS NULL OR NEW.exact_covered_until < OLD.exact_covered_until))
BEGIN
    SELECT RAISE(ABORT, 'coverage watermarks are strictly monotonic and cannot move backwards');
END;

CREATE UNIQUE INDEX game_platform_playtime_identity
    ON game_platform_playtime(
        game_id,
        platform,
        ifnull(account_id, 0),
        ifnull(device_id, 0),
        ifnull(lineage_id, ''),
        ifnull(lineage_seq, 0)
    );

CREATE UNIQUE INDEX game_platform_playtime_one_active_save_per_device
    ON game_platform_playtime(game_id, device_id)
    WHERE platform = 'save' AND device_id IS NOT NULL AND superseded_at IS NULL;

CREATE UNIQUE INDEX game_platform_playtime_save_seq
    ON game_platform_playtime(game_id, device_id, lineage_seq)
    WHERE platform = 'save' AND device_id IS NOT NULL;

CREATE INDEX game_platform_playtime_account ON game_platform_playtime(account_id) WHERE account_id IS NOT NULL;
CREATE INDEX game_platform_playtime_device  ON game_platform_playtime(device_id)  WHERE device_id IS NOT NULL;
CREATE INDEX game_platform_playtime_lineage ON game_platform_playtime(game_id, lineage_id) WHERE lineage_id IS NOT NULL;
```

---

## 3. Account Identity Verification, Reconciliation & Credential Namespacing

1. **Unverified Bootstrap:** Legacy v22 credentials or provider labels may bootstrap an `accounts` row (`identity_state = 'unverified'`, `external_account_id = NULL`, `is_default = 1`). Never marked `'verified'` until an authenticated API response confirms the external ID; historical v22 records are never backfilled onto bootstrapped accounts.
2. **Exact Authenticated Sync Reconciliation:** Verified external ID `E` owned by verified account `B != A`, or `A` already owning `external_account_id != E` → **HARD REFUSE (`AccountIdentityConflictError`)**. Unverified `A` (`external_account_id IS NULL`) reconciles in-place if no owner exists, or binds onto a keyless `local_detected` row `L` matching exact API-verified `E` if `A` holds zero rows (else prompt explicit user confirmation).
3. **Zero-Heuristic Steam Offline Discovery (`loginusers.vdf`):** Exact `external_account_id = SteamID64` matches directly; otherwise **NEVER** auto-link by `PersonaName` or `"Steam"`. Create a separate keyless `local_detected` row and show a non-blocking *Confirm Account Link* prompt.
4. **Credential Namespacing:** OS Credential Manager keys use `AchievementTracker:acct:<credential_namespace>:<secret_name>` with read-fallback to legacy `AchievementTracker:<provider>:<secret_name>` for the default migrated account. Zero secrets in SQLite, exports, Friend Snapshots, logs, or Git.

---

## 4. Privacy-First Per-PC Device Identification

- **No `MachineGuid` or `COMPUTERNAME` Derivation:** Random UUIDv4 stored locally on each host PC at `%LOCALAPPDATA%\AchievementTracker\local_device_id.json` (`{"device_uid": "<uuid4>", "created_at": "<canonical_UTC_ms>"}`).
- **Portable USB Mode:** Because `local_device_id.json` stays on each host PC, moving a Portable USB drive across PCs automatically records distinct stable `device_id`s in the shared portable SQLite DB.
- **Unknown Device Mode:** If `local_device_id.json` is unwritable, runs honestly with `device_id = NULL` (with `origin_scope = 'standalone'` or `'account'` — never `'legacy_pre_v23'`), with an explicit UI indicator.
- **OS Reinstall Recovery:** Settings → *This Device → Link to Existing PC* re-binds `local_device_id.json` under explicit user confirmation.

---

## 5. Immutable Session Provenance & Standardized Half-Open Interval Semantics

### 5.1 Standardized Half-Open Interval Convention `[start, end)` & Canonical Timestamp Enforcement (Finding 6)
- Every timestamp stored or compared MUST be canonical 24-char UTC milliseconds: `YYYY-MM-DDTHH:MM:SS.mmmZ`.
- **Application-side validation (`timeutil.py`):** Introduce `parse_canonical_utc_ms(text)` (enforcing exact regex `^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}\.\d{3}Z$` + real calendar date via `datetime.fromisoformat`, rejecting naive strings, non-UTC offsets, missing milliseconds, >3 fractional digits, and invalid dates like `2026-02-30`). All inbound timestamps with explicit timezone offsets (e.g., `+02:00`) MUST be converted to UTC and truncated to milliseconds via `to_iso()` before SQLite writes.
- **Migration-time validation of existing v22 timestamps:** Before rebuilding `game_platform_playtime` and installing `sessions` triggers:
  - Inspect every `game_platform_playtime.synced_at` and `sessions.(started_at, ended_at, last_seen_at)`.
  - Parseable noncanonical ISO-8601 timestamps **with explicit UTC or numeric timezone offset** (e.g., `2026-12-20T10:00:00Z` or `2026-12-20T12:00:00+02:00`) are deterministically normalized to canonical `YYYY-MM-DDTHH:MM:SS.mmmZ` inside the migration transaction (preserving exact instant).
  - Truly malformed or **timezone-naive** historical timestamps (e.g., `2026-12-20 10:00:00` or `invalid`) **ABORT migration fail-closed** before modifying the DB, listing exact `(table, row_id, column, raw_value)` so no timezone is ever guessed!
- **Half-open intervals `[start, end)`:**
  - Closed session: `[started_at, ended_at)`. Active session (`ended_at IS NULL`): `[started_at, max(last_seen_at, started_at))`. Zero-duration (`stop_at == started_at`): `[t, t) = ∅` (`0.0s`).
  - Interval union $U(S)$ merges `[s, e)` whenever $s_{\text{next}} \le e_{\text{cur}}$; $U_{\text{after}}(S, t)$ clips to `[t, +∞)` (or returns $U(S)$ when $t = \text{NULL}$); $U_{\text{window}}(S, a, b)$ clips to `[a, b)`.
  - Boundary crossing: `[s, e)` crossing `t_sup` partitions into `[s, t_sup) ⊔ [t_sup, e)` with zero overlap and zero lost milliseconds.

### 5.2 Complete 5-Category Session Provenance & Authoritative SQL Queries (Q1–Q5)
- **Q1 (`origin_scope = 'legacy_pre_v23'`, `account_id IS NULL, device_id IS NULL`):** Historical v22 sessions → enters $\mathcal{H}_{\text{pool}}$.
- **Q2 (`origin_scope = 'account' AND account_id = :A`):** Active account sessions → reconciled inside Account `A`'s platform counter bounds (Section 8).
- **Q3 (`origin_scope = 'account' AND account_id IS NULL`):** Detached account sessions → NEVER enters standalone saves or `'legacy_pre_v23'`; enters $\mathcal{H}_{\text{pool}}$ if unassigned detached PC launcher rows exist, else $T_{\text{indep}}$ (e.g., after Account Purge).
- **Q4 (`origin_scope = 'standalone' AND device_id = :D`):** Device-scoped post-v23 standalone sessions → attributed strictly to device `D`'s save windows `[w_start, w_end)` (or $T_{\text{indep}}$ if `D` has no save rows).
- **Q5 (`origin_scope = 'standalone' AND device_id IS NULL`):** Unknown-device (Kiosk) or device-deleted post-v23 standalone sessions → NEVER enters `'legacy_pre_v23'`; reconciled with unknown-device `save` row if present, else $T_{\text{indep}}$.

---

## 6. Corrected Playtime Reconciliation & Conservative Lower-Bound Model (Finding 1)

### 6.1 Strictly Disjoint Source Partitioning (Known Overlap vs. Possible Overlap vs. Proven Independence)
Every playtime source for canonical game `G` is assigned to **exactly one** of three disjoint buckets:
1. **Proven Independent Sources ($\mathcal{C}_{\text{indep}}$ → $[T_{\text{indep\_lo}}, T_{\text{indep\_hi}}]$):** Pairwise disjoint from every other source in $\mathcal{C}_{\text{indep}}$, $\mathcal{B}_{\text{indep}}$, and $\mathcal{L}_{\text{unc}}$. Includes console/remote platforms ($\mathcal{P}_{\text{remote}}$), non-save post-v23 standalone devices, Q5 unscoped standalone sessions (when no unknown-device save overlaps), Q3 detached account sessions (when no unassigned detached PC row overlaps), confirmed separate save lineages (`user_confirmed` separate or authoritative `auto_fresh` provably disjoint from $\mathcal{B}_{\text{indep}} \cup \mathcal{L}_{\text{unc}}$), and per-platform PC launcher totals $[\max(A_{\text{lo}}(P), L_{\text{pc}}(P)), \max(A_{\text{hi}}(P), L_{\text{pc}}(P))]$ ONLY when no `legacy_pre_v23` sessions or detached account rows can overlap them.
2. **Mutually Independent Compatible Bases ($\mathcal{B}_{\text{indep}} = \{b_1, \dots, b_p\}$):** Pairwise disjoint from *each other*, while uncertain lineages in $\mathcal{L}_{\text{unc}}$ may overlap ANY subset of $\bigcup_{j=1}^p b_j$.
   - **Collapse-First Rule for Potentially Mutually Overlapping Bases:** Historical/uncalibrated sources that may overlap each other ($S_{\text{legacy}}$, legacy/unassigned PC launcher rows when $U(S_{\text{legacy}}) > 0$ or detached rows exist, legacy/unknown-device `save` row $L_{\text{save}}$, and detached account sessions when unassigned detached PC rows exist) are collapsed FIRST into **at most ONE** composite pool element $H_{\text{pool}} = [\max_{h \in \mathcal{H}_{\text{pool}}} h_{\text{lo}},\; \sum_{h \in \mathcal{H}_{\text{pool}}} h_{\text{hi}}]$, which then enters $\mathcal{B}_{\text{indep}}$ alongside any other mutually independent compatible bases.
   - Let $B_{\text{lo\_sum}} = \sum_{b \in \mathcal{B}_{\text{indep}}} b_{\text{lo}}$ and $B_{\text{hi\_sum}} = \sum_{b \in \mathcal{B}_{\text{indep}}} b_{\text{hi}}$.
3. **Uncertain Save Lineages ($\mathcal{L}_{\text{unc}} = \{U_1, \dots, U_k\}$):** Save lineages containing an `'uncertain'` row not confirmed independent of $\mathcal{B}_{\text{indep}}$. Let $U_{\text{lo\_max}} = \max_{1 \le i \le k} U_{i,\text{lo}}$ (`0` if empty) and $U_{\text{hi\_sum}} = \sum_{i=1}^k U_{i,\text{hi}}$.

### 6.2 Corrected Master Bounds Formula & Mathematical Proof (Finding 1)

**Theorem (Tight Conservative Lower & Upper Bounds Without Single-Base Overlap Assumption):**  
Let $\mathcal{M} = \big(\bigcup_{j=1}^p b_j\big) \cup \big(\bigcup_{i=1}^k U_i\big)$ where $b_1, \dots, b_p$ are pairwise disjoint with measures $\mu(b_j) \in [b_{j,\text{lo}}, b_{j,\text{hi}}]$, and each uncertain lineage $U_i$ has measure $\mu(U_i) \in [U_{i,\text{lo}}, U_{i,\text{hi}}]$ and may overlap **any arbitrary subset** of $\bigcup_{j=1}^p b_j$ (including spanning multiple bases $b_1, b_2, \dots$) and any other $U_{i'}$. Then:
1. **Guaranteed Lower Bound Proof:**
   - By disjointness of $b_1, \dots, b_p$ and monotonicity of measure: $\mu(\mathcal{M}) \ge \mu\!\left(\bigcup_{j=1}^p b_j\right) = \sum_{j=1}^p \mu(b_j) \ge B_{\text{lo\_sum}}$.
   - By monotonicity of measure for each $U_i$: $\mu(\mathcal{M}) \ge \mu(U_i) \ge U_{i,\text{lo}}$, hence $\mu(\mathcal{M}) \ge U_{\text{lo\_max}}$.
   - Therefore, $\mu(\mathcal{M}) \ge \max(B_{\text{lo\_sum}},\; U_{\text{lo\_max}})$ holds **unconditionally** in every valid overlap configuration!
   - **Tightness:** When $U_{\text{lo\_max}} \le B_{\text{lo\_sum}}$, every $U_i$ can be covered entirely inside $\bigcup_j b_j$ (achieving exact measure $B_{\text{lo\_sum}}$); when $U_{\text{lo\_max}} > B_{\text{lo\_sum}}$, the largest $U^*$ can cover $\bigcup_j b_j$ and all smaller $U_i$ (achieving exact measure $U_{\text{lo\_max}}$). Thus $\max(B_{\text{lo\_sum}}, U_{\text{lo\_max}})$ can **never exceed** the true guaranteed lower bound and is mathematically unimprovable without extra pairwise-disjointness evidence!
2. **Guaranteed Upper Bound Proof:** By subadditivity of measure, $\mu(\mathcal{M}) \le \sum_{j=1}^p \mu(b_j) + \sum_{i=1}^k \mu(U_i) \le B_{\text{hi\_sum}} + U_{\text{hi\_sum}}$ (achieved when all sources are pairwise disjoint).

**Complete Master Formula (Unified for $\mathcal{L}_{\text{unc}} = \emptyset$ and $\mathcal{L}_{\text{unc}} \neq \emptyset$):**
$$T_{\text{lower}} = T_{\text{indep\_lo}} + \max\big(B_{\text{lo\_sum}},\; U_{\text{lo\_max}}\big)$$
$$T_{\text{upper}} = T_{\text{indep\_hi}} + B_{\text{hi\_sum}} + U_{\text{hi\_sum}}$$
- `playtime_uncertain = (T_upper > T_lower)`. Never display $T_{\text{lower}}$ as exact whenever `playtime_uncertain = True`.

### 6.3 Recalculated Worked Examples (All Derived Directly From Section 6.2)

1. **Finding 1 Counterexample — Two Mutually Independent Bases + One Uncertain Save Overlapping Both (`B1=20h, B2=15h, U=22h` → `35.0h – 57.0h`):**
   - $\mathcal{B}_{\text{indep}} = \{[20, 20], [15, 15]\}$ ($B_{\text{lo\_sum}} = B_{\text{hi\_sum}} = 35.0\text{h}$); $\mathcal{L}_{\text{unc}} = \{U = [22, 22]\}$ ($U_{\text{lo\_max}} = U_{\text{hi\_sum}} = 22.0\text{h}$).
   - $T_{\text{lower}} = \max(35.0, 22.0) = \mathbf{35.0\text{h}}$ *(matches true union when `U` overlaps `20h` of `B1` + `2h` of `B2`; Rev 8 erroneously returned `37.0h`!)*.
   - $T_{\text{upper}} = 35.0 + 22.0 = \mathbf{57.0\text{h}}$ → **`35.0h – 57.0h`**.
   - *(Multiple uncertain lineages over same bases, `U1=22h, U2=18h`: $T_{\text{lower}} = \max(35, 22) = \mathbf{35.0\text{h}}$, $T_{\text{upper}} = 35 + 40 = \mathbf{75.0\text{h}}$; if `U1=40h > 35h`: $T_{\text{lower}} = \max(35, 40) = \mathbf{40.0\text{h}}$, $T_{\text{upper}} = 35 + 40 + 18 = \mathbf{93.0\text{h}}$.)*
2. **Legacy Sessions + Post-Migration New Save (`10h` + `3h`):**
   - If the new save has **authoritative genesis provenance** (`auto_fresh`, Section 7.1) OR `user_confirmed` separate: $\mathcal{C}_{\text{indep}} = \{[3, 3]\}, \mathcal{B}_{\text{indep}} = \{[10, 10]\}, \mathcal{L}_{\text{unc}} = \emptyset$ → **exact `13.0h`** (`playtime_uncertain = False`).
   - If the new `3h` save was discovered by a Tier-2/read-only file parser **without** authoritative genesis proof or user confirmation: it is conservatively `'uncertain'` ($\mathcal{B}_{\text{indep}} = \{[10, 10]\}, \mathcal{L}_{\text{unc}} = \{[3, 3]\}$) → $T_{\text{lower}} = \max(10, 3) = \mathbf{10.0\text{h}}$, $T_{\text{upper}} = 10 + 3 = \mathbf{13.0\text{h}}$ → **`10.0h – 13.0h`** until confirmed!
3. **Unknown Migrated Coverage (`15h` legacy sessions before & after `synced_at` + `10h` legacy Steam → `15.0h – 25.0h`):**
   - Collapse-First: $\mathcal{H}_{\text{pool}} = \{[15, 15], [10, 10]\}$ → $H_{\text{pool}} = [15.0\text{h}, 25.0\text{h}]$ → **`15.0h – 25.0h`**.
4. **Two Potentially Overlapping Historical Bases + One Uncertain Save (`S_legacy=10h, L_save=12h, U1=15h` → `15.0h – 37.0h`):**
   - Collapse-First: $H_{\text{pool}} = [\max(10, 12), 10 + 12] = [12, 22]$; $T_{\text{lower}} = \max(12, 15) = \mathbf{15.0\text{h}}$, $T_{\text{upper}} = 22 + 15 = \mathbf{37.0\text{h}}$ → **`15.0h – 37.0h`**.
5. **Multiple Uncertain Lineages (All Pre-Update & Post-Update Scenarios):**
   - **Baseline (`B_compat=10h, U1=15h, U2=8h`):** $\max(10, 15) = \mathbf{15.0\text{h}}$ to $10 + 15 + 8 = \mathbf{33.0\text{h}}$ (`15.0h – 33.0h`).
   - **Growth 1 (`U1 +3h = 18h, U2 = 8h`):** $\max(10, 18) = \mathbf{18.0\text{h}}$ to `36.0h` (`18.0h – 36.0h`).
   - **Growth 2 (`U1 = 15h, U2 +3h = 11h`):** $\max(10, 15) = \mathbf{15.0\text{h}}$ (unchanged!) to `36.0h` (`15.0h – 36.0h`).
   - **Scenario A (Original `10h, 15h, 8h`, confirm `U1 = U2` → `lin_1 = 15h`):** `15.0h – 25.0h` if `10h` potentially overlapping; exact `25.0h` if independent.
   - **Scenario B (Original `10h, 15h, 8h`, confirm `U1 != U2`):** B1 (all 3 independent) → exact **`33.0h`**; B2 (`U1, U2` mutually independent `$B_{\text{lo\_sum}} = 23\text{h}$`, `10h` potentially overlapping) → $\max(23, 10) = \mathbf{23.0\text{h}}$ to `33.0h` (**`23.0h – 33.0h`**).
   - **Scenario C (Both updated `U1=18h, U2=11h, B=10h`, confirm `U1 = U2` → `lin_1 = 18h`):** **`18.0h – 28.0h`** if `10h` potentially overlapping; exact **`28.0h`** if independent.
   - **Scenario D (Both updated `18h, 11h, 10h`, confirm `U1 != U2`):** D1 (all 3 independent) → exact **`39.0h`**; D2 (`10h` potentially overlapping `{18h, 11h}`) → $\max(29, 10) = \mathbf{29.0\text{h}}$ to `39.0h` (**`29.0h – 39.0h`**).

### 6.4 Uniform Uncertainty Contract Across All Views & Aggregates
API payload contract: `{"playtime_seconds": T_lower, "playtime_lower_bound_seconds": T_lower, "playtime_upper_bound_seconds": T_upper, "playtime_uncertain": bool, "uncertain_game_count": int}`. Game Page, Account Vaults, Standalone PC Archive, Device View, Dashboard Overview, Global Vault, and Profile Stats sum `g.lower` and `g.upper` independently and display explicit ranges whenever `T_upper > T_lower`.

---

## 7. Save-Lineage Rules, Conservative `auto_fresh` & Cross-Device Matching (Finding 7)

### 7.1 Conservative `auto_fresh` Evidence Contract (Finding 7)
**Key Finding From Repository Inspection (`game_saves.py`, `elden_ring_save.py`):** Low initial playtime, zero unlocked achievements, new OS filesystem `ctime`/`btime`, and subsequent live progression are **weak heuristics** — a save copied from another PC with `2 minutes` of progress and `0` achievements during an active session satisfies all of them! None of the 12 currently implemented read-only save file parsers extract an authoritative immutable creation-genesis record.

Therefore, **`lineage_confidence = 'auto_fresh'` is strictly restricted to authoritative genesis provenance ONLY**:
1. **Required Conjunction for `auto_fresh`:**
   - Recorded pre-session absence on device `D`, **AND**
   - First observation during an active tracked session `[s, e)` on `D` (not via import/link/restore), **AND**
   - **Authoritative Format/Connector Genesis Evidence** — specifically either:
     - **(a) Direct Game Connector Genesis Event:** A trusted game connector explicitly emits a verified `save_created` genesis event during the live session tied to a unique save identifier, **OR**
     - **(b) Authoritative Immutable In-Save Creation Record:** A future format parser extracts a verified **immutable** creation-genesis timestamp/nonce written exclusively on new-save creation (never updated on subsequent saves — explicitly NOT OS `ctime`/`mtime` and NOT last-saved timestamps like Subnautica `dateTicks`), corroborated inside `[active_session.started_at, first_observed_at]`, **AND**
   - Zero replacement/copy anomalies and zero Tier 1 fingerprint matches to any existing save row.
2. **Mandatory Conservative Default for All 12 Current Built-In Read-Only File Parsers:**
   - Because Stardew Valley, Elden Ring, Vampire Survivors, Cuphead, Celeste, Minecraft Java, Balatro, Undertale, Subnautica, Risk of Rain 2, Slay the Spire, Brotato, and the Generic Scanner lack authoritative immutable creation-genesis timestamps in their current read-only file parsers, **every newly observed save from these 12 parsers without an unambiguous Tier 1 fingerprint match MUST be classified conservatively as `'uncertain'`** (never `'auto_fresh'`), regardless of how low its playtime is, whether it has zero achievements, or whether it progresses normally during the session!
   - Conflicting or ambiguous evidence always falls back to `'uncertain'`; users resolve continuity once via `'user_confirmed'`.

### 7.2 Deterministic Cross-Device Tier 1 Fingerprint Matching & Structural Reliability Audit
When device `D` observes a **Tier 1** structural fingerprint `F` for game `G`, query ALL `platform = 'save'` rows for `game_id = G AND save_fingerprint = F` across all devices (both active and superseded). Let $M = \{\text{DISTINCT lineage\_id}\}$:
- **`|M| == 1` (single row, multiple rows sharing `L`, or superseded-only `L`):** Inherit `lineage_id = L`, set `lineage_confidence = 'auto_fingerprint'` (without mutating frozen superseded rows; if any row in `L` is `'uncertain'` vs. legacy history, `L` stays in $\mathcal{L}_{\text{unc}}$ relative to that legacy base).
- **`|M| > 1` (matches multiple distinct lineages `L1 != L2`):** **HARD SAFETY RULE** — NEVER pick one and NEVER auto-merge! Assign provisional `lineage_id`, retain `save_fingerprint = F`, classify as **`'uncertain'`**, and require explicit user confirmation.

| Save Format (Repository-Verified) | Tier 1 Fingerprint Eligibility (Cross-Device Continuity) | Authoritative `auto_fresh` Genesis Evidence Available Today? |
|---|---|---|
| **Stardew Valley** (`<uniqueIDForThisGame>`, `<farmName>`) | **Tier 1** (64-bit random farm ID) | **No** → new unmatched farm defaults to `'uncertain'` until `user_confirmed` |
| **Risk of Rain 2** (`UserProfiles/<uuid>.xml`) | **Tier 1** (profile UUID) | **No** → `'uncertain'` until `user_confirmed` |
| **Minecraft Java** (`level.dat` seed + `LevelName` + `player_uuid`) | **Tier 1** only when `level.dat` seed extracted; else Tier 2 | **No** → `'uncertain'` until `user_confirmed` |
| **Subnautica** (`gameinfo.json`) | **Tier 2** unless immutable world UUID is verified (`dateTicks` is last-saved, not creation!) | **No** → `'uncertain'` until `user_confirmed` |
| **Elden Ring** (`ER0000.sl2`/`.co2`) | **Tier 2 (Weak)** — reusable character/slot names | **No** → `'uncertain'` until `user_confirmed` |
| **Vampire Survivors, Cuphead, Celeste, Balatro, Undertale, Slay the Spire, Brotato, Generic Scanner** | **Tier 2 (Forbidden)** — `save_fingerprint = NULL` | **No** → `'uncertain'` until `user_confirmed` |
| **Direct Game Connector emitting verified `save_created` genesis event** | Tier 1 if unique connector save UUID emitted | **Yes** (when all Section 7.1 conditions hold) |

### 7.3 Superseded Save Ordering, `+1ms` Attribution Semantics & Sequence Concurrency
- Rows on `(game_id, device_id)` carry strictly increasing `lineage_seq = 1, 2, 3, ...` (`ORDER BY lineage_seq ASC`, unique via `game_platform_playtime_save_seq`), allocated **inside `BEGIN IMMEDIATE`** (re-reading committed active row on contention; bounded retry `max_retries = 3` on `UNIQUE` conflict).
- Half-open windows `[w_start, w_end)` partition $(-\infty, +\infty)$ with zero gaps and zero overlaps.
- **`+1ms` Ordering Safeguard:** $t_{\text{sup}}(r_k) = \max(\text{now\_ms}, r_{k-1}.\text{superseded\_at} + 1\text{ms})$ preserves **exact total session duration** (`sum(per_lineage_ms) == exact_session_ms`), shifting **at most 1ms of attribution** between adjacent windows on same-millisecond resets without fabricating or losing playtime.

---

## 8. Synchronization, Coverage Watermarks & Strict Monotonicity

### 8.1 Strict Exact-Coverage Source Qualification Contract
`source_exact_cutoff` (canonical UTC ms) may be supplied **ONLY** when:
1. Remote platform API explicitly returns an authoritative server-side coverage watermark or per-session log; **OR**
2. Local `platform = 'save'` file on active host device `D` flushes during/within `[e, e + 120s]` of a locally tracked session `[s, e)` on `D` with counter delta matching tracked play (`source_exact_cutoff = e`).

**Explicitly DISQUALIFIED (`source_exact_cutoff = None`):** Local `now()`/`synced_at`, inferred delta timestamps, cumulative-only APIs (Steam `GetOwnedGames`, PSN `playDuration`, Xbox OpenXBL, offline `localconfig.vdf`), and cold/copied save reads.

### 8.2 Monotonic Delta-Consumption Algorithm & Counter Display Bounds
- Identical to Rev 8's monotonic algorithm:
  - Lower counter (`incoming < prev`): update `synced_at` only.
  - Unchanged counter (`incoming == prev`): strictly idempotent; backward `source_exact_cutoff` is ignored; `exact` advances only when `cutoff >= both watermarks` (or `exact < cutoff < counter` raises `exact` while remaining `'inferred_delta'`).
  - Increased counter (`delta > 0`): qualified monotonic `exact` advances both watermarks; otherwise allocates `delta` chronologically across `merged_half_open_intervals_after(scope_sessions, old_counter)` advancing `counter_covered_until` only (leaving `exact_covered_until` untouched, staying `'unknown'` with `NULL` watermarks if zero intervals were allocated from `NULL`).
  - Enforced in SQLite by 3-way coverage `CHECK` + `game_platform_playtime_watermarks_monotonic` trigger.
- Display bounds: `'exact'` → exact `playtime + U_after(S, counter)`; `'inferred_delta'` → `[playtime + U_after(S, counter), playtime + U_after(S, exact)]`; `'unknown'` (`NULL` watermarks) → `[max(playtime, U(S)), playtime + U(S)]`.

---

## 9. Account & Device Lifecycle Workflows, Complete Digest & FK-Safe Ordered Deletion

### 9.1 Recommended Normal Action (Default — Zero Data Loss)
Archive/Disconnect sets `status = 'disconnected' | 'archived'`, preserving 100% of foreign keys, `achievements.ownership_origin`, and `sessions.origin_scope`.

### 9.2 Genuine `achievement_events` Immutability & Idempotent Ingestion (Finding 3)
- **Database Enforcement:** `achievement_events_immutable_fields` blocks all updates to `idempotency_key`, `event_type`, `source`, `payload`, `occurred_at`, `received_at`; `achievement_events_game_id_guard` blocks `A -> B`, `NULL -> A`, and manual `A -> NULL` while parent `games(id=A)` exists, allowing ONLY `ON DELETE SET NULL` during parent game deletion. *(Note: exact SQLite cascade trigger ordering is verified via direct SQLite test `test_achievement_events_immutability` during implementation.)*
- **Idempotent Ingestion (`record_event()`):** `INSERT ... ON CONFLICT (idempotency_key) DO NOTHING`; on conflict (`rowcount == 0`), compare `(game_id, event_type, source, canonical_json(payload))` — compatible match returns `(existing_id, False)` untouched; any mismatch raises `EventIdempotencyConflictError` without overwriting!

### 9.3 Complete Canonical Impact-Report Digest (`impact_digest_v2` — Finding 2)

**Governing Rule:** Every field read by impact-report generation, collision detection, workflow execution, vault/playtime classification, or revalidation is serialized into `impact_digest_v2`. Both pre-confirmation report generation AND in-transaction `BEGIN IMMEDIATE` revalidation MUST call the exact same shared function `compute_impact_report_and_digest(conn, workflow, target_id, mode_flags)`.

#### A. Field-Dependency Inventory (Complete Across All 10 Affected Tables)

| Table | Primary Key | Exact Serialized Columns (In Fixed Order) | Why Changing Any Field Must Invalidate Report |
|---|---|---|---|
| `accounts` | `(id)` | `id, account_uid, platform, external_account_id, identity_state, display_name, handle, credential_namespace, is_default, status, archived_at` | Target identity, UI label, default flag, credential cleanup namespace |
| `devices` | `(id)` | `id, device_uid, kind, label, status, archived_at` | Target identity, UI label, archive status |
| `account_games` | `(account_id, game_id)` | `account_id, game_id, first_seen_at, last_synced_at` | Deleted membership rows |
| `achievements` | `(id)` | `id, game_id, source, key, platform, ownership_origin, account_id, device_id` | Vault classification (`platform`, `ownership_origin`), collision key (`game_id, source, ownership_origin, account_id, device_id, key`), delete/detach scope |
| `achievement_unlocks` | `(achievement_id)` | `achievement_id, unlocked_at, verification_level, origin, event_id, recorded_at, device_id` | Cascaded unlock counts on Purge; `device_id -> NULL` scope on Device Delete |
| `achievement_hints` | `(id)` | `id, achievement_id, tier, source, updated_at` | Cascaded hint rows on Purge |
| `game_run_unlocks` | `(run_id, achievement_id)` | `run_id, achievement_id, unlocked_at` | Cascaded run-unlock rows on Purge |
| `game_platform_playtime` | `(id)` | `id, game_id, platform, account_id, device_id, playtime_seconds, synced_at, counter_covered_until, exact_covered_until, coverage_mode, lineage_id, lineage_confidence, first_observed_seconds, save_fingerprint, superseded_at, lineage_seq` | All 16 columns: playtime values, `synced_at`, coverage watermarks, `first_observed_seconds`, `save_fingerprint`, lineage/supersession/detach eligibility |
| `sessions` | `(id)` | `id, game_id, origin_scope, account_id, device_id, started_at, ended_at, last_seen_at, end_reason` | Active-session heartbeats (`last_seen_at`), session closure (`ended_at`, `end_reason`), provenance (`origin_scope`) |
| `game_runs` | `(id)` | `id, game_id, name, active, started_at, ended_at, account_id, device_id` | Replay run state & ownership scope |

#### B. Deterministic Binary Framing (`impact_digest_v2`)
- **Typed Length-Prefixed Value Encoding (UTF-8, Big-Endian):**
  - `NULL`: `b"N" + uint32_be(0)`
  - `INTEGER` (`int`, not `bool`): `b"I" + uint32_be(8) + int64_be(v)`
  - `REAL` (`float`, normalize `-0.0 -> +0.0`, reject `NaN`/`Inf`): `b"R" + uint32_be(8) + float64_be(v)`
  - `TEXT` (`str`): `b = v.encode("utf-8")` → `b"T" + uint32_be(len(b)) + b`
  - `BLOB` (`bytes`): `b"B" + uint32_be(len(v)) + v`
- **Structured Header & `canonical_mode_flags` Serialization:**
  - `encode_text("impact_digest_v2") || encode_text(workflow_name) || encode_int(target_entity_id) || encode_mode_flags(mode_flags)`
  - `encode_mode_flags(mode_flags)`: sort `(key, value)` string pairs strictly by ASCII `key ASC` (e.g., `[]` for Account Detach/Purge; `[("account_playtime_conflict_policy", policy), ("standalone_mode", mode)]` for Device Delete), encoded as `encode_int(len(pairs)) || concat(encode_text(k) || encode_text(v))`.
- **Table Sections (Fixed Alphabetical Order of All 10 Tables):**
  - `encode_int(10)` + for each table: `encode_text(table_name) || encode_int(len(rows))` + for each row sorted strictly by primary key ascending (`ORDER BY pk1 ASC, pk2 ASC`): `encode_int(len(cols)) || concat(encode_value(col) for col in cols)`.
- **Collision & Block Sections (Fixed Alphabetical Order of All 4 Sections):**
  1. `achievements_collisions`: sorted by `(ifnull(game_id, 0), source, ownership_origin, key, source_row_id, target_row_id)` → typed tuple `(game_id [N|I], source [T], ownership_origin [T], key [T], source_row_id [I], target_row_id [I])`.
  2. `device_account_playtime_conflicts`: sorted by `(game_id, platform, account_id, device_row_id, cloud_row_id)` → typed tuple `(game_id [I], platform [T], account_id [I], device_row_id [I], cloud_row_id [I], device_playtime_seconds [R], cloud_playtime_seconds [R])`.
  3. `playtime_collisions`: sorted by `(game_id, platform, ifnull(device_id, 0), ifnull(lineage_id, ''), ifnull(lineage_seq, 0), source_row_id, target_row_id)` → typed tuple `(game_id [I], platform [T], device_id [N|I], lineage_id [N|T], lineage_seq [N|I], source_row_id [I], target_row_id [I])`.
  4. `standalone_save_detach_blocks`: sorted by `(game_id, reason_code, row_id)` → typed tuple `(game_id [I], reason_code [T], row_id [I], lineage_id [N|T])`.
- **Invalidation Guarantees:**
  - *Active-session heartbeat change:* `sessions.last_seen_at` changes → changes encoded `sessions` row bytes → changes SHA-256 → `StaleImpactReportError`.
  - *Save-lineage / fingerprint / sync change:* Any change to `first_observed_seconds`, `save_fingerprint`, `synced_at`, `lineage_id`, `lineage_confidence`, `lineage_seq`, or `superseded_at` changes encoded `game_platform_playtime` bytes → `StaleImpactReportError`.
  - *Achievement classification change:* Any change to `achievements.platform` or `achievements.ownership_origin` changes encoded `achievements` bytes → `StaleImpactReportError`.
  - *Format version binding:* Revalidation asserts `confirmed.digest_format_version == "impact_digest_v2"` before comparing SHA-256 hashes.

#### C. 3-Outcome Post-Commit Credential Cleanup Contract
- **Outcome A (DB fails before `COMMIT`):** `ROLLBACK`; OS credentials untouched; `{db_committed: False, credentials_cleaned: False, status: "failed"}`.
- **Outcome B (DB commits + credential cleanup succeeds):** `{db_committed: True, credentials_cleaned: True, status: "completed"}`.
- **Outcome C (DB commits + credential cleanup fails):** Never claim DB rolled back; report `{db_committed: True, credentials_cleaned: False, status: "completed_with_pending_credential_cleanup", pending_credential_namespace: "<ns>", cleanup_error: "<err>"}` and offer idempotent **Retry Credential Cleanup** touching OS Credential Manager only (zero DB writes).

### 9.4 Complete FK-Safe Ordered Destructive Workflows (Finding 5)

All workflows run under `PRAGMA foreign_keys = ON` and `ON DELETE RESTRICT`, after standalone backup verification:

1. **Account Detachment (`detach_account(conn, account_id)`):**
   - `BEGIN IMMEDIATE` → revalidate `impact_digest_v2` & assert 0 collisions (`achievements_identity` including `ownership_origin='account'`, and `game_platform_playtime_identity`) →
   - (1) `DELETE FROM account_games WHERE account_id = :A;`
   - (2) `UPDATE achievements SET account_id = NULL WHERE account_id = :A;` *(preserves `ownership_origin = 'account'`!)*
   - (3) `UPDATE game_platform_playtime SET account_id = NULL WHERE account_id = :A;`
   - (4) `UPDATE sessions SET account_id = NULL WHERE account_id = :A;` *(preserves `origin_scope = 'account'`!)*
   - (5) `UPDATE game_runs SET account_id = NULL WHERE account_id = :A;`
   - (6) `DELETE FROM accounts WHERE id = :A;`
   - (7) Assert `PRAGMA foreign_key_check == []` → `COMMIT` → post-commit credential cleanup (3-outcome contract).

2. **Account Permanent Purge (`purge_account(conn, account_id)`):**
   - `BEGIN IMMEDIATE` → revalidate `impact_digest_v2` (explicitly reporting `achievement_unlocks`, `achievement_hints`, `game_run_unlocks` cascades) →
   - (1) `DELETE FROM account_games WHERE account_id = :A;`
   - (2) `DELETE FROM game_platform_playtime WHERE account_id = :A;`
   - (3) `DELETE FROM achievements WHERE account_id = :A;` *(cascades to `achievement_unlocks`, `achievement_hints`, `game_run_unlocks`; `achievement_events` survives untouched!)*
   - (4) `UPDATE sessions SET account_id = NULL WHERE account_id = :A;` *(preserves `origin_scope = 'account'`!)*
   - (5) `UPDATE game_runs SET account_id = NULL WHERE account_id = :A;`
   - (6) `DELETE FROM accounts WHERE id = :A;`
   - (7) Assert `PRAGMA foreign_key_check == []` → `COMMIT` → post-commit credential cleanup.

3. **Device Deletion — Mode 1: `detach_standalone` (Complete FK-Safe Ordered Transaction — Finding 5):**
   - *All 5 device-referencing tables (`ON DELETE RESTRICT`):* `achievement_unlocks`, `sessions`, `game_runs`, `achievements`, `game_platform_playtime`.
   - **Step 1:** `BEGIN IMMEDIATE` → revalidate `impact_digest_v2`; abort (`DetachmentCollisionError`) if any `achievements_collisions`, `playtime_collisions`, or `standalone_save_detach_blocks` exist; abort (`DeviceDeletionConflictError`) if `device_account_playtime_conflicts` exist under `'block'`.
   - **Step 2 (`achievement_unlocks.device_id` — preserved):** `UPDATE achievement_unlocks SET device_id = NULL WHERE device_id = :D;` *(all surviving unlocks retain timestamps, provenance, event link, and `achievement_id`).*
   - **Step 3 (`sessions.device_id` — preserved):** `UPDATE sessions SET device_id = NULL WHERE device_id = :D;` *(retains timestamps, `account_id`, and immutable `origin_scope`!).*
   - **Step 4 (`game_runs.device_id` — preserved):** `UPDATE game_runs SET device_id = NULL WHERE device_id = :D;` *(retains replay runs and `game_run_unlocks`).*
   - **Step 5 (`game_platform_playtime.device_id` where `account_id IS NOT NULL`):**
     - 5a (No `(G, P, A, NULL)` cloud row): `UPDATE game_platform_playtime SET device_id = NULL WHERE id = :row_id;` *(promoted).*
     - 5b (Cloud row exists with `cloud >= dev`): `DELETE FROM game_platform_playtime WHERE id = :row_id;` *(redundant cache removed).*
     - 5c (Cloud row exists with `dev > cloud` under explicit `'promote_higher_monotonic'`): monotonically raise cloud row's `playtime_seconds` to `dev.playtime_seconds` (never regressing watermarks), then `DELETE FROM game_platform_playtime WHERE id = :row_id;`.
   - **Step 6 (`achievements.device_id` where `account_id IS NULL` — preserved):** `UPDATE achievements SET device_id = NULL WHERE account_id IS NULL AND device_id = :D;` *(0 collisions verified; unlocks, hints, run unlocks, and `ownership_origin` remain intact!).*
   - **Step 7 (`game_platform_playtime.device_id` where `account_id IS NULL` — preserved):**
     - 7a (Non-save rows): `UPDATE game_platform_playtime SET device_id = NULL WHERE account_id IS NULL AND device_id = :D AND platform != 'save';`
     - 7b (Eligible single-device `save` rows):
       ```sql
       UPDATE game_platform_playtime
       SET device_id = NULL, lineage_id = NULL, lineage_confidence = NULL,
           first_observed_seconds = NULL, save_fingerprint = NULL,
           superseded_at = NULL, lineage_seq = NULL
       WHERE account_id IS NULL AND device_id = :D AND platform = 'save';
       ```
   - **Step 8 (Final Parent Delete — 0 child FKs remaining across all 5 tables):** `DELETE FROM devices WHERE id = :D;` *(succeeds cleanly under `PRAGMA foreign_keys = ON` and `ON DELETE RESTRICT`!).*
   - **Step 9:** Assert `PRAGMA foreign_key_check == []`, then `COMMIT`.

4. **Device Deletion — Mode 2: `purge_standalone` (Complete FK-Safe Ordered Transaction — Finding 5):**
   - **Step 1:** `BEGIN IMMEDIATE` → revalidate `impact_digest_v2`; abort (`DeviceDeletionConflictError`) if `device_account_playtime_conflicts` exist under `'block'`.
   - **Step 2 (`achievements.device_id` where `account_id IS NULL` — purged):** `DELETE FROM achievements WHERE account_id IS NULL AND device_id = :D;` *(cascades via `ON DELETE CASCADE` ONLY to those purged standalone achievements' `achievement_unlocks`, `achievement_hints`, and `game_run_unlocks`; `achievement_events` survives untouched!).*
   - **Step 3 (`achievement_unlocks.device_id` on surviving rows — preserved):** `UPDATE achievement_unlocks SET device_id = NULL WHERE device_id = :D;` *(clears observed-on-PC provenance on surviving account-owned unlocks observed on `D`).*
   - **Step 4 (`sessions.device_id` — preserved):** `UPDATE sessions SET device_id = NULL WHERE device_id = :D;` *(preserves all sessions and immutable `origin_scope`!).*
   - **Step 5 (`game_runs.device_id` — preserved):** `UPDATE game_runs SET device_id = NULL WHERE device_id = :D;`.
   - **Step 6 (`game_platform_playtime.device_id` where `account_id IS NOT NULL`):** Identical to Step 5a/5b/5c of `detach_standalone`.
   - **Step 7 (`game_platform_playtime.device_id` where `account_id IS NULL` — purged):** `DELETE FROM game_platform_playtime WHERE account_id IS NULL AND device_id = :D;`.
   - **Step 8 (Final Parent Delete — 0 child FKs remaining across all 5 tables):** `DELETE FROM devices WHERE id = :D;`.
   - **Step 9:** Assert `PRAGMA foreign_key_check == []`, then `COMMIT`.

---

## 10. Migration Integrity, Standalone Backups, Kernel Lockfile & SQL Validation (Finding 8)

### 10.1 Backup Destination, Standalone Verification & Kernel Lockfile
Preserved identically from Rev 8: distinct deployment roots (`<project_root>/backups/`, `<portable_root>/backups/`, `<app_data_root>/backups/` under `%LOCALAPPDATA%\AchievementTracker\`, never read-only executable install directory), strict fail-closed with 4-part error contract, standalone `sqlite3.Connection.backup()` verified read-only in isolation (never repairing incomplete backups by deleting WAL/SHM), non-overwriting UTC filenames, verified `.gitignore` exclusion, and OS kernel exclusive handle lock (`<db_dir>/.migration.lock`, automatically released by Windows on crash).

### 10.2 Statement Completeness vs. Real SQL Syntax Validation (Finding 8)
- **Explicit Clarification:** `sqlite3.complete_statement(buf)` determines **ONLY** whether a SQL string is syntactically complete (balanced quotes, comments, `BEGIN ... END;` trigger blocks, and terminating `;`). It does **NOT** validate SQL syntax, column/table existence, `CHECK` validity, or FK integrity!
- **Token-Aware Statement Splitter (`split_sql_statements(sql_text)`):**
  - Scans character/token-by-token (tracking `'...'` single-quoted strings with `''` escapes, `"..."` identifiers, `--` line comments, `/* ... */` block comments, and `BEGIN ... END` trigger depth) so even **multiple complete statements on a single line** (e.g., `CREATE INDEX a ...; CREATE INDEX b ...;`) split cleanly into one complete statement per buffer — never triggering `conn.execute()`'s single-statement restriction and never breaking on internal semicolons inside `CREATE TRIGGER ... BEGIN ...; END;`!
  - Cross-checks every emitted non-comment statement with `sqlite3.complete_statement(stmt) == True`; any trailing non-comment remainder where `complete_statement()` is `False` immediately raises `MigrationError("incomplete SQL statement")`.
- **Real SQL Syntax & Schema Validation Against a Disposable `:memory:` v22 Database (Zero Touch to User's Real DB!):**
  - Before acquiring the lock or opening any write transaction on the user's real DB:
    1. Open a disposable `:memory:` SQLite connection with `PRAGMA foreign_keys = ON`.
    2. Initialize the exact v22 baseline schema (`001`–`022`).
    3. Execute every parsed statement of `023` sequentially via `mem_conn.execute(stmt)` inside `BEGIN IMMEDIATE ... COMMIT` (zero `executescript()`).
    4. Assert `PRAGMA foreign_key_check == []`, `PRAGMA integrity_check == [('ok',)]`, and presence of all expected tables, indexes, and triggers.
    5. Close and discard the `:memory:` DB.

### 10.3 Exact Ordered SQLite Migration Sequence (`v22 -> v23`)
1. **Pre-Check (Autocommit):** Assert `conn.in_transaction is False`, `PRAGMA foreign_keys == 1`, `PRAGMA user_version == 22`.
2. **Parse & Disposable `:memory:` Dry-Run Validation:** Split `023_accounts_and_devices.sql` via `split_sql_statements()` and validate syntax/schema on a disposable `:memory:` v22 DB (zero touch to real DB).
3. **Acquire Kernel Exclusive Lockfile:** Fail-closed if held by another live process.
4. **Pre-Flight Health & Timestamp Audit (Read-Only):**
   - Assert `PRAGMA integrity_check == [('ok',)]`, `PRAGMA foreign_key_check == []`, and 0 incoming FKs/views/triggers on `game_platform_playtime`.
   - Audit all existing `game_platform_playtime.synced_at` and `sessions.(started_at, ended_at, last_seen_at)` values (Finding 6): fail-closed on any malformed or timezone-naive timestamp; queue deterministic UTC-ms normalization for parseable noncanonical offset timestamps.
5. **Standalone Backup & Verify (File-Backed DBs):** Record `data_version_before` and pre-migration snapshot (all core table row counts + `game_platform_playtime` `SUM(playtime_seconds)` & normalized sorted tuples); create standalone backup via `conn.backup()` to `.tmp`, verify read-only in isolation, and atomically rename (fail-closed).
6. **Open Atomic Boundary:** `conn.execute("BEGIN IMMEDIATE")`.
7. **Concurrent Writer Staleness Check Inside Lock + Noncanonical Timestamp Normalization:** Re-verify `PRAGMA data_version == data_version_before` AND snapshot counts/sums match verified backup identically (else `ROLLBACK`, unlock, `MigrationConcurrencyError`). Apply any queued parseable-timestamp normalizations to canonical `YYYY-MM-DDTHH:MM:SS.mmmZ`.
8. **Execute Parsed Statements Sequentially (`conn.execute(stmt)`):** Run every statement of `023_accounts_and_devices.sql` (including all 11 triggers!) under `PRAGMA foreign_keys = ON` inside the same `BEGIN IMMEDIATE`.
9. **Pre-Commit Data, Foreign-Key & Complete Rebuilt Schema Audit:**
   - Assert `PRAGMA foreign_key_check == []`, exact row counts across all core tables, exact `game_platform_playtime` `SUM` & sorted tuples, all migrated `sessions` have `origin_scope = 'legacy_pre_v23'`, all migrated `achievements` have truthful `ownership_origin` (`'account'` for `platform_import`/RA, `'standalone'` for local `shadps4`/`rpcs3`, `'legacy_unknown'` for all others), and all migrated `game_platform_playtime` rows have `counter_covered_until IS NULL, exact_covered_until IS NULL, coverage_mode = 'unknown'`.
   - Audit `PRAGMA table_info`, `PRAGMA foreign_key_list`, `PRAGMA index_list`/`index_info`, and `sqlite_master` for all columns, `CHECK` constraints, FKs, unique/partial indexes, and all 11 triggers (`achievements_ownership_origin_insert`, `achievements_ownership_origin_immutable`, `achievements_ownership_update_guard`, `achievement_events_immutable_fields`, `achievement_events_game_id_guard`, `sessions_origin_scope_insert`, `sessions_origin_scope_immutable`, `sessions_origin_scope_update_guard`, `sessions_canonical_timestamps_insert`, `sessions_canonical_timestamps_update`, `game_platform_playtime_watermarks_monotonic`).
10. **Version Bump & Commit:** `conn.execute("PRAGMA user_version = 23")`; `conn.execute("COMMIT")`.
11. **Post-Commit Verification & Unlock:** Assert `user_version == 23`, `foreign_keys == 1`, `integrity_check == [('ok',)]`, `foreign_key_check == []`; release OS lock handle.
12. **Rollback & Connection Preservation (On Any Failure in Steps 6–10):** `ROLLBACK` atomically to exact v22; assert `PRAGMA foreign_keys == 1` in `finally`; release OS lock handle; raise `MigrationError`.

---

## 11. Concrete Regression Test Specifications *(PROPOSED — NOT RUN)*

> **Every test below is PROPOSED — NOT RUN.** Tests marked **[SQLite Direct]** execute raw SQL directly against SQLite to verify database-level `CHECK`, `UNIQUE`, `FK`, and `TRIGGER` enforcement independent of Python validation.

| Test Name | Finding(s) Covered & Expected Outcome |
|---|---|
| `test_lower_bound_uncertain_overlapping_multiple_bases` **(Finding 1)** | **Counterexample:** `B1 = 20h`, `B2 = 15h` (mutually independent), `U = 22h` (uncertain) → **`35.0h – 57.0h`** (exact `max(35, 22) = 35.0h`, NEVER `37.0h`!). Multiple uncertain: `B1=20h, B2=15h, U1=22h, U2=18h` → **`35.0h – 75.0h`**; `U1=40h, U2=18h` → **`40.0h – 93.0h`**. |
| `test_multiple_uncertain_lineage_updates` **(Finding 1)** | Baseline (`B=10h, U1=15h, U2=8h`) → `15.0h – 33.0h`; Growth 1 (`U1=18h, U2=8h`) → `18.0h – 36.0h`; Growth 2 (`U1=15h, U2=11h`) → `15.0h – 36.0h`. Scenario A (`10, 15, 8`, `U1=U2`) → `15.0h – 25.0h` (overlapping) / `25.0h` (indep). Scenario B (`10, 15, 8`, `U1 != U2`) → `33.0h` (all indep) / `23.0h – 33.0h` (`10h` overlapping). Scenario C (`10, 18, 11`, `U1=U2`) → `18.0h – 28.0h` (overlapping) / `28.0h` (indep). Scenario D (`10, 18, 11`, `U1 != U2`) → `39.0h` (all indep) / `29.0h – 39.0h` (`10h` overlapping). |
| `test_impact_digest_v2_complete_field_sensitivity` **(Finding 2)** | Mutating ANY audited field between report generation and `BEGIN IMMEDIATE` — specifically `sessions.last_seen_at` (active heartbeat), `game_platform_playtime.first_observed_seconds`, `save_fingerprint`, `synced_at`, `achievements.platform`, `achievements.ownership_origin`, or `canonical_mode_flags` / collision tuples — changes `impact_digest_v2` SHA-256 and raises `StaleImpactReportError` with `ROLLBACK`. Version mismatch (`"impact_digest_v1"` vs `"impact_digest_v2"`) raises `StaleImpactReportError`. |
| `test_achievement_events_immutability` **(Finding 3)** **[SQLite Direct]** | (1) `DELETE FROM games WHERE id = 1` cascades `achievement_events.game_id` from `1 -> NULL` cleanly (**SUCCEEDS**). (2) Raw `UPDATE achievement_events SET game_id = 2 WHERE id = 1` (`1 -> 2`) → **FAILS (`achievement_events_game_id_guard`)**. (3) Raw `UPDATE achievement_events SET game_id = 2 WHERE id = 1` (`NULL -> 2`) → **FAILS**. (4) Raw `UPDATE achievement_events SET game_id = NULL WHERE id = 1` while `games(id=1)` still exists → **FAILS**. (5) Raw `UPDATE` on `payload`, `event_type`, `source`, `idempotency_key`, `occurred_at`, or `received_at` → **FAILS (`achievement_events_immutable_fields`)**. |
| `test_achievement_ownership_origin_after_detach` **(Finding 4)** **[SQLite Direct]** | Account `A` owns achievements with `source = 'platform_import'`, `'game_connector'`, and `'tracker_auto'` (all `ownership_origin = 'account'`). After `detach_account(A)`: `account_id` becomes `NULL`, `ownership_origin` remains `'account'` on ALL three rows, and NONE appear in Standalone PC Archive (all appear in Unassigned/Detached Account Records). Ambiguous v22 rows migrate as `'legacy_unknown'` (never fabricated `'standalone'` or `'account'`). Raw `INSERT` with `'legacy_unknown'` or `UPDATE` changing `ownership_origin` → **FAILS (`TRIGGER`)**. |
| `test_device_deletion_fk_safe_ordered_workflows` **(Finding 5)** **[SQLite Direct]** | Under `PRAGMA foreign_keys = ON`, populate ALL 5 device-referencing tables (`achievement_unlocks`, `sessions`, `game_runs`, `achievements`, `game_platform_playtime` both account-scoped & standalone/save). Execute both `detach_standalone` and `purge_standalone` end-to-end → final `DELETE FROM devices` succeeds with 0 `ON DELETE RESTRICT` errors, `PRAGMA foreign_key_check == []`, all surviving records keep valid FKs & immutable `origin_scope`/`ownership_origin`, and mid-workflow failure rolls back 100%. |
| `test_canonical_utc_timestamp_enforcement` **(Finding 6)** **[SQLite Direct]** | Reject malformed (`"not-a-date"`, `"2026-02-30T10:00:00.000Z"`), missing timezone (`"2026-12-26T10:00:00.000"`), missing milliseconds (`"2026-12-26T10:00:00Z"`), microsecond precision (`"2026-12-26T10:00:00.123456Z"`), and non-UTC offset (`"2026-12-26T12:00:00.000+02:00"`) in SQLite `CHECK`/triggers and `parse_canonical_utc_ms()`. Migration normalizes parseable offset/second-precision legacy timestamps cleanly and fails closed on naive/malformed historical rows. |
| `test_conservative_auto_fresh_classification` **(Finding 7)** | (1) Copied save during active session with `2m` playtime, `0` achievements, fresh OS `ctime`, and normal subsequent live progression → **`'uncertain'`** (NEVER `'auto_fresh'`!). (2) Any of the 12 current built-in read-only file parsers observing an unmatched save → **`'uncertain'`**. (3) Low-counter imported save with `0s` local play → **`'uncertain'`**. (4) Restored backup / replaced save during active session → **`'uncertain'`**. (5) Direct connector emitting verified `save_created` genesis event after recorded pre-session absence with no replacement/Tier 1 conflict → **`'auto_fresh'`**. |
| `test_migration_023_sql_splitting_and_dry_run_validation` **(Finding 8)** | (1) Incomplete SQL (`CREATE TABLE foo (`) raises `MigrationError`. (2) Syntactically invalid complete SQL (`CREAT TABL foo (id INT);`) passes `complete_statement()` yet is **CAUGHT by disposable `:memory:` v22 dry-run** before touching real DB. (3) Multiple statements on one line (`CREATE INDEX a ...; CREATE INDEX b ...;`) split cleanly into 2 statements. (4) All 11 `CREATE TRIGGER ... BEGIN ...; END;` blocks in `023` parse and execute sequentially inside one `BEGIN IMMEDIATE` transaction (zero `executescript()`), and mid-migration failure rolls back to v22. |
| `test_session_origin_scope` & `test_session_detachment_provenance` **[SQLite Direct]** | Verify `origin_scope` migration default, insert/immutability/update triggers, and post-detach/purge/delete provenance preservation (Q1–Q5). |
| `test_detached_session_playtime` | 3A (exact `110.0h` with `S_legacy=0h`, exact `DolphMain=105h`, `legacy_steam=100h`, Laptop `5h`), 3B (Collapse-First `110.0h – 124.0h` with `S_legacy=12h` & `inferred_delta`), 3C (purged account `4h` preserved in Q3). |
| `test_tier1_cross_device_fingerprint_matching` & `test_save_fingerprint_collisions` **[SQLite Direct]** | Unambiguous single-lineage & superseded matches inherit `'auto_fingerprint'`; multi-lineage conflicts (`|M| > 1`) force `'uncertain'`; Tier 2 formats store `save_fingerprint = NULL`. |
| `test_migrated_unknown_coverage_sessions_before_and_after_synced_at`, `test_playtime_delta_unknown_coverage`, `test_backward_exact_cutoff_monotonicity` **[SQLite Direct]** | Verify `unknown` `NULL` watermarks (`15–25h` across `synced_at`), off-tracker `inferred_delta` (`52–54h`), idempotent syncs, and monotonic watermark trigger. |
| `test_session_crossing_supersession_boundary`, `test_superseded_timestamp_ordering`, `test_concurrent_save_scan_sequence_allocation` **[SQLite Direct]** | Verify `[start, end)` boundary split, `+1ms` total duration invariance + `<= 1ms` attribution shift, and `BEGIN IMMEDIATE` `lineage_seq` concurrency. |
| `test_account_purge_event_dependencies` & `test_credential_cleanup_three_outcomes` **[SQLite Direct]** | Verify compatible vs. incompatible `record_event()` (`EventIdempotencyConflictError`), 3-outcome post-commit credential cleanup (Outcome C retry without touching DB), and standalone backup recovery + kernel lockfile release. |

---

## 12. Section-by-Section Correction Map, Remaining Assumptions & Readiness Assessment

### 12.1 Finding-to-Section Correction Map

| Rev 9 Finding | Updated Sections in `08-schema-v23-proposal-rev9.md` |
|---|---|
| Finding 1 — Master playtime lower-bound formula (`max(B_lo_sum, U_lo_max)`) | Section 0, 6.1, 6.2, 6.3 (Ex. 1–5), 11 |
| Finding 2 — Complete `impact_digest_v2` field inventory, mode flags & collision tuples | Section 0, 9.3A, 9.3B, 11 |
| Finding 3 — Genuine `achievement_events` immutability (`game_id` guard) | Section 0, 1.1, 2 (`achievement_events_game_id_guard`), 9.2, 10.3, 11 |
| Finding 4 — Durable `achievements.ownership_origin` after account detachment | Section 0, 1.2, 2 (`ownership_origin` + 3 triggers + rebuilt `achievements_identity`), 9.3A, 9.4, 10.3, 11 |
| Finding 5 — Complete FK-safe ordered Device Deletion workflows (`detach` & `purge`) | Section 0, 9.4 (Workflows 3 & 4), 11 |
| Finding 6 — Canonical UTC millisecond timestamp representation & enforcement | Section 0, 1.1, 2.1, 2 (`CHECK`s + 2 `sessions` triggers), 5.1, 10.3 (Step 4 & 7), 11 |
| Finding 7 — Conservative `auto_fresh` classification | Section 0, 1.1, 6.3 (Ex. 2), 7.1, 7.2, 11 |
| Finding 8 — `sqlite3.complete_statement()` vs. disposable `:memory:` SQL validation | Section 0, 2 header, 10.2, 10.3 (Step 2), 11 |

### 12.2 Remaining Assumptions, Limitations & Implementation-Verification Items
1. **SQLite `ON DELETE SET NULL` Trigger Execution Order (`achievement_events_game_id_guard`):** By design analysis, SQLite removes the parent row from `games` before executing child `ON DELETE SET NULL` updates, making `EXISTS (SELECT 1 FROM games WHERE id = OLD.game_id)` evaluate to `FALSE` during parent-game deletion and `TRUE` during manual unlinking. Because no SQL has been executed in this design-only phase, this exact behavior MUST be verified directly on the project's SQLite 3.49.1 runtime via `test_achievement_events_immutability` before shipping.
2. **Existing v22 Databases With Truly Corrupted/Naive Historical Timestamps:** Migration Step 4 intentionally fails closed (rather than guessing a timezone) if any existing v22 database contains a timezone-naive or unparseable timestamp string; a separate read-only diagnostic/repair helper may be desirable if any real-world legacy DB ever hits this condition.
3. **`auto_fresh` Coverage for Built-In Save Parsers:** Under Rev 9's strict zero-false-positive policy, all 12 current built-in read-only file parsers classify newly observed unmatched saves as `'uncertain'` until confirmed once by the user (`'user_confirmed'`) — an intentional conservative trade-off prioritizing archive accuracy over convenience.

### 12.3 Explicit Implementation-Readiness Assessment
**Ready for a separate implementation-readiness review.** All 8 Rev 9 technical findings (4 Critical, 3 High, 1 Medium) and all prior Rev 1–Rev 8 invariants are resolved with zero known mathematical contradictions, zero schema/trigger conflicts, and explicit separation of repository-verified facts, design verification, and unexecuted proposed tests.
