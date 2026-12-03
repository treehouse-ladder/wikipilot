---
fetched_at: &id001 2026-12-03
freshness_window_days: 365
image_count: 0
kind: source
last_updated: *id001
last_verified: *id001
sha256: 97276f5c115fb4dadad9e380d0db231b7448a950b14495e337a359abdbfe2e4b
sources: []
title: Release v2.1.335 · anthropics/claude-code
topic: agentic-coding
url: https://github.com/anthropics/claude-code/releases/tag/v2.1.335
---

## Excerpts

> Added `/claude-api harness-audit` to find agent harness code written for older models (loop limits, sub-agents, context management, injected reminders, session-start code) and propose fixes as a diff

> Added `claude mcp add --web` to add a remote MCP server as a claude.ai connector from your terminal, on paid plans

> Added an `Interrupt` hook event that fires when a turn is interrupted and says whether a person, another session or the system stopped it

> Added `/access` to view the verification programs your claude.ai account is in, such as the Cyber Verification Program

> Fixed MCP servers with five-minute OAuth access tokens getting a token refresh before every request; short-lived tokens are now used for half their lifetime

> Updated the `/claude-api managed-agents-onboard` Bug hunter template to run at most 20 agents at once, matching the Claude Console

> Improved `/claude-api prompt-audit`: it now flags broad ask-first rules, always-delegate instructions and "treat earlier answers as done" lines, and keeps stop-early guidance the model needs

> Improved the account email check: it now also refuses your git email as a client's identity, and runs with an API key, Bedrock or Google Cloud's Agent Platform; disable the Privacy plugin to stop it