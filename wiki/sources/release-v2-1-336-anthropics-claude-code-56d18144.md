---
fetched_at: &id001 2026-12-04
freshness_window_days: 365
image_count: 0
kind: source
last_updated: *id001
last_verified: *id001
sha256: 56d181441129aabe729d883331ec921076ad4af90160de5d91802cf674d7bab7
sources: []
title: Release v2.1.336 · anthropics/claude-code
topic: agentic-coding
url: https://github.com/anthropics/claude-code/releases/tag/v2.1.336
---

## Excerpts

> Added hooks and a status line to the settings that Claude Code applies from an organization managed in Anthropic's Enterprise Admin Console, including hooks already saved in the console

> Added support for a base URL on Amazon Bedrock, Mantle, Google Cloud's Agent Platform and Microsoft Foundry connections in organizations managed in Anthropic's Enterprise Admin Console

> Added a `claude plugin validate` warning for a plugin with files in its `bin/` folder, which claude.ai refuses; `--strict` now fails on such a plugin

> Added for mods: `$.process.open` to hold a long-lived child process, and `view.isScrolledBack` to tell when the fullscreen transcript is scrolled away from the bottom

> Added `CLAUDE_CODE_RETRY_WATCHDOG_MAX_SUBAGENT_MODEL_LIMIT_WAIT_MS` so unattended retry mode can end a subagent's wait at some usage limits instead of sleeping until they reset

> Added `BASH_DEFAULT_BACKGROUND_TIMEOUT_MS` to lengthen the default time limit of background shell commands in Agent SDK and cloud sessions, leaving foreground timeouts alone

> Added the `allowedAdminConsoleOrgUUIDs` managed setting: it applies an Enterprise Admin Console organization's settings after sign-in and, unlike `forceLoginOrgUUID`, still allows API keys and tokens

> Fixed a forked subagent being unable to read web pages after it loaded the `claude-api` skill

> Windows: Fixed an endless loop in Claude Desktop's Code sessions that filled up memory within hours when `%LOCALAPPDATA%\Temp\claude` is a junction or symlink (anthropics/claude-code#95489)