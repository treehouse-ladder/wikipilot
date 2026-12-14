---
fetched_at: &id001 2026-12-14
freshness_window_days: 365
image_count: 0
kind: source
last_updated: *id001
last_verified: *id001
sha256: 2e704767775667bc5bfcb6d9bd785bae3896cd0ec991ef8693228aa9fea00f85
sources: []
title: Release v2.1.346 · anthropics/claude-code
topic: agentic-coding
url: https://github.com/anthropics/claude-code/releases/tag/v2.1.346
---

## Excerpts

> Added `sandbox.allowNewRepositories` for macOS: with it on, sandboxed commands can clone or create git repositories inside your project

> Changed `claude mcp get` to hide secret header and environment values, such as `Authorization` tokens; scripts that read them now get `[REDACTED]`

> Changed results of background MCP tools over 50,000 characters to be saved to a file, to use less context; a tool can raise this with `anthropic/maxResultSizeChars`

> Linux: Changed (breaking) the sandbox to start your system's `bwrap` and `socat` even if others come first on `PATH`; managed `sandbox.bwrapPath` and `sandbox.socatPath` pick others

> Changed the sandbox on macOS and Linux to keep Claude Code's own program read-only; if your project installs Claude Code or the Agent SDK, run `npm ci` or update that package outside the sandbox

> Changed auto mode to check Claude's edits to scripts that your `PreToolUse` and `PermissionRequest` hooks run

> Linux: Fixed sandboxed commands silently losing what they write to a hidden `~/.ssh`, `~/.aws` or `~/.okta`; most such writes now fail with an error

> Added `OTEL_LOG_SYSTEM_PROMPTS`, which puts custom and appended system prompts on OpenTelemetry trace spans in terminal and SDK sessions; off by default

> Added `error.type`, request settings and tool names to OpenTelemetry spans. Failed turns now have the status error, so check dashboards and alerts that count it

> Fixed `cp` and `sed` asking for permission to edit files in skill, agent, command and `--plugin-dir` folders when they only read them

> Fixed subagents ending early, without a result, after they start a Monitor, and sometimes losing their task when they're resumed

> Fixed skills with `context: fork` reporting only success when their agent hit `maxTurns`, or when `general-purpose` ran because their agent wasn't loaded