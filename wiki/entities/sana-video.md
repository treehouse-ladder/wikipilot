---
title: "SANA-Video 2.5"
kind: entity
aliases: ["SANA-Video", "SANA Video 2.5"]
sources:
  - "[[sana-video-2-5-scaling-hybrid-linear-attention-for-efficient-audio-video-generation-8c0f5e3c]]"
last_updated: 2026-12-20
last_verified: 2026-12-14
freshness_window_days: 30
profile: tool
modality: video
tasks: ["text-to-video", "audio-video-generation"]
vendor: "Efficient-Large-Model"
model_ids: ["SANA-Video_2.5"]
access: ["open-weights"]
open_weights_license: "Apache 2.0"
hardware_floor: "GB200 or equivalent high-memory GPU (inference benchmarks on GB200; consumer GPU floor unknown)"
pricing: "open weights (free, Apache 2.0) (2026-12-14)"
pricing_source: null
commercial_use: "Apache 2.0 — commercial use allowed (2026-12-14)"
commercial_use_source: "[[sana-video-2-5-scaling-hybrid-linear-attention-for-efficient-audio-video-generation-8c0f5e3c]]"
status: active
status_source: "[[sana-video-2-5-scaling-hybrid-linear-attention-for-efficient-audio-video-generation-8c0f5e3c]]"
last_release: 2026-12-14
arena_rank: []
arena_rank_source: []
---

# SANA-Video 2.5

## Summary

SANA-Video 2.5 is a 16B-parameter open-weights audio-video generation model from the Efficient-Large-Model organization (HuggingFace), released 2026-12-14 [[sana-video-2-5-scaling-hybrid-linear-attention-for-efficient-audio-video-generation-8c0f5e3c]]. It generates 5–15 second, 1344×768, 24 FPS video clips with synchronized stereo audio (speech, sound effects, ambience, music) in a single forward pass — a joint audio-video architecture rather than a video-only model with post-synchronized audio [[sana-video-2-5-scaling-hybrid-linear-attention-for-efficient-audio-video-generation-8c0f5e3c]].

**Architecture:** Scales the hybrid linear-attention backbone from SANA-Video 2.0 to 16B parameters: a 14B video stream + 2B audio stream, trained jointly. Text encoder: Qwen3-VL-4B. Audio VAE: MiniMax-H3 waveform VAE (32 kHz stereo, 40 latents/s). Dialogue supported in English and Chinese [[sana-video-2-5-scaling-hybrid-linear-attention-for-efficient-audio-video-generation-8c0f5e3c]].

**Speed:** On one NVIDIA GB200 at 1344×768 with audio: 5 s clip in 2.6 s (8-step distilled), 15 s clip in 9.0 s — faster than real time. A 4-step distilled variant is also available [[sana-video-2-5-scaling-hybrid-linear-attention-for-efficient-audio-video-generation-8c0f5e3c]].

**License:** Apache 2.0 for the model weights; third-party components (MiniMax-H3 VAE, Qwen3-VL-4B) retain their own licenses [[sana-video-2-5-scaling-hybrid-linear-attention-for-efficient-audio-video-generation-8c0f5e3c]].

For agentic game-dev pipelines, SANA-Video 2.5 is notable as the first clearly Apache-licensed model in this class that generates video + synchronized audio jointly at faster-than-real-time speeds — the joint generation avoids the alignment drift common in post-synchronized audio pipelines.

> "SANA-Video 2.5 is a 16B model that generates 5-15 s, 768p video with synchronised stereo sound, speech and music, in seconds on a single GPU. It scales the hybrid linear-attention backbone of SANA-Video 2.0 to 16B parameters and 15 s clips with sound." — [[sana-video-2-5-scaling-hybrid-linear-attention-for-efficient-audio-video-generation-8c0f5e3c]]

> "Video and sound in one pass. Speech, sound effects, ambience and music are generated together with the frames and stay in sync. Dialogue in English and Chinese. Multi-shot clips up to 15 s." — [[sana-video-2-5-scaling-hybrid-linear-attention-for-efficient-audio-video-generation-8c0f5e3c]]

> "On one GB200 at 1344x768 with audio, a 5 s clip takes 2.6 s and a 15 s clip 9.0 s (8 steps, with Sol-Engine)." — [[sana-video-2-5-scaling-hybrid-linear-attention-for-efficient-audio-video-generation-8c0f5e3c]]

> "License Apache 2.0 (SANA-Video 2.5 weights); third-party components keep their own licenses." — [[sana-video-2-5-scaling-hybrid-linear-attention-for-efficient-audio-video-generation-8c0f5e3c]]

## Disputes

_no contradictions or gaps known yet (last reviewed: 2026-12-14)_
- [[sana-video]] Summary claims it is "the first clearly Apache-licensed model in this class" with joint video + audio (uncited); [[magi-2-preview-326020b4]] (ingested 2026-12-03) and [[ltx-2-3-open-source-video-generation-by-lightricks-11c20d31]] (ingested 2026-12-08) claim Apache-2.0 models with audio. Status: unresolved (confidence: medium; sweep: 2026-12-20)
- `commercial_use` claims "Apache 2.0 — commercial use allowed" ([[sana-video-2-5-scaling-hybrid-linear-attention-for-efficient-audio-video-generation-8c0f5e3c]]), but that source limits Apache 2.0 to the SANA weights, says third-party components keep their own licenses, and names the MiniMax-H3 waveform VAE; [[minimaxai-minimax-h3-hugging-face-1f0e60fd]] and [[videorebirthai-hyperflow-h3-flash-hugging-face-0d64e297]] place that VAE under the territory-restricted MiniMax H3 Community License (not licensed in the EU, UK, South Korea or the US without authorization). Status: unresolved (confidence: medium; sweep: 2026-12-20)

## Open questions

- [ ] What is the minimum consumer GPU floor for SANA-Video 2.5 inference? The benchmarks cite a GB200; whether a 24 GB RTX (e.g. RTX 4090 or 5090) can run the base 16B model or the nf4 variant at interactive speeds is not stated in the available source.
- [ ] Are the third-party VAE (MiniMax-H3) and text encoder (Qwen3-VL-4B) licenses compatible with Apache 2.0 for end-to-end commercial deployment? The model card defers to those components' own licenses.
- [ ] Is SANA-Video 2.5 available on fal.ai, replicate.com, or another aggregator endpoint?

## See also

- [[generative-media-models]] — topic landing page
- [[minimax-h3]] — the video model whose waveform VAE this model uses
