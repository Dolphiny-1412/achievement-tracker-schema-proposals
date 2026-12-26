# Schema v23 Proposal — Rev 5 (First-Class Accounts, Devices & Multi-History Archive)

> **Document Status:** Final Technical Review Specification — Awaiting Explicit Implementation Authorization  
> **Baseline Schema:** Live SQLite Schema v22 (`022_game_ratings_and_notes.sql`; `PRAGMA user_version = 22`, untouched)  
> **Scope Notice:** This is a strictly design-only documentation deliverable. No application source code, database files, executable migration files, or runtime behavior have been modified. All regression test cases in Section 11 are **proposed specifications (NOT RUN)**.

---

## 1. Product Model & Core Architectural Invariants

Schema v23 introduces first-class **Account** and **Device** identities onto the existing canonical **Game** model without discarding or merging independent play histories.

### 1.1 Independent Identity Dimensions
- **Game Identity (`games`):** One canonical row per underlying game across platforms, accounts, and PCs.
- **Account Identity (`accounts`):** First-class platform/service account (multiple accounts per platform supported). Standalone PC games do **not** get a synthetic account row.
- **Device Identity (`devices`):** First-class physical PC or console context where an unlock, session, or save was recorded.
- **Independence Rule:** Account and Device are independent nullable dimensions (`achievements` and `sessions` do not assume both must be present).
- **Zero-Fabrication Rule:** Migration and runtime logic must **never** invent missing historical `account_id`, `device_id`, or `lineage_id` associations. Where historical ownership or continuity is unknown, that uncertainty is preserved explicitly.

### 1.2 Strict 3-Way Trophy Vault Classification
All SQL queries, Global Vault views, Account Vault views, and Game Detail views MUST apply the exact same mutually exclusive classification:

| Vault Bucket | Authoritative SQL Classification | Examples |
|---|---|---|
| **Account Vaults** | `achievements.account_id IS NOT NULL` | Steam (`DolphMain`, `DolphAlt`), PSN (`elDolph`), Xbox, RetroAchievements, HoYoLAB, GOG, Epic, Valorant |
| **Unassigned Platform Records** | `achievements.account_id IS NULL` AND `achievements.source IN ('platform_import', 'retroachievements')` (excluding purely local emulator sources) | Legacy v22 Steam / PSN / Xbox / RA imports whose owning account has not yet been verified or explicitly linked |
| **Standalone PC Archive** | `achievements.account_id IS NULL` AND `achievements.source IN ('game_connector', 'tracker_manual', 'tracker_auto', 'emulator')` (or standalone local save/watcher records) | Standalone `.exe` games, direct save-file trackers, manual entries, local emulator records without an online account |

Legacy platform imports with `account_id IS NULL` MUST **never** be placed into **Standalone PC Archive**.

### 1.3 Achievement vs. Unlock Device Provenance Split
- **`achievements.device_id`:** Defines ownership scope ONLY for standalone/local records (`account_id IS NULL`), allowing independent per-PC progress histories for standalone `.exe` games.
- **Account-owned achievements (`achievements.account_id IS NOT NULL`):** MUST always have `achievements.device_id IS NULL` (enforced by database triggers). One canonical achievement row exists per `(game_id, source, account_id, key)` regardless of how many PCs the player uses.
- **`achievement_unlocks.device_id`:** Records **where** an unlock was actually observed or earned (nullable when unknown, e.g., cloud-only historical imports or pre-v23 records), without binding the achievement definition exclusively to one PC.

---

## 2. Complete Proposed SQL DDL (`migrations/023_accounts_and_devices.sql`)

> **Important:** The DDL below is a design specification only. No migration file has been created or executed.

```sql
-- ============================================================================
-- 023_accounts_and_devices.sql (DESIGN SPECIFICATION — NOT CREATED OR APPLIED)
-- Executes inside a single BEGIN IMMEDIATE ... COMMIT transaction with
-- PRAGMA foreign_keys = ON already enabled on the connection.
-- MUST NEVER toggle PRAGMA foreign_keys inside the migration SQL.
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

-- 2. First-class Device identities (random per-PC UUID; zero hardware IDs)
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
--    all incoming child FKs from achievement_unlocks, achievement_hints, and
--    game_run_unlocks remain 100% intact)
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

-- 4. Extend sessions & game_runs in-place (existing v22 rows remain NULL/NULL)
ALTER TABLE sessions  ADD COLUMN device_id  INTEGER REFERENCES devices(id)  ON DELETE RESTRICT;
ALTER TABLE sessions  ADD COLUMN account_id INTEGER REFERENCES accounts(id) ON DELETE RESTRICT;
CREATE INDEX sessions_device  ON sessions(device_id)  WHERE device_id IS NOT NULL;
CREATE INDEX sessions_account ON sessions(account_id) WHERE account_id IS NOT NULL;

ALTER TABLE game_runs ADD COLUMN account_id INTEGER REFERENCES accounts(id) ON DELETE RESTRICT;
ALTER TABLE game_runs ADD COLUMN device_id  INTEGER REFERENCES devices(id)  ON DELETE RESTRICT;

-- 5. Rebuild game_platform_playtime (pre-asserted 0 incoming FKs, 0 views, 0 triggers;
--    adds coverage watermark + save-lineage continuity & supersession tracking)
CREATE TABLE game_platform_playtime_v23 (
    id                      INTEGER PRIMARY KEY,
    game_id                 INTEGER NOT NULL REFERENCES games(id)    ON DELETE CASCADE,
    platform                TEXT NOT NULL CHECK (length(trim(platform)) > 0),
    account_id              INTEGER          REFERENCES accounts(id) ON DELETE RESTRICT,
    device_id               INTEGER          REFERENCES devices(id)  ON DELETE RESTRICT,
    playtime_seconds        REAL NOT NULL DEFAULT 0 CHECK (playtime_seconds >= 0),
    synced_at               TEXT NOT NULL CHECK (length(trim(synced_at)) > 0),
    counter_covered_until   TEXT CHECK (counter_covered_until IS NULL OR length(trim(counter_covered_until)) > 0),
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
        )
        OR
        (
            platform = 'save'
            AND account_id IS NULL
            AND (
                -- Migrated v22 legacy save row or unknown-device save row (no lineage metadata)
                (
                    device_id IS NULL
                    AND lineage_id IS NULL
                    AND lineage_confidence IS NULL
                    AND first_observed_seconds IS NULL
                    AND save_fingerprint IS NULL
                    AND superseded_at IS NULL
                )
                OR
                -- v23 device-scoped save row (must have non-empty lineage_id, confidence, first_observed)
                (
                    device_id IS NOT NULL
                    AND lineage_id IS NOT NULL
                    AND lineage_confidence IS NOT NULL
                    AND first_observed_seconds IS NOT NULL
                )
            )
        )
    )
);

-- Lossless v22 -> v23 copy (zero fabricated account_id, device_id, or lineage_id)
INSERT INTO game_platform_playtime_v23 (
    game_id, platform, account_id, device_id,
    playtime_seconds, synced_at, counter_covered_until, coverage_mode
)
SELECT
    game_id, platform, NULL, NULL,
    playtime_seconds, synced_at, synced_at, 'unknown'
FROM game_platform_playtime;

DROP TABLE game_platform_playtime;
ALTER TABLE game_platform_playtime_v23 RENAME TO game_platform_playtime;

-- NULL-safe identity index across all 4 scopes + distinct save lineages per device
CREATE UNIQUE INDEX game_platform_playtime_identity
    ON game_platform_playtime(
        game_id,
        platform,
        ifnull(account_id, 0),
        ifnull(device_id, 0),
        ifnull(lineage_id, '')
    );

-- At most ONE active (non-superseded) save lineage per (game_id, device_id)
CREATE UNIQUE INDEX game_platform_playtime_one_active_save_per_device
    ON game_platform_playtime(game_id, device_id)
    WHERE platform = 'save' AND device_id IS NOT NULL AND superseded_at IS NULL;

CREATE INDEX game_platform_playtime_account ON game_platform_playtime(account_id) WHERE account_id IS NOT NULL;
CREATE INDEX game_platform_playtime_device  ON game_platform_playtime(device_id)  WHERE device_id IS NOT NULL;
CREATE INDEX game_platform_playtime_lineage ON game_platform_playtime(game_id, lineage_id) WHERE lineage_id IS NOT NULL;
```

### 2.1 Valid Save-Specific Field Combinations Matrix

| Row Case | `platform` | `account_id` | `device_id` | `lineage_id` | `lineage_confidence` | `first_observed_seconds` | `save_fingerprint` | `superseded_at` | Allowed? |
|---|---|---|---|---|---|---|---|---|---|
| Non-save platform (`steam`, `psn`, `xbox`, `epic`, `gog`, etc.) | `!= 'save'` | `NULL` / `INT` | `NULL` / `INT` | `NULL` | `NULL` | `NULL` | `NULL` | `NULL` | **Yes** |
| Legacy v22 migrated `save` (or unknown-device kiosk `save`) | `'save'` | `NULL` | `NULL` | `NULL` | `NULL` | `NULL` | `NULL` | `NULL` | **Yes** |
| Restored save on `dev=2` matching `dev=1`'s fingerprint | `'save'` | `NULL` | `2` | `'lin_1'` | `'auto_fingerprint'` | `<= playtime` | non-empty | `NULL` | **Yes** |
| Independent fresh save on `dev=2` | `'save'` | `NULL` | `2` | `'lin_2'` | `'auto_fresh'` | `<= playtime` | `NULL` / non-empty | `NULL` | **Yes** |
| Pre-existing save with no fingerprint (ambiguous) | `'save'` | `NULL` | `2` | `'lin_2'` | `'uncertain'` | `<= playtime` | `NULL` | `NULL` | **Yes** |
| User-confirmed restored or independent save | `'save'` | `NULL` | `2` | `'lin_1'` / `'lin_2'` | `'user_confirmed'` | `<= playtime` | `NULL` / non-empty | `NULL` | **Yes** |
| Reset/replaced save slot on `dev=1` (old frozen, new active) | `'save'` | `NULL` | `1` | `'lin_1'` + `'lin_2'` | valid | valid | valid | old=ISO, new=`NULL` | **Yes** |
| Any row with `lineage_id = ''` or `'   '` | any | any | any | `''` / `'   '` | any | any | any | any | **Rejected (`CHECK`)** |
| `auto_fingerprint` with `save_fingerprint IS NULL` | `'save'` | `NULL` | `1` | `'lin_1'` | `'auto_fingerprint'` | `0` | `NULL` | `NULL` | **Rejected (`CHECK`)** |
| `platform = 'save'` with `account_id IS NOT NULL` | `'save'` | `1` | `1` | `'lin_1'` | `'auto_fresh'` | `0` | `NULL` | `NULL` | **Rejected (`CHECK`)** |
| Two active (`superseded_at IS NULL`) saves on same `(game_id, device_id)` | `'save'` | `NULL` | `1` | `'lin_1'` & `'lin_2'` | valid | valid | valid | both `NULL` | **Rejected (`UNIQUE`)** |

