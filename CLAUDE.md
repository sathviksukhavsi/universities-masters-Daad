# Claude Code Guide

Read `AGENTS.md` first, then `docs/PRD.md` and the relevant workflow/schema document.

## Mission
Build a reliable, reproducible dataset and Excel workbook of Master's programmes discovered through DAAD.

## Rules
- DAAD alone discovers and supplies programme records.
- Official university pages are for secondary verification/enrichment only.
- Glovels/reference workbook is schema and formatting reference only; do not access or reuse its programme records.
- Measure actual DAAD Master's results; never assume totals.
- Preserve raw data and provenance. Never fabricate values or silently discard records.
- One distinct programme per output row.
- Keep this Excel/data-pipeline focused. No web app or database unless explicitly requested.

## Execution
Inspect first; plan the smallest useful change; implement in testable stages; run checks; validate outputs; report changed files, checks and unresolved issues. Update documentation when decisions change.
