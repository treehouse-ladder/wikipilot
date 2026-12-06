---
title: "Nano Banana 2.1"
kind: entity
aliases: ["Nano Banana 2.1", "nano-banana-2.1", "Gemini 3.6 Flash Image"]
sources:
  - "[[nano-banana-2-1-model-card-google-deepmind-2783cdec]]"
  - "[[nano-banana-2-1-text-to-image-api-on-fal-76f8d675]]"
  - "[[introducing-flux-3-1-image-797f46c0]]"
last_updated: 2026-12-06
last_verified: 2026-11-10
freshness_window_days: 30
profile: tool
modality: image
tasks: ["text-to-image", "image-editing"]
vendor: "Google DeepMind"
model_ids: ["fal:google/nano-banana-2.1"]
access: ["api", "fal"]
open_weights_license: unknown
hardware_floor: unknown
pricing: "~$0.04/image at 1K, ~$0.06 at 2K, ~$0.13 at 4K resolution via fal (token-based: $35.294/M image output tokens) (2026-11-10)"
pricing_source: "[[nano-banana-2-1-text-to-image-api-on-fal-76f8d675]]"
commercial_use: unknown
commercial_use_source: null
status: active
status_source: "[[nano-banana-2-1-model-card-google-deepmind-2783cdec]]"
last_release: 2026-10-06
arena_rank: []
arena_rank_source: []
---

# Nano Banana 2.1

## Summary

Nano Banana 2.1 is Google DeepMind's image generation + editing model "based on Gemini 3.6 Flash" [[nano-banana-2-1-model-card-google-deepmind-2783cdec]]. Per the model card it "outperforms previous Nano Banana models to deliver better visual design, mask-based editing, subject consistency, and more natural-looking images" [[nano-banana-2-1-model-card-google-deepmind-2783cdec]]. It is a distinct model from [[nano-banana]] (Nano Banana 2 Lite = `gemini-3.1-flash-image`, built on Gemini 3.1 Flash) and from [[nano-banana-pro]] (Nano Banana Pro, built on Gemini 3 Pro); the DeepMind model-cards index lists Nano Banana 2.1 as updated 2026-10-06 [[nano-banana-2-1-model-card-google-deepmind-2783cdec]]. An Artificial Analysis snapshot places it at approximately Elo 1176 on AA-Image-T2I v2.1 and Elo 1152 on AA-Image-Editing v2.1 — below the current image leader GPT Image 2.5 Sunburst — but captures conflict and the exact standing needs confirmation against the live board [[nano-banana-2-1-model-card-google-deepmind-2783cdec]].

**Pricing on fal confirmed (2026-11-10).** Nano Banana 2.1 is available on fal as `google/nano-banana-2.1` (model id: `fal:google/nano-banana-2.1`). fal bills on a per-token basis: image output tokens cost $35.294/M. In practice, a 16:9 text-to-image output at medium thinking costs approximately $0.04 at 1K resolution, $0.06 at 2K, and $0.13 at 4K per image [[nano-banana-2-1-text-to-image-api-on-fal-76f8d675]]. Exact Gemini API model id and commercial-use terms remain unstated.

> Nano Banana 2.1 is available on fal (google/nano-banana-2.1). Through fal's API, billing is per token: 1.764 USD per million input tokens, 8.823 USD per million text and thinking output tokens, and 35.294 USD per million image output tokens. For one 16:9 text-to-image output with a short prompt at medium thinking, fal's billing came to about 0.0396 USD at 1K, 0.0593 USD at 2K, and 0.1335 USD at 4K per image. [[nano-banana-2-1-text-to-image-api-on-fal-76f8d675]]

> Nano Banana 2.1 is based on Gemini 3.6 Flash. [[nano-banana-2-1-model-card-google-deepmind-2783cdec]]

> It outperforms previous Nano Banana models to deliver better visual design, mask-based editing, subject consistency, and more natural-looking images. [[nano-banana-2-1-model-card-google-deepmind-2783cdec]]

**Ranked below FLUX 3.1 Image (2026-12-04).** Black Forest Labs reports that its new [[flux]] FLUX 3.1 Image scores above Nano Banana 2.1 in third-party Elo rankings (the specific board and snapshot are not named in the source) [[introducing-flux-3-1-image-797f46c0]].

> In third-party Elo rankings, FLUX 3.1 Image moves up 14 places from FLUX 3 Image and scores above Nano Banana 2.1. [[introducing-flux-3-1-image-797f46c0]]

## Disputes

_no contradictions or gaps known yet (last reviewed: 2026-11-10)_

- Page Summary (attributed to [[nano-banana-2-1-model-card-google-deepmind-2783cdec]]) claims GPT Image 2.5 Sunburst is "the current image leader" above Nano Banana 2.1; [[aa-image-editing-v2-1-leaderboard-top-ai-image-models-9069ca61]] (2026-11-10) claims GPT Image 2.6 Sunburst (max) leads both AA-Image-T2I v2.1 and AA-Image-Editing v2.1 and that GPT Image 2.5 variants now rank below the 2.6 models. The cited model-card source contains no Elo or leader statement. Status: unresolved (confidence: high; sweep: 2026-12-06)

> From page Summary: "below the current image leader GPT Image 2.5 Sunburst"

> GPT Image 2.6 Sunburst (max) currently leads AA-Image-T2I v2.1 with an Elo score of 1259, ahead of GPT Image 2.6 Flare (max) at 1228. [[aa-image-editing-v2-1-leaderboard-top-ai-image-models-9069ca61]]

> On AA-Image-Editing v2.1, GPT Image 2.6 Sunburst (max) leads with an Elo score of 1209, with GPT Image 2.6 Flare (max) following at 1206. GPT Image 2.5 variants now rank below the 2.6 models on both boards. [[aa-image-editing-v2-1-leaderboard-top-ai-image-models-9069ca61]]

## Open questions

- [ ] Exact Gemini API model id for Nano Banana 2.1 (`gemini-3.6-flash-image`?) — not stated in the ingested model card.
- [ ] Per-image pricing directly on the Gemini API (fal pricing confirmed 2026-11-10; Gemini API native pricing unknown).
- [ ] Commercial-use terms for shipping generated assets in a commercial game.
- [ ] Confirmed Artificial Analysis AA-Image-T2I / AA-Image-Editing Elo against a dated live snapshot (captures conflict: ~1176 T2I, ~1152 editing).

## See also

- [[generative-media-models]]
- [[nano-banana]]
- [[nano-banana-pro]]
- [[gpt-image]]
- [[flux]]
