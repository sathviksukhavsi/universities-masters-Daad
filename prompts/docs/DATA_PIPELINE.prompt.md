# Data Pipeline (generation prompt → `docs/DATA_PIPELINE.md`)

Read AGENTS.md, docs/PRD.md and docs/DATA_DICTIONARY.md. Create or refresh docs/DATA_PIPELINE.md.

Document the 6-stage workflow with a Mermaid diagram:
1. Project setup and documentation.
2. DAAD source investigation and collection-method validation.
3. Complete DAAD Master's collection.
4. Raw preservation, parsing, normalization and duplicate detection.
5. Official university verification and missing-information review.
6. Excel workbook generation, formatting and quality validation.

For each stage give: instructions, the stage prompt (`prompts/workflow/0N_*.prompt.md`), expected output (paths) and completion criteria.

Also state the common rules: Requests + BeautifulSoup (no Playwright for DAAD), crawl delay, run IDs and manifests, raw never overwritten, missing values blank, logs, completeness reconciliation.

Do not implement anything. Stop after writing.
