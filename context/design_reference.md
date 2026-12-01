# Excel Design Reference

Generation prompt: `prompts/context/design_reference.prompt.md`.

- **Reference:** `glovels-catalogue-2026-12-01-DE.xlsx`, sheet `Catalogue` (provided by the user). Full schema and conventions: `docs/DATA_DICTIONARY.md` §1, §3.
- **Use:** column names, order, value conventions and one-programme-per-row layout. **Not** used: its programme records.
- **Keep:** 47 columns A–AU unchanged; lowercase headers; plain values; default font.
- **Add (requested):** frozen header row and AutoFilter; DAAD columns after AU; `About` and `Issues` sheets.
- **Avoid:** merged cells, colour coding that carries meaning, formulas in data cells, hidden columns.
- A website UI is out of scope for the current project.
