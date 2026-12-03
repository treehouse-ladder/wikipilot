---
title: "ZONOS3-Mini"
kind: entity
aliases: ["Zonos3-Mini", "ZONOS 3 Mini", "ZONOS3 Mini", "Zyphra ZONOS3-Mini"]
sources:
  - "[[zonos3-mini-25b62986]]"
last_updated: 2026-12-03
last_verified: 2026-12-03
freshness_window_days: 30
profile: tool
modality: voice
tasks: ["text-to-speech", "voice-cloning"]
vendor: "Zyphra"
model_ids: ["zonos3-mini"]
access: ["open-weights", "web"]
open_weights_license: "Apache-2.0"
hardware_floor: unknown
pricing: "open weights (Apache 2.0); Zyphra Cloud pricing unknown"
pricing_source: "[[zonos3-mini-25b62986]]"
commercial_use: "allowed (Apache 2.0)"
commercial_use_source: "[[zonos3-mini-25b62986]]"
status: active
status_source: "[[zonos3-mini-25b62986]]"
last_release: unknown
arena_rank: []
arena_rank_source: []
---

# ZONOS3-Mini

## Summary

ZONOS3-Mini is Zyphra's compact open-source text-to-speech model with only 100 million active parameters [[zonos3-mini-25b62986]]. It delivers natural speech and high-fidelity voice cloning, supports 43 languages, and runs in real time on phones, laptops, and directly in the browser via WebGPU (no install required; first visit downloads the model, which is then cached) [[zonos3-mini-25b62986]]. Model weights are released under Apache 2.0, and it is also accessible through Zyphra Cloud [[zonos3-mini-25b62986]].

> ZONOS3-Mini is Zyphra's compact, open-source text-to-speech model, delivering natural reliable speech and high-fidelity voice cloning with just 100 million active parameters. It runs in real time on phones and laptops, including directly in the browser. [[zonos3-mini-25b62986]]

> Clone a voice from an audio sample, or design a character by shaping age, accent and vocal texture. Steer emotion, pace and delivery down to individual words for games, narration and voice assistants. [[zonos3-mini-25b62986]]

> Model weights are released under Apache 2.0. [[zonos3-mini-25b62986]]

> ZONOS3-Mini supports 43 languages. [[zonos3-mini-25b62986]]

A server deployment path is also available via SGLang-Omni, which serves ZONOS3-Mini on NVIDIA GPUs behind an OpenAI-compatible `/v1/audio/speech` endpoint with streaming and reference-clip voice cloning (no transcript needed) [[zonos3-mini-25b62986]].

> SGLang-Omni serves ZONOS3-Mini on NVIDIA GPUs behind the OpenAI-compatible /v1/audio/speech endpoint, with streaming and voice cloning from a reference clip (no transcript needed). [[zonos3-mini-25b62986]]

_no contradictions or gaps known yet (last reviewed: 2026-12-03)_

## Open questions

- [ ] What is ZONOS3-Mini's Zyphra Cloud pricing (per character, per second, or subscription)? No pricing named in the ingested source.
- [ ] Is ZONOS3-Mini listed on any voice-quality leaderboard (e.g., Artificial Analysis Controlled Voice)?

## See also

- [[generative-media-models]]
- [[audio-tools]]
- [[elevenlabs]]
