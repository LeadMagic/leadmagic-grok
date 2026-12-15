---
name: leadmagic-tables
description: Builds, inspects, cleans, and enriches LeadMagic Tables through hosted MCP. Use when working with existing tables or more than 5 rows.
---
# LeadMagic Tables

Front-door skill for **LeadMagic Tables** (live GTM tables). Use Tables or bulk enrichment instead of single-row tool loops when working with more than 5 rows.

## Workflow

1. Resolve existing tables with `list_sheets` or create one with `create_sheet`. Call `get_sheet` for stable column keys (display names are not column keys), and inspect data with `get_sheet_stats` and paginated `read_sheet_rows`.
2. Add columns in one batch with `add_sheet_columns` (or configure AI/formula columns with `configure_sheet_column`), add rows with `add_sheet_rows`, and apply explicit user-authorized edits with `set_sheet_cells`. Preserve original columns unless asked to replace them.
3. Every paid `run_sheet_column` execution requires a quote and user approval: call without `confirmation_token` first (use `sample_size: 3` and `wait_seconds: 45` on large fills), show the scope and credit maximum, and repeat with the returned `confirmation_token` only after the user approves.
4. Track runs with `list_sheet_runs`, `get_sheet_run`, and `list_sheet_run_rows`, and re-read rows with `read_sheet_rows` before claiming completion. Use `list_sheet_column_fields` and `extract_sheet_json_field` to project nested output fields.
5. Do not delete rows (`delete_sheet_rows`) or columns (`delete_sheet_column`) without explicit authorization; use `restore_sheet_rows` / `restore_sheet_column` if needed.

## Output

Table name, row/column scope, quoted or verified run outcomes, and any unresolved rows or workspace limitations.
