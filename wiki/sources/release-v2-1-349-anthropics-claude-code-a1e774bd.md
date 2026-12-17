---
fetched_at: &id001 2026-12-17
freshness_window_days: 365
image_count: 0
kind: source
last_updated: *id001
last_verified: *id001
sha256: a1e774bd9fee4b3c33515a10549ae1cbc865b745d64a1c9cf10e10c75b66fe6a
sources: []
title: Release v2.1.349 · anthropics/claude-code
topic: agentic-coding
url: https://github.com/anthropics/claude-code/releases/tag/v2.1.349
---

## Excerpts

> Added subscribing to events from MCP servers (opt-in beta on Pro, Max and Ultra). See https://code.claude.com/docs/en/mcp, and share feedback at https://github.com/anthropics/claude-code/issues

> Added Claude Platform, a built-in plugin that searches the Claude API docs as you build, on Pro, Max and Ultra in interactive terminal sessions; turn it off in `/plugin`

> Added a sign-in prompt when an MCP server or a claude.ai connector asks for authentication during a tool call

> Added `CLAUDE_CODE_WEB_SEARCH_MODEL` to choose the model that runs web searches and summarizes the results

> Changed the default limit on subagents running at once in a session from 20 to 64, or 32 with 4 GB of memory or less; set `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` to choose another

> Changed the sandbox's network prompt: a command to a site you haven't allowed now fails at once; a card asks after the turn. `Ctrl+X O` allows it this session, `Ctrl+X Y` always, and Claude retries

> Changed Claude's `git status`, `diff` and `log` to ask first, except in auto mode, where you trust only a folder inside the repository; trust its top folder, or use `--add-dir ~` if it's your home

> Fixed a resumed session sometimes running a command or edit again after Claude Code was killed or crashed in the middle of a reply: Claude is now told that it may have run already

> Fixed subagents being unable to stop the background agents they started

> Fixed subagents mixing up facts between web pages that they fetched at the same time

> Self-hosted runner: Changed (breaking) sessions without workspace trust to ignore a repository's agent named like a built-in one, such as `Explore`, along with its tool and turn limits; rename it