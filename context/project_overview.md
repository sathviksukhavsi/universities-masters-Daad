# Project Overview

**Germany Master's Programmes — DAAD Catalogue** — compact context for AI agents. Rules: `AGENTS.md`; details: `docs/`.

| | |
|---|---|
| **Objective** | An Excel database of every Master's programme listed by DAAD for Germany |
| **Deliverable** | `data/exports/Germany_All_Masters_Programmes_DAAD.xlsx` (47-column Catalogue schema + DAAD source columns) |
| **Discovery** | DAAD only (`hec-degreeType=37`; 10,598 records on 2026-12-01) |
| **Verification** | Official university websites |
| **Format reference** | Glovels `Catalogue` workbook — structure only, no Glovels records |
| **Not in scope** | Website, API, database server, Glovels matching, personal applicant eligibility |

## Current stage
Stage 1 done; stage 2 investigation done, prototype awaiting approval. No code, no collected programme data beyond 20 investigation records.

## Key integrity rules
No invented values (blank instead); raw DAAD data preserved; raw / normalized / verified kept separate; IDs, URLs and timestamps on every row; duplicates flagged, not deleted; completeness proven by reconciliation, not assumed.