---

## 3. Account Identity Verification, Reconciliation & Credential Namespacing

### 3.1 Bootstrap Rules (Legacy v22 Credentials & Labels)
- Existing v22 credentials or saved provider labels may bootstrap an initial `accounts` row with `identity_state = 'unverified'`, `external_account_id = NULL`, and `is_default = 1`.
- Bootstrapped rows are **never** marked `'verified'` until an authenticated platform API call confirms the account's authoritative external ID.
- Historical v22 `achievements`, `sessions`, `game_runs`, and `game_platform_playtime` rows are **never** automatically backfilled onto bootstrapped accounts during migration; they remain `account_id = NULL` (truthful **Unassigned Platform Records** or **Unattributed Historical Sessions**).

### 3.2 Strict Account-Linking Rules (Zero Heuristic Name Matching)
1. **Authenticated Live Sync (Account `A` using its own credential → authoritative external ID `E`):**
   - If `E` already belongs to a `verified` account `B != A` → **HARD REFUSE (`AccountIdentityConflictError`)**; never rebind credentials or merge histories.
   - If `A` already has a different `external_account_id != E` → **HARD REFUSE (`AccountIdentityConflictError`)**.
   - If `A.identity_state == 'unverified'` (`A.external_account_id IS NULL`) AND no row owns `E` → reconcile **in-place** on `A` (`external_account_id = E`, `identity_state = 'verified'`).
   - If `A.identity_state == 'unverified'` AND a keyless `local_detected` row `L` already owns the **exact same API-verified `external_account_id = E`**:
     - If `A` owns zero DB rows yet → bind `A`'s `credential_namespace` onto `L`, upgrade `L` to `'verified'`, and remove the empty unverified shell `A` (exact 64-bit external ID match proven by API, zero name guessing).
     - If both `A` and `L` already hold DB rows → **do not auto-merge**; prompt explicit user confirmation.
2. **Steam Offline Discovery (`loginusers.vdf` → `SteamID64 = E`, `PersonaName = P`):**
   - **Exact `external_account_id = E` exists in `accounts`:** Use that account directly.
   - **No exact `external_account_id = E` exists:**
     - **NEVER** auto-link to any existing `unverified` Steam account based on `display_name == PersonaName` or `display_name == "Steam"`.
     - Always create a separate keyless `local_detected` row (`external_account_id = E`, `identity_state = 'local_detected'`, `credential_namespace = NULL`, `display_name = P`).
     - If any `unverified` Steam account exists, show a non-blocking **Confirm Account Link** prompt — linking requires either authenticated API verification confirming `E` or explicit user confirmation.

### 3.3 Credential Namespacing
- New multi-account secrets are stored in Windows Credential Manager under opaque scoped keys: `AchievementTracker:acct:<credential_namespace>:<secret_name>`.
- Legacy single-account keys (`AchievementTracker:<provider>:<secret_name>`) remain supported as a read fallback for the platform's default migrated account until rotated, preserving seamless upgrades.
- Secrets are never written to SQLite, JSON exports, logs, Friend Snapshots, or Git.

---

## 4. Privacy-First Per-PC Device Identification

- **No `MachineGuid` or `COMPUTERNAME` identity derivation:** Never hash Windows registry `MachineGuid` or fall back to hostname as a device primary key.
- **Stable Per-PC Opaque UUID:** On startup, read or generate a random UUIDv4 stored locally on the host PC at `%LOCALAPPDATA%\AchievementTracker\local_device_id.json` (`{"device_uid": "<uuid4>", "created_at": "<UTC>"}`).
- **Portable USB Mode:** Because `local_device_id.json` lives on each host PC's `%LOCALAPPDATA%` rather than on the USB drive, plugging the same Portable USB drive into a Desktop and a Laptop automatically produces distinct, stable `device_id` records for each machine while sharing the portable SQLite archive.
- **Unwritable / Restricted Host Fallback:** If `%LOCALAPPDATA%\AchievementTracker\local_device_id.json` cannot be read or written (e.g., locked kiosk/guest account), the tracker runs honestly in **Unknown Device mode (`device_id = NULL`)** with a clear UI indicator rather than guessing or fabricating an identity.
- **OS Reinstall / Lost Local Identifier Recovery:** If a user reinstalls Windows and a new `device_uid` is generated, Settings provides **This Device → Link to Existing PC** (rewriting `local_device_id.json` to the prior `device_uid` and explicitly reconciling any sessions recorded since reinstall) so continuity is restored only under explicit user action.

---

## 5. Legacy Session Handling & Historical Playtime Reconciliation

### 5.1 Policy & Guarantees
1. **Preserve Pre-v23 Sessions Intact:** All rows in `sessions` that predate the v22 → v23 migration MUST remain intact as **unattributed historical records** with `account_id = NULL` and `device_id = NULL`.
2. **No Automatic Attribution to New Saves or Lineages:** Migration and runtime logic MUST **never** automatically associate pre-v23 sessions with newly created saves, accounts, devices, or save lineages, and MUST **never** fabricate historical relationships that cannot be reliably established.
3. **New Sessions Follow v23 Attribution Going Forward:** Every session recorded after v23 migration carries `device_id = <current_host_device_id>` (whenever identifiable) and `account_id = <active_account_id>` (when playing under an identified account, or `NULL` for standalone PC games).
4. **No Silent Mutation During Migration:** `023_accounts_and_devices.sql` adds `device_id` and `account_id` as nullable columns on `sessions` with **zero `UPDATE` statements** touching existing rows.

> **Open Classification Blocker Flagged in Section 12.3:** Under the current approved DDL (which does not yet add an immutable provenance/origin column to `sessions`), `account_id IS NULL AND device_id IS NULL` cannot by itself distinguish pre-v23 legacy sessions from post-v23 sessions whose `device_id` or `account_id` was later cleared by Device Deletion, Account Detachment/Purge, or Unknown-Device Kiosk mode. Section 12.3 documents this exact technical blocker and proposes a minimal 1-column resolution (`sessions.origin_scope`) for explicit approval before implementation.

### 5.2 Representation & Authoritative SQL Queries

```sql
-- A. Query unattributed historical sessions for game G
SELECT id, started_at, ended_at, last_seen_at, end_reason
FROM sessions
WHERE game_id = :game_id
  AND account_id IS NULL
  AND device_id IS NULL
ORDER BY started_at ASC;

-- B. Query post-v23 standalone sessions eligible for device D's save-lineage windows
--    Strictly requires device_id = :device_id (non-NULL), so legacy sessions
--    (device_id IS NULL) can NEVER be claimed by any newly created save or lineage.
SELECT id, started_at, ended_at, last_seen_at, end_reason
FROM sessions
WHERE game_id = :game_id
  AND account_id IS NULL
  AND device_id = :device_id
ORDER BY started_at ASC;

-- C. Query account-attributed sessions for Account A (across all devices)
SELECT id, device_id, started_at, ended_at, last_seen_at, end_reason
FROM sessions
WHERE game_id = :game_id
  AND account_id = :account_id
ORDER BY started_at ASC;
```

### 5.3 Common Interval Primitives (For Canonical Game `G`)
- Every closed session has interval `[started_at, ended_at]`; an active session has `[started_at, max(last_seen_at, started_at)]`.
- $U(S)$ = total seconds of the **merged non-overlapping interval union** of session set $S$.
- $U_{\text{after}}(S, t) = U(\{[\max(s, t), e] : [s, e] \in S,\; e > t\})$ when $t \neq \text{NULL}$, else $U(S)$.
- Disjoint session partitions for game `G`:
  - $S_{\text{legacy\_unknown}}$: sessions with `account_id IS NULL AND device_id IS NULL`.
  - $S_{\text{acct}}(A)$: sessions with `account_id = A`.
  - $S_{\text{standalone\_dev}}(D)$: sessions with `account_id IS NULL AND device_id = D` ($D \neq \text{NULL}$).

### 5.4 Exact Historical & Global Playtime Aggregation Formulas

Define $\mathcal{P}_{\text{pc}} = \{\text{'steam'}, \text{'epic'}, \text{'gog'}\}$ and $\mathcal{P}_{\text{remote}} = \{\text{'psn'}, \text{'xbox'}, \text{'retroachievements'}, \text{'hoyolab'}, \text{'valorant'}, \text{'shadps4'}, \text{'rpcs3'}\}$. Let:
- $L_{\text{pc}}(P)$ = `playtime_seconds` of legacy row `(G, P, NULL, NULL)` for $P \in \mathcal{P}_{\text{pc}}$ (`0` if absent), watermark $t_{\text{pc}}(P) = \text{counter\_covered\_until}$, $L_{\text{pc\_sum}} = \sum_{P \in \mathcal{P}_{\text{pc}}} L_{\text{pc}}(P)$, $t_{\text{pc\_max}} = \max\{t_{\text{pc}}(P) : L_{\text{pc}}(P) > 0\}$.
- $L_{\text{save}}$ = `playtime_seconds` of legacy row `(G, 'save', NULL, NULL)` (`0` if absent), watermark $t_{\text{ls}} = \text{counter\_covered\_until}$.

1. **Pure Standalone Game (No PC Launcher History):**
   $$T_{\text{legacy\_local}} = \max\Big(U(S_{\text{legacy\_unknown}}),\; L_{\text{save}} + U_{\text{after}}(S_{\text{legacy\_unknown}}, t_{\text{ls}})\Big)$$
   - When no legacy `save` row exists ($L_{\text{save}} = 0, t_{\text{ls}} = \text{NULL}$), $T_{\text{legacy\_local}} = U(S_{\text{legacy\_unknown}})$.
   - When $L_{\text{save}} < U(S_{\text{legacy\_unknown}})$, `max(...)` preserves $U(S_{\text{legacy\_unknown}})$ (**zero loss**).
   - When $L_{\text{save}} \ge U(S_{\text{legacy\_unknown}})$, pre-watermark legacy sessions are absorbed by $L_{\text{save}}$ and only sessions strictly after $t_{\text{ls}}$ add (**zero double-counting**).

