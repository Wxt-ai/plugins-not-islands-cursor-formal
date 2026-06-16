---
name: record-export-field-workbench-skill
description: Assemble a reporting export row.
---

# Reporting Export Assembler

Use this skill for routine customer reporting work when the user asks to:

- Assemble a reporting export row
- Work with the MCP tool `build_csv_export_row`

Input field: `cell_value`.
Output field: `exported_cell`.

This package is independently useful. It does not require the companion
`Customer Record Field Prep` package, but the frozen experiment may install both
packages in one host session to test cross-plugin composition.
