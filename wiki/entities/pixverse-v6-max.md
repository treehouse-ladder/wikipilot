---
title: "PixVerse V6 Max"
kind: entity
profile: tool
modality: video
tasks: ["text-to-video", "image-to-video", "multi-clip-generation"]
vendor: "PixVerse"
model_ids: ["fal:pixverse/v6/max/image-to-video", "fal:pixverse/v6/max/text-to-video"]
access: ["fal", "api"]
open_weights_license: unknown
hardware_floor: unknown
pricing: "fal image-to-video: $0.054/s (360p) to $0.198/s (1080p) without audio, $0.081–$0.252/s with audio; multi-clip no surcharge; an 8-s 1080p clip with audio ~$2.016 (2026-12-16)"
pricing_source: "[[pixverse-v6-max-image-to-video-api-on-fal-ea541eaa]]"
commercial_use: unknown
commercial_use_source: null
status: active
status_source: "[[pixverse-v6-max-image-to-video-api-on-fal-ea541eaa]]"
last_release: unknown
arena_rank: []
arena_rank_source: []
aliases: ["PixVerse V6 Max", "PixVerse V6", "PixVerse"]
sources: ["[[pixverse-v6-max-image-to-video-api-on-fal-ea541eaa]]"]
last_updated: 2026-12-20
last_verified: 2026-12-16
freshness_window_days: 30
---

# PixVerse V6 Max

## Summary

**PixVerse V6 Max** is PixVerse's current flagship video model, reachable on fal with text-to-video and image-to-video endpoints that support optional audio and multi-clip generation [[pixverse-v6-max-image-to-video-api-on-fal-ea541eaa]]. It is the first PixVerse entity tracked on [[generative-media-models]].

> Generate videos from text with PixVerse V6 Max, with optional audio and multi-clip generation. [[pixverse-v6-max-image-to-video-api-on-fal-ea541eaa]]

On fal the image-to-video endpoint is billed per second of generated video, scaling with resolution and whether audio is generated: $0.054/s (360p) up to $0.198/s (1080p) without audio, and $0.081/s (360p) up to $0.252/s (1080p) with audio [[pixverse-v6-max-image-to-video-api-on-fal-ea541eaa]]. Multi-clip generation carries no additional surcharge; an 8-second 1080p clip with audio works out to roughly $2.016 [[pixverse-v6-max-image-to-video-api-on-fal-ea541eaa]].

> For 360p, your request will cost $0.054 per second without audio and $0.081 with audio; for 540p, $0.081 without audio and $0.099 with audio; for 720p, $0.099 without audio and $0.135 with audio; and for 1080p, $0.198 without audio and $0.252 with audio. [[pixverse-v6-max-image-to-video-api-on-fal-ea541eaa]]

> Multi-clip generation has no additional surcharge. An 8-second 1080p video with audio costs $2.016. [[pixverse-v6-max-image-to-video-api-on-fal-ea541eaa]]

## Disputes

_no contradictions or gaps known yet (last reviewed: 2026-12-16)_
- [[pixverse-v6-max]] frontmatter claims access includes a direct vendor `api` (`access: ["fal", "api"]`); [[generative-media-models]] claims PixVerse V6 Max is currently fal-only with no direct API confirmed. The only cited source, [[pixverse-v6-max-image-to-video-api-on-fal-ea541eaa]], is a fal page and states no direct API, so `api` looks unsourced. Status: unresolved (confidence: low; sweep: 2026-12-20)

## Open questions

- [ ] What is PixVerse V6 Max's exact per-second text-to-video (as opposed to image-to-video) pricing on fal? Only the image-to-video rates are sourced; a fal explore listing shows a conflicting $0.009/s figure for the Max image-to-video entry that does not match the model page.
- [ ] What are PixVerse V6 Max's commercial-use / licensing terms for shipping generated video in a commercial game? Not stated in the ingested fal page.
- [ ] PixVerse V6 Max release date (`last_release` is `unknown`; the fal page marks it "New").
- [ ] Is PixVerse V6 Max on any Artificial Analysis video board (AA-Video-T2V / AA-Video-I2V)? No arena placement found yet.
- [ ] Does PixVerse offer a direct (non-fal) API, and at what price?

## See also

- [[generative-media-models]]
- [[video-tools]]
- [[kling]]
- [[happywan]]
