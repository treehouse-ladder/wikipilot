---
title: "FLUX 3 Image"
kind: entity
aliases: ["FLUX", "FLUX 3 Image", "FLUX 3 Image Klein", "flux-3-image", "flux-3-image-klein", "BFL FLUX", "FLUX 3.1 Image", "flux-3.1-image"]
sources:
  - "[[flux-3-image-maximum-control-over-every-pixel-37948658]]"
  - "[[flux-3-image-klein-open-weights-5-6b-parameters-155c7b54]]"
  - "[[introducing-flux-3-1-image-797f46c0]]"
last_updated: 2026-12-11
last_verified: 2026-10-26
freshness_window_days: 30
profile: tool
modality: image
tasks: ["text-to-image", "image-editing", "inpainting", "outpainting"]
vendor: "Black Forest Labs"
model_ids: ["flux-3-image", "flux-3-image-klein", "flux-3.1-image"]
access: ["api", "open-weights"]
open_weights_license: unknown
hardware_floor: unknown
pricing: "flux-3.1-image Fast: $0.015/image at 1 MP; Quality: $0.030/image at 1 MP (2026-12-04)"
pricing_source: "[[introducing-flux-3-1-image-797f46c0]]"
commercial_use: unknown
commercial_use_source: null
status: active
status_source: "[[flux-3-image-maximum-control-over-every-pixel-37948658]]"
last_release: unknown
arena_rank: []
arena_rank_source: []
---

# FLUX 3 Image

## Summary

FLUX 3 Image is Black Forest Labs' image generation and editing model, reached through a single BFL API endpoint `/v1/flux-3-image` that both generates and edits, accepts up to ten reference images, supports in-prompt bounding-box layout control, and outputs up to 4K [[flux-3-image-maximum-control-over-every-pixel-37948658]]. An open-weights distilled variant, FLUX 3 Image Klein (5.6B parameters), is served on the BFL API as `flux-3-image-klein` from $0.009 per 1K images [[flux-3-image-klein-open-weights-5-6b-parameters-155c7b54]].

> FLUX 3 Image generates and edits images through one endpoint, /v1/flux-3-image. Send a prompt to generate, or add up to ten reference images to edit, restyle, or combine them. Bounding boxes in the prompt place each element. Output goes up to 4K. [[flux-3-image-maximum-control-over-every-pixel-37948658]]

> BFL API: the distilled model is available as flux-3-image-klein ... Pricing starts at $0.009 per 1K image. FLUX 3 Image Klein is an open weights image generation and editing model with 5.6B parameters. [[flux-3-image-klein-open-weights-5-6b-parameters-155c7b54]]

FLUX 3.1 Image (available as of 2026-12-04) is Black Forest Labs' next-generation image model — billed by BFL as the fastest frontier image model in the world, generating at 1 MP in 3 seconds and 16 MP in under 15 seconds, available in Image Studio and through the BFL API [[introducing-flux-3-1-image-797f46c0]]. It supports generation and editing at resolutions up to 4K (16 MP), mask-based edits, bounding boxes, and up to 10 reference images. In third-party Elo rankings it moves up 14 places from FLUX 3 Image and scores above [[nano-banana-2-1]]. Two API modes are available via BFL API: Fast at $0.015/image at 1 MP (high-volume) and Quality at $0.030/image at 1 MP (typography/fine-detail work) [[introducing-flux-3-1-image-797f46c0]].

> FLUX 3.1 Image has two modes. Fast is for high-volume generation and editing, at $0.015 per image at 1 MP. Quality is for when typography, fine detail, or consistency across multiple references matter more, at $0.030 per image at 1 MP. [[introducing-flux-3-1-image-797f46c0]]

## Disputes

_no contradictions or gaps known yet (last reviewed: 2026-10-26)_

## Open questions

- [ ] What is the full (non-Klein) FLUX 3 Image per-call price, and under what license are the Klein open weights released (SPDX/name) with what hardware floor?
- [ ] What are the commercial-use terms for shipping FLUX 3 Image / Klein outputs in a commercial game?

## See also

- [[generative-media-models]]
- [[image-tools]]
- [[flux-3-1-video]]
