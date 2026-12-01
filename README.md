# Germany Master's Programmes — DAAD Catalogue

A data project to collect, preserve, verify and export **every Master's programme listed in the DAAD programme database for Germany**, across all disciplines. Not a web application.

**Primary discovery source:** DAAD  
**Secondary verification:** official university/programme websites  
**Output:** `data/exports/Germany_All_Masters_Programmes_DAAD.xlsx` — one programme per row, in the 47-column `Catalogue` schema of the reference workbook, plus DAAD provenance columns. Unavailable information is left blank.

The reference (Glovels) workbook is used only for schema and formatting; its programme records are never collected, copied, matched or reused. See `docs/SOURCE_POLICY.md`.

> **Status:** documentation and DAAD source investigation done; collection prototype awaiting approval. DAAD's Master's filter showed 10,598 results on 2026-12-01, but no collection has run and no total is verified. No collection or workbook code exists yet. (Local folder name `Germany-MBA-Finder` is historical.)

## Workflow
1. Project setup and documentation
2. DAAD source investigation and collection-method validation
3. Complete DAAD Master's collection
4. Raw preservation, parsing, normalization, duplicate detection
5. Official university verification and missing-information review
6. Excel generation, formatting and quality validation

Details per stage (instructions, prompt, output, completion criteria): `docs/DATA_PIPELINE.md`.

## Repository layout (in use)

| Folder | Responsibility |
|---|---|
| `context/` | Overview, data sources, research strategy, Excel reference |
| `docs/` | PRD, source policy, tech stack, data dictionary (incl. Excel schema), pipeline/workflow, duplicate detection, roadmap, dev log; `research/` source investigations |
| `prompts/` | Reusable prompts: document generation and one per workflow stage (`prompts/workflow/`) |
| `scraper/daad/`, `scraper/universities/`, `scraper/common/` | Collectors and shared HTTP utilities |
| `scripts/` | Stage entry points (parse, normalize, verify, build workbook) |
| `tests/scraper/` | Parser and pipeline tests |
| `data/raw/` | Unmodified source captures — never edited |
| `data/processed/` | Parsed / normalized / verified records |
| `data/review/` | Duplicates, missing information, discrepancies |
| `data/exports/` | Final workbook |
| `data/logs/` | Run logs |

Web-application placeholders from the original scaffold (`backend/`, `frontend/`, `matching/`, `scraper/glovels/`, `tests/backend|frontend|matching/`) are not part of this repository's scope and are not committed.

Generated data under `data/` is git-ignored.

## Setup
Python 3.11+. Packages are installed per stage (`docs/TECH_STACK.md`); nothing is installed yet.

```bash
cp .env.example .env
python -m venv .venv
source .venv/Scripts/activate     # Windows Git Bash; .venv/bin/activate on macOS/Linux
```

Start with `AGENTS.md`, [PRD](docs/PRD.md), [source policy](docs/SOURCE_POLICY.md), [workflow](docs/DATA_PIPELINE.md), [data dictionary](docs/DATA_DICTIONARY.md) and [roadmap](docs/ROADMAP.md).
