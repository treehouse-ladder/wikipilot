---
fetched_at: &id001 2026-12-08
freshness_window_days: 365
image_count: 0
kind: source
last_updated: *id001
last_verified: *id001
sha256: 03ca4b746f60414a380c9c85c195233e0a8fe2d6244036189e2b7609325443fb
sources: []
title: Release v2.1.339 · anthropics/claude-code
topic: agentic-coding
url: https://github.com/anthropics/claude-code/releases/tag/v2.1.339
---

## Excerpts

> Added Remote Control, /background and /fork to Code Mode. Added a warning that auto mode's built-in safety check is ending, in sessions that connect to Anthropic directly or through a gateway and don't get the server-side check that replaces it. Changed auto mode to ask you in more cases, instead of refusing, when its safety check can't run. Improved subagent launches: Claude is now less likely to pick a costlier model than your session's without being asked. Fixed worktrees being removed although work had just been saved in them, a workflow was running in them, or the session was launched in them. Added Haiku 5.5 to /model on Bedrock, Vertex and Foundry.