---
title: "Nano Banana 3"
kind: entity
aliases: ["Nano Banana 3", "nano-banana-3"]
sources:
  - "[[nano-banana-3-brings-precise-creative-control-to-your-images-7bf182a7]]"
  - "[[nano-banana-3-text-to-image-api-on-fal-e2f3f393]]"
last_updated: 2026-12-10
last_verified: 2026-12-10
freshness_window_days: 30
profile: tool
modality: image
tasks: ["text-to-image", "image-editing"]
vendor: "Google DeepMind"
model_ids: ["google/nano-banana-3"]
access: ["api", "fal"]
open_weights_license: unknown
hardware_floor: unknown
pricing: "token-based: $1.764 input / $35.294 output per 1M image tokens on fal; native 1K or 2K, upscalable to 4K or 8K (2026-12-10)"
pricing_source: "[[nano-banana-3-text-to-image-api-on-fal-e2f3f393]]"
commercial_use: "allowed via fal.ai API (2026-12-10)"
commercial_use_source: "[[nano-banana-3-text-to-image-api-on-fal-e2f3f393]]"
status: active
status_source: "[[nano-banana-3-brings-precise-creative-control-to-your-images-7bf182a7]]"
last_release: 2026-12-10
arena_rank: []
arena_rank_source: []
---

# Nano Banana 3

## Summary

Nano Banana 3 (Google DeepMind) is an image generation and editing model that introduces layer isolation — editable layers that can be targeted individually for downstream composition and animation — alongside 8K upscaling, improved subject consistency across multi-turn edits, and a SynthID watermark on all outputs [[nano-banana-3-brings-precise-creative-control-to-your-images-7bf182a7]]. It is distinct from [[nano-banana-pro]] (Nano Banana Pro / Gemini 3 Pro Image) and [[nano-banana-2-1]] (Nano Banana 2.1).

On fal the model uses token-based billing: $1.764 per 1M input tokens and $35.294 per 1M image output tokens. Native outputs are at 1K or 2K resolution with optional upscaling to 4K or 8K. Commercial use is allowed via the fal API [[nano-banana-3-text-to-image-api-on-fal-e2f3f393]].

> Nano Banana 3 introduces layer isolation — generating images with individually editable layers, enabling precise creative control for downstream editing and compositing workflows. [[nano-banana-3-brings-precise-creative-control-to-your-images-7bf182a7]]

> Nano Banana 3 on fal uses token-based pricing: $1.764 per 1 million input tokens and $35.294 per 1 million image output tokens. Native resolutions are 1K and 2K; outputs can be upscaled to 4K or 8K. Commercial use is allowed. [[nano-banana-3-text-to-image-api-on-fal-e2f3f393]]

## Disputes

_no contradictions or gaps known yet (last reviewed: 2026-12-10)_

## Open questions

- [ ] Does Nano Banana 3's layer-isolation / editable-layers capability compose with standard ControlNet-style masking workflows for game-art pipelines, or is it only accessible via Google's native UI and Gemini API?
- [ ] What is the actual per-image cost on fal for Nano Banana 3 (token billing at $35.294/M image tokens) for a typical 1K output — does it differ from Nano Banana 2.1's ~$0.04/image baseline despite identical token pricing?
- [ ] No Artificial Analysis arena placement ingested yet; confirm whether Nano Banana 3 appears on AA-Image-T2I v2.1 or AA-Image-Editing v2.1 and how it ranks relative to GPT Image 2.6 Sunburst (max) and [[nano-banana-pro]].

## See also

- [[generative-media-models]] — parent topic
- [[image-tools]] — per-modality comparison
- [[nano-banana-pro]] — flagship-tier sibling (Gemini 3 Pro Image)
- [[nano-banana-2-1]] — prior generation
