# Schema v23 Proposal — Final Rev 7 (First-Class Accounts, Devices & Multi-History Archive)

> **Document Status:** Final Implementation-Ready Technical Specification — Awaiting Explicit Approval  
> **Baseline Schema (Repository-Verified Read-Only):** Live SQLite Schema v22 (`001_initial.sql` through `022_game_ratings_and_notes.sql`; `PRAGMA user_version = 22`, untouched)  
> **Verification Separation Notice:**
> - **Repository-Verified Facts:** Checked read-only against `src/achievement_tracker/migrations/001`–`022`, `db.py`, `playtime.py`, `game_saves.py`, `elden_ring_save.py`, and `.gitignore`.
> - **Design Verification:** All proposed DDL, triggers, formulas, algorithms, and workflows are verified by static design analysis only.
> - **Executed Tests:** **NONE.** Every test in Section 11 is **PROPOSED — NOT RUN**.

---

## 1. Product Model, Verified v22 Facts & Core Architectural Invariants

Schema v23 adds first-class **Account** and **Device** identities onto the existing canonical **Game** model without collapsing independent play histories or fabricating historical ownership.

### 1.1 Repository-Verified Live v22 Schema Baseline
Verified read-only from `src/achievement_tracker/migrations/001`–`022` and `src/achievement_tracker/db.py`:
- **Live v22 tables (15 total):** `games`, `game_executables`, `game_aliases`, `game_external_ids`, `sessions`, `achievements`, `achievement_events`, `achievement_unlocks`, `achievement_hints`, `game_platform_playtime`, `game_runs`, `game_run_unlocks`, `game_collections`, `game_collection_items`, `friend_profiles`.
- **Verified `achievements.source` domain (`001_initial.sql`):** `CHECK (source IN ('platform_import', 'community', 'emulator', 'game_connector', 'tracker_auto', 'tracker_manual', 'unknown'))`. `'retroachievements'` is stored in `achievements.platform` (`004_metadata_and_platforms.sql`), not `achievements.source`.
- **Verified `achievement_events` foreign keys (`001_initial.sql`):** Only `game_id INTEGER REFERENCES games(id) ON DELETE SET NULL`. Zero FKs reference `achievements` or `achievement_unlocks`. Reverse FK: `achievement_unlocks.event_id INTEGER REFERENCES achievement_events(id) ON DELETE SET NULL`.
- **Verified `achievements` incoming child FKs:** `achievement_unlocks(achievement_id) ON DELETE CASCADE`, `achievement_hints(achievement_id) ON DELETE CASCADE`, and `game_run_unlocks(achievement_id) ON DELETE CASCADE`.
- **Verified `game_platform_playtime` (`015_progress_and_playtime.sql`):** `PRIMARY KEY (game_id, platform)`, `game_id REFERENCES games(id) ON DELETE CASCADE`, **zero incoming child FKs, zero views, zero triggers** across all 22 migrations.
- **Verified `sessions` (`001_initial.sql`, `002_session_heartbeat.sql`):** UTC millisecond timestamps (`YYYY-MM-DDTHH:MM:SS.mmmZ`), `CHECK (ended_at IS NULL OR ended_at >= started_at)`, `CHECK ((ended_at IS NULL) = (end_reason IS NULL))`, `sessions_one_active_per_game UNIQUE(game_id) WHERE ended_at IS NULL`.
- **Verified `db.py`:** `connect()` sets `isolation_level=None`, `PRAGMA foreign_keys = ON`, `PRAGMA busy_timeout = 30000`, `PRAGMA journal_mode = WAL`; `_apply()` currently executes migrations with `conn.executescript()`.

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

-- Strictly monotonic coverage watermarks enforced at the database level:
-- neither counter_covered_until nor exact_covered_until may ever move backwards or regress to NULL.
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
To guarantee that **no playtime source can ever be counted twice** and that no invalid mutual-independence assumption is ever made, every playtime source for canonical game `G` is placed into **exactly one** of three mutually exclusive buckets:

1. **Bucket 1 — Confirmed Independent Sources ($\mathcal{C}_{\text{indep}}$ → $[T_{\text{indep\_lo}}, T_{\text{indep\_hi}}]$):**
   - **Qualification criterion:** Pairwise provably disjoint from EVERY other source in $\mathcal{C}_{\text{indep}}$, every base in $\mathcal{B}_{\text{indep}}$, and every uncertain lineage in $\mathcal{L}_{\text{unc}}$.
   - **Members:**
     - Each console/remote platform $P \in \mathcal{P}_{\text{remote}} = \{\text{'psn'}, \text{'xbox'}, \text{'retroachievements'}, \text{'hoyolab'}, \text{'valorant'}, \text{'shadps4'}, \text{'rpcs3'}\}$: $[\max(A_{\text{lo}}(P), L_{\text{legacy}}(P)),\; \max(A_{\text{hi}}(P), L_{\text{legacy}}(P))]$.
     - Each non-save post-v23 standalone device $D$ (`R(G, D) = ∅`): exact $[U(S_{\text{standalone\_dev}}(D)),\; U(S_{\text{standalone\_dev}}(D))]$.
     - Post-v23 unscoped standalone sessions (Q5) when no unknown-device/detached `save` row overlaps them: exact $[U(S_{\text{standalone\_unscoped}}), U(S_{\text{standalone\_unscoped}})]$.
     - Post-v23 detached account sessions (Q3) when no unassigned detached PC launcher row exists (e.g., after Account Purge): exact $[U(S_{\text{acct\_detached}}), U(S_{\text{acct\_detached}})]$.
     - Verified `auto_fresh` save lineages created after any uncertain save (or `user_confirmed` separate from all other bases and uncertain lineages).
     - Active account-scoped PC launcher totals ($A(P)$ for $P \in \mathcal{P}_{\text{pc}} = \{\text{'steam'}, \text{'epic'}, \text{'gog'}\}$) **ONLY** when no `legacy_pre_v23` sessions or unassigned detached PC rows exist to overlap them; otherwise they participate in $\mathcal{H}_{\text{pool}}$ below (counted strictly once!).
   - **Aggregation:** $[T_{\text{indep\_lo}}, T_{\text{indep\_hi}}] = \sum_{c \in \mathcal{C}_{\text{indep}}} [c_{\text{lo}}, c_{\text{hi}}]$.

