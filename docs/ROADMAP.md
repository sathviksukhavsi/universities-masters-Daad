# Roadmap

Milestones = workflow stages (`docs/DATA_PIPELINE.md`). One at a time; each needs approval before the next.

| # | Milestone | Status | Deliverables |
|---|---|---|---|
| 1 | Project setup and documentation | Done (2026-12-02; reconciled with GitHub `project-foundation`) | Structure, docs, source policy, prompts, Excel schema |
| 2 | DAAD investigation and collection-method validation | Investigation done (2026-12-01); prototype awaiting approval | `docs/research/DAAD_INVESTIGATION.md`; ≤ 40-record prototype, parsers, tests |
| 3 | Complete DAAD Master's collection | Not started | Full raw snapshot, reconciliation, failure list |
| 4 | Parsing, normalization, duplicate detection | Not started | Processed JSONL, duplicates and coverage reports |
| 5 | University verification and missing-information review | Not started | Verified values, review files |
| 6 | Excel generation and quality validation | Not started | `data/exports/Germany_All_Masters_Programmes_DAAD.xlsx` |

## Next actions
1. Approve the Master's rule (`hec-degreeType=37`) and the stage 2 prototype (installs: requests, beautifulsoup4, pytest).
2. Decide the open mapping questions (PRD §8).
3. Review and merge PR #1 (`project-foundation` → `main`) when satisfied.
