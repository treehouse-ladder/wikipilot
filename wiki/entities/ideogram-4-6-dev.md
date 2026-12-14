---
title: "Ideogram 4.6 dev"
kind: entity
aliases: ["Ideogram 4.6", "ideogram-4.6-dev"]
sources:
  - "[[ideogram-4-6-dev-open-image-model-at-the-frontier-of-precise-editing-e8dd2d02]]"
last_updated: 2026-12-14
last_verified: 2026-12-14
freshness_window_days: 30
profile: tool
modality: image
tasks: ["image-editing", "text-to-image", "precise-editing"]
vendor: "Ideogram"
model_ids: ["ideogram-4.6-dev"]
access: ["open-weights"]
open_weights_license: "Ideogram 4.6 Non-Commercial (non-commercial + commercial for <US$1M revenue companies)"
hardware_floor: "14 GB VRAM (nf4); 21 GB (fp8); 38 GB (bf16 full precision)"
pricing: "open weights (free, non-commercial); commercial API pricing unknown (2026-12-14)"
pricing_source: null
commercial_use: "open-weights: non-commercial or commercial for companies with < US$1M annual revenue; API commercial terms unknown (2026-12-14)"
commercial_use_source: "[[ideogram-4-6-dev-open-image-model-at-the-frontier-of-precise-editing-e8dd2d02]]"
status: active
status_source: "[[ideogram-4-6-dev-open-image-model-at-the-frontier-of-precise-editing-e8dd2d02]]"
last_release: 2026-12-14
arena_rank: ["Rapidata Multi-step Image Edit leaderboard: #1 (2026-12-09)"]
arena_rank_source: ["[[ideogram-4-6-dev-open-image-model-at-the-frontier-of-precise-editing-e8dd2d02]]"]
---

# Ideogram 4.6 dev

## Summary

Ideogram 4.6 dev is an open-weight, 9.3B-parameter image editing and generation model from Ideogram, released 2026-12-14 on HuggingFace [[ideogram-4-6-dev-open-image-model-at-the-frontier-of-precise-editing-e8dd2d02]]. It is designed as a chain-edit tool: given an image and a description of one change (recolor an object, swap a material, restyle lettering, reimagine a scene), the model changes only what is asked and preserves the rest — enabling iterative refinement by using each output as the next edit's source [[ideogram-4-6-dev-open-image-model-at-the-frontier-of-precise-editing-e8dd2d02]].

**Weights and hardware:** bf16 full-precision at 38 GB; fp8 at 21 GB (single 24 GB GPU); nf4 at 14 GB [[ideogram-4-6-dev-open-image-model-at-the-frontier-of-precise-editing-e8dd2d02]].

**License:** Apache-2.0 for the code; the model weights are under the Ideogram 4.6 Non-Commercial license, which allows non-commercial use and commercial use by companies with annual revenue below US$1M [[ideogram-4-6-dev-open-image-model-at-the-frontier-of-precise-editing-e8dd2d02]].

**Arena rank:** #1 on Rapidata's Multi-step Image Edit leaderboard as of 2026-12-09, evaluated in Precise Edit mode at High Quality [[ideogram-4-6-dev-open-image-model-at-the-frontier-of-precise-editing-e8dd2d02]].

Distinct from [[ideogram]] (Ideogram 3.0), which is a closed commercial model focused on general text-to-image generation. Ideogram 4.6 dev is an open-weights editing-specialist model.

> "Ideogram 4.6 dev is an open-weight image editing and generation model from Ideogram, built for precise editing. Start with your image and describe one change: recolor an object, swap a material, restyle a product, revise the lettering, or reimagine the whole scene. The model changes what you ask for and keeps the rest." — [[ideogram-4-6-dev-open-image-model-at-the-frontier-of-precise-editing-e8dd2d02]]

> "The code in this repository is Apache-2.0; the weights are under a separate license that allows non-commercial use, plus commercial use by companies with less than US$1M in annual revenue." — [[ideogram-4-6-dev-open-image-model-at-the-frontier-of-precise-editing-e8dd2d02]]

> "Ideogram 4.6 ranks first on Rapidata's Multi-step Image Edit leaderboard, which compares models on a sequence of edits to the same image. The chart is the top of the overall leaderboard as of 9 December 2026. Ideogram 4.6 was evaluated in its Precise Edit mode at High Quality." — [[ideogram-4-6-dev-open-image-model-at-the-frontier-of-precise-editing-e8dd2d02]]

## Disputes

_no contradictions or gaps known yet (last reviewed: 2026-12-14)_

## Open questions

- [ ] Is there a commercial API endpoint for Ideogram 4.6 dev (beyond the open-weights repo), and if so, what are the pricing and commercial-use terms for companies above the US$1M revenue threshold?
- [ ] What is the architecture (diffusion-based? flow-matching?) underlying the precise editing capability — specifically how the "change what you ask, keep the rest" constraint is implemented?

## See also

- [[ideogram]] — Ideogram 3.0, the company's earlier closed commercial model
- [[generative-media-models]] — topic landing page
