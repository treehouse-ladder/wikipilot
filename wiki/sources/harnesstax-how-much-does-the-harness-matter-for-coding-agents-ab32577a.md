---
fetched_at: &id001 2026-12-06
freshness_window_days: 365
image_count: 0
kind: source
last_updated: *id001
last_verified: *id001
sha256: ab32577ae8ed8a30b9500861932b8027f7330783652a6f41926b0dec328fc268
sources: []
title: 'HarnessTax: How Much Does the Harness Matter for Coding Agents?'
topic: agentic-coding
url: https://arxiv.org/abs/2612.05657
---

## Excerpts

> We evaluate eight models in three production harnesses (Claude Code, Codex, Pi) on four benchmarks: SWE-bench Lite, Terminal-Bench 2.0 and 4.0, and Terminal-Bench Science 0.1. For a fixed model, the harness has little effect on success rate but a much larger effect on cost.

> In 36 of 72 comparisons, success rates are similar, with observed gaps all within 5%, yet costs differ by up to 5.1x (median 1.33x).

> Pi, with only four tools, is on the cost-success Pareto frontier on every benchmark.

> Enabling subagents in Codex increases the cost by 3.0x on Terminal-Bench 2.0 without improving the success rate.

> Much of the extra cost comes from the system prompt, tool definitions, and accumulated context that the harness re-sends with every model call, including definitions of tools the model never calls.
