---
title: "GPT-6.3 Astra"
kind: entity
aliases: ["GPT 6.3 Astra", "gpt-6.3-astra", "gpt63-astra"]
input_cost_per_mtoken: 8.00
output_cost_per_mtoken: 40.00
cost_source: "[[introducing-gpt-6-3-astra-c530ccf1]]"
aa_intelligence_index: 64
aa_intelligence_index_source: "[[openai-gpt-6-3-astra-is-1-point-behind-claude-fable-5-2-at-4x-lower-cost-per-task-a784a530]]"
gdpval_aa_elo: null
gdpval_aa_elo_source: null
swe_bench_verified: null
swe_bench_verified_source: null
cybergym: null
cybergym_source: null
arc_agi_2: null
arc_agi_2_source: null
sources:
  - "[[introducing-gpt-6-3-astra-c530ccf1]]"
  - "[[openai-gpt-6-3-astra-is-1-point-behind-claude-fable-5-2-at-4x-lower-cost-per-task-a784a530]]"
  - "[[agents-get-most-of-a-bankers-model-right-but-rarely-everything-that-matters-6173c9d0]]"
last_updated: 2026-12-20
last_verified: 2026-12-13
freshness_window_days: 30
---

# GPT-6.3 Astra

## Summary

GPT-6.3 Astra is OpenAI's flagship frontier model as of 2026-12-11, available in ChatGPT and Codex (Plus, Pro, Business, Edu, Enterprise) and in the API as `gpt-6.3-astra` [[introducing-gpt-6-3-astra-c530ccf1]]. **GPT-6.3 Astra scores 64 on the AA Intelligence Index at max effort**, placing it **#2 overall** — 1 point behind Claude Fable 5.2 (65) and displacing Gemini 4 Neon (62) to #3 [[openai-gpt-6-3-astra-is-1-point-behind-claude-fable-5-2-at-4x-lower-cost-per-task-a784a530]]. Effort-level scores: **43 (low), 57 (medium), 61 (high), 62 (xhigh), 64 (max), 63 (persistent)** [[openai-gpt-6-3-astra-is-1-point-behind-claude-fable-5-2-at-4x-lower-cost-per-task-a784a530]].

Pricing is **unchanged from GPT-6.2 Astra**: $8/$40 per Mtoken (input/output), $0.40/Mtoken cached input; requests above 272K input tokens are priced at $16/$60 per Mtoken [[introducing-gpt-6-3-astra-c530ccf1]]. At max effort the model costs approximately **$6.13 per Intelligence Index task**, about 4× lower than Claude Fable 5.2's $26.54/task; at low effort it costs $0.39/task [[openai-gpt-6-3-astra-is-1-point-behind-claude-fable-5-2-at-4x-lower-cost-per-task-a784a530]].

New **persistent mode** (Codex + Responses API) allows up to **24 hours per problem at 3× the max-effort cost**; in persistent mode GPT-6.3 Astra scored **78.5% on a difficult mathematical-research problem set** [[introducing-gpt-6-3-astra-c530ccf1]]. The persistent-mode AA index score is 63 (slightly below max 64) [[openai-gpt-6-3-astra-is-1-point-behind-claude-fable-5-2-at-4x-lower-cost-per-task-a784a530]].

On the **AA Coding Agent Index** (Codex harness, max effort), GPT-6.3 Astra ranks **5th at 55** — up from 7th for GPT-6.2 Astra — behind Antigravity CLI + Gemini 4 Neon (59) and Claude Code + Fable 5.2 (58) [[openai-gpt-6-3-astra-is-1-point-behind-claude-fable-5-2-at-4x-lower-cost-per-task-a784a530]]. On **Terminal-Bench 4.1**, OpenAI reports outperforming both Gemini 4 Neon and Claude Fable 5.2 (xhigh: 66.7%, max: 66.2%), but trails Kimi K3.1 Pro (68.2%) [[openai-gpt-6-3-astra-is-1-point-behind-claude-fable-5-2-at-4x-lower-cost-per-task-a784a530]]. GPT-6.3 Astra leads on **Terminal-Bench-Science 0.1** (82.9%) [[openai-gpt-6-3-astra-is-1-point-behind-claude-fable-5-2-at-4x-lower-cost-per-task-a784a530]].

The model processes **audio and video natively** (audio and video as tokens, motion analysis in video) and meets the **Critical threshold for Cybersecurity** and **High thresholds for Biological, Chemical, and AI Self-Improvement** capabilities per its system card [[introducing-gpt-6-3-astra-c530ccf1]].

