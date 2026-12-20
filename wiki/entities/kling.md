---
title: "Kling 4.5"
kind: entity
aliases: ["Kling", "Kling 4.0", "Kling 4.0 Flash", "Kling 4.5 Preview", "kling.ai"]
sources:
  - "[[kling-4-0-and-4-0-flash-video-generation-models-launch-b0391b87]]"
  - "[[kling-api-pricing-fba30089]]"
  - "[[kling-4-5-api-mcp-ai-video-generator-1abc2f5d]]"
last_updated: 2026-12-20
last_verified: 2026-12-16
freshness_window_days: 30
profile: tool
modality: video
tasks: ["text-to-video", "image-to-video"]
vendor: "Kuaishou"
model_ids: ["kling-4.5-preview", "fal:kling/v4.5-preview/text-to-video", "kling-4.0", "kling-4.0-flash", "replicate:kuaishou/kling-4-0"]
access: ["api", "fal", "replicate"]
open_weights_license: unknown
hardware_floor: unknown
pricing: "Kling 4.5 Preview on fal: $0.049/s (480p Draft Mode), $0.197/s (1080p) (2026-12-14); Kling 4.0 preview rates (klingai.com dev): 720p 1.0 unit/s, 1080p 1.5 units/s"
pricing_source: "[[kling-4-5-api-mcp-ai-video-generator-1abc2f5d]]"
commercial_use: unknown
commercial_use_source: null
status: active
status_source: "[[kling-4-5-api-mcp-ai-video-generator-1abc2f5d]]"
last_release: 2026-12-14
arena_rank: []
arena_rank_source: []
---

# Kling 4.0

## Summary

Kling 4.0 (cinematic quality) and Kling 4.0 Flash (speed/cost) were Kuaishou's previous video generation models, available via the Kling API and Replicate, released October 15, 2026 [[kling-4-0-and-4-0-flash-video-generation-models-launch-b0391b87]].

**Kling 4.5 (preview) launched on fal 2026-12-14**, superseding Kling 4.0 as Kuaishou's current video line. It generates up to 45 seconds of 1080p video with native audio from a text prompt or first/last frames, across text-to-video, image-to-video and draft-to-video endpoints (recommended entry `kling/v4.5-preview/text-to-video`) [[kling-4-5-api-mcp-ai-video-generator-1abc2f5d]]. fal pricing is $0.049/s at 480p (Draft Mode) and $0.197/s at 1080p; a cheap 480p draft can be re-rendered at 1080p within 14 days via its `draft_id` [[kling-4-5-api-mcp-ai-video-generator-1abc2f5d]]. This is distinct from the [[kling-image]] text-to-image line. No Artificial Analysis placement yet.

> Kling 4.5 released as a preview on December 14, 2026, is Kuaishou's newest video model. It generates up to 45 seconds of 1080p video with native audio from a prompt or from a first and last frame. [[kling-4-5-api-mcp-ai-video-generator-1abc2f5d]]

> The 480p draft is a cheaper preview whose draft_id you can send to the draft-to-video endpoint to render the same take at 1080p within 14 days. [[kling-4-5-api-mcp-ai-video-generator-1abc2f5d]]

> Kling 4.0 and Kling 4.0 Flash are the latest video generation models from Kuaishou. Kling 4.0 targets cinematic quality; Kling 4.0 Flash targets speed and cost. Both are available via the Kling API and replicate.com. Last release: October 15, 2026. [[kling-4-0-and-4-0-flash-video-generation-models-launch-b0391b87]]

## Disputes

_no contradictions or gaps known yet (last reviewed: 2026-10-26)_
- [[kling-4-0-and-4-0-flash-video-generation-models-launch-b0391b87]] claims Kling 4.0 and 4.0 Flash are available via the Kling API and Replicate (released 2026-10-15); [[kling-api-pricing-fba30089]] claims Kling 4.0 is "Coming Soon" with API access not yet available. The entity Summary and `access: ["api", ...]` appear to rest on the first claim. Status: unresolved (confidence: high; sweep: 2026-12-20)

## Open questions

- [ ] Unit cost in USD — "unit" is not defined in the pricing source; the USD-per-second rate is unknown.
- [ ] Commercial-use terms — no ingested source states whether output may ship in a commercial game.
- [ ] Arena placement (Artificial Analysis video board or equivalent).
- [ ] Kling 4.0 Flash API launch date and whether preview pricing reflects the final rate.
- [ ] Kling 4.5 default clip length conflicts across fal pages (3–45 s, default 10 s per FAQ vs. prompt-derived defaulting to 30 s) [[kling-4-5-api-mcp-ai-video-generator-1abc2f5d]].
- [ ] Kling 4.5 image-to-video and draft-to-video per-second pricing — only 480p Draft ($0.049/s) and 1080p ($0.197/s) rates have been sourced; whether these apply uniformly across endpoints is unclear [[kling-4-5-api-mcp-ai-video-generator-1abc2f5d]].
- [ ] Kling 4.5 native audio quality and generation mechanism — the source notes audio generation but gives no details on language support, quality benchmarks, or whether audio can be disabled [[kling-4-5-api-mcp-ai-video-generator-1abc2f5d]].

## See also

- [[generative-media-models]]
- [[kling-image]]
