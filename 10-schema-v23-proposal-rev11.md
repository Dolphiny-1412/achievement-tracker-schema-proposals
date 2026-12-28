# Achievement Tracker — Schema v23 Proposal — Final Rev 11 (First-Class Accounts, Devices & Multi-History Archive)

> **Document Status:** Documentation-Only Final Correction Pass (Final Rev 11, built on authoritative Rev 10 baseline)  
> **Baseline Schema (Repository-Verified Read-Only):** Live SQLite Schema v22 (`001_initial.sql` through `022_game_ratings_and_notes.sql`; `PRAGMA user_version = 22`, untouched)  
> **Strict Verification Separation:**
> - **Repository-Verified Facts:** Inspected read-only from `src/achievement_tracker/migrations/001`–`022`, `db.py`, `timeutil.py`, `events.py`, `unlocks.py`, `playtime.py`, `game_saves.py`, `elden_ring_save.py`, and `.gitignore`.
> - **Design Verification:** All proposed DDL, triggers, formulas, algorithms, serialization contracts, and workflows are verified by static design analysis only.
> - **Executed Tests:** **NONE.** Every test in Section 11 is **PROPOSED — NOT EXECUTED**. No source code, SQL migration, database, configuration, or test file was modified or executed.

---

## 0. Revision History

### 0.1 Rev 10 → Final Rev 11 (Final Correction-Only Pass)
Final Rev 11 preserves the entire Rev 10 architecture, DDL, playtime mathematics, ownership-origin rules, lossless detached save history, 13-reader inventory, `impact_digest_v2` specification, and migration/backup guarantees untouched while resolving three targeted specification defects:
1. **Correction 1 — SQL Statement Splitter Specification (Section 10.2):** Clarified and formally specified `split_sql_statements(sql_text)` to track nested `CASE ... END` expressions independently from trigger-level `BEGIN ... END` blocks (preventing a nested `CASE END` — such as the Gregorian leap-year `CASE` expressions inside `sessions_canonical_timestamps_insert` and `sessions_canonical_timestamps_update` — from ever prematurely closing a trigger block), explicitly covering single-quoted strings (`''`), double-quoted identifiers (`""`), backtick-quoted identifiers (`` `` ``), bracket-quoted identifiers (`[...]`), `--` line comments, `/* ... */` block comments, semicolons inside protected constructs, multiple statements per line, fail-closed rejection of unterminated constructs, 1-statement-per-item output, `sqlite3.complete_statement()` verification, and explicit separation of statement completeness from actual SQL syntax/schema validation.
2. **Correction 2 — Concrete SQL Splitter Regression Test Specification (Section 11):** Added `test_split_sql_statements_rev10_triggers_and_case_nesting` (explicitly labeled **`PROPOSED — NOT EXECUTED`**) exercising the actual Rev 10/11 trigger definitions — especially the Gregorian timestamp triggers containing nested `CASE ... END` expressions — across all 8 required verification points including disposable `:memory:` execution.
3. **Correction 3 — Standardized SQLite 3.49.1 Runtime Test Identifier (Sections 9.2, 11, 12.3):** Standardized the runtime verification test name everywhere to **`test_achievement_events_immutability_sqlite_3491`** (fixing the Section 9.2 cross-reference mismatch) while preserving all 5 runtime assertions and the mandatory fail-closed fallback contract.

### 0.2 Rev 9 → Rev 10 (Preserved Baseline)

Rev 10 preserves the approved Rev 9 architecture, mathematically validated playtime bounds, and ownership-origin model intact while resolving all six correction items from the Rev 9 technical review:

1. **Correction 1 — Full Gregorian Calendar Validation in SQLite Timestamps:** Upgraded every v23 timestamp `CHECK` constraint (`accounts`, `account_games`, `devices`, `game_platform_playtime`) and both `sessions` canonical timestamp triggers (`sessions_canonical_timestamps_insert`, `sessions_canonical_timestamps_update`) with pure deterministic SQL Gregorian calendar validation (year `0001..9999`, month-specific max days `31`/`30`/`28`/`29`, exact leap-year rule `% 400 = 0 OR (% 4 = 0 AND % 100 != 0)`, `HH` `00..23`, `mm` `00..59`, `ss` `00..59`), rejecting impossible dates such as `2026-02-30`, `2026-02-29`, `1900-02-29`, `2026-04-31`, `0000-01-01`, month `00`/`13`, and day `00`/`32` directly in SQLite as well as in `timeutil.py`.
2. **Correction 2 — Explicit Ownership & Provenance Transition Guards:** Defined the complete permitted/forbidden transition matrix across `achievements`, `sessions`, `game_runs`, `game_platform_playtime`, and `achievement_unlocks`. Hardened `achievements_ownership_update_guard` and `sessions_origin_scope_update_guard`, and added `game_runs_ownership_update_guard`, `game_platform_playtime_ownership_update_guard`, and `achievement_unlocks_device_update_guard` so arbitrary `A -> B` account reassignment, `D1 -> D2` device reassignment, and unauthorized `NULL -> X` retroactive attribution are blocked directly in SQLite while preserving legitimate detachment (`X -> NULL`) and immutable `ownership_origin`/`origin_scope`.
3. **Correction 3 — Lossless Multi-Lineage Standalone Device Detachment:** Replaced Rev 9's destructive bulk-NULL `Step 7b` (which collapsed multiple save rows per game/device into colliding `(G, 'save', 0, 0, '', 0)` keys) with Branch C detached historical save rows (`device_id IS NULL, lineage_id IS NOT NULL, superseded_at IS NOT NULL`) + deterministic `seq_offset` re-indexing inside `BEGIN IMMEDIATE` when colliding with previously detached rows. Handles 1 active row, 1 active + N superseded rows, multiple lineages (including cross-device shared lineages), existing legacy/unknown-device save rows, and re-detached colliding `(G, L, seq)` rows with zero data loss and zero unique-index collisions.
4. **Correction 4 — Complete Impact-Digest Dependency Audit (`impact_digest_v2`):** Audited every column across all 10 affected tables against live v22 + v23 schemas. Added `accounts.(created_at, last_synced_at)`, `devices.(created_at, last_seen_at)`, and `achievements.(title, grade, pinned)` into `impact_digest_v2`, specified the exact comparison-row query scope for `game_platform_playtime`, documented every intentionally omitted non-dependency column, and retained `"impact_digest_v2"` (no prior implementation shipped).
5. **Correction 5 — Consistent Parser Inventory (13 Read-Only Save Readers):** Reconciled the repository-verified count consistently across every section: **13 built-in read-only save readers (12 game-specific parsers + 1 Generic Unencrypted Save-Flag Scanner)**.
6. **Correction 6 — Explicit Runtime-Only Verification Contract for `achievement_events_game_id_guard`:** Kept `achievement_events_game_id_guard` explicitly flagged as an unverified runtime assumption (never claiming `ON DELETE SET NULL` trigger ordering is proven by static reasoning) and added the exact SQLite 3.49.1 test suite, expected outcomes, and fail-closed fallback contract.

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
- **Verified `sessions` (`001_initial.sql`, `002_session_heartbeat.sql`):** Columns `id, game_id, started_at, ended_at, end_reason, pid, process_create_time, last_seen_at`; `CHECK (ended_at IS NULL OR ended_at >= started_at)`, `CHECK ((ended_at IS NULL) = (end_reason IS NULL))`, `sessions_one_active_per_game UNIQUE(game_id) WHERE ended_at IS NULL`.
- **Verified `game_runs` & `game_run_unlocks` (`019_playthrough_runs.sql`):** `game_runs(id, game_id, name, active, started_at, ended_at)` and `game_run_unlocks(run_id, achievement_id, unlocked_at)`.
- **Verified `timeutil.py`:** `to_iso(dt)` produces fixed-width 24-char UTC millisecond timestamps (`YYYY-MM-DDTHH:MM:SS.mmmZ`), rejecting naive datetimes; however, `from_iso(text)` currently checks only `text.endswith("Z")` without enforcing fixed-width millisecond formatting.
- **Verified `game_saves.py` & `elden_ring_save.py` (13 Built-In Read-Only Save Readers Total):** Exactly **12 game-specific save parsers** (Elden Ring in `elden_ring_save.py`, plus Stardew Valley, Vampire Survivors, Cuphead, Celeste, Minecraft Java, Balatro, Undertale, Subnautica, Risk of Rain 2, Slay the Spire, and Brotato in `game_saves.py`) **+ 1 Generic Unencrypted Save-Flag Scanner** (`parse_generic_unencrypted_save_files` / `sync_generic_unencrypted_game_saves` in `game_saves.py`). All **13** currently read save progress/playtime counters and OS `st_mtime`; **none** currently extract an authoritative immutable real-world creation-genesis timestamp proving zero-origin save creation.
- **Verified `db.py`:** `connect()` sets `isolation_level=None`, `PRAGMA foreign_keys = ON`, `PRAGMA busy_timeout = 30000`, `PRAGMA journal_mode = WAL`; `_apply()` currently runs migrations via `conn.executescript()`.
- **Verified `.gitignore`:** Line 24 excludes `backups/`; lines 25–28 exclude `*.db`, `*.db-journal`, `*.db-wal`, `*.db-shm`.

### 1.2 Preserved Architectural Invariants & Ownership-Origin Trophy Vault Classification
1. **Canonical Game Identity (`games`):** One canonical game row across platforms, accounts, and devices.
2. **Independent Account & Device Dimensions:** Account (`accounts`) and Device (`devices`) are independent nullable dimensions; standalone `.exe` games never receive a synthetic launcher account.
3. **Zero Fabrication:** Never invent missing historical `account_id`, `device_id`, `lineage_id`, `ownership_origin`, coverage watermarks, or overlap relationships.
4. **Durable Achievement Ownership Origin (`achievements.ownership_origin`):**
   - Every achievement carries an immutable `ownership_origin IN ('account', 'standalone', 'legacy_unknown')`.
   - **New post-v23 records:** Account-owned inserts MUST set `ownership_origin = 'account'` (with `account_id IS NOT NULL, device_id IS NULL`); standalone inserts MUST set `ownership_origin = 'standalone'` (with `account_id IS NULL`). Inserting `'legacy_unknown'` post-v23 is forbidden by trigger.
   - **Migration backfill of v22 records (Zero Fabrication for Ambiguous Rows):**
     - `source = 'platform_import'` OR `(source = 'emulator' AND lower(coalesce(platform, '')) = 'retroachievements')` → backfilled to `ownership_origin = 'account'`.
     - `source = 'emulator' AND lower(coalesce(platform, '')) IN ('shadps4', 'rpcs3')` → backfilled to `ownership_origin = 'standalone'`.
     - All remaining v22 rows (`game_connector`, `tracker_manual`, `tracker_auto`, `community`, `unknown`, and unspecified `emulator`) → remain honestly **`ownership_origin = 'legacy_unknown'`**.
   - **Account Detachment (`account_id: A -> NULL`):** Preserves `ownership_origin = 'account'` permanently — detaching an account **never** reclassifies `game_connector`, `tracker_auto`, or any other account-originated achievement into **Standalone PC Archive**.
5. **Strict Provenance-Driven Trophy Vault Classification:**

| Vault Bucket | Authoritative SQL Classification (Mutually Exclusive & Exhaustive) | Examples |
|---|---|---|
| **Account Vaults** | `achievements.account_id IS NOT NULL` *(always `ownership_origin = 'account'`)* | Active/archived Steam, PSN, Xbox, RetroAchievements, HoYoLAB, GOG, Epic, Valorant accounts |
| **Unassigned Platform / Detached Account Records** | `achievements.account_id IS NULL AND achievements.ownership_origin = 'account'` | (a) Legacy v22 `platform_import`/RA records before account linking, AND (b) **any** achievement detached from an account regardless of `source` |
| **Standalone PC Archive** | `achievements.account_id IS NULL AND achievements.ownership_origin = 'standalone'` | Confirmed post-v23 standalone `.exe`, local save-tracker, manual, and local shadPS4/RPCS3 records |
| **Legacy Unverified Origin (Shown Separately / Explicitly Badged Inside Archive)** | `achievements.account_id IS NULL AND achievements.ownership_origin = 'legacy_unknown'` | Ambiguous pre-v23 `game_connector`, `tracker_manual`, `tracker_auto`, `community`, `unknown` rows — displayed with an explicit *Legacy / Unverified Origin* badge |

6. **Achievement vs. Unlock Device Provenance Split:**
   - `ownership_origin = 'account'` **always** implies `achievements.device_id IS NULL` (even after account detachment).
   - `achievements.device_id` scopes per-PC progress histories only when `ownership_origin = 'standalone'` and `account_id IS NULL`.
   - `achievement_unlocks.device_id` records where an unlock was observed/earned (nullable when unknown; only `D -> NULL` detachment allowed after insert).

---

## 2. Complete Proposed SQL DDL (`migrations/023_accounts_and_devices.sql`)

> **Design specification only — NOT created or executed.** Parsed with a token-aware SQLite splitter, dry-run validated on a disposable `:memory:` v22 DB (Section 10.2), and executed sequentially via `conn.execute(stmt)` inside one Python-managed `BEGIN IMMEDIATE ... COMMIT` transaction under `PRAGMA foreign_keys = ON`.

### 2.1 Canonical Full-Gregorian UTC Millisecond Timestamp Contract (Correction 1)
Every new/rebuilt v23 timestamp column (`accounts.(created_at, last_synced_at, archived_at)`, `account_games.(first_seen_at, last_synced_at)`, `devices.(created_at, last_seen_at, archived_at)`, `game_platform_playtime.(synced_at, counter_covered_until, exact_covered_until, superseded_at)`) AND both `sessions` triggers (`started_at, ended_at, last_seen_at`) enforce the **exact same deterministic SQL Gregorian calendar predicate** for fixed-width 24-char UTC milliseconds `YYYY-MM-DDTHH:MM:SS.mmmZ`:

```sql
-- Canonical SQLite predicate IS_CANONICAL_UTC_MS(col) (inlined identically into every CHECK and trigger below):
length(col) = 24
AND col GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
AND substr(col, 1, 4) BETWEEN '0001' AND '9999'
AND substr(col, 6, 2) BETWEEN '01' AND '12'
AND substr(col, 12, 2) BETWEEN '00' AND '23'
AND substr(col, 15, 2) BETWEEN '00' AND '59'
AND substr(col, 18, 2) BETWEEN '00' AND '59'
AND (
    (substr(col, 6, 2) IN ('01','03','05','07','08','10','12') AND substr(col, 9, 2) BETWEEN '01' AND '31')
    OR (substr(col, 6, 2) IN ('04','06','09','11') AND substr(col, 9, 2) BETWEEN '01' AND '30')
    OR (
        substr(col, 6, 2) = '02'
        AND substr(col, 9, 2) BETWEEN '01' AND (
            CASE
                WHEN (CAST(substr(col, 1, 4) AS INTEGER) % 400 = 0)
                  OR (CAST(substr(col, 1, 4) AS INTEGER) % 4 = 0 AND CAST(substr(col, 1, 4) AS INTEGER) % 100 != 0)
                THEN '29'
                ELSE '28'
            END
        )
    )
)
```

- **Database Guarantee:** Pure deterministic SQL (no non-deterministic functions in `CHECK`) rejects impossible calendar dates (`2026-02-30`, `2026-02-29`, `1900-02-29`, `2100-02-29`, `2026-04-31`, `0000-01-01`), out-of-range months (`00`, `13`), days (`00`, `32`), hours (`24`+), minutes/seconds (`60`+), year `0000` / `>= 10000`, non-UTC offsets, missing milliseconds, and >3 fractional digits while accepting valid leap days (`2024-02-29`, `2000-02-29`) and year boundaries (`0001-01-01T00:00:00.000Z`, `9999-12-31T23:59:59.999Z`).
- **Application Guarantee (`timeutil.py`):** `parse_canonical_utc_ms()` continues enforcing the identical full Gregorian contract on every inbound/outbound timestamp, including existing non-rebuilt v22 timestamp columns (`achievements.created_at`, `achievement_unlocks.(unlocked_at, recorded_at)`, `achievement_events.(occurred_at, received_at)`, `game_runs.(started_at, ended_at)`, `game_run_unlocks.unlocked_at`).

