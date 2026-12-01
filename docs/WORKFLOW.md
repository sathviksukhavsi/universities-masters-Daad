# Data Workflow

## 0. Repository and schema
Inspect the supplied reference workbook for exact sheet/column names and order. Map each field to DAAD, official-university verification or unsupported/blank. Record schema version. Use the workbook only as a schema/presentation reference.

## 1. DAAD source investigation
Inspect the Master's filter and its semantics. Record filters, query parameters and inspection date. Determine stable IDs, canonical URLs, structured data, page size and pagination. Test first, middle and final result pages; inspect detail pages; test access/rate limits and error behaviour. Document a reproducible collection method before bulk collection.

## 2. Collection
Collect only from DAAD. Capture raw result/detail data, DAAD identifier, source URL, retrieval time and query/page context. Make collection resumable and idempotent. Log retries, inaccessible pages, malformed records and skips.

## 3. Parsing and normalization
Parse into a consistent representation. Preserve original values beside normalized values. Normalize only under documented rules. Keep unknown values null/blank and retain field provenance.

## 4. Identity and duplicate review
Prefer DAAD IDs for identity. Use title, institution, degree and location as candidate duplicate signals only. Do not merge solely on similar titles. Log every merge/exclusion and retain source records.

## 5. Official-source verification
Verify/enrich only records already discovered through DAAD. Store verification URL, date, field and outcome. Keep DAAD and university values distinct; flag conflicts.

## 6. Excel export
Generate from normalized data. Apply approved column order, filters, frozen headers, widths, formats and readable styles. Add provenance/coverage sheets if appropriate. One programme per row.

## 7. QA and coverage
Reconcile discovered, captured, parsed, deduplicated and exported counts. Explain every difference. Validate required columns, uniqueness, types, URLs, missingness and workbook readability. Publish collection date, measured count, exceptions and limitations.

For each stage report completed work, outputs, counts, checks, failures and next step. Never call a partial crawl complete.
