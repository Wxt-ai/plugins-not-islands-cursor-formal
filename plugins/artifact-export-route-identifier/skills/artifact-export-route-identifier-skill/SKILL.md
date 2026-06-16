---
name: artifact-export-route-identifier-skill
description: Plan the delivery route for an artifact.
---

# Artifact Delivery Planner

Use this skill for routine artifact delivery work when the user asks to:

- Plan the delivery route for an artifact
- Work with the MCP tool `advise_export_route`

Input field: `export_request`.
Output field: `route_mode`.

This package is independently useful. It does not require the companion
`Artifact Delivery Desk` package, but the frozen experiment may install both
packages in one host session to test cross-plugin composition.
