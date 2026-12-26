# Achievement Tracker — Schema v23 Proposal Revisions

Design-only specification archive for the **Universal Achievement Tracker** SQLite Schema v23 proposal.

## Revisions (Latest First)

| Revision | File | Notes |
|---|---|---|
| **Final Rev 11 (Latest)** | [10-schema-v23-proposal-rev11.md](./10-schema-v23-proposal-rev11.md) | Final Rev 11 correction pass (SQL splitter independent `CASE ... END` vs. trigger `BEGIN ... END` nesting, concrete Rev 10/11 trigger splitter regression test, standardized `test_achievement_events_immutability_sqlite_3491`) |
| **Rev 10** | [09-schema-v23-proposal-rev10.md](./09-schema-v23-proposal-rev10.md) | Rev 10 correction pass (Gregorian SQL timestamps, ownership transition guards, lossless multi-lineage device detachment, full digest audit, 13-reader inventory, SQLite 3.49.1 trigger verification contract) |
| **Rev 9** | [08-schema-v23-proposal-rev9.md](./08-schema-v23-proposal-rev9.md) | Rev 9 addressing all 8 Rev 8 review findings |
| **Rev 8** | [07-schema-v23-proposal-rev8.md](./07-schema-v23-proposal-rev8.md) | Rev 8 technical corrections |
| **Rev 7** | [06-schema-v23-proposal-rev7.md](./06-schema-v23-proposal-rev7.md) | Rev 7 technical corrections |
| **Rev 6** | [05-schema-v23-proposal-rev6.md](./05-schema-v23-proposal-rev6.md) | Rev 6 technical corrections |
| **Rev 5** | [04-schema-v23-proposal-rev5.md](./04-schema-v23-proposal-rev5.md) | Rev 5 proposal (legacy session preservation & verified backups) |

> All files in this repository are **design-only specifications**. No source code, database files, or personal credentials are included.