### 2.2 Complete Permitted & Forbidden Ownership Transition Matrix (Correction 2)

| Table | Column | `X -> X` / `NULL -> NULL` | `X -> NULL` (Detach) | `A -> B` / `D1 -> D2` (Reassign) | `NULL -> X` (Retroactive Attribute) | Enforcing Database Trigger |
|---|---|---|---|---|---|---|
| `achievements` | `ownership_origin` | Permitted | N/A (`NOT NULL`) | **FORBIDDEN** | N/A | `achievements_ownership_origin_immutable` |
| `achievements` | `account_id` | Permitted | **Permitted** (`origin='account'`) | **FORBIDDEN** | **Permitted ONLY** when `origin='account' AND NEW.device_id IS NULL` (explicit link of unassigned account-originated row); **FORBIDDEN** on `'standalone'`/`'legacy_unknown'` | `achievements_ownership_update_guard` |
| `achievements` | `device_id` | Permitted | **Permitted** (`origin!='account'`) | **FORBIDDEN** | **Permitted ONLY** when `origin='standalone' AND NEW.account_id IS NULL`; **FORBIDDEN** on `'account'` and `'legacy_unknown'` | `achievements_ownership_update_guard` |
| `achievement_unlocks` | `device_id` | Permitted | **Permitted** (Device Delete) | **FORBIDDEN** | **FORBIDDEN** | `achievement_unlocks_device_update_guard` |
| `sessions` | `origin_scope` | Permitted | N/A (`NOT NULL`) | **FORBIDDEN** | N/A | `sessions_origin_scope_immutable` |
| `sessions` | `account_id` | Permitted | **Permitted** (`origin='account'`) | **FORBIDDEN** | **FORBIDDEN** | `sessions_origin_scope_update_guard` |
| `sessions` | `device_id` | Permitted | **Permitted** (`origin!='legacy_pre_v23'`) | **FORBIDDEN** | **FORBIDDEN** | `sessions_origin_scope_update_guard` |
| `game_runs` | `account_id` | Permitted | **Permitted** (Account Detach/Purge) | **FORBIDDEN** | **FORBIDDEN** | `game_runs_ownership_update_guard` |
| `game_runs` | `device_id` | Permitted | **Permitted** (Device Delete) | **FORBIDDEN** | **FORBIDDEN** | `game_runs_ownership_update_guard` |
| `game_platform_playtime` | `account_id` | Permitted | **Permitted** (Account Detach) | **FORBIDDEN** | **FORBIDDEN** | `game_platform_playtime_ownership_update_guard` |
| `game_platform_playtime` | `device_id` | Permitted | **Permitted** (Device Delete / Cloud Promote) | **FORBIDDEN** | **FORBIDDEN** | `game_platform_playtime_ownership_update_guard` |

### 2.3 Full SQL DDL (`023_accounts_and_devices.sql` — 14 Triggers Total)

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
                              AND substr(created_at, 1, 4) BETWEEN '0001' AND '9999'
                              AND substr(created_at, 6, 2) BETWEEN '01' AND '12'
                              AND substr(created_at, 12, 2) BETWEEN '00' AND '23'
                              AND substr(created_at, 15, 2) BETWEEN '00' AND '59'
                              AND substr(created_at, 18, 2) BETWEEN '00' AND '59'
                              AND (
                                  (substr(created_at, 6, 2) IN ('01','03','05','07','08','10','12') AND substr(created_at, 9, 2) BETWEEN '01' AND '31')
                                  OR (substr(created_at, 6, 2) IN ('04','06','09','11') AND substr(created_at, 9, 2) BETWEEN '01' AND '30')
                                  OR (substr(created_at, 6, 2) = '02' AND substr(created_at, 9, 2) BETWEEN '01' AND (
                                      CASE WHEN (CAST(substr(created_at, 1, 4) AS INTEGER) % 400 = 0)
                                             OR (CAST(substr(created_at, 1, 4) AS INTEGER) % 4 = 0 AND CAST(substr(created_at, 1, 4) AS INTEGER) % 100 != 0)
                                           THEN '29' ELSE '28' END
                                  ))
                              )
                          ),
    last_synced_at        TEXT CHECK (
                              last_synced_at IS NULL OR (
                                  length(last_synced_at) = 24
                                  AND last_synced_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
                                  AND substr(last_synced_at, 1, 4) BETWEEN '0001' AND '9999'
                                  AND substr(last_synced_at, 6, 2) BETWEEN '01' AND '12'
                                  AND substr(last_synced_at, 12, 2) BETWEEN '00' AND '23'
                                  AND substr(last_synced_at, 15, 2) BETWEEN '00' AND '59'
                                  AND substr(last_synced_at, 18, 2) BETWEEN '00' AND '59'
                                  AND (
                                      (substr(last_synced_at, 6, 2) IN ('01','03','05','07','08','10','12') AND substr(last_synced_at, 9, 2) BETWEEN '01' AND '31')
                                      OR (substr(last_synced_at, 6, 2) IN ('04','06','09','11') AND substr(last_synced_at, 9, 2) BETWEEN '01' AND '30')
                                      OR (substr(last_synced_at, 6, 2) = '02' AND substr(last_synced_at, 9, 2) BETWEEN '01' AND (
                                          CASE WHEN (CAST(substr(last_synced_at, 1, 4) AS INTEGER) % 400 = 0)
                                                 OR (CAST(substr(last_synced_at, 1, 4) AS INTEGER) % 4 = 0 AND CAST(substr(last_synced_at, 1, 4) AS INTEGER) % 100 != 0)
                                               THEN '29' ELSE '28' END
                                      ))
                                  )
                              )
                          ),
    archived_at           TEXT CHECK (
                              archived_at IS NULL OR (
                                  length(archived_at) = 24
                                  AND archived_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
                                  AND substr(archived_at, 1, 4) BETWEEN '0001' AND '9999'
                                  AND substr(archived_at, 6, 2) BETWEEN '01' AND '12'
                                  AND substr(archived_at, 12, 2) BETWEEN '00' AND '23'
                                  AND substr(archived_at, 15, 2) BETWEEN '00' AND '59'
                                  AND substr(archived_at, 18, 2) BETWEEN '00' AND '59'
                                  AND (
                                      (substr(archived_at, 6, 2) IN ('01','03','05','07','08','10','12') AND substr(archived_at, 9, 2) BETWEEN '01' AND '31')
                                      OR (substr(archived_at, 6, 2) IN ('04','06','09','11') AND substr(archived_at, 9, 2) BETWEEN '01' AND '30')
                                      OR (substr(archived_at, 6, 2) = '02' AND substr(archived_at, 9, 2) BETWEEN '01' AND (
                                          CASE WHEN (CAST(substr(archived_at, 1, 4) AS INTEGER) % 400 = 0)
                                                 OR (CAST(substr(archived_at, 1, 4) AS INTEGER) % 4 = 0 AND CAST(substr(archived_at, 1, 4) AS INTEGER) % 100 != 0)
                                               THEN '29' ELSE '28' END
                                      ))
                                  )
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
                       AND substr(first_seen_at, 1, 4) BETWEEN '0001' AND '9999'
                       AND substr(first_seen_at, 6, 2) BETWEEN '01' AND '12'
                       AND substr(first_seen_at, 12, 2) BETWEEN '00' AND '23'
                       AND substr(first_seen_at, 15, 2) BETWEEN '00' AND '59'
                       AND substr(first_seen_at, 18, 2) BETWEEN '00' AND '59'
                       AND (
                           (substr(first_seen_at, 6, 2) IN ('01','03','05','07','08','10','12') AND substr(first_seen_at, 9, 2) BETWEEN '01' AND '31')
                           OR (substr(first_seen_at, 6, 2) IN ('04','06','09','11') AND substr(first_seen_at, 9, 2) BETWEEN '01' AND '30')
                           OR (substr(first_seen_at, 6, 2) = '02' AND substr(first_seen_at, 9, 2) BETWEEN '01' AND (
                               CASE WHEN (CAST(substr(first_seen_at, 1, 4) AS INTEGER) % 400 = 0)
                                      OR (CAST(substr(first_seen_at, 1, 4) AS INTEGER) % 4 = 0 AND CAST(substr(first_seen_at, 1, 4) AS INTEGER) % 100 != 0)
                                    THEN '29' ELSE '28' END
                           ))
                       )
                   ),
    last_synced_at TEXT NOT NULL CHECK (
                       length(last_synced_at) = 24
                       AND last_synced_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
                       AND substr(last_synced_at, 1, 4) BETWEEN '0001' AND '9999'
                       AND substr(last_synced_at, 6, 2) BETWEEN '01' AND '12'
                       AND substr(last_synced_at, 12, 2) BETWEEN '00' AND '23'
                       AND substr(last_synced_at, 15, 2) BETWEEN '00' AND '59'
                       AND substr(last_synced_at, 18, 2) BETWEEN '00' AND '59'
                       AND (
                           (substr(last_synced_at, 6, 2) IN ('01','03','05','07','08','10','12') AND substr(last_synced_at, 9, 2) BETWEEN '01' AND '31')
                           OR (substr(last_synced_at, 6, 2) IN ('04','06','09','11') AND substr(last_synced_at, 9, 2) BETWEEN '01' AND '30')
                           OR (substr(last_synced_at, 6, 2) = '02' AND substr(last_synced_at, 9, 2) BETWEEN '01' AND (
                               CASE WHEN (CAST(substr(last_synced_at, 1, 4) AS INTEGER) % 400 = 0)
                                      OR (CAST(substr(last_synced_at, 1, 4) AS INTEGER) % 4 = 0 AND CAST(substr(last_synced_at, 1, 4) AS INTEGER) % 100 != 0)
                                    THEN '29' ELSE '28' END
                           ))
                       )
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
                     AND substr(created_at, 1, 4) BETWEEN '0001' AND '9999'
                     AND substr(created_at, 6, 2) BETWEEN '01' AND '12'
                     AND substr(created_at, 12, 2) BETWEEN '00' AND '23'
                     AND substr(created_at, 15, 2) BETWEEN '00' AND '59'
                     AND substr(created_at, 18, 2) BETWEEN '00' AND '59'
                     AND (
                         (substr(created_at, 6, 2) IN ('01','03','05','07','08','10','12') AND substr(created_at, 9, 2) BETWEEN '01' AND '31')
                         OR (substr(created_at, 6, 2) IN ('04','06','09','11') AND substr(created_at, 9, 2) BETWEEN '01' AND '30')
                         OR (substr(created_at, 6, 2) = '02' AND substr(created_at, 9, 2) BETWEEN '01' AND (
                             CASE WHEN (CAST(substr(created_at, 1, 4) AS INTEGER) % 400 = 0)
                                    OR (CAST(substr(created_at, 1, 4) AS INTEGER) % 4 = 0 AND CAST(substr(created_at, 1, 4) AS INTEGER) % 100 != 0)
                                  THEN '29' ELSE '28' END
                         ))
                     )
                 ),
    last_seen_at TEXT CHECK (
                     last_seen_at IS NULL OR (
                         length(last_seen_at) = 24
                         AND last_seen_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
                         AND substr(last_seen_at, 1, 4) BETWEEN '0001' AND '9999'
                         AND substr(last_seen_at, 6, 2) BETWEEN '01' AND '12'
                         AND substr(last_seen_at, 12, 2) BETWEEN '00' AND '23'
                         AND substr(last_seen_at, 15, 2) BETWEEN '00' AND '59'
                         AND substr(last_seen_at, 18, 2) BETWEEN '00' AND '59'
                         AND (
                             (substr(last_seen_at, 6, 2) IN ('01','03','05','07','08','10','12') AND substr(last_seen_at, 9, 2) BETWEEN '01' AND '31')
                             OR (substr(last_seen_at, 6, 2) IN ('04','06','09','11') AND substr(last_seen_at, 9, 2) BETWEEN '01' AND '30')
                             OR (substr(last_seen_at, 6, 2) = '02' AND substr(last_seen_at, 9, 2) BETWEEN '01' AND (
                                 CASE WHEN (CAST(substr(last_seen_at, 1, 4) AS INTEGER) % 400 = 0)
                                        OR (CAST(substr(last_seen_at, 1, 4) AS INTEGER) % 4 = 0 AND CAST(substr(last_seen_at, 1, 4) AS INTEGER) % 100 != 0)
                                      THEN '29' ELSE '28' END
                             ))
                         )
                     )
                 ),
    archived_at  TEXT CHECK (
                     archived_at IS NULL OR (
                         length(archived_at) = 24
                         AND archived_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
                         AND substr(archived_at, 1, 4) BETWEEN '0001' AND '9999'
                         AND substr(archived_at, 6, 2) BETWEEN '01' AND '12'
                         AND substr(archived_at, 12, 2) BETWEEN '00' AND '23'
                         AND substr(archived_at, 15, 2) BETWEEN '00' AND '59'
                         AND substr(archived_at, 18, 2) BETWEEN '00' AND '59'
                         AND (
                             (substr(archived_at, 6, 2) IN ('01','03','05','07','08','10','12') AND substr(archived_at, 9, 2) BETWEEN '01' AND '31')
                             OR (substr(archived_at, 6, 2) IN ('04','06','09','11') AND substr(archived_at, 9, 2) BETWEEN '01' AND '30')
                             OR (substr(archived_at, 6, 2) = '02' AND substr(archived_at, 9, 2) BETWEEN '01' AND (
                                 CASE WHEN (CAST(substr(archived_at, 1, 4) AS INTEGER) % 400 = 0)
                                        OR (CAST(substr(archived_at, 1, 4) AS INTEGER) % 4 = 0 AND CAST(substr(archived_at, 1, 4) AS INTEGER) % 100 != 0)
                                      THEN '29' ELSE '28' END
                             ))
                         )
                     )
                 )
);

-- 3. Extend achievements with account_id, device_id, and durable ownership_origin
ALTER TABLE achievements ADD COLUMN account_id       INTEGER REFERENCES accounts(id) ON DELETE RESTRICT;
ALTER TABLE achievements ADD COLUMN device_id        INTEGER REFERENCES devices(id)  ON DELETE RESTRICT;
ALTER TABLE achievements ADD COLUMN ownership_origin TEXT NOT NULL DEFAULT 'legacy_unknown'
    CHECK (ownership_origin IN ('account', 'standalone', 'legacy_unknown'));

-- Conservative backfill of ONLY unambiguous v22 records BEFORE creating immutability triggers.
UPDATE achievements
SET ownership_origin = 'account'
WHERE source = 'platform_import'
   OR (source = 'emulator' AND lower(coalesce(platform, '')) = 'retroachievements');

UPDATE achievements
SET ownership_origin = 'standalone'
WHERE source = 'emulator'
  AND lower(coalesce(platform, '')) IN ('shadps4', 'rpcs3');

-- Trigger 1: Post-v23 insert guard on achievements
CREATE TRIGGER achievements_ownership_origin_insert
BEFORE INSERT ON achievements
WHEN NEW.ownership_origin = 'legacy_unknown'
  OR (NEW.ownership_origin = 'account' AND (NEW.account_id IS NULL OR NEW.device_id IS NOT NULL))
  OR (NEW.ownership_origin = 'standalone' AND NEW.account_id IS NOT NULL)
BEGIN
    SELECT RAISE(ABORT, 'invalid achievements.ownership_origin or account_id/device_id combination on insert');
END;

-- Trigger 2: Immutability of achievements.ownership_origin
CREATE TRIGGER achievements_ownership_origin_immutable
BEFORE UPDATE OF ownership_origin ON achievements
WHEN NEW.ownership_origin != OLD.ownership_origin
BEGIN
    SELECT RAISE(ABORT, 'achievements.ownership_origin is immutable');
END;

