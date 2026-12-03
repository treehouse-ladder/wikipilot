---
fetched_at: &id001 2026-12-03
freshness_window_days: 365
image_count: 0
kind: source
last_updated: *id001
last_verified: *id001
sha256: 9a218bb1562c959032e3aea3dcd6194ac8d4616e5bb37aad92d4c603ecba993b
sources: []
title: Release v2.1.334 · anthropics/claude-code
topic: agentic-coding
url: https://github.com/anthropics/claude-code/releases/tag/v2.1.334
---

## Excerpts

> Changed auto-compact's per-model auto setting to near 400K on most current 1M models, `-p` and SDK runs too (rolling out; on now with third-party providers or telemetry off); see `/autocompact`

> Fixed sessions with more than 4,096 skills resending the skill list and losing prompt cache on every resume

> Added `cacheWrite5m`, `cacheWrite1h` and, for Haiku 5.5, `longPrompt` to `modelPricing`, and `cache_write_5m`, `cache_write_1h`, `long_prompt` to gateway `pricing.overrides`; old keys still work

> Added a search box to `/model` when the list has more than 25 models, matching names and model IDs

> Added folder-level REVIEW.md support to `/code-review`: local reviews also follow REVIEW.md files in folders above a committed change

> Fixed subagents in Code Mode failing again in 2.1.333 with "Agent stalled" and losing their command when a script ran for more than 10 minutes

> Fixed Code Mode counting a script's tool calls toward the context size, which caused early compaction, and sending an image or PDF again after the API rejected it