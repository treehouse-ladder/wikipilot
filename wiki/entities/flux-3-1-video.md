---
title: "FLUX 3.1 Video"
kind: entity
profile: tool
modality: video
tasks: ["reference-to-video", "text-to-video", "image-to-video"]
vendor: "Black Forest Labs"
model_ids: ["flux-3.1-video", "fal:blackforestlabs/flux-3.1/reference-to-video", "fal:blackforestlabs/flux-3.1/text-to-video", "fal:blackforestlabs/flux-3.1/image-to-video"]
access: ["api", "fal"]
open_weights_license: unknown
hardware_floor: unknown
pricing: "fal ref-to-video (quality) $0.13/s (720p) to $0.44/s (4K); text-to-video $0.12/s (720p) to $0.41/s (4K); 50% off until 2026-12-23 (2026-12-11)"
pricing_source: "[[flux-3-1-ai-video-generator-by-black-forest-labs-f9acaea9]]"
commercial_use: unknown
commercial_use_source: null
status: active
status_source: "[[flux-3-1-video-ranked-1-for-reference-to-video-10f6e7a7]]"
last_release: 2026-12-09
arena_rank: ["Design Arena Multimodal to Video: #1, Elo 1400 (2026-12-09, vendor-reported)", "Design Arena Multi-Image to Video: #1, Elo 1338 (2026-12-09, vendor-reported)"]
arena_rank_source: ["[[flux-3-1-video-ranked-1-for-reference-to-video-10f6e7a7]]", "[[flux-3-1-video-ranked-1-for-reference-to-video-10f6e7a7]]"]
aliases: ["FLUX 3.1 Video", "Flux 3.1 Video", "flux-3.1-video"]
sources: ["[[flux-3-1-video-ranked-1-for-reference-to-video-10f6e7a7]]", "[[flux-3-1-ai-video-generator-by-black-forest-labs-f9acaea9]]"]
last_updated: 2026-12-11
last_verified: 2026-12-11
freshness_window_days: 30
---

# FLUX 3.1 Video

## Summary

FLUX 3.1 Video is Black Forest Labs' reference-to-video generation model, launched 2026-12-09 [[flux-3-1-video-ranked-1-for-reference-to-video-10f6e7a7]]. It fuses up to 8 image, video and audio references in a single request and returns video with synchronized audio; output is MP4 at 24 fps, duration 5-20 whole seconds or 'auto', and references (including a clip sent as a video reference for editing) are not billed [[flux-3-1-video-ranked-1-for-reference-to-video-10f6e7a7]]. It is reachable on the BFL API and on fal with reference-to-video, text-to-video and image-to-video endpoints in quality and fast modes; fal reference-to-video (quality) is $0.13/s at 720p, $0.23/s at 1080p, $0.30/s at 1440p and $0.44/s at 4K, text-to-video runs $0.12/s (720p) to $0.41/s (4K), and a 50% launch discount runs through 2026-12-23 (then 25% off through 2027-01-06) [[flux-3-1-ai-video-generator-by-black-forest-labs-f9acaea9]]. BFL reports it debuting #1 on both of Design Arena's reference-to-video boards (Multimodal-to-Video Elo 1400, Multi-Image-to-Video Elo 1338) — a vendor-reported figure on a niche board, not an Artificial Analysis measured crown; the citable measured video leaders remain [[wan-3]] (AA-Video-T2V) and MAGI-2/[[seedance]] (AA-Video-I2V) [[flux-3-1-video-ranked-1-for-reference-to-video-10f6e7a7]]. It is a distinct entity from the image model FLUX 3.1 Image (tracked on [[flux]]) and from the fal-post-trained [[flux-3-max]].

> FLUX 3.1 Video is Black Forest Labs' reference-to-video model: it combines up to 8 images, video clips, and audio references in one request and returns video with synchronized audio. [[flux-3-1-video-ranked-1-for-reference-to-video-10f6e7a7]]

> FLUX 3.1 Video is available on fal with reference-to-video, text-to-video, and image-to-video endpoints in quality and fast modes. You pay per second of video, with no minimums and no subscription; reference images, clips, and audio are not billed, and every video comes with sound. [[flux-3-1-ai-video-generator-by-black-forest-labs-f9acaea9]]

## Disputes

_no contradictions or gaps known yet (last reviewed: 2026-12-11)_

## Open questions

- [ ] FLUX 3.1 Video's Design Arena #1 reference-to-video placements are vendor-reported (bfl.ai), not independently or AA-confirmed — seek an independent placement.
- [ ] FLUX 3.1 Video's commercial-use / licensing terms for shipping generated video in a commercial game are unstated; open-weights status is unconfirmed (appears closed/API-only).

## See also
- [[flux]]
- [[flux-3-max]]
- [[wan-3]]
- [[generative-media-models]]