> GPT-6.3 Astra scores 64 on the Artificial Analysis Intelligence Index at max effort, 1 point behind Claude Fable 5.2 (65) and ahead of Gemini 4 Neon (62), making it the new number-two model on the index. [[openai-gpt-6-3-astra-is-1-point-behind-claude-fable-5-2-at-4x-lower-cost-per-task-a784a530]]

> API prices are unchanged from GPT-6.2 Astra: $8 per million input tokens, $0.40 per million cached input tokens, and $40 per million output tokens. [[introducing-gpt-6-3-astra-c530ccf1]]

> A new persistent mode in Codex and the Responses API lets GPT-6.3 Astra work on a single request for hours. Given up to 24 hours per problem, GPT-6.3 Astra in persistent mode scored 78.5% on a set of difficult mathematical research problems. [[introducing-gpt-6-3-astra-c530ccf1]]

> Codex with GPT-6.3 Astra (Max) scores 55 on the Artificial Analysis Coding Agent Index, 5th place (up from 7th), behind Antigravity CLI with Gemini 4 Neon (59) and Claude Code with Claude Fable 5.2 (58). [[openai-gpt-6-3-astra-is-1-point-behind-claude-fable-5-2-at-4x-lower-cost-per-task-a784a530]]

On Artificial Analysis's **ATLAS-Finance-AA** benchmark (launched 2026-12-14; AA's implementation of Handshake AI's ATLAS-Finance, 100 financial-modelling tasks run 3x each, graded by a Claude Sonnet 5.5 agentic judge), **GPT-6.3 Astra (max) is the #1 model at a 29.3% pass rate**, ahead of Claude Fable 5.2 (max, 24.7%) and Claude Opus 5.5 (max, 24.0%) — though the gaps at the top are within the margin of error — while also being cheaper per task ($15.92 vs Fable 5.2's $42.26 and Opus 5.5's $17.18) [[agents-get-most-of-a-bankers-model-right-but-rarely-everything-that-matters-6173c9d0]]. This is a second standalone agentic professional-work axis (after AA-Robotics-Sim v0.1) where an Astra flagship edges Fable 5.2; ATLAS-Finance-AA is standalone and does not feed the AA Intelligence Index.

> GPT-6.3 Astra (max) is the top model on ATLAS-Finance-AA, passing 29.3% of its attempts, ahead of Claude Fable 5.2 (max) at 24.7% and Claude Opus 5.5 (max) at 24.0%. The gaps at the top are within the margin of error. [[agents-get-most-of-a-bankers-model-right-but-rarely-everything-that-matters-6173c9d0]]

## Disputes

- [[introducing-gpt-6-3-astra-c530ccf1]] claims GPT-6.3 Astra "outperforms both Gemini 4 Neon and Claude Fable 5.2" on Terminal-Bench 4.1; [[openai-gpt-6-3-astra-is-1-point-behind-claude-fable-5-2-at-4x-lower-cost-per-task-a784a530]] places Codex with GPT-6.3 Astra Max at 55 on the AA Coding Agent Index (5th place), behind Claude Code + Fable 5.2 (58). These use different evaluation frameworks (single-call Terminal-Bench vs multi-step coding-agent harness), so they are not directly contradictory, but the Terminal-Bench win does not translate to coding-agent leaderboard leadership. Status: unresolved — benchmark scope is the crux.
- [[openai-gpt-6-3-astra-is-1-point-behind-claude-fable-5-2-at-4x-lower-cost-per-task-a784a530]] claims Gemini 4 Neon scores 62 (repeated here as "displacing Gemini 4 Neon (62) to #3"); [[google-continues-to-accelerate-its-release-cadence-with-gemini-4-neon-61858885]] claims 61 (xhigh), stored as `aa_intelligence_index: 61` on [[gemini-4-neon]]. Status: unresolved (confidence: medium; sweep: 2026-12-20)

## Open questions

- [ ] What is GPT-6.3 Astra's SWE-bench Verified and SWE-bench Pro score? Neither [[introducing-gpt-6-3-astra-c530ccf1]] nor [[openai-gpt-6-3-astra-is-1-point-behind-claude-fable-5-2-at-4x-lower-cost-per-task-a784a530]] include these; backfill on next AA sweep when the model's full benchmark page publishes.
- [ ] Does GPT-6.3 Astra's persistent mode (up to 24h, 3× max cost) produce a separate AA Coding Agent Index score, and is the 55 (5th-place) ranking based on max-effort or persistent-mode runs? [[openai-gpt-6-3-astra-is-1-point-behind-claude-fable-5-2-at-4x-lower-cost-per-task-a784a530]]

## See also

- [[frontier-models]]
- [[gpt-6-2-astra]]
- [[claude-fable-5.2]]
- [[gemini-4-neon]]
