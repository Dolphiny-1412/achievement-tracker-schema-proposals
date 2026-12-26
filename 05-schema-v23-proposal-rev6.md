# Schema v23 Proposal — Final Rev 6 (First-Class Accounts, Devices & Multi-History Archive)

> **Document Status:** Final Implementation-Ready Technical Specification — Awaiting Explicit Approval  
> **Baseline Schema (Verified Read-Only):** Live SQLite Schema v22 (`001_initial.sql` through `022_game_ratings_and_notes.sql`; `PRAGMA user_version = 22`, untouched)  
> **Scope Notice:** Strictly design-only documentation. Zero application source code, database files, executable migration files, `.gitignore` entries, or runtime behaviors have been modified. All regression tests in Section 11 are **PROPOSED — NOT RUN**.

---

## 1. Product Model, Verified v22 Facts & Core Architectural Invariants

Schema v23 adds first-class **Account** and **Device** identities onto the existing canonical **Game** model without collapsing independent play histories or fabricating historical ownership.

### 1.1 Verified Live v22 Schema Baseline (Inspected From `src/achievement_tracker/migrations/001`–`022`)
The following facts were **verified directly** against the live v22 SQL migration files and `src/achievement_tracker/db.py`, `playtime.py`, `game_saves.py`, and `elden_ring_save.py`:
- **Live v22 tables (13 total):** `games`, `game_executables`, `game_aliases`, `game_external_ids`, `sessions`, `achievements`, `achievement_events`, `achievement_unlocks`, `achievement_hints`, `game_platform_playtime`, `game_runs`, `game_run_unlocks`, `game_collections`, `game_collection_items`, `friend_profiles` *(15 tables total including `game_collections`, `game_collection_items`, and `friend_profiles` added in `020_collections_and_friends.sql`)*.
- **Verified `achievements.source` domain (`001_initial.sql`):** `CHECK (source IN ('platform_import', 'community', 'emulator', 'game_connector', 'tracker_auto', 'tracker_manual', 'unknown'))`. Note: `'retroachievements'` is stored in `achievements.platform` (`004_metadata_and_platforms.sql`), **not** `achievements.source`.
- **Verified `achievement_events` foreign keys (`001_initial.sql`):** `achievement_events` has **only one FK**: `game_id INTEGER REFERENCES games(id) ON DELETE SET NULL`. It has **zero FKs referencing `achievements` or `achievement_unlocks`**. The FK points the opposite way: `achievement_unlocks.event_id INTEGER REFERENCES achievement_events(id) ON DELETE SET NULL`.
- **Verified `achievements` incoming child FKs:** Referenced by `achievement_unlocks(achievement_id) ON DELETE CASCADE`, `achievement_hints(achievement_id) ON DELETE CASCADE`, and `game_run_unlocks(achievement_id) ON DELETE CASCADE`.
- **Verified `game_platform_playtime` (`015_progress_and_playtime.sql`):** `PRIMARY KEY (game_id, platform)`, `game_id REFERENCES games(id) ON DELETE CASCADE`, **zero incoming child FKs, zero views, zero triggers** across all 22 migrations.
- **Verified `sessions` (`001_initial.sql`, `002_session_heartbeat.sql`):** UTC millisecond timestamps (`YYYY-MM-DDTHH:MM:SS.mmmZ`), `CHECK (ended_at IS NULL OR ended_at >= started_at)`, `CHECK ((ended_at IS NULL) = (end_reason IS NULL))`, `sessions_one_active_per_game UNIQUE(game_id) WHERE ended_at IS NULL`.
- **Verified `db.py` connection & runner:** `connect()` sets `isolation_level=None`, `PRAGMA foreign_keys = ON`, `PRAGMA busy_timeout = 30000`, `PRAGMA journal_mode = WAL`; `_apply()` currently wraps migrations using `conn.executescript()`.

### 1.2 Preserved Architectural Invariants
1. **Canonical Game Identity (`games`):** One canonical game row across platforms, accounts, and devices.
2. **Independent Account & Device Dimensions:** Account (`accounts`) and Device (`devices`) are independent nullable dimensions. Standalone `.exe` games never receive a synthetic launcher account.
3. **Zero Fabrication:** Never invent missing historical `account_id`, `device_id`, `lineage_id`, or overlap relationships.
4. **Strict 3-Way Trophy Vault Classification (Verified Against Live `achievements.source` Domain):**

| Vault Bucket | Authoritative SQL Classification (Mutually Exclusive & Exhaustive) | Examples |
|---|---|---|
| **Account Vaults** | `achievements.account_id IS NOT NULL` | Steam (`DolphMain`, `DolphAlt`), PSN (`elDolph`), Xbox, RetroAchievements, HoYoLAB, GOG, Epic, Valorant |
| **Unassigned Platform Records** | `achievements.account_id IS NULL` AND `(achievements.source = 'platform_import' OR (achievements.source = 'emulator' AND lower(coalesce(achievements.platform, '')) = 'retroachievements'))` | Legacy v22 Steam / PSN / Xbox / RetroAchievements imports whose owning account has not yet been verified or explicitly linked |
| **Standalone PC Archive** | `achievements.account_id IS NULL` AND `(achievements.source IN ('game_connector', 'tracker_manual', 'tracker_auto', 'community', 'unknown') OR (achievements.source = 'emulator' AND lower(coalesce(achievements.platform, '')) != 'retroachievements'))` | Standalone `.exe` games, direct save-file trackers, manual entries, local shadPS4/RPCS3 records without an online account |

5. **Achievement vs. Unlock Device Provenance Split:**
   - `achievements.account_id IS NOT NULL` **always** implies `achievements.device_id IS NULL` (enforced by triggers).
   - `achievements.device_id` scopes standalone per-PC progress histories only when `account_id IS NULL`.
   - `achievement_unlocks.device_id` records where an unlock was actually observed/earned (nullable when unknown) without tying an account-owned achievement exclusively to one PC.

---

## 2. Complete Proposed SQL DDL (`migrations/023_accounts_and_devices.sql`)

> **Design specification only — NOT created or executed.** Every statement executes sequentially via `conn.execute(stmt)` inside one Python-managed `BEGIN IMMEDIATE ... COMMIT` transaction with `PRAGMA foreign_keys = ON` already active. The migration SQL MUST NEVER toggle `PRAGMA foreign_keys`.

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
    created_at            TEXT NOT NULL CHECK (length(trim(created_at)) > 0),
    last_synced_at        TEXT,
    archived_at           TEXT,

    -- Strict biconditional identity-state constraint:
    --   unverified               <=> external_account_id IS NULL
    --   local_detected/verified  <=> external_account_id IS NOT NULL and non-blank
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
    first_seen_at  TEXT NOT NULL,
    last_synced_at TEXT NOT NULL,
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
    created_at   TEXT NOT NULL CHECK (length(trim(created_at)) > 0),
    last_seen_at TEXT,
    archived_at  TEXT
);

-- 3. Extend achievements & achievement_unlocks in-place (zero table rebuild;
--    all incoming FKs from achievement_unlocks, achievement_hints, game_run_unlocks untouched)
ALTER TABLE achievements ADD COLUMN account_id INTEGER REFERENCES accounts(id) ON DELETE RESTRICT;
ALTER TABLE achievements ADD COLUMN device_id  INTEGER REFERENCES devices(id)  ON DELETE RESTRICT;

CREATE TRIGGER achievements_account_device_insert
BEFORE INSERT ON achievements
WHEN NEW.account_id IS NOT NULL AND NEW.device_id IS NOT NULL
BEGIN
    SELECT RAISE(ABORT, 'account-owned achievements must have achievements.device_id = NULL');
END;

CREATE TRIGGER achievements_account_device_update
BEFORE UPDATE OF account_id, device_id ON achievements
WHEN NEW.account_id IS NOT NULL AND NEW.device_id IS NOT NULL
BEGIN
    SELECT RAISE(ABORT, 'account-owned achievements must have achievements.device_id = NULL');
END;

DROP INDEX achievements_identity;
CREATE UNIQUE INDEX achievements_identity
    ON achievements(
        ifnull(game_id, 0),
        source,
        ifnull(account_id, 0),
        ifnull(device_id, 0),
        key
    );
CREATE INDEX achievements_account ON achievements(account_id) WHERE account_id IS NOT NULL;
CREATE INDEX achievements_device  ON achievements(device_id)  WHERE device_id IS NOT NULL;

ALTER TABLE achievement_unlocks ADD COLUMN device_id INTEGER REFERENCES devices(id) ON DELETE RESTRICT;
CREATE INDEX achievement_unlocks_device ON achievement_unlocks(device_id) WHERE device_id IS NOT NULL;

-- 4. Extend sessions with immutable origin_scope + nullable device_id/account_id
--    Existing v22 rows automatically receive origin_scope = 'legacy_pre_v23',
--    account_id = NULL, device_id = NULL via column defaults (ZERO UPDATE statements).
ALTER TABLE sessions ADD COLUMN device_id    INTEGER REFERENCES devices(id)  ON DELETE RESTRICT;
ALTER TABLE sessions ADD COLUMN account_id   INTEGER REFERENCES accounts(id) ON DELETE RESTRICT;
ALTER TABLE sessions ADD COLUMN origin_scope TEXT NOT NULL DEFAULT 'legacy_pre_v23'
    CHECK (origin_scope IN ('legacy_pre_v23', 'account', 'standalone'));

-- Prevent any post-v23 insert from defaulting or explicitly using 'legacy_pre_v23',
-- and enforce exact initial ownership invariants on insert (without blocking later detachment).
CREATE TRIGGER sessions_origin_scope_insert
BEFORE INSERT ON sessions
WHEN NEW.origin_scope = 'legacy_pre_v23'
  OR (NEW.origin_scope = 'account' AND NEW.account_id IS NULL)
  OR (NEW.origin_scope = 'standalone' AND NEW.account_id IS NOT NULL)
BEGIN
    SELECT RAISE(ABORT, 'invalid sessions.origin_scope or initial account_id ownership on insert');
END;

-- Enforce strict immutability of origin_scope across all future updates,
-- including Account Detach, Account Purge, and Device Delete.
CREATE TRIGGER sessions_origin_scope_immutable
BEFORE UPDATE OF origin_scope ON sessions
WHEN NEW.origin_scope != OLD.origin_scope
BEGIN
    SELECT RAISE(ABORT, 'sessions.origin_scope is immutable');
END;

-- Prevent ownership updates from corrupting historical or standalone invariants
-- while permitting legitimate detachment (account_id -> NULL on 'account',
-- device_id -> NULL on 'account' or 'standalone', or OS-reinstall relinking on 'standalone'/'account').
CREATE TRIGGER sessions_origin_scope_update_guard
BEFORE UPDATE OF account_id, device_id ON sessions
WHEN (NEW.origin_scope = 'legacy_pre_v23' AND (NEW.account_id IS NOT NULL OR NEW.device_id IS NOT NULL))
  OR (NEW.origin_scope = 'standalone' AND NEW.account_id IS NOT NULL)
BEGIN
    SELECT RAISE(ABORT, 'sessions ownership update violates origin_scope invariant');
END;

CREATE INDEX sessions_device       ON sessions(device_id)  WHERE device_id IS NOT NULL;
CREATE INDEX sessions_account      ON sessions(account_id) WHERE account_id IS NOT NULL;
CREATE INDEX sessions_origin_scope ON sessions(game_id, origin_scope);

