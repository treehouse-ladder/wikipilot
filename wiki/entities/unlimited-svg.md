---
title: "Unlimited-SVG"
kind: entity
aliases: ["Baidu Unlimited-SVG", "baidu/Unlimited-SVG"]
sources:
  - "[[baidu-unlimited-svg-59a89b43]]"
last_updated: 2026-12-17
last_verified: 2026-12-17
freshness_window_days: 30
profile: tool
modality: image
tasks: ["image-to-svg", "vectorization"]
vendor: "Baidu"
model_ids: ["baidu/Unlimited-SVG"]
access: ["open-weights"]
open_weights_license: MIT
hardware_floor: unknown
pricing: unknown
pricing_source: null
commercial_use: "allowed (MIT License, 2026-12-01)"
commercial_use_source: "[[baidu-unlimited-svg-59a89b43]]"
status: active
status_source: "[[baidu-unlimited-svg-59a89b43]]"
last_release: 2026-12-01
arena_rank: ["Unlimited SVG Bench: #3 (68.6/100) (2026-12-01)"]
arena_rank_source: ["[[baidu-unlimited-svg-59a89b43]]"]
---

# Unlimited-SVG

## Summary

Unlimited-SVG is Baidu's open-weights image→editable-SVG vectorizer (~3.34B MoE, ~0.5B active parameters per token), built on DeepSeek-OCR and released under the MIT License on 2026-12-01 [[baidu-unlimited-svg-59a89b43]].

> Unlimited-SVG redraws any image as structured, editable SVG using about 0.5B activated parameters. [[baidu-unlimited-svg-59a89b43]]

> The model weights and tokenizer are from baidu/Unlimited-SVG (Copyright (c) 2026 Baidu) and are released under the MIT License. [[baidu-unlimited-svg-59a89b43]]

**Architecture.** Encodes 2048×2048 images to 1024 vision tokens, preserving fine detail (small text, thin strokes); MoE decoder activates ~0.5B parameters per token.

> Unlimited SVG is built on DeepSeek-OCR. Its encoder compresses a 2048 x 2048 image into 1024 vision tokens while keeping fine details like small text and thin strokes, and its mixture-of-experts decoder activates only about 0.5B parameters per token. [[baidu-unlimited-svg-59a89b43]]

**Benchmark.** Scores 68.6/100 on the Unlimited SVG Bench (#3 of 8 models) [[baidu-unlimited-svg-59a89b43]]. No other arena board placement.

> It scores 68.6 out of 100 on the Unlimited SVG Bench, third among eight models. [[baidu-unlimited-svg-59a89b43]]

## Disputes

## Open questions

- [ ] Hardware floor for practical generation speeds — not stated in the HuggingFace model card.
- [ ] Arena placement on any external image-vectorization leaderboard beyond the Unlimited SVG Bench.
- [ ] API or hosted service (fal.ai, Replicate) availability — only open-weights as of 2026-12-17.

_no contradictions or gaps known yet (last reviewed: 2026-12-17)_

## See also

- [[generative-media-models]]
- [[ai-in-game-dev]]
- [[image-tools]]
