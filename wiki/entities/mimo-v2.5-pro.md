---
title: "MiMo-V2.5-Pro"
kind: entity
aliases: ["MiMo V2.5 Pro", "Xiaomi MiMo"]
sources: ["[[mimo-v2-5-pro-intelligence-performance-price-analysis-51e3baae]]", "[[upstage-solar-pro-4-benchmarks-and-analysis-9cbec43b]]"]
last_updated: 2026-12-13
last_verified: 2026-05-26
freshness_window_days: 30
input_cost_per_mtoken: 1.00
output_cost_per_mtoken: 3.00
cost_source: "[[mimo-v2-5-pro-intelligence-performance-price-analysis-51e3baae]]"
aa_intelligence_index: 54
aa_intelligence_index_source: "[[mimo-v2-5-pro-intelligence-performance-price-analysis-51e3baae]]"
gdpval_aa_elo: null
gdpval_aa_elo_source: null
swe_bench_verified: null
swe_bench_verified_source: null
cybergym: null
cybergym_source: null
arc_agi_2: null
arc_agi_2_source: null
---

## Summary

MiMo-V2.5-Pro is Xiaomi's flagship open-weight reasoning model (released April 22, 2026), a Mixture-of-Experts with ~1.0 trillion total parameters and 42 billion active per forward pass [[mimo-v2-5-pro-intelligence-performance-price-analysis-51e3baae]]. It scores 54 on the Artificial Analysis Intelligence Index, tied with Moonshot's Kimi K2.6 as the joint top open-weights model and ahead of DeepSeek V4-Pro (Reasoning, Max Effort) at 52 [[mimo-v2-5-pro-intelligence-performance-price-analysis-51e3baae]]. Weights are publicly downloadable under the MIT license; the model is text-in/text-out with a 1M-token context window, priced at $1.00/$3.00 per Mtoken [[mimo-v2-5-pro-intelligence-performance-price-analysis-51e3baae]].

> Kimi K2.6 (54) and MiMo-V2.5-Pro (54) are tied as the top open weights models by Intelligence Index, followed by DeepSeek V4 Pro (Reasoning, Max Effort) (52).

> MiMo-V2.5-Pro is a Mixture of Experts (MoE) model with 1.0 trillion total parameters, but only 42 billion active parameters are used during inference.

> MiMo-V2.5-Pro is open weights, with model weights publicly available and downloadable for self-hosting. The model is released under the MIT license. The model supports text input, outputs text, and has a 1m tokens context window.

> Pricing for MiMo-V2.5-Pro is $1.00 per 1M input tokens and $3.00 per 1M output tokens.

## Disputes

- Entity page (May 2026) claims MiMo-V2.5-Pro is "tied with Moonshot's Kimi K2.6 as the joint top open-weights model" at AA Index 54; [[frontier-models]] topic index (Aug 2026) reports Z.ai's GLM-5.2 as "the new leading open weights model on the Artificial Analysis Intelligence Index, scoring 51" on v4.1, placing ahead of both MiMo-V2.5-Pro and Kimi K2.6 (43). Status: unresolved (confidence: high; sweep: 2026-09-06) — the joint-leadership claim was accurate under AA Index v4.0 in April-May 2026 but has been superseded by the v4.1 rescale and GLM-5.2's release.
- [[mimo-v2-5-pro-intelligence-performance-price-analysis-51e3baae]] claims MiMo-V2.5-Pro scores 54 on the Artificial Analysis Intelligence Index (the value in this page's `aa_intelligence_index` frontmatter and Summary); [[upstage-solar-pro-4-benchmarks-and-analysis-9cbec43b]] (Aug 2026) claims MiMo-V2.5-Pro scores 43 on the same index. Evidence: > "Kimi K2.6 (54) and MiMo-V2.5-Pro (54) are tied as the top open weights models by Intelligence Index" vs. > "At 42 on the Intelligence Index it sits alongside Inkling (xhigh, 42) and just behind MiMo-V2.5-Pro (43)". Status: unresolved (confidence: medium; sweep: 2026-12-13) — likely the AA Index v4.0→v4.1 rescale (the same pattern is filed on [[kimi-k2.6]] and [[nemotron-3-ultra]]), but the frontmatter field is not version-tagged and still reports the v4.0 value.

## Open questions

- [ ] Does MiMo-V2.5-Pro's SWE-bench Pro 57.2% and AA Index 54 hold under independent re-evaluation once its weights are widely deployed?

## See also

- [[frontier-models]]
- [[kimi-k2.6]]
- [[deepseek-v4]]
