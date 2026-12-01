# Germany Master's Programmes — DAAD Catalogue

A data project to collect, preserve, verify and export the Master's programmes listed in the DAAD programme database.

**Primary discovery source:** DAAD  
**Secondary verification:** official university/programme websites  
**Output:** `data/exports/Germany_All_Masters_Programmes_DAAD.xlsx`

A reference workbook is used only for schema and formatting. Its programme records must not be collected, copied, matched or reused.

## Status
Planning and repository foundation. No DAAD records have been collected; the actual number of eligible Master's results has not yet been established.

## Workflow
1. Investigate DAAD filters, counts, pagination and detail pages.
2. Validate and document a reproducible collection method.
3. Collect and preserve raw DAAD records.
4. Parse, normalize and review duplicates.
5. Verify fields against official university sources.
6. Generate and validate the Excel workbook.

See [PRD](docs/PRD.md), [workflow](docs/WORKFLOW.md), [source policy](docs/SOURCE_POLICY.md) and [data dictionary](docs/DATA_DICTIONARY.md).
