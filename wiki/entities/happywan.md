---
title: "HappyWan"
kind: entity
profile: tool
modality: video
tasks: ["text-to-video", "image-to-video", "reference-to-video", "video-edit", "video-extension"]
vendor: "Alibaba"
model_ids: []
access: ["fal"]
open_weights_license: "n/a"
hardware_floor: "n/a"
pricing: "HappyWan Prime text-to-video on fal: $0.068/s (480p), $0.14/s (720p), $0.28/s (1080p); 50% off launch week (2026-12-08)"
pricing_source: "[[happywan-ai-video-generator-by-alibaba-5bb81ab0]]"
commercial_use: unknown
commercial_use_source: null
status: active
status_source: "[[happywan-ai-video-generator-by-alibaba-5bb81ab0]]"
last_release: unknown
arena_rank: []
arena_rank_source: []
aliases: ["Wan 4.0", "Wan 4", "HappyWan Prime"]
sources: ["[[happywan-ai-video-generator-by-alibaba-5bb81ab0]]"]
last_updated: 2026-12-08
last_verified: 2026-12-08
freshness_window_days: 30
---

# HappyWan

## Summary

**HappyWan** (Wan 4.0) is Alibaba's 45-second AI video model, available on fal with text-to-video, image-to-video, and reference-to-video modes plus video edit and extension [[happywan-ai-video-generator-by-alibaba-5bb81ab0]]. It can generate up to 45 seconds of video in a single pass and handle up to 70 omni-modal references [[happywan-ai-video-generator-by-alibaba-5bb81ab0]]. It is the successor line to [[wan-3]] (Wan 3.0).

> HappyWan (Wan 4.0), Alibaba's 45-second AI video model, is available now on fal, with text-to-video, image-to-video, and reference-to-video plus video edit and extension. [[happywan-ai-video-generator-by-alibaba-5bb81ab0]]

> HappyWan can generate up to 45 seconds of video in a single pass and handle up to 70 omni-modal references. [[happywan-ai-video-generator-by-alibaba-5bb81ab0]]

HappyWan Prime text-to-video is billed per second on fal: $0.068/s at 480p, $0.14/s at 720p, $0.28/s at 1080p, with 50% off for the first seven days of launch and free videos for signed-in users [[happywan-ai-video-generator-by-alibaba-5bb81ab0]]. These per-second rates are identical to the Wan 3.0 Prime tier recorded on [[wan-3]].

> HappyWan Prime text-to-video pricing on fal is $0.068 per second at 480p, $0.14 per second at 720p, and $0.28 per second at 1080p. Launch-week promotions include 50% off for the first seven days and free videos for signed-in users. [[happywan-ai-video-generator-by-alibaba-5bb81ab0]]

HappyWan is closed-weight: Alibaba's published Wan open weights stop at Wan 2.2 (Apache 2.0), and later releases are commercial API models [[happywan-ai-video-generator-by-alibaba-5bb81ab0]].

> Alibaba's published Wan open weights currently stop at Wan 2.2 under Apache 2.0; the releases since then have been commercial API models. [[happywan-ai-video-generator-by-alibaba-5bb81ab0]]

## Disputes

_no contradictions or gaps known yet (last reviewed: 2026-12-08)_

## Open questions

- [ ] What are HappyWan's commercial-use terms for shipping generated video in a commercial game?
- [ ] Does Alibaba plan to open-weight Wan 4.0, or will the Wan line stay API-only after Wan 2.2?
- [ ] Exact release date (`last_release` is `unknown`; the fal page fetched 2026-12-08 says "available now").
- [ ] fal endpoint ids, and pricing for the non-Prime tier and for image-to-video / reference-to-video / edit / extension (only Prime text-to-video is sourced).
- [ ] Is HappyWan on any Artificial Analysis video board, and does it displace [[wan-3]] on text-to-video or video editing?
- [ ] HappyWan Prime per-second rates exactly match Wan 3.0 Prime's on [[wan-3]] — is HappyWan Prime a rebrand of that tier or a separately priced model?

## See also

- [[generative-media-models]]
- [[video-tools]]
- [[wan-3]]
- [[minimax-h3-max]]
- [[ltx-2-3]]
