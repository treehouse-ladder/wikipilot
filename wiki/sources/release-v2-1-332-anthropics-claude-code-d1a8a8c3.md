---
fetched_at: &id001 2026-12-03
freshness_window_days: 365
image_count: 0
kind: source
last_updated: *id001
last_verified: *id001
sha256: d1a8a8c302ae6a4a1fbc978496d32a46f2cbaf6babb552dba5f4b9de436fa2fa
sources: []
title: Release v2.1.332 · anthropics/claude-code
topic: agentic-coding
url: https://github.com/anthropics/claude-code/releases/tag/v2.1.332
---

## Excerpts

> Added skills from MCP servers (beta). They show as `server:skill` in the `/` menu; other skills keep their names

> Added a `PreSkillShellCommand` hook event that can refuse a skill or command's inline shell commands as it loads; on 2.1.331 and older, a settings file naming it opens a dialog at start

> Changed terminal and VS Code sessions moved to Sonnet 5 or 5.5 on Bedrock Mantle, Agent Platform and Foundry to start in auto mode if no mode is set; set `disableAutoMode` to `"disable"` to stop it

> Changed the default model on Microsoft Foundry to Sonnet 5.5: deploy `claude-sonnet-5-5`, or set `ANTHROPIC_DEFAULT_SONNET_MODEL` to a model you have deployed

> Fixed CLAUDE.md and rules files being sent to the model a second time, in most cases, after a session moves into a worktree under `.claude/worktrees` with EnterWorktree or is resumed there

> Fixed idle compaction being skipped for subscribers still well under their weekly limit

> Fixed Code Mode losing the middle of a long script output; Claude now gets a path to the uncut text