---
fetched_at: &id001 2026-12-11
freshness_window_days: 365
image_count: 0
kind: source
last_updated: *id001
last_verified: *id001
sha256: 9383ff8e5d104f1ef5d32a7455a7579ddfd0016f4cb72c638978105e7817c633
sources: []
title: Release v2.1.345 · anthropics/claude-code
topic: agentic-coding
url: https://github.com/anthropics/claude-code/releases/tag/v2.1.345
---

## Excerpts

> Added a way to resume workflows that failed or that you stopped: press `p` in `/workflows`. Agents that had finished don't run again
> 
> Added automatic model switching for messages that safeguards flag as cryptanalysis: Fable 5.2 switches to Fable 5.1, and Opus 5.5 to Opus 5
> 
> Changed auto mode to ignore approvals from hooks of skills, commands and agents; hooks in your settings and plugins can still approve
> 
> Changed auto mode to check sandboxed Bash commands like any other: `sandbox.autoAllowBashIfSandboxed` no longer approves them, and an ask rule on all of `Bash` asks for them too
> 
> Added the managed setting `sandbox.allowManagedExcludedCommandsOnly`: with it, only admins can exclude commands from the sandbox
> 
> Changed plan mode: Claude now decides whether to use Explore and Plan agents, and suggests plan mode only when the right approach is unclear
> 
> Fixed subagents in a scheduled task getting the whole task and sometimes doing all of it
> 
> Fixed worktree sessions and subagents refusing ordinary Bash commands, such as loops and `source`
> 
> Changed `/release-notes` to `/changelog`, which shows what's new since your last update and can be searched; the old name still works