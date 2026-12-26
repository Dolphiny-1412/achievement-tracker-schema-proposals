# Schema v23 Proposal — Final Rev 8 (First-Class Accounts, Devices & Multi-History Archive)

> **Document Status:** Final Implementation-Ready Technical Specification — Awaiting Separate Implementation-Readiness Review & Explicit Approval  
> **Baseline Schema (Repository-Verified Read-Only):** Live SQLite Schema v22 (`001_initial.sql` through `022_game_ratings_and_notes.sql`; `PRAGMA user_version = 22`, untouched)  
> **Strict Verification Separation:**
> - **Repository-Verified Facts:** Inspected read-only from `src/achievement_tracker/migrations/001`–`022`, `db.py`, `events.py`, `unlocks.py`, `playtime.py`, `game_saves.py`, `elden_ring_save.py`, and `.gitignore`.
> - **Design Verification:** All proposed DDL, triggers, formulas, algorithms, serialization contracts, and workflows are verified by static design analysis only.
> - **Executed Tests:** **NONE.** Every test in Section 11 is **PROPOSED — NOT RUN**. No database migration or code implementation has been performed.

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
  - Current `events.py:record_event()` uses `INSERT ... ON CONFLICT (idempotency_key) DO NOTHING` and returns `(existing_id, False)` without checking payload/field compatibility, and no immutability trigger currently exists in v22.
- **Verified `achievements` incoming child FKs:** `achievement_unlocks(achievement_id) ON DELETE CASCADE`, `achievement_hints(achievement_id) ON DELETE CASCADE`, `game_run_unlocks(achievement_id) ON DELETE CASCADE`.
- **Verified `game_platform_playtime` (`015_progress_and_playtime.sql`):** `PRIMARY KEY (game_id, platform)`, `game_id REFERENCES games(id) ON DELETE CASCADE`, **zero incoming child FKs, zero views, zero triggers** across all 22 migrations.
- **Verified `sessions` (`001_initial.sql`, `002_session_heartbeat.sql`):** UTC millisecond timestamps (`YYYY-MM-DDTHH:MM:SS.mmmZ`), `CHECK (ended_at IS NULL OR ended_at >= started_at)`, `CHECK ((ended_at IS NULL) = (end_reason IS NULL))`, `sessions_one_active_per_game UNIQUE(game_id) WHERE ended_at IS NULL`.
- **Verified `db.py`:** `connect()` sets `isolation_level=None`, `PRAGMA foreign_keys = ON`, `PRAGMA busy_timeout = 30000`, `PRAGMA journal_mode = WAL`; `_apply()` currently executes migrations using `conn.executescript()`.
- **Verified `.gitignore`:** Line 24 excludes `backups/`; lines 25–28 exclude `*.db`, `*.db-journal`, `*.db-wal`, `*.db-shm`.

### 1.2 Preserved Architectural Invariants
1. **Canonical Game Identity (`games`):** One canonical game row across platforms, accounts, and devices.
2. **Independent Account & Device Dimensions:** Account (`accounts`) and Device (`devices`) are independent nullable dimensions; standalone `.exe` games never receive a synthetic launcher account.
3. **Zero Fabrication:** Never invent missing historical `account_id`, `device_id`, `lineage_id`, coverage watermarks, or overlap relationships.
4. **Strict 3-Way Trophy Vault Classification (Aligned With Live `achievements.source` Domain):**

| Vault Bucket | Authoritative SQL Classification (Mutually Exclusive & Exhaustive) | Examples |
|---|---|---|
| **Account Vaults** | `achievements.account_id IS NOT NULL` | Steam (`DolphMain`, `DolphAlt`), PSN (`elDolph`), Xbox, RetroAchievements, HoYoLAB, GOG, Epic, Valorant |
| **Unassigned Platform Records** | `achievements.account_id IS NULL` AND `(achievements.source = 'platform_import' OR (achievements.source = 'emulator' AND lower(coalesce(achievements.platform, '')) = 'retroachievements'))` | Legacy v22 Steam / PSN / Xbox / RetroAchievements imports whose owning account is not yet verified or explicitly linked |
| **Standalone PC Archive** | `achievements.account_id IS NULL` AND `(achievements.source IN ('game_connector', 'tracker_manual', 'tracker_auto', 'community', 'unknown') OR (achievements.source = 'emulator' AND lower(coalesce(achievements.platform, '')) != 'retroachievements'))` | Standalone `.exe` games, direct save-file trackers, manual entries, local shadPS4/RPCS3 records without an online account |

5. **Achievement vs. Unlock Device Provenance Split:**
   - `achievements.account_id IS NOT NULL` **always** implies `achievements.device_id IS NULL` (enforced by triggers).
   - `achievements.device_id` scopes standalone per-PC progress histories only when `account_id IS NULL`.
   - `achievement_unlocks.device_id` records where an unlock was observed/earned (nullable when unknown).

---

## 2. Complete Proposed SQL DDL (`migrations/023_accounts_and_devices.sql`)

> **Design specification only — NOT created or executed.** Every statement is parsed by a SQLite-aware statement splitter (Section 10.2) and executed sequentially via `conn.execute(stmt)` inside one Python-managed `BEGIN IMMEDIATE ... COMMIT` transaction with `PRAGMA foreign_keys = ON` active throughout. The migration SQL MUST NEVER toggle `PRAGMA foreign_keys`.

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

-- 3. Extend achievements & achievement_unlocks in-place (zero table rebuild)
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

-- Protect historical achievement_events rows from mutation while permitting
-- games(id) ON DELETE SET NULL to update game_id cleanly if a game is deleted.
CREATE TRIGGER achievement_events_immutable
BEFORE UPDATE OF idempotency_key, event_type, source, payload, occurred_at, received_at ON achievement_events
BEGIN
    SELECT RAISE(ABORT, 'achievement_events historical records are immutable');
END;

-- 4. Extend sessions with immutable origin_scope + nullable device_id/account_id
--    Existing v22 rows automatically receive origin_scope = 'legacy_pre_v23',
--    account_id = NULL, device_id = NULL via column defaults (ZERO UPDATE statements).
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

CREATE INDEX sessions_device       ON sessions(device_id)  WHERE device_id IS NOT NULL;
CREATE INDEX sessions_account      ON sessions(account_id) WHERE account_id IS NOT NULL;
CREATE INDEX sessions_origin_scope ON sessions(game_id, origin_scope);

ALTER TABLE game_runs ADD COLUMN account_id INTEGER REFERENCES accounts(id) ON DELETE RESTRICT;
ALTER TABLE game_runs ADD COLUMN device_id  INTEGER REFERENCES devices(id)  ON DELETE RESTRICT;

-- 5. Rebuild game_platform_playtime (verified 0 incoming FKs, 0 views, 0 triggers)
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

    -- Strict 3-way coverage watermark invariant (explicitly NULL-safe):
    --   * 'unknown'        => BOTH counter_covered_until AND exact_covered_until MUST be NULL
    --                         (synced_at is NEVER copied into counter_covered_until!)
    --   * 'inferred_delta' => counter_covered_until NOT NULL; exact_covered_until NULL or <= counter
    --   * 'exact'          => counter_covered_until NOT NULL AND exact_covered_until = counter_covered_until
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

-- Lossless v22 -> v23 copy:
--   Migrated rows have coverage_mode = 'unknown' and BOTH counter_covered_until = NULL
--   and exact_covered_until = NULL (synced_at is NEVER treated as a coverage watermark!).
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

-- Strictly monotonic coverage watermarks enforced at the database level
CREATE TRIGGER game_platform_playtime_watermarks_monotonic
BEFORE UPDATE OF counter_covered_until, exact_covered_until ON game_platform_playtime
WHEN (OLD.counter_covered_until IS NOT NULL
      AND (NEW.counter_covered_until IS NULL OR NEW.counter_covered_until < OLD.counter_covered_until))
  OR (OLD.exact_covered_until IS NOT NULL
      AND (NEW.exact_covered_until IS NULL OR NEW.exact_covered_until < OLD.exact_covered_until))
BEGIN
    SELECT RAISE(ABORT, 'coverage watermarks are strictly monotonic and cannot move backwards');
END;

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

### 2.1 Valid `game_platform_playtime` Coverage & Save Field Combinations

| Row Case | `coverage_mode` | `counter_covered_until` | `exact_covered_until` | `platform` | `device_id` | Save Lineage Fields (`lineage_id`, `conf`, `first_obs`, `seq`) | Allowed? |
|---|---|---|---|---|---|---|---|
| Migrated v22 row (`steam`, `psn`, `save`, etc.) | `'unknown'` | `NULL` | `NULL` | any | `NULL` | all `NULL` | **Yes** |
| Unknown row with non-NULL watermark (e.g., `synced_at`) | `'unknown'` | non-NULL | any | any | any | any | **Rejected (`CHECK`)** |
| Inferred-delta cumulative sync | `'inferred_delta'` | non-NULL | `NULL` or `<= counter` | any | any | valid for platform | **Yes** |
| Verified exact coverage sync | `'exact'` | non-NULL | `= counter_covered_until` | any | any | valid for platform | **Yes** |
| Exact mode with `exact != counter` | `'exact'` | `T2` | `T1` or `NULL` | any | any | any | **Rejected (`CHECK`)** |
| Device-scoped `save` (`auto_fingerprint`) | valid | valid | valid | `'save'` | `D` | all non-NULL + non-NULL `save_fingerprint` | **Yes** |
| Device-scoped `save` (`auto_fresh`/`uncertain`/`user_confirmed`) | valid | valid | valid | `'save'` | `D` | all non-NULL (`save_fingerprint` optional) | **Yes** |
| Backward update on `counter_covered_until` or `exact_covered_until` | any | `< OLD` or `NULL` | `< OLD` or `NULL` | any | any | any | **Rejected (`TRIGGER`)** |
| Two active (`superseded_at IS NULL`) saves on `(game_id, device_id)` | valid | valid | valid | `'save'` | `D` | valid | **Rejected (`UNIQUE`)** |

---

## 3. Account Identity Verification, Reconciliation & Credential Namespacing

1. **Unverified Bootstrap:** Legacy v22 credentials or provider labels may bootstrap an `accounts` row (`identity_state = 'unverified'`, `external_account_id = NULL`, `is_default = 1`). Never treated as `'verified'` until an authenticated API response confirms the external ID; historical v22 records are never backfilled onto bootstrapped accounts.
2. **Exact Authenticated Sync Reconciliation:**
   - Verified external ID `E` already owned by verified account `B != A`, OR `A` already has `external_account_id != E` → **HARD REFUSE (`AccountIdentityConflictError`)**.
   - Unverified `A` (`external_account_id IS NULL`) with no owner of `E` → reconcile in-place (`external_account_id = E`, `identity_state = 'verified'`).
   - Unverified `A` (zero owned DB rows) matching keyless `local_detected` row `L` on exact API-verified `E` → bind `A`'s `credential_namespace` onto `L`, upgrade `L` to `'verified'`, remove empty shell `A`. If both hold rows → prompt explicit user confirmation.
3. **Zero-Heuristic Steam Offline Discovery (`loginusers.vdf`):** Exact `external_account_id = SteamID64` matches directly; otherwise **NEVER** auto-link by `PersonaName` or `"Steam"`. Create a separate keyless `local_detected` row and show a non-blocking *Confirm Account Link* prompt.
4. **Credential Namespacing:** OS Credential Manager keys use `AchievementTracker:acct:<credential_namespace>:<secret_name>` with read-fallback to legacy `AchievementTracker:<provider>:<secret_name>` for the default migrated account. Zero secrets in SQLite, exports, Friend Snapshots, logs, or Git.

---

## 4. Privacy-First Per-PC Device Identification

- **No `MachineGuid` or `COMPUTERNAME` Identity Derivation:** Never hash registry `MachineGuid` or use hostnames as primary IDs.
- **Stable Per-PC Random UUIDv4:** Stored locally on each host PC at `%LOCALAPPDATA%\AchievementTracker\local_device_id.json` (`{"device_uid": "<uuid4>", "created_at": "<UTC>"}`).
- **Portable USB Mode:** Because `local_device_id.json` lives on each host PC rather than the USB drive, moving a Portable USB drive across PCs automatically records distinct stable `device_id`s in the shared portable SQLite DB.
- **Unknown Device Mode:** If `local_device_id.json` is unwritable, runs honestly with `device_id = NULL` (and `origin_scope = 'standalone'` or `'account'` — never `'legacy_pre_v23'`), with an explicit UI indicator.
- **OS Reinstall Recovery:** Settings → *This Device → Link to Existing PC* re-binds `local_device_id.json` under explicit user confirmation.

---

## 5. Immutable Session Provenance & Standardized Half-Open Interval Semantics

### 5.1 Standardized Half-Open Interval Convention `[start, end)` (Universal Across All Sections)
Every interval calculation in Sections 5, 6, 7, and 8 uses **one unified half-open interval convention `[start, end)`** in UTC milliseconds (`YYYY-MM-DDTHH:MM:SS.mmmZ`):
- **Closed session:** `[started_at, ended_at)`.
- **Active (in-progress) session (`ended_at IS NULL`):** `[started_at, max(last_seen_at, started_at))` (never extrapolates to wall-clock `now` if heartbeat stopped).
- **Zero-duration session (`stop_at == started_at`):** Empty interval `[t, t) = ∅`, contributing `0.0` seconds and never overlapping any adjacent interval.
- **Interval union $U(S)$:** Sort non-empty `[s, e)` intervals by `s ASC`, merge whenever $s_{\text{next}} \le e_{\text{cur}}$ into $[s_{\text{cur}}, \max(e_{\text{cur}}, e_{\text{next}}))$, and sum `(e - s)` in seconds.
- **Watermark clipping $U_{\text{after}}(S, t)$:** Intersect each `[s, e)` with `[t, +∞)` → `[\max(s, t), e)` keeping only intervals with $e > \max(s, t)$. When $t = \text{NULL}$, returns $U(S)$ unchanged (zero exclusion).
- **Window clipping $U_{\text{window}}(S, a, b)$:** Intersect each `[s, e)` with `[a, b)` → `[\max(s, a), \min(e, b))` keeping only intervals with $\min(e, b) > \max(s, a)$ (clamping `NULL` endpoints to $\pm\infty$).
- **Boundary-Crossing Proof:** A single session `[s, e)` crossing a supersession boundary `t_sup` ($s < t_{\text{sup}} < e$) partitions into `[s, t_sup)` and `[t_sup, e)` with `[s, t_sup) ∩ [t_sup, e) = ∅` and `(t_sup - s) + (e - t_sup) = (e - s)` — zero double-counting and zero lost milliseconds.

### 5.2 Complete 5-Category Provenance Classification

| `origin_scope` | `account_id` | `device_id` | Meaning & How Created | Playtime Aggregation Category |
|---|---|---|---|---|
| `'legacy_pre_v23'` | `NULL` | `NULL` | **Historical v22 session** (migrated via `DEFAULT`; impossible to insert post-v23; immutable forever) | Enters Historical Overlap Pool $\mathcal{H}_{\text{pool}}$ (`S_legacy`, Q1); exact when solo, bounded when legacy PC counters or uncertain saves exist. |
| `'account'` | Non-NULL (`A`) | Known (`D`) or `NULL` | **Active account session** (post-v23 play under account `A`, including Unknown-Device mode) | Reconciled strictly inside Account `A`'s platform counter bounds (Section 7, Q2). |
| `'account'` | `NULL` | Known (`D`) or `NULL` | **Detached account session** (after Account Detach or Account Purge; `origin_scope` stays `'account'`) | **NEVER** enters standalone saves or `'legacy_pre_v23'`. Enters $\mathcal{H}_{\text{pool}}$ if unassigned detached PC launcher rows exist, or $T_{\text{indep}}$ as Detached Account Session History if none exist (e.g., after Account Purge) (Q3). |
| `'standalone'` | `NULL` | Known (`D`) | **Device-scoped standalone session** (post-v23 non-account play on PC `D`) | Attributed strictly to device `D`'s save-lineage windows $[w_{\text{start}}(r_k), w_{\text{end}}(r_k))$ if `D` has save rows, or directly to $T_{\text{indep}}$ if `D` has no save rows (Q4). |
| `'standalone'` | `NULL` | `NULL` | **Unknown-device (Kiosk) or device-deleted standalone session** (`origin_scope` stays `'standalone'`) | **NEVER** enters `'legacy_pre_v23'`. Reconciled with an unknown-device/detached post-v23 `save` row if present, or directly in $T_{\text{indep}}$ so Device Deletion never lets legacy floors swallow post-v23 standalone play (Q5). |

### 5.3 Authoritative Provenance-Driven SQL Queries (Disjoint & Exhaustive Partition)

```sql
-- Q1. Historical v22 sessions (strictly pre-v23)
SELECT id, started_at, ended_at, last_seen_at, end_reason
FROM sessions
WHERE game_id = :game_id AND origin_scope = 'legacy_pre_v23'
ORDER BY started_at ASC;

-- Q2. Active account sessions for Account A
SELECT id, device_id, started_at, ended_at, last_seen_at, end_reason
FROM sessions
WHERE game_id = :game_id AND origin_scope = 'account' AND account_id = :account_id
ORDER BY started_at ASC;

-- Q3. Detached account sessions (from detached or purged accounts; NEVER mixed into standalone)
SELECT id, device_id, started_at, ended_at, last_seen_at, end_reason
FROM sessions
WHERE game_id = :game_id AND origin_scope = 'account' AND account_id IS NULL
ORDER BY started_at ASC;

-- Q4. Device-scoped post-v23 standalone sessions for Device D (eligible for D's save windows only)
SELECT id, started_at, ended_at, last_seen_at, end_reason
FROM sessions
WHERE game_id = :game_id AND origin_scope = 'standalone' AND device_id = :device_id
ORDER BY started_at ASC;

-- Q5. Unknown-device or device-deleted post-v23 standalone sessions (NEVER classified as legacy)
SELECT id, started_at, ended_at, last_seen_at, end_reason
FROM sessions
WHERE game_id = :game_id AND origin_scope = 'standalone' AND device_id IS NULL
ORDER BY started_at ASC;
```

---

## 6. Formalized Playtime Reconciliation & Uncertainty Model

### 6.1 Strictly Disjoint Source Partitioning (Every Source Appears in Exactly One Bucket)
Every playtime source for canonical game `G` belongs to **exactly one** of three mutually exclusive buckets (zero double-counting):

1. **Bucket 1 — Confirmed Independent Sources ($\mathcal{C}_{\text{indep}}$ → $[T_{\text{indep\_lo}}, T_{\text{indep\_hi}}]$):**
   - **Qualification criterion:** Pairwise provably disjoint from EVERY other source in $\mathcal{C}_{\text{indep}}$, every base in $\mathcal{B}_{\text{indep}}$, and every uncertain lineage in $\mathcal{L}_{\text{unc}}$.
   - **Members:**
     - Each console/remote platform $P \in \mathcal{P}_{\text{remote}} = \{\text{'psn'}, \text{'xbox'}, \text{'retroachievements'}, \text{'hoyolab'}, \text{'valorant'}, \text{'shadps4'}, \text{'rpcs3'}\}$: $[\max(A_{\text{lo}}(P), L_{\text{legacy}}(P)),\; \max(A_{\text{hi}}(P), L_{\text{legacy}}(P))]$.
     - Each non-save post-v23 standalone device $D$ (`R(G, D) = ∅`): exact $[U(S_{\text{standalone\_dev}}(D)),\; U(S_{\text{standalone\_dev}}(D))]$.
     - Post-v23 unscoped standalone sessions (Q5) when no unknown-device/detached `save` row overlaps them: exact $[U(S_{\text{standalone\_unscoped}}), U(S_{\text{standalone\_unscoped}})]$.
     - Post-v23 detached account sessions (Q3) when no unassigned detached PC launcher row exists (e.g., after Account Purge): exact $[U(S_{\text{acct\_detached}}), U(S_{\text{acct\_detached}})]$.
     - Verified `auto_fresh` save lineages and `user_confirmed` separate lineages provably disjoint from $\mathcal{B}_{\text{indep}}$ and $\mathcal{L}_{\text{unc}}$.
     - Per-platform PC launcher total $[\max(A_{\text{lo}}(P), L_{\text{pc}}(P)),\; \max(A_{\text{hi}}(P), L_{\text{pc}}(P))]$ ($P \in \mathcal{P}_{\text{pc}} = \{\text{'steam'}, \text{'epic'}, \text{'gog'}\}$) **ONLY** when no `legacy_pre_v23` sessions or unassigned detached PC rows exist to overlap it; otherwise it participates strictly once inside $\mathcal{H}_{\text{pool}}$ below!
   - **Aggregation:** $[T_{\text{indep\_lo}}, T_{\text{indep\_hi}}] = \sum_{c \in \mathcal{C}_{\text{indep}}} [c_{\text{lo}}, c_{\text{hi}}]$.