2. **Bucket 2 — Mutually Independent Compatible Bases ($\mathcal{B}_{\text{indep}} = \{b_1, \dots, b_p\}$):**
   - **Qualification criterion:** Elements of $\mathcal{B}_{\text{indep}}$ MUST be **pairwise mutually independent of each other**, while each may potentially be overlapped by uncertain lineages in $\mathcal{L}_{\text{unc}}$.
   - **Handling Potentially Mutually Overlapping Compatible Bases (Collapse-First Rule):**
     - Any historical/uncalibrated sources that **may overlap each other** — specifically:
       - $S_{\text{legacy}}$ (`origin_scope = 'legacy_pre_v23'`, Q1),
       - Legacy/unassigned PC launcher rows $L_{\text{pc}}(P)$ (`coverage_mode = 'unknown'`, `counter_covered_until = NULL`) reconciled once per platform `P` as $[\max(A_{\text{lo}}(P), L_{\text{pc}}(P)), \max(A_{\text{hi}}(P), L_{\text{pc}}(P))]$ when $U(S_{\text{legacy}}) > 0$ or detached account rows exist,
       - Legacy/unknown-device `save` row $L_{\text{save}}$ (`platform='save', device_id IS NULL`),
       - Detached account sessions $S_{\text{acct\_detached}}$ (Q3) when unassigned detached PC launcher rows exist —
     - are **NEVER** inserted as separate elements of $\mathcal{B}_{\text{indep}}$! Instead, they are **collapsed FIRST** into **at most ONE** composite historical overlap pool element $H_{\text{pool}} = [H_{\text{pool\_lo}}, H_{\text{pool\_hi}}]$:
       $$H_{\text{pool\_lo}} = \max_{h \in \mathcal{H}_{\text{pool}}} h_{\text{lo}}, \qquad H_{\text{pool\_hi}} = \sum_{h \in \mathcal{H}_{\text{pool}}} h_{\text{hi}}$$
     - Note: Because migrated v22 rows have `coverage_mode = 'unknown'` and `counter_covered_until = NULL`, **`synced_at` is NEVER used to exclude sessions from $H_{\text{pool\_lo}}$ or $H_{\text{pool\_hi}}$**.
     - $H_{\text{pool}}$ (if non-empty) then joins any other **mutually independent** compatible bases (such as confirmed separate post-v23 save lineages $L \in \mathcal{L}_{\text{conf}}$ that existed before an uncertain save was imported) inside $\mathcal{B}_{\text{indep}}$!
   - Let $B_{\text{lo\_sum}} = \sum_{b \in \mathcal{B}_{\text{indep}}} b_{\text{lo}}$, $B_{\text{hi\_sum}} = \sum_{b \in \mathcal{B}_{\text{indep}}} b_{\text{hi}}$, and $B_{\text{lo\_max}} = \max_{b \in \mathcal{B}_{\text{indep}}} b_{\text{lo}}$ (`0` if empty).

3. **Bucket 3 — Uncertain Save Lineages ($\mathcal{L}_{\text{unc}} = \{U_1, \dots, U_k\}$):**
   - **Qualification criterion:** Save lineages containing an `'uncertain'` row that have not been confirmed independent of $\mathcal{B}_{\text{indep}}$.
   - Each $U_i$ has its current recomputed total $[U_{i,\text{lo}}, U_{i,\text{hi}}]$ from Section 8.2/7.3.
   - Let $U_{\text{lo\_max}} = \max_{1 \le i \le k} U_{i,\text{lo}}$ (`0` if empty) and $U_{\text{hi\_sum}} = \sum_{i=1}^k U_{i,\text{hi}}$.

### 6.2 Master State-Based Bounds Formula (Always Recomputed From Complete Current State)
- **When $\mathcal{L}_{\text{unc}} = \emptyset$:**
  $$T_{\text{lower}} = T_{\text{indep\_lo}} + B_{\text{lo\_sum}}, \qquad T_{\text{upper}} = T_{\text{indep\_hi}} + B_{\text{hi\_sum}}$$
- **When $\mathcal{L}_{\text{unc}} \neq \emptyset$:**
  $$T_{\text{lower}} = T_{\text{indep\_lo}} + \big(B_{\text{lo\_sum}} - B_{\text{lo\_max}}\big) + \max\big(B_{\text{lo\_max}},\; U_{\text{lo\_max}}\big)$$
  $$T_{\text{upper}} = T_{\text{indep\_hi}} + B_{\text{hi\_sum}} + U_{\text{hi\_sum}}$$
- `playtime_uncertain = (T_upper > T_lower)`. Never display $T_{\text{lower}}$ as an exact total whenever `playtime_uncertain = True`.

### 6.3 Required Worked Examples (Verified Internally Consistent)

1. **Pure Legacy Sessions + New Post-Migration Verified Fresh Save (`10h + 3h = 13h` exact):**
   - $\mathcal{H}_{\text{pool}} = \{S_{\text{legacy}} = [10, 10]\}$ → $H_{\text{pool}} = [10, 10]$; $\mathcal{C}_{\text{indep}} = \{\text{new auto\_fresh save } [3, 3]\}$; $\mathcal{L}_{\text{unc}} = \emptyset$.
   - $T_{\text{lower}} = 3 + 10 = \mathbf{13.0\text{h}}$, $T_{\text{upper}} = 3 + 10 = \mathbf{13.0\text{h}}$ (**exact `13.0h`, `playtime_uncertain = False`**).

2. **Unknown Migrated Coverage With Sessions Both Before AND After Old `synced_at` (`15h` legacy sessions + `10h` legacy Steam → `15–25h`):**
   - `legacy_steam = 10.0h` (`synced_at = Day1`, `counter_covered_until = NULL`, `exact_covered_until = NULL`, `coverage_mode = 'unknown'`).
   - `S_legacy` has `12.0h` on Day0 (before `Day1`) + `3.0h` on Day2 (after `Day1`) → $U(S_{\text{legacy}}) = 15.0\text{h}$ (`synced_at` is NOT used to exclude anything!).
   - $\mathcal{H}_{\text{pool}} = \{[15, 15], [10, 10]\}$ → $H_{\text{pool}} = [\max(15, 10), 15 + 10] = [15.0\text{h}, 25.0\text{h}]$.
   - **Result: `15.0h – 25.0h` (`playtime_uncertain = True`)** — never displayed as an exact `15.0h`!

3. **Two Potentially Overlapping Compatible Historical Bases + One Uncertain Save (Correction 4 Required Example):**
   - `h1 = S_legacy = 10.0h`, `h2 = legacy_save = 12.0h` (both migrated unknown coverage, potentially overlapping each other!), plus `U1 = imported_save = 15.0h` (`uncertain`).
   - Collapse-first rule: $\mathcal{H}_{\text{pool}} = \{[10, 10], [12, 12]\}$ → ONE composite base $H_{\text{pool}} = [\max(10, 12), 10 + 12] = [12.0\text{h}, 22.0\text{h}]$.
   - $\mathcal{B}_{\text{indep}} = \{H_{\text{pool}}\}$ ($B_{\text{lo\_sum}} = B_{\text{lo\_max}} = 12.0\text{h}$, $B_{\text{hi\_sum}} = 22.0\text{h}$); $\mathcal{L}_{\text{unc}} = \{U_1 = [15, 15]\}$.
   - $T_{\text{lower}} = (12 - 12) + \max(12, 15) = \mathbf{15.0\text{h}}$ (true minimum if all 3 come from one playthrough!).
   - $T_{\text{upper}} = 22 + 15 = \mathbf{37.0\text{h}}$ (true maximum if all 3 are independent: `10 + 12 + 15`!).
   - **Result: `15.0h – 37.0h` (`playtime_uncertain = True`)**! *(Contrast with the invalid uncollapsed formula, which falsely gave `25.0h` as the lower bound!)*

