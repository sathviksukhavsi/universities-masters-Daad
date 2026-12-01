# DAAD Source Investigation

| | |
|---|---|
| **Date** | 2026-12-01 |
| **Source** | https://www.daad.de/en/studying-in-germany/universities/all-degree-programmes/ |
| **Method** | `robots.txt` checks; one read-only Chrome session (open Degree filter, select Master, open one detail page) with network logging; 4 API requests (1 full page of 20, 3 count-only with `hec-limit=1`, 2 s apart); DAAD imprint read |
| **Evidence** | `data/raw/daad/20261201T*_investigation/` (robots.txt, one JSON page, headers, manifest; git-ignored) |
| **Records stored** | 20 (single evidence page) |

## 1. Summary
- DAAD's finder shows the **HRK Higher Education Compass (Hochschulkompass)** dataset. Pages state: "These data have been kindly made available to the DAAD by the German Rectors' Conference."
- **Master's classification:** the `Degree` filter (`hec-degreeType`) has 11 mutually exclusive classes; **Master = id 37 = 10,598 programmes** of 22,606 total (2026-12-01).
- Listing data comes from a **public JSON endpoint** (CORS `*`) used by the page itself: `https://api.daad.de/api/ajax/hsk/list/en`. Detail pages are **server-rendered HTML**.
- **Recommended method:** JSON list endpoint for discovery + detail HTML for full fields, with Requests/BeautifulSoup, ≥ 2 s between requests. **Playwright is not needed.**
- **Open compliance point:** data is HRK's and DAAD states all content is copyright-protected; reuse/publication terms must be clarified before public release (collection for research is not blocked by robots.txt).

## 2. Master's classification
`Degree` options (counts, all programmes, 2026-12-01). The counts sum exactly to 22,606, so each programme has one class.

| id | Degree | Count | | id | Degree | Count |
|---|---|---|---|---|---|---|
| 24 | Bachelor | 10,269 | | — | Final examination | 67 |
| **37** | **Master** | **10,598** | | — | Magister | 53 |
| 8 | Church degree | 13 | | — | Extended qualification in music | 48 |
| — | Diplom | 152 | | — | Licence examination | 11 |
| — | Department examination | 2 | | — | Theological examination | 5 |
| — | State Examination | 1,388 | | | | |

(— = id not recorded in this check.)

Cross-check with `Programme Type` (`hec-degreeProgrammeType`: `g` Undergraduate, `w` Graduate; also the prefix of programme IDs, e.g. `w60835`, `g2098777`):

| Query | Count |
|---|---|
| Master + Graduate | 10,584 |
| Master + Undergraduate | **14** |
| All Graduate | 10,759 (→ 175 Graduate programmes with a non-Master degree) |

The detail page also gives the **specific degree name** (e.g. "Master of Arts") alongside the class "Master".

**Proposed rule:** in scope = `hec-degreeType=37`. The 14 Master/Undergraduate records are kept and flagged for review. Graduate non-Master programmes (175) are out of scope and not collected (could be collected later as reference).

## 3. Filters (from the API `filters` object)
| Filter | Parameter | Type | Options |
|---|---|---|---|
| Search | `hec-q` | autocomplete (`/api/ajax/hsk/autocomplete/en`) | — |
| Sort | `hec-s` | single select | 8 |
| Programme type | `hec-degreeProgrammeType` | checkbox | 2 (`g`, `w`) |
| Course of study | `hec-subjectGroup` | tree | 10 top-level groups |
| Degree | `hec-degreeType` | checkbox | 11 |
| Type of institution | `hec-institutionType` | checkbox | 6 |
| Institution | `hec-institution` | multi-select | 391 |
| Location | `hec-location` | tree | 16 states |
| Course language | `hec-teachingLanguage` | checkbox | 11 |
| Deadline group | `hec-deadlineId` | checkbox | 3 (Germans/inhabitants, EU, non-EU) |
| Admission deadline | `hec-deadline` | slider | 21 months |
| Admission mode | `hec-admissionMode` | checkbox | 5 |
| Admission semester | `hec-admissionTerm` | checkbox | 12 |
| Study mode | `hec-studyType` | checkbox | 9 |
| Standard period of study | `hec-duration` | slider | 16 |