2. **Game With PC Launcher History (At Least One Row or Session in $\mathcal{P}_{\text{pc}}$):**
   $$T_{\text{legacy\_pc}} = \max\Big(U(S_{\text{legacy\_unknown}}),\; L_{\text{pc\_sum}} + U_{\text{after}}(S_{\text{legacy\_unknown}}, t_{\text{pc\_max}}),\; L_{\text{save}} + U_{\text{after}}(S_{\text{legacy\_unknown}}, t_{\text{ls}})\Big)$$

3. **Combined Global Playtime (Without Loss or Double-Counting):**
   - Let $T_{\text{pc\_launchers+legacy}} = \max\Big(T_{\text{legacy\_pc}},\; \sum_{P \in \mathcal{P}_{\text{pc}}} \max\big(T_{\text{accts}}(P),\; L_{\text{pc}}(P)\big)\Big)$ (reduces to $T_{\text{legacy\_local}}$ when no PC launcher history exists).
   - Let $T_{\text{remote\_global}} = \sum_{P \in \mathcal{P}_{\text{remote}}} \max\big(T_{\text{accts}}(P),\; L_{\text{legacy}}(P)\big)$.
   - **When no uncertain save lineage exists ($\mathcal{L}_{\text{unc}} = \emptyset$):**
     $$T_{\text{PC\_global}} = T_{\text{pc\_launchers+legacy}} + T_{\text{standalone\_post\_v23}}, \qquad T_{\text{global}} = T_{\text{PC\_global}} + T_{\text{remote\_global}}$$
   - **When one or more uncertain save lineages exist ($\mathcal{L}_{\text{unc}} \neq \emptyset$):**
     - Legacy sessions remain **unmodified** and **unattributed**.
     - The uncertain save lineage(s) enter Section 6.3's explicit `[T_lower, T_upper]` bounds, and any subsequently confirmed independent playtime adds equally to both bounds (Section 6.3 & 6.4).

### 5.5 Worked Example — Historical Playtime + New Post-Migration Save (`10h + 3h = 13h`)

**Scenario:** Before the v22 → v23 migration, a user played a standalone game for **10.0 hours** across historical sessions (no legacy platform row). After migrating to v23, the user creates a **new save** on `Main Desktop (device_id = 1)` and plays another **3.0 hours**.

- **Stored database records:**
  - `sessions` (pre-v23, untouched by migration): intervals summing to `36000s` (`10.0h`) with `account_id = NULL, device_id = NULL`.
  - `sessions` (post-v23): intervals summing to `10800s` (`3.0h`) with `account_id = NULL, device_id = 1`.
  - `game_platform_playtime` (post-v23 new save): `(game_id=G, platform='save', account_id=NULL, device_id=1, playtime_seconds=10800, synced_at=T_end, counter_covered_until=T_end, coverage_mode='exact', lineage_id='lin_new1', lineage_confidence='auto_fresh', first_observed_seconds=0, save_fingerprint='sha_new1', superseded_at=NULL)`.
- **Attribution & calculation:**
  - Query A (`account_id IS NULL AND device_id IS NULL`) returns `10.0h` → **Historical / unattributed playtime ($T_{\text{legacy\_local}}$) = `10.0 hours`**.
  - Query B (`account_id IS NULL AND device_id = 1`) returns only the `3.0h` post-v23 sessions (never the pre-v23 `device_id IS NULL` rows) → **New save's attributed playtime ($T_{\text{lineage}}(\text{lin\_new1})$) = `3.0 hours`**.
  - **Total historical playtime ($T_{\text{global}} = 10.0\text{h} + 3.0\text{h}$) = `13.0 hours`** (`playtime_uncertain = False`).

### 5.6 Additional Legacy Reconciliation Subcases (Zero Loss, Zero Double-Count Proof)

| Subcase | Pre-v23 Records | Post-v23 Records | Result & Proof |
|---|---|---|---|
| **Legacy `save` < legacy sessions** | `S_legacy_unknown = 12.0h` ($\le t_{\text{ls}}$); `legacy_save = 8.0h` | `dev=1` fresh save `3.0h` | $T_{\text{legacy\_local}} = \max(12.0, 8.0) = 12.0\text{h}$; $+ 3.0\text{h} = \mathbf{15.0\text{h}}$ (`12h` not lost; `8h` not double-counted) |
| **Legacy `save` > legacy sessions + post-watermark legacy session** | `S_legacy_unknown = 10.0h` ($\le t_{\text{ls}}$) + `2.0h` ($> t_{\text{ls}}$); `legacy_save = 20.0h` | `dev=1` fresh save `3.0h` | $T_{\text{legacy\_local}} = \max(12.0, 20.0 + 2.0) = 22.0\text{h}$; $+ 3.0\text{h} = \mathbf{25.0\text{h}}$ |
| **Legacy Steam < legacy sessions + standalone + Steam catch-up** | `S_legacy_unknown = 15.0h`; `legacy_steam = 10.0h` | `dev=1` standalone `3.0h`; later Steam syncs `15.0h` | Before sync: $\max(15.0, 10.0) + 3.0 = \mathbf{18.0\text{h}}$; after Steam sync `15.0h`: $\max(15.0, 15.0) + 3.0 = \mathbf{18.0\text{h}}$ |
| **Legacy Steam + Legacy PSN + Multi-Account Sync** | `S_legacy_unknown = 12.0h`; `legacy_steam = 100.0h`; `legacy_psn = 60.0h` | `DolphMain = 105h + 2h`; `DolphAlt = 18h`; `elDolph = 62h` | PC: $\max(100, \max(125, 100)) = 125.0\text{h}$; PSN: $\max(62, 60) = 62.0\text{h}$ → **`187.0h`** (never `287h` or `347h`) |

---

## 6. Save-History Lineage Design, Session Attribution & Uncertainty Propagation

