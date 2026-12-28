# Achievement Tracker — Schema v23 Proposal Revisions & Implementation Plan

Design-only specification archive and codebase-audited implementation plan for the **Universal Achievement Tracker** SQLite Schema v23 proposal.

## Documents (Latest First)

| Document | File | Notes |
|---|---|---|
| **Phase 0.3 User Decision Session Guide (Latest)** | [19-phase0-3-user-decision-session-guide.md](./19-phase0-3-user-decision-session-guide.md) | Plain-English interactive decision walkthrough for all 9 pending design decisions (A–I), 3 operational authorizations (OP-1 to OP-3), dependency map, Phase 1 reassessment, and copy-paste decision ballot |
| **Phase 0.2 Final Decision Review** | [18-phase0-2-final-decision-review.md](./18-phase0-2-final-decision-review.md) | Consolidated 9-item final decision packet (A–I), cross-decision consistency review (refining Nuance 2 to Option 2B & flagging Plan 11 Phase 3 vs. 4–5 caller ordering), Phase 1 ready-vs-blocked matrix, and updated `Achievement-tracker` publication status — all 9 items & Phase 1 pending |
| **Phase 0.1 Decision Resolution & Phase 1 Readiness** | [17-phase0-1-decision-resolution-and-phase1-readiness-report.md](./17-phase0-1-decision-resolution-and-phase1-readiness-report.md) | Complete 9-item decision register (Decisions A–D, Addenda B–C, Nuances 1–3), direct source-code verification (`db.py`, `backup.py`, `registry.py`, `events.py`, `credentials.py`, `paths.py`, 5 callers), Phase 1 per-file dependency & Windows test plan, and updated `Achievement-tracker` publication preflight — all decisions & Phase 1 pending |
| **Phase 0 Decision & Publication Readiness Report** | [16-phase0-decision-and-publication-readiness-report.md](./16-phase0-decision-and-publication-readiness-report.md) | Consolidated 6-item approval register, 3 nuance options, Addenda B/C verbatim proposals, Phase 1 checklist, and verified `Achievement-tracker` publication preflight (`NEW_UNPUBLISHED_IDENTITIES = []`, `release-portable.yml` tag-only trigger) — all approvals & Phase 1 pending |
| **Local/Remote Repo Reconciliation Audit** | [15-local-remote-repository-reconciliation-audit.md](./15-local-remote-repository-reconciliation-audit.md) | Read-only reconciliation audit of local `Achievement-tracker` (`74a04a5`, 151 commits, 149 ahead / 0 behind) vs. public GitHub (`e8ba636c`, 2 commits, 3 files), hygiene scan, doc alignment, and safe Options A–D (awaiting user decision) |
| **Phase 0 Final Decision Packet** | [14-schema-v23-phase0-final-decision-packet.md](./14-schema-v23-phase0-final-decision-packet.md) | Final Phase 0 Decision Packet (local/remote `Achievement-tracker` reconciliation `74a04a5` vs `e8ba636c`, live-verified 349-test baseline, 6-item approval register, 3-nuance register, Phase 1 readiness — all 6 items pending, Phase 1 not authorized) |
| **Phase 0 Closure & Phase 1 Readiness** | [13-schema-v23-phase0-closure-and-phase1-readiness.md](./13-schema-v23-phase0-closure-and-phase1-readiness.md) | Six-item approval register, 3 nuance assessments, Decision A 3-option attribution comparison, exact Phase 1 file/function/test checklist — all 6 items pending user approval, Phase 1 not yet authorized |
| **Phase 0 Decision Review** | [12-schema-v23-phase0-decision-review.md](./12-schema-v23-phase0-decision-review.md) | Phase 0 Decision Review (Decisions A–D, Rev 11 Addenda B & C, 9-dimension independent risk review, live-caller audit, Phase 1 preview — all 6 items pending explicit user approval) |
| **Implementation Plan** | [11-schema-v23-implementation-plan.md](./11-schema-v23-implementation-plan.md) | Codebase-audited Implementation Readiness & Execution Plan (Phases 0–9, recovery safety hardening, R1–R11 failure-injection matrix, Decisions A–D pending approval) |
| **Final Rev 11 (Authoritative Spec)** | [10-schema-v23-proposal-rev11.md](./10-schema-v23-proposal-rev11.md) | Final Rev 11 correction pass (SQL splitter independent `CASE ... END` vs. trigger `BEGIN ... END` nesting, concrete Rev 10/11 trigger splitter regression test, standardized `test_achievement_events_immutability_sqlite_3491`) |
| **Rev 10** | [09-schema-v23-proposal-rev10.md](./09-schema-v23-proposal-rev10.md) | Rev 10 correction pass (Gregorian SQL timestamps, ownership transition guards, lossless multi-lineage device detachment, full digest audit, 13-reader inventory, SQLite 3.49.1 trigger verification contract) |
| **Rev 9** | [08-schema-v23-proposal-rev9.md](./08-schema-v23-proposal-rev9.md) | Rev 9 addressing all 8 Rev 8 review findings |
| **Rev 8** | [07-schema-v23-proposal-rev8.md](./07-schema-v23-proposal-rev8.md) | Rev 8 technical corrections |
| **Rev 7** | [06-schema-v23-proposal-rev7.md](./06-schema-v23-proposal-rev7.md) | Rev 7 technical corrections |
| **Rev 6** | [05-schema-v23-proposal-rev6.md](./05-schema-v23-proposal-rev6.md) | Rev 6 technical corrections |
| **Rev 5** | [04-schema-v23-proposal-rev5.md](./04-schema-v23-proposal-rev5.md) | Rev 5 proposal (legacy session preservation & verified backups) |

> All files in this repository are **design and planning specifications only**. No source code, database files, or personal credentials are included.
