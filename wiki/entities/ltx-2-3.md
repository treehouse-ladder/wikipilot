---
title: "LTX-2.3"
kind: entity
profile: tool
modality: video
tasks: ["text-to-video", "image-to-video", "audio-to-video", "video-extension", "video-retake", "native-audio"]
vendor: "Lightricks"
model_ids: []
access: ["fal", "open-weights"]
open_weights_license: "Apache-2.0"
hardware_floor: unknown
pricing: "fal text-to-video: $0.06/s (1080p), $0.12/s (1440p), $0.24/s (2160p/4K); audio-to-video, extend, retake $0.10/s (2026-12-08)"
pricing_source: "[[ltx-2-3-open-source-video-generation-by-lightricks-11c20d31]]"
commercial_use: "allowed (Apache 2.0, incl. fine-tuning) (2026-12-08)"
commercial_use_source: "[[ltx-2-3-open-source-video-generation-by-lightricks-11c20d31]]"
status: active
status_source: "[[ltx-2-3-open-source-video-generation-by-lightricks-11c20d31]]"
last_release: unknown
arena_rank: []
arena_rank_source: []
aliases: ["LTX 2.3", "Lightricks LTX-2.3"]
sources: ["[[ltx-2-3-open-source-video-generation-by-lightricks-11c20d31]]"]
last_updated: 2026-12-08
last_verified: 2026-12-08
freshness_window_days: 30
---

# LTX-2.3

## Summary

**LTX-2.3** is Lightricks' video generation model: it generates 4K video up to 20 seconds with native audio from text prompts, and is released under the Apache 2.0 license, which permits commercial use and fine-tuning [[ltx-2-3-open-source-video-generation-by-lightricks-11c20d31]]. That makes it one of the few cleanly game-shippable video generators in the roster.

> Lightricks' LTX-2.3 generates 4K video up to 20 seconds with native audio from text prompts. LTX-2.3 is released under the Apache 2.0 license, which permits commercial use and fine-tuning. [[ltx-2-3-open-source-video-generation-by-lightricks-11c20d31]]

On fal it is exposed as text-to-video, image-to-video, audio-to-video, extend-video and retake-video endpoints, with Fast variants for text-to-video and image-to-video. Text-to-video bills per second with no minimums — $0.06/s at 1080p, $0.12/s at 1440p, $0.24/s at 2160p (4K) — and audio-to-video, extend and retake are $0.10/s [[ltx-2-3-open-source-video-generation-by-lightricks-11c20d31]].

> Text-to-video pricing is pay-per-second with no minimums: $0.06/s at 1080p, $0.12/s at 1440p, and $0.24/s at 2160p (4K). Audio-to-video, extend-video, and retake-video are $0.10/s. [[ltx-2-3-open-source-video-generation-by-lightricks-11c20d31]]

## Disputes

_no contradictions or gaps known yet (last reviewed: 2026-12-08)_

## Open questions

- [ ] What hardware floor (VRAM) is required to run LTX-2.3 weights locally, and where are the weights hosted (Hugging Face repo id)?
- [ ] Is LTX-2.3 on any Artificial Analysis video board, and how does it compare to [[minimax-h3-max]] and [[seedance]]?
- [ ] Exact release date (`last_release` is `unknown`) and fal endpoint ids; pricing for the Fast variants and image-to-video is not stated.

## See also

- [[generative-media-models]]
- [[video-tools]]
- [[minimax-h3-max]]
- [[happywan]]