-- Extend game_runs in-place (existing v22 runs stay NULL/NULL)
ALTER TABLE game_runs ADD COLUMN account_id INTEGER REFERENCES accounts(id) ON DELETE RESTRICT;
ALTER TABLE game_runs ADD COLUMN device_id  INTEGER REFERENCES devices(id)  ON DELETE RESTRICT;

-- 5. Rebuild game_platform_playtime (verified 0 incoming FKs, 0 views, 0 triggers;
--    adds exact/inferred coverage watermarks + save-lineage continuity & strict supersession ordering)
CREATE TABLE game_platform_playtime_v23 (
    id                      INTEGER PRIMARY KEY,
    game_id                 INTEGER NOT NULL REFERENCES games(id)    ON DELETE CASCADE,
    platform                TEXT NOT NULL CHECK (length(trim(platform)) > 0),
    account_id              INTEGER          REFERENCES accounts(id) ON DELETE RESTRICT,
    device_id               INTEGER          REFERENCES devices(id)  ON DELETE RESTRICT,
    playtime_seconds        REAL NOT NULL DEFAULT 0 CHECK (playtime_seconds >= 0),
    synced_at               TEXT NOT NULL CHECK (length(trim(synced_at)) > 0),
    counter_covered_until   TEXT CHECK (counter_covered_until IS NULL OR length(trim(counter_covered_until)) > 0),
    exact_covered_until     TEXT CHECK (exact_covered_until IS NULL OR length(trim(exact_covered_until)) > 0),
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
    superseded_at           TEXT CHECK (superseded_at IS NULL OR length(trim(superseded_at)) > 0),
    lineage_seq             INTEGER CHECK (lineage_seq IS NULL OR lineage_seq >= 1),

    -- Coverage watermark invariants (explicitly NULL-safe):
    --   * 'exact' requires counter_covered_until NOT NULL and exact_covered_until == counter_covered_until
    --   * exact_covered_until can never exceed counter_covered_until
    CHECK (
        coverage_mode != 'exact'
        OR (counter_covered_until IS NOT NULL AND exact_covered_until = counter_covered_until)
    ),
    CHECK (
        exact_covered_until IS NULL
        OR counter_covered_until IS NULL
        OR exact_covered_until <= counter_covered_until
    ),

    -- Strict pairing: lineage_id and lineage_confidence must be both NULL or both non-NULL
    CHECK ((lineage_id IS NULL) = (lineage_confidence IS NULL)),

    -- Explicitly NULL-safe: auto_fingerprint requires a non-NULL, non-blank save_fingerprint
    CHECK (
        lineage_confidence IS NULL
        OR lineage_confidence != 'auto_fingerprint'
        OR save_fingerprint IS NOT NULL
    ),

    -- Exhaustive valid combinations for non-save vs legacy/unknown-device save vs device-scoped save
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
                -- Migrated v22 legacy save row or unknown-device/detached save row (no device lineage metadata)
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
                -- v23 device-scoped save row (requires lineage_id, confidence, first_observed, and lineage_seq)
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

-- Lossless v22 -> v23 copy (zero fabricated account_id, device_id, exact_covered_until, or lineage_id)
INSERT INTO game_platform_playtime_v23 (
    game_id, platform, account_id, device_id,
    playtime_seconds, synced_at, counter_covered_until, exact_covered_until, coverage_mode
)
SELECT
    game_id, platform, NULL, NULL,
    playtime_seconds, synced_at, synced_at, NULL, 'unknown'
FROM game_platform_playtime;

DROP TABLE game_platform_playtime;
ALTER TABLE game_platform_playtime_v23 RENAME TO game_platform_playtime;

-- NULL-safe identity index across all scopes, lineages, and per-device lineage_seq
CREATE UNIQUE INDEX game_platform_playtime_identity
    ON game_platform_playtime(
        game_id,
        platform,
        ifnull(account_id, 0),
        ifnull(device_id, 0),
        ifnull(lineage_id, ''),
        ifnull(lineage_seq, 0)
    );

-- At most ONE active (non-superseded) save lineage per (game_id, device_id)
CREATE UNIQUE INDEX game_platform_playtime_one_active_save_per_device
    ON game_platform_playtime(game_id, device_id)
    WHERE platform = 'save' AND device_id IS NOT NULL AND superseded_at IS NULL;

-- Strictly unique monotonic sequence number per (game_id, device_id) for deterministic ordering
CREATE UNIQUE INDEX game_platform_playtime_save_seq
    ON game_platform_playtime(game_id, device_id, lineage_seq)
    WHERE platform = 'save' AND device_id IS NOT NULL;

CREATE INDEX game_platform_playtime_account ON game_platform_playtime(account_id) WHERE account_id IS NOT NULL;
CREATE INDEX game_platform_playtime_device  ON game_platform_playtime(device_id)  WHERE device_id IS NOT NULL;
CREATE INDEX game_platform_playtime_lineage ON game_platform_playtime(game_id, lineage_id) WHERE lineage_id IS NOT NULL;
```

### 2.1 Valid `game_platform_playtime` Field Combinations Matrix

| Row Case | `platform` | `account_id` | `device_id` | `lineage_id` | `lineage_confidence` | `first_obs` | `save_fp` | `superseded_at` | `lineage_seq` | Allowed? |
|---|---|---|---|---|---|---|---|---|---|---|
| Non-save platform (`steam`, `psn`, `xbox`, `epic`, `gog`, etc.) | `!= 'save'` | NULL / INT | NULL / INT | NULL | NULL | NULL | NULL | NULL | NULL | **Yes** |
| Legacy v22 migrated `save` (or unknown-device / detached `save`) | `'save'` | NULL | NULL | NULL | NULL | NULL | NULL | NULL | NULL | **Yes** |
| Device-scoped `save` — reliable fingerprint match | `'save'` | NULL | `2` | `'lin_1'` | `'auto_fingerprint'` | `<= playtime` | non-empty | NULL / ISO | `>= 1` | **Yes** |
| Device-scoped `save` — verified fresh creation | `'save'` | NULL | `2` | `'lin_2'` | `'auto_fresh'` | `<= playtime` | NULL / non-empty | NULL / ISO | `>= 1` | **Yes** |
| Device-scoped `save` — ambiguous / imported | `'save'` | NULL | `2` | `'lin_2'` | `'uncertain'` | `<= playtime` | NULL / non-empty | NULL / ISO | `>= 1` | **Yes** |
| Device-scoped `save` — user confirmed | `'save'` | NULL | `2` | `'lin_1'` / `'lin_2'` | `'user_confirmed'` | `<= playtime` | NULL / non-empty | NULL / ISO | `>= 1` | **Yes** |
| Same-device reset (`lin_1` frozen seq=1, `lin_2` active seq=2) | `'save'` | NULL | `1` | `'lin_1'` + `'lin_2'` | valid | valid | valid | old=ISO, new=NULL | `1`, `2` | **Yes** |
| Empty/blank `lineage_id` or `save_fingerprint` | any | any | any | `''` / `'   '` | any | any | any | any | any | **Rejected (`CHECK`)** |
| `auto_fingerprint` with `save_fingerprint IS NULL` | `'save'` | NULL | `1` | `'lin_1'` | `'auto_fingerprint'` | `0` | NULL | NULL | `1` | **Rejected (`CHECK`)** |
| `platform = 'save'` with `account_id IS NOT NULL` | `'save'` | `1` | `1` | `'lin_1'` | `'auto_fresh'` | `0` | NULL | NULL | `1` | **Rejected (`CHECK`)** |
| `coverage_mode = 'exact'` with `exact_covered_until != counter_covered_until` | any | any | any | any | any | any | any | any | any | **Rejected (`CHECK`)** |
| Two active (`superseded_at IS NULL`) saves on same `(game_id, device_id)` | `'save'` | NULL | `1` | `'lin_1'` & `'lin_2'` | valid | valid | valid | both NULL | `1`, `2` | **Rejected (`UNIQUE`)** |

---

## 3. Account Identity Verification, Reconciliation & Credential Namespacing

1. **Unverified Bootstrap:** Legacy v22 credentials or provider labels may bootstrap an `accounts` row with `identity_state = 'unverified'`, `external_account_id = NULL`, `is_default = 1`. Bootstrapped accounts are never treated as `'verified'` until an authenticated platform API response confirms their external ID, and historical v22 records are never backfilled onto them.
2. **Exact Authenticated Sync Reconciliation:**
   - Verified external ID `E` owned by another verified account `B != A` → **HARD REFUSE (`AccountIdentityConflictError`)**.
   - Account `A` already has a different `external_account_id != E` → **HARD REFUSE (`AccountIdentityConflictError`)**.
   - Unverified `A` (`external_account_id IS NULL`) with no existing owner of `E` → reconcile in-place (`external_account_id = E, identity_state = 'verified'`).
   - Unverified `A` (with zero owned DB rows) matching keyless `local_detected` row `L` on exact API-verified `E` → bind `A`'s `credential_namespace` onto `L`, upgrade `L` to `'verified'`, delete empty shell `A`. If both hold rows → do not auto-merge; prompt user confirmation.
3. **Zero-Heuristic Steam Offline Discovery (`loginusers.vdf`):**
   - Exact `external_account_id = SteamID64` exists → use directly.
   - No exact match → **NEVER** auto-link to any `unverified` Steam account based on `display_name == PersonaName` or `"Steam"`. Create a separate keyless `local_detected` row and show a non-blocking *Confirm Account Link* prompt.
4. **Credential Namespacing:** OS Credential Manager keys use `AchievementTracker:acct:<credential_namespace>:<secret_name>`, retaining legacy `AchievementTracker:<provider>:<secret_name>` as a read-fallback for the default migrated account until rotated. Zero secrets in SQLite, exports, Friend Snapshots, logs, or Git.

---

## 4. Privacy-First Per-PC Device Identification

- **No `MachineGuid` / `COMPUTERNAME` Identity Derivation:** Never hash registry `MachineGuid` or use hostnames as primary identifiers.
- **Stable Per-PC Random UUIDv4:** Stored locally on each host PC at `%LOCALAPPDATA%\AchievementTracker\local_device_id.json` (`{"device_uid": "<uuid4>", "created_at": "<UTC>"}`).
- **Portable USB Mode:** Because `local_device_id.json` resides on each host PC rather than the USB drive, moving a Portable USB drive between Desktop and Laptop cleanly tracks distinct `device_id`s in the shared portable SQLite archive.
- **Unknown Device Mode:** If `local_device_id.json` is unwritable (e.g., locked kiosk profile), runs honestly with `device_id = NULL` (and `origin_scope = 'standalone'` or `'account'` per session type — never `'legacy_pre_v23'`), with an explicit UI indicator.
- **OS Reinstall Recovery:** Settings → *This Device → Link to Existing PC* lets the user explicitly re-bind `local_device_id.json` to an existing PC record.

---

## 5. Immutable Session Provenance Model & Authoritative Queries

### 5.1 Complete 5-Category Provenance Classification

| `origin_scope` | `account_id` | `device_id` | Meaning & How Created | Playtime Aggregation Role |
|---|---|---|---|---|
| `'legacy_pre_v23'` | `NULL` | `NULL` | **Historical v22 session** (migrated via column `DEFAULT`; impossible to insert post-v23; immutable forever) | Enters **Historical Pool** ($S_{\text{legacy}}$); exact when no legacy PC platform counter or uncertain save exists; participates in honest `[lower, upper]` bounds when potentially overlapping legacy PC counters exist (Section 6). Never claimed by new saves or accounts. |
| `'account'` | Non-NULL (`A`) | Known (`D`) or `NULL` | **Active account session** (post-v23 play under account `A`, including Unknown-Device mode) | Reconciled strictly against Account `A`'s platform counter(s) via Section 7's exact/inferred/unknown coverage model. |
| `'account'` | `NULL` | Known (`D`) or `NULL` | **Detached account session** (created under an account later detached via Workflow 1 or purged via Workflow 2; `origin_scope` stays `'account'`) | **NEVER** enters standalone saves or legacy sessions. Reconciled against unassigned detached PC platform rows (potentially overlapping bounds if such rows exist), OR added directly to Global Historical Playtime as **Detached Account Session History** when no unassigned detached PC row exists (e.g., after Account Purge). |
| `'standalone'` | `NULL` | Known (`D`) | **Device-scoped standalone session** (post-v23 non-account play on identifiable PC `D`) | Attributed strictly to device `D`'s save-lineage windows $[w_{\text{start}}(r_k), w_{\text{end}}(r_k))$ if `D` has save rows, or directly to confirmed independent standalone playtime ($T_{\text{indep}}$) if `D` has no save rows. |
| `'standalone'` | `NULL` | `NULL` | **Unknown-device (Kiosk) or device-deleted standalone session** (post-v23 standalone play with `device_id IS NULL`; `origin_scope` stays `'standalone'`) | **NEVER** enters `'legacy_pre_v23'`. Reconciled with an unknown-device/detached post-v23 `save` row if present, or added directly to Post-v23 Standalone Playtime ($T_{\text{standalone\_post\_v23}}$) so Device Deletion can **never** cause post-v23 standalone hours to be swallowed by legacy launcher floors. |

### 5.2 Authoritative SQL Queries (Provenance-Driven — Zero Inference From NULL Columns)

```sql
-- Q1. Historical v22 sessions (strictly pre-v23; immune to Device Delete, Account Detach/Purge, Kiosk)
SELECT id, started_at, ended_at, last_seen_at, end_reason
FROM sessions
WHERE game_id = :game_id
  AND origin_scope = 'legacy_pre_v23'
ORDER BY started_at ASC;

-- Q2. Active account sessions for Account A (across all devices, including Unknown Device)
SELECT id, device_id, started_at, ended_at, last_seen_at, end_reason
FROM sessions
WHERE game_id = :game_id
  AND origin_scope = 'account'
  AND account_id = :account_id
ORDER BY started_at ASC;

-- Q3. Detached account sessions (from detached or purged accounts; NEVER mixed into standalone!)
SELECT id, device_id, started_at, ended_at, last_seen_at, end_reason
FROM sessions
WHERE game_id = :game_id
  AND origin_scope = 'account'
  AND account_id IS NULL
ORDER BY started_at ASC;

-- Q4. Device-scoped post-v23 standalone sessions for Device D (eligible for D's save-lineage windows;
--     NEVER includes legacy_pre_v23 sessions AND NEVER includes detached account sessions!)
SELECT id, started_at, ended_at, last_seen_at, end_reason
FROM sessions
WHERE game_id = :game_id
  AND origin_scope = 'standalone'
  AND device_id = :device_id
ORDER BY started_at ASC;

-- Q5. Unknown-device or device-deleted post-v23 standalone sessions (NEVER classified as legacy!)
SELECT id, started_at, ended_at, last_seen_at, end_reason
FROM sessions
WHERE game_id = :game_id
  AND origin_scope = 'standalone'
  AND device_id IS NULL
ORDER BY started_at ASC;
```

Notice that Q1, {Q2(A)}, Q3, {Q4(D)}, and Q5 form a **mathematically disjoint, exhaustive partition** of every row in `sessions` for game `G`.

---

## 6. Unified Playtime Reconciliation & Uncertainty Model

### 6.1 Four-Category Playtime Classification (Audit of Every `MAX()` and Summation)

Every playtime combination in Sections 6 and 7 obeys this strict classification — **never** using `MAX()` as an exact total where overlap is unproven:

| Relationship Category | Combination Operation | Exact or Bounded? | Examples |
|---|---|---|---|
| **1. Confirmed Independent** | **SUM** (adds equally to `lower` and `upper`) | **Exact** | Distinct accounts (`DolphMain` + `DolphAlt`); console vs. PC (`PSN` + `Steam`); pre-v23 `legacy_pre_v23` sessions vs. post-v23 verified `auto_fresh` save (`10h + 3h = 13h`); distinct non-save post-v23 standalone devices; `user_confirmed` separate saves; post-watermark sessions under `coverage_mode = 'exact'`. |
| **2. Confirmed Overlapping** | **`MAX()` / interval union $U(\cdot)$** | **Exact** | Two save rows sharing a reliable `auto_fingerprint` or `user_confirmed` same `lineage_id`; overlapping wall-clock timestamps within the same account or same lineage; sessions $\le$ `exact_covered_until` under `coverage_mode = 'exact'`. |
| **3. Potentially Overlapping** | **Explicit `[lower, upper]` bounds** (`playtime_uncertain = True`) | **Bounded** (NEVER shown as exact!) | Legacy `S_legacy` vs. legacy PC counters (`15h` sessions + `10h` legacy Steam → **`15–25h`**); pre-populated imported save over historical sessions (`10h` + `12h` → **`12–22h`**); multiple `uncertain` saves; `coverage_mode = 'inferred_delta'` or `'unknown'` counters vs. local sessions; detached account sessions vs. unassigned detached PC launcher rows. |
| **4. Unattributed Historical** | Preserved intact (`origin_scope = 'legacy_pre_v23'`); exact when solo, bounded when potentially overlapping | **Exact if solo; Bounded if overlapping** | `10h` legacy sessions with no legacy PC counter → exact `10.0h`; `15h` legacy sessions with `10h` legacy Steam → `15.0h – 25.0h`. |

### 6.2 Interval Primitives
- Closed session interval: `[started_at, ended_at]`; active session interval: `[started_at, max(last_seen_at, started_at)]`.
- $U(S)$: total seconds of the merged non-overlapping interval union of session set $S$.
- $U_{\text{after}}(S, t) = U(\{[\max(s, t), e] : [s, e] \in S,\; e > t\})$ if $t \neq \text{NULL}$, else $U(S)$.
- $U_{\text{window}}(S, a, b) = U(\{[\max(s, a), \min(e, b)] : [s, e] \in S,\; \min(e, b) > \max(s, a)\})$ (clamping `NULL` endpoints to $\pm\infty$).

### 6.3 Legacy Historical Pool Reconciliation (Exact Bounds — No Undercounting, No Double-Counting)

Define $\mathcal{P}_{\text{pc}} = \{\text{'steam'}, \text{'epic'}, \text{'gog'}\}$ and $\mathcal{P}_{\text{remote}} = \{\text{'psn'}, \text{'xbox'}, \text{'retroachievements'}, \text{'hoyolab'}, \text{'valorant'}, \text{'shadps4'}, \text{'rpcs3'}\}$.

For canonical game `G`, let:
- $S_{\text{legacy}}$ = sessions from Q1 (`origin_scope = 'legacy_pre_v23'`).
- $L_{\text{pc}}(P)$ = `playtime_seconds` of legacy row `(G, P, account_id=NULL, device_id=NULL)` for $P \in \mathcal{P}_{\text{pc}}$ (`0` if absent), watermark $t_{\text{pc}}(P) = \text{counter\_covered\_until}$.
- $L_{\text{save}}$ = `playtime_seconds` of `(G, 'save', account_id=NULL, device_id=NULL)` (`0` if absent), watermark $t_{\text{ls}} = \text{counter\_covered\_until}$.
- Account-scoped PC launcher bounds: for each $P \in \mathcal{P}_{\text{pc}}$, let $[A_{\text{lo}}(P), A_{\text{hi}}(P)] = \sum_{A \text{ on } P} [T_{\text{acct\_lo}}(G, P, A),\; T_{\text{acct\_hi}}(G, P, A)]$ (computed by Section 7).
- **Per-platform legacy floor (same platform `P`, preventing legacy `(P, NULL, NULL)` from double-counting with accounts on `P`):**
  - For each $P \in \mathcal{P}_{\text{pc}}$:
    - $P_{\text{lo}}(P) = \max(A_{\text{lo}}(P),\; L_{\text{pc}}(P))$
    - $P_{\text{hi}}(P) = \max(A_{\text{hi}}(P),\; L_{\text{pc}}(P))$
    - *(Each legacy platform row $L_{\text{pc}}(P)$ is included at most once inside its own platform `P` — never counted twice when accounts on `P` sync.)*
  - Let $P_{\text{pc\_lo}} = \sum_{P \in \mathcal{P}_{\text{pc}}} P_{\text{lo}}(P)$ and $P_{\text{pc\_hi}} = \sum_{P \in \mathcal{P}_{\text{pc}}} P_{\text{hi}}(P)$.
- **Historical overlap between $S_{\text{legacy}}$ and legacy PC counters ($L_{\text{pc\_sum}} = \sum_{P \in \mathcal{P}_{\text{pc}}} L_{\text{pc}}(P)$, $L_{\text{save}}$):**
  - **Case H1 — Pure Historical Sessions Only ($L_{\text{pc\_sum}} = 0$ and $L_{\text{save}} = 0$ and $P_{\text{pc\_lo}} = 0$):**
    - Zero overlapping counter exists → **EXACT:**
      $$H_{\text{lo}} = H_{\text{hi}} = U(S_{\text{legacy}})$$
    - *Example (`10h` pre-v23 sessions + `3h` post-v23 verified `auto_fresh` save):* $H_{\text{lo}} = H_{\text{hi}} = 10.0\text{h}$; $+ 3.0\text{h} = \mathbf{13.0\text{h}}$ (**exact**, `playtime_uncertain = False`).
  - **Case H2 — Historical Sessions + Legacy PC Counter(s) (Potentially Overlapping):**
    - Let $t_{\text{hist}} = \max(\{t_{\text{pc}}(P) : L_{\text{pc}}(P) > 0\} \cup (\{t_{\text{ls}}\} \text{ if } L_{\text{save}} > 0 \text{ else } \emptyset))$ be the latest legacy PC sync timestamp.
    - Sessions in $S_{\text{legacy}}$ strictly after $t_{\text{hist}}$, namely $S_{\text{legacy\_post}} = U_{\text{after}}(S_{\text{legacy}}, t_{\text{hist}})$, occurred **after** the legacy counter was synced and cannot be inside it (confirmed non-overlapping with the legacy counter).
    - Pre-watermark sessions $S_{\text{legacy\_pre}} = U(S_{\text{legacy}}) - S_{\text{legacy\_post}}$ have **unknown overlap** with $L_{\text{pc\_sum}}$ and $L_{\text{save}}$:
      - **Lower bound (maximum plausible overlap between historical PC sources):**
        $$H_{\text{lo}} = \max\Big(U(S_{\text{legacy}}),\; P_{\text{pc\_lo}} + S_{\text{legacy\_post}},\; L_{\text{save}} + S_{\text{legacy\_post}}\Big)$$
      - **Upper bound (zero overlap between distinct historical PC sources — each source counted strictly once):**
        $$H_{\text{hi}} = P_{\text{pc\_hi}} + L_{\text{save}} + U(S_{\text{legacy}})$$
    - **Verification on Required Example (`15h` historical sessions + `10h` legacy Steam counter, all pre-watermark):**
      - $U(S_{\text{legacy}}) = 15.0\text{h}$, $S_{\text{legacy\_post}} = 0$, $P_{\text{pc\_lo}} = P_{\text{pc\_hi}} = 10.0\text{h}$, $L_{\text{save}} = 0$.
      - $H_{\text{lo}} = \max(15.0,\; 10.0 + 0) = \mathbf{15.0\text{h}}$.
      - $H_{\text{hi}} = 10.0 + 0 + 15.0 = \mathbf{25.0\text{h}}$.
      - **Result: `15.0h – 25.0h` (`playtime_uncertain = True`)** — never displayed as an exact `15.0h`!
    - **Verification on Zero Legacy Sessions (`0h` legacy sessions + `100h` legacy Steam + `DolphMain 105h` + `DolphAlt 18h` + `elDolph 62h`):**
      - $U(S_{\text{legacy}}) = 0$, $P_{\text{pc\_lo}} = P_{\text{pc\_hi}} = 123.0\text{h}$ (assuming exact coverage), PSN = `62.0h` → **exact `185.0h`** (`playtime_uncertain = False`, zero legacy double-count!).
    - **Verification on Detached Account Sessions ($S_{\text{acct\_detached}}$, Q3):**
      - If unassigned detached PC platform playtime rows exist (`account_id IS NULL` with `platform IN P_pc` after Account Detach), $S_{\text{acct\_detached}}$ enters `[max(P_lo, U), P_hi + U]` (potentially overlapping); if no unassigned detached PC platform row exists (e.g., after Account Purge), $U(S_{\text{acct\_detached}})$ adds directly to both `lower` and `upper` as **Detached Account Session History** — never dropped and never counted as standalone!

### 6.4 Multiple Uncertain Lineages & State-Based Bound Recomputation (Correction 5)

**Rule:** Never blindly apply $+\Delta$ to both `lower` and `upper` when an uncertain lineage grows. Always recompute bounds from the **complete current state**:

1. **Confirmed Independent Playtime $[T_{\text{indep\_lo}}, T_{\text{indep\_hi}}]$:**
   - Sum of all components confirmed independent of $\mathcal{L}_{\text{unc}}$:
     - Console / remote platforms $\sum_{P \in \mathcal{P}_{\text{remote}}} [\max(A_{\text{lo}}(P), L_{\text{legacy}}(P)),\; \max(A_{\text{hi}}(P), L_{\text{legacy}}(P))]$,
     - Non-save post-v23 standalone devices $\sum_{D : R(G,D)=\emptyset} U(S_{\text{standalone\_dev}}(D))$,
     - Post-v23 unscoped standalone sessions $U(S_{\text{standalone\_unscoped}})$ (Q5, when no unknown-device save row overlaps them),
     - Post-v23 detached account sessions $U(S_{\text{acct\_detached}})$ (Q3, when no unassigned detached PC row overlaps them),
     - Verified `auto_fresh` save lineages and `user_confirmed` separate save lineages provably disjoint from $\mathcal{L}_{\text{unc}}$.
2. **Compatible Historical / Confirmed Bases $\mathcal{B}_{\text{compat}} = \{[b_{1,\text{lo}}, b_{1,\text{hi}}], \dots, [b_{p,\text{lo}}, b_{p,\text{hi}}]\}$:**
   - Existing histories that $\mathcal{L}_{\text{unc}}$ could plausibly overlap (such as $[H_{\text{lo}}, H_{\text{hi}}]$ on a pure standalone game when $H_{\text{hi}} > 0$, plus any prior save lineage not confirmed separate from $\mathcal{L}_{\text{unc}}$).
   - Let $B_{\text{lo\_sum}} = \sum_j b_{j,\text{lo}}$, $B_{\text{hi\_sum}} = \sum_j b_{j,\text{hi}}$, and $B_{\text{lo\_max}} = \max_j b_{j,\text{lo}}$ (`0` if empty).
3. **Current Uncertain Lineages $\mathcal{L}_{\text{unc}} = \{U_1, \dots, U_k\}$:**
   - Each $U_i$ has its current recomputed lineage total $T_i = T_{\text{lineage}}(U_i)$ (Section 8.2).
   - Let $U_{\max} = \max_{1 \le i \le k} T_i$ (`0` if empty) and $U_{\text{sum}} = \sum_{i=1}^k T_i$.

**Complete Recomputation Formula:**
- **When $\mathcal{L}_{\text{unc}} = \emptyset$:**
  $$T_{\text{lower}} = T_{\text{indep\_lo}} + B_{\text{lo\_sum}}, \qquad T_{\text{upper}} = T_{\text{indep\_hi}} + B_{\text{hi\_sum}}$$
- **When $\mathcal{L}_{\text{unc}} \neq \emptyset$:**
  $$T_{\text{lower}} = T_{\text{indep\_lo}} + \big(B_{\text{lo\_sum}} - B_{\text{lo\_max}}\big) + \max\big(B_{\text{lo\_max}},\; U_{\max}\big)$$
  $$T_{\text{upper}} = T_{\text{indep\_hi}} + B_{\text{hi\_sum}} + U_{\text{sum}}$$
- `playtime_uncertain = (T_upper > T_lower)`.

#### Four Required Worked Examples (Verified Internally Consistent)
Starting state for Examples 1–4: $T_{\text{indep}} = 0$, $\mathcal{B}_{\text{compat}} = \{[10\text{h}, 10\text{h}]\}$ (historical sessions `10h`), $\mathcal{L}_{\text{unc}} = \{U_1 = 15\text{h},\; U_2 = 8\text{h}\}$.  
Baseline: $T_{\text{lower}} = \max(10, 15, 8) = \mathbf{15.0\text{h}}$, $T_{\text{upper}} = 10 + 15 + 8 = \mathbf{33.0\text{h}}$ (**`15.0h – 33.0h`**).

1. **Growth of the largest uncertain lineage ($U_1: 15\text{h} \to 18\text{h}$, $+3\text{h}$):**
   - $U_{\max} = \max(18, 8) = 18\text{h}$, $U_{\text{sum}} = 18 + 8 = 26\text{h}$.
   - $T_{\text{lower}} = \max(10, 18) = \mathbf{18.0\text{h}}$; $T_{\text{upper}} = 10 + 26 = \mathbf{36.0\text{h}}$ → **`18.0h – 36.0h`** (both bounds rise by `+3h`).
2. **Growth of a smaller uncertain lineage ($U_2: 8\text{h} \to 11\text{h}$, $+3\text{h}$; $U_1$ stays `15h`):**
   - $U_{\max} = \max(15, 11) = 15\text{h}$, $U_{\text{sum}} = 15 + 11 = 26\text{h}$.
   - $T_{\text{lower}} = \max(10, 15) = \mathbf{15.0\text{h}}$ (**lower bound unchanged!**); $T_{\text{upper}} = 10 + 26 = \mathbf{36.0\text{h}}$ (`+3h`) → **`15.0h – 36.0h`**.
   - *(If $U_2$ later grows from `11h` to `17h`, overtaking $U_1 = 15\text{h}$, $U_{\max}$ becomes `17h` → $T_{\text{lower}} = \mathbf{17.0\text{h}}$ (`+2h` overshoot only), $T_{\text{upper}} = 10 + 15 + 17 = \mathbf{42.0\text{h}}$ (`+6h`).)*
3. **$U_1 (15\text{h})$ and $U_2 (8\text{h})$ confirmed as the SAME lineage (`lineage_id = 'lin_1'`, `lineage_confidence = 'user_confirmed'`):**
   - Both rows now aggregate within `lin_1`: $T_{\text{lineage}}(\text{lin\_1}) = \max(15, 8) = 15.0\text{h}$.
   - If overlap with the `10h` historical base remains unknown: $T_{\text{lower}} = \max(10, 15) = \mathbf{15.0\text{h}}$, $T_{\text{upper}} = 10 + 15 = \mathbf{25.0\text{h}}$ → **`15.0h – 25.0h`** (width shrinks from `18h` to `10h`). If no historical base existed, collapses to exact **`15.0h`**.
4. **$U_1 (15\text{h})$ and $U_2 (8\text{h})$ confirmed as INDEPENDENT of each other:**
   - *4a (Confirmed independent of each other AND separate from the `10h` historical base):* $\mathcal{L}_{\text{unc}} = \emptyset$, $T_{\text{indep}} = 15 + 8 = 23\text{h}$, $B_{\text{sum}} = 10\text{h}$ → exact **`33.0h`** (`playtime_uncertain = False`).
   - *4b (Confirmed independent of each other, while overlap with the `10h` historical base remains unknown):* Because `10h` can overlap at most one of the two independent saves, $T_{\text{lower}} = (15 + 8) + \max(0,\; 10 - \max(15, 8)) = \mathbf{23.0\text{h}}$, $T_{\text{upper}} = 10 + 15 + 8 = \mathbf{33.0\text{h}}$ → **`23.0h – 33.0h`**.

*Also verified on the Rev 5 single-uncertain example:* `10h` historical + `12h` imported save → **`12.0h – 22.0h`**; adding subsequent confirmed independent `+3h` in $T_{\text{indep}}$ → **`15.0h – 25.0h`**.

### 6.5 Uniform Uncertainty Representation Across All Views & Aggregates
All API payloads use one uniform contract:  
`{"playtime_seconds": T_lower, "playtime_lower_bound_seconds": T_lower, "playtime_upper_bound_seconds": T_upper, "playtime_uncertain": bool, "uncertain_game_count": int}`

- **Game Page (Unified):** Displays exact scalar when `T_lower == T_upper`, or explicit range `T_lower – T_upper` (never presenting `T_lower` as exact!) when `playtime_uncertain = True`.
- **Account Vaults (`account_id = A`):** Reflects Account `A`'s exact or inferred-delta bounds from Section 7 (never includes standalone `save` rows or `legacy_pre_v23` sessions).
- **Standalone PC Archive:** Sums `g.lower` and `g.upper` independently across standalone games.
- **Device View (`device_id = D`):** Shows exact local sessions recorded on `D` (`U(sessions WHERE device_id = D)`) alongside per-game save counters and an explicit continuity badge if uncertain.
- **Dashboard, Global Vault & Aggregate Profile Stats:** Sums `T_lower` and `T_upper` independently across included games (`total_lower = sum(g.lower)`, `total_upper = sum(g.upper)`), displaying explicit range `total_lower – total_upper` + `uncertain_game_count` whenever `total_upper > total_lower`.

---

## 7. Corrected Sync Time vs. Counter Coverage Watermark Model (Correction 3)

### 7.1 Field Semantics
- **`synced_at`:** Timestamp of last successful sync (UI freshness only; **never** clips local sessions).
- **`counter_covered_until`:** Latest coverage watermark (exact OR inferred_delta). Used for the **lower bound**.
- **`exact_covered_until`:** Latest **proven exact** coverage watermark. Advances **ONLY** when `coverage_mode = 'exact'`. Used for the **upper bound** so inferred consumption is never mistaken for mathematical proof.
- **`coverage_mode`:**
  - `'exact'`: Source provides reliable proof that local sessions up to `counter_covered_until` are represented in `playtime_seconds` (e.g., local save written on this PC matching the active local session, or a platform API exposing exact session coverage). Enforced by SQL `CHECK`: `exact_covered_until = counter_covered_until`.
  - `'inferred_delta'`: Cumulative counter increased without a coverage timestamp (Steam Web API, PSN, Xbox). Chronological delta allocation advances `counter_covered_until` (lower bound) while leaving `exact_covered_until` untouched (upper bound), exposing the honest uncertainty width!
  - `'unknown'`: Migrated v22 baseline or initial uncalibrated counter where coverage of local sessions cannot be established (`exact_covered_until IS NULL`).

### 7.2 Revised Delta-Consumption Pseudocode & Bounds Formula

```python
def apply_counter_sync(row, incoming_secs, now_iso, scope_sessions, source_exact_cutoff=None):
    # 1. Stale or lower counter (monotonic guard — never decreases, strictly preserves watermarks)
    if incoming_secs < row.playtime_seconds:
        return row.replace(synced_at=now_iso)

    # 2. Unchanged counter (strictly idempotent — pending local sessions stay untouched)
    if incoming_secs == row.playtime_seconds:
        if source_exact_cutoff is not None and source_exact_cutoff >= (row.exact_covered_until or ""):
            return row.replace(
                synced_at=now_iso,
                counter_covered_until=source_exact_cutoff,
                exact_covered_until=source_exact_cutoff,
                coverage_mode="exact",
            )
        return row.replace(synced_at=now_iso)

    # 3. Increased counter (delta > 0)
    delta = incoming_secs - row.playtime_seconds

    # 3a. Exact-coverage source (proves exact timestamp coverage)
    if source_exact_cutoff is not None:
        return row.replace(
            playtime_seconds=incoming_secs,
            synced_at=now_iso,
            counter_covered_until=source_exact_cutoff,
            exact_covered_until=source_exact_cutoff,
            coverage_mode="exact",
        )

    # 3b. Cumulative source without coverage timestamp (inferred_delta — NOT exact!)
    #     Allocate delta chronologically ONLY to advance counter_covered_until (lower bound);
    #     NEVER advance exact_covered_until (upper bound preserves unverified local sessions).
    intervals = merged_intervals_after(scope_sessions, row.counter_covered_until)
    new_inferred_watermark = row.counter_covered_until
    rem = delta
    for s_i, e_i in intervals:
        dur = (e_i - s_i)
        if rem <= 0:
            break
        if rem < dur:
            new_inferred_watermark = s_i + rem
            rem = 0
            break
        rem -= dur
        new_inferred_watermark = e_i

    return row.replace(
        playtime_seconds=incoming_secs,
        synced_at=now_iso,
        counter_covered_until=new_inferred_watermark,
        # exact_covered_until intentionally UNCHANGED!
        coverage_mode="inferred_delta",
    )
```

### 7.3 Account / Counter Display Bounds (Propagating Coverage Uncertainty)
For an account counter row `r` with scope sessions $S = S_{\text{acct}}(A)$:
- **If `coverage_mode == 'exact'` (`exact_covered_until == counter_covered_until`):**
  $$T_{\text{lo}} = T_{\text{hi}} = r.\text{playtime\_seconds} + U_{\text{after}}(S,\; r.\text{counter\_covered\_until}) \qquad (\text{EXACT})$$
- **If `coverage_mode == 'inferred_delta'`:**
  $$T_{\text{lo}} = r.\text{playtime\_seconds} + U_{\text{after}}(S,\; r.\text{counter\_covered\_until})$$
  $$T_{\text{hi}} = r.\text{playtime\_seconds} + U_{\text{after}}(S,\; r.\text{exact\_covered\_until})$$
  *(Note: If `r.exact_covered_until IS NULL` — e.g., an initial cloud sync with no prior exact baseline — $U_{\text{after}}(S, \text{NULL}) = U(S)$, honestly acknowledging that none of $S$ has been proven covered yet.)*
- **If `coverage_mode == 'unknown'`:**
  $$T_{\text{lo}} = \max\Big(r.\text{playtime\_seconds} + U_{\text{after}}(S,\; r.\text{counter\_covered\_until}),\; U(S)\Big)$$
  $$T_{\text{hi}} = r.\text{playtime\_seconds} + U(S)$$

**Worked Verification on Required Counterexample (Off-Tracker Increase):**
- Before sync: `playtime = 50.0h`, `exact_covered_until = T0`, `counter_covered_until = T0`, `coverage_mode = 'exact'`; pending local PC session `[T1..T2] = 2.0h` → exact **`52.0h`**.
- Next sync returns `52.0h` (`+2.0h` actually from Steam Deck off-tracker, no coverage timestamp):
  - `playtime_seconds = 52.0h`, `counter_covered_until = T2`, `exact_covered_until = T0` (unchanged!), `coverage_mode = 'inferred_delta'`.
  - $T_{\text{lo}} = 52.0 + U_{\text{after}}(\{[T_1..T_2]\}, T_2) = \mathbf{52.0\text{h}}$.
  - $T_{\text{hi}} = 52.0 + U_{\text{after}}(\{[T_1..T_2]\}, T_0) = 52.0 + 2.0 = \mathbf{54.0\text{h}}$.
  - **Displayed: `52.0h – 54.0h` (`playtime_uncertain = True`)** — inferred coverage is **never** presented as an exact `52.0h`, and repeated identical syncs remain **strictly idempotent** at `52.0h – 54.0h`!

---

## 8. Tightened Save-Lineage Rules, Supersession Ordering & Structural Fingerprints

### 8.1 Revised Save Continuity & Freshness Classification (Correction 4)
A low first-observed counter **NEVER** by itself proves a save is fresh!

1. **`auto_fingerprint`:** Assigned **ONLY** when a **Tier 1 (Reliable)** structural fingerprint (Section 8.3) matches an existing `platform = 'save'` row for the same `game_id`. Weak/reusable identifiers never qualify.
2. **`auto_fresh` (Verified Fresh Start — Strict Conjunction):** Assigned **ONLY** when ALL three conditions hold simultaneously:
   - **Condition A (Tracked Creation):** The save file did **not** exist on device `D` prior to the current tracked session (verified absent on prior scan or `file_created_at >= active_session.started_at`), **AND**
   - **Condition B (Strictly Bounded by Live Session Time):** `first_observed_seconds <= U_window(S_standalone_dev(D), save_created_at, now) + 120s` (a tight 2-minute flush tolerance strictly bound to live tracked play — **no** flat `1800s` allowance when local sessions are `0s`!), **AND**
   - **Condition C (No Reliable Fingerprint Match):** No other `platform = 'save'` row shares a Tier 1 fingerprint with this file.
   - *Consequence:* An imported save with `20 minutes` of existing progress and `0` local sessions on device `D` fails Conditions A & B and is classified as **`'uncertain'`**, NEVER `'auto_fresh'`.
3. **`uncertain`:** Assigned in **all** other cases — large first-observed counter, low non-zero counter without tracked creation, no prior local history, no matching Tier 1 fingerprint, imported/restored saves without a Tier 1 fingerprint, or incomplete session history. (When a single `'uncertain'` save is the only history for a game with no legacy/other saves, its displayed total is currently `lower == upper`, while its `'uncertain'` status remains stored so that if another PC's save appears later, neither is falsely treated as confirmed independent.)
4. **`user_confirmed`:** Explicit user confirmation marking two saves as *"Same save history"* (aligns `lineage_id`, preserves both device rows) or *"Separate playthrough"* (keeps distinct `lineage_id`s).

### 8.2 Strict Superseded Save Ordering & Disjoint Windowing (Correction 8.1)
- **Timestamp Precision:** All timestamps use UTC millisecond ISO-8601 (`YYYY-MM-DDTHH:MM:SS.mmmZ`, verified in `timeutil.py`).
- **Deterministic Ordering (`lineage_seq`):** Every device-scoped `platform = 'save'` row on `(game_id, device_id)` receives a strictly increasing integer `lineage_seq = 1, 2, 3, ...`, enforced unique by partial index `game_platform_playtime_save_seq`. Rows on `(G, D)` are ALWAYS ordered by `lineage_seq ASC` (never by timestamp alone!).
- **Prevention of Same-Timestamp Collisions & Zero-Length Windows:**
  - When superseding active row $r_k$ (`lineage_seq = k`) to create $r_{k+1}$ (`lineage_seq = k + 1`):
    - Compute $t_{\text{sup}} = \max(\text{now\_ms},\; (r_{k-1}.\text{superseded\_at} + 1\text{ms}) \text{ if } k \ge 2 \text{ else } \text{now\_ms})$.
    - Update $r_k.\text{superseded\_at} = t_{\text{sup}}$ and insert $r_{k+1}$ with `lineage_seq = k + 1, superseded_at = NULL` inside one atomic `BEGIN IMMEDIATE` transaction.
  - Because $w_{\text{start}}(r_1) = -\infty$, $w_{\text{start}}(r_k) = r_{k-1}.\text{superseded\_at}$ ($k \ge 2$), $w_{\text{end}}(r_k) = r_k.\text{superseded\_at}$ ($k < m$), and $w_{\text{end}}(r_m) = +\infty$, it is guaranteed that $w_{\text{start}}(r_k) < w_{\text{end}}(r_k)$ strictly for every row $r_k$ (zero-length and ambiguous attribution windows are structurally impossible!).
  - Furthermore, because `lineage_seq` is part of `game_platform_playtime_identity`, switching `Save A (seq=1) -> Save B (seq=2) -> restore Save A (seq=3)` on the same device creates a fresh active row `seq=3` with `lineage_id = 'lin_A'` and a strictly disjoint window `[t2, +∞)`, never mutating frozen `seq=1`!
- **Row & Lineage Attribution (Using Q4 Only):**
  - $S_{\text{row}}(r_k)$ intersects Q4 (`origin_scope = 'standalone' AND device_id = D`) with $[w_{\text{start}}(r_k), w_{\text{end}}(r_k))$.
  - $S_{\text{lineage}}(L) = \bigcup_{r \in \text{rows}(G, L)} S_{\text{row}}(r)$ (strictly pairwise disjoint across distinct lineages $L_1 \neq L_2$).
  - For lineage $L$, let $r^*$ maximize `playtime_seconds` (tie-break: latest `counter_covered_until`, latest `synced_at`, highest `lineage_seq`):
    $$T_{\text{lineage}}(L) = \max\Big(\max_{r \in L}\big(r.\text{playtime\_seconds} + U_{\text{after}}(S_{\text{row}}(r), r.\text{counter\_covered\_until})\big),\;\; r^*.\text{playtime\_seconds} + U_{\text{after}}\big(S_{\text{lineage}}(L), r^*.\text{counter\_covered\_until}\big)\Big)$$

### 8.3 Structural Fingerprint Reliability Audit (Verified Against Live `game_saves.py` & `elden_ring_save.py`)

SHA-256 hashes only normalized `(format_tag, field_1, ...)` tuples. **Only Tier 1 formats may ever set `lineage_confidence = 'auto_fingerprint'`:**

| Save Format (Verified in Codebase) | Hashed Fields | What It Identifies | Preserved on Copy? | Changes on Reset / New Save? | Tier & Automatic Matching Policy |
|---|---|---|---|---|---|
| **Stardew Valley** (`Saves/<Farm>/<Farm>` XML) | `("stardew_v1", <uniqueIDForThisGame>, <farmName>)` | Individual farm save (64-bit random farm ID) | **Yes** | **Yes** (new random ID) | **Tier 1 (Reliable)** — eligible for `auto_fingerprint` |
| **Risk of Rain 2** (`UserProfiles/<uuid>.xml`) | `("ror2_v1", profile_filename_uuid)` | Individual player profile (game-generated UUID) | **Yes** | **Yes** (new UUID) | **Tier 1 (Reliable)** — eligible for `auto_fingerprint` |
| **Minecraft: Java** (`saves/<world>/`) | `("minecraft_v1", level.dat RandomSeed, level.dat LevelName, player_uuid)` *(requires `level.dat` seed!)* | Specific world + player pair | **Yes** | **Yes** (new world seed; player UUID alone is **Tier 2**!) | **Tier 1 only when `level.dat` seed is extracted**; otherwise **Tier 2** |
| **Subnautica** (`SavedGames/slot*/gameinfo.json`) | `("subnautica_v1", dateTicks, gameMode)` *(never `slot*` name alone)* | Specific save creation timestamp + mode | **Yes** | **Yes** (new `dateTicks`) | **Tier 1 only when `dateTicks` is present**; `slot*` alone is **Tier 2** |
| **Elden Ring** (`ER0000.sl2` / `ER0000.co2`) | `USER_DATA10` SteamID + slot index + character name | Container/character slot (reusable if deleted & recreated with same name!) | **Yes** | **Not guaranteed** if same name reused | **Tier 2 (Weak / Reusable)** — store optional informational hint only; **DO NOT** auto-merge via `auto_fingerprint`! Require `user_confirmed` or `uncertain` |
| **Vampire Survivors, Cuphead, Celeste, Balatro, Undertale, Slay the Spire, Brotato, Generic Scanner** | Fixed filenames (`SaveData.sav`, `undertale.ini`, `STSAchievements`, `save.json`) or reusable slot indices (`slot_0`, `profile 1`) | Fixed file or reusable slot | **Yes** | **No** (same filename/slot reused!) | **Tier 2 (Forbidden for `auto_fingerprint`)** — MUST store `save_fingerprint = NULL` and classify as `auto_fresh` (only if Section 8.1 conditions hold), `uncertain`, or `user_confirmed` |

---

## 9. Account & Device Lifecycle Workflows (Verified Against Live v22 Schema)

### 9.1 Recommended Normal Action (Default — Zero Data Loss)
- **Disconnect / Archive Account:** `UPDATE accounts SET status = 'disconnected' | 'archived', archived_at = :now, is_default = 0 WHERE id = :id`. All records retain their exact `account_id` and `origin_scope`.
- **Archive Device:** `UPDATE devices SET status = 'archived', archived_at = :now WHERE id = :id`. All records retain their exact `device_id` and `origin_scope`.

### 9.2 Verified `achievement_events` Behavior on Purge / Deletion (Correction 9.2)
- **Verified against live `001_initial.sql`:**
  - `achievement_events` has **no FK referencing `achievements` or `achievement_unlocks`** (only `game_id REFERENCES games(id) ON DELETE SET NULL`).
  - `achievement_unlocks.event_id REFERENCES achievement_events(id) ON DELETE SET NULL`.
- **Safe Non-Destructive Policy:**
  1. Deleting `achievements` (during Account Purge or Standalone Purge) cascades via `ON DELETE CASCADE` to `achievement_unlocks`, `achievement_hints`, and `game_run_unlocks` with **zero FK violation** on `achievement_events`.
  2. `achievement_events` rows are **never silently deleted** — they remain preserved as an immutable append-only audit log.
  3. Any historical JSON keys/IDs inside `achievement_events.payload` (e.g., `achievement_id`, `account_id`, `key`) that reference a purged record are treated strictly as **immutable historical snapshots**, never dereferenced as live FKs (`LEFT JOIN` only, never auto-replayed to re-unlock purged records).
  4. If the user later re-adds the same account and re-imports the same unlock, `record_event()`'s `ON CONFLICT (idempotency_key) DO NOTHING` safely reuses the existing `event_id`.

### 9.3 Transactional Impact-Report Revalidation Protocol (Correction 9.4)
Every destructive workflow (**Account Detach**, **Account Purge**, **Device Delete**) MUST follow this exact 7-step transactional guard:
1. **Generate Consistent Pre-Operation Impact Report (Read-Only):** Record `report_data_version = PRAGMA data_version`, exact counts of every directly and indirectly affected table, and all pre-flight collision checks.
2. **Explicit User Confirmation:** Present the full impact report (every affected category listed below) and obtain explicit confirmation.
3. **Automatic Verified Safety Backup (Fail-Closed):** Write and verify a backup before opening the write transaction.
4. **Open `BEGIN IMMEDIATE`:** Acquire SQLite's `RESERVED` write lock.
5. **Revalidate Report Inside `BEGIN IMMEDIATE`:** Recompute exact affected counts and collision checks inside the write lock. If `PRAGMA data_version != report_data_version` AND any count/collision set differs from the confirmed report, execute `ROLLBACK` immediately and raise **`StaleImpactReportError`** (forcing fresh user confirmation — zero silent drift!).
6. **Execute Workflow + Pre-Commit FK Check:** Perform all child updates/deletes and parent delete inside the same `BEGIN IMMEDIATE`, assert `PRAGMA foreign_key_check == []`, then `COMMIT`.
7. **Post-Commit Secret Cleanup / Rollback Safety:** Delete OS Credential Manager secrets **only after `COMMIT` succeeds**. Any failure before `COMMIT` triggers `ROLLBACK`, leaving the DB 100% unchanged and credentials intact.

### 9.4 Complete Impact Reports & Exact Execution Order

1. **Workflow 1 — Account Detachment (`detach_account(conn, account_id)`):**
   - **Pre-flight collision check:** Hard-block (`DetachmentCollisionError`) if ANY collision exists in `achievements` `(ifnull(game_id,0), source, 0, 0, key)` OR `game_platform_playtime` `(game_id, platform, 0, ifnull(device_id,0), ifnull(lineage_id,''), ifnull(lineage_seq,0))`.
   - **Impact report shows:** `accounts` (1), `account_games` (deleted count), `achievements` (detached count), `achievement_unlocks` (preserved count), `game_platform_playtime` (detached count), `sessions` (count where `account_id -> NULL`, `origin_scope = 'account'` preserved), `game_runs` (detached count), `achievement_events` (untouched), OS credentials (deleted post-commit).
   - **Inside `BEGIN IMMEDIATE`:** `DELETE account_games` → `UPDATE achievements SET account_id = NULL` → `UPDATE game_platform_playtime SET account_id = NULL` → `UPDATE sessions SET account_id = NULL` *(never touches `origin_scope`!)* → `UPDATE game_runs SET account_id = NULL` → `DELETE accounts` → `PRAGMA foreign_key_check` → `COMMIT` → remove OS secrets.

2. **Workflow 2 — Account Permanent Deletion / Purge (`purge_account(conn, account_id)`):**
   - **Impact report MUST explicitly show ALL affected categories (Correction 9.1):**
     - **Directly deleted:** `accounts` (1), `account_games` (count), `achievements` (count), `game_platform_playtime` (count).
     - **Indirectly deleted via `ON DELETE CASCADE`:** **`achievement_unlocks` (exact unlocked count)**, `achievement_hints` (count), `game_run_unlocks` (count).
     - **Preserved with `account_id -> NULL`:** `sessions` (count; `origin_scope = 'account'` preserved intact!), `game_runs` (count).
     - **Preserved untouched:** `games`, `achievement_events` (immutable audit log), sibling accounts, standalone records.
     - **Post-commit external cleanup:** OS Credential Manager secrets under `account.credential_namespace`.
   - **Inside `BEGIN IMMEDIATE`:** `DELETE account_games` → `DELETE game_platform_playtime WHERE account_id = :A` → `DELETE achievements WHERE account_id = :A` *(cascades to `achievement_unlocks`, `achievement_hints`, `game_run_unlocks`; `achievement_events` untouched)* → `UPDATE sessions SET account_id = NULL WHERE account_id = :A` *(never touches `origin_scope`!)* → `UPDATE game_runs SET account_id = NULL WHERE account_id = :A` → `DELETE accounts WHERE id = :A` → `PRAGMA foreign_key_check` → `COMMIT` → remove OS secrets.

3. **Workflow 3 — Device Deletion (`delete_device(conn, device_id, standalone_mode, account_playtime_conflict_policy)`):**
   - Requires explicit `standalone_mode IN ('detach_standalone', 'purge_standalone')` and `account_playtime_conflict_policy IN ('block', 'promote_higher_monotonic')`.
   - **Pre-flight checks:**
     - Account-scoped `dev=D` playtime: promote if no `(G, P, A, NULL)` row exists; delete redundant cache if `cloud >= dev`; hard-block (`DeviceDeletionConflictError`) under `'block'` if `dev > cloud` (or raise cloud monotonically under `'promote_higher_monotonic'`).
     - Standalone achievements (`account_id IS NULL AND device_id = D`): under `'detach_standalone'`, hard-block (`DetachmentCollisionError`) on any collision with `(NULL, NULL)`.
     - Standalone playtime (`account_id IS NULL AND device_id = D`, including `platform = 'save'`): under `'detach_standalone'`, hard-block (`DetachmentCollisionError`) if `(G, P, NULL, NULL)` exists, OR device `D` has $> 1$ `save` rows for `G`, OR any `save` row on `D` shares a `lineage_id` with another device $D_2 \neq D$.
   - **Exact Field-by-Field `UPDATE` for Eligible Detached `platform = 'save'` Rows (Correction 9.3 — Verified Against All Section 2 `CHECK`s):**
     ```sql
     UPDATE game_platform_playtime
     SET device_id              = NULL,
         lineage_id             = NULL,
         lineage_confidence     = NULL,
         first_observed_seconds = NULL,
         save_fingerprint       = NULL,
         superseded_at          = NULL,
         lineage_seq            = NULL
     WHERE account_id IS NULL
       AND device_id = :device_id
       AND platform = 'save';
     ```
     *Constraint verification:* Resulting row has `platform = 'save'`, `account_id IS NULL`, `device_id IS NULL`, and all 6 device-lineage columns (`lineage_id`, `lineage_confidence`, `first_observed_seconds`, `save_fingerprint`, `superseded_at`, `lineage_seq`) set to `NULL` — satisfying every `CHECK` constraint and partial unique index in Section 2 identically!
   - **Inside `BEGIN IMMEDIATE`:** `UPDATE achievement_unlocks SET device_id = NULL` → `UPDATE sessions SET device_id = NULL` *(never touches `origin_scope`!)* → `UPDATE game_runs SET device_id = NULL` → resolve account-scoped `dev=D` playtime → detach or purge standalone `achievements` → execute explicit field-by-field detach `UPDATE` or purge on standalone `game_platform_playtime` → `DELETE devices WHERE id = :D` → `PRAGMA foreign_key_check` → `COMMIT`.

### 9.5 Dependent Record Fate Matrix

| Dependent Table / Artifact | Archive (Default) | Workflow 1: Account Detach (0 collisions) | Workflow 2: Account Purge | Workflow 3: Device Delete (`detach` / `purge`) |
|---|---|---|---|---|
| `games` (canonical) | Preserved | Preserved | Preserved | Preserved |
| `account_games` | Preserved | Deleted | Deleted | Untouched |
| `achievements` (account-owned) | Preserved | `account_id -> NULL` (Unassigned) | Deleted (that account only) | Untouched (`device_id` always `NULL`) |
| `achievements` (standalone on `D`) | Preserved | Untouched | Untouched | `detach`: `device_id -> NULL` (hard-blocked on collision); `purge`: Deleted |
| `achievement_unlocks` | Preserved | Preserved (timestamps, origin, verification, `device_id` intact) | Cascades only for purged account's achievements (explicitly reported!) | `device_id -> NULL` on surviving unlocks; cascades only on purged standalone rows |
| `achievement_events` | Preserved | Preserved (immutable) | Preserved (immutable; zero FK error) | Preserved (immutable) |
| `achievement_hints` | Preserved | Preserved | Cascades only for purged account's achievements | Preserved on `detach`; cascades only on purged standalone rows |
| `game_run_unlocks` | Preserved | Preserved | Cascades only for purged account's achievements | Preserved on `detach`; cascades only on purged standalone rows |
| `sessions` | Preserved | `account_id -> NULL` (`origin_scope='account'` & `device_id` intact) | `account_id -> NULL` (`origin_scope='account'` & `device_id` intact) | `device_id -> NULL` (`origin_scope` & `account_id` intact) |
| `game_runs` | Preserved | `account_id -> NULL` | `account_id -> NULL` | `device_id -> NULL` |
| `game_platform_playtime` (account-scoped) | Preserved | `account_id -> NULL` (hard-blocked on collision) | Deleted (that account only) | `dev=D` promoted / redundant-deleted / conflict-blocked |
| `game_platform_playtime` (standalone on `D`) | Preserved | Untouched | Untouched | `detach`: explicit 7-column `NULL` clear (hard-blocked on collision/multi/shared lineage); `purge`: Deleted |
| OS Credential Manager secrets | Optional on Disconnect | Deleted **post-`COMMIT`** | Deleted **post-`COMMIT`** | Untouched |

---

## 10. Migration Integrity, Backup Destination & Exact Execution Sequence

### 10.1 Backup Destination & Strict Fail-Closed Policy (Preserved From Rev 5)
- **Distinct Deployment Roots (Zero Silent Redirection):**
  - **Development project root:** `<project_root>/backups/pre_v23_migration_<UTC>.db`
  - **Portable USB root (`portable.flag`):** `<portable_root>/backups/pre_v23_migration_<UTC>.db`
  - **Packaged Windows installation:** `<app_data_root>/backups/pre_v23_migration_<UTC>.db` (established writable `%LOCALAPPDATA%\AchievementTracker\`, never the executable installation directory if separate/read-only).
- **Strict Fail-Closed & 4-Part User Error Contract:** If the designated `backups/` folder cannot be created, written to, or verified, abort immediately before modifying the DB and report: (1) failure reason, (2) full intended backup path, (3) corrective action, and (4) explicit confirmation that the original DB remains unmodified at v22.
- **Atomic Non-Overwriting Backup & `.gitignore`:** Write via `sqlite3.Connection.backup()` to `.tmp` (capturing WAL frames), verify read-only (`size > 0`, `integrity_check == ['ok']`, `user_version == 22`, exact row counts & playtime sum), atomically rename (`_01`, `_02` suffix on same-second collision; never overwrite or auto-delete previous backups). Verified in `Achievement-tracker/.gitignore`: line 24 excludes `backups/`, lines 25–28 exclude `*.db*`.

### 10.2 Exact Ordered SQLite Migration Sequence (With Complete Rebuilt Schema Verification)
Executes via Python-managed individual `conn.execute(stmt)` calls inside one unbroken `BEGIN IMMEDIATE ... COMMIT` transaction (NOT `conn.executescript()`, which implicitly commits outer transactions) with `PRAGMA foreign_keys = ON` active throughout and never toggled:

1. **Pre-Check (Autocommit):** Assert `conn.in_transaction is False`, `PRAGMA foreign_keys == 1`, `PRAGMA user_version == 22`.
2. **Exclusive Migration Lockfile:** Acquire non-blocking OS exclusive lockfile (`<db_dir>/.migration.lock`); abort if locked.
3. **Pre-Flight Health Assertions:** Assert `PRAGMA integrity_check == [('ok',)]`, `PRAGMA foreign_key_check == []`, and 0 incoming FKs/views/triggers on `game_platform_playtime`.
4. **Backup & Verify (File-Backed DBs):** Record `data_version_before = PRAGMA data_version` and pre-migration snapshot (all 9 core table row counts + `game_platform_playtime` `SUM(playtime_seconds)` & sorted tuples); create, read-only verify, and atomically rename `backups/pre_v23_migration_<UTC>.db` (fail-closed on any error).
5. **Open Atomic Boundary:** `conn.execute("BEGIN IMMEDIATE")` (blocks all concurrent writers).
6. **Concurrent Writer Staleness Check Inside Lock:** Assert `PRAGMA data_version == data_version_before` and snapshot counts/sums match verified backup identically (else `ROLLBACK`, unlock, raise `MigrationConcurrencyError`).
7. **Execute `023_accounts_and_devices.sql` Statements Sequentially (`conn.execute(stmt)`):** Create `accounts`, `account_games`, `devices`; `ALTER TABLE` on `achievements`, `achievement_unlocks`, `sessions` (with `DEFAULT 'legacy_pre_v23'`, zero `UPDATE`s), `game_runs`; create all 5 triggers; rebuild `achievements_identity`; rebuild `game_platform_playtime` losslessly; create all v23 indexes.
8. **Pre-Commit Data, Foreign-Key & Complete Schema Verification (Inside Same `BEGIN IMMEDIATE`):**
   - Assert `PRAGMA foreign_key_check == []`.
   - Assert exact row-count equality (`before == after`) across all core tables and exact `game_platform_playtime` `SUM(playtime_seconds)` & sorted tuples; assert all migrated `sessions` have `origin_scope = 'legacy_pre_v23', account_id IS NULL, device_id IS NULL`; assert all migrated `game_platform_playtime` rows have `account_id IS NULL, device_id IS NULL, exact_covered_until IS NULL, coverage_mode = 'unknown'`, and all 6 save-lineage columns `NULL`.
   - **Complete Rebuilt Schema Audit (Section 11 Requirement):** Inspect `PRAGMA table_info`, `PRAGMA foreign_key_list`, `PRAGMA index_list` / `PRAGMA index_info`, and `sqlite_master` to verify all expected columns, `CHECK` constraints, `ON DELETE RESTRICT`/`CASCADE` foreign keys, unique & partial indexes (`accounts_platform_external`, `accounts_one_default_per_platform`, `achievements_identity`, `game_platform_playtime_identity`, `game_platform_playtime_one_active_save_per_device`, `game_platform_playtime_save_seq`, `sessions_origin_scope`), and all 5 triggers (`achievements_account_device_insert`, `achievements_account_device_update`, `sessions_origin_scope_insert`, `sessions_origin_scope_immutable`, `sessions_origin_scope_update_guard`) exist and match the specification.
9. **Version Bump & Commit:** `conn.execute("PRAGMA user_version = 23")`; `conn.execute("COMMIT")`.
10. **Post-Commit Verification & Unlock:** Assert `user_version == 23`, `foreign_keys == 1`, `integrity_check == [('ok',)]`, `foreign_key_check == []`; release lockfile.
11. **Rollback & Connection-State Preservation (On Any Failure in Steps 5–9):** If `conn.in_transaction`, execute `ROLLBACK` (reverting all DDL, DML, triggers, indexes, and `user_version` atomically to exact v22); assert `PRAGMA foreign_keys == 1` in `finally`; release lockfile; raise `MigrationError`.

### 10.3 Ecosystem Compatibility (Preserved From Rev 5)
Lossless `earned_records[]` in `dedup.py`, Replay Runs & old-save safeguard, Steam offline `.bin` `SteamID64` scoping, `restore_database()` v1–v22 auto-migration and `> 23` refusal, privacy-scrubbed Friend Snapshots, API v1, Playnite, Heroic, TCP Connector, CLI, `Setup.exe`, Portable USB, and zero-handle anti-cheat process monitoring all remain fully compatible.

---

## 11. Concrete Regression Test Specifications *(PROPOSED — NOT RUN)*

> Every test below is a **proposed specification (NOT RUN)**. Tests marked **[SQLite Direct]** MUST execute raw SQL `INSERT`/`UPDATE`/`DELETE` directly against SQLite to prove database-level `CHECK`, `UNIQUE`, `FK`, and `TRIGGER` enforcement independent of Python validation.

| Test Name | Required Verification & Expected Result |
|---|---|
| `test_session_origin_scope` **[SQLite Direct]** | Migrated v22 sessions automatically have `origin_scope='legacy_pre_v23', account_id=NULL, device_id=NULL`. Raw SQL `INSERT` omitting `origin_scope`, or passing `'legacy_pre_v23'`, or `('account', account_id=NULL)`, or `('standalone', account_id=1)` → **FAILS (`IntegrityError` via `sessions_origin_scope_insert`)**. Raw SQL `UPDATE sessions SET origin_scope = ...` → **FAILS (`sessions_origin_scope_immutable`)**. Raw SQL `UPDATE` setting `account_id`/`device_id` on `'legacy_pre_v23'` or `account_id` on `'standalone'` → **FAILS (`sessions_origin_scope_update_guard`)**. Valid `'account'` and `'standalone'` inserts (with known or `NULL` `device_id`) → **SUCCEED**. |
| `test_session_detachment_provenance` **[SQLite Direct]** | After Account Detach / Account Purge (`account_id -> NULL`), session keeps `origin_scope = 'account'` and NEVER appears in Q1 (`legacy_pre_v23`) or Q4 (`standalone`). After Device Delete (`device_id -> NULL`), standalone session keeps `origin_scope = 'standalone'` and NEVER appears in Q1 (`legacy_pre_v23`). |
| `test_detached_session_playtime` | (a) Game with `legacy_steam=100h`, `DolphMain=105h`, and `5h` post-v23 standalone on `Laptop (dev=2)` (`110h`): deleting `Laptop` keeps session as `('standalone', NULL, NULL)` → global total stays **`110.0h`** (never drops to `105.0h`). (b) Purging an account with `4h` of local sessions preserves those `4h` as `('account', NULL, dev)` in Global Historical Playtime without adding them to Standalone PC Archive. |
| `test_legacy_platform_overlap_bounds` | `15h` of `legacy_pre_v23` sessions + `10h` legacy Steam counter → **`15.0h – 25.0h` (`playtime_uncertain = True`)**, never exact `15.0h`. `10h` `legacy_pre_v23` sessions (no legacy counter) + `3h` verified `auto_fresh` save → **exact `13.0h` (`playtime_uncertain = False`)**. `10h` `legacy_pre_v23` + `12h` imported save → **`12.0h – 22.0h`**; subsequent confirmed independent `+3h` → **`15.0h – 25.0h`**. |
| `test_playtime_delta_unknown_coverage` **[SQLite Direct]** | Account starts at `50h` (`exact_covered_until = T0`, `counter_covered_until = T0`, `coverage_mode = 'exact'`), plays `2h` locally `[T1..T2]`. Cumulative API sync returns `52h` (off-tracker Steam Deck play, no coverage timestamp) → `counter_covered_until = T2`, `exact_covered_until = T0` (unchanged!), `coverage_mode = 'inferred_delta'` → **displayed `52.0h – 54.0h` (`playtime_uncertain = True`)**, never exact `52.0h`. Repeated `52h` sync and stale `48h` sync remain idempotent at `52.0h – 54.0h`. Raw SQL `INSERT`/`UPDATE` with `coverage_mode='exact'` and `exact_covered_until != counter_covered_until` → **FAILS (`CHECK`)**. |
| `test_auto_fresh_classification` | Imported save with `20 minutes` (`1200s`) existing progress and `0s` local sessions on `dev=1` → classified **`'uncertain'`**, NEVER `'auto_fresh'`. Save newly created during an active tracked session on `dev=1` with `first_observed <= session_time + 120s` and no matching fingerprint → classified **`'auto_fresh'`**. |
| `test_multiple_uncertain_lineage_updates` | Baseline: `B_compat = 10h`, `U1 = 15h`, `U2 = 8h` → `15.0h – 33.0h`. (1) `U1` grows `+3h` (`18h`) → **`18.0h – 36.0h`**. (2) `U2` grows `+3h` (`11h`, `U1=15h`) → **`15.0h – 36.0h`** (lower unchanged!). (3) `U1` & `U2` confirmed same lineage → **`15.0h – 25.0h`**. (4) `U1` & `U2` confirmed independent of each other & separate from `10h` → **exact `33.0h`** (or **`23.0h – 33.0h`** if `10h` overlap stays unknown). |
| `test_superseded_timestamp_ordering` **[SQLite Direct]** | Two rapid save resets on `(game=1, dev=1)` under an identical injected clock timestamp `T`: `seq=1` gets `superseded_at = T`, `seq=2` gets `superseded_at = T + 1ms`, `seq=3` is active (`superseded_at = NULL`) → zero-length windows impossible; `ORDER BY lineage_seq ASC` deterministic. Raw SQL duplicate `(game_id, device_id, lineage_seq)` or duplicate active `superseded_at IS NULL` → **FAILS (`UNIQUE`)**. |
| `test_save_fingerprint_collisions` **[SQLite Direct]** | Tier 2 formats (`SaveData.sav`, `slot_0`, `undertale.ini`, `Elden Ring` reused slot name) MUST emit `save_fingerprint = NULL` and NEVER auto-merge via `auto_fingerprint`. Tier 1 formats (`Stardew <uniqueIDForThisGame>`, `RoR2 <uuid>.xml`) match only identical hashes. Raw SQL `lineage_confidence='auto_fingerprint'` with `save_fingerprint=NULL` → **FAILS (`CHECK`)**. |
| `test_multi_device_save_lineages` | (1) Two PCs playing overlapping wall-clock sessions in same lineage → unioned (counted once). (2) Two PCs updating counters out of order → leading `r*` preserves monotonic max without drop. (3) `dev=1` syncs while `dev=2` has pending local sessions → `dev=2`'s post-watermark sessions preserved. (4) Restored save read after long offline period → seamless total without dip/double-count. (5) `dev=1` resets to `lin_2` while `dev=2` still holds `lin_1` → `dev=1`'s `seq=1` row freezes at `superseded_at` and never consumes `lin_2` sessions, while `lin_1` continues cleanly on `dev=2`. |
| `test_destructive_workflow_rollback` **[SQLite Direct]** | Inject failure midway through Account Detach, Account Purge, and Device Delete (plus simulate a concurrent write invalidating the confirmed impact report → `StaleImpactReportError`) → entire transaction rolls back, DB is 100% unchanged, `PRAGMA foreign_key_check == []`, OS credentials untouched. Direct `DELETE FROM accounts`/`devices` with children → **FAILS (`ON DELETE RESTRICT`)**. Device Delete `detach_standalone` executes exact 7-column `NULL` clear on eligible `save` row and passes all `CHECK`s. |
| `test_account_purge_event_dependencies` **[SQLite Direct]** | Populate `achievement_events` linked from `achievement_unlocks.event_id`, run Account Purge (`DELETE FROM achievements WHERE account_id = :A`) → `achievement_unlocks`, `achievement_hints`, and `game_run_unlocks` cascade cleanly (matching pre-op impact report counts), `achievement_events` rows survive 100% intact with zero FK error, `PRAGMA foreign_key_check == []`, and re-importing the same `idempotency_key` later succeeds cleanly without duplicating events. |
| `test_migration_v22_to_v23_and_recovery` | Covers: populated v22 upgrade + complete rebuilt-schema audit (`table_info`, `foreign_key_list`, `index_list`, `sqlite_master` triggers & `CHECK`s); read-only backup dir fail-closed abort with 4-part error; concurrent write `PRAGMA data_version` abort; same-second non-overwrite suffixing; mid-migration SQL rollback back to v22 (`PRAGMA foreign_keys == 1`); pre-existing FK corruption refusal; and **disposable-copy backup recovery** (restore WAL v22 backup, remove `-wal`/`-shm`, reopen via `db.connect()`, verify `integrity_check`, `foreign_key_check`, `user_version == 22`, all core table contents/counts, relational joins, and subsequent read/write queries). |

---

## 12. Change Log (Rev 5 → Rev 6), Self-Review Checklist & Unresolved Blockers

### 12.1 Concise Change Log (Rev 5 → Rev 6)
1. **Added Immutable `sessions.origin_scope` (Section 2, Section 5):** Added `origin_scope TEXT NOT NULL DEFAULT 'legacy_pre_v23' CHECK (...)` plus 3 triggers (`sessions_origin_scope_insert`, `sessions_origin_scope_immutable`, `sessions_origin_scope_update_guard`), replaced all NULL-inferred queries with 5 strictly disjoint provenance queries (Q1–Q5), and defined explicit aggregation rules for detached account sessions and detached/kiosk standalone sessions.
2. **Extended Uncertainty Model to Legacy Platform Overlap (Section 6):** Replaced exact `MAX()` on potentially overlapping legacy PC sources with explicit `[lower, upper]` bounds (`15h` historical sessions + `10h` legacy Steam → `15.0h – 25.0h`), auditing every `MAX()` and summation across Sections 6–7.
3. **Corrected Delta-Consumption Watermark Assumptions (Section 2, Section 7):** Added minimal `exact_covered_until` column on `game_platform_playtime` with SQL `CHECK` invariants so `inferred_delta` advances `counter_covered_until` (lower bound) without advancing `exact_covered_until` (upper bound) — ensuring off-tracker counter increases (`50h → 52h` with `2h` pending local) display `52.0h – 54.0h` rather than an exact `52.0h`.
4. **Tightened `auto_fresh` Classification (Section 8.1):** Removed the `1800s` low-counter loophole; `auto_fresh` now requires verified tracked creation during an active session + live-session-bounded counter (`+120s` tolerance) + no Tier 1 fingerprint match.
5. **Reworked Multiple-Uncertain-Lineage Recomputation (Section 6.4):** Replaced blind delta shifting with full state-based recomputation and added all 4 worked examples (largest growth, smaller growth leaving lower unchanged, confirmed same, confirmed independent).
6. **Hardened Superseded Ordering & Fingerprint Audit (Section 2, Section 8.2–8.3):** Added `lineage_seq` + `game_platform_playtime_save_seq` + `+1ms` monotonic supersession floor preventing zero-length/same-timestamp windows, and audited all 12 built-in save readers against actual `game_saves.py` & `elden_ring_save.py` into Tier 1 (reliable) vs. Tier 2 (forbidden for `auto_fingerprint`).
7. **Completed Lifecycle & Live v22 Schema Verification (Section 1, Section 9, Section 10.2, Section 11):** Fixed Trophy Vault SQL classification to match the actual v22 `achievements.source` domain; verified actual `achievement_events` FKs in `001_initial.sql`; added `achievement_unlocks` explicitly to Account Purge impact reports; enumerated all 7 columns cleared on save detachment during Device Delete; added inside-transaction impact-report revalidation; added full rebuilt-schema verification to Migration Step 8; and added all 11+ required SQLite-direct regression test specs.

### 12.2 Final Self-Review Consistency Checklist

| # | Audit Invariant Checked | Status (Design Verification Only) |
|---|---|---|
| 1 | Every session has a well-defined immutable provenance (`origin_scope`) | **Verified** (Section 2 DDL + 3 triggers; Section 5.1) |
| 2 | No post-v23 session can accidentally be classified as historical (`legacy_pre_v23`) | **Verified** (`sessions_origin_scope_insert` rejects default and explicit `'legacy_pre_v23'`) |
| 3 | Account-detached sessions cannot enter standalone calculations | **Verified** (Q3 vs Q4 strictly filter `origin_scope = 'account'` vs `'standalone'`) |
| 4 | Device-detached standalone sessions cannot enter legacy calculations | **Verified** (Q5 filters `origin_scope = 'standalone' AND device_id IS NULL`; Q1 filters `'legacy_pre_v23'`) |
| 5 | Unknown-device sessions remain represented in global playtime | **Verified** (Q2 for account kiosk; Q5 for standalone kiosk) |
| 6 | Historical platform/session overlap handled honestly (`15h + 10h -> 15–25h`) | **Verified** (Section 6.1, 6.3) |
| 7 | Inferred counter coverage is never presented as exact (`50h -> 52h` + `2h` local → `52–54h`) | **Verified** (Section 7 `exact_covered_until` vs `counter_covered_until`) |
| 8 | Uncertain save histories do not create false confidence (`20m` imported save → `'uncertain'`) | **Verified** (Section 8.1) |
| 9 | Multiple uncertain lineages produce mathematically valid bounds | **Verified** (Section 6.4 state recomputation + 4 worked examples) |
| 10 | Save resets cannot create ambiguous or zero-length attribution windows | **Verified** (`lineage_seq` + `save_seq` index + `+1ms` monotonic floor, Section 8.2) |
| 11 | Device & account deletion preserve required history, validate impact reports inside `BEGIN IMMEDIATE`, and satisfy all `CHECK`s | **Verified** (Section 9.2–9.5; 7-column `NULL` clear verified against Section 2 `CHECK`s) |
| 12 | Backup & migration behavior remains fail-closed with full rebuilt-schema checks | **Verified** (Section 10.1–10.2) |
| 13 | No existing v22 records are silently deleted or assigned fabricated ownership | **Verified** (zero backfill `UPDATE`s on `sessions`/`achievements`/`game_runs`; lossless `game_platform_playtime` copy) |
| 14 | All new SQL constraints, partial indexes, and triggers are mutually consistent | **Verified** (NULL-safe `CHECK`s, non-conflicting triggers, exact `detach_standalone` compatibility) |
| 15 | All regression scenarios have clear expected outcomes and are marked **PROPOSED — NOT RUN** | **Verified** (Section 11) |

### 12.3 Remaining Unresolved Technical Blockers
**None.** Every genuine technical blocker identified in Rev 5 (including `sessions.origin_scope`, legacy overlap bounds, inferred-delta uncertainty, save freshness, multi-uncertain propagation, same-timestamp supersession ordering, structural fingerprint reliability, `achievement_events` FK verification, and transactional impact-report revalidation) is now resolved cleanly and consistently across the specification.
