---
fetched_at: &id001 2026-12-14
freshness_window_days: 365
image_count: 0
kind: source
last_updated: *id001
last_verified: *id001
sha256: 8c0f5e3c3bde1ca6cf6ea4724ebf21f21a94ff4bd0fda82af67da60e0001aed3
sources: []
title: 'SANA-Video 2.5: Scaling Hybrid Linear Attention for Efficient Audio-Video
  Generation'
topic: generative-media-models
url: https://huggingface.co/Efficient-Large-Model/SANA-Video_2.5
---

## Excerpts

> SANA-Video 2.5 is a 16B model that generates 5-15 s, 768p video with synchronised stereo sound, speech and music, in seconds on a single GPU. It scales the hybrid linear-attention backbone of SANA-Video 2.0 to 16B parameters and 15 s clips with sound: a 14B hybrid video stream and a 2B audio stream are trained together.

> This repository holds the base model and a few-step model distilled from it, which generates in 8 or 4 steps, faster than real time.

> Video and sound in one pass. Speech, sound effects, ambience and music are generated together with the frames and stay in sync. Dialogue in English and Chinese. Multi-shot clips up to 15 s.

> Faster than real time. On one GB200 at 1344x768 with audio, a 5 s clip takes 2.6 s and a 15 s clip 9.0 s (8 steps, with Sol-Engine).

> Output 1344 x 768, 24 FPS, 5 / 10 / 15 s, 32 kHz stereo audio. Audio VAE: MiniMax-H3 waveform VAE (32 kHz stereo, 40 latents per second). Text encoder: Qwen3-VL-4B.

> License Apache 2.0 (SANA-Video 2.5 weights); third-party components keep their own licenses.