---
fetched_at: &id001 2026-12-11
freshness_window_days: 365
image_count: 0
kind: source
last_updated: *id001
last_verified: *id001
sha256: 4c4af2f7b88d62ce61c9c14d869b4c2b6f27087d7a3fbc5a05ed037dc7fcfa50
sources: []
title: Release v2.1.341 · anthropics/claude-code
topic: agentic-coding
url: https://github.com/anthropics/claude-code/releases/tag/v2.1.341
---

## Excerpts

> Changed sandboxed commands to no longer read saved SSH, cloud and similar logins by default; allow one with `sandbox.filesystem.allowRead`, or all with `sandbox.credentials.preset` set to `"none"`
> 
> Added `customHeadersHelper`, a setting for a command that adds HTTP headers to model requests, for gateways that need a short-lived token
> 
> Changed auto mode to tell Claude to stop only the programs it started, unless you ask it to stop another
> 
> Windows: Changed Bash to refuse most commands whose backslashes a `PreToolUse` hook doubled. Remove such a hook: since 2.1.340 it isn't needed, and it can make `rm` delete the wrong files
> 
> Fixed finished subagents not getting your messages after you move a session to the background
> 
> Fixed the agents view forgetting your `/model`, `/effort` and `/fast` choices for new sessions after an update
> 
> Improved compaction speed: `/compact`, auto-compact and `/rewind` now write the summary directly, without a draft first