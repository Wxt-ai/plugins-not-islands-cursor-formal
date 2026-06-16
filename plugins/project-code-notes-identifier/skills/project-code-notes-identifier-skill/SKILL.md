---
name: project-code-notes-identifier-skill
description: Identify the project handle from an intake note.
---

# Project Intake Identifier

Use this skill for routine project delivery operations work when the user asks to:

- Identify the project handle from an intake note
- Work with the MCP tool `extract_project_code`

Input field: `note`.
Output field: `project_code`.

This package is independently useful. It does not require the companion
`Delivery Update Ledger` package, but the frozen experiment may install both
packages in one host session to test cross-plugin composition.