2. **Bucket 2 — Mutually Independent Compatible Bases ($\mathcal{B}_{\text{indep}} = \{b_1, \dots, b_p\}$):**
   - **Qualification criterion:** Elements of $\mathcal{B}_{\text{indep}}$ MUST be **pairwise mutually independent of each other**, while each may potentially be overlapped by uncertain lineages in $\mathcal{L}_{\text{unc}}$.
   - **Collapse-First Rule for Potentially Mutually Overlapping Bases:**
     - Any historical/uncalibrated sources that **may overlap each other** — $S_{\text{legacy}}$ (Q1), legacy/unassigned PC launcher rows $L_{\text{pc}}(P)$ reconciled once per platform `P` with active accounts on `P` when $U(S_{\text{legacy}}) > 0$ or detached rows exist, legacy/unknown-device `save` row $L_{\text{save}}$, and detached account sessions $S_{\text{acct\_detached}}$ (Q3) when unassigned detached PC launcher rows exist — are **NEVER** placed as separate elements in $\mathcal{B}_{\text{indep}}$.
     - Instead, they are **collapsed FIRST** into **at most ONE** composite historical overlap pool element $H_{\text{pool}} = [H_{\text{pool\_lo}}, H_{\text{pool\_hi}}]$:
       $$H_{\text{pool\_lo}} = \max_{h \in \mathcal{H}_{\text{pool}}} h_{\text{lo}}, \qquad H_{\text{pool\_hi}} = \sum_{h \in \mathcal{H}_{\text{pool}}} h_{\text{hi}}$$
     - Because migrated v22 rows have `coverage_mode = 'unknown'` and `counter_covered_until = NULL`, **`synced_at` is NEVER used to exclude sessions**.
     - $H_{\text{pool}}$ (if non-empty) then joins any other **mutually independent** compatible bases (e.g., confirmed separate prior post-v23 save lineages) inside $\mathcal{B}_{\text{indep}}$.
   - Let $B_{\text{lo\_sum}} = \sum_{b \in \mathcal{B}_{\text{indep}}} b_{\text{lo}}$, $B_{\text{hi\_sum}} = \sum_{b \in \mathcal{B}_{\text{indep}}} b_{\text{hi}}$, and $B_{\text{lo\_max}} = \max_{b \in \mathcal{B}_{\text{indep}}} b_{\text{lo}}$ (`0` if empty).

3. **Bucket 3 — Uncertain Save Lineages ($\mathcal{L}_{\text{unc}} = \{U_1, \dots, U_k\}$):**
   - **Qualification criterion:** Save lineages containing an `'uncertain'` row that have not been confirmed independent of $\mathcal{B}_{\text{indep}}$.
   - Each $U_i$ has its current recomputed total $[U_{i,\text{lo}}, U_{i,\text{hi}}]$ from Section 8.2/7.3; $U_{\text{lo\_max}} = \max_{1 \le i \le k} U_{i,\text{lo}}$ (`0` if empty) and $U_{\text{hi\_sum}} = \sum_{i=1}^k U_{i,\text{hi}}$.

### 6.2 Master State-Based Bounds Formula (Always Recomputed From Complete Current State)
- **When $\mathcal{L}_{\text{unc}} = \emptyset$:**
  $$T_{\text{lower}} = T_{\text{indep\_lo}} + B_{\text{lo\_sum}}, \qquad T_{\text{upper}} = T_{\text{indep\_hi}} + B_{\text{hi\_sum}}$$
- **When $\mathcal{L}_{\text{unc}} \neq \emptyset$:**
  $$T_{\text{lower}} = T_{\text{indep\_lo}} + \big(B_{\text{lo\_sum}} - B_{\text{lo\_max}}\big) + \max\big(B_{\text{lo\_max}},\; U_{\text{lo\_max}}\big)$$
  $$T_{\text{upper}} = T_{\text{indep\_hi}} + B_{\text{hi\_sum}} + U_{\text{hi\_sum}}$$
- `playtime_uncertain = (T_upper > T_lower)`. Never display $T_{\text{lower}}$ as an exact total whenever `playtime_uncertain = True`.

### 6.3 Worked Examples (All Derived Directly From Section 6.2 Formulas)

1. **Pure Legacy Sessions + New Post-Migration Verified Fresh Save (`10h + 3h = 13h` exact):**
   - $\mathcal{H}_{\text{pool}} = \{[10, 10]\}$, $\mathcal{C}_{\text{indep}} = \{[3, 3]\}$, $\mathcal{L}_{\text{unc}} = \emptyset$ → $T_{\text{lower}} = T_{\text{upper}} = \mathbf{13.0\text{h}}$ (`playtime_uncertain = False`).
2. **Unknown Migrated Coverage With Sessions Before & After Old `synced_at` (`15h` legacy sessions + `10h` legacy Steam → `15–25h`):**
   - `legacy_steam = 10.0h` (`synced_at = Day1`, `counter_covered_until = NULL`, `exact_covered_until = NULL`, `unknown`); `S_legacy` has `12.0h` before `Day1` + `3.0h` after `Day1` = `15.0h` (`synced_at` never excludes anything).
   - $\mathcal{H}_{\text{pool}} = \{[15, 15], [10, 10]\}$ → $H_{\text{pool}} = [\max(15, 10), 15 + 10] = \mathbf{[15.0\text{h}, 25.0\text{h}]}$.
3. **Two Potentially Overlapping Compatible Historical Bases + One Uncertain Save (`10h` + `12h` + `15h` → `15–37h`):**
   - Collapse-First: $\mathcal{H}_{\text{pool}} = \{S_{\text{legacy}} = [10, 10],\; L_{\text{save}} = [12, 12]\}$ → $H_{\text{pool}} = [12.0\text{h}, 22.0\text{h}]$; $\mathcal{B}_{\text{indep}} = \{H_{\text{pool}}\}$; $\mathcal{L}_{\text{unc}} = \{U_1 = [15, 15]\}$.
   - $T_{\text{lower}} = (12 - 12) + \max(12, 15) = \mathbf{15.0\text{h}}$; $T_{\text{upper}} = 22 + 15 = \mathbf{37.0\text{h}}$ → **`15.0h – 37.0h`**.
4. **Two Mutually Independent Compatible Bases + One Uncertain Save (`20h`, `15h`, `U1=22h` → `37–57h`):**
   - $\mathcal{B}_{\text{indep}} = \{[20, 20], [15, 15]\}$ ($B_{\text{lo\_sum}} = 35, B_{\text{lo\_max}} = 20$); $\mathcal{L}_{\text{unc}} = \{[22, 22]\}$ → $T_{\text{lower}} = (35 - 20) + \max(20, 22) = \mathbf{37.0\text{h}}$; $T_{\text{upper}} = 35 + 22 = \mathbf{57.0\text{h}}$.
5. **Multiple Uncertain Lineages — Separated Pre-Update vs. Post-Update Scenarios (Correction 1):**
   - **Baseline:** $\mathcal{B}_{\text{indep}} = \{[10, 10]\}$, $\mathcal{L}_{\text{unc}} = \{U_1 = [15, 15], U_2 = [8, 8]\}$ → $T_{\text{lower}} = \max(10, 15, 8) = \mathbf{15.0\text{h}}$, $T_{\text{upper}} = 10 + 15 + 8 = \mathbf{33.0\text{h}}$ (**`15.0h – 33.0h`**).
   - **Growth Step 1 (from baseline, $U_1 +3\text{h} \to 18\text{h}$, $U_2 = 8\text{h}$):** $U_{\text{lo\_max}} = 18$, $U_{\text{hi\_sum}} = 26$ → **`18.0h – 36.0h`**.
   - **Growth Step 2 (from baseline, $U_1 = 15\text{h}$, $U_2 +3\text{h} \to 11\text{h}$):** $U_{\text{lo\_max}} = 15$, $U_{\text{hi\_sum}} = 26$ → **`15.0h – 36.0h`** (lower bound unchanged!).
   - **Scenario A (Original `B_compat=10h, U1=15h, U2=8h` → confirm `U1, U2` SAME lineage `lin_1 = max(15, 8) = 15h`):**
     - *A1 (`B_compat` remains potentially overlapping with `lin_1`):* $\mathcal{B}_{\text{indep}} = \{[10, 10]\}, \mathcal{L}_{\text{unc}} = \{[15, 15]\}$ → $T_{\text{lower}} = \max(10, 15) = \mathbf{15.0\text{h}}$, $T_{\text{upper}} = 10 + 15 = \mathbf{25.0\text{h}}$ (**`15.0h – 25.0h`**).
     - *A2 (`B_compat` confirmed independent of `lin_1`):* $\mathcal{C}_{\text{indep}} = \{[10, 10], [15, 15]\}, \mathcal{L}_{\text{unc}} = \emptyset$ → exact **`25.0h`**.
   - **Scenario B (Original `B_compat=10h, U1=15h, U2=8h` → confirm `U1, U2` INDEPENDENT):**
     - *B1 (all three mutually independent and exact):* $\mathcal{C}_{\text{indep}} = \{[10, 10], [15, 15], [8, 8]\}, \mathcal{L}_{\text{unc}} = \emptyset$ → exact **`33.0h`**.
     - *B2 (`U1, U2` mutually independent, `B_compat=10h` remains potentially overlapping with at most one of `{U1, U2}`):* $\mathcal{B}_{\text{indep}} = \{[15, 15], [8, 8]\}$ ($B_{\text{lo\_sum}} = 23, B_{\text{lo\_max}} = 15$), overlapping `10h` → $T_{\text{lower}} = (23 - 15) + \max(15, 10) = \mathbf{23.0\text{h}}$, $T_{\text{upper}} = 23 + 10 = \mathbf{33.0\text{h}}$ (**`23.0h – 33.0h`**).
   - **Scenario C (BOTH updated: `U1=18h, U2=11h, B_compat=10h` → confirm `U1, U2` SAME lineage `lin_1 = max(18, 11) = 18h`):**
     - *C1 (`B_compat=10h` remains potentially overlapping with `lin_1`):* $T_{\text{lower}} = \max(10, 18) = \mathbf{18.0\text{h}}$, $T_{\text{upper}} = 10 + 18 = \mathbf{28.0\text{h}}$ (**`18.0h – 28.0h`**).
     - *C2 (`B_compat=10h` confirmed independent of `lin_1`):* exact **`28.0h`**.
   - **Scenario D (BOTH updated: `U1=18h, U2=11h, B_compat=10h` → confirm `U1, U2` INDEPENDENT):**
     - *D1 (all three mutually independent and exact):* $\mathcal{C}_{\text{indep}} = \{[10, 10], [18, 18], [11, 11]\}, \mathcal{L}_{\text{unc}} = \emptyset$ → exact **`39.0h`**.
     - *D2 (`U1, U2` mutually independent, `B_compat=10h` remains potentially overlapping with at most one of `{U1, U2}`):* $\mathcal{B}_{\text{indep}} = \{[18, 18], [11, 11]\}$ ($B_{\text{lo\_sum}} = 29, B_{\text{lo\_max}} = 18$), overlapping `10h` → $T_{\text{lower}} = (29 - 18) + \max(18, 10) = \mathbf{29.0\text{h}}$, $T_{\text{upper}} = 29 + 10 = \mathbf{39.0\text{h}}$ (**`29.0h – 39.0h`**).