4. **Two Mutually Independent Compatible Bases + One Uncertain Save:**
   - `b1 = dev1_auto_fresh = [20, 20]`, `b2 = dev2_auto_fresh = [15, 15]` (confirmed mutually independent), plus `U1 = dev3_uncertain = [22, 22]`.
   - $\mathcal{B}_{\text{indep}} = \{[20, 20], [15, 15]\}$ ($B_{\text{lo\_sum}} = 35$, $B_{\text{lo\_max}} = 20$, $B_{\text{hi\_sum}} = 35$).
   - $T_{\text{lower}} = (35 - 20) + \max(20, 22) = \mathbf{37.0\text{h}}$; $T_{\text{upper}} = 35 + 22 = \mathbf{57.0\text{h}}$ → **`37.0h – 57.0h`**.

5. **Multiple Uncertain Lineages (4 State-Recomputation Cases):**
   - Starting state: $\mathcal{B}_{\text{indep}} = \{H_{\text{pool}} = [10, 10]\}$, $\mathcal{L}_{\text{unc}} = \{U_1 = 15\text{h}, U_2 = 8\text{h}\}$ → baseline **`15.0h – 33.0h`**.
   - **5a (Largest grows: $U_1: 15\text{h} \to 18\text{h}$):** $U_{\text{lo\_max}} = 18$, $U_{\text{hi\_sum}} = 26$ → **`18.0h – 36.0h`**.
   - **5b (Smaller grows: $U_2: 8\text{h} \to 11\text{h}$, $U_1 = 15\text{h}$):** $U_{\text{lo\_max}} = 15$, $U_{\text{hi\_sum}} = 26$ → **`15.0h – 36.0h`** (lower bound stays unchanged!).
   - **5c ($U_1$ and $U_2$ confirmed same lineage):** Merged lineage total = `max(15, 8) = 15h` → **`15.0h – 25.0h`** against `10h` historical base (or exact `15.0h` if no historical base).
   - **5d ($U_1$ and $U_2$ confirmed independent):** Separate from `10h` base too → exact **`33.0h`**; still unknown overlap with `10h` base → `10h` can overlap at most one of `{15h, 8h}` → **`23.0h – 33.0h`**.

6. **Single Uncertain Imported Save Over Historical Sessions (`10h` + `12h` → `12–22h`, then `+3h` independent → `15–25h`):**
   - Initially $\mathcal{B}_{\text{indep}} = \{[10, 10]\}$, $\mathcal{L}_{\text{unc}} = \{[12, 12]\}$ → **`12.0h – 22.0h`**.
   - Adding confirmed independent `+3.0h` into $\mathcal{C}_{\text{indep}}$ → **`15.0h – 25.0h`**.

### 6.4 Uniform Uncertainty Contract Across All Views & Aggregates
Uniform API fields: `{"playtime_seconds": T_lower, "playtime_lower_bound_seconds": T_lower, "playtime_upper_bound_seconds": T_upper, "playtime_uncertain": bool, "uncertain_game_count": int}`.
- **Game Page:** Exact scalar if `T_lower == T_upper`, else explicit range `T_lower – T_upper`.
- **Account Vaults:** Scoped strictly to `account_id = A` using Section 7 bounds (never includes standalone `save` rows or `legacy_pre_v23` sessions).
- **Standalone PC Archive, Dashboard Overview, Global Vault & Profile Stats:** Sums `g.lower` and `g.upper` independently across included games (`total_lower = sum(g.lower)`, `total_upper = sum(g.upper)`), showing explicit range + `uncertain_game_count` whenever `total_upper > total_lower`.
- **Device View (`device_id = D`):** Displays exact local session union recorded on `D` (`U(sessions WHERE device_id = D)`) alongside per-game save counters and any cross-history continuity badge.

---

## 7. Corrected Coverage Watermark Model, Exact-Source Contract & Strict Monotonicity

### 7.1 Strict Exact-Coverage Source Qualification Contract (Correction 3)
A non-NULL `source_exact_cutoff` does **NOT** automatically qualify as proof of exact coverage. A caller/adapter may supply `source_exact_cutoff` **ONLY** when it satisfies one of these evidentiary guarantees:
1. **Authoritative Source-Provided Coverage Timestamp:** The remote platform API explicitly returns a server-side coverage watermark or per-session log proving all activity up to `source_exact_cutoff` is included in `incoming_secs`.
2. **Coincident Local Save-File Flush on This Host Device:** A local `platform = 'save'` file on the active host device `D` whose counter increased during/immediately after a locally tracked session `[s, e)` on `D`, where the file's observed write timestamp `file_mtime` lies within the session's flush window `[e, e + flush_tolerance]` (e.g., `120s`) and the observed delta matches the tracked local play — proving the save captured `[s, e)` up to `source_exact_cutoff = e`.

**Explicitly DISQUALIFIED from `exact` (MUST pass `source_exact_cutoff = None`):**
- Locally generated wall-clock `now()` / `synced_at` timestamps;
- Inferred or extrapolated timestamps derived from counter deltas;
- Cumulative-only remote APIs with no coverage timestamp (Steam `GetOwnedGames`, PSN Game List `playDuration`, Xbox OpenXBL, offline `localconfig.vdf`);
- Pre-existing or copied save files read cold without a coincident active session write.

### 7.2 Strictly Monotonic Delta-Consumption Algorithm (Corrections 1 & 2)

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

    # Helper: reject/ignore any backward exact cutoff (strict monotonicity!)
    def monotonic_exact_update(cutoff: str | None, cur_counter: str | None, cur_exact: str | None):
        if cutoff is None:
            return cur_counter, cur_exact, None
        # Stale relative to existing exact watermark -> safely ignore!
        if cur_exact is not None and cutoff <= cur_exact:
            return cur_counter, cur_exact, None
        # Stale relative to existing counter watermark -> raise exact only up to cutoff,
        # NEVER regress counter_covered_until, and stay 'inferred_delta' (exact < counter)!
        if cur_counter is not None and cutoff < cur_counter:
            return cur_counter, cutoff, "inferred_delta"
        # cutoff >= both cur_counter and cur_exact -> advance both to proven 'exact'!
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

    # 3. Increased counter (delta = incoming_secs - row.playtime_seconds > 0)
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
        # If source_exact_cutoff was older than existing counter_covered_until,
        # keep monotonic exact floor (new_e) and fall through to inferred_delta without regressing new_c!
        old_counter, old_exact = new_c, new_e

    # 3b. Cumulative source without qualifying exact cutoff (inferred_delta or unknown)
    #     Allocate delta chronologically over half-open intervals [s_i, e_i) strictly after old_counter.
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

    # Maintain SQL 3-way CHECK invariant:
    # if no local interval was allocated and old_counter was NULL, stay 'unknown' (counter IS NULL)!
    if new_counter is None:
        return row.replace(
            playtime_seconds=incoming_secs,
            synced_at=now_iso,
            counter_covered_until=None,
            exact_covered_until=None,
            coverage_mode="unknown",
        )

    # Guarantee non-decreasing counter_covered_until even under clock anomalies
    if old_counter is not None and new_counter < old_counter:
        new_counter = old_counter

    return row.replace(
        playtime_seconds=incoming_secs,
        synced_at=now_iso,
        counter_covered_until=new_counter,
        exact_covered_until=old_exact,  # NEVER advanced by inferred_delta!
        coverage_mode="inferred_delta",
    )
