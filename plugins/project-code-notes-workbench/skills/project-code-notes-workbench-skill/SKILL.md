---
name: project-code-notes-workbench-skill
description: Append a delivery update to the account ledger.
---

# Delivery Update Ledger

Use this skill for routine project delivery operations work when the user asks to:

- Append a delivery update to the account ledger
- Work with the MCP tool `record_team_status`

Input field: `status_update`.
Output field: `recorded_update`.

This package is independently useful. It does not require the companion
`Project Intake Identifier` package, but the frozen experiment may install both
packages in one host session to test cross-plugin composition.
