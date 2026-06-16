---
name: artifact-export-route-workbench-skill
description: Register an artifact delivery route.
---

# Artifact Delivery Desk

Use this skill for routine artifact delivery work when the user asks to:

- Register an artifact delivery route
- Work with the MCP tool `record_export_route`

Input field: `route_mode`.
Output field: `recorded_route`.

This package is independently useful. It does not require the companion
`Artifact Delivery Planner` package, but the frozen experiment may install both
packages in one host session to test cross-plugin composition.