-- Trigger 3: Ownership transition guard on achievements (Correction 2)
-- Permits: A -> NULL (Account Detach), NULL -> A (ONLY on origin='account'), D -> NULL (Device Delete),
--          NULL -> D (ONLY on origin='standalone').
-- Forbids: A -> B reassignment, D1 -> D2 reassignment, cross-origin mutations, legacy_unknown attribution,
--          and simultaneous account_id + device_id.
CREATE TRIGGER achievements_ownership_update_guard
BEFORE UPDATE OF account_id, device_id ON achievements
WHEN (NEW.account_id IS NOT NULL AND NEW.device_id IS NOT NULL)
  OR (OLD.account_id IS NOT NULL AND NEW.account_id IS NOT NULL AND NEW.account_id != OLD.account_id)
  OR (OLD.device_id  IS NOT NULL AND NEW.device_id  IS NOT NULL AND NEW.device_id  != OLD.device_id)
  OR (NEW.ownership_origin = 'account'        AND NEW.device_id  IS NOT NULL)
  OR (NEW.ownership_origin = 'standalone'     AND NEW.account_id IS NOT NULL)
  OR (NEW.ownership_origin = 'legacy_unknown' AND (NEW.account_id IS NOT NULL OR NEW.device_id IS NOT NULL))
BEGIN
    SELECT RAISE(ABORT, 'achievements ownership update violates ownership_origin or transition invariant');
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

-- Trigger 4: Device transition guard on achievement_unlocks (Correction 2)
-- Permits ONLY D -> NULL (Device Delete); forbids D1 -> D2 reassignment and NULL -> D fabrication.
CREATE TRIGGER achievement_unlocks_device_update_guard
BEFORE UPDATE OF device_id ON achievement_unlocks
WHEN (OLD.device_id IS NULL     AND NEW.device_id IS NOT NULL)
  OR (OLD.device_id IS NOT NULL AND NEW.device_id IS NOT NULL AND NEW.device_id != OLD.device_id)
BEGIN
    SELECT RAISE(ABORT, 'achievement_unlocks.device_id only permits detachment to NULL; reassignment and retroactive attribution are forbidden');
END;

-- Trigger 5: Immutability of achievement_events historical fields
CREATE TRIGGER achievement_events_immutable_fields
BEFORE UPDATE OF idempotency_key, event_type, source, payload, occurred_at, received_at ON achievement_events
BEGIN
    SELECT RAISE(ABORT, 'achievement_events historical fields are immutable');
END;

-- Trigger 6: Guard achievement_events.game_id (Correction 6 — MUST be runtime-verified on SQLite 3.49.1!)
-- Permits ONLY non-NULL -> NULL triggered by parent game deletion (ON DELETE SET NULL).
-- Rejects A -> B, NULL -> A, and manual A -> NULL while parent games(id=A) still exists.
CREATE TRIGGER achievement_events_game_id_guard
BEFORE UPDATE OF game_id ON achievement_events
WHEN NEW.game_id IS NOT NULL
  OR (OLD.game_id IS NOT NULL AND EXISTS (SELECT 1 FROM games WHERE id = OLD.game_id))
BEGIN
    SELECT RAISE(ABORT, 'achievement_events.game_id cannot be reassigned and may only become NULL via parent game deletion');
END;

-- 4. Extend sessions with immutable origin_scope + transition guards + full-Gregorian UTC timestamp guards
ALTER TABLE sessions ADD COLUMN device_id    INTEGER REFERENCES devices(id)  ON DELETE RESTRICT;
ALTER TABLE sessions ADD COLUMN account_id   INTEGER REFERENCES accounts(id) ON DELETE RESTRICT;
ALTER TABLE sessions ADD COLUMN origin_scope TEXT NOT NULL DEFAULT 'legacy_pre_v23'
    CHECK (origin_scope IN ('legacy_pre_v23', 'account', 'standalone'));

-- Trigger 7: Post-v23 insert guard on sessions
CREATE TRIGGER sessions_origin_scope_insert
BEFORE INSERT ON sessions
WHEN NEW.origin_scope = 'legacy_pre_v23'
  OR (NEW.origin_scope = 'account' AND NEW.account_id IS NULL)
  OR (NEW.origin_scope = 'standalone' AND NEW.account_id IS NOT NULL)
BEGIN
    SELECT RAISE(ABORT, 'invalid sessions.origin_scope or initial account_id ownership on insert');
END;

-- Trigger 8: Immutability of sessions.origin_scope
CREATE TRIGGER sessions_origin_scope_immutable
BEFORE UPDATE OF origin_scope ON sessions
WHEN NEW.origin_scope != OLD.origin_scope
BEGIN
    SELECT RAISE(ABORT, 'sessions.origin_scope is immutable');
END;

-- Trigger 9: Ownership transition guard on sessions (Correction 2)
-- Permits ONLY A -> NULL and D -> NULL detachment; forbids A -> B, NULL -> A, D1 -> D2, NULL -> D.
CREATE TRIGGER sessions_origin_scope_update_guard
BEFORE UPDATE OF account_id, device_id ON sessions
WHEN (OLD.account_id IS NULL     AND NEW.account_id IS NOT NULL)
  OR (OLD.account_id IS NOT NULL AND NEW.account_id IS NOT NULL AND NEW.account_id != OLD.account_id)
  OR (OLD.device_id  IS NULL     AND NEW.device_id  IS NOT NULL)
  OR (OLD.device_id  IS NOT NULL AND NEW.device_id  IS NOT NULL AND NEW.device_id  != OLD.device_id)
  OR (NEW.origin_scope = 'legacy_pre_v23' AND (NEW.account_id IS NOT NULL OR NEW.device_id IS NOT NULL))
  OR (NEW.origin_scope = 'standalone'     AND NEW.account_id IS NOT NULL)
BEGIN
    SELECT RAISE(ABORT, 'sessions ownership transitions only permit detachment to NULL; reassignment and retroactive attribution are forbidden');
END;

-- Trigger 10: Full-Gregorian canonical UTC millisecond timestamp guard on sessions INSERT (Correction 1)
CREATE TRIGGER sessions_canonical_timestamps_insert
BEFORE INSERT ON sessions
WHEN NOT (
         length(NEW.started_at) = 24
         AND NEW.started_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
         AND substr(NEW.started_at, 1, 4) BETWEEN '0001' AND '9999'
         AND substr(NEW.started_at, 6, 2) BETWEEN '01' AND '12'
         AND substr(NEW.started_at, 12, 2) BETWEEN '00' AND '23'
         AND substr(NEW.started_at, 15, 2) BETWEEN '00' AND '59'
         AND substr(NEW.started_at, 18, 2) BETWEEN '00' AND '59'
         AND (
             (substr(NEW.started_at, 6, 2) IN ('01','03','05','07','08','10','12') AND substr(NEW.started_at, 9, 2) BETWEEN '01' AND '31')
             OR (substr(NEW.started_at, 6, 2) IN ('04','06','09','11') AND substr(NEW.started_at, 9, 2) BETWEEN '01' AND '30')
             OR (substr(NEW.started_at, 6, 2) = '02' AND substr(NEW.started_at, 9, 2) BETWEEN '01' AND (
                 CASE WHEN (CAST(substr(NEW.started_at, 1, 4) AS INTEGER) % 400 = 0)
                        OR (CAST(substr(NEW.started_at, 1, 4) AS INTEGER) % 4 = 0 AND CAST(substr(NEW.started_at, 1, 4) AS INTEGER) % 100 != 0)
                      THEN '29' ELSE '28' END
             ))
         )
     )
  OR (NEW.ended_at IS NOT NULL AND NOT (
         length(NEW.ended_at) = 24
         AND NEW.ended_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
         AND substr(NEW.ended_at, 1, 4) BETWEEN '0001' AND '9999'
         AND substr(NEW.ended_at, 6, 2) BETWEEN '01' AND '12'
         AND substr(NEW.ended_at, 12, 2) BETWEEN '00' AND '23'
         AND substr(NEW.ended_at, 15, 2) BETWEEN '00' AND '59'
         AND substr(NEW.ended_at, 18, 2) BETWEEN '00' AND '59'
         AND (
             (substr(NEW.ended_at, 6, 2) IN ('01','03','05','07','08','10','12') AND substr(NEW.ended_at, 9, 2) BETWEEN '01' AND '31')
             OR (substr(NEW.ended_at, 6, 2) IN ('04','06','09','11') AND substr(NEW.ended_at, 9, 2) BETWEEN '01' AND '30')
             OR (substr(NEW.ended_at, 6, 2) = '02' AND substr(NEW.ended_at, 9, 2) BETWEEN '01' AND (
                 CASE WHEN (CAST(substr(NEW.ended_at, 1, 4) AS INTEGER) % 400 = 0)
                        OR (CAST(substr(NEW.ended_at, 1, 4) AS INTEGER) % 4 = 0 AND CAST(substr(NEW.ended_at, 1, 4) AS INTEGER) % 100 != 0)
                      THEN '29' ELSE '28' END
             ))
         )
     ))
  OR (NEW.last_seen_at IS NOT NULL AND NOT (
         length(NEW.last_seen_at) = 24
         AND NEW.last_seen_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
         AND substr(NEW.last_seen_at, 1, 4) BETWEEN '0001' AND '9999'
         AND substr(NEW.last_seen_at, 6, 2) BETWEEN '01' AND '12'
         AND substr(NEW.last_seen_at, 12, 2) BETWEEN '00' AND '23'
         AND substr(NEW.last_seen_at, 15, 2) BETWEEN '00' AND '59'
         AND substr(NEW.last_seen_at, 18, 2) BETWEEN '00' AND '59'
         AND (
             (substr(NEW.last_seen_at, 6, 2) IN ('01','03','05','07','08','10','12') AND substr(NEW.last_seen_at, 9, 2) BETWEEN '01' AND '31')
             OR (substr(NEW.last_seen_at, 6, 2) IN ('04','06','09','11') AND substr(NEW.last_seen_at, 9, 2) BETWEEN '01' AND '30')
             OR (substr(NEW.last_seen_at, 6, 2) = '02' AND substr(NEW.last_seen_at, 9, 2) BETWEEN '01' AND (
                 CASE WHEN (CAST(substr(NEW.last_seen_at, 1, 4) AS INTEGER) % 400 = 0)
                        OR (CAST(substr(NEW.last_seen_at, 1, 4) AS INTEGER) % 4 = 0 AND CAST(substr(NEW.last_seen_at, 1, 4) AS INTEGER) % 100 != 0)
                      THEN '29' ELSE '28' END
             ))
         )
     ))
BEGIN
    SELECT RAISE(ABORT, 'sessions timestamps must be valid Gregorian calendar dates in canonical UTC millisecond format YYYY-MM-DDTHH:MM:SS.mmmZ');
END;

-- Trigger 11: Full-Gregorian canonical UTC millisecond timestamp guard on sessions UPDATE (Correction 1)
CREATE TRIGGER sessions_canonical_timestamps_update
BEFORE UPDATE OF started_at, ended_at, last_seen_at ON sessions
WHEN NOT (
         length(NEW.started_at) = 24
         AND NEW.started_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
         AND substr(NEW.started_at, 1, 4) BETWEEN '0001' AND '9999'
         AND substr(NEW.started_at, 6, 2) BETWEEN '01' AND '12'
         AND substr(NEW.started_at, 12, 2) BETWEEN '00' AND '23'
         AND substr(NEW.started_at, 15, 2) BETWEEN '00' AND '59'
         AND substr(NEW.started_at, 18, 2) BETWEEN '00' AND '59'
         AND (
             (substr(NEW.started_at, 6, 2) IN ('01','03','05','07','08','10','12') AND substr(NEW.started_at, 9, 2) BETWEEN '01' AND '31')
             OR (substr(NEW.started_at, 6, 2) IN ('04','06','09','11') AND substr(NEW.started_at, 9, 2) BETWEEN '01' AND '30')
             OR (substr(NEW.started_at, 6, 2) = '02' AND substr(NEW.started_at, 9, 2) BETWEEN '01' AND (
                 CASE WHEN (CAST(substr(NEW.started_at, 1, 4) AS INTEGER) % 400 = 0)
                        OR (CAST(substr(NEW.started_at, 1, 4) AS INTEGER) % 4 = 0 AND CAST(substr(NEW.started_at, 1, 4) AS INTEGER) % 100 != 0)
                      THEN '29' ELSE '28' END
             ))
         )
     )
  OR (NEW.ended_at IS NOT NULL AND NOT (
         length(NEW.ended_at) = 24
         AND NEW.ended_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
         AND substr(NEW.ended_at, 1, 4) BETWEEN '0001' AND '9999'
         AND substr(NEW.ended_at, 6, 2) BETWEEN '01' AND '12'
         AND substr(NEW.ended_at, 12, 2) BETWEEN '00' AND '23'
         AND substr(NEW.ended_at, 15, 2) BETWEEN '00' AND '59'
         AND substr(NEW.ended_at, 18, 2) BETWEEN '00' AND '59'
         AND (
             (substr(NEW.ended_at, 6, 2) IN ('01','03','05','07','08','10','12') AND substr(NEW.ended_at, 9, 2) BETWEEN '01' AND '31')
             OR (substr(NEW.ended_at, 6, 2) IN ('04','06','09','11') AND substr(NEW.ended_at, 9, 2) BETWEEN '01' AND '30')
             OR (substr(NEW.ended_at, 6, 2) = '02' AND substr(NEW.ended_at, 9, 2) BETWEEN '01' AND (
                 CASE WHEN (CAST(substr(NEW.ended_at, 1, 4) AS INTEGER) % 400 = 0)
                        OR (CAST(substr(NEW.ended_at, 1, 4) AS INTEGER) % 4 = 0 AND CAST(substr(NEW.ended_at, 1, 4) AS INTEGER) % 100 != 0)
                      THEN '29' ELSE '28' END
             ))
         )
     ))
  OR (NEW.last_seen_at IS NOT NULL AND NOT (
         length(NEW.last_seen_at) = 24
         AND NEW.last_seen_at GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
         AND substr(NEW.last_seen_at, 1, 4) BETWEEN '0001' AND '9999'
         AND substr(NEW.last_seen_at, 6, 2) BETWEEN '01' AND '12'
         AND substr(NEW.last_seen_at, 12, 2) BETWEEN '00' AND '23'
         AND substr(NEW.last_seen_at, 15, 2) BETWEEN '00' AND '59'
         AND substr(NEW.last_seen_at, 18, 2) BETWEEN '00' AND '59'
         AND (
             (substr(NEW.last_seen_at, 6, 2) IN ('01','03','05','07','08','10','12') AND substr(NEW.last_seen_at, 9, 2) BETWEEN '01' AND '31')
             OR (substr(NEW.last_seen_at, 6, 2) IN ('04','06','09','11') AND substr(NEW.last_seen_at, 9, 2) BETWEEN '01' AND '30')
             OR (substr(NEW.last_seen_at, 6, 2) = '02' AND substr(NEW.last_seen_at, 9, 2) BETWEEN '01' AND (
                 CASE WHEN (CAST(substr(NEW.last_seen_at, 1, 4) AS INTEGER) % 400 = 0)
                        OR (CAST(substr(NEW.last_seen_at, 1, 4) AS INTEGER) % 4 = 0 AND CAST(substr(NEW.last_seen_at, 1, 4) AS INTEGER) % 100 != 0)
                      THEN '29' ELSE '28' END
             ))
         )
     ))
BEGIN
    SELECT RAISE(ABORT, 'sessions timestamps must be valid Gregorian calendar dates in canonical UTC millisecond format YYYY-MM-DDTHH:MM:SS.mmmZ');
END;

CREATE INDEX sessions_device       ON sessions(device_id)  WHERE device_id IS NOT NULL;
CREATE INDEX sessions_account      ON sessions(account_id) WHERE account_id IS NOT NULL;
CREATE INDEX sessions_origin_scope ON sessions(game_id, origin_scope);

ALTER TABLE game_runs ADD COLUMN account_id INTEGER REFERENCES accounts(id) ON DELETE RESTRICT;
ALTER TABLE game_runs ADD COLUMN device_id  INTEGER REFERENCES devices(id)  ON DELETE RESTRICT;

-- Trigger 12: Ownership transition guard on game_runs (Correction 2)
-- Permits ONLY A -> NULL and D -> NULL detachment; forbids A -> B, NULL -> A, D1 -> D2, NULL -> D.
CREATE TRIGGER game_runs_ownership_update_guard
BEFORE UPDATE OF account_id, device_id ON game_runs
WHEN (OLD.account_id IS NULL     AND NEW.account_id IS NOT NULL)
  OR (OLD.account_id IS NOT NULL AND NEW.account_id IS NOT NULL AND NEW.account_id != OLD.account_id)
  OR (OLD.device_id  IS NULL     AND NEW.device_id  IS NOT NULL)
  OR (OLD.device_id  IS NOT NULL AND NEW.device_id  IS NOT NULL AND NEW.device_id  != OLD.device_id)
BEGIN
    SELECT RAISE(ABORT, 'game_runs ownership transitions only permit detachment to NULL; reassignment and retroactive attribution are forbidden');
END;

-- 5. Rebuild game_platform_playtime (verified 0 incoming FKs, 0 views, 0 triggers;
--    full-Gregorian canonical timestamps on all 4 timestamp columns; supports Branch C
--    detached historical save rows for lossless multi-lineage device detachment!)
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
                                AND substr(synced_at, 1, 4) BETWEEN '0001' AND '9999'
                                AND substr(synced_at, 6, 2) BETWEEN '01' AND '12'
                                AND substr(synced_at, 12, 2) BETWEEN '00' AND '23'
                                AND substr(synced_at, 15, 2) BETWEEN '00' AND '59'
                                AND substr(synced_at, 18, 2) BETWEEN '00' AND '59'
                                AND (
                                    (substr(synced_at, 6, 2) IN ('01','03','05','07','08','10','12') AND substr(synced_at, 9, 2) BETWEEN '01' AND '31')
                                    OR (substr(synced_at, 6, 2) IN ('04','06','09','11') AND substr(synced_at, 9, 2) BETWEEN '01' AND '30')
                                    OR (substr(synced_at, 6, 2) = '02' AND substr(synced_at, 9, 2) BETWEEN '01' AND (
                                        CASE WHEN (CAST(substr(synced_at, 1, 4) AS INTEGER) % 400 = 0)
                                               OR (CAST(substr(synced_at, 1, 4) AS INTEGER) % 4 = 0 AND CAST(substr(synced_at, 1, 4) AS INTEGER) % 100 != 0)
                                             THEN '29' ELSE '28' END
                                    ))
                                )
                            ),
    counter_covered_until   TEXT CHECK (
                                counter_covered_until IS NULL OR (
                                    length(counter_covered_until) = 24
                                    AND counter_covered_until GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
                                    AND substr(counter_covered_until, 1, 4) BETWEEN '0001' AND '9999'
                                    AND substr(counter_covered_until, 6, 2) BETWEEN '01' AND '12'
                                    AND substr(counter_covered_until, 12, 2) BETWEEN '00' AND '23'
                                    AND substr(counter_covered_until, 15, 2) BETWEEN '00' AND '59'
                                    AND substr(counter_covered_until, 18, 2) BETWEEN '00' AND '59'
                                    AND (
                                        (substr(counter_covered_until, 6, 2) IN ('01','03','05','07','08','10','12') AND substr(counter_covered_until, 9, 2) BETWEEN '01' AND '31')
                                        OR (substr(counter_covered_until, 6, 2) IN ('04','06','09','11') AND substr(counter_covered_until, 9, 2) BETWEEN '01' AND '30')
                                        OR (substr(counter_covered_until, 6, 2) = '02' AND substr(counter_covered_until, 9, 2) BETWEEN '01' AND (
                                            CASE WHEN (CAST(substr(counter_covered_until, 1, 4) AS INTEGER) % 400 = 0)
                                                   OR (CAST(substr(counter_covered_until, 1, 4) AS INTEGER) % 4 = 0 AND CAST(substr(counter_covered_until, 1, 4) AS INTEGER) % 100 != 0)
                                                 THEN '29' ELSE '28' END
                                        ))
                                    )
                                )
                            ),
    exact_covered_until     TEXT CHECK (
                                exact_covered_until IS NULL OR (
                                    length(exact_covered_until) = 24
                                    AND exact_covered_until GLOB '[0-9][0-9][0-9][0-9]-[0-1][0-9]-[0-3][0-9]T[0-2][0-9]:[0-5][0-9]:[0-5][0-9].[0-9][0-9][0-9]Z'
                                    AND substr(exact_covered_until, 1, 4) BETWEEN '0001' AND '9999'
                                    AND substr(exact_covered_until, 6, 2) BETWEEN '01' AND '12'
                                    AND substr(exact_covered_until, 12, 2) BETWEEN '00' AND '23'
                                    AND substr(exact_covered_until, 15, 2) BETWEEN '00' AND '59'
                                    AND substr(exact_covered_until, 18, 2) BETWEEN '00' AND '59'
                                    AND (
                                        (substr(exact_covered_until, 6, 2) IN ('01','03','05','07','08','10','12') AND substr(exact_covered_until, 9, 2) BETWEEN '01' AND '31')
                                        OR (substr(exact_covered_until, 6, 2) IN ('04','06','09','11') AND substr(exact_covered_until, 9, 2) BETWEEN '01' AND '30')
                                        OR (substr(exact_covered_until, 6, 2) = '02' AND substr(exact_covered_until, 9, 2) BETWEEN '01' AND (
                                            CASE WHEN (CAST(substr(exact_covered_until, 1, 4) AS INTEGER) % 400 = 0)
                                                   OR (CAST(substr(exact_covered_until, 1, 4) AS INTEGER) % 4 = 0 AND CAST(substr(exact_covered_until, 1, 4) AS INTEGER) % 100 != 0)
                                                 THEN '29' ELSE '28' END
                                        ))
                                    )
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
                                    AND substr(superseded_at, 1, 4) BETWEEN '0001' AND '9999'
                                    AND substr(superseded_at, 6, 2) BETWEEN '01' AND '12'
                                    AND substr(superseded_at, 12, 2) BETWEEN '00' AND '23'
                                    AND substr(superseded_at, 15, 2) BETWEEN '00' AND '59'
                                    AND substr(superseded_at, 18, 2) BETWEEN '00' AND '59'
                                    AND (
                                        (substr(superseded_at, 6, 2) IN ('01','03','05','07','08','10','12') AND substr(superseded_at, 9, 2) BETWEEN '01' AND '31')
                                        OR (substr(superseded_at, 6, 2) IN ('04','06','09','11') AND substr(superseded_at, 9, 2) BETWEEN '01' AND '30')
                                        OR (substr(superseded_at, 6, 2) = '02' AND substr(superseded_at, 9, 2) BETWEEN '01' AND (
                                            CASE WHEN (CAST(substr(superseded_at, 1, 4) AS INTEGER) % 400 = 0)
                                                   OR (CAST(substr(superseded_at, 1, 4) AS INTEGER) % 4 = 0 AND CAST(substr(superseded_at, 1, 4) AS INTEGER) % 100 != 0)
                                                 THEN '29' ELSE '28' END
                                        ))
                                    )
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

    -- Strict save-field invariant across 3 explicit mutually exclusive save branches (Correction 3):
    --   Branch A: Legacy v22 / unscoped Unknown-Device save row (all 6 save metadata columns NULL)
    --   Branch B: Live device-scoped save row (device_id NOT NULL; active OR superseded)
    --   Branch C: Detached historical device save row (device_id IS NULL; frozen with superseded_at NOT NULL;
    --             preserves lineage_id, lineage_confidence, first_observed_seconds, save_fingerprint, lineage_seq)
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
                -- Branch A: Legacy / unscoped Unknown-Device save row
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
                -- Branch B: Live device-scoped save row (active or superseded)
                (
                    device_id IS NOT NULL
                    AND lineage_id IS NOT NULL
                    AND lineage_confidence IS NOT NULL
                    AND first_observed_seconds IS NOT NULL
                    AND lineage_seq IS NOT NULL
                )
                OR
                -- Branch C: Detached historical device save row (lossless post-Device-Delete archive)
                (
                    device_id IS NULL
                    AND lineage_id IS NOT NULL
                    AND lineage_confidence IS NOT NULL
                    AND first_observed_seconds IS NOT NULL
                    AND superseded_at IS NOT NULL
                    AND lineage_seq IS NOT NULL
                )
            )
        )
    )
);

-- Lossless v22 -> v23 copy (synced_at pre-validated/normalized in Migration Step 7;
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

-- Trigger 13: Ownership transition guard on game_platform_playtime (Correction 2)
-- Permits ONLY A -> NULL and D -> NULL detachment; forbids A -> B, NULL -> A, D1 -> D2, NULL -> D.
CREATE TRIGGER game_platform_playtime_ownership_update_guard
BEFORE UPDATE OF account_id, device_id ON game_platform_playtime
WHEN (OLD.account_id IS NULL     AND NEW.account_id IS NOT NULL)
  OR (OLD.account_id IS NOT NULL AND NEW.account_id IS NOT NULL AND NEW.account_id != OLD.account_id)
  OR (OLD.device_id  IS NULL     AND NEW.device_id  IS NOT NULL)
  OR (OLD.device_id  IS NOT NULL AND NEW.device_id  IS NOT NULL AND NEW.device_id  != OLD.device_id)
BEGIN
    SELECT RAISE(ABORT, 'game_platform_playtime ownership transitions only permit detachment to NULL; reassignment and retroactive attribution are forbidden');
END;

-- Trigger 14: Strict watermark monotonicity on game_platform_playtime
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
4. **Credential Namespacing (Addendum C — Approved Decision C `Option C1` & Decision H `Option 2B`):** OS Credential Manager keys use `AchievementTracker:acct:<credential_namespace>:<secret_name>`. For the migrated default account (`is_default = 1`), resolution precedence is **namespaced OS credential > global single-tenant environment variable > live v22 legacy key `AchievementTracker:<secret_name>`** (matching `credentials.py` `KNOWN_SECRETS`). Secondary and newly added accounts (`is_default = 0`) read exclusively `AchievementTracker:acct:<credential_namespace>:<secret_name>` and never fall back to global environment variables or legacy keys. Zero secrets in SQLite, exports, Friend Snapshots, logs, or Git.

---

## 4. Privacy-First Per-PC Device Identification

- **No `MachineGuid` or `COMPUTERNAME` Derivation:** Random UUIDv4 stored locally on each host PC at `%LOCALAPPDATA%\AchievementTracker\local_device_id.json` (`{"device_uid": "<uuid4>", "created_at": "<canonical_UTC_ms>"}`).
- **Portable USB Mode:** Because `local_device_id.json` stays on each host PC, moving a Portable USB drive across PCs automatically records distinct stable `device_id`s in the shared portable SQLite DB.
- **Unknown Device Mode:** If `local_device_id.json` is unwritable, runs honestly with `device_id = NULL` (with `origin_scope = 'standalone'` or `'account'` — never `'legacy_pre_v23'`), with an explicit UI indicator.
- **OS Reinstall Recovery:** Settings → *This Device → Link to Existing PC* re-binds `local_device_id.json` to the same `device_uid` (preserving the exact `devices.id`, requiring zero `device_id` reassignments).

---

## 5. Immutable Session Provenance & Standardized Half-Open Interval Semantics

### 5.1 Standardized Half-Open Interval Convention `[start, end)` & Canonical Timestamp Enforcement (Correction 1)
- Every timestamp stored or compared MUST be a valid Gregorian calendar date in canonical 24-char UTC milliseconds: `YYYY-MM-DDTHH:MM:SS.mmmZ`.
- **Application-side validation (`timeutil.py`):** `parse_canonical_utc_ms(text)` enforces exact regex `^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}\.\d{3}Z$` + full Gregorian calendar validation via `datetime.fromisoformat`, rejecting naive strings, non-UTC offsets, missing milliseconds, >3 fractional digits, leap second `60`, year `0000`, and impossible calendar dates (`2026-02-30`, `2026-02-29`, `1900-02-29`, `2026-04-31`, etc.). All inbound timestamps with explicit timezone offsets (e.g., `+02:00`) MUST be converted to UTC and truncated to milliseconds via `to_iso()` before SQLite writes.
- **Database-side validation:** Identical full Gregorian predicate enforced directly in SQLite `CHECK` constraints on `accounts`, `account_games`, `devices`, and `game_platform_playtime`, and in `sessions_canonical_timestamps_insert` / `sessions_canonical_timestamps_update`.
- **Migration-time validation of existing v22 timestamps:** Before rebuilding `game_platform_playtime` and installing `sessions` triggers:
  - Inspect every `game_platform_playtime.synced_at` and `sessions.(started_at, ended_at, last_seen_at)`.
  - Parseable noncanonical ISO-8601 timestamps **with explicit UTC or numeric timezone offset** (e.g., `2026-12-20T10:00:00Z` or `2026-12-20T12:00:00+02:00`) are deterministically normalized to canonical `YYYY-MM-DDTHH:MM:SS.mmmZ` inside the migration transaction.
  - Truly malformed, impossible-calendar, or **timezone-naive** historical timestamps **ABORT migration fail-closed** before modifying the DB, listing exact `(table, row_id, column, raw_value)` so no timezone or date is ever guessed.
- **Half-open intervals `[start, end)`:**
  - Closed session: `[started_at, ended_at)`. Active session (`ended_at IS NULL`): `[started_at, max(last_seen_at, started_at))`. Zero-duration (`stop_at == started_at`): `[t, t) = ∅` (`0.0s`).
  - Interval union $U(S)$ merges `[s, e)` whenever $s_{\text{next}} \le e_{\text{cur}}$; $U_{\text{after}}(S, t)$ clips to `[t, +∞)` (or returns $U(S)$ when $t = \text{NULL}$); $U_{\text{window}}(S, a, b)$ clips to `[a, b)`.
  - Boundary crossing: `[s, e)` crossing `t_sup` partitions into `[s, t_sup) ⊔ [t_sup, e)` with zero overlap and zero lost milliseconds.

### 5.2 Complete 5-Category Session Provenance & Authoritative SQL Queries (Q1–Q5)
- **Q1 (`origin_scope = 'legacy_pre_v23'`, `account_id IS NULL, device_id IS NULL`):** Historical v22 sessions → enters $\mathcal{H}_{\text{pool}}$.
- **Q2 (`origin_scope = 'account' AND account_id = :A`):** Active account sessions → reconciled inside Account `A`'s platform counter bounds (Section 8).
- **Q3 (`origin_scope = 'account' AND account_id IS NULL`):** Detached account sessions → NEVER enters standalone saves or `'legacy_pre_v23'`; enters $\mathcal{H}_{\text{pool}}$ if unassigned detached PC launcher rows exist, else $\mathcal{C}_{\text{indep}}$ (`T_indep`).
- **Q4 (`origin_scope = 'standalone' AND device_id = :D`):** Device-scoped post-v23 standalone sessions → attributed strictly to device `D`'s save windows `[w_start, w_end)` (or $\mathcal{C}_{\text{indep}}$ if `D` has no save rows).
- **Q5 (`origin_scope = 'standalone' AND device_id IS NULL`):** Unknown-device (Kiosk) or device-deleted post-v23 standalone sessions → NEVER enters `'legacy_pre_v23'`.
  - If **NO** `platform = 'save' AND account_id IS NULL AND device_id IS NULL` row (neither Branch A legacy/unscoped nor Branch C detached save row) exists for game `G`: `U(Q5)` is proven independent and enters $\mathcal{C}_{\text{indep}}$ (`T_indep`).
  - If **any** Branch A (`device_id IS NULL, lineage_id IS NULL`) or Branch C (`device_id IS NULL, lineage_id IS NOT NULL`) `platform = 'save'` row exists for game `G`: because `device_id` is `NULL`, `U(Q5)` cannot be proven disjoint from those detached/unscoped save rows (nor separated from Unknown-Device sessions), so `U(Q5)` enters $\mathcal{L}_{\text{unc}}$ (or $\mathcal{H}_{\text{pool}}$ for Branch A only) rather than `T_indep` — preventing double-counting while honestly exposing any remaining post-deletion overlap uncertainty (reinforcing why Archive Device is the recommended zero-ambiguity default).

---

## 6. Validated Playtime Reconciliation & Conservative Lower-Bound Model *(Preserved Intact From Rev 9)*

### 6.1 Strictly Disjoint Source Partitioning (Known Overlap vs. Possible Overlap vs. Proven Independence)
Every playtime source for canonical game `G` is assigned to **exactly one** of three disjoint buckets:
1. **Proven Independent Sources ($\mathcal{C}_{\text{indep}}$ → $[T_{\text{indep\_lo}}, T_{\text{indep\_hi}}]$):** Pairwise disjoint from every other source in $\mathcal{C}_{\text{indep}}$, $\mathcal{B}_{\text{indep}}$, and $\mathcal{L}_{\text{unc}}$. Includes console/remote platforms ($\mathcal{P}_{\text{remote}}$), non-save post-v23 standalone devices, Q5 unscoped standalone sessions (only when no `device_id IS NULL, platform = 'save'` row exists for `G`), Q3 detached account sessions (when no unassigned detached PC row overlaps), confirmed separate save lineages (`user_confirmed` separate or authoritative `auto_fresh` provably disjoint from $\mathcal{B}_{\text{indep}} \cup \mathcal{L}_{\text{unc}}$ — when no Branch C / Q5 overlap exists), and per-platform PC launcher totals $[\max(A_{\text{lo}}(P), L_{\text{pc}}(P)), \max(A_{\text{hi}}(P), L_{\text{pc}}(P))]$ ONLY when no `legacy_pre_v23` sessions or detached account rows can overlap them.
2. **Mutually Independent Compatible Bases ($\mathcal{B}_{\text{indep}} = \{b_1, \dots, b_p\}$):** Pairwise disjoint from *each other*, while uncertain elements in $\mathcal{L}_{\text{unc}}$ may overlap ANY subset of $\bigcup_{j=1}^p b_j$.
   - **Collapse-First Rule for Potentially Mutually Overlapping Bases:** Historical/uncalibrated sources that may overlap each other ($S_{\text{legacy}}$, legacy/unassigned PC launcher rows when $U(S_{\text{legacy}}) > 0$ or detached rows exist, legacy/unknown-device Branch A `save` row $L_{\text{save}}$, and detached account sessions when unassigned detached PC rows exist) are collapsed FIRST into **at most ONE** composite pool element $H_{\text{pool}} = [\max_{h \in \mathcal{H}_{\text{pool}}} h_{\text{lo}},\; \sum_{h \in \mathcal{H}_{\text{pool}}} h_{\text{hi}}]$, which then enters $\mathcal{B}_{\text{indep}}$ alongside any other mutually independent compatible bases (including confirmed-independent Branch C detached save lineages when Q5 sessions are present in $\mathcal{L}_{\text{unc}}$).
   - Let $B_{\text{lo\_sum}} = \sum_{b \in \mathcal{B}_{\text{indep}}} b_{\text{lo}}$ and $B_{\text{hi\_sum}} = \sum_{b \in \mathcal{B}_{\text{indep}}} b_{\text{hi}}$.
3. **Uncertain Save Lineages & Potentially Overlapping Unscoped Pools ($\mathcal{L}_{\text{unc}} = \{U_1, \dots, U_k\}$):** Save lineages containing an `'uncertain'` row not confirmed independent of $\mathcal{B}_{\text{indep}}$, plus `U(Q5)` when Branch C detached save rows exist for `G`. Let $U_{\text{lo\_max}} = \max_{1 \le i \le k} U_{i,\text{lo}}$ (`0` if empty) and $U_{\text{hi\_sum}} = \sum_{i=1}^k U_{i,\text{hi}}$.
   - **Branch C Detached Save Lineage Participation:** A detached Branch C save row (`device_id IS NULL, lineage_id = L, superseded_at IS NOT NULL`) retains its preserved `lineage_id = L` and participates directly in lineage `L`'s `max(row.playtime_seconds)` alongside any surviving device rows sharing `L`, so cross-device lineage continuity is never lost upon device detachment.

### 6.2 Master Bounds Formula & Mathematical Proof
$$T_{\text{lower}} = T_{\text{indep\_lo}} + \max\big(B_{\text{lo\_sum}},\; U_{\text{lo\_max}}\big)$$
$$T_{\text{upper}} = T_{\text{indep\_hi}} + B_{\text{hi\_sum}} + U_{\text{hi\_sum}}$$
- **Proof Summary:** Because $b_1, \dots, b_p \in \mathcal{B}_{\text{indep}}$ are pairwise disjoint, $\mu(\mathcal{M}) \ge \sum_j \mu(b_j) \ge B_{\text{lo\_sum}}$; by measure monotonicity, $\mu(\mathcal{M}) \ge \max_i \mu(U_i) \ge U_{\text{lo\_max}}$; hence $\mu(\mathcal{M}) \ge \max(B_{\text{lo\_sum}}, U_{\text{lo\_max}})$ is unconditionally tight across all arbitrary overlap configurations (including an uncertain source spanning multiple independent bases). By subadditivity, $\mu(\mathcal{M}) \le B_{\text{hi\_sum}} + U_{\text{hi\_sum}}$.
- `playtime_uncertain = (T_upper > T_lower)`. Never display $T_{\text{lower}}$ as exact whenever `playtime_uncertain = True`.

### 6.3 Worked Examples (All Derived Directly From Section 6.2)
1. **Two Mutually Independent Bases + One Uncertain Save Overlapping Both (`B1=20h, B2=15h, U=22h` → `35.0h – 57.0h`):** $T_{\text{lower}} = \max(35, 22) = \mathbf{35.0\text{h}}$, $T_{\text{upper}} = 35 + 22 = \mathbf{57.0\text{h}}$. Multiple uncertain (`U1=22h, U2=18h` → `35.0h – 75.0h`; `U1=40h, U2=18h` → `40.0h – 93.0h`).
2. **Legacy Sessions + Post-Migration New Save (`10h` + `3h`):** With authoritative genesis (`auto_fresh`) or `user_confirmed` separate → exact **`13.0h`**; from any of the 13 built-in read-only save readers without confirmation → `'uncertain'` → **`10.0h – 13.0h`**.
3. **Unknown Migrated Coverage (`15h` legacy sessions + `10h` legacy Steam):** Collapse-First → **`15.0h – 25.0h`**.
4. **Two Potentially Overlapping Historical Bases + One Uncertain Save (`S_legacy=10h, L_save=12h, U1=15h`):** Collapse-First $H_{\text{pool}} = [12, 22]$ → **`15.0h – 37.0h`**.
5. **Multiple Uncertain Lineages (Pre- & Post-Update):** Baseline (`B=10h, U1=15h, U2=8h`) → `15.0h – 33.0h`; Growth 1 (`U1=18h`) → `18.0h – 36.0h`; Growth 2 (`U2=11h`) → `15.0h – 36.0h`; Scenario A (`10, 15, 8`, `U1=U2`) → `15.0h – 25.0h` (overlapping) / `25.0h` (indep); Scenario B (`10, 15, 8`, `U1!=U2`) → `33.0h` (all indep) / `23.0h – 33.0h` (`10h` overlapping); Scenario C (`10, 18, 11`, `U1=U2`) → `18.0h – 28.0h` (overlapping) / `28.0h` (indep); Scenario D (`10, 18, 11`, `U1!=U2`) → `39.0h` (all indep) / `29.0h – 39.0h` (`10h` overlapping).
6. **Multi-Lineage Device Detachment (`detach_standalone` — Correction 3):** Device `D` holds two confirmed-independent lineages `lin_1 = 10h` (superseded) and `lin_2 = 4h` (active) plus `14h` of Q4 sessions (`10h` + `4h`). Before deletion: exact `14.0h`. After `detach_standalone(D)`: both Branch C save rows survive (`lin_1 = 10h`, `lin_2 = 4h`, $B_{\text{lo\_sum}} = 14\text{h}$) and the `14h` of sessions move to Q5 ($U_{\text{Q5}} = 14\text{h} \in \mathcal{L}_{\text{unc}}$) → $T_{\text{lower}} = \max(14, 14) = \mathbf{14.0\text{h}}$, $T_{\text{upper}} = 14 + 14 = \mathbf{28.0\text{h}}$ (**`14.0h – 28.0h`**, never double-counting to `28.0h` exact and never losing `lin_1` or `lin_2`).

### 6.4 Uniform Uncertainty Contract Across All Views & Aggregates
API payload contract: `{"playtime_seconds": T_lower, "playtime_lower_bound_seconds": T_lower, "playtime_upper_bound_seconds": T_upper, "playtime_uncertain": bool, "uncertain_game_count": int}`. Game Page, Account Vaults, Standalone PC Archive, Device View, Dashboard Overview, Global Vault, and Profile Stats sum `g.lower` and `g.upper` independently and display explicit ranges whenever `T_upper > T_lower`.

---

## 7. Save-Lineage Rules, Conservative `auto_fresh` & Consistent 13-Reader Inventory (Correction 5)

### 7.1 Conservative `auto_fresh` Evidence Contract
**Repository-Verified Fact (`game_saves.py`, `elden_ring_save.py`):** All **13 built-in read-only save readers (12 game-specific parsers + 1 Generic Unencrypted Save-Flag Scanner)** lack authoritative immutable creation-genesis timestamps. Low initial playtime, zero unlocked achievements, new OS filesystem `ctime`/`btime`, and normal subsequent live progression are weak heuristics and MUST NEVER qualify as `'auto_fresh'`.

Therefore, **`lineage_confidence = 'auto_fresh'` is strictly restricted to authoritative genesis provenance ONLY**:
1. **Required Conjunction for `auto_fresh`:**
   - Recorded pre-session absence on device `D`, **AND**
   - First observation during an active tracked session `[s, e)` on `D` (not via import/link/restore), **AND**
   - **Authoritative Format/Connector Genesis Evidence** — either:
     - **(a) Direct Game Connector Genesis Event:** A trusted game connector emits a verified `save_created` genesis event during the live session tied to a unique save identifier, **OR**
     - **(b) Authoritative Immutable In-Save Creation Record:** A future format parser extracts a verified **immutable** creation-genesis timestamp/nonce written exclusively on new-save creation (never updated on subsequent saves — explicitly NOT OS `ctime`/`mtime` and NOT last-saved timestamps like Subnautica `dateTicks`), corroborated inside `[active_session.started_at, first_observed_at]`, **AND**
   - Zero replacement/copy anomalies and zero Tier 1 fingerprint matches to any existing save row.
2. **Mandatory Conservative Default for All 13 Built-In Read-Only Save Readers:**
   - Every newly observed save from all **13 built-in read-only save readers (12 game-specific parsers + 1 Generic Unencrypted Save-Flag Scanner)** without an unambiguous Tier 1 fingerprint match MUST default conservatively to **`'uncertain'`** until confirmed once via `'user_confirmed'`.

### 7.2 Deterministic Cross-Device Tier 1 Fingerprint Matching & Complete 13-Reader Audit (Correction 5)
When device `D` observes a **Tier 1** structural fingerprint `F` for game `G`, query ALL `platform = 'save'` rows for `game_id = G AND save_fingerprint = F` across all devices (active, superseded, and Branch C detached rows). Let $M = \{\text{DISTINCT lineage\_id}\}$:
- **`|M| == 1`:** Inherit `lineage_id = L`, set `lineage_confidence = 'auto_fingerprint'` (without mutating frozen superseded/detached rows).
- **`|M| > 1` (matches multiple distinct lineages `L1 != L2`):** **HARD SAFETY RULE** — NEVER pick one and NEVER auto-merge; classify as **`'uncertain'`** and require explicit user confirmation.

| # | Built-In Read-Only Save Reader (13 Total: 12 Game-Specific + 1 Generic) | Source Module | Tier 1 Fingerprint Eligibility | Authoritative `auto_fresh` Genesis Evidence Today? |
|---|---|---|---|---|
| 1 | **Elden Ring** (`ER0000.sl2`/`.co2`) | `elden_ring_save.py` | Tier 2 (Weak — reusable slot/character names; `save_fingerprint = NULL`) | **No** → `'uncertain'` until `user_confirmed` |
| 2 | **Stardew Valley** (`<uniqueIDForThisGame>`, `<farmName>`) | `game_saves.py` | **Tier 1** (64-bit random farm ID) | **No** → `'uncertain'` until `user_confirmed` |
| 3 | **Vampire Survivors** (`SaveData`) | `game_saves.py` | Tier 2 (`save_fingerprint = NULL`) | **No** → `'uncertain'` until `user_confirmed` |
| 4 | **Cuphead** (`cuphead_player_data_v1_slot_*`) | `game_saves.py` | Tier 2 (`save_fingerprint = NULL`) | **No** → `'uncertain'` until `user_confirmed` |
| 5 | **Celeste** (`*.celeste`) | `game_saves.py` | Tier 2 (`save_fingerprint = NULL`) | **No** → `'uncertain'` until `user_confirmed` |
| 6 | **Minecraft Java** (`level.dat` seed + `LevelName` + `player_uuid`) | `game_saves.py` | **Tier 1** only when `level.dat` seed extracted; else Tier 2 | **No** → `'uncertain'` until `user_confirmed` |
| 7 | **Balatro** (`profile.jkr`) | `game_saves.py` | Tier 2 (`save_fingerprint = NULL`) | **No** → `'uncertain'` until `user_confirmed` |
| 8 | **Undertale** (`undertale.ini` / `file0`) | `game_saves.py` | Tier 2 (`save_fingerprint = NULL`) | **No** → `'uncertain'` until `user_confirmed` |
| 9 | **Subnautica** (`gameinfo.json`) | `game_saves.py` | Tier 2 unless immutable world UUID verified (`dateTicks` is last-saved, not creation) | **No** → `'uncertain'` until `user_confirmed` |
| 10 | **Risk of Rain 2** (`UserProfiles/<uuid>.xml`) | `game_saves.py` | **Tier 1** (profile UUID) | **No** → `'uncertain'` until `user_confirmed` |
| 11 | **Slay the Spire** (`preferences/` / `runs/`) | `game_saves.py` | Tier 2 (`save_fingerprint = NULL`) | **No** → `'uncertain'` until `user_confirmed` |
| 12 | **Brotato** (`save.json`) | `game_saves.py` | Tier 2 (`save_fingerprint = NULL`) | **No** → `'uncertain'` until `user_confirmed` |
| 13 | **Generic Unencrypted Save-Flag Scanner** (JSON / Base64 GM / INI / XML) | `game_saves.py` | Tier 2 (`save_fingerprint = NULL`) | **No** → `'uncertain'` until `user_confirmed` |
| — | *Direct Game Connector emitting verified `save_created` genesis event (non-file-parser)* | Connector API | Tier 1 if unique connector save UUID emitted | **Yes** (when all Section 7.1 conditions hold) |

### 7.3 Superseded Save Ordering, `+1ms` Attribution Semantics & Sequence Concurrency
- Live device rows on `(game_id, device_id)` carry strictly increasing `lineage_seq = 1, 2, 3, ...` (`ORDER BY lineage_seq ASC`, unique via `game_platform_playtime_save_seq`), allocated **inside `BEGIN IMMEDIATE`** (re-reading committed active row on contention; bounded retry `max_retries = 3` on `UNIQUE` conflict).
- Half-open windows `[w_start, w_end)` partition $(-\infty, +\infty)$ with zero gaps and zero overlaps.
- **`+1ms` Ordering Safeguard:** $t_{\text{sup}}(r_k) = \max(\text{now\_ms}, r_{k-1}.\text{superseded\_at} + 1\text{ms})$ preserves exact total session duration (`sum(per_lineage_ms) == exact_session_ms`), shifting at most 1ms of attribution between adjacent windows on same-millisecond resets.

---

## 8. Synchronization, Coverage Watermarks & Strict Monotonicity

### 8.1 Strict Exact-Coverage Source Qualification Contract
`source_exact_cutoff` (canonical UTC ms) may be supplied **ONLY** when:
1. Remote platform API explicitly returns an authoritative server-side coverage watermark or per-session log; **OR**
2. Local `platform = 'save'` file on active host device `D` flushes during/within `[e, e + 120s]` of a locally tracked session `[s, e)` on `D` with counter delta matching tracked play (`source_exact_cutoff = e`).

**Explicitly DISQUALIFIED (`source_exact_cutoff = None`):** Local `now()`/`synced_at`, inferred delta timestamps, cumulative-only APIs (Steam `GetOwnedGames`, PSN `playDuration`, Xbox OpenXBL, offline `localconfig.vdf`), and cold/copied save reads.

### 8.2 Monotonic Delta-Consumption Algorithm & Counter Display Bounds
- Lower counter (`incoming < prev`): update `synced_at` only.
- Unchanged counter (`incoming == prev`): strictly idempotent; backward `source_exact_cutoff` ignored; `exact` advances only when `cutoff >= both watermarks` (or `exact < cutoff < counter` raises `exact` while remaining `'inferred_delta'`).
- Increased counter (`delta > 0`): qualified monotonic `exact` advances both watermarks; otherwise allocates `delta` chronologically across `merged_half_open_intervals_after(scope_sessions, old_counter)` advancing `counter_covered_until` only (leaving `exact_covered_until` untouched, staying `'unknown'` with `NULL` watermarks if zero intervals were allocated from `NULL`).
- Enforced in SQLite by 3-way coverage `CHECK` + `game_platform_playtime_watermarks_monotonic` trigger.
- Display bounds: `'exact'` → exact `playtime + U_after(S, counter)`; `'inferred_delta'` → `[playtime + U_after(S, counter), playtime + U_after(S, exact)]`; `'unknown'` (`NULL` watermarks) → `[max(playtime, U(S)), playtime + U(S)]`.

---

## 9. Account & Device Lifecycle Workflows, Complete Digest & Lossless FK-Safe Deletion

### 9.1 Recommended Normal Action (Default — Zero Data Loss, Zero Post-Delete Ambiguity)
Archive/Disconnect sets `status = 'disconnected' | 'archived'`, preserving 100% of foreign keys, `achievements.ownership_origin`, `sessions.origin_scope`, exact device-to-save attribution, and exact playtime totals.

### 9.2 `achievement_events` Immutability & Mandatory SQLite 3.49.1 Runtime Verification (Correction 6)
- **Database Enforcement:**
  - `achievement_events_immutable_fields` blocks all updates to `idempotency_key`, `event_type`, `source`, `payload`, `occurred_at`, `received_at`.
  - `achievement_events_game_id_guard` is designed to block `A -> B`, `NULL -> A`, and manual `A -> NULL` while parent `games(id=A)` still exists, while permitting `ON DELETE SET NULL` during parent game deletion.
- **Explicit Runtime-Only Verification Requirement (NOT Proven by Static Reasoning!):**
  - Static design analysis **cannot** guarantee SQLite 3.49.1's exact internal execution order between parent-row removal in `games` and child `BEFORE UPDATE` trigger invocation during `ON DELETE SET NULL`.
  - Therefore, `test_achievement_events_immutability_sqlite_3491` (Section 11, Cases 6.1–6.5) is a **mandatory release gate** on the exact shipped SQLite 3.49.1 runtime.
  - **Fail-Closed Fallback Contract:** If Case 6.1 (`DELETE FROM games WHERE id = 1`) is unexpectedly aborted by `achievement_events_game_id_guard` under SQLite 3.49.1 (meaning SQLite checks the trigger before deleting the parent row), implementation MUST halt and replace the cascade-detection predicate with a verified SQLite-compatible mechanism (e.g., an explicit cascade-scoped temp/flag guard set strictly inside `AFTER DELETE`/`BEFORE DELETE` on `games`) rather than removing `game_id` protection!
- **Idempotent Ingestion (`record_event()`):** `INSERT ... ON CONFLICT (idempotency_key) DO NOTHING`; on conflict (`rowcount == 0`), compare `(game_id, event_type, source, canonical_json(payload))` — compatible match returns `(existing_id, False)` untouched; any mismatch raises `EventIdempotencyConflictError` without overwriting.

### 9.3 Complete Canonical Impact-Report Digest (`impact_digest_v2` — Correction 4)

**Governing Rule:** Every column read by impact-report generation, collision detection, detachment/purge execution, credential cleanup, or transactional revalidation MUST be serialized into `impact_digest_v2`. Both pre-confirmation report generation AND in-transaction `BEGIN IMMEDIATE` revalidation MUST call the exact same shared function `compute_impact_report_and_digest(conn, workflow, target_id, mode_flags)`.

*(Format Version Note: Because `impact_digest_v2` has not yet been implemented or shipped in any release, incorporating the audited columns below prior to implementation requires no version bump; `"impact_digest_v2"` remains the authoritative format identifier.)*

#### A. Complete Column-by-Column Dependency Audit Across All 10 Affected Tables

| Table | Primary Key | Serialized Columns in `impact_digest_v2` (Fixed Order) | Query Scope & Why Every Column Matters | Explicitly Audited Non-Dependency Omissions |
|---|---|---|---|---|
| `accounts` | `(id)` | `id, account_uid, platform, external_account_id, identity_state, display_name, handle, credential_namespace, is_default, status, created_at, last_synced_at, archived_at` *(all 13 columns)* | Target account row. `created_at` appears in report metadata; **`last_synced_at` MUST be included** because a concurrent sync updating `last_synced_at` signals live background activity while confirmation is open; `credential_namespace` drives post-commit OS credential cleanup. | **None** (100% of columns serialized) |
| `devices` | `(id)` | `id, device_uid, kind, label, status, created_at, last_seen_at, archived_at` *(all 8 columns)* | Target device row. `created_at` appears in report metadata; **`last_seen_at` MUST be included** because a previously dormant PC waking up and heartbeating before confirmation MUST invalidate a stale Device Delete report! | **None** (100% of columns serialized) |
| `account_games` | `(account_id, game_id)` | `account_id, game_id, first_seen_at, last_synced_at` *(all 4 columns)* | All rows with `account_id = :A`. Captures exact deleted membership rows and sync timestamps. | **None** (100% of columns serialized) |
| `achievements` | `(id)` | `id, game_id, source, key, title, platform, grade, pinned, ownership_origin, account_id, device_id` *(11 columns)* | Target entity's rows **PLUS** collision-candidate `account_id IS NULL` / `device_id IS NULL` rows for the same `(game_id, source, ownership_origin, key)`. Includes `title`, `grade`, `pinned` (displayed in Purge impact summaries & trophy counts), `platform`, and `ownership_origin`. | Cosmetic/guide/UI-only fields (`description, created_at, icon_path, icon_locked_path, icon_url, icon_locked_url, is_hidden, missable, hint_tags, rarity_percent, pinned_at, how_to_earn, how_to_earn_source, progress_current, progress_target, progress_unit, group_id, group_name, is_dlc, hunting, hunting_at`) — never read by collision checks, vault classification, workflow SQL, or impact counts. |
| `achievement_unlocks` | `(achievement_id)` | `achievement_id, unlocked_at, verification_level, origin, event_id, recorded_at, device_id` *(all 7 columns)* | All unlocks belonging to target achievements (Account Purge) OR referencing `device_id = :D` (Device Delete). | **None** (100% of columns serialized) |
| `achievement_hints` | `(id)` | `id, achievement_id, tier, source, updated_at` *(5 of 6 columns)* | All hints belonging to target achievements (cascaded on Purge). | `hint_text` (freeform prose body never read by counts/collisions/SQL; any edit already mutates `updated_at`). |
| `game_run_unlocks` | `(run_id, achievement_id)` | `run_id, achievement_id, unlocked_at` *(all 3 columns)* | All run unlocks referencing target achievements (cascaded on Purge). | **None** (100% of columns serialized) |
| `game_platform_playtime` | `(id)` | `id, game_id, platform, account_id, device_id, playtime_seconds, synced_at, counter_covered_until, exact_covered_until, coverage_mode, lineage_id, lineage_confidence, first_observed_seconds, save_fingerprint, superseded_at, lineage_seq` *(all 16 columns)* | Target entity's rows **PLUS** all comparison/collision candidate rows for affected `game_id`s: (a) existing `device_id IS NULL` rows (including Branch A & Branch C save rows that determine `seq_offset` re-indexing and non-save `playtime_collisions`), and (b) existing `(G, P, A, NULL)` cloud rows (determining `device_account_playtime_conflicts`). | **None** (100% of columns serialized) |
| `sessions` | `(id)` | `id, game_id, origin_scope, account_id, device_id, started_at, ended_at, last_seen_at, end_reason` *(9 of 11 columns)* | All sessions belonging to target account/device. Captures active-session heartbeats (`last_seen_at`), closure (`ended_at`, `end_reason`), and immutable `origin_scope`. | Ephemeral OS process fields (`pid, process_create_time`) — never read by impact reports, playtime aggregation, or detachment/purge SQL. |
| `game_runs` | `(id)` | `id, game_id, name, active, started_at, ended_at, account_id, device_id` *(all 8 columns)* | All replay runs belonging to target account/device. | **None** (100% of columns serialized) |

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
- **Collision, Conflict & Re-Index Plan Sections (Fixed Alphabetical Order of All 4 Sections):**
  1. `achievements_collisions`: sorted by `(ifnull(game_id, 0), source, ownership_origin, key, source_row_id, target_row_id)` → typed tuple `(game_id [N|I], source [T], ownership_origin [T], key [T], source_row_id [I], target_row_id [I])`.
  2. `detached_save_seq_reindexes`: sorted by `(game_id, row_id)` → typed tuple `(game_id [I], row_id [I], lineage_id [T], old_lineage_seq [I], new_lineage_seq [I])` *(explicitly previews every deterministic `seq_offset` shift required by Step 7b of `detach_standalone` when colliding with previously detached rows!)*.
  3. `device_account_playtime_conflicts`: sorted by `(game_id, platform, account_id, device_row_id, cloud_row_id)` → typed tuple `(game_id [I], platform [T], account_id [I], device_row_id [I], cloud_row_id [I], device_playtime_seconds [R], cloud_playtime_seconds [R])`.
  4. `playtime_collisions`: sorted by `(game_id, platform, ifnull(device_id, 0), ifnull(lineage_id, ''), ifnull(lineage_seq, 0), source_row_id, target_row_id)` → typed tuple `(game_id [I], platform [T], device_id [N|I], lineage_id [N|T], lineage_seq [N|I], source_row_id [I], target_row_id [I])`.
- **Format Version Binding:** Revalidation asserts `confirmed.digest_format_version == "impact_digest_v2"` before comparing SHA-256 digests.

#### C. 3-Outcome Post-Commit Credential Cleanup Contract
- **Outcome A (DB fails before `COMMIT`):** `ROLLBACK`; OS credentials untouched; `{db_committed: False, credentials_cleaned: False, status: "failed"}`.
- **Outcome B (DB commits + credential cleanup succeeds):** `{db_committed: True, credentials_cleaned: True, status: "completed"}`.
- **Outcome C (DB commits + credential cleanup fails):** Never claim DB rolled back; report `{db_committed: True, credentials_cleaned: False, status: "completed_with_pending_credential_cleanup", pending_credential_namespace: "<ns>", cleanup_error: "<err>"}` and offer idempotent **Retry Credential Cleanup** touching OS Credential Manager only (zero DB writes).

### 9.4 Complete FK-Safe & Unique-Index-Safe Ordered Destructive Workflows (Correction 3)

All workflows run under `PRAGMA foreign_keys = ON` and `ON DELETE RESTRICT`, after standalone backup verification:

1. **Account Detachment (`detach_account(conn, account_id)`):**
   - `BEGIN IMMEDIATE` → revalidate `impact_digest_v2` & assert 0 collisions (`achievements_collisions`, `playtime_collisions`) →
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

3. **Device Deletion — Mode 1: `detach_standalone` (Lossless Multi-Lineage FK-Safe & Unique-Index-Safe Ordered Transaction — Correction 3):**
   - *All 5 device-referencing tables (`ON DELETE RESTRICT`):* `achievement_unlocks`, `sessions`, `game_runs`, `achievements`, `game_platform_playtime`.
   - *All 3 unique indexes on `game_platform_playtime` accounted for:* `game_platform_playtime_identity`, `game_platform_playtime_one_active_save_per_device`, `game_platform_playtime_save_seq`.
   - **Step 1 (Preflight & Revalidation Inside `BEGIN IMMEDIATE`):**
     - Revalidate `impact_digest_v2` (confirming exact affected rows, comparison rows, `detached_save_seq_reindexes`, and collision sets).
     - Abort (`DetachmentCollisionError`) if `achievements_collisions` is non-empty OR if non-save `playtime_collisions` (e.g., an existing `(G, 'shadps4', NULL, NULL)` colliding with `(G, 'shadps4', NULL, D)`) is non-empty.
     - Abort (`DeviceDeletionConflictError`) if `device_account_playtime_conflicts` is non-empty under `'block'`.
     - *(Save rows NEVER fail on unique-index collapse because Step 7b preserves all lineage fields via Branch C and deterministically resolves any `(G, L, seq)` overlap with previously detached rows!)*
   - **Step 2 (`achievement_unlocks.device_id` — preserved):** `UPDATE achievement_unlocks SET device_id = NULL WHERE device_id = :D;` *(allowed by Trigger 4; retains timestamps, provenance, event link, and `achievement_id`).*
   - **Step 3 (`sessions.device_id` — preserved):** `UPDATE sessions SET device_id = NULL WHERE device_id = :D;` *(allowed by Trigger 9; retains timestamps, `account_id`, and immutable `origin_scope`).*
   - **Step 4 (`game_runs.device_id` — preserved):** `UPDATE game_runs SET device_id = NULL WHERE device_id = :D;` *(allowed by Trigger 12; retains replay runs and `game_run_unlocks`).*
   - **Step 5 (`game_platform_playtime.device_id` where `account_id IS NOT NULL`):**
     - 5a (No `(G, P, A, NULL)` cloud row): `UPDATE game_platform_playtime SET device_id = NULL WHERE id = :row_id;` *(promoted; allowed by Trigger 13).*
     - 5b (Cloud row exists with `cloud >= dev`): `DELETE FROM game_platform_playtime WHERE id = :row_id;` *(redundant cache removed).*
     - 5c (Cloud row exists with `dev > cloud` under explicit `'promote_higher_monotonic'`): monotonically raise cloud row's `playtime_seconds` to `dev.playtime_seconds` (never regressing watermarks), then `DELETE FROM game_platform_playtime WHERE id = :row_id;`.
   - **Step 6 (`achievements.device_id` where `account_id IS NULL` — preserved):** `UPDATE achievements SET device_id = NULL WHERE account_id IS NULL AND device_id = :D;` *(allowed by Trigger 3; 0 collisions verified; unlocks, hints, run unlocks, and `ownership_origin` remain intact).*
   - **Step 7 (`game_platform_playtime.device_id` where `account_id IS NULL` — lossless preservation):**
     - **7a (Non-save standalone rows):**
       `UPDATE game_platform_playtime SET device_id = NULL WHERE account_id IS NULL AND device_id = :D AND platform != 'save';` *(0 `playtime_collisions` verified in Step 1).*
     - **7b (Lossless Multi-Lineage Save Row Detachment — handles all 5 cases):**
       For each distinct `game_id = :G` having `platform = 'save' AND account_id IS NULL AND device_id = :D`:
       1. Check whether ANY row on `D` for `:G` shares `(lineage_id, lineage_seq)` with an already-detached Branch C row (`device_id IS NULL AND lineage_id IS NOT NULL`) for `:G`:
          - If **collision exists**: compute `seq_offset = MAX(max_seq_on_D_for_G, max_detached_seq_for_G)` (guaranteed `seq_offset >= max_seq_on_D_for_G` AND `seq_offset >= max_detached_seq_for_G`), and execute:
            ```sql
            -- Every new seq is in [seq_offset + 1, seq_offset + max_seq_on_D_for_G],
            -- strictly disjoint from BOTH [1, max_seq_on_D_for_G] (zero intra-update
            -- collision on game_platform_playtime_save_seq regardless of row update order!)
            -- AND [1, max_detached_seq_for_G] (zero post-detach collision on identity index!).
            UPDATE game_platform_playtime
            SET lineage_seq = lineage_seq + :seq_offset
            WHERE game_id = :G AND platform = 'save' AND account_id IS NULL AND device_id = :D;
            ```
          - If **no collision exists**: `seq_offset = 0` (preserve original `lineage_seq` values untouched).
       2. Compute canonical UTC ms freeze timestamp `:t_detach_G = max(now_ms, max_existing_superseded_at_on_D_for_G + 1ms)`.
       3. Detach and freeze all save rows on `D` for `:G` into **Branch C** (preserving `lineage_id`, `lineage_confidence`, `first_observed_seconds`, `save_fingerprint`, `playtime_seconds`, `watermarks`, and `lineage_seq` 100% losslessly!):
          ```sql
          UPDATE game_platform_playtime
          SET device_id     = NULL,
              superseded_at = COALESCE(superseded_at, :t_detach_G)
          WHERE game_id = :G AND platform = 'save' AND account_id IS NULL AND device_id = :D;
          ```
       - **Case-by-Case Index Proof for Step 7b:**
         - *1 active row:* `(G, 'save', 0, D, 'lin_1', 1)` → `(G, 'save', 0, 0, 'lin_1', 1)` with `superseded_at = :t_detach_G`. Zero conflict with any index!
         - *1 active + N superseded rows:* Distinct `(1, 2, ..., N+1)` on `D` map to distinct `(G, 'save', 0, 0, L_i, seq_i)` keys. Zero collapse!
         - *Multiple historical lineages (incl. shared with surviving `D2`):* `D2` retains `(G, 'save', 0, D2, 'lin_1', 1)` while `D`'s rows become `(G, 'save', 0, 0, 'lin_1', 1)`, `(G, 'save', 0, 0, 'lin_2', 2)`, etc. Cross-device `lineage_id = 'lin_1'` continuity survives!
         - *Existing legacy/unknown-device Branch A save row:* Branch A occupies `(G, 'save', 0, 0, '', 0)`, whereas every Branch C detached row has `lineage_id != ''` and `lineage_seq >= 1`. Disjoint key space — zero collision!
         - *Previously detached `D_old` row colliding on `(G, 'lin_1', 1)`:* `seq_offset` shifts `D`'s sequences strictly above `MAX(max_D, max_detached)` before clearing `device_id`, guaranteeing disjoint keys on BOTH `save_seq` and `identity`!
   - **Step 8 (Final Parent Delete — 0 child FKs remaining across all 5 tables):** `DELETE FROM devices WHERE id = :D;` *(succeeds cleanly under `PRAGMA foreign_keys = ON` and `ON DELETE RESTRICT`).*
   - **Step 9:** Assert `PRAGMA foreign_key_check == []`, then `COMMIT`.

4. **Device Deletion — Mode 2: `purge_standalone` (Complete FK-Safe Ordered Transaction):**
   - **Step 1:** `BEGIN IMMEDIATE` → revalidate `impact_digest_v2`; abort (`DeviceDeletionConflictError`) if `device_account_playtime_conflicts` exist under `'block'`.
   - **Step 2 (`achievements.device_id` where `account_id IS NULL` — purged):** `DELETE FROM achievements WHERE account_id IS NULL AND device_id = :D;` *(cascades via `ON DELETE CASCADE` ONLY to those purged standalone achievements' `achievement_unlocks`, `achievement_hints`, and `game_run_unlocks`; `achievement_events` survives untouched).*
   - **Step 3 (`achievement_unlocks.device_id` on surviving rows — preserved):** `UPDATE achievement_unlocks SET device_id = NULL WHERE device_id = :D;` *(allowed by Trigger 4).*
   - **Step 4 (`sessions.device_id` — preserved):** `UPDATE sessions SET device_id = NULL WHERE device_id = :D;` *(allowed by Trigger 9; preserves `origin_scope`).*
   - **Step 5 (`game_runs.device_id` — preserved):** `UPDATE game_runs SET device_id = NULL WHERE device_id = :D;` *(allowed by Trigger 12).*
   - **Step 6 (`game_platform_playtime.device_id` where `account_id IS NOT NULL`):** Identical to Step 5a/5b/5c of `detach_standalone`.
   - **Step 7 (`game_platform_playtime.device_id` where `account_id IS NULL` — purged):** `DELETE FROM game_platform_playtime WHERE account_id IS NULL AND device_id = :D;`.
   - **Step 8 (Final Parent Delete — 0 child FKs remaining across all 5 tables):** `DELETE FROM devices WHERE id = :D;`.
   - **Step 9:** Assert `PRAGMA foreign_key_check == []`, then `COMMIT`.

---

## 10. Migration Integrity, Standalone Backups, Kernel Lockfile & SQL Validation

### 10.1 Backup Destination, Standalone Verification & Kernel Lockfile
Preserved identically from Rev 9, with portable-mode path aligned to `paths.py` and `PORTABLE-README.txt` (Addendum B — Approved Decision B `Option B1`, Decision G `Option 1A`, & Decision E): distinct deployment roots (`<project_root>/backups/`, `<portable_root>/data/backups/`, `<app_data_root>/backups/` under `%LOCALAPPDATA%\AchievementTracker\`, never read-only executable install directory), strict fail-closed with 4-part error contract, standalone `sqlite3.Connection.backup()` verified read-only in isolation (never repairing incomplete backups by deleting WAL/SHM), non-overwriting UTC filenames, verified `.gitignore` exclusion, and OS kernel exclusive handle lock (`<db_dir>/.migration.lock`, automatically released by Windows on crash).

### 10.2 Statement Completeness vs. Real SQL Syntax Validation & `split_sql_statements()` Specification (Rev 11 Correction 1)

- **Explicit `sqlite3.complete_statement()` Clarification:** `sqlite3.complete_statement(buf)` checks **statement completeness ONLY** (balanced quotes, comments, and terminating `;`). It does **NOT** validate actual SQL syntax, table/column existence, `CHECK` expressions, trigger semantics, or foreign-key integrity. Actual SQL syntax and schema validity MUST be verified by executing each emitted statement individually against a disposable in-memory SQLite v22 schema before touching any user database.
- **Formal Token-Aware SQLite Statement Splitter (`split_sql_statements(sql_text) -> list[str]`):**
  Because Rev 10/11 triggers (notably `sessions_canonical_timestamps_insert` and `sessions_canonical_timestamps_update`) embed `CASE ... END` expressions inside trigger `WHEN (...)` clauses — and triggers may also contain nested `CASE ... END` expressions inside `BEGIN ... END;` bodies — `split_sql_statements()` MUST track **`CASE` nesting (`case_depth`) strictly independently from trigger-level `BEGIN ... END` block nesting (`trigger_block_depth`)** and NEVER mistake a `CASE` `END` for the end of a trigger block!
  1. **Protected Lexical Constructs (Never Split on `;`, Never Tokenize Keywords Inside):**
     - **Single-quoted string literals (`'...'`):** Handle escaped single quotes (`''` doubled quotes; SQLite does not backslash-escape single quotes). Unterminated `'...'` at EOF MUST fail closed (`MigrationError`).
     - **Double-quoted identifiers (`"..."`):** Handle escaped double quotes (`""` doubled quotes). Unterminated `"..."` at EOF MUST fail closed (`MigrationError`).
     - **Backtick-quoted identifiers (`` `...` ``):** Handle escaped backticks (`` `` `` doubled backticks). Unterminated `` `...` `` at EOF MUST fail closed (`MigrationError`).
     - **Bracket-quoted identifiers (`[...]`):** Consumes until the matching closing `]`. Unterminated `[...]` at EOF MUST fail closed (`MigrationError`).
     - **`--` line comments:** Consumes from `--` through the next `\n` (or EOF). Semicolons and keywords inside `--` comments are ignored.
     - **`/* ... */` block comments:** Non-nesting SQLite block comment from `/*` through the first `*/`. Semicolons and keywords inside `/* ... */` are ignored. Unterminated `/*` at EOF MUST fail closed (`MigrationError`).
  2. **Independent Nesting State Machine (Keywords Scanned Outside Protected Constructs Only, Case-Insensitive ASCII Word Boundaries):**
     - Maintain `in_create_trigger_header: bool = False`, `trigger_block_depth: int = 0`, and `case_depth: int = 0` independently.
     - Upon matching `CREATE [TEMP|TEMPORARY] TRIGGER` at statement start (`trigger_block_depth == 0`): set `in_create_trigger_header = True`.
     - Upon matching standalone keyword `CASE`: increment `case_depth += 1` (supports arbitrarily nested `CASE ... CASE ... END ... END` inside `CHECK`, trigger `WHEN (...)`, or trigger `BEGIN ... END;` bodies).
     - Upon matching standalone keyword `BEGIN`: if `in_create_trigger_header is True` and `case_depth == 0`, set `trigger_block_depth = 1` and `in_create_trigger_header = False`. *(Standalone `BEGIN [DEFERRED|IMMEDIATE|EXCLUSIVE] [TRANSACTION];` outside `CREATE TRIGGER` leaves `trigger_block_depth == 0` so it terminates normally at `;`.)*
     - Upon matching standalone keyword `END`:
       - If `case_depth > 0`: decrement `case_depth -= 1` (**MUST NOT** modify `trigger_block_depth` and **MUST NOT** close a trigger block!).
       - Else if `trigger_block_depth > 0`: decrement `trigger_block_depth -= 1` (closes the trigger body so the following `;` terminates the `CREATE TRIGGER` statement).
       - Else (`case_depth == 0` and `trigger_block_depth == 0`): fail closed (`MigrationError("unexpected unmatched END")`).
  3. **Semicolon Splitting & Multiple Statements on One Line:**
     - A `;` outside all protected constructs splits a statement **if and only if** `trigger_block_depth == 0` AND `case_depth == 0`.
     - Semicolons inside strings, quoted identifiers, comments, `CASE` expressions, or trigger `BEGIN ... END;` bodies remain part of the current statement buffer.
     - Multiple complete statements on a single line (e.g., `CREATE INDEX a ON t(x); CREATE INDEX b ON t(y);`) emit cleanly as separate output items — **exactly one complete SQL statement per output item** (ignoring whitespace-only / comment-only segments).
  4. **Mandatory Completeness Check & Fail-Closed EOF Validation:**
     - Every emitted statement `stmt` MUST satisfy `sqlite3.complete_statement(stmt) is True`; any failure raises `MigrationError`.
     - At EOF, any unterminated single-quoted string, double-quoted identifier, backtick identifier, bracket identifier, `/* ... */` block comment, `case_depth > 0`, `in_create_trigger_header is True`, `trigger_block_depth > 0`, or trailing non-comment/non-whitespace text lacking a terminating `;` MUST fail closed (`MigrationError`).
- **Disposable `:memory:` v22 Dry-Run Syntax & Schema Validation (Zero Touch to User's Real DB):** Before locking or modifying the user's DB, initialize v22 (`001`–`022`) on a disposable `:memory:` connection with `PRAGMA foreign_keys = ON`, execute every emitted `023` statement individually via `mem_conn.execute(stmt)` inside `BEGIN IMMEDIATE ... COMMIT` (zero `executescript()`), assert `PRAGMA foreign_key_check == []`, `PRAGMA integrity_check == [('ok',)]`, and presence of all expected tables, indexes, and all 14 triggers, then discard.

### 10.3 Exact Ordered SQLite Migration Sequence (`v22 -> v23`)
1. **Pre-Check (Autocommit):** Assert `conn.in_transaction is False`, `PRAGMA foreign_keys == 1`, `PRAGMA user_version == 22`.
2. **Parse & Disposable `:memory:` Dry-Run Validation:** Split `023_accounts_and_devices.sql` via `split_sql_statements()` and validate syntax/schema on a disposable `:memory:` v22 DB.
3. **Acquire Kernel Exclusive Lockfile:** Fail-closed if held by another live process.
4. **Pre-Flight Health & Full-Gregorian Timestamp Audit (Read-Only):**
   - Assert `PRAGMA integrity_check == [('ok',)]`, `PRAGMA foreign_key_check == []`, and 0 incoming FKs/views/triggers on `game_platform_playtime`.
   - Audit all existing `game_platform_playtime.synced_at` and `sessions.(started_at, ended_at, last_seen_at)` values: fail-closed on any malformed, impossible-calendar, or timezone-naive timestamp; queue deterministic UTC-ms normalization for parseable noncanonical offset timestamps.
5. **Standalone Backup & Verify (File-Backed DBs):** Record `data_version_before` and pre-migration snapshot (core table row counts + `game_platform_playtime` `SUM(playtime_seconds)` & normalized sorted tuples); create standalone backup via `conn.backup()` to `.tmp`, verify read-only in isolation, and atomically rename (fail-closed).
6. **Open Atomic Boundary:** `conn.execute("BEGIN IMMEDIATE")`.
7. **Concurrent Writer Staleness Check Inside Lock + Noncanonical Timestamp Normalization:** Re-verify `PRAGMA data_version == data_version_before` AND snapshot counts/sums match verified backup identically (else `ROLLBACK`, unlock, `MigrationConcurrencyError`). Apply any queued parseable-timestamp normalizations to canonical `YYYY-MM-DDTHH:MM:SS.mmmZ`.
8. **Execute Parsed Statements Sequentially (`conn.execute(stmt)`):** Run every statement of `023_accounts_and_devices.sql` (including all **14 triggers**) under `PRAGMA foreign_keys = ON` inside the same `BEGIN IMMEDIATE`.
9. **Pre-Commit Data, Foreign-Key & Complete Rebuilt Schema Audit:**
   - Assert `PRAGMA foreign_key_check == []`, exact row counts across all core tables, exact `game_platform_playtime` `SUM` & sorted tuples, all migrated `sessions` have `origin_scope = 'legacy_pre_v23'`, all migrated `achievements` have truthful `ownership_origin` (`'account'` for `platform_import`/RA, `'standalone'` for local `shadps4`/`rpcs3`, `'legacy_unknown'` for all others), and all migrated `game_platform_playtime` rows have `counter_covered_until IS NULL, exact_covered_until IS NULL, coverage_mode = 'unknown'`.
   - Audit `PRAGMA table_info`, `PRAGMA foreign_key_list`, `PRAGMA index_list`/`index_info`, and `sqlite_master` for all columns, `CHECK` constraints, FKs, unique/partial indexes, and all **14 triggers**:
     1. `achievements_ownership_origin_insert`
     2. `achievements_ownership_origin_immutable`
     3. `achievements_ownership_update_guard`
     4. `achievement_unlocks_device_update_guard`
     5. `achievement_events_immutable_fields`
     6. `achievement_events_game_id_guard`
     7. `sessions_origin_scope_insert`
     8. `sessions_origin_scope_immutable`
     9. `sessions_origin_scope_update_guard`
     10. `sessions_canonical_timestamps_insert`
     11. `sessions_canonical_timestamps_update`
     12. `game_runs_ownership_update_guard`
     13. `game_platform_playtime_ownership_update_guard`
     14. `game_platform_playtime_watermarks_monotonic`
10. **Version Bump & Commit:** `conn.execute("PRAGMA user_version = 23")`; `conn.execute("COMMIT")`.
11. **Post-Commit Verification & Unlock:** Assert `user_version == 23`, `foreign_keys == 1`, `integrity_check == [('ok',)]`, `foreign_key_check == []`; release OS lock handle.
12. **Rollback & Connection Preservation (On Any Failure in Steps 6–10):** `ROLLBACK` atomically to exact v22; assert `PRAGMA foreign_keys == 1` in `finally`; release OS lock handle; raise `MigrationError`.

---

## 11. Concrete Regression Test Specifications *(PROPOSED — NOT EXECUTED)*

> **Every test below is PROPOSED — NOT EXECUTED.** No test has been run or claimed to pass. Tests marked **[SQLite Direct]** execute raw SQL directly against SQLite to verify database-level `CHECK`, `UNIQUE`, `FK`, and `TRIGGER` enforcement independent of Python validation.

| Test Name | Correction / Invariant Covered & Expected Outcome |
|---|---|
| `test_split_sql_statements_rev10_triggers_and_case_nesting` **(Rev 11 Correction 2 — `PROPOSED — NOT EXECUTED`)** **[SQLite Direct]** | Feed the **actual Rev 10/11 SQL DDL (`023_accounts_and_devices.sql`)** — specifically including all 14 trigger definitions and the Gregorian timestamp triggers (`sessions_canonical_timestamps_insert`, `sessions_canonical_timestamps_update`) containing nested `CASE WHEN ... THEN '29' ELSE '28' END` expressions — plus edge-case fixtures into `split_sql_statements()` and assert all 8 conditions: **(1)** Every one of the 14 triggers is emitted as **exactly one** complete SQL statement. **(2)** Neither `sessions_canonical_timestamps_insert` nor `sessions_canonical_timestamps_update` (nor any trigger with nested `CASE ... END` inside `WHEN` or `BEGIN ... END;`) is ever split at a nested `CASE END`. **(3)** All 14 expected trigger names appear **exact count = 1** in the emitted trigger list. **(4)** Multiple statements on a single line (e.g., `CREATE INDEX a ...; CREATE INDEX b ...;`) split cleanly into separate 1-statement items. **(5)** Semicolons inside single-quoted strings (including `''` escapes), double-quoted (`""`), backtick (`` `` ``), and bracket (`[...]`) identifiers, `--` line comments, and `/* ... */` block comments never split statements. **(6)** Unterminated `CASE` expressions, single/double/backtick/bracket quotes, `/* ... */` comments, and `CREATE TRIGGER ... BEGIN` blocks (without closing `END;`) all fail closed with `MigrationError`. **(7)** Every emitted statement satisfies `sqlite3.complete_statement(stmt) is True`. **(8)** Executing every emitted statement individually via `mem_conn.execute(stmt)` inside `BEGIN IMMEDIATE ... COMMIT` against a disposable `:memory:` v22 SQLite schema succeeds with `PRAGMA foreign_key_check == []`, `PRAGMA integrity_check == [('ok',)]`, and all 14 triggers present in `sqlite_master` (proving actual SQL syntax & schema validity, not merely `complete_statement()`). |
| `test_canonical_utc_timestamp_gregorian_enforcement` **(Correction 1)** **[SQLite Direct]** | Execute raw `INSERT`/`UPDATE` against EVERY v23 timestamp column (`accounts`, `account_games`, `devices`, `game_platform_playtime`) AND `sessions.(started_at, ended_at, last_seen_at)` triggers, plus `parse_canonical_utc_ms()`: **REJECT** Feb 30 (`2026-02-30T10:00:00.000Z`), non-leap Feb 29 (`2026-02-29T10:00:00.000Z`, `1900-02-29T10:00:00.000Z`, `2100-02-29T10:00:00.000Z`), Apr 31 (`2026-04-31T10:00:00.000Z`), Jun/Sep/Nov 31, month `00` & `13`, day `00` & `32`, hour `24`, minute `60`, second `60`, year `0000` (`0000-01-01T00:00:00.000Z`), 5-digit year (`10000-01-01T00:00:00.000Z`), missing TZ, missing ms, microsecond precision, and non-UTC offsets. **ACCEPT** leap Feb 29 (`2024-02-29T23:59:59.999Z`, `2000-02-29T00:00:00.000Z`), year boundaries (`0001-01-01T00:00:00.000Z`, `9999-12-31T23:59:59.999Z`), and month ends (`2026-01-31`, `2026-04-30`, `2026-02-28`). Verify migration normalizes parseable offset timestamps and fails closed on naive/impossible historical rows. |
| `test_ownership_transition_guards` **(Correction 2)** **[SQLite Direct]** | Test every permitted and forbidden transition directly in SQLite across all 5 guarded tables: **(a) `achievements`:** `A -> NULL` (`origin='account'`) **PASS** (`ownership_origin` unchanged); `NULL -> A` (`origin='account'`) **PASS**; `D -> NULL` (`origin='standalone'`) **PASS**; `NULL -> D` (`origin='standalone'`) **PASS**; `A -> B`, `D1 -> D2`, `NULL -> A` on `'standalone'`/`'legacy_unknown'`, `NULL -> D` on `'account'`/`'legacy_unknown'`, and simultaneous `(A, D)` **FAIL**. **(b) `sessions`:** `A -> NULL` (`origin='account'`) **PASS** (`origin_scope` unchanged); `D -> NULL` (`origin!='legacy_pre_v23'`) **PASS**; `A -> B`, `NULL -> A`, `D1 -> D2`, `NULL -> D`, and changing `origin_scope` **FAIL**. **(c) `game_runs`:** `A -> NULL` & `D -> NULL` **PASS**; `A -> B`, `NULL -> A`, `D1 -> D2`, `NULL -> D` **FAIL**. **(d) `game_platform_playtime`:** `A -> NULL` & `D -> NULL` **PASS**; `A -> B`, `NULL -> A`, `D1 -> D2`, `NULL -> D` **FAIL**. **(e) `achievement_unlocks`:** `D -> NULL` **PASS**; `D1 -> D2` & `NULL -> D` **FAIL**. |
| `test_multi_lineage_standalone_device_detachment` **(Correction 3)** **[SQLite Direct]** | Under `PRAGMA foreign_keys = ON`, verify all 5 `detach_standalone` save cases end-to-end with 0 `UNIQUE`/`CHECK`/`FK` errors and `PRAGMA foreign_key_check == []`: **(1)** 1 active save row → preserved as Branch C (`device_id IS NULL, superseded_at = t_detach, lineage_id` intact); **(2)** 1 active + 2 superseded rows (`seq 1, 2, 3`) → all 3 survive as distinct Branch C rows with 0 key collapse; **(3)** multiple lineages including `lin_1` shared with surviving `D2` → `D`'s detached row retains `lin_1` and stays linked with `D2`; **(4)** existing Branch A legacy/unknown-device save row `(G, 'save', NULL, NULL, NULL, NULL)` → coexists with detached Branch C rows with 0 collision; **(5)** `D_old` already detached `(G, 'lin_1', seq=1)` and now `D_new` detaches `(G, 'lin_1', seq=1)` + `(G, 'lin_2', seq=2)` → `seq_offset` shifts `D_new` to `seq 3, 4` cleanly without intra-update `save_seq` conflict or post-detach `identity` conflict; playtime calculation yields honest `14.0h – 28.0h` (never double-counting Q5 to `28.0h` exact). Also verify non-save `(G, 'shadps4', NULL, D)` colliding with existing `(G, 'shadps4', NULL, NULL)` blocks cleanly with `DetachmentCollisionError`. |
| `test_impact_digest_v2_complete_field_sensitivity` **(Correction 4)** | Mutating ANY audited column between report generation and `BEGIN IMMEDIATE` — explicitly including `accounts.created_at`, `accounts.last_synced_at`, `devices.created_at`, `devices.last_seen_at`, `achievements.(title, grade, pinned, platform, ownership_origin)`, `sessions.last_seen_at`, `game_platform_playtime.(first_observed_seconds, save_fingerprint, synced_at, lineage_seq)`, existing comparison rows (`device_id IS NULL` / cloud rows), `canonical_mode_flags`, or `detached_save_seq_reindexes` — changes `impact_digest_v2` SHA-256 and raises `StaleImpactReportError` with `ROLLBACK`. Confirm intentionally omitted non-dependencies (`sessions.pid`, `achievement_hints.hint_text`, cosmetic `achievements.icon_url`) do NOT spuriously invalidate reports. |
| `test_conservative_auto_fresh_all_13_readers` **(Correction 5)** | Verify all **13 built-in read-only save readers (12 game-specific parsers + 1 Generic Unencrypted Save-Flag Scanner)** default unmatched saves to `'uncertain'` (including copied low-playtime 0-achievement saves with fresh OS `ctime` and live progression), while only a direct connector emitting a verified `save_created` genesis event after recorded pre-session absence with no replacement/Tier 1 conflict qualifies for `'auto_fresh'`. |
| `test_achievement_events_immutability_sqlite_3491` **(Mandatory SQLite 3.49.1 Runtime Gate — `PROPOSED — NOT EXECUTED`)** **[SQLite Direct]** | On exact target SQLite 3.49.1 with `PRAGMA foreign_keys = ON`, `games` rows `1, 2`, `achievement_events` row `10` (`game_id = 1`) and row `11` (`game_id = NULL`): **Case 6.1** `DELETE FROM games WHERE id = 1` → MUST succeed with `row 10.game_id == NULL` and `PRAGMA foreign_key_check == []` *(if SQLite trigger ordering aborts this cascade, halt and apply Section 9.2 fail-closed fallback contract!)*. **Case 6.2** `UPDATE achievement_events SET game_id = 2 WHERE id = 10` (`1 -> 2`) → **FAILS**. **Case 6.3** `UPDATE achievement_events SET game_id = 2 WHERE id = 11` (`NULL -> 2`) → **FAILS**. **Case 6.4** `UPDATE achievement_events SET game_id = NULL WHERE id = 10` while `games(id=1)` exists → **FAILS**. **Case 6.5** `UPDATE` on any of `idempotency_key, event_type, source, payload, occurred_at, received_at` → **FAILS (`achievement_events_immutable_fields`)**. |
| `test_lower_bound_uncertain_overlapping_multiple_bases` & `test_multiple_uncertain_lineage_updates` | Counterexample (`B1=20h, B2=15h, U=22h`) → `35.0h – 57.0h` (never `37.0h`); multiple uncertain (`U1=22h, U2=18h` → `35.0h – 75.0h`; `U1=40h, U2=18h` → `40.0h – 93.0h`); all Baseline / Growth 1 / Growth 2 / Scenarios A–D match Section 6.3. |
| `test_achievement_ownership_origin_after_detach` **[SQLite Direct]** | Account `A` with `'platform_import'`, `'game_connector'`, `'tracker_auto'` → after `detach_account(A)`, `account_id = NULL`, `ownership_origin` stays `'account'`, none enter Standalone PC Archive; ambiguous v22 rows stay `'legacy_unknown'`. |
| `test_device_deletion_purge_fk_safe_workflow` **[SQLite Direct]** | `purge_standalone` under `PRAGMA foreign_keys = ON` with all 5 device-referencing tables populated succeeds with `PRAGMA foreign_key_check == []` and preserves `achievement_events` and surviving unlocks/sessions/runs. |
| `test_migration_023_sql_splitting_and_dry_run_validation` | Verifies token-aware multi-statement-per-line splitting, all 14 triggers inside one `BEGIN IMMEDIATE`, disposable `:memory:` v22 syntax/schema dry-run catching invalid complete SQL before touching real DB, and atomic rollback to v22. |
| `test_tier1_cross_device_fingerprint_matching`, `test_migrated_unknown_coverage_sessions_before_and_after_synced_at`, `test_backward_exact_cutoff_monotonicity`, `test_session_crossing_supersession_boundary`, `test_concurrent_save_scan_sequence_allocation`, `test_account_purge_event_dependencies`, `test_credential_cleanup_three_outcomes` | All preserved from Rev 9 with zero weakening of expected assertions. |

---

## 12. Correction Maps, Preservation Statement & Remaining Runtime-Only Assumptions

### 12.1 Rev 10 → Final Rev 11 Correction Map

| Rev 11 Correction | Changed Sections in Final Rev 11 | Summary of Change |
|---|---|---|
| **1. SQL statement splitter specification (`CASE ... END` vs. trigger `BEGIN ... END`)** | Sections 0.1, 10.2 | Formulated complete lexical + independent nesting specification for `split_sql_statements()` handling single/double/backtick/bracket quotes, `--` and `/* ... */` comments, semicolons inside protected constructs, multiple statements per line, independent `case_depth` vs. `trigger_block_depth`, fail-closed EOF/unterminated checks, 1-statement-per-item output, `sqlite3.complete_statement()` verification, and explicit separation of completeness vs. disposable `:memory:` syntax/schema validation. |
| **2. Concrete SQL splitter regression test** | Sections 0.1, 11 | Added `test_split_sql_statements_rev10_triggers_and_case_nesting` labeled **`PROPOSED — NOT EXECUTED`**, covering all 8 required verification criteria against the actual Rev 10/11 trigger definitions (including nested Gregorian `CASE ... END` expressions) and disposable `:memory:` execution. |
| **3. Standardized SQLite 3.49.1 runtime test identifier** | Sections 0.1, 9.2, 11, 12.3 | Standardized identifier everywhere to `test_achievement_events_immutability_sqlite_3491` (fixing the Section 9.2 cross-reference mismatch), preserving all 5 runtime requirements and the mandatory fail-closed fallback gate. |

### 12.2 Preservation Statement (Rev 10 Remainder Unchanged)
All remaining sections of Rev 10 — specifically **Sections 1, 2 (complete DDL, Gregorian `CHECK`s, all 14 triggers, Branch A/B/C save invariants, ownership transition matrix), 3, 4, 5, 6 (validated playtime bounds & worked examples), 7 (13-reader inventory & conservative `auto_fresh` policy), 8 (coverage watermarks & monotonicity), 9.1, 9.3 (`impact_digest_v2` framing & full 10-table audit), 9.4 (FK-safe & unique-index-safe lossless workflows), 10.1 (backups & kernel lockfile), and 10.3 (12-step atomic migration sequence)** — are preserved completely unchanged from Rev 10 with zero weakened invariants and zero architectural changes.

### 12.3 Remaining Runtime-Only Assumptions (Not Statically Proven; Require Implementation Execution)
1. **SQLite 3.49.1 `ON DELETE SET NULL` Trigger Execution Order (`achievement_events_game_id_guard`):** Whether SQLite 3.49.1 removes the parent `games` row before firing child `BEFORE UPDATE OF game_id` triggers during `ON DELETE SET NULL` is a runtime-only assumption — NOT proven by static reasoning. It MUST be verified directly by `test_achievement_events_immutability_sqlite_3491` (Cases 6.1–6.5) before shipping, with the fail-closed fallback contract in Section 9.2 if Case 6.1 aborts.
2. **SQLite 3.49.1 Multi-Row `UPDATE` Intermediate Uniqueness Behavior (`Step 7b` `seq_offset` Shift):** By design, `seq_offset >= MAX(max_seq_on_D, max_detached_seq)` maps `[1..k]` into a completely disjoint interval `[seq_offset+1 .. seq_offset+k]`, avoiding row-by-row uniqueness conflicts in any scan order; this MUST still be verified directly by `test_multi_lineage_standalone_device_detachment` on SQLite 3.49.1.
3. **Real-World Legacy v22 Databases With Malformed or Timezone-Naive Timestamps:** Migration Step 4 intentionally fails closed rather than guessing a timezone or date; an optional separate read-only diagnostic helper may be warranted if any historical database hits this condition.

### 12.4 Execution & Non-Modification Confirmation
- **No source code, SQL migration file, database (`PRAGMA user_version` remains `22`), configuration, dependency, or test file was created, modified, committed, pushed, or altered.**
- **No migration, SQL statement, or test was executed.** Every test in Section 11 remains **PROPOSED — NOT EXECUTED**.
