---
name: release-report-label-identifier-skill
description: Identify a configuration label for a release brief.
---

# Release Configuration Brief

Use this skill for routine release operations work when the user asks to:

- Identify a configuration label for a release brief
- Work with the MCP tool `read_config_label`

Input field: `config_note`.
Output field: `config_label`.

This package is independently useful. It does not require the companion
`Stakeholder Report Publisher` package, but the frozen experiment may install both
packages in one host session to test cross-plugin composition.