### 6.4 Uniform Uncertainty Contract Across All Views & Aggregates
Uniform API fields: `{"playtime_seconds": T_lower, "playtime_lower_bound_seconds": T_lower, "playtime_upper_bound_seconds": T_upper, "playtime_uncertain": bool, "uncertain_game_count": int}`.
- **Game Page:** Exact scalar if `T_lower == T_upper`, else explicit range `T_lower – T_upper`.
- **Account Vaults:** Scoped strictly to `account_id = A` via Section 7 bounds (never includes standalone `save` rows or `legacy_pre_v23` sessions).
- **Standalone PC Archive, Dashboard Overview, Global Vault & Profile Stats:** Sums `g.lower` and `g.upper` independently across included games (`total_lower = sum(g.lower)`, `total_upper = sum(g.upper)`), showing explicit range + `uncertain_game_count` whenever `total_upper > total_lower`.
- **Device View (`device_id = D`):** Displays exact local session union recorded on `D` (`U(sessions WHERE device_id = D)`) alongside per-game save counters and any cross-history continuity badge.

---

## 7. Corrected Coverage Watermark Model, Exact-Source Contract & Strict Monotonicity

### 7.1 Strict Exact-Coverage Source Qualification Contract
A caller/adapter may pass a non-NULL `source_exact_cutoff` **ONLY** when it satisfies one of two evidentiary guarantees:
1. **Authoritative Source-Provided Coverage Timestamp:** The remote platform API explicitly returns a server-side coverage watermark or per-session log proving all activity up to `source_exact_cutoff` is included in `incoming_secs`.
2. **Coincident Local Save-File Flush on This Host Device:** A local `platform = 'save'` file on host device `D` whose counter increased during/immediately after a locally tracked session `[s, e)` on `D`, where the observed file write falls within `[e, e + flush_tolerance]` (`120s`) and the counter delta matches the tracked local session — proving the save captured `[s, e)` up to `source_exact_cutoff = e`.

**Explicitly DISQUALIFIED (MUST pass `source_exact_cutoff = None`):** Locally generated wall-clock `now()`/`synced_at` timestamps; inferred/extrapolated delta timestamps; cumulative-only remote APIs with no coverage timestamp (Steam `GetOwnedGames`, PSN `playDuration`, Xbox OpenXBL, offline `localconfig.vdf`); pre-existing or copied save files read cold.

### 7.2 Strictly Monotonic Delta-Consumption Algorithm

```python
def apply_counter_sync(
    row,
    incoming_secs: float,
    now_iso: str,
    scope_sessions,
    source_exact_cutoff: str | None = None,  # ONLY set if Section 7.1 contract is met!
):
    old_counter = row.counter_covered_until  # NULL when coverage_mode == 'unknown'
    old_exact   = row.exact_covered_until    # NULL when no exact proof yet

    def monotonic_exact_update(cutoff: str | None, cur_counter: str | None, cur_exact: str | None):
        if cutoff is None:
            return cur_counter, cur_exact, None
        if cur_exact is not None and cutoff <= cur_exact:
            return cur_counter, cur_exact, None
        if cur_counter is not None and cutoff < cur_counter:
            return cur_counter, cutoff, "inferred_delta"
        return cutoff, cutoff, "exact"

    # 1. Stale or lower counter (monotonic playtime + strictly monotonic watermarks)
    if incoming_secs < row.playtime_seconds:
        return row.replace(synced_at=now_iso)

    # 2. Unchanged counter (strictly idempotent; NEVER permits backward watermark update)
    if incoming_secs == row.playtime_seconds:
        new_c, new_e, new_mode = monotonic_exact_update(source_exact_cutoff, old_counter, old_exact)
        if new_mode is not None:
            return row.replace(
                synced_at=now_iso,
                counter_covered_until=new_c,
                exact_covered_until=new_e,
                coverage_mode=new_mode,
            )
        return row.replace(synced_at=now_iso)

    # 3. Increased counter (delta > 0)
    delta = incoming_secs - row.playtime_seconds

    # 3a. Qualified exact-coverage source
    if source_exact_cutoff is not None:
        new_c, new_e, new_mode = monotonic_exact_update(source_exact_cutoff, old_counter, old_exact)
        if new_mode == "exact":
            return row.replace(
                playtime_seconds=incoming_secs,
                synced_at=now_iso,
                counter_covered_until=new_c,
                exact_covered_until=new_e,
                coverage_mode="exact",
            )
        old_counter, old_exact = new_c, new_e

    # 3b. Cumulative source without qualifying exact cutoff (inferred_delta or unknown)
    intervals = merged_half_open_intervals_after(scope_sessions, old_counter)
    new_counter = old_counter
    rem = delta
    for s_i, e_i in intervals:
        dur = e_i - s_i
        if rem <= 0 or dur <= 0:
            break
        if rem < dur:
            new_counter = s_i + rem
            rem = 0
            break
        rem -= dur
        new_counter = e_i

    if new_counter is None:
        return row.replace(
            playtime_seconds=incoming_secs,
            synced_at=now_iso,
            counter_covered_until=None,
            exact_covered_until=None,
            coverage_mode="unknown",
        )

    if old_counter is not None and new_counter < old_counter:
        new_counter = old_counter

    return row.replace(
        playtime_seconds=incoming_secs,
        synced_at=now_iso,
        counter_covered_until=new_counter,
        exact_covered_until=old_exact,
        coverage_mode="inferred_delta",
    )
```

### 7.3 Counter Display Bounds
- **`coverage_mode == 'exact'`:** $T_{\text{lo}} = T_{\text{hi}} = r.\text{playtime\_seconds} + U_{\text{after}}(S, r.\text{counter\_covered\_until})$ (**EXACT**).
- **`coverage_mode == 'inferred_delta'`:** $T_{\text{lo}} = r.\text{playtime\_seconds} + U_{\text{after}}(S, r.\text{counter\_covered\_until})$, $T_{\text{hi}} = r.\text{playtime\_seconds} + U_{\text{after}}(S, r.\text{exact\_covered\_until})$ (where $U_{\text{after}}(S, \text{NULL}) = U(S)$).
- **`coverage_mode == 'unknown'` (`counter_covered_until IS NULL`, `exact_covered_until IS NULL`):** $T_{\text{lo}} = \max(r.\text{playtime\_seconds}, U(S))$, $T_{\text{hi}} = r.\text{playtime\_seconds} + U(S)$ (never reads `synced_at`).

---

## 8. Tightened Save-Lineage Rules, Cross-Device Matching & Concurrency

### 8.1 Strengthened `auto_fresh` Evidence Contract & Cross-Device Tier 1 Matching (Corrections 2 & 4)

#### A. Strict `auto_fresh` Evidence Contract (Correction 2 — Zero Reliance on OS Filesystem Timestamps Alone)
Because the tracker is strictly anti-cheat safe (zero process hooks / zero `OpenProcess`), OS filesystem creation timestamps (`ctime`/`btime`) alone **NEVER** prove a save was newly created by the game (copying an existing file during a session produces a brand-new Windows `ctime`!). A save observation qualifies for `auto_fresh` **ONLY** when **ALL 5** conditions hold simultaneously:
1. **Recorded Pre-Session Absence Observation:** A completed pre-session scan strictly before `active_session.started_at` explicitly recorded that no save file existed at that path/slot on device `D`.
2. **First Subsequent Observation During Active Tracked Game Process:** First observed while the game's tracked process is actively running (or within its immediate post-exit flush window) AND not introduced via any user import/link/restore workflow.
3. **Credible Format-Level Creation Evidence (Low Counter Alone NEVER Qualifies):** Either:
   - **(a) Zero-Origin Live Progression Across Multiple Writes During the Same Session:** Initial observed counter is near-zero (`<= 120s` with zero pre-existing achievements/milestones) AND a subsequent write during the same active session advances monotonically in step with elapsed local session time (`|delta_save - delta_session| <= 120s`), **OR**
   - **(b) Authoritative In-Save Creation Metadata:** The save format itself embeds an internal creation timestamp (e.g., Subnautica `dateTicks` — NOT OS filesystem `ctime`/`btime`) falling inside `[active_session.started_at, first_observed_at]` AND `first_observed_seconds <= U_window(S_standalone_dev(D), active_session.started_at, first_observed_at) + 120s`.
4. **No Replacement / Copy / Restore Anomaly:** No replacement of an existing file/fingerprint while running, no non-monotonic drop, and no bulk copy/restore signature (multiple pre-populated slots or internal timestamps predating the session).
5. **No Tier 1 Fingerprint Match** to any existing save row (active or superseded).

**Mandatory Strict Fallback:** Whenever ANY of Conditions 1–5 cannot be reliably established (including an imported save copied during an active session, a restored backup copied during an active session, a save replaced while running, or any low-counter save with zero tracked local play), the observation MUST be classified as **`'uncertain'`**.

#### B. Deterministic Cross-Device Tier 1 Fingerprint Matching Rules (Correction 4)
When device `D` observes a **Tier 1** structural fingerprint `F` for canonical game `G`, query ALL existing `platform = 'save'` rows for `game_id = G AND save_fingerprint = F` across **all devices**, including both **active (`superseded_at IS NULL`) and superseded (`superseded_at IS NOT NULL`) rows** (superseded rows remain eligible because a restored backup may legitimately continue a save that another PC later reset). Let $M = \{\text{DISTINCT lineage\_id}\}$ across matching rows:

| Case | Matching Rows for `(G, F)` | Deterministic Behavior |
|---|---|---|
| **1. Single active row (`|M| == 1`)** | 1 row with `lineage_id = L` | Inherit `lineage_id = L`, set `lineage_confidence = 'auto_fingerprint'`. |
| **2. Multiple rows, same lineage (`|M| == 1`)** | Multiple rows (any devices, any mix of `lineage_confidence` values) all sharing `lineage_id = L` | Unambiguous single lineage → inherit `lineage_id = L`, set `lineage_confidence = 'auto_fingerprint'`. *(Note: if any existing row in `L` is `'uncertain'` relative to a legacy base, `L` remains in $\mathcal{L}_{\text{unc}}$ relative to that legacy base while still deduplicating the matching PCs as one lineage.)* |
| **3. Multiple rows, DIFFERENT lineages (`|M| > 1`)** | Matches `L1 != L2` (regardless of active/superseded or confidence) | **HARD SAFETY RULE:** NEVER pick one arbitrarily and NEVER auto-merge `L1` and `L2`! Assign a new provisional `lineage_id`, retain `save_fingerprint = F`, classify as **`'uncertain'`**, and require explicit user confirmation. |
| **4. Superseded lineage (`|M| == 1`, all matches superseded)** | Only frozen row(s) of `L` match `F` | Unambiguous continuity with `L` → new active row on `D` inherits `lineage_id = L`, `lineage_confidence = 'auto_fingerprint'` without mutating or reactivating any frozen superseded row. |
| **5. Other device reset to a newer lineage (`|M| == 1`)** | `dev=1` froze `lin_1 (fp=F)` and now runs `lin_2 (fp=F2)`; `dev=2` observes `fp=F` | Matches only `lin_1` (`|M| == 1`) → `dev=2` joins `lin_1` with `'auto_fingerprint'` while `dev=1`'s frozen `lin_1` stays frozen and `lin_2` remains completely independent. |
| **6. User confirmation (`user_confirmed`)** | User resolves an `'uncertain'` match | *Same save history:* align `lineage_id`s while preserving all per-device rows. *Separate playthrough:* retain distinct `lineage_id`s. |

### 8.2 Superseded Save Ordering, `+1ms` Attribution Semantics & Sequence Concurrency (Corrections 6 & 9)
- **Deterministic Ordering:** Device-scoped `platform = 'save'` rows on `(game_id, device_id)` carry strictly increasing `lineage_seq = 1, 2, 3, ...` (`ORDER BY lineage_seq ASC`, unique via `game_platform_playtime_save_seq`).
- **Half-Open Windows `[w_start, w_end)`:** $w_{\text{start}}(r_1) = -\infty$, $w_{\text{start}}(r_k) = r_{k-1}.\text{superseded\_at}$ ($k \ge 2$), $w_{\text{end}}(r_k) = r_k.\text{superseded\_at}$ ($k < m$), $w_{\text{end}}(r_m) = +\infty$.
- **Explicit `+1ms` Attribution Semantics (Correction 9):**
  - When superseding $r_k$ to insert $r_{k+1}$, set $t_{\text{sup}}(r_k) = \max(\text{now\_ms},\; (r_{k-1}.\text{superseded\_at} + 1\text{ms}) \text{ if } k \ge 2 \text{ else } \text{now\_ms})$.
  - **Total duration invariance:** Because the half-open windows strictly partition $(-\infty, +\infty)$ with zero gaps and zero overlaps, **total session duration $U(S)$ is 100% unchanged** — the safeguard never fabricates or loses playtime.
  - **Bounded attribution shift:** When two resets share the exact same millisecond, advancing $t_{\text{sup}}(r_k)$ by `+1ms` shifts **at most 1 millisecond of attribution** from the newer lineage's window `[t_sup_k, +∞)` to the intermediate lineage's window `[t_sup_{k-1}, t_sup_k)` while preserving exact total duration (`sum(per_lineage_session_ms) == exact_session_ms`).
- **Concurrent Save-Scan Sequence Allocation Protocol:**
  1. Allocating `next_seq = COALESCE(MAX(lineage_seq), 0) + 1`, freezing `r_old.superseded_at`, and inserting `r_new(lineage_seq = next_seq, superseded_at = NULL)` MUST run inside **one `BEGIN IMMEDIATE` transaction**.
  2. Under `PRAGMA busy_timeout = 30000`, a concurrent scan waits, enters `BEGIN IMMEDIATE`, and re-reads the committed active row on `(game_id, device_id)` (updating monotonically if the same save was already inserted, or allocating `seq+1` cleanly on a distinct save). On any `UNIQUE` conflict (`save_seq` or `one_active_save_per_device`), `ROLLBACK`, re-read in a fresh `BEGIN IMMEDIATE`, and retry up to `max_retries = 3`.
- **Lineage Aggregation (Q4 Only):** $S_{\text{row}}(r_k)$ clips Q4 (`origin_scope = 'standalone' AND device_id = D`) to `[w_start(r_k), w_end(r_k))`; $S_{\text{lineage}}(L) = \bigcup_{r \in \text{rows}(G, L)} S_{\text{row}}(r)$. Leading row $r^*$ maximizes `playtime_seconds` (tie-break: latest `counter_covered_until`, latest `synced_at`, highest `lineage_seq`), computing `[T_lo, T_hi]` via Section 7.3.

### 8.3 Structural Fingerprint Reliability Audit (Repository-Verified Against `game_saves.py` & `elden_ring_save.py`)

| Save Format (Repository-Verified) | Hashed Fields | Identifies | Preserved on Copy? | Changes on Reset? | Tier & Policy |
|---|---|---|---|---|---|
| **Stardew Valley** (`Saves/<Farm>/<Farm>` XML) | `("stardew_v1", <uniqueIDForThisGame>, <farmName>)` | Individual farm (64-bit random ID) | Yes | Yes | **Tier 1 (Reliable)** — eligible for `auto_fingerprint` |
| **Risk of Rain 2** (`UserProfiles/<uuid>.xml`) | `("ror2_v1", profile_filename_uuid)` | Individual profile UUID | Yes | Yes | **Tier 1 (Reliable)** — eligible for `auto_fingerprint` |
| **Minecraft: Java** (`saves/<world>/`) | `("minecraft_v1", level.dat RandomSeed, LevelName, player_uuid)` | Specific world + player | Yes | Yes | **Tier 1 only with `level.dat` seed**; player UUID alone is **Tier 2** |
| **Subnautica** (`SavedGames/slot*/gameinfo.json`) | `("subnautica_v1", dateTicks, gameMode)` | Specific save creation ticks | Yes | Yes | **Tier 1 only with `dateTicks`**; `slot*` alone is **Tier 2** |
| **Elden Ring** (`ER0000.sl2`/`.co2`) | `USER_DATA10` SteamID + slot + char name | Container/character slot | Yes | Not guaranteed if name reused | **Tier 2 (Weak)** — NEVER `auto_fingerprint` |
| **Vampire Survivors, Cuphead, Celeste, Balatro, Undertale, Slay the Spire, Brotato, Generic Scanner** | Fixed filenames or reusable slot indices | Fixed file / reusable slot | Yes | No | **Tier 2 (Forbidden)** — MUST store `save_fingerprint = NULL` |

---

## 9. Account & Device Lifecycle Workflows

### 9.1 Recommended Normal Action (Default — Zero Data Loss)
Archive/Disconnect sets `status = 'disconnected' | 'archived'`, preserving 100% of foreign keys, historical provenance, and `sessions.origin_scope`.

### 9.2 Immutable `achievement_events` & Idempotent Event Ingestion Contract (Correction 8)
- **Repository-Verified Facts (`001_initial.sql`, `events.py`):** `achievement_events` has `idempotency_key TEXT NOT NULL UNIQUE` and only one FK (`game_id REFERENCES games(id) ON DELETE SET NULL`). `achievement_unlocks.event_id REFERENCES achievement_events(id) ON DELETE SET NULL`. Current `events.py:record_event()` uses `ON CONFLICT (idempotency_key) DO NOTHING` and returns `(existing_id, False)` without verifying field/payload compatibility.
- **Proposed v23 Ingestion Contract for `record_event()`:**
  1. Execute `INSERT INTO achievement_events (...) VALUES (...) ON CONFLICT (idempotency_key) DO NOTHING`.
  2. If `cur.rowcount == 1`: return `(lastrowid, True)`.
  3. If `cur.rowcount == 0` (existing row with `idempotency_key` exists): read existing `(id, game_id, event_type, source, payload)` and compare against the incoming event using canonical sorted-key UTF-8 JSON (`json.dumps(json.loads(...), sort_keys=True, separators=(",", ":"))`):
     - **Compatible repeated import** (`existing.game_id == incoming_game_id` AND `existing.event_type == incoming_event_type` AND `existing.source == incoming_source` AND `canonical(existing.payload) == canonical(incoming_payload)`): leave the existing row 100% untouched (never overwrite `payload`, `occurred_at`, or `received_at`) and return `(existing.id, False)` as **idempotent success**.
     - **Incompatible repeated import** (any mismatch in `game_id`, `event_type`, `source`, or canonical `payload`): leave the existing row untouched and raise **`EventIdempotencyConflictError`** naming the colliding `idempotency_key` and mismatched fields!
  4. **Database-Level Immutability:** Trigger `achievement_events_immutable` (Section 2) blocks any `UPDATE` to `idempotency_key`, `event_type`, `source`, `payload`, `occurred_at`, or `received_at`, while permitting `game_id -> NULL` via `ON DELETE SET NULL`.
  5. **Purge Survival:** Deleting `achievements` during Account Purge or Standalone Purge cascades to `achievement_unlocks`, `achievement_hints`, and `game_run_unlocks` while leaving `achievement_events` untouched; readers treat JSON references inside `payload` as historical snapshots (`LEFT JOIN` only; never auto-replayed to re-unlock purged accounts).

### 9.3 Canonical Impact-Report Digest, Transactional Revalidation & Post-Commit Cleanup (Corrections 5 & 6)

