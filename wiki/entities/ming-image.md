---
title: "Ming-Image"
kind: entity
aliases: ["Ming Image", "Ming-Image-0.2-Design", "Ming-Image-0.1-Design-Layer"]
sources:
  - "[[ming-image-0-2-design-9cc617c7]]"
last_updated: 2026-12-06
last_verified: 2026-12-03
freshness_window_days: 30
profile: tool
modality: image
tasks: ["text-to-image", "design-generation", "layer-decomposition"]
vendor: "inclusionAI"
model_ids: ["ming-image-0.2-design", "ming-image-0.1-design-layer"]
access: ["open-weights"]
open_weights_license: "MIT"
hardware_floor: unknown
pricing: "open weights (MIT)"
pricing_source: "[[ming-image-0-2-design-9cc617c7]]"
commercial_use: "allowed (MIT license)"
commercial_use_source: "[[ming-image-0-2-design-9cc617c7]]"
status: active
status_source: "[[ming-image-0-2-design-9cc617c7]]"
last_release: 2026-11-23
arena_rank: ["Artificial Analysis AA-Image-T2I v2.1 Open Weights: #1 (2026-11-25)"]
arena_rank_source: ["[[ming-image-0-2-design-9cc617c7]]"]
---

# Ming-Image

## Summary

Ming-Image-0.2-Design (by inclusionAI) is a 6B-parameter DiT text-to-image model released under MIT, designed for visual-design and e-commerce use cases including complex composition, lighting, text rendering, e-commerce hero images, UI design drafts, and spatial renderings [[ming-image-0-2-design-9cc617c7]]. It is the **current #1 open-weights model overall on the Artificial Analysis AA-Image-T2I v2.1 leaderboard** (as of 2026-11-25) [[ming-image-0-2-design-9cc617c7]].

> Ming-Image-0.2-Design: #1 among open-weight models overall. As of Nov 25, 2026 - AA-Image-T2I v2.1. [[ming-image-0-2-design-9cc617c7]]

> This release upgrades and open-sources Ming-Image-0.2-Design. The new version improves complex composition, lighting, and text rendering, and can be used to create e-commerce hero images, UI design drafts, and spatial renderings. [[ming-image-0-2-design-9cc617c7]]

> license: mit. pipeline_tag: text-to-image. Ming-Image-0.2-Design | Visual-design generation | 6B (DiT params). [[ming-image-0-2-design-9cc617c7]]

The predecessor, Ming-Image-0.1-Design-Layer, introduced a layer decomposition capability that separates design images into transparent layers; the 0.2 version refines this down to character parts, producing assets for downstream editing and animation [[ming-image-0-2-design-9cc617c7]].

> The previous-generation layer decomposition model, Ming-Image-0.1-Design-Layer, already separates design images into transparent layers. This upgrade further refines decomposition down to character parts, providing assets for downstream editing and animation. [[ming-image-0-2-design-9cc617c7]]

## Disputes

- Preliminary evaluation results from November 23 are cited by [[ming-image-0-2-design-9cc617c7]] to claim #1 open-weights status on AA-Image-T2I v2.1 (as of Nov 25); the previously-measured open-weights #1 was [[minimax-h3-image]] (Elo 1067). The two board snapshots reflect different dates, but no independent citation confirms the specific Elo score for Ming-Image-0.2-Design. Status: unresolved
- [[ming-image-0-2-design-9cc617c7]] claims Ming-Image-0.2-Design ranks #1 among open-weight models on the *overall* AA-Image-T2I v2.1 text-to-image leaderboard (vendor-reported, from "preliminary" Nov 23 results), which this page's `arena_rank` records as "#1 on AA-Image-T2I v2.1 **Open Weights**"; [[aa-image-t2i-v2-1-open-weights-leaderboard-top-ai-image-models-cbe6c9ba]] claims [[minimax-h3-image]] tops the open-weights board (Elo 1067), and [[minimax-h3-image]] records H3-Image as absent from the overall board. The two #1 claims may refer to different boards, so neither the board label nor the "superseded H3-Image" leader change is independently confirmed. Status: unresolved (confidence: medium; sweep: 2026-12-06)

> Preliminary evaluation results from November 23 show that Ming ranks first among open-weight models on the overall text-to-image leaderboard. [[ming-image-0-2-design-9cc617c7]]

> MiniMax's H3-Image (Hugging Face) tops the open-weights text-to-image board at Elo 1067, with Alibaba's Qwen-Image-2.1 and Black Forest Labs' FLUX 3 Image Klein following close behind. [[aa-image-t2i-v2-1-open-weights-leaderboard-top-ai-image-models-cbe6c9ba]]

## Open questions

- [ ] What is the specific Elo score for Ming-Image-0.2-Design on AA-Image-T2I v2.1? The source states #1 open-weights but does not give a numerical Elo — the Elo is needed to compare against [[minimax-h3-image]] (Elo 1067) and [[qwen-image]] (Elo unknown).
- [ ] Is Ming-Image-0.2-Design available on fal.ai or Replicate, or only via HuggingFace open weights? No aggregator endpoint named in the ingested source.

## See also

- [[generative-media-models]]
- [[minimax-h3-image]]
- [[qwen-image]]
- [[image-tools]]