UI analytics also reference an "international double degree" filter (not seen in the API `filters` list; unverified).

## 4. Pagination and totals
- `results.count` gives the total for any filter combination (Master: 10,598).
- Pagination: `hec-p` (page), `hec-offset`, `hec-limit` (default 20). `hec-limit=1` was honoured; **larger limits were not tested**.
- At 20 per page: 530 list requests for all Master's programmes (~18 min at 2 s).
- `robots.txt` disallows `*hec-fetch-offset=` on www.daad.de (do not use that parameter).

## 5. Fields available
**List item (JSON):** `id`, `headline` (title), `subline` (institution), `institutionTypeId`, `subjectGroups`, `fieldsOfStudy`, `areasOfStudy` (numeric IDs), detail `link.url`, logo, and card items: Degree, Standard Period of Study, Location, Study Mode, Deadlines (relative text, e.g. "14 days left").

**Detail page (HTML, observed on one programme):** degree name + class; study type (graduate); admission semester; area(s) of study; annotation (free text); admission mode; lecture period; application deadlines per group (Germans/inhabitants, EU, non-EU) with dates and notes (e.g. apply via uni-assist); tuition fee (free text); main language of instruction; programme website (official URL); contact blocks (advisory service, programme contact, international office).

## 6. Access and compliance
| Item | Finding |
|---|---|
| www.daad.de `robots.txt` | `Crawl-delay: 2`; listing/detail pages and `hsk` API not disallowed; `*hec-fetch-offset=`, `/en/suche.html` disallowed |
| api.daad.de `robots.txt` | 404 (none) |
| Bot blocking | None observed for a declared User-Agent (all requests 200) |
| CAPTCHA / login | None observed |
| DAAD imprint | "All contents of this website … are protected by copyright"; nothing on data reuse or automated access |
| Data owner | HRK (German Rectors' Conference). HRK imprint returned 503; terms not yet read |

## 7. Limitations and missing information
- **Rights:** HRK/DAAD terms for storing and republishing the data are unclear → must be resolved before any public release; a licensed HRK data feed may exist (unverified).
- **Undocumented API:** parameters and JSON shape may change without notice; parser tests and raw snapshots required.
- **Free-text fields:** tuition is often "please inform yourself…" with no amount; requirements and deadlines notes are prose.
- **Not observed as structured fields:** tuition amount/currency, semester contribution, language-test scores (IELTS/TOEFL), GMAT/GRE, work experience, ECTS prerequisites → must come from official university pages (or free text).
- **Relative deadlines** on cards ("14 days left") — use detail-page dates instead.
- **Taxonomy IDs** (`subjectGroups`, `fieldsOfStudy`, `areasOfStudy`) need a label lookup (from filter tree data).
- **Personal data:** contact blocks include named individuals and e-mail addresses — **do not collect**; keep only institutional office names/URLs if needed.
- **Detail-page cost:** ~10,600 pages ≈ 6 h at 2 s/request.
- Only one detail page inspected; field presence will vary.

## 8. Recommended small prototype (awaiting approval)
1. Requests-based client: User-Agent `GermanyMastersFinderBot/0.1`, ≥ 2 s delay, retries with backoff, stop on errors/403/429.
2. Fetch **one list page** (`hec-degreeType=37`, 20 items) **plus a second small slice from a different discipline** (e.g. one `hec-subjectGroup`) → ≤ 40 records.
3. Fetch the **detail HTML** for those ≤ 40 programmes.
4. Save all responses unmodified in `data/raw/daad/<run_id>/` with manifest (URLs, params, timestamps, status, SHA-256).
5. Parse into `<field>_raw` values for the DATA_DICTIONARY fields; exclude personal contact data.
6. Report field coverage per field, parsing errors, and a manual check of 5 records against the live pages.
7. Unit tests for list and detail parsers using the saved raw files.

Total: ≈ 42 requests, ~2 minutes. Packages needed: `requests`, `beautifulsoup4`, `pytest` (TECH_STACK: workflow stage 2).

## 9. Decisions needed
1. Approve the Master's rule (`hec-degreeType=37`; flag the 14 Undergraduate-typed records).
2. Approve the prototype above (and installing stage-1 packages).
3. Who contacts HRK/DAAD about data reuse and a possible licensed feed?