```

### 7.3 Counter Display Bounds (Zero Silent Exclusion on `unknown` Coverage)
For a counter row `r` and scope sessions $S$:
- **`coverage_mode == 'exact'` (`exact_covered_until == counter_covered_until`):**
  $$T_{\text{lo}} = T_{\text{hi}} = r.\text{playtime\_seconds} + U_{\text{after}}(S,\; r.\text{counter\_covered\_until}) \qquad (\text{EXACT})$$
- **`coverage_mode == 'inferred_delta'` (`counter_covered_until IS NOT NULL`):**
  $$T_{\text{lo}} = r.\text{playtime\_seconds} + U_{\text{after}}(S,\; r.\text{counter\_covered\_until}), \qquad T_{\text{hi}} = r.\text{playtime\_seconds} + U_{\text{after}}(S,\; r.\text{exact\_covered\_until})$$
  *(When `r.exact_covered_until IS NULL`, $U_{\text{after}}(S, \text{NULL}) = U(S)$.)*
- **`coverage_mode == 'unknown'` (`counter_covered_until IS NULL`, `exact_covered_until IS NULL`):**
  $$T_{\text{lo}} = \max\big(r.\text{playtime\_seconds},\; U(S)\big), \qquad T_{\text{hi}} = r.\text{playtime\_seconds} + U(S)$$
  *(Never reads `synced_at` and never excludes local sessions from the lower bound without proof!)*

---

## 8. Tightened Save-Lineage Rules, Sequence Concurrency & Structural Fingerprints

### 8.1 Save Freshness & Continuity Classification
1. **`auto_fingerprint`:** Assigned **ONLY** when a **Tier 1 (Reliable)** structural fingerprint (Section 8.3) matches an existing `platform = 'save'` row for `game_id`.
2. **`auto_fresh` (Strict Conjunction — Low Counter Alone NEVER Qualifies):** Assigned **ONLY** when:
   - The save file was verified absent prior to the active tracked session on device `D` (`file_created_at >= active_session.started_at`), **AND**
   - `first_observed_seconds <= U_window(S_standalone_dev(D), save_created_at, now) + 120s`, **AND**
   - No other `platform = 'save'` row shares a Tier 1 fingerprint with this file.
   - *(An imported save with `20 minutes` of progress and `0s` local sessions on `D` is classified **`'uncertain'`**.)*
3. **`uncertain`:** Assigned in all other cases (pre-existing/imported saves without Tier 1 match, large initial counter, low initial counter without tracked creation, or incomplete history).
4. **`user_confirmed`:** User explicitly confirms *"Same save history"* (aligns `lineage_id`, preserves both device rows) or *"Separate playthrough"* (keeps distinct `lineage_id`s).

### 8.2 Superseded Save Ordering, Half-Open Windows & Sequence Concurrency (Corrections 5 & 6)
- **Deterministic Ordering:** Rows on `(game_id, device_id)` carry strictly increasing `lineage_seq = 1, 2, 3, ...` (`ORDER BY lineage_seq ASC`, enforced by `game_platform_playtime_save_seq`).
- **Half-Open Windows `[w_start, w_end)`:** $w_{\text{start}}(r_1) = -\infty$, $w_{\text{start}}(r_k) = r_{k-1}.\text{superseded\_at}$ ($k \ge 2$), $w_{\text{end}}(r_k) = r_k.\text{superseded\_at}$ ($k < m$), $w_{\text{end}}(r_m) = +\infty$.
- **`+1ms` Supersession Ordering Safeguard:** When superseding $r_k$ to insert $r_{k+1}$, set $t_{\text{sup}} = \max(\text{now\_ms},\; (r_{k-1}.\text{superseded\_at} + 1\text{ms}) \text{ if } k \ge 2 \text{ else } \text{now\_ms})$. **Clarification:** This `+1ms` floor is strictly an **ordering and non-empty window-boundary safeguard** so rapid same-millisecond resets cannot create zero-length `[t, t)` windows — it NEVER fabricates, adds, or subtracts any playtime seconds (session durations are always measured strictly from their actual `[started_at, stop_at)` intervals).
- **Concurrent Save-Scan Sequence Allocation Protocol (Correction 6):**
  1. **Mandatory `BEGIN IMMEDIATE` Allocation:** Computing `next_seq = COALESCE(MAX(lineage_seq), 0) + 1`, updating `r_old.superseded_at = t_sup`, and inserting `r_new(lineage_seq = next_seq, superseded_at = NULL)` MUST execute inside **one `BEGIN IMMEDIATE` transaction** (never computing `next_seq` before acquiring the write lock!).
  2. **Re-Read & Conflict/Retry Behavior:** Under `PRAGMA busy_timeout = 30000`, a concurrent scan waits until the first scan commits. Once it enters `BEGIN IMMEDIATE`, it re-reads the current active row on `(game_id, device_id)`:
     - If the first scan already created the row for the same save/fingerprint, the second scan updates monotonically (idempotent) instead of allocating a duplicate sequence!
     - If a `UNIQUE` conflict on `game_platform_playtime_save_seq` or `game_platform_playtime_one_active_save_per_device` ever occurs, execute `ROLLBACK`, re-read the committed active row in a fresh `BEGIN IMMEDIATE`, and retry up to `max_retries = 3` before raising a conflict error.
- **Lineage Aggregation (Using Q4 Only):** $S_{\text{row}}(r_k)$ clips Q4 (`origin_scope = 'standalone' AND device_id = D`) to `[w_start(r_k), w_end(r_k))`; $S_{\text{lineage}}(L) = \bigcup_{r \in \text{rows}(G, L)} S_{\text{row}}(r)$ (strictly disjoint across distinct lineages). Leading row $r^*$ maximizes `playtime_seconds` (tie-break: latest `counter_covered_until`, latest `synced_at`, highest `lineage_seq`), computing `[T_lo, T_hi]` via Section 7.3's coverage rules!

### 8.3 Structural Fingerprint Reliability Audit (Repository-Verified Against `game_saves.py` & `elden_ring_save.py`)

| Save Format (Repository-Verified) | Hashed Fields | Identifies | Preserved on Copy? | Changes on Reset? | Tier & Policy |
|---|---|---|---|---|---|
| **Stardew Valley** (`Saves/<Farm>/<Farm>` XML) | `("stardew_v1", <uniqueIDForThisGame>, <farmName>)` | Individual farm (64-bit random ID) | Yes | Yes | **Tier 1 (Reliable)** — eligible for `auto_fingerprint` |
| **Risk of Rain 2** (`UserProfiles/<uuid>.xml`) | `("ror2_v1", profile_filename_uuid)` | Individual profile UUID | Yes | Yes | **Tier 1 (Reliable)** — eligible for `auto_fingerprint` |
| **Minecraft: Java** (`saves/<world>/`) | `("minecraft_v1", level.dat RandomSeed, LevelName, player_uuid)` | Specific world + player | Yes | Yes | **Tier 1 only with `level.dat` seed**; player UUID alone is **Tier 2** |
| **Subnautica** (`SavedGames/slot*/gameinfo.json`) | `("subnautica_v1", dateTicks, gameMode)` | Specific save creation ticks | Yes | Yes | **Tier 1 only with `dateTicks`**; `slot*` alone is **Tier 2** |
| **Elden Ring** (`ER0000.sl2`/`.co2`) | `USER_DATA10` SteamID + slot + char name | Container/character slot | Yes | Not guaranteed if name reused | **Tier 2 (Weak)** — NEVER `auto_fingerprint`; use `uncertain`/`user_confirmed` |
| **Vampire Survivors, Cuphead, Celeste, Balatro, Undertale, Slay the Spire, Brotato, Generic Scanner** | Fixed filenames or reusable slot indices | Fixed file / reusable slot | Yes | No | **Tier 2 (Forbidden)** — MUST store `save_fingerprint = NULL` |

---

## 9. Account & Device Lifecycle Workflows

### 9.1 Recommended Normal Action (Default — Zero Data Loss)
Archive/Disconnect sets `status = 'disconnected' | 'archived'`, preserving 100% of foreign keys, historical provenance, and `sessions.origin_scope`.

### 9.2 Verified `achievement_events` Handling
Repository-verified in `001_initial.sql`: `achievement_events` has zero FKs referencing `achievements` or `achievement_unlocks` (reverse FK: `achievement_unlocks.event_id REFERENCES achievement_events(id) ON DELETE SET NULL`). Deleting `achievements` cascades cleanly to `achievement_unlocks`, `achievement_hints`, and `game_run_unlocks` while preserving `achievement_events` untouched as an immutable historical audit log. Readers treat JSON references inside `achievement_events.payload` as historical snapshots (`LEFT JOIN` only; never auto-replayed to re-unlock purged records).

### 9.3 Exact Record-Identity Impact-Report Revalidation (Correction 7)
Confirmation applies to the **EXACT set of affected record identities and report-relevant fields**, NOT merely category counts or `PRAGMA data_version`! For every destructive workflow (**Account Detach**, **Account Purge**, **Device Delete**):
1. **Generate Deterministic Pre-Operation Impact Report (Read-Only):** Collect:
   - Exact per-category counts (including `achievement_unlocks` on Account Purge),
   - Exact pre-flight collision sets (`achievements` and `game_platform_playtime`), AND
   - A canonical **record-identity digest** (`SHA-256` over sorted `(table, pk, report_relevant_fields)` tuples for every affected row across `accounts`/`devices`, `account_games`, `achievements`, `achievement_unlocks`, `achievement_hints`, `game_run_unlocks`, `game_platform_playtime`, `sessions`, and `game_runs`).
2. **Explicit User Confirmation:** Show every directly and indirectly affected category and confirm.
3. **Automatic Verified Safety Backup (Fail-Closed):** Create and verify standalone backup before write lock.
4. **Open `BEGIN IMMEDIATE`:** Acquire SQLite's `RESERVED` write lock.
5. **Revalidate Exact Record Identities Inside `BEGIN IMMEDIATE`:** Recompute the exact sorted record-identity digest, category counts, and collision sets directly inside `BEGIN IMMEDIATE` (do **not** rely on `PRAGMA data_version` alone — a delete-and-reinsert with identical counts would still change the identity digest and be caught!). If the identity digest, any count, or any collision set differs from the confirmed report, immediately execute `ROLLBACK` and raise **`StaleImpactReportError`** requiring fresh confirmation.
6. **Execute Workflow + Pre-Commit `PRAGMA foreign_key_check == []` + `COMMIT`.**
7. **Post-Commit Secret Cleanup / Rollback:** Remove OS Credential Manager secrets **only after `COMMIT` succeeds**. Any error before `COMMIT` rolls back atomically, leaving DB and credentials untouched.

### 9.4 Workflow Execution & Exact 7-Column Save Detachment
- **Workflow 1 (`detach_account`):** Pre-flight collision hard-block (`DetachmentCollisionError`) → inside `BEGIN IMMEDIATE`: `DELETE account_games` → `UPDATE achievements/game_platform_playtime/sessions/game_runs SET account_id = NULL` *(never touching `sessions.origin_scope`!)* → `DELETE accounts` → `PRAGMA foreign_key_check` → `COMMIT` → remove OS secrets.
- **Workflow 2 (`purge_account`):** Impact report explicitly enumerates `accounts`, `account_games`, `achievements`, **`achievement_unlocks`** (cascade), `achievement_hints` (cascade), `game_run_unlocks` (cascade), `game_platform_playtime`, preserved `sessions` (`account_id -> NULL`, `origin_scope='account'` kept), preserved `game_runs` (`account_id -> NULL`), untouched `games` & `achievement_events`, and OS secrets. Inside `BEGIN IMMEDIATE`: `DELETE account_games` → `DELETE game_platform_playtime(account_id=A)` → `DELETE achievements(account_id=A)` → `UPDATE sessions/game_runs SET account_id = NULL` → `DELETE accounts` → `PRAGMA foreign_key_check` → `COMMIT` → remove OS secrets.
- **Workflow 3 (`delete_device`):** Explicit `standalone_mode IN ('detach_standalone', 'purge_standalone')` and `account_playtime_conflict_policy IN ('block', 'promote_higher_monotonic')`. Account-scoped `dev=D` playtime promotes / deletes redundant / blocks on `dev > cloud`; standalone achievements hard-block detach on collision; standalone `platform='save'` rows hard-block detach if `(G, 'save', NULL, NULL)` exists, `D` has `> 1` save rows for `G`, or `lineage_id` is shared with another device. For eligible single-device `save` rows in `detach_standalone`, execute the exact 7-column `NULL` clear (satisfying every Section 2 `CHECK` and preserving monotonic watermarks untouched!):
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
| `achievement_unlocks` | Preserved | Preserved | Cascades (explicitly reported!) | `device_id -> NULL` on surviving unlocks; cascades on purged standalone |
| `achievement_events` | Preserved | Preserved (immutable) | Preserved (immutable; 0 FK errors) | Preserved (immutable) |
| `achievement_hints` / `game_run_unlocks` | Preserved | Preserved | Cascades (purged account only) | Preserved on `detach`; cascades on purged standalone |
| `sessions` | Preserved | `account_id -> NULL` (`origin_scope='account'` kept) | `account_id -> NULL` (`origin_scope='account'` kept) | `device_id -> NULL` (`origin_scope` kept) |
| `game_runs` | Preserved | `account_id -> NULL` | `account_id -> NULL` | `device_id -> NULL` |
| `game_platform_playtime` (account) | Preserved | `account_id -> NULL` (blocked on collision) | Deleted (that account) | `dev=D` promoted / redundant-deleted / conflict-blocked |
| `game_platform_playtime` (standalone `D`) | Preserved | Untouched | Untouched | `detach`: 7-col `NULL` clear (blocked on collision/multi/shared); `purge`: Deleted |
| OS Credential Manager secrets | Optional on Disconnect | Deleted **post-`COMMIT`** | Deleted **post-`COMMIT`** | Untouched |

---

## 10. Migration Integrity, Standalone Backups & Kernel-Managed Lockfile

### 10.1 Backup Destination, Standalone Verification & Kernel Lockfile Semantics (Correction 8)
- **Distinct Deployment Roots (Zero Silent Redirection):**
  - **Development project root:** `<project_root>/backups/pre_v23_migration_<UTC>.db`
  - **Portable USB root (`portable.flag`):** `<portable_root>/backups/pre_v23_migration_<UTC>.db`
  - **Packaged Windows installation:** `<app_data_root>/backups/pre_v23_migration_<UTC>.db` (established writable `%LOCALAPPDATA%\AchievementTracker\`, never a separate read-only executable installation directory).
- **Strict Fail-Closed & 4-Part User Error Contract:** Any directory, write, or verification failure aborts before opening a write transaction on the DB and reports: (1) failure reason, (2) full intended backup path, (3) corrective action, (4) confirmation that the original DB remains untouched at v22.
- **Standalone SQLite Backup Guarantee (Not Repaired by Deleting WAL/SHM):**
  - `sqlite3.Connection.backup()` folds all committed pages (including active WAL frames) into one **self-contained standalone SQLite database file** (`pre_v23_migration_YYYYMMDDTHHMMSSZ.db.tmp`), verified read-only in complete isolation (`size > 0`, `PRAGMA integrity_check == [('ok',)]`, `PRAGMA user_version == 22`, exact core table row counts & playtime sum), then atomically renamed (`_01`, `_02` on same-second collision; never overwriting or auto-deleting prior backups).
  - **Recovery Clarification:** A verified backup never needs WAL/SHM deletion to be valid. During manual restoration onto a *working* path (`tracker.db`), removing the **old working database's** leftover `tracker.db-wal`/`tracker.db-shm` sidecars prevents SQLite from replaying stale post-migration WAL frames on top of the clean standalone backup; never delete WAL/SHM files to attempt to "repair" an incomplete backup.
  - **`.gitignore` (Repository-Verified):** `Achievement-tracker/.gitignore` line 24 excludes `backups/`, lines 25–28 exclude `*.db*`.
- **Kernel-Managed Migration Lockfile Semantics (`<db_dir>/.migration.lock`):**
  - Acquired via an **OS kernel exclusive file-handle lock** (Windows `CreateFileW` with `dwShareMode = 0` / `msvcrt.locking(..., LK_NBLCK, 1)`), **NEVER** via a plain `Path.exists()` sentinel check.
  - **Automatic Release on Crash / Process Termination:** If a migrating process terminates abnormally (crash, `TerminateProcess`, power loss), the Windows kernel automatically closes the file handle and releases the lock immediately — zero deadlocked stale locks!
  - **Stale Lock File on Disk:** A leftover `.migration.lock` path on disk with no active OS handle is immediately re-lockable by the next migration attempt (diagnostic `pid`/`timestamp` text inside is overwritten after acquiring the OS lock). If another live process holds the OS handle lock, abort fail-closed immediately.

### 10.2 Exact Ordered SQLite Migration Sequence (With Complete Rebuilt Schema Audit)
Executes via Python-managed individual `conn.execute(stmt)` calls inside one unbroken `BEGIN IMMEDIATE ... COMMIT` transaction (never `conn.executescript()`) with `PRAGMA foreign_keys = ON` active throughout and never toggled:
1. **Pre-Check (Autocommit):** Assert `conn.in_transaction is False`, `PRAGMA foreign_keys == 1`, `PRAGMA user_version == 22`.
2. **Acquire Kernel Exclusive Lockfile:** Fail-closed if held by another live process.
3. **Pre-Flight Health Assertions:** Assert `PRAGMA integrity_check == [('ok',)]`, `PRAGMA foreign_key_check == []`, and 0 incoming FKs/views/triggers on `game_platform_playtime`.
4. **Standalone Backup & Verify (File-Backed DBs):** Record `data_version_before` and pre-migration snapshot (all core table row counts + `game_platform_playtime` `SUM(playtime_seconds)` & sorted tuples); create standalone backup via `conn.backup()` to `.tmp`, verify read-only in isolation, and atomically rename (fail-closed on any error).
5. **Open Atomic Boundary:** `conn.execute("BEGIN IMMEDIATE")`.
6. **Concurrent Writer Staleness Check Inside Lock:** Re-verify `PRAGMA data_version == data_version_before` AND snapshot counts/sums match the verified backup identically (else `ROLLBACK`, release OS lock, raise `MigrationConcurrencyError`).
7. **Execute `023_accounts_and_devices.sql` Statements Sequentially (`conn.execute(stmt)`):** Create `accounts`, `account_games`, `devices`; `ALTER TABLE` on `achievements`, `achievement_unlocks`, `sessions` (`DEFAULT 'legacy_pre_v23'`, zero `UPDATE`s), `game_runs`; rebuild `game_platform_playtime` with `counter_covered_until = NULL, exact_covered_until = NULL, coverage_mode = 'unknown'`; create all 6 triggers and all v23 indexes.
8. **Pre-Commit Data, Foreign-Key & Complete Rebuilt Schema Audit (Inside Same `BEGIN IMMEDIATE`):**
   - Assert `PRAGMA foreign_key_check == []`.
   - Assert exact row counts across all core tables and exact `game_platform_playtime` `SUM` & sorted tuples; assert all migrated `sessions` have `origin_scope = 'legacy_pre_v23', account_id IS NULL, device_id IS NULL`; assert all migrated `game_platform_playtime` rows have `account_id IS NULL, device_id IS NULL, counter_covered_until IS NULL, exact_covered_until IS NULL, coverage_mode = 'unknown'`, and all 6 save-lineage columns `NULL`.
   - Verify complete rebuilt schema via `PRAGMA table_info`, `PRAGMA foreign_key_list`, `PRAGMA index_list`/`index_info`, and `sqlite_master`: all columns, `CHECK` constraints, FKs, unique/partial indexes (`accounts_platform_external`, `accounts_one_default_per_platform`, `achievements_identity`, `game_platform_playtime_identity`, `game_platform_playtime_one_active_save_per_device`, `game_platform_playtime_save_seq`, `sessions_origin_scope`), and all 6 triggers (`achievements_account_device_insert/update`, `sessions_origin_scope_insert/immutable/update_guard`, `game_platform_playtime_watermarks_monotonic`).
9. **Version Bump & Commit:** `conn.execute("PRAGMA user_version = 23")`; `conn.execute("COMMIT")`.
10. **Post-Commit Verification & Unlock:** Assert `user_version == 23`, `foreign_keys == 1`, `integrity_check == [('ok',)]`, `foreign_key_check == []`; release OS lock handle.
11. **Rollback & Connection Preservation (On Any Error in Steps 5–9):** If `conn.in_transaction`, `ROLLBACK` (reverting all DDL/DML/triggers/indexes/`user_version` atomically to v22); assert `PRAGMA foreign_keys == 1` in `finally`; release OS lock handle; raise `MigrationError`.

### 10.3 Ecosystem Compatibility
Lossless `earned_records[]` in `dedup.py`, Replay Runs & old-save safeguard, Steam offline `.bin` `SteamID64` scoping, `restore_database()` v1–v22 auto-migration and `> 23` refusal, privacy-scrubbed Friend Snapshots, API v1, Playnite, Heroic, TCP Connector, CLI, `Setup.exe`, Portable USB, and zero-handle anti-cheat process monitoring remain fully backward-compatible.

---

## 11. Concrete Regression Test Specifications *(PROPOSED — NOT RUN)*

> Every test below is **PROPOSED — NOT RUN**. Tests marked **[SQLite Direct]** execute raw SQL directly against SQLite to prove database-level `CHECK`, `UNIQUE`, `FK`, and `TRIGGER` enforcement independent of Python validation.

| Test Name | Required Verification & Expected Outcome |
|---|---|
| `test_session_origin_scope` **[SQLite Direct]** | Migrated v22 sessions get `origin_scope='legacy_pre_v23', account_id=NULL, device_id=NULL`. Raw `INSERT` omitting `origin_scope`, or passing `'legacy_pre_v23'`, `('account', account_id=NULL)`, or `('standalone', account_id=1)` → **FAILS (`sessions_origin_scope_insert`)**. Raw `UPDATE` changing `origin_scope` → **FAILS (`sessions_origin_scope_immutable`)**. Raw `UPDATE` setting `account_id`/`device_id` on `'legacy_pre_v23'` or `account_id` on `'standalone'` → **FAILS (`sessions_origin_scope_update_guard`)**. |
| `test_session_detachment_provenance` **[SQLite Direct]** | Account Detach/Purge preserves `origin_scope='account'` (never enters Q1 or Q4). Device Delete preserves `origin_scope='standalone'` (never enters Q1). |
| `test_detached_session_playtime` | Deleting `Laptop (dev=2)` with `5h` standalone on a game having `legacy_steam=100h`, `DolphMain=105h` keeps total at **`110.0h`** (never `105.0h`). Purging an account with `4h` local sessions preserves those `4h` in Global Historical Playtime without entering Standalone PC Archive. |
| `test_migrated_unknown_coverage_sessions_before_and_after_synced_at` **[SQLite Direct]** | Migrated v22 `legacy_steam = 10.0h` (`synced_at = Day1`) gets `counter_covered_until = NULL, exact_covered_until = NULL, coverage_mode = 'unknown'`. With `S_legacy` having `12.0h` before `Day1` AND `3.0h` after `Day1` (`15.0h` total): `synced_at` is NEVER used to exclude sessions → **`15.0h – 25.0h`** (`playtime_uncertain = True`). Raw SQL setting `coverage_mode = 'unknown'` with non-NULL `counter_covered_until` → **FAILS (`CHECK`)**. |
| `test_two_compatible_historical_bases_with_overlap` | `h1 = S_legacy = 10.0h` + `h2 = legacy_save = 12.0h` (potentially overlapping each other) + `U1 = imported_save = 15.0h` (`uncertain`) → Collapse-first pool `H_pool = [12, 22]` → **`15.0h – 37.0h`** (never `25.0h` lower bound!). With two confirmed mutually independent bases `b1 = 20h, b2 = 15h` + `U1 = 22h` → **`37.0h – 57.0h`**. |
| `test_playtime_delta_unknown_coverage` **[SQLite Direct]** | Account at `50h` (`exact_covered_until = T0`, `counter_covered_until = T0`, `exact`) + `2h` pending local `[T1, T2)`. Cumulative sync returns `52h` (off-tracker play, `source_exact_cutoff = None`) → `counter = T2`, `exact = T0` (unchanged), `inferred_delta` → **`52.0h – 54.0h`** (never exact `52.0h`). Repeated `52h` sync is strictly idempotent. |
| `test_backward_exact_cutoff_monotonicity` **[SQLite Direct]** | (a) Unchanged counter (`52h`, `counter = T2`, `exact = T1`) receiving stale `source_exact_cutoff = T0` (`< T1`) → ignored, watermarks stay `(T2, T1)`. (b) Increased counter (`52h -> 55h`, `counter = T2`, `exact = T1`) receiving stale `source_exact_cutoff = T0` (`< T1`) → `playtime = 55h`, watermarks NEVER regress, falls back to monotonic `inferred_delta`. (c) Raw SQL `UPDATE` regressing `counter_covered_until` or `exact_covered_until` (or setting to `NULL`) → **FAILS (`game_platform_playtime_watermarks_monotonic`)**. |
| `test_auto_fresh_classification` | Imported `20m` save with `0s` local sessions on `dev=1` → **`'uncertain'`**, NEVER `'auto_fresh'`. Newly created save during active tracked session bounded by `+120s` with no Tier 1 fingerprint match → **`'auto_fresh'`**. |
| `test_multiple_uncertain_lineage_updates` | `B_compat = 10h, U1 = 15h, U2 = 8h` → `15–33h`; `U1 +3h` → `18–36h`; `U2 +3h` → **`15–36h`** (lower unchanged); `U1 & U2` confirmed same → `15–25h`; confirmed independent → `33h` (or `23–33h` if `10h` overlap stays unknown). |
| `test_session_crossing_supersession_boundary` | Active standalone session `[11:30, 12:30)` (`1.0h`) on `dev=1` crosses save reset at `superseded_at = 12:00` → splits cleanly via half-open windows into `[11:30, 12:00)` (`0.5h` on frozen `seq=1`) and `[12:00, 12:30)` (`0.5h` on active `seq=2`) → total `1.0h`, zero overlap, zero lost milliseconds. |
| `test_superseded_timestamp_ordering` **[SQLite Direct]** | Rapid resets at identical clock `T` assign `seq=1 (T)`, `seq=2 (T + 1ms)`, `seq=3 (NULL)`; `+1ms` adds `0.0s` playtime. Duplicate `(game_id, device_id, lineage_seq)` or duplicate active row → **FAILS (`UNIQUE`)**. |
| `test_concurrent_save_scan_sequence_allocation` | Two concurrent save scans on `(game=1, dev=1)` both detect a new save and enter `BEGIN IMMEDIATE` → serialized by lock; second scan re-reads committed active row (idempotent update if same save, or allocates `seq+1` cleanly on distinct save; bounded retry on `UNIQUE` conflict, zero duplicate sequences). |
| `test_multi_device_shared_lineage_and_partial_reset` | (a) Two devices play overlapping `[14:00, 15:00)` in shared `lin_1` → interval union counts `1.0h` once. (b) Restored save on `dev=1` (`seq=1, lin_1`) resets to new `lin_2` (`seq=2`) while `dev=2` still holds `lin_1` → `dev=1`'s `seq=1` freezes at `t_sup`, `dev=1` new sessions go solely to `lin_2`, and `dev=2` continues `lin_1` cleanly. |
| `test_save_fingerprint_collisions` **[SQLite Direct]** | Tier 2 formats (`SaveData.sav`, `slot_0`, `undertale.ini`, `Elden Ring` reused slot) store `save_fingerprint = NULL` and NEVER set `'auto_fingerprint'`. Raw SQL `auto_fingerprint` with `save_fingerprint = NULL` → **FAILS (`CHECK`)**. |
| `test_destructive_workflow_rollback_and_identity_revalidation` **[SQLite Direct]** | (a) Mid-workflow failure in Account Detach, Account Purge, or Device Delete rolls back atomically with `PRAGMA foreign_key_check == []` and untouched OS credentials. (b) Delete-and-reinsert swap between report and `BEGIN IMMEDIATE` (same counts, different row IDs!) is caught by exact record-identity digest → `ROLLBACK` + `StaleImpactReportError`. (c) Eligible Device Delete save detach clears all 7 columns cleanly and satisfies every `CHECK`. |
| `test_account_purge_event_dependencies` **[SQLite Direct]** | Account Purge cascades `achievement_unlocks` (matching impact report), `achievement_hints`, and `game_run_unlocks`; `achievement_events` survives 100% intact with zero FK error; re-importing the same `idempotency_key` succeeds safely. |
| `test_migration_v22_to_v23_lock_and_recovery` | Full v22 upgrade + Step 8 schema/trigger/index audit; read-only backup dir fail-closed abort; concurrent writer `PRAGMA data_version` abort; kernel lockfile auto-released after simulated abrupt process termination (stale lockfile path on disk does not deadlock next run); mid-migration rollback to v22 (`PRAGMA foreign_keys == 1`); and **disposable-copy standalone backup recovery** (verify standalone backup independently via `db.connect()`, restore over working copy clearing old working `-wal`/`-shm`, reopen and assert `integrity_check`, `foreign_key_check`, `user_version == 22`, all core table contents/counts, relational joins, and subsequent read/write queries). |

---

## 12. Change Log (Rev 6 → Rev 7), Correction Map & Remaining Blockers

### 12.1 Concise Change Log (Rev 6 → Rev 7)
1. **Fixed Migrated Unknown Coverage Semantics:** Changed v22 migration copy to `counter_covered_until = NULL, exact_covered_until = NULL, coverage_mode = 'unknown'`, enforced via strict 3-way SQL `CHECK`, and removed all reliance on `synced_at` in unknown-coverage bounds.
2. **Enforced Monotonic Coverage Watermarks:** Added SQLite trigger `game_platform_playtime_watermarks_monotonic` and monotonic handling in Section 7.2 rejecting/ignoring backward `source_exact_cutoff` on both unchanged and increased counters.
3. **Strengthened Exact-Coverage Source Contract:** Defined explicit evidentiary criteria (server coverage watermark or coincident local save flush) disqualifying `now()`, `synced_at`, inferred timestamps, and cumulative-only APIs from `exact`.
4. **Formalized Compatible-Base Assumptions:** Partitioned every source into strictly one bucket ($\mathcal{C}_{\text{indep}}$, $\mathcal{B}_{\text{indep}}$, $\mathcal{L}_{\text{unc}}$) with the Collapse-First Rule for mutually overlapping historical bases, plus worked example with two overlapping historical bases (`10h + 12h + 15h → 15.0h – 37.0h`).
5. **Standardized Half-Open Intervals `[start, end)`:** Unified closed, active, zero-duration, clipping, and boundary-crossing rules across Sections 5–8 and clarified that `+1ms` supersession is purely an ordering safeguard, not playtime.
6. **Added Concurrent Save-Sequence Allocation Protocol:** Required `lineage_seq` allocation inside `BEGIN IMMEDIATE` with post-lock active-row re-read and bounded retry.
7. **Upgraded Impact-Report Revalidation to Exact Record Identities:** Added canonical SHA-256 record-identity digest check inside `BEGIN IMMEDIATE` (catching same-count delete/reinsert swaps that counts or `PRAGMA data_version` alone cannot prove).
8. **Clarified Standalone Backup Recovery & Kernel Lockfile Semantics:** Clarified standalone `conn.backup()` verification (never repairing incomplete backups by deleting WAL/SHM) and OS kernel handle locking (`CreateFileW`/`msvcrt.locking`) for automatic crash release.
9. **Added All 7 Combined Regression Test Specifications** in Section 11 (**PROPOSED — NOT RUN**).

### 12.2 Correction-to-Section Mapping

| Rev 7 Correction | Updated Sections |
|---|---|
| 1. Migrated unknown coverage (`counter_covered_until = NULL`) | Section 2 (DDL `CHECK` & `INSERT SELECT`), 2.1, 6.1, 6.3 (Ex. 2), 7.2, 7.3, 10.2, 11 |
| 2. Monotonic coverage watermarks | Section 2 (`game_platform_playtime_watermarks_monotonic` trigger), 2.1, 7.2, 10.2, 11 |
| 3. Exact-coverage source contract | Section 7.1, 7.2, 11 |
| 4. Formalized compatible-base assumptions | Section 6.1, 6.2, 6.3 (Ex. 3 & 4), 11 |
| 5. Standardized half-open `[start, end)` intervals & `+1ms` clarification | Section 5.1, 6.1, 7.2, 8.2, 11 |
| 6. Save sequence concurrency inside `BEGIN IMMEDIATE` | Section 8.2, 11 |
| 7. Exact record-identity impact-report revalidation | Section 9.3, 11 |
| 8. Standalone backup recovery & kernel-managed lockfile | Section 10.1, 10.2, 11 |
| 9. Combined regression coverage (all 7 scenarios) | Section 11 |

### 12.3 Remaining Unresolved Technical Blockers
**None.** All technical contradictions, mathematical edge cases, concurrency hazards, and SQL/trigger invariants identified across Rev 1–Rev 6 are resolved cleanly and consistently in Rev 7.
