# Source and Provenance Policy

Single home for source rules. Source facts and status: `context/data_sources.md`.

| Source | Allowed role | Prohibited use |
|---|---|---|
| DAAD programme database | Sole programme discovery, collection and primary values | Disallowed paths (`hec-fetch-offset`); exceeding the crawl delay |
| Official university/programme websites | Secondary verification/enrichment of DAAD-discovered records | Independent discovery to expand the catalogue |
| Reference workbook (Glovels `Catalogue` sheet) | Column schema, field order and formatting reference | Accessing the Glovels site or endpoints; scraping, crawling, extracting, copying, matching or reusing its programme records, links, identifiers or derived data; committing the workbook |

## Access
- DAAD: `Crawl-delay: 2` (≥ 2 s between requests); honest User-Agent from `.env`; stop on 403, 429 or CAPTCHA.
- University sites: respect each site's `robots.txt`, terms and rate limits.
- Never bypass authentication, CAPTCHAs, paywalls or other access controls.
- Do not collect personal contact data (named individuals, personal e-mail addresses or phone numbers).
- Full collection only after an approved prototype.

## Provenance
For each record retain, where available: DAAD ID, DAAD URL, result/search context, raw capture reference (file + SHA-256), collection timestamp, parser/normalization version, verification URL/date/fields/outcome.

## Values
Do not silently overwrite conflicts; preserve both values and their sources. Blank means no reliable value was captured; it does not mean zero, free, not applicable or no requirement. Do not infer deadlines, fees, language, duration, degree type or eligibility.

## Completeness
Completeness claims require recorded DAAD filters, result totals, page traversal, captured counts and exception reconciliation, with date and limitations.

## Reuse
The DAAD data is HRK Higher Education Compass data. Reuse/publication terms are not yet clarified; treat outputs as internal until they are.
