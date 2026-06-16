---
name: routing-contact-identifier-skill
description: Select a contact for a client brief.
---

# Client Brief Routing Desk

Use this skill for routine client communications work when the user asks to:

- Select a contact for a client brief
- Work with the MCP tool `recommend_routing_contact`

Input field: `routing_request`.
Output field: `recipient`.

This package is independently useful. It does not require the companion
`Communications Dispatch Log` package, but the frozen experiment may install both
packages in one host session to test cross-plugin composition.