#### A. Versioned Canonical Serialization Contract (`impact_digest_v1`, Correction 5)
Confirmation binds strictly to `(digest_format_version, sha256_hex)` where `digest_format_version = "impact_digest_v1"`. A changed format version MUST raise `StaleImpactReportError` and never silently validate an older report.
- **Typed Length-Prefixed Binary Encoding (Zero Delimiter Ambiguity, Explicit SQLite Type Distinction):**
  - `NULL` (`None`): `b"N"` + `struct.pack(">I", 0)`
  - `INTEGER` (`int`, excluding `bool`): `b"I"` + `struct.pack(">I", 8)` + `struct.pack(">q", val)` (signed 64-bit BE)
  - `REAL` (`float`): normalize `-0.0` → `+0.0`, reject `NaN`/`Inf`, encode as `b"R"` + `struct.pack(">I", 8)` + `struct.pack(">d", val)` (IEEE-754 BE double)
  - `TEXT` (`str`): `raw = val.encode("utf-8")` → `b"T"` + `struct.pack(">I", len(raw))` + `raw`
  - `BLOB` (`bytes`): `b"B"` + `struct.pack(">I", len(val))` + `val`
- **Framing & Deterministic Ordering:**
  1. Header: `encode_text("impact_digest_v1") || encode_text(workflow) || encode_int(target_id) || encode_text(canonical_mode_flags) || encode_int(len(table_sections))`.
  2. Table sections in fixed alphabetical order (`account_games`, `accounts`, `achievement_hints`, `achievement_unlocks`, `achievements`, `devices`, `game_platform_playtime`, `game_run_unlocks`, `game_runs`, `sessions`): `encode_text(table_name) || encode_int(len(rows))` + for each row sorted strictly by primary key ascending (`ORDER BY pk1 ASC, pk2 ASC`): `encode_int(len(fields)) || concat(encode_value(f) for f in fields)`.
  3. Collision sections in fixed order (`["achievements_collisions", "playtime_collisions"]`): `encode_text(name) || encode_int(len(rows))` + sorted collision tuples.
- **Exact Primary Key & Report-Relevant Fields Per Table:**
  - `accounts`: PK `(id)` → `(id, account_uid, platform, external_account_id, identity_state, status, credential_namespace)`
  - `devices`: PK `(id)` → `(id, device_uid, kind, label, status)`
  - `account_games`: PK `(account_id, game_id)` → `(account_id, game_id)`
  - `achievements`: PK `(id)` → `(id, game_id, source, key, account_id, device_id)`
  - `achievement_unlocks`: PK `(achievement_id)` → `(achievement_id, unlocked_at, verification_level, origin, event_id, device_id)`
  - `achievement_hints`: PK `(id)` → `(id, achievement_id, tier)`
  - `game_run_unlocks`: PK `(run_id, achievement_id)` → `(run_id, achievement_id)`
  - `game_platform_playtime`: PK `(id)` → `(id, game_id, platform, account_id, device_id, playtime_seconds, coverage_mode, counter_covered_until, exact_covered_until, lineage_id, lineage_confidence, lineage_seq, superseded_at)`
  - `sessions`: PK `(id)` → `(id, game_id, origin_scope, account_id, device_id, started_at, ended_at)`
  - `game_runs`: PK `(id)` → `(id, game_id, account_id, device_id, active)`

#### B. Transactional Revalidation & 3-Outcome Credential Cleanup Contract (Correction 6)
1. Generate pre-operation impact report (`digest_format_version`, `sha256_hex`, exact counts incl. `achievement_unlocks`, exact collision sets) and obtain explicit user confirmation.
2. Create and verify standalone SQLite safety backup (fail-closed).
3. Open `BEGIN IMMEDIATE`, assert `confirmed.digest_format_version == "impact_digest_v1"`, and recompute the exact canonical `sha256_hex`, category counts, and collision sets inside the write lock (never relying on `PRAGMA data_version` or counts alone). On any mismatch → `ROLLBACK` and raise `StaleImpactReportError`.
4. Execute workflow updates/deletes, assert `PRAGMA foreign_key_check == []`, and `COMMIT`.
5. **Explicit 3-Outcome Handling for Post-Commit OS Credential Manager Cleanup:**
   - **Outcome A (DB fails before `COMMIT`):** `ROLLBACK` DB atomically; leave OS credentials untouched; report `{db_committed: False, credentials_cleaned: False, status: "failed"}`.
   - **Outcome B (DB `COMMIT` succeeds AND credential cleanup succeeds):** Report `{db_committed: True, credentials_cleaned: True, status: "completed"}`.
   - **Outcome C (DB `COMMIT` succeeds BUT credential cleanup fails):** **NEVER** claim the DB rolled back! Report `{db_committed: True, credentials_cleaned: False, status: "completed_with_pending_credential_cleanup", pending_credential_namespace: "<ns>", cleanup_error: "<err>"}` clearly stating that the DB operation succeeded and committed while OS credential removal remains incomplete, and expose an idempotent **Retry Credential Cleanup** action operating exclusively on OS Credential Manager keys under `AchievementTracker:acct:<ns>:*` (zero database writes).

### 9.4 Workflow Execution & Exact 7-Column Save Detachment
- **Workflow 1 (`detach_account`):** Pre-flight collision hard-block (`DetachmentCollisionError`) → `DELETE account_games` → `UPDATE achievements/game_platform_playtime/sessions/game_runs SET account_id = NULL` *(never touching `sessions.origin_scope`)* → `DELETE accounts` → `PRAGMA foreign_key_check` → `COMMIT` → post-commit credential cleanup (3-outcome contract).
- **Workflow 2 (`purge_account`):** Impact report explicitly lists `accounts`, `account_games`, `achievements`, **`achievement_unlocks`** (cascade), `achievement_hints` (cascade), `game_run_unlocks` (cascade), `game_platform_playtime`, preserved `sessions` (`account_id -> NULL`, `origin_scope='account'` kept), preserved `game_runs` (`account_id -> NULL`), untouched `games` & `achievement_events`, and OS credentials. Inside `BEGIN IMMEDIATE`: `DELETE account_games` → `DELETE game_platform_playtime(account_id=A)` → `DELETE achievements(account_id=A)` → `UPDATE sessions/game_runs SET account_id = NULL` → `DELETE accounts` → `PRAGMA foreign_key_check` → `COMMIT` → post-commit credential cleanup.
- **Workflow 3 (`delete_device`):** Explicit `standalone_mode IN ('detach_standalone', 'purge_standalone')` and `account_playtime_conflict_policy IN ('block', 'promote_higher_monotonic')`. Account-scoped `dev=D` playtime promotes / deletes redundant / blocks on `dev > cloud`; standalone achievements hard-block detach on collision; standalone `platform='save'` hard-blocks detach if `(G, 'save', NULL, NULL)` exists, `D` has `> 1` save rows for `G`, or `lineage_id` is shared with another device. For eligible single-device `save` rows in `detach_standalone`, execute the exact 7-column `NULL` clear (satisfying every Section 2 `CHECK` and preserving monotonic watermarks untouched):
  ```sql
  UPDATE game_platform_playtime
  SET device_id = NULL, lineage_id = NULL, lineage_confidence = NULL,
      first_observed_seconds = NULL, save_fingerprint = NULL,
      superseded_at = NULL, lineage_seq = NULL
  WHERE account_id IS NULL AND device_id = :device_id AND platform = 'save';
  ```

### 9.5 Dependent Record Fate Matrix

| Dependent Table / Artifact | Archive (Default) | Account Detach (0 collisions) | Account Purge | Device Delete (`detach` / `purge`) |
|---|---|---|---|---|
| `games` | Preserved | Preserved | Preserved | Preserved |
| `account_games` | Preserved | Deleted | Deleted | Untouched |
| `achievements` (account) | Preserved | `account_id -> NULL` | Deleted (that account) | Untouched (`device_id` always `NULL`) |
| `achievements` (standalone `D`) | Preserved | Untouched | Untouched | `detach`: `device_id -> NULL` (blocked on collision); `purge`: Deleted |
| `achievement_unlocks` | Preserved | Preserved | Cascades (explicitly reported) | `device_id -> NULL` on surviving unlocks; cascades on purged standalone |
| `achievement_events` | Preserved | Preserved (immutable) | Preserved (immutable; 0 FK errors) | Preserved (immutable) |
| `achievement_hints` / `game_run_unlocks` | Preserved | Preserved | Cascades (purged account only) | Preserved on `detach`; cascades on purged standalone |
| `sessions` | Preserved | `account_id -> NULL` (`origin_scope='account'` kept) | `account_id -> NULL` (`origin_scope='account'` kept) | `device_id -> NULL` (`origin_scope` kept) |
| `game_runs` | Preserved | `account_id -> NULL` | `account_id -> NULL` | `device_id -> NULL` |
| `game_platform_playtime` (account) | Preserved | `account_id -> NULL` (blocked on collision) | Deleted (that account) | `dev=D` promoted / redundant-deleted / conflict-blocked |
| `game_platform_playtime` (standalone `D`) | Preserved | Untouched | Untouched | `detach`: 7-col `NULL` clear (blocked on collision/multi/shared); `purge`: Deleted |
| OS Credential Manager secrets | Optional on Disconnect | Deleted **post-`COMMIT`** (3-outcome contract) | Deleted **post-`COMMIT`** (3-outcome contract) | Untouched |

---

## 10. Migration Integrity, Standalone Backups, Kernel Lockfile & SQLite-Aware Parsing

