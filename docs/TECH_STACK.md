# Tech Stack

Status: v2 (2026-12-02). Generation prompt: `prompts/docs/TECH_STACK.prompt.md`. Nothing is installed yet.

## Principles
Free, local, few dependencies; plain Python scripts and files (JSON Lines/CSV) — no database server, API or frontend.

| Need | Tool | Install at stage |
|---|---|---|
| Language | Python 3.11+ (venv) | 2 |
| HTTP | Requests | 2 |
| HTML parsing | BeautifulSoup 4 | 2 |
| Tests | pytest | 2 |
| Record validation | Pydantic (optional; stdlib dataclasses first) | 4, only if needed |
| Duplicate similarity | stdlib `difflib`; RapidFuzz only if needed | 4 |
| Excel writing | openpyxl | 6 |
| Data profiling | Pandas (optional) | 4–6, only if needed |
| Version control | Git | 1 |

Not used: Playwright (DAAD needs no JavaScript rendering), PostgreSQL, FastAPI, Next.js, hosting.

## Data flow
`scraper/daad/` → `data/raw/daad/<run_id>/` → `scripts/` parse/normalize → `data/processed/` + `data/review/` → verification → `scripts/` workbook builder → `data/exports/`.

## Open decisions
- Whether Pydantic or Pandas are needed at all.