### 6.1 Continuity Resolution Rules (When a Save Counter Is First Observed on Device `D`)
1. **Structural Fingerprint Match (`auto_fingerprint`):** Compute a one-way SHA-256 `save_fingerprint` from read-only structural save identifiers where available (e.g., Stardew Valley `<uniqueIDForThisGame>`, Elden Ring character slot metadata, Minecraft world UUID, Risk of Rain 2 profile XML `<name>` + creation timestamp). If another `platform='save'` row for the same `game_id` shares that exact `save_fingerprint`, inherit its `lineage_id` with `lineage_confidence = 'auto_fingerprint'`.
2. **Provably Fresh Start (`auto_fresh`):** If no fingerprint matches AND `first_observed_seconds <= max(U(S_standalone_dev(D)) + 300s, 1800s)`, assign a new `lineage_id = 'lin_<12hex>'` with `lineage_confidence = 'auto_fresh'`.
3. **Ambiguous Pre-Existing Save (`uncertain`):** If no fingerprint matches AND `first_observed_seconds > max(U(S_standalone_dev(D)) + 300s, 1800s)` AND another `platform='save'` row (or non-zero `T_legacy_local` on a pure standalone game) already exists for `game_id`, assign a provisional `lineage_id = 'lin_<12hex>'` with `lineage_confidence = 'uncertain'`. Never fabricate overlap, never mutate legacy sessions, and never silently double-count.
4. **Manual User Confirmation (`user_confirmed`):** User may confirm *"Same save history"* (updates the row's `lineage_id` to the target lineage and sets `lineage_confidence = 'user_confirmed'`, keeping both per-device rows intact) or *"Separate playthrough"* (keeps distinct `lineage_id` and sets `lineage_confidence = 'user_confirmed'`). No extra schema columns are added for the rare legacy-session overlap case (approved for v23).
5. **Save Slot Reset / Replacement on Same Device `D`:**
   - **With a new structural `save_fingerprint`:** Freeze the active row by setting `superseded_at = now` (preserving its historical playtime intact), then insert the new row with a fresh `lineage_id` and `superseded_at = NULL`.
   - **Without a structural fingerprint (`incoming < existing`):** Monotonic guard preserves the existing row untouched and adds post-watermark local sessions cleanly.

### 6.2 Windowed Disjoint Session Attribution (Zero Double-Count Proof)
For canonical game `G` and device $D \neq \text{NULL}$, let $R(G, D) = [r_1, \dots, r_m]$ be all `platform='save'` rows on `(G, D)`, ordered by `superseded_at ASC` with the sole active row (`superseded_at IS NULL`, enforced by `game_platform_playtime_one_active_save_per_device`) last:
- If $R(G, D) = \emptyset$: device $D$ contributes $U(S_{\text{standalone\_dev}}(D))$ directly to confirmed independent standalone playtime.
- If $R(G, D) \neq \emptyset$: assign each row $r_k$ the half-open window $[w_{\text{start}}(r_k), w_{\text{end}}(r_k))$ where $w_{\text{start}}(r_1) = -\infty$, $w_{\text{start}}(r_k) = r_{k-1}.\text{superseded\_at}$ ($k \ge 2$), $w_{\text{end}}(r_k) = r_k.\text{superseded\_at}$ ($k < m$), and $w_{\text{end}}(r_m) = +\infty$ (or $r_m.\text{superseded\_at}$ if frozen).
- Row-attributed sessions: $S_{\text{row}}(r_k) = \{[\max(s, w_{\text{start}}(r_k)), \min(e, w_{\text{end}}(r_k))] : [s, e] \in S_{\text{standalone\_dev}}(D),\; \min(e, w_{\text{end}}(r_k)) > \max(s, w_{\text{start}}(r_k))\}$.
- Lineage-attributed sessions: $S_{\text{lineage}}(L) = \bigcup_{r \in \text{rows}(G, L)} S_{\text{row}}(r)$.
- **Disjointness & Superseded-Save Non-Reconsumption Proof:**
  1. Legacy `device_id IS NULL` sessions are excluded from every $S_{\text{standalone\_dev}}(D)$.
  2. Different devices $D_1 \neq D_2$ have disjoint session sets because `sessions.device_id` is scalar.
  3. Multiple save rows on the same device $D$ have strictly disjoint half-open windows $[w_{\text{start}}(r_i), w_{\text{end}}(r_i))$; a superseded row $r_k$ (`superseded_at = t_sup`) has $w_{\text{end}}(r_k) = t_{\text{sup}}$ and therefore can **never** absorb or reconsume any session interval at or after $t_{\text{sup}}$, nor receive further sync updates.
  4. Therefore $L_1 \neq L_2 \implies S_{\text{lineage}}(L_1) \cap S_{\text{lineage}}(L_2) = \emptyset$: **no session or sub-interval can ever be counted in two lineages**.
  5. Within a single multi-device lineage $L$, $U_{\text{after}}(S_{\text{lineage}}(L), t^*)$ uses interval union so overlapping simultaneous sessions across two PCs in $L$ are counted once.

### 6.3 Exact Lineage Total, Uncertain Bounds & Subsequent Confirmed Playtime Updates
- For lineage $L$, let $r^* \in \text{rows}(G, L)$ maximize `playtime_seconds` (tie-break: latest `counter_covered_until`, latest `synced_at`), and let $E(r) = r.\text{playtime\_seconds} + U_{\text{after}}(S_{\text{row}}(r), r.\text{counter\_covered\_until})$:
  $$T_{\text{lineage}}(L) = \max\Big(\max_{r \in L} E(r),\;\; r^*.\text{playtime\_seconds} + U_{\text{after}}\big(S_{\text{lineage}}(L),\; r^*.\text{counter\_covered\_until}\big)\Big)$$
- Partition standalone/local contributors into:
  1. **Uncertain lineages $\mathcal{L}_{\text{unc}}$:** Save lineages containing an `'uncertain'` row, with $U_{\max} = \max_{U_i \in \mathcal{L}_{\text{unc}}} T_{\text{lineage}}(U_i)$ and $U_{\text{sum}} = \sum_{U_i \in \mathcal{L}_{\text{unc}}} T_{\text{lineage}}(U_i)$.
  2. **Compatible prior bases $\mathcal{B}_{\text{compat}}$:** Existing histories that an uncertain save could plausibly be a copy/continuation of — specifically:
     - $T_{\text{legacy\_local}}$ (on a pure standalone game when $T_{\text{legacy\_local}} > 0$), AND
     - Confirmed save lineages $L \in \mathcal{L}_{\text{conf}}$ that existed prior to the uncertain save's observation and were NOT confirmed independent of it.
     Let $B_{\text{compat\_sum}} = \sum_{b \in \mathcal{B}_{\text{compat}}} b$ and $B_{\text{compat\_max}} = \max(\mathcal{B}_{\text{compat}})$ (`0` if empty).
  3. **Provably independent confirmed playtime $T_{\text{indep\_confirmed}}$:** Confirmed playtime that is provably disjoint from $\mathcal{L}_{\text{unc}}$ — specifically:
     - Confirmed `auto_fresh` save lineages created after the uncertain save (or lineages with `lineage_confidence = 'user_confirmed'` explicitly marked separate),
     - Standalone sessions on devices with no save rows ($T_{\text{nosave\_devs}} = \sum_{D : R(G, D) = \emptyset} U(S_{\text{standalone\_dev}}(D))$), AND
     - Separate platform/account totals ($T_{\text{remote\_global}}$ and account-scoped PC launcher totals when distinct).
- **Exact Bounds Formula:**
  - When $\mathcal{L}_{\text{unc}} = \emptyset$:
    $$T_{\text{lower}} = T_{\text{upper}} = T_{\text{indep\_confirmed}} + B_{\text{compat\_sum}} \qquad (\texttt{playtime\_uncertain} = \texttt{False})$$
  - When $\mathcal{L}_{\text{unc}} \neq \emptyset$:
    $$T_{\text{lower}} = T_{\text{indep\_confirmed}} + \big(B_{\text{compat\_sum}} - B_{\text{compat\_max}}\big) + \max\big(B_{\text{compat\_max}},\; U_{\max}\big)$$
    $$T_{\text{upper}} = T_{\text{indep\_confirmed}} + B_{\text{compat\_sum}} + U_{\text{sum}}$$
    $$(\texttt{playtime\_uncertain} = (T_{\text{upper}} > T_{\text{lower}}))$$
- **How Subsequent Independently Confirmed Playtime Updates Both Bounds:**
  - Any subsequent independently confirmed delta $\Delta > 0$ — whether added via $T_{\text{indep\_confirmed}}$ (a new `auto_fresh` save, a non-save device session, or another account/platform) OR via subsequent tracked progression on the uncertain save itself once $U_{\max} \ge B_{\text{compat\_max}}$ — shifts **both** $T_{\text{lower}}$ and $T_{\text{upper}}$ upward by exactly $+\Delta$, preserving the exact uncertainty width ($T_{\text{upper}} - T_{\text{lower}}$) without fabricating overlap or inflating the gap!

### 6.4 Worked Examples (Uncertain Historical Playtime & Multi-Device Lineages)
- **Approved Uncertain Historical Example (`10h` legacy + `12h` imported save → `12–22h`, then `+3h` confirmed → `15–25h`):**
  1. Initial state: `S_legacy_unknown = 10.0h` (`T_legacy_local = 10.0h` in $\mathcal{B}_{\text{compat}}$), plus imported pre-populated save `U1` on `dev=1` reporting `12.0h` (`first_observed = 12.0h`, `lineage_confidence = 'uncertain'`, `0h` local sessions on `dev=1`).
     - $T_{\text{lower}} = 0 + (10 - 10) + \max(10, 12) = \mathbf{12.0\text{h}}$; $T_{\text{upper}} = 0 + 10 + 12 = \mathbf{22.0\text{h}}$ → **`12.0h – 22.0h` (`playtime_uncertain = True`)**.
  2. Subsequent confirmed independent `+3.0h`:
     - *Subcase A (separate confirmed source — e.g., new `auto_fresh` save `lin_2` on `dev=2` or non-save `dev=2` sessions = `3.0h` in $T_{\text{indep\_confirmed}}$):*
       $T_{\text{lower}} = 3.0 + 12.0 = \mathbf{15.0\text{h}}$; $T_{\text{upper}} = 3.0 + 22.0 = \mathbf{25.0\text{h}}$ → **`15.0h – 25.0h`**.
     - *Subcase B (subsequent tracked `3.0h` session on `dev=1` raising `U1` from `12.0h → 15.0h`):*
       $T_{\text{lower}} = \max(10.0, 15.0) = \mathbf{15.0\text{h}}$; $T_{\text{upper}} = 10.0 + 15.0 = \mathbf{25.0\text{h}}$ → **`15.0h – 25.0h`**.
     - *(Note: Even if a separate confirmed `auto_fresh` save later grows to `15.0h`, keeping it in $T_{\text{indep\_confirmed}}$ gives `15 + 12 = 27.0h` to `15 + 22 = 37.0h` — never absorbing it into $B_{\text{compat\_max}}$.)*
- **Restored Save Back-and-Forth (`dev=1` ↔ `dev=2`):** `dev=1` plays `4.0h` (`Day1 08:00–12:00`, `lin_1, auto_fresh`), copies to `dev=2`, `dev=2` plays `2.0h` (`Day2 18:00–20:00`, `r2=6.0h, auto_fingerprint`), copies back to `dev=1`, `dev=1` plays `1.5h` (`Day3 10:00–11:30`) before save re-read → $r^* = r_2$ (`6.0h`, `covered = Day2 20:00`), $U_{\text{after}} = 1.5\text{h}$ → **`7.5h`**; after `dev=1` re-reads `7.5h`, still **`7.5h`**.
- **Same-Device Save Reset (`dev=1`):** `lin_1 = 40.0h` (`covered=11:00`) + unsynced `0.5h` (`11:15–11:45`), reset at `12:00` (`superseded_at = 12:00`); `lin_2 = 0.5h` (`covered=13:00`) + `1.0h` (`14:00–15:00`) → `lin_1 = 40.5h`, `lin_2 = 1.5h`, Total = **`42.0h`** (never `43.0h`).

### 6.5 Consistent Uncertainty Representation Across All Views & Aggregates

Every API response and UI surface reporting playtime follows one uniform contract:
`{ "playtime_seconds": T_lower, "playtime_lower_bound_seconds": T_lower, "playtime_upper_bound_seconds": T_upper, "playtime_uncertain": bool, "uncertain_game_count": int }`

| Surface / Scope | Playtime Calculation & Uncertainty Representation |
|---|---|
| **Individual Game Page (Unified)** | Uses Section 6.3 bounds `[T_lower, T_upper]`. When `playtime_uncertain = True`, displays explicit range **`12.0h – 22.0h`** with explanation of the unverified overlap; primary scalar (`playtime_seconds`) uses conservative floor `T_lower`. |
| **Account Vaults (Steam / PSN / Xbox / etc.)** | Scoped strictly to `account_id = A` (never includes standalone `platform='save'` rows). Always exact (`T_lower == T_upper, playtime_uncertain = False`). |
| **Standalone PC Archive** | Aggregates across standalone games (`lower = sum(g.lower)`, `upper = sum(g.upper)`). Displays exact scalar when `lower == upper`, or explicit range + count of games with uncertain continuity when `upper > lower`. |
| **Device View (Device `D`)** | Displays exact local session total recorded on `D` (`U(sessions WHERE device_id = D)`), plus per-game save counter on `D`. If a game's save on `D` has `lineage_confidence = 'uncertain'`, displays an explicit cross-history continuity badge without altering `D`'s exact local session metric. |
| **Dashboard Overview, Global Vault & Aggregate Profile Stats** | Sums `T_lower` and `T_upper` independently across all included games (`total_lower = sum(g.lower)`, `total_upper = sum(g.upper)`). Never invents a midpoint or silently adds uncertain upper bounds into the headline scalar; displays conservative total `total_lower` alongside explicit `total_lower – total_upper` range when `total_upper > total_lower`. |

---

## 7. Sync Time vs. Counter Coverage Watermark Design

- **`synced_at`:** Always updated to `now` on every successful sync (UI freshness indicator only; **never** used to clip local sessions).
- **`counter_covered_until`:** Timestamp watermark up to which local sessions have been absorbed by `playtime_seconds`.
- **`coverage_mode`:** `'exact'` (authoritative local source timestamp), `'inferred_delta'` (cumulative platform counter advanced via delta consumption), or `'unknown'` (migrated v22 baseline).

### Chronological Delta-Consumption Algorithm
On sync at `now` returning `incoming_secs` for `(prev_secs, prev_covered_until)`:
1. **Stale / Lower (`incoming_secs < prev_secs`):** Keep `playtime_seconds = prev_secs`, `counter_covered_until = prev_covered_until`; update `synced_at = now` only.
2. **Unchanged (`incoming_secs == prev_secs`):** Keep `playtime_seconds = prev_secs`, `counter_covered_until = prev_covered_until`; update `synced_at = now` only. All local sessions after `prev_covered_until` remain 100% visible (repeated syncs with the same counter are strictly **idempotent**).
3. **Increased (`incoming_secs > prev_secs`, `delta = incoming_secs - prev_secs`):** Fetch merged non-overlapping local session intervals for that scope strictly after `prev_covered_until`, sorted chronologically `[(s1, e1), ...]`, and consume `delta` chronologically:
   - If `delta` covers part of `[si, ei]`: `new_covered_until = si + delta_used`, `coverage_mode = 'inferred_delta'`, stop.
   - If `delta` covers all of `[si, ei]`: subtract `(ei - si)` from `delta`, set `new_covered_until = ei`, continue.
   - If surplus `delta` remains after all pending local sessions (e.g., off-tracker console/Steam Deck play): `new_covered_until = last_session_end` (or `prev_covered_until` if no local sessions existed — never jumping past `now`).
4. **Displayed Total:** `playtime_seconds + U_after(local_sessions, counter_covered_until)`. Because every `1s` removed from `U_after(...)` requires at least `1s` added to `playtime_seconds`, **displayed playtime is strictly non-decreasing across every sync and local sessions can never disappear**.

---

## 8. Detachment & Deletion Lifecycle (Zero Silent Merging)

### 8.1 Recommended Normal Action (Default in UI — Zero Data Loss)
- **Disconnect / Archive Account:** `UPDATE accounts SET status = 'disconnected' | 'archived', archived_at = :now, is_default = 0 WHERE id = :id` (optional removal of OS Credential Manager tokens on Disconnect). All DB records keep their exact `account_id`.
- **Archive Device:** `UPDATE devices SET status = 'archived', archived_at = :now WHERE id = :id`. All DB records keep their exact `device_id`.

### 8.2 Three Explicit Destructive / Detachment Workflows
All destructive workflows execute inside `BEGIN IMMEDIATE ... COMMIT` **after** an automatic SQLite safety backup, and enforce `ON DELETE RESTRICT` at the database level:

1. **Workflow 1 — Account Detachment (`detach_account(conn, account_id)`):**
   - **Pre-flight collision check (read-only):** Verify zero collisions in `achievements` against `(ifnull(game_id,0), source, 0, 0, key)` AND zero collisions in `game_platform_playtime` against `(game_id, platform, 0, ifnull(device_id,0), ifnull(lineage_id,''))`. **If $\ge 1$ collision exists → HARD-BLOCK (`DetachmentCollisionError`)** with exact colliding records; never silently merge or drop any row.
   - **Transaction order (0 collisions):** `DELETE account_games` → `UPDATE achievements SET account_id = NULL` → `UPDATE game_platform_playtime SET account_id = NULL` → `UPDATE sessions SET account_id = NULL` → `UPDATE game_runs SET account_id = NULL` → `DELETE accounts` → `COMMIT`.
   - **Post-commit:** Delete OS Credential Manager secrets under `account.credential_namespace` **only after `COMMIT` succeeds**.

2. **Workflow 2 — Account Permanent Deletion / Purge (`purge_account(conn, account_id)`):**
   - **Pre-flight impact report + double confirmation:** Display exact counts of `achievements` (total + unlocked), `achievement_hints`, `game_run_unlocks`, `game_platform_playtime`, and `account_games` rows to be erased, and confirm `sessions`, `game_runs`, `games`, and `achievement_events` are preserved.
   - **Transaction order:** `DELETE account_games` → `DELETE game_platform_playtime WHERE account_id = A` → `DELETE achievements WHERE account_id = A` (cascades only to that account's own `achievement_unlocks`, `achievement_hints`, and `game_run_unlocks`; `achievement_events` stays immutable) → `UPDATE sessions SET account_id = NULL` → `UPDATE game_runs SET account_id = NULL` → `DELETE accounts` → `COMMIT`.
   - **Post-commit:** Delete OS Credential Manager secrets under `account.credential_namespace`.

3. **Workflow 3 — Device Deletion (`delete_device(conn, device_id, standalone_mode, account_playtime_conflict_policy)`):**
   - Requires explicit `standalone_mode IN ('detach_standalone', 'purge_standalone')` and `account_playtime_conflict_policy IN ('block', 'promote_higher_monotonic')`.
   - **Pre-flight audit (read-only):**
     - **Account-scoped per-device playtime (`account_id IS NOT NULL AND device_id = D`):** Promote to `device_id = NULL` if no `(G, P, A, NULL)` row exists; delete redundant per-PC cache row if `(G, P, A, NULL)` has `playtime >= r_D.playtime`; if `(G, P, A, NULL)` has `playtime < r_D.playtime`, **HARD-BLOCK (`DeviceDeletionConflictError`)** under default `'block'` (or raise `(G, P, A, NULL)` monotonically before deleting `r_D` only under explicit `'promote_higher_monotonic'`).
     - **Standalone achievements (`account_id IS NULL AND device_id = D`):** Under `'detach_standalone'`, **HARD-BLOCK (`DetachmentCollisionError`)** if any `(ifnull(game_id,0), source, 0, 0, key)` collision exists.
     - **Standalone playtime (`account_id IS NULL AND device_id = D`, including `platform='save'`):** Under `'detach_standalone'`, **HARD-BLOCK (`DetachmentCollisionError`)** if `(G, P, NULL, NULL)` already exists, OR device `D` has $> 1$ `save` rows for `G`, OR any `save` row on `D` shares a `lineage_id` with another device $D_2 \neq D$. Otherwise require explicit user confirmation that clearing `device_id` also clears device-bound lineage/fingerprint columns to satisfy the schema `CHECK`.
   - **Transaction order:** `UPDATE achievement_unlocks SET device_id = NULL` (lossless) → `UPDATE sessions SET device_id = NULL` (lossless) → `UPDATE game_runs SET device_id = NULL` (lossless) → resolve account-scoped `dev=D` playtime → detach or purge standalone `achievements` → detach (clearing lineage columns) or purge standalone `game_platform_playtime` → `DELETE devices` → `COMMIT`.

### 8.3 Dependent Record Fate Matrix

| Dependent Table / Artifact | Archive (Recommended) | Workflow 1: Account Detach (0 collisions) | Workflow 2: Account Purge | Workflow 3: Device Delete (`detach` / `purge`) |
|---|---|---|---|---|
| `games` (canonical) | Preserved | Preserved | Preserved | Preserved |
| `account_games` | Preserved | Deleted (link only) | Deleted | Untouched |
| `achievements` (account-owned) | Preserved | `account_id -> NULL` (Unassigned) | Deleted (that account only) | Untouched (`device_id` always `NULL`) |
| `achievements` (standalone on `D`) | Preserved | Untouched | Untouched | `detach`: `device_id -> NULL` (hard-blocked on collision); `purge`: Deleted |
| `achievement_unlocks` | Preserved | Preserved (`unlocked_at`, `origin`, `verification_level`, `device_id` intact) | Cascades only for purged account's achievements | `device_id -> NULL` on surviving unlocks; cascades only for purged standalone rows |
| `achievement_events` | Preserved | Preserved (immutable) | Preserved (immutable) | Preserved (immutable) |
| `achievement_hints` | Preserved | Preserved | Cascades only for purged account's achievements | Preserved on `detach`; cascades only on purged standalone rows |
| `game_run_unlocks` | Preserved | Preserved | Cascades only for purged account's achievements | Preserved on `detach`; cascades only on purged standalone rows |
| `sessions` | Preserved | `account_id -> NULL` (`device_id` & timestamps intact) | `account_id -> NULL` (`device_id` & timestamps intact) | `device_id -> NULL` (`account_id` & timestamps intact) |
| `game_runs` | Preserved | `account_id -> NULL` | `account_id -> NULL` | `device_id -> NULL` |
| `game_platform_playtime` (account-scoped) | Preserved | `account_id -> NULL` (hard-blocked on collision) | Deleted (that account only) | `dev=D` rows promoted / redundant-deleted / conflict-blocked |
| `game_platform_playtime` (standalone on `D`) | Preserved | Untouched | Untouched | `detach`: hard-blocked on collision or shared/multi-lineage save; `purge`: Deleted |
| OS Credential Manager secrets | Optional remove on Disconnect | Deleted **post-`COMMIT`** | Deleted **post-`COMMIT`** | Untouched |

---

## 9. Migration Integrity, Backup Destination & Exact Execution Sequence

### 9.1 Backup Destination Resolution & Strict Fail-Closed Policy

Pre-migration backups for file-backed databases (`path != ":memory:"`) use the dedicated `backups/` directory with strict separation between runtime deployment roots:

```text
AchievementTracker/
├── backups/
│   └── pre_v23_migration_<UTC>.db
├── ...
```

| Deployment Mode | Distinct Root Concept | Designated Backup Directory | Never Used As Backup Target |
|---|---|---|---|
| **Development / Source Checkout** | **Development project root** (e.g., `Achievement-tracker/`) | `<project_root>/backups/pre_v23_migration_<UTC>.db` | Temporary directories (`%TEMP%`), Desktop, or `.gemini` |
| **Portable USB Mode** (`portable.flag` present) | **Portable root directory** (same folder holding portable `data/`) | `<portable_root>/backups/pre_v23_migration_<UTC>.db` | Host OS `%LOCALAPPDATA%` (must stay portable) |
| **Packaged Windows Installation** (`Setup.exe` / installed app) | **Packaged application-data root** (established writable `%LOCALAPPDATA%\AchievementTracker\`) vs. **Executable installation directory** (which may be read-only, e.g., `C:\Program Files\...`) | `<app_data_root>/backups/pre_v23_migration_<UTC>.db` (established writable application-data root) | **Executable installation directory** when distinct from writable app-data root |

- **Strict Fail-Closed Rule (Zero Silent Redirection):**
  - The migrator MUST resolve the single designated backup directory for the active deployment mode and **NEVER** silently redirect backups to `%TEMP%`, the executable install directory, or any other fallback location if the designated directory cannot be created, written to, or verified.
  - If the designated backup directory is missing and cannot be created, is read-only/permission-denied, has insufficient disk space, or if backup creation or verification fails for any reason, the migration MUST **abort immediately before starting any write transaction on the original database**.
- **Required User-Facing Error Contract on Backup Failure:**
  Every backup failure error raised/displayed to the user MUST explicitly state all four elements:
  1. **Failure reason:** Exact OS or SQLite verification error (e.g., `Permission denied`, `Read-only directory`, `Disk full`, `PRAGMA integrity_check failed`).
  2. **Intended backup location:** Full absolute path of the designated `backups/` directory and target filename.
  3. **Corrective action:** Actionable guidance (e.g., verify folder write permissions, free disk space, close processes locking the folder, or run from a writable location).
  4. **Database status:** Explicit confirmation that **the original database was NOT modified and remains at schema v22**.
- **UTC Filename & Non-Destructive Rules:**
  - Format: `pre_v23_migration_YYYYMMDDTHHMMSSZ.db` (ISO-8601 basic UTC, Windows-safe, zero colons).
  - Atomic creation: Write via `sqlite3.Connection.backup()` into `pre_v23_migration_<UTC>.db.tmp` (capturing active WAL frames consistently into one standalone `.db`), verify read-only, then atomically rename to `pre_v23_migration_<UTC>.db`. If a same-second completed backup already exists, append `_01`, `_02`, ... so previous backups are **never** overwritten.
  - Previous backups in `backups/` are **never** automatically deleted or rotated.
- **`.gitignore` Verification:** Verified in `Achievement-tracker/.gitignore`: line 24 excludes `backups/`, and lines 25–28 exclude `*.db`, `*.db-journal`, `*.db-wal`, and `*.db-shm`.
- **Retention & Manual Recovery:** Backups remain in `backups/` indefinitely under user control. To recover manually to v22: stop the app and system tray, move aside the active `tracker.db` and delete any adjacent `tracker.db-wal`/`tracker.db-shm` sidecars, copy `backups/pre_v23_migration_<UTC>.db` into place as `tracker.db`, and launch the v22 build.

### 9.2 Backup-to-Migration Consistency (Concurrent Writers & App Instances)
To guarantee that the verified backup corresponds to the **exact** database state migrated (preventing silent drift from concurrent background monitors or a second app instance):
1. **Exclusive Migration Lockfile:** Acquire a non-blocking exclusive OS file lock (`<db_dir>/.migration.lock`, Windows exclusive share mode) before touching the DB; if another migration is active, abort immediately.
2. **Pre-Backup State & Online Snapshot:** Record `pre_data_version = PRAGMA data_version` on `conn`, snapshot exact core table counts and `SUM(playtime_seconds)` + max IDs/timestamps, and execute `conn.backup(backup_conn)` (SQLite's online backup API restarts automatically if a concurrent writer commits mid-backup, producing a self-consistent snapshot).
3. **Read-Only Backup Verification:** Verify the `.tmp` backup via a separate read-only connection (`file:<path>?mode=ro`, `uri=True`): `size > 0`, `PRAGMA integrity_check == [('ok',)]`, `PRAGMA user_version == 22`, and exact row-count & `SUM(playtime_seconds)` match against the pre-backup snapshot; atomically rename `.tmp` → `.db`.
4. **Lock Acquisition & Staleness Detection (`BEGIN IMMEDIATE`):**
   - Execute `conn.execute("BEGIN IMMEDIATE")`, acquiring SQLite's `RESERVED` write lock and physically blocking all other connections/processes from committing any writes until `COMMIT` or `ROLLBACK`.
   - **Immediately inside `BEGIN IMMEDIATE`**, re-read `PRAGMA data_version` AND re-verify core table row counts, `SUM(playtime_seconds)`, and max IDs/timestamps against the verified backup snapshot.
   - **SQLite Guarantee:** `PRAGMA data_version` strictly increments whenever *any* other connection commits to the database between backup completion and `BEGIN IMMEDIATE`.
   - **Fail-Closed Abort on Concurrent Change:** If `PRAGMA data_version` changed OR any count/sum/watermark differs from the verified backup, immediately execute `ROLLBACK`, release the lockfile, keep the backup file untouched, and abort with `MigrationConcurrencyError` instructing the user to close any other running tracker instance and retry. **Migration never proceeds against a database state that differs from the verified backup.**

### 9.3 Exact Ordered SQLite Migration Sequence & `db.py` / `PRAGMA foreign_keys` Reconciliation

- **Existing `db.py` behavior (verified):** `db.py:connect()` opens SQLite with `isolation_level=None`, `PRAGMA foreign_keys = ON`, `PRAGMA busy_timeout = 30000`, and `PRAGMA journal_mode = WAL`. `db.py:_apply()` currently runs `conn.executescript("BEGIN IMMEDIATE;\n<sql>;\nPRAGMA user_version = <v>;\nCOMMIT;")`.
- **Critical SQLite restrictions:**
  1. `PRAGMA foreign_keys = OFF/ON` is a **silent no-op inside an open transaction**. Therefore `PRAGMA foreign_keys` MUST be confirmed `== 1` **before** `BEGIN IMMEDIATE` and MUST NEVER be toggled inside `023_accounts_and_devices.sql`.
  2. `conn.executescript()` in Python implicitly issues `COMMIT` on any already-open Python transaction before running its script, which would release our `BEGIN IMMEDIATE` write lock and break Step 4's `PRAGMA data_version` guarantee AND prevent running Python `PRAGMA foreign_key_check` assertions before `COMMIT`!
  3. **Required v23 Runner Discipline:** For migrations requiring pre-commit verification (`v22 -> v23`), execute the SQL statements **inside the already-open Python-managed `BEGIN IMMEDIATE` transaction** via individual `conn.execute(stmt)` calls (split cleanly via `sqlite3.complete_statement()` — never `conn.executescript()`), so lock continuity, pre-commit validation, `PRAGMA user_version = 23`, and atomic `ROLLBACK` all occur inside **one unbroken transaction**.

**Exact Ordered Sequence (`v22 -> v23`):**
1. **Connection & Settings Pre-Check (Autocommit, No Active Transaction):**
   - Assert `conn.in_transaction is False`.
   - Assert `PRAGMA foreign_keys == 1` (never toggled during migration).
   - Assert `PRAGMA user_version == 22`.
2. **Acquire Exclusive Migration Lockfile:** Fail-closed if locked by another process.
3. **Pre-Flight Health Assertions (Read-Only):**
   - Assert `PRAGMA integrity_check == [('ok',)]` and `PRAGMA foreign_key_check == []` (refuse migrating an already-corrupted DB).
   - Assert `game_platform_playtime` has **0 incoming FKs** (scanning `PRAGMA foreign_key_list(t)` across all tables), **0 referencing views**, and **0 triggers**.
4. **Backup Creation & Verification (File-Backed DBs Only; Fail-Closed):**
   - Record `data_version_before` and pre-migration snapshot (exact `COUNT(*)` for all 9 preserved tables + `SUM(playtime_seconds)` + sorted `(game_id, platform, playtime_seconds, synced_at)` tuples).
   - Create `backups/pre_v23_migration_<UTC>.db.tmp` via `conn.backup()`, verify read-only (`size > 0`, `integrity_check == ['ok']`, `user_version == 22`, counts & sum match snapshot), and atomically rename to `pre_v23_migration_<UTC>.db`. On any failure: remove `.tmp` only, release lockfile, raise `MigrationError` (zero DB writes).
5. **Open Atomic Migration Boundary (`BEGIN IMMEDIATE`):**
   - `conn.execute("BEGIN IMMEDIATE")` — acquires `RESERVED` write lock blocking all concurrent writers.
6. **Staleness Check Inside Lock:**
   - Re-read `PRAGMA data_version` and verify it equals `data_version_before` AND snapshot counts/sums still match the verified backup identically. On mismatch: `ROLLBACK`, release lockfile, raise `MigrationConcurrencyError`.
7. **Schema Changes & Lossless Data Copy (Inside Same `BEGIN IMMEDIATE`, `foreign_keys = ON`):**
   - Execute each statement of `023_accounts_and_devices.sql` via `conn.execute(stmt)`: create `accounts`, `account_games`, `devices`; `ALTER TABLE` on `achievements`, `achievement_unlocks`, `sessions`, `game_runs`; create ownership triggers and rebuilt `achievements_identity`; create `game_platform_playtime_v23`, copy 100% of rows verbatim, `DROP TABLE game_platform_playtime`, `ALTER TABLE game_platform_playtime_v23 RENAME TO game_platform_playtime`, create all v23 indexes.
8. **Pre-Commit Integrity, Foreign-Key & Value-Preservation Validation (Inside Same `BEGIN IMMEDIATE`):**
   - Assert `PRAGMA foreign_key_check == []`.
   - Assert exact `COUNT(*)` equality (`before == after`) across all 9 preserved tables (`games`, `achievements`, `achievement_unlocks`, `achievement_events`, `achievement_hints`, `sessions`, `game_runs`, `game_run_unlocks`, `game_platform_playtime`).
   - Assert `game_platform_playtime` `SUM(playtime_seconds)` and sorted `(game_id, platform, playtime_seconds, synced_at)` list match Step 4 verbatim, with all migrated rows having `account_id IS NULL`, `device_id IS NULL`, `counter_covered_until = synced_at`, `coverage_mode = 'unknown'`, and all 5 save-lineage columns `NULL`.
   - Assert zero pre-existing rows in `achievements`, `achievement_unlocks`, `sessions`, or `game_runs` have non-NULL `account_id` or `device_id`.
9. **Version Bump & Commit (Inside Same `BEGIN IMMEDIATE`):**
   - `conn.execute("PRAGMA user_version = 23")`.
   - `conn.execute("COMMIT")`.
10. **Post-Commit Verification & Cleanup:**
    - Assert `PRAGMA user_version == 23`, `PRAGMA foreign_keys == 1`, `PRAGMA integrity_check == [('ok',)]`, and `PRAGMA foreign_key_check == []`.
    - Release migration lockfile.
11. **Rollback & Connection-State Restoration (On Any Exception in Steps 5–9):**
    - If `conn.in_transaction`: `conn.execute("ROLLBACK")` (SQLite transactional DDL reverts all created tables, altered columns, dropped/rebuilt tables, triggers, indexes, and `user_version` atomically back to exact v22).
    - Because `PRAGMA foreign_keys = ON` and `isolation_level = None` were never altered, connection settings remain identically preserved (assert `PRAGMA foreign_keys == 1` in `finally`).
    - Release migration lockfile and propagate `MigrationError`.

### 9.4 Existing Table Dependency Audit

| Table / Component | v22 State | v23 Impact |
|---|---|---|
| `games`, `game_aliases`, `game_executables`, `game_external_ids`, `game_collections`, `game_collection_items`, `friend_profiles`, `achievement_events` | Core v22 tables | **Untouched** — zero schema changes; all existing FKs & indexes preserved |
| `achievements` | Referenced by `achievement_unlocks`, `achievement_hints`, `game_run_unlocks` | In-place `ALTER TABLE` (`+account_id`, `+device_id`, `ON DELETE RESTRICT`) + 2 ownership triggers + NULL-safe `achievements_identity` rebuild; zero child FK disruption |
| `achievement_unlocks` | PK `achievement_id`, FK `event_id` (`ON DELETE SET NULL`) | In-place `ALTER TABLE` (`+device_id`, `ON DELETE RESTRICT`) + partial index |
| `sessions` | `sessions_one_active_per_game`, time & reason `CHECK`s | In-place `ALTER TABLE` (`+device_id`, `+account_id`, `ON DELETE RESTRICT`) + partial indexes; existing rows remain `(NULL, NULL)` |
| `game_runs` & `game_run_unlocks` | `game_runs` → `games(id) ON DELETE CASCADE` | In-place `ALTER TABLE` on `game_runs` (`+account_id`, `+device_id`, `ON DELETE RESTRICT`); existing runs stay `(NULL, NULL)` |
| `game_platform_playtime` | `PRIMARY KEY (game_id, platform)`; 0 child FKs, 0 views, 0 triggers | Atomic rebuild under `PRAGMA foreign_keys = ON`; 100% lossless copy |

---

## 10. Compatibility & End-to-End Scenarios

### 10.1 Ecosystem Compatibility Matrix
- **Cross-Platform Deduplication (`dedup.py`):** Remains lossless read-time deduplication. Unified Global Vault cards retain full `earned_records[]` (account, device, timestamp, source, verification level) while individual Account Vaults show strictly that account's own records.
- **Replay Runs (`game_runs`, `game_run_unlocks`):** Existing runs stay `(NULL, NULL)` and remain playable; new runs optionally record `account_id`/`device_id`, preserving the old-save safeguard and permanent All-Time unlock isolation.
- **Steam Offline `.bin` Scoping:** Uses `loginusers.vdf` `SteamID64` to scope `.bin` unlocks to the exact `accounts` row (`local_detected` or `verified`) without cross-contaminating sibling Steam accounts or heuristic-linking to `unverified` accounts.
- **Backups, Restore & Friend Snapshots:** `restore_database()` verifies integrity, writes a pre-restore safety backup, auto-migrates v1–v22 backups to v23, and refuses schemas `> 23`. Friend Snapshot JSON strips all credentials, `device_uid`s, `credential_namespace`s, and local paths while exporting unified public stats.
- **API v1, Playnite, Heroic, TCP Connector, CLI, `Setup.exe`, Portable USB:** All existing endpoints/commands remain backward-compatible (defaulting to the platform's default account or unified view when no `account_id`/`device_id` filter is supplied, and supporting optional explicit scoping). Zero-handle anti-cheat-safe process detection (`OpenProcess` never called) is completely unaffected.

### 10.2 Key End-to-End Scenarios
1. **One game on two Steam accounts (`DolphMain` + `DolphAlt`):** One canonical `games` row, two distinct `achievements` sets (`account_id=1` vs `account_id=2`, both `achievements.device_id=NULL`), separate playtime rows. Global Vault unifies matching achievements with both badges and `earned_records[]`; each Steam Account Vault shows only its own history; Game Page offers `Unified | DolphMain | DolphAlt`.
2. **Same Steam account across two PCs (`Main Desktop` + `Travel Laptop`):** One `achievements` set (`account_id=1, device_id=NULL`); `achievement_unlocks.device_id` records which PC observed each unlock (`1` or `2`); sessions split by `device_id`; cloud playtime reconciled via delta-consumption without double-counting.
3. **Standalone `.exe` game across two PCs:** `account_id=NULL` in **Standalone PC Archive**; independent per-PC `achievements.device_id` histories (`1` vs `2`); save-lineage engine distinguishes restored saves (`auto_fingerprint`) from independent playthroughs (`auto_fresh`) and flags ambiguous copies as `uncertain`.
4. **PSN trophy unified with matching PC achievement:** One canonical `games` row; PSN Vault (`elDolph`) preserves official PS5 grades/DLC groups and console playtime; Steam Vault (`DolphMain`) preserves PC history; Global Vault displays both `PSN ✓` and `Steam ✓` with lossless provenance.
5. **Legacy unattributed records (no identifiable account/device):** Legacy manual/local records appear honestly in **Standalone PC Archive** (`Unknown Device`); legacy pre-v23 `platform_import` records appear in **Unassigned Platform Records** (never Standalone PC Archive); legacy pre-v23 `sessions` remain intact as unattributed historical records (`account_id=NULL, device_id=NULL`).

---

## 11. Concrete Regression Test Specifications *(Proposed — NOT RUN)*

1. **Identity-State & Ownership Constraints (`test_schema_v23_account_device_constraints`):**
   - Reject `identity_state='unverified'` with non-NULL `external_account_id`; reject `'local_detected'`/`'verified'` with `NULL` or `'   '` `external_account_id`; accept valid pairs (`IntegrityError` on invalid).
   - Reject `INSERT`/`UPDATE` on `achievements` where `account_id IS NOT NULL AND device_id IS NOT NULL`; accept `achievements(account_id=1, device_id=NULL)` + `achievement_unlocks(device_id=1)`.
2. **Zero-Heuristic Steam Account Linking (`test_v23_account_linking`):**
   - Unverified Steam account (`display_name='DolphMain'`, `external_account_id=NULL`) + `loginusers.vdf` (`PersonaName='DolphMain'`) MUST NOT auto-link; creates separate keyless `local_detected` row.
   - Authenticated API sync for Account A returning Account B's verified `external_account_id` raises `AccountIdentityConflictError`.
3. **Sync Coverage Watermark & Idempotency (`test_playtime_v23_coverage_watermark`):**
   - Stale counter (`50h -> 48h`), unchanged (`50h -> 50h`), partially caught-up (`50h -> 52h` with two `2h` sessions → advances `counter_covered_until` to end of Session 1 only, displayed stays `54.0h`), and fully caught-up (`52h -> 54h` → displayed stays `54.0h`).
   - Repeated synchronization with identical counters and repeated imports of the same save/platform snapshot produce identical DB rows and identical playtime totals (zero inflation).
4. **Legacy Session Handling & Playtime Reconciliation (`test_playtime_v23_legacy_sessions`):**
   - **T4.1 (`10h + 3h = 13h`):** Pre-v23 `sessions(NULL, NULL) = 10.0h` (no platform row) → migrate → create new `dev=1` save (`auto_fresh`) and record `3.0h` → **Expected:** legacy sessions remain `(NULL, NULL)` (`10.0h`), new save's attributed playtime = `3.0h`, total historical playtime = **`13.0h`**.
   - **T4.2 (`10h` historical + `12h` imported save with unknown overlap → `12–22h`):** Pre-v23 `sessions = 10.0h` + imported pre-populated `12.0h` save on `dev=1` (`0h` local `dev=1` sessions) → **Expected:** legacy sessions untouched, `lineage_confidence = 'uncertain'`, `playtime_uncertain = True`, **`range: 12.0h – 22.0h`**.
   - **T4.3 (Subsequent confirmed independent `+3h` → `15–25h`):** Starting from T4.2 (`12–22h`), add `+3.0h` via (a) a separate `auto_fresh` save on `dev=2` (or non-save `dev=2` session), AND independently test (b) `3.0h` new tracked play on `dev=1`'s save (`12h -> 15h`) → **Expected:** both subcases yield **`15.0h – 25.0h`**; further growing `dev=2`'s independent save to `15.0h` yields **`27.0h – 37.0h`**.
   - **T4.4 (Legacy save `<` / `>` legacy sessions):** `S_legacy_unknown = 12.0h, legacy_save = 8.0h` + `dev=1` `3.0h` → **`15.0h`**; `10.0h` before $t_{\text{ls}}$ + `2.0h` after $t_{\text{ls}}$, `legacy_save = 20.0h` + `dev=1` `3.0h` → **`25.0h`**.
   - **T4.5 (Legacy Steam `<` legacy sessions + standalone + Steam catch-up):** `S_legacy_unknown = 15.0h`, `legacy_steam = 10.0h`, `dev=1` standalone `3.0h` → **`18.0h`** before and after verified Steam sync of `15.0h`.
5. **Save-Lineage Attribution & SQL Constraints (`test_v23_save_lineage`):**
   - Restored save Desktop → Laptop → Desktop (`7.5h` before and after re-read), same-device save reset (`40.5h + 1.5h = 42.0h`, superseded save never reconsumes post-`superseded_at` deltas), simultaneous same-lineage sessions across 2 PCs (`11.0h`, never `12.0h`).
   - SQL `CHECK` rejections: `lineage_id = ''`/`'   '`, `save_fingerprint = ''`, unpaired `lineage_id`/`lineage_confidence`, `auto_fingerprint` with `save_fingerprint IS NULL`, `platform='save'` with `account_id IS NOT NULL`, non-save platform with lineage fields, `first_observed_seconds > playtime_seconds`, and duplicate active (`superseded_at IS NULL`) saves on `(game_id, device_id)`.
6. **Migration Backup, Concurrency Guard, Recovery & Rollback (`test_migration_v22_to_v23`):**
   - **T6.1 (Populated v22 upgrade):** Creates verified `backups/pre_v23_migration_<UTC>.db`, backup passes `integrity_check` & `user_version == 22`, post-migration DB has `user_version == 23`, `foreign_key_check == []`, `integrity_check == ['ok']`, exact 9-table row counts & `SUM(playtime_seconds)` preserved, all pre-v23 rows remain `(NULL, NULL)`.
   - **T6.2 (Backup failure fail-closed abort):** Simulate read-only/unwritable designated `backups/` or failed backup verification → raises `MigrationError` containing failure reason, intended backup path, corrective action, and untouched DB confirmation; zero silent redirect; original DB untouched at `user_version == 22`.
   - **T6.3 (Concurrent write between backup and `BEGIN IMMEDIATE`):** Write a row via a second connection after backup completes and before `BEGIN IMMEDIATE` → `PRAGMA data_version` mismatch detected inside lock → rolls back immediately and raises `MigrationConcurrencyError`; original DB stays at `user_version == 22`.
   - **T6.4 (No overwrite of prior backups):** Running backup creation twice within the same UTC second produces distinct filenames without overwriting the prior backup.
   - **T6.5 (Mid-migration SQL error rollback):** Inject SQL failure after `CREATE TABLE accounts`, `ALTER TABLE achievements`, and `DROP TABLE game_platform_playtime` → raises `MigrationError`, rolls back cleanly to `user_version == 22` with original v22 schema/rows intact and `PRAGMA foreign_keys == 1`.
   - **T6.6 (Disposable-copy backup recovery test):** Create a populated WAL-mode v22 disposable DB copy (`games`, `achievements`, `achievement_unlocks`, `achievement_events`, `achievement_hints`, `sessions`, `game_runs`, `game_run_unlocks`, `game_platform_playtime`), generate and verify `backups/pre_v23_migration_<UTC>.db`, mutate/migrate the disposable working copy, then restore by removing adjacent `-wal`/`-shm` sidecars and copying the backup back over the working `.db`. Reopen via `db.connect()` and assert: (a) `PRAGMA integrity_check == [('ok',)]` and `PRAGMA foreign_key_check == []`, (b) `PRAGMA user_version == 22`, (c) exact row counts and row contents across all 9 core tables match the pre-backup snapshot, (d) relational joins (`achievement_unlocks -> achievements -> games`, `achievement_unlocks -> achievement_events`, `game_run_unlocks -> game_runs & achievements`, `sessions -> games`) match pre-backup results identically, and (e) subsequent read/write operations on the reopened restored DB succeed cleanly.
   - **T6.7 (Pre-existing FK corruption refused):** Corrupt a child FK row on an isolated v22 fixture → pre-flight `PRAGMA foreign_key_check` refuses migration before altering the DB.
7. **Detachment & Deletion (`test_v23_detachment_and_deletion`):**
   - Account Detach (0 collisions → preserved under `account_id = NULL`, credentials deleted post-`COMMIT`; $\ge 1$ collision → `DetachmentCollisionError`, zero silent merge).
   - Account Purge (only target account's owned records deleted; sibling accounts, `sessions`, `game_runs`, and `achievement_events` preserved).
   - Device Delete (`dev=D` higher account playtime blocked by default or explicitly raised monotonically; standalone detach hard-blocked on collision or shared/multi-lineage save).

---

## 12. Change Log (Rev 4 → Rev 5), Consistency Checklist & Genuine Technical Blockers

### 12.1 Concise Change Log (Rev 4 → Rev 5)
1. **Legacy Session Handling:** Preserved pre-v23 `sessions` as unattributed historical records (`account_id = NULL, device_id = NULL`) with zero backfill `UPDATE`s, documented disjoint SQL queries, unified standalone & PC-launcher formulas, and the `10h + 3h = 13h` worked example.
2. **Project-Level & Packaged Backup Destination + Strict Fail-Closed Policy:** Distinguished development project root, portable root, packaged application-data root, and executable installation directory; mandated zero silent redirection, explicit 4-part error contract, backup-to-migration `PRAGMA data_version` concurrency guard, disposable-copy recovery test, and verified `.gitignore` exclusion (`backups/`).
3. **Approved Uncertain Historical Playtime & Propagation:** Formalized honest uncertainty range (`10h + 12h -> 12–22h`, subsequent confirmed independent `+3h -> 15–25h`) using explicit $T_{\text{indep\_confirmed}}$ vs. $\mathcal{B}_{\text{compat}}$ separation and uniform uncertainty representation across Game, Account Vault, Device, Standalone PC Archive, Dashboard, and Aggregate Stats without adding extra schema columns.
4. **Save-Lineage Attribution, SQL Tightening & Exact Migration Sequence:** Added `superseded_at` + partial active-save index, tightened save-lineage `CHECK` constraints, documented Python-managed `BEGIN IMMEDIATE` execution replacing `executescript()` for v23 under `PRAGMA foreign_keys = ON`, and separated Account Detach, Account Purge, and Device Delete into three explicit workflows with a full Fate Matrix.

### 12.2 Consistency Verification Checklist

| # | Requirement Checked | Verification Result |
|---|---|---|
| 1 | Legacy session handling consistent across schema, migration, queries, and playtime formulas | **Verified with 1 open schema blocker (Section 12.3):** Pre-v23 rows stay `(NULL, NULL)` and cannot be claimed by new saves on `dev=D`, **but** post-v23 Device Delete / Account Detach / Account Purge / Kiosk mode can also produce `device_id IS NULL` or `account_id IS NULL` — requires Section 12.3 blocker resolution before implementation. |
| 2 | Newly created saves cannot accidentally claim historical sessions | **Verified:** Query B requires `device_id = :D` (non-NULL); pre-v23 `device_id IS NULL` rows are never included. |
| 3 | Historical playtime is neither lost nor double-counted | **Verified:** Proven across `10h + 3h = 13h`, `10h + 12h = 12–22h`, `+3h -> 15–25h`, missing/smaller/larger legacy rows, and multi-account syncs. |
| 4 | Backup creation & verification occur before migration with concurrency protection | **Verified:** Stage 4 creates & verifies backup; Stage 5–6 acquires `BEGIN IMMEDIATE` and re-checks `PRAGMA data_version` & snapshot before any DDL/DML executes. |
| 5 | Migration aborts fail-closed if backup creation/verification fails (zero silent redirect) | **Verified:** Section 9.1 enforces strict abort with 4-part error message and untouched DB. |
| 6 | Backup files stored in designated `backups/` directory (`AchievementTracker/backups/`) | **Verified:** Explicitly distinguishes dev project root, portable root, packaged app-data root, and executable install directory. |
| 7 | `.gitignore` explicitly excludes `backups/` | **Verified against live file:** `Achievement-tracker/.gitignore` line 24 already lists `backups/` (and lines 25–28 exclude `*.db*`). |
| 8 | All previously approved Rev 4 decisions preserved without weakening | **Verified:** Biconditional `identity_state`, zero-heuristic Steam linking, random local UUIDv4 device ID, 3-way Vault classification, `ON DELETE RESTRICT`, delta-consumption watermark, and full ecosystem compatibility all retained. |

### 12.3 Remaining Genuine Technical Blocker Requiring Explicit Approval Before Implementation

1. **BLOCKER — `device_id IS NULL` Alone Cannot Distinguish Pre-v23 Legacy Sessions From Post-v23 Unattributed/Detached Sessions:**
   - **Exact defect discovered during Final Consistency Review (Issue C):**
     - **Counterexample 1 (Device Deletion drops post-v23 standalone playtime when a legacy launcher row exists):** Suppose a game has `legacy_steam = 100h`, `DolphMain = 105h`, and `5.0h` of post-v23 standalone play on `Laptop (device_id = 2)` → Total = **`110.0h`**. If the user deletes `Laptop` (`UPDATE sessions SET device_id = NULL WHERE device_id = 2`), those `5.0h` become `(account_id = NULL, device_id = NULL)`, fall into `S_legacy_unknown` (`T_legacy_pc = 100 + 5 = 105h`), and are **swallowed by `DolphMain (105h)`** — dropping Total from `110.0h` to `105.0h`!
     - **Counterexample 2 (Account Detach/Purge contaminates a standalone save on the same PC):** A post-v23 Steam session `(device_id = 1, account_id = 1)` after Account Detach or Account Purge becomes `(device_id = 1, account_id = NULL)`, which matches Query B (`account_id IS NULL AND device_id = 1`) and falsely enters `S_standalone_dev(1)` for a standalone save on `dev=1`!
     - **Counterexample 3 (Post-v23 Unknown-Device / Kiosk mode):** A post-v23 standalone session on an unwritable kiosk PC (`account_id = NULL, device_id = NULL`) is indistinguishable from a pre-v23 legacy session.
   - **Why a timestamp cutoff does not fix this:** A migration timestamp cutoff cannot distinguish a post-v23 detached Steam session `(dev=1, acct=NULL)` from a post-v23 standalone session `(dev=1, acct=NULL)` and is fragile under clock skew or older backup restores.
   - **Proposed Minimal Fix (Awaiting Your Approval — NOT Yet Added to Section 2 DDL):**
     Add ONE immutable provenance column to `sessions`:
     ```sql
     ALTER TABLE sessions ADD COLUMN origin_scope TEXT NOT NULL DEFAULT 'legacy_pre_v23'
         CHECK (origin_scope IN ('legacy_pre_v23', 'account', 'standalone'));
     ```
     - Migrated v22 rows automatically receive `origin_scope = 'legacy_pre_v23'` with **zero `UPDATE` statements**.
     - Post-v23 inserts set `origin_scope = 'account'` (when `account_id IS NOT NULL`) or `'standalone'` (when `account_id IS NULL`), and `origin_scope` is **never mutated** by Device Delete, Account Detach, or Account Purge (protected by a `BEFORE UPDATE OF origin_scope` trigger).
     - Query A (true legacy sessions) filters `WHERE origin_scope = 'legacy_pre_v23'`; Query B (standalone device sessions) filters `WHERE origin_scope = 'standalone' AND device_id = :D`; detached standalone sessions (`origin_scope = 'standalone', device_id IS NULL`) remain in `T_standalone_post_v23` (never swallowed by `T_legacy_pc`!); detached account sessions (`origin_scope = 'account', account_id IS NULL`) never contaminate `S_standalone_dev(D)`!
   - **Action needed:** Please confirm whether to add `sessions.origin_scope` to Section 2's DDL before authorizing Schema v23 implementation.