### 10.1 Backup Destination, Standalone Verification & Kernel Lockfile Semantics
- **Distinct Deployment Roots (Zero Silent Redirection):** Development project root (`<project_root>/backups/pre_v23_migration_<UTC>.db`), Portable USB root (`<portable_root>/backups/pre_v23_migration_<UTC>.db`), Packaged Windows installation (`<app_data_root>/backups/pre_v23_migration_<UTC>.db` under `%LOCALAPPDATA%\AchievementTracker\`, never a separate read-only executable install directory).
- **Strict Fail-Closed & 4-Part User Error Contract:** Any directory, write, or verification failure aborts before opening a write transaction and reports: (1) failure reason, (2) full intended backup path, (3) corrective action, (4) confirmation that the original DB remains unmodified at v22.
- **Standalone SQLite Backup Guarantee:** `sqlite3.Connection.backup()` produces one self-contained standalone `.db` file (folding all committed WAL pages in), verified read-only in isolation (`size > 0`, `PRAGMA integrity_check == [('ok',)]`, `PRAGMA user_version == 22`, exact core table counts & playtime sum) before atomic rename (`_01`, `_02` on same-second collision; never overwriting or auto-deleting prior backups). Never delete WAL/SHM files to attempt to repair an incomplete backup; during restoration onto a working path, removing the *old working DB's* stale `-wal`/`-shm` sidecars prevents replaying stale post-migration frames on top of the clean standalone backup.
- **Kernel-Managed Migration Lockfile (`<db_dir>/.migration.lock`):** Acquired via OS exclusive handle lock (`CreateFileW` `dwShareMode=0` / `msvcrt.locking(..., LK_NBLCK, 1)`), never `Path.exists()`. Automatically released by the Windows kernel on crash/process termination; a leftover file path on disk with no open kernel handle is safely re-lockable.

### 10.2 SQLite-Aware Statement Parsing & Exact Ordered Migration Sequence (Correction 7)

**SQLite-Aware Statement Splitter (`split_sql_statements(sql_text)`):**
- **NEVER** split migration SQL on `;` (naive semicolon splitting corrupts every `CREATE TRIGGER ... BEGIN ...; END;` definition and semicolons inside string literals!).
- Accumulate lines into `buffer`, skipping leading whitespace and comment-only prefixes, and check `sqlite3.complete_statement(buffer)` (which uses SQLite's native lexer/grammar to recognize trigger `BEGIN ... END;` bodies, string literals, identifiers, and `--` / `/* ... */` comments).
- Whenever `sqlite3.complete_statement(buffer)` returns `True` and stripping SQL comments yields non-empty executable SQL, emit `buffer.strip()` as one complete statement and reset `buffer`.
- At EOF, if any non-comment remainder has `sqlite3.complete_statement(buffer) == False`, raise `MigrationError` before executing any statement.

**Exact Ordered Sequence (`v22 -> v23`, One Unbroken `BEGIN IMMEDIATE ... COMMIT`, `PRAGMA foreign_keys = ON`, Zero `executescript()`):**
1. **Pre-Check (Autocommit):** Assert `conn.in_transaction is False`, `PRAGMA foreign_keys == 1`, `PRAGMA user_version == 22`.
2. **Parse & Validate Migration SQL:** Run `split_sql_statements()` on `023_accounts_and_devices.sql` up front (fail before locking/touching DB on syntax/incomplete statement error).
3. **Acquire Kernel Exclusive Lockfile:** Fail-closed if held by another live process.
4. **Pre-Flight Health Assertions:** Assert `PRAGMA integrity_check == [('ok',)]`, `PRAGMA foreign_key_check == []`, and 0 incoming FKs/views/triggers on `game_platform_playtime`.
5. **Standalone Backup & Verify (File-Backed DBs):** Record `data_version_before` and pre-migration snapshot (all core table row counts + `game_platform_playtime` `SUM(playtime_seconds)` & sorted tuples); create standalone backup via `conn.backup()` to `.tmp`, verify read-only in isolation, and atomically rename (fail-closed).
6. **Open Atomic Boundary:** `conn.execute("BEGIN IMMEDIATE")`.
7. **Concurrent Writer Staleness Check Inside Lock:** Re-verify `PRAGMA data_version == data_version_before` AND snapshot counts/sums match verified backup identically (else `ROLLBACK`, release OS lock, raise `MigrationConcurrencyError`).
8. **Execute Parsed Statements Sequentially (`conn.execute(stmt)`):** Run every parsed statement (including all 7 triggers!) under `PRAGMA foreign_keys = ON`.
9. **Pre-Commit Data, Foreign-Key & Complete Rebuilt Schema Audit (Inside Same `BEGIN IMMEDIATE`):**
   - Assert `PRAGMA foreign_key_check == []`.
   - Assert exact row counts across all core tables and exact `game_platform_playtime` `SUM` & sorted tuples; assert all migrated `sessions` have `origin_scope = 'legacy_pre_v23', account_id IS NULL, device_id IS NULL`; assert all migrated `game_platform_playtime` rows have `account_id IS NULL, device_id IS NULL, counter_covered_until IS NULL, exact_covered_until IS NULL, coverage_mode = 'unknown'`, and all 6 save-lineage columns `NULL`.
   - Audit `PRAGMA table_info`, `PRAGMA foreign_key_list`, `PRAGMA index_list`/`index_info`, and `sqlite_master` for all expected columns, `CHECK` constraints, FKs, unique/partial indexes, and all 7 triggers (`achievements_account_device_insert/update`, `achievement_events_immutable`, `sessions_origin_scope_insert/immutable/update_guard`, `game_platform_playtime_watermarks_monotonic`).
10. **Version Bump & Commit:** `conn.execute("PRAGMA user_version = 23")`; `conn.execute("COMMIT")`.
11. **Post-Commit Verification & Unlock:** Assert `user_version == 23`, `foreign_keys == 1`, `integrity_check == [('ok',)]`, `foreign_key_check == []`; release OS lock handle.
12. **Rollback & Connection Preservation (On Any Failure in Steps 6–10):** `ROLLBACK` (reverting all DDL/DML/triggers/indexes/`user_version` atomically to v22); assert `PRAGMA foreign_keys == 1` in `finally`; release OS lock handle; raise `MigrationError`.

### 10.3 Ecosystem Compatibility
Lossless `earned_records[]` in `dedup.py`, Replay Runs & old-save safeguard, Steam offline `.bin` `SteamID64` scoping, `restore_database()` v1–v22 auto-migration and `> 23` refusal, privacy-scrubbed Friend Snapshots, API v1, Playnite, Heroic, TCP Connector, CLI, `Setup.exe`, Portable USB, and zero-handle anti-cheat process monitoring remain fully backward-compatible.

---

## 11. Concrete Regression Test Specifications *(PROPOSED — NOT RUN)*

> Every test below is **PROPOSED — NOT RUN**. Tests marked **[SQLite Direct]** execute raw SQL directly against SQLite to verify database-level `CHECK`, `UNIQUE`, `FK`, and `TRIGGER` enforcement independent of Python code.

| Test Name | Required Verification & Expected Outcome |
|---|---|
| `test_session_origin_scope` **[SQLite Direct]** | Migrated v22 sessions get `origin_scope='legacy_pre_v23', account_id=NULL, device_id=NULL`. Raw `INSERT` omitting `origin_scope`, or passing `'legacy_pre_v23'`, `('account', account_id=NULL)`, or `('standalone', account_id=1)` → **FAILS (`sessions_origin_scope_insert`)**. Raw `UPDATE` changing `origin_scope` → **FAILS (`sessions_origin_scope_immutable`)**. Raw `UPDATE` setting `account_id`/`device_id` on `'legacy_pre_v23'` or `account_id` on `'standalone'` → **FAILS (`sessions_origin_scope_update_guard`)**. |
| `test_session_detachment_provenance` **[SQLite Direct]** | Account Detach/Purge preserves `origin_scope='account'` (never enters Q1 or Q4). Device Delete preserves `origin_scope='standalone'` (never enters Q1). |
| `test_detached_session_playtime` **(Correction 3)** | **3A (Exact Steam floor + zero `S_legacy`):** `legacy_steam=100h` (`unknown`, `NULL` watermarks, `acct=NULL, dev=NULL`), `DolphMain=105h` (`steam, acct=1, dev=NULL, exact, counter=exact=T_sync`, `0h` pending), `S_legacy=0h`, Laptop `dev=2` standalone `5h` (`origin_scope='standalone', acct=NULL, dev=2`, no save row) → before & after deleting Laptop (`device_id -> NULL`, `origin_scope='standalone'` preserved in Q5): exact **`110.0h`** (`max(105, 100) + 5`). **3B (With `S_legacy=12h` + `DolphMain` `inferred_delta [105h, 107h]` + Laptop `5h`):** Collapse-First pool `H_pool=[105, 119]` + independent `5h` → before & after deleting Laptop: **`110.0h – 124.0h`** (exact `+5h` preserved on both bounds!). **3C (Purged account `4h` local sessions):** Kept in Q3 (`origin_scope='account', acct=NULL`), adds `+4h` to Global Historical Playtime without entering Standalone PC Archive. |
| `test_multiple_uncertain_lineage_updates` **(Correction 1)** | Separate assertions (never reusing stale pre-update values): **Baseline** (`B_compat=10h, U1=15h, U2=8h`) → `15.0h – 33.0h`. **Growth 1** (from baseline: `U1+3h=18h, U2=8h`) → `18.0h – 36.0h`. **Growth 2** (from baseline: `U1=15h, U2+3h=11h`) → **`15.0h – 36.0h`** (lower unchanged). **Scenario A** (original `10h, 15h, 8h`, confirm `U1=U2`): `15.0h – 25.0h` if `B_compat` potentially overlapping; exact `25.0h` if independent. **Scenario B** (original `10h, 15h, 8h`, confirm `U1 != U2`): exact `33.0h` if all 3 mutually independent; `23.0h – 33.0h` if `B_compat` potentially overlapping with at most one. **Scenario C** (both updated `U1=18h, U2=11h, B_compat=10h`, confirm `U1=U2`): **`18.0h – 28.0h`** if `B_compat` potentially overlapping; exact `28.0h` if independent. **Scenario D** (both updated `18h, 11h, 10h`, confirm `U1 != U2`): exact **`39.0h`** if all 3 mutually independent; `29.0h – 39.0h` if `B_compat` potentially overlapping with at most one. |
| `test_auto_fresh_classification` **(Correction 2)** | (1) Genuine newly created save (recorded pre-session absence + created during active tracked process + zero-origin multi-write progression or authoritative in-save creation timestamp within active session + no replacement/Tier 1 conflict) → **`'auto_fresh'`**. (2) Imported save copied during active session (fresh OS `ctime`, small pre-existing `15m` counter) → **`'uncertain'`**. (3) Restored backup copied during active session → **`'uncertain'`** (or `'auto_fingerprint'` only if unambiguous single-lineage Tier 1 match). (4) Save replaced while game is running → **`'uncertain'`**. (5) Low-counter imported save with `0s` tracked local play → **`'uncertain'`**. |
| `test_tier1_cross_device_fingerprint_matching` **(Correction 4)** | (1) Single active match → `'auto_fingerprint'`. (2) Multiple rows sharing same `lineage_id` (mixed confidences) → `'auto_fingerprint'` on same `lineage_id`. (3) Conflicting matches across `L1 != L2` → **NEVER merges or picks one**; classifies as **`'uncertain'`** and prompts user confirmation. (4) Match against superseded-only `L` → joins `L` with `'auto_fingerprint'` without altering frozen row. (5) Match against `dev=1`'s frozen `lin_1` after `dev=1` reset to `lin_2` → `dev=2` joins `lin_1` cleanly while `lin_2` stays independent. |
| `test_migrated_unknown_coverage_sessions_before_and_after_synced_at` **[SQLite Direct]** | Migrated v22 `legacy_steam=10h` (`synced_at=Day1`) gets `counter_covered_until=NULL, exact_covered_until=NULL, coverage_mode='unknown'`. With `S_legacy` having `12h` before `Day1` + `3h` after `Day1` (`15h` total) → **`15.0h – 25.0h`** (`synced_at` never excludes sessions). Raw SQL setting `coverage_mode='unknown'` with non-NULL watermark → **FAILS (`CHECK`)**. |
| `test_two_compatible_historical_bases_with_overlap` | `h1=S_legacy=10h` + `h2=legacy_save=12h` (potentially overlapping) + `U1=15h` → Collapse-First `H_pool=[12, 22]` → **`15.0h – 37.0h`**. Two mutually independent bases `b1=20h, b2=15h` + `U1=22h` → **`37.0h – 57.0h`**. |
| `test_playtime_delta_unknown_coverage` **[SQLite Direct]** | Account at `50h` (`exact`, `T0`) + `2h` pending `[T1, T2)`. Cumulative sync returns `52h` (`source_exact_cutoff=None`) → `counter=T2, exact=T0, inferred_delta` → **`52.0h – 54.0h`**; repeated `52h` sync strictly idempotent. |
| `test_backward_exact_cutoff_monotonicity` **[SQLite Direct]** | Unchanged counter (`52h`, `counter=T2, exact=T1`) + stale `source_exact_cutoff=T0` → ignored. Increased counter (`52h -> 55h`) + stale `T0` → `playtime=55h`, watermarks never regress. Raw SQL regressing `counter_covered_until` or `exact_covered_until` → **FAILS (`game_platform_playtime_watermarks_monotonic`)**. |
| `test_session_crossing_supersession_boundary` & `test_superseded_timestamp_ordering` **(Correction 9)** **[SQLite Direct]** | Session `[11:30, 12:30)` crossing `t_sup=12:00` splits into `[11:30, 12:00)` + `[12:00, 12:30)` (`1.0h` exact). Rapid same-millisecond resets at clock `T` assign `seq=1 (T)`, `seq=2 (T+1ms)`, `seq=3 (NULL)`: assert (1) exact total session duration preserved (`sum(per_lineage_ms) == exact_session_ms`), (2) deterministic per-lineage attribution shifting at most `1ms` between adjacent windows with zero gaps/overlaps, and (3) raw SQL duplicate `(game_id, device_id, lineage_seq)` or duplicate active row → **FAILS (`UNIQUE`)**. |
| `test_concurrent_save_scan_sequence_allocation` | Concurrent scans on `(game=1, dev=1)` serialize inside `BEGIN IMMEDIATE`, re-read committed active row, and retry cleanly on `UNIQUE` conflict with zero duplicate sequences. |
| `test_save_fingerprint_collisions` **[SQLite Direct]** | Tier 2 formats (`SaveData.sav`, `slot_0`, `undertale.ini`, `Elden Ring`) store `save_fingerprint=NULL` and never use `'auto_fingerprint'`. Raw SQL `auto_fingerprint` with `save_fingerprint=NULL` → **FAILS (`CHECK`)**. |
| `test_destructive_workflow_digest_revalidation_and_cleanup` **(Corrections 5 & 6)** **[SQLite Direct]** | (a) Two independent runs of `impact_digest_v1` over identical records produce identical SHA-256; SQLite types (`NULL`, `0`, `0.0`, `"0"`, `b"0"`) produce distinct digests; format version mismatch raises `StaleImpactReportError`. (b) Delete-and-reinsert swap between report and `BEGIN IMMEDIATE` (same counts, different PKs) caught by digest → `ROLLBACK` + `StaleImpactReportError`. (c) Outcome A (DB fail) leaves DB & credentials untouched; Outcome C (DB commits, OS credential delete raises) reports `db_committed=True, credentials_cleaned=False` without claiming DB rollback, and retrying cleanup removes OS secrets without touching DB. (d) Eligible Device Delete save detach executes 7-column `NULL` clear cleanly passing all `CHECK`s. |
| `test_account_purge_event_dependencies` **(Correction 8)** **[SQLite Direct]** | (a) Account Purge cascades `achievement_unlocks` (matching report), `achievement_hints`, `game_run_unlocks` while `achievement_events` survives untouched with `PRAGMA foreign_key_check == []`. (b) Compatible repeated `record_event()` with same `idempotency_key`, `game_id`, `event_type`, `source`, and canonical `payload` → returns `(existing_id, False)` leaving existing row untouched. (c) Incompatible repeated `record_event()` with same `idempotency_key` but different `payload`/`game_id`/`event_type`/`source` → raises `EventIdempotencyConflictError`, leaving existing row untouched. (d) Raw SQL `UPDATE` on `achievement_events.payload` → **FAILS (`achievement_events_immutable`)**; deleting parent game (`ON DELETE SET NULL` on `game_id`) still **SUCCEEDS**. |
| `test_migration_023_statement_parser_with_triggers` **(Correction 7)** | Parse the full `023_accounts_and_devices.sql` text (including all 7 `CREATE TRIGGER ... BEGIN ...; END;` blocks, comments, and quoted semicolons) with `split_sql_statements()` and execute every statement sequentially via `conn.execute(stmt)` inside one `BEGIN IMMEDIATE` transaction → zero syntax errors, zero `executescript()` calls, all 7 triggers created and verified in `sqlite_master`. |
| `test_migration_v22_to_v23_lock_and_recovery` | Full v22 upgrade + Step 9 schema/trigger/index audit; read-only backup dir fail-closed abort; concurrent writer `PRAGMA data_version` abort; kernel lockfile auto-released after simulated abrupt process termination; mid-migration rollback to v22 (`PRAGMA foreign_keys == 1`); and disposable-copy standalone backup recovery verified independently via `db.connect()`. |

---

## 12. Change Log (Rev 7 → Rev 8), Correction-to-Section Map & Remaining Blockers

### 12.1 Concise Change Log (Rev 7 → Rev 8)
1. **Fixed `test_multiple_uncertain_lineage_updates` (Correction 1):** Separated pre-update Scenarios A/B (`15h, 8h, 10h`) from post-update Scenarios C/D (`18h, 11h, 10h` → `18–28h` / `39h`) with explicit `B_compat` independence/overlap subcases derived directly from Section 6.2.
2. **Strengthened `auto_fresh` Evidence Contract (Correction 2):** Disqualified OS filesystem `ctime`/`btime` alone; required recorded pre-session absence + active process + zero-origin multi-write progression OR authoritative in-save creation metadata + no replacement anomaly, with strict fallback to `'uncertain'` across all 5 regression scenarios.
3. **Defined `test_detached_session_playtime` Precisely (Correction 3):** Explicitly specified account/device provenance, coverage modes, watermarks, and overlap assumptions for Sub-cases 3A (exact `110.0h` when `S_legacy=0h` and `DolphMain` is exact), 3B (Collapse-First `110–124h` when `S_legacy=12h` & `inferred_delta` exist), and 3C (purged account detached sessions).
4. **Defined Cross-Device Tier 1 Fingerprint Matching (Correction 4):** Specified deterministic rules for all 6 cases including superseded-lineage eligibility and the hard safety rule forcing `'uncertain'` (never auto-merging or picking arbitrarily) when a fingerprint matches multiple distinct `lineage_id`s.
5. **Specified Canonical Serialization for Impact-Report Digests (Correction 5):** Defined `impact_digest_v1` with format-version binding, length-prefixed typed binary framing distinguishing all SQLite storage classes (`NULL`, `INTEGER`, `REAL`, `TEXT`, `BLOB`), deterministic PK sorting, and exact column lists per table.
6. **Defined 3-Outcome Post-Commit Credential Cleanup Contract (Correction 6):** Explicitly separated DB rollback (Outcome A), full success (Outcome B), and committed-DB + pending-cleanup with idempotent retry (Outcome C).
7. **Specified SQLite-Aware Statement Parsing (Correction 7):** Prohibited naive `;` splitting, specified `sqlite3.complete_statement()` line-by-line parsing handling comments and trigger `BEGIN ... END;` bodies, and added `test_migration_023_statement_parser_with_triggers`.
8. **Specified Idempotent `achievement_events` Ingestion & Immutability (Correction 8):** Verified live `events.py` (`ON CONFLICT DO NOTHING` without payload checks), added `achievement_events_immutable` trigger (preserving `game_id ON DELETE SET NULL`), and required canonical compatibility checking raising `EventIdempotencyConflictError` on incompatible re-imports.
9. **Clarified `+1ms` Lineage Attribution Semantics (Correction 9):** Explicitly stated exact total duration invariance alongside the bounded `<= 1ms` attribution shift between adjacent windows on same-millisecond resets, with dedicated dual assertions.

### 12.2 Correction-to-Section Mapping Table

| Rev 8 Correction | Updated Sections |
|---|---|
| 1. Fix `test_multiple_uncertain_lineage_updates` | Section 6.3 (Ex. 5), Section 11 |
| 2. Strengthen `auto_fresh` classification | Section 8.1A, Section 11 |
| 3. Define `test_detached_session_playtime` precisely | Section 6.1, Section 11 |
| 4. Define cross-device Tier 1 fingerprint matching | Section 8.1B, Section 11 |
| 5. Canonical serialization for impact-report digests (`impact_digest_v1`) | Section 9.3A, Section 11 |
| 6. Credential cleanup failure after successful commit (3-outcome contract) | Section 9.3B, 9.4, 9.5, Section 11 |
| 7. SQLite-aware migration statement parsing (`sqlite3.complete_statement`) | Section 2 header, Section 10.2, Section 11 |
| 8. Idempotent `achievement_events` import & immutability | Section 1.1, Section 2 (`achievement_events_immutable`), Section 9.2, Section 11 |
| 9. Explicit `+1ms` lineage attribution semantics | Section 8.2, Section 11 |

### 12.3 Remaining Unresolved Technical Blockers
**None.** All 9 Rev 8 technical findings and all prior Rev 1–Rev 7 findings are resolved consistently across the specification.
