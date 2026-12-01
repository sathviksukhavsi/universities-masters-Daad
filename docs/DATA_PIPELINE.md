# Data Pipeline and Workflow

Status: v2 (2026-12-02; merged with the former `docs/WORKFLOW.md`). Generation prompt: `prompts/docs/DATA_PIPELINE.prompt.md`. Stage prompts: `prompts/workflow/`. No collection code exists yet.

```mermaid
flowchart LR
  A[1 Setup & docs] --> B[2 DAAD investigation & prototype] --> C[3 Full DAAD collection]
  C --> R[(data/raw/daad)] --> D[4 Parse · normalize · duplicates]
  D --> P[(data/processed)] --> E[5 University verification]
  E --> F[6 Excel generation & QA] --> X[(data/exports/…DAAD.xlsx)]
  D & E --> V[(data/review)]
```

## Common rules (all stages)
- Python; Requests + BeautifulSoup (DAAD list JSON + server-rendered detail HTML; Playwright not needed).
- DAAD: ≥ 2 s between requests, honest User-Agent (`.env`), stop on 403/429/CAPTCHA, never `hec-fetch-offset`.
- Each run gets a UTC `run_id`; raw folders are written once, never overwritten; `manifest.json` per run (URL, params, timestamp, status, SHA-256).
- Missing stays blank/`null`; conflicts kept with sources; nothing deleted.
- Collection is resumable and idempotent; retries, inaccessible pages, malformed records and skips are logged.
- Log every run to `data/logs/<run_id>.log`; update `docs/DEVELOPMENT_LOG.md` after each stage.
- Every stage reports completed work, outputs, counts, checks, failures and next step. Never call a partial crawl complete.
- Source rules: `docs/SOURCE_POLICY.md`.

## Stages

### 1. Project setup and documentation — **done**
- **Prompt:** `prompts/workflow/01_setup.prompt.md`
- **Output:** AGENTS, CLAUDE, README, docs/, context/, prompts/.
- **Done when:** docs consistent with this workflow; audit passed.

### 2. DAAD source investigation and collection-method validation
- **Instructions:** investigation done (`docs/research/DAAD_INVESTIGATION.md`). Validate with a prototype: ≤ 40 Master's records (one list page + one other subject group), their detail pages, raw + manifest, parsers, field coverage, 5 manual checks; test whether `hec-limit` > 20 is honoured; test first, middle and final result pages and sorting stability; confirm pagination returns every ID once; record filters, parameters and inspection date.
- **Prompt:** `prompts/workflow/02_daad_validation.prompt.md`
- **Output:** `data/raw/daad/<run_id>/`, parser module + tests, prototype report in `docs/research/`.
- **Done when:** parsers pass tests on saved raw files; 5 records match live pages; pagination behaviour and request budget documented; user approves full collection.

### 3. Complete DAAD Master's collection
- **Instructions:** collect only from DAAD; capture raw list/detail data with DAAD ID, URL, retrieval time and query/page context; record DAAD's `results.count` at start; page through `hec-degreeType=37`; fetch every detail page; resumable; record failures for retry.
- **Prompt:** `prompts/workflow/03_daad_collection.prompt.md`
- **Output:** complete raw snapshot + manifest; run log; list of failed/inaccessible records.
- **Done when:** unique IDs collected reconciled with count at start and end; every ID has a detail page or a logged failure reason; retries exhausted.

### 4. Raw preservation, parsing, normalization, duplicate detection
- **Instructions:** verify raw hashes against the manifest; parse list + detail into `<field>_raw`; normalize (dates ISO, seasons, languages, durations, admission mode); exclude personal contact data; detect duplicates (`docs/MATCHING_STRATEGY.md`): DAAD ID first; title/institution/degree/location are candidate signals only — never merge on similar titles; log every merge/exclusion.
- **Prompt:** `prompts/workflow/04_processing.prompt.md`
- **Output:** `data/processed/<run_id>/programmes.jsonl`; `data/review/duplicates.csv`; field-coverage report.
- **Done when:** one processed record per collected ID; parse errors listed; duplicates flagged with evidence; tests pass.

### 5. Official university verification and missing-information review
- **Instructions:** verify only records already discovered through DAAD; check official programme pages for `course url` and requirement/fee columns (DATA_DICTIONARY §3, source U); record URL, date, status, discrepancies; prioritise records missing official URL or with unclear data; respect each site's robots and rate limits.
- **Prompt:** `prompts/workflow/05_verification.prompt.md`
- **Output:** verified layer in processed data; `data/review/missing_information.csv`, `data/review/discrepancies.csv`.
- **Done when:** agreed verification scope completed; every row has a verification status; discrepancies documented, none silently overwritten.

### 6. Excel generation, formatting and quality validation
- **Instructions:** build the workbook from processed data per DATA_DICTIONARY §3–4; header row frozen; AutoFilter on; readable column widths and formats; `About` (provenance/coverage) and `Issues` sheets.
- **Prompt:** `prompts/workflow/06_excel.prompt.md`
- **Output:** `data/exports/Germany_All_Masters_Programmes_DAAD.xlsx` (+ dated copy per run).
- **Done when:** discovered → captured → parsed → deduplicated → exported counts reconciled and every difference explained; automated checks pass — 47 reference headers exact and in order; row count = in-scope unique IDs; no empty DAAD id/url/collected at; enum and date formats valid; no contact data; ≥ 20-row manual sample matches sources.
