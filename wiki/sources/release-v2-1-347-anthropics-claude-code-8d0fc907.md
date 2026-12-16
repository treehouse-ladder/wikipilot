---
fetched_at: &id001 2026-12-16
freshness_window_days: 365
image_count: 0
kind: source
last_updated: *id001
last_verified: *id001
sha256: 8d0fc907d526eb35d71b63d2cfa6fd6f81ebcd9566b23327bcede3a2b3aa46cd
sources: []
title: Release v2.1.347 · anthropics/claude-code
topic: agentic-coding
url: https://github.com/anthropics/claude-code/releases/tag/v2.1.347
---

## Excerpts

> Changed (breaking) Bash allow rules such as `Bash(rm *)` and `Bash(sed *)` to no longer cover those commands when `xargs` runs them: they now ask, or are refused in `claude -p`

> Added a check on macOS, Linux and WSL that refuses to `rm` your home folder, the whole disk or a top-level system folder, even in a script; not on self-hosted runners or with a temporary config folder

> Changed (breaking) Agent SDK apps and Claude Code GitHub Actions: read-only Bash commands with shell syntax, such as `$` or brackets, now need the app's permission or a `Bash` allow rule

> Fixed auto mode ignoring what you say when it decides what to allow: to a running subagent, in the terminal when you decline a prompt or plan, and, behind gateways, in answer to Claude's questions

> Fixed `WebFetch` allow rules not covering pages that Claude reads through a subagent: auto mode reviewed each one, and an `ask` rule for `Agent` made them ask, or fail in `claude -p`

> Added skills from MCP servers (beta) on Bedrock, Vertex, Foundry and other clouds, though not in `claude -p`, if an admin sets `disableDirectMcpSkills` to `false` in managed settings

> Added MCP tasks (long-running tool calls) in forks, in subagents in VS Code and Claude Desktop, and in both apps on Bedrock, Vertex and Foundry; `CLAUDE_CODE_DISABLE_MCP_TASKS=1` turns them off

> Fixed subagents being unable to write `.md` files whose names start with report, summary, findings or analysis

> Added `/eval-builder` (beta on paid Claude plans) to test `/code-review` on your past pull requests and see if a `REVIEW.md` change helps