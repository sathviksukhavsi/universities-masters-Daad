# Data Dictionary

Status: v2 (2026-12-02). **Schema version: catalogue-v1** (47 reference columns + DAAD columns; change log at the end). Generation prompt: `prompts/docs/DATA_DICTIONARY.prompt.md`. No real records are shown.

## 1. Reference workbook
| | |
|---|---|
| File | `glovels-catalogue-2026-12-01-DE.xlsx` (provided by the user; kept outside the repo, not committed — it contains Glovels programme rows) |
| SHA-256 | `6230df4b8e2b9c6edf80cb8c2b2b82b048750c8f9d25f629b283899a9764721d` |
| Structure | One sheet `Catalogue`; header in row 1; 47 columns A–AU; one programme per row |
| Formatting | Default style only (Aptos Narrow 12); **no** AutoFilter, frozen panes, column widths, number formats, validation or tables |
| Conventions | Lowercase header names with spaces; lowercase enum values (`yes`/`no`, `master`, `winter`/`summer`, `none`); `country code` = `DE`; dates as text `YYYY-MM-DD`; numbers as numeric cells; lists comma-separated (`bachelor subjects`) or semicolon-separated (`tags`); unavailable = empty cell |

Only structure and conventions were read directly from the file; no Glovels records, links or identifiers are reproduced in this project.

Finalization checklist: [x] reference sheets and columns inspected · [x] column order preserved · [x] each column mapped to source and rule · [x] unsupported columns blank · [x] only necessary DAAD columns added · [x] schema version recorded · [ ] open mapping decisions (`field`, deadline applicant group, `id`) resolved after the prototype.

## 2. Master's classification
In scope = DAAD `Degree` class **Master** (`hec-degreeType=37`; 10,598 records on 2026-12-01). The 14 Master records typed "Undergraduate" are kept and flagged. Non-Master records are not collected. (Rule proposed in `docs/research/DAAD_INVESTIGATION.md`; awaiting approval.)

## 3. `Catalogue` sheet — columns 1–47 (reference order, unchanged)
Source: **D** = DAAD list/detail; **U** = official university page (verification); **—** = no source in this project → always blank. Values are only filled when the source states them.

| # | Column | Source | Rule |
|---|---|---|---|
| A | id | derived | Proposed `daad-<DAAD ID>` (open decision) |
| B | programme | D | DAAD title as published |
| C | university | D | DAAD institution name |
| D | short name | — | Blank unless a source gives an abbreviation |
| E | city | D | DAAD location |
| F | country code | D | `DE` |
| G | level | D | `master` |
| H | field | D | DAAD subject group label; mapping to reference vocabulary is an open decision |
| I | public university | D/U | `yes`/`no` only if the source states the funding type |
| J | application | — | Glovels-internal; blank |
| K | total tuition inr | — | Blank (no currency conversion) |
| L | budget band | — | Glovels-internal; blank |
| M | course url | D→U | DAAD "programme website"; confirmed on the university site |
| N | minimum cgpa | — | Blank |
| O | german gpa | U | Minimum German grade, only if officially stated |
| P | cgpa in force | — | Glovels-internal; blank |
| Q | fit score | — | Never computed (no applicant scoring); blank |
| R | intake 1 season | D | `winter` / `summer` |
| S | intake 1 deadline | D→U | `YYYY-MM-DD`; applicant group to be decided |
| T | intake 2 season | D | as R |
| U | intake 2 deadline | D→U | as S |
| V | on the site | — | Glovels-internal; blank |
| W | showcase | — | Glovels-internal; blank |
| X | showcase position | — | Glovels-internal; blank |
| Y | specialisation | D/U | Only if stated as a specialisation |
| Z | tuition eur per sem | D/U | Numeric EUR per semester, only if stated as a figure |
| AA | ielts min | U | Numeric, if stated |
| AB | toefl min | U | Numeric, if stated |
| AC | moi accepted | U | `yes`/`no`, if stated |
| AD | gre required | U | `yes`/`no`, if stated |
| AE | gre min | U | if stated |
| AF | german level | D/U | CEFR level or `none`, only if stated |
| AG | bachelor subjects | U | Comma-separated, as stated |
| AH | bachelor duration | U | Years, if stated |
| AI | work exp required | U | `yes`/`no`, if stated |
| AJ | work exp months | U | if stated |
| AK | papers required | U | if stated |
| AL | gre quant min | U | if stated |
| AM | gre verbal min | U | if stated |
| AN | gre awa min | U | if stated |
| AO | ects min | U | if stated |
| AP | restricted | D | DAAD admission mode: restricted → `yes`, open → `no`, else blank |
| AQ | top percent | U | if stated |
| AR | 3 year degree accepted | U | `yes`/`no`, if stated |
| AS | fee indicative | — | Blank (convention not defined for DAAD data) |
| AT | awarding body | U | Only for joint/partner degrees, if stated |
| AU | tags | — | Glovels-internal; blank |

## 4. DAAD-specific columns (appended after AU) and supporting sheets
| Column | Content |
|---|---|
| daad id | DAAD programme ID (e.g. `w…`/`g…` prefix) |
| daad url | DAAD detail page URL |
| daad degree | Specific degree name (e.g. "Master of Science") |
| daad programme type | `graduate` / `undergraduate` (flag for review) |
| teaching language | DAAD main language(s) of instruction |
| study mode | DAAD study mode(s) |
| standard period of study | Semesters, as stated |
| deadlines text | DAAD deadline text for all applicant groups, unchanged |
| tuition text | DAAD tuition text, unchanged |
| collected at | UTC timestamp |
| collection run id | Raw snapshot run |
| verification status | `unverified` / `verified` / `discrepancy` / `not_found` |
| verified at | Date of check |
| verification url | Page used |
| duplicate group | ID shared by suspected duplicates; blank if none |
| data notes | Discrepancies, parse problems |

Supporting sheets: `About` (run IDs, collection dates, DAAD reported count vs rows, column notes) and `Issues` (inaccessible records, duplicates, missing information). Contact persons and e-mail addresses are never included.

## 5. Processed record (internal, `data/processed/`)
JSON Lines, one record per DAAD ID, with three value layers per fact: `<field>_raw` (DAAD/university text), `<field>` (normalized), `<field>_verified` (+ `verification_url`, `verified_at`). Metadata: `daad_id`, `daad_url`, `collected_at`, `collection_run_id`, `raw_record_ref` (file + SHA-256), `scope_status`, `duplicate_group`, `processing_errors`. Missing = `null`; conflicts kept with sources.

## 6. Missing data
Empty means no reliable value. Never use zero, N/A, free or "not required" unless the source explicitly says so. Internally, missing values carry a reason where known: `unavailable`, `inaccessible`, `ambiguous`, `conflicting`, `not_applicable`.

## Schema change log
- catalogue-v1 (2026-12-02): initial mapping from the reference workbook.
