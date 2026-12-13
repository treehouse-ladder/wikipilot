---
title: "Qwen-Audio-3.1-TTS-Plus"
kind: entity
aliases: ["Qwen Audio 3.1 TTS Plus", "Qwen-Audio-3.1-TTS Plus", "qwen-audio-3.1-tts-plus"]
sources:
  - "[[text-to-speech-leaderboard-top-ai-speech-models-provider-voice-1c7bcb6e]]"
  - "[[controlled-voice-leaderboard-top-ai-voice-models-0313c536]]"
last_updated: 2026-12-13
last_verified: 2026-12-07
freshness_window_days: 30
profile: tool
modality: voice
tasks: ["text-to-speech"]
vendor: "Alibaba Qwen"
model_ids: ["qwen-audio-3.1-tts-plus"]
access: ["api"]
open_weights_license: unknown
hardware_floor: unknown
pricing: unknown
pricing_source: null
commercial_use: unknown
commercial_use_source: null
status: active
status_source: "[[text-to-speech-leaderboard-top-ai-speech-models-provider-voice-1c7bcb6e]]"
last_release: unknown
arena_rank: ["Artificial Analysis Text-to-Speech Provider Voice Arena: #1, Elo 1353 (2026-12-07)"]
arena_rank_source: ["[[text-to-speech-leaderboard-top-ai-speech-models-provider-voice-1c7bcb6e]]"]
---

# Qwen-Audio-3.1-TTS-Plus

## Summary

Qwen-Audio-3.1-TTS-Plus is Alibaba Qwen's text-to-speech model. As of 2026-12-07 it is #1 on Artificial Analysis's Text-to-Speech **provider-voice** arena with an Elo score of 1353, ahead of [[elevenlabs]]'s Eleven v4 Turbo (1346), Fish Audio S3 Pro (1340), Eleven v4 (1339), and StepAudio 3 TTS (1310) [[text-to-speech-leaderboard-top-ai-speech-models-provider-voice-1c7bcb6e]]. That board ranks models by an Elo system built on blind pairwise listener votes on naturalness, so a top placement makes it a leading candidate for game NPC/narration voice — but it is a distinct board from the AA **Controlled Voice** (cloned-voice) leaderboard (where [[elevenlabs]] Eleven v4 Turbo leads) and runs on a higher Elo scale, so cross-board comparisons are not apples-to-apples [[text-to-speech-leaderboard-top-ai-speech-models-provider-voice-1c7bcb6e]]. The model is reached via API; its pricing, commercial-use terms, open-vs-closed weights status, and exact release date are not stated by any ingested allowlisted source and are tracked as `unknown` below.

> Qwen-Audio-3.1-TTS-Plus currently leads the Text to Speech Arena with an Elo score of 1353. [[text-to-speech-leaderboard-top-ai-speech-models-provider-voice-1c7bcb6e]]

> Rankings come from an Elo system built on user votes in blind comparisons, where listeners hear pairs of speech samples generated from the same text and pick the more natural one. [[text-to-speech-leaderboard-top-ai-speech-models-provider-voice-1c7bcb6e]]

## Disputes

_no contradictions or gaps known yet (last reviewed: 2026-12-07)_

- [[qwen-audio-3-1-tts-plus]] (Open questions, uncited) claims Qwen-Audio-3.1-TTS-Plus sits ~#2 at ~Elo 1215 on the AA Controlled Voice board; [[controlled-voice-leaderboard-top-ai-voice-models-0313c536]] claims ElevenLabs holds the top two Controlled Voice spots (Eleven v4 Turbo #1 at 1155, Eleven v4 #2 at 1154), so a #2 entry at ~1215 is impossible on that snapshot. The difference may be snapshot drift (2026-11-10 vs 2026-12-07), but no ingested source supports the ~#2/~1215 figure. Status: unresolved (confidence: low; sweep: 2026-12-13)

> AA TTS boards disagree on its standing (provider-voice #1/1353 vs Controlled Voice ~#2/~1215 on a different Elo scale) [from this page's Open questions, no source cited for the Controlled Voice figure]

> On the Artificial Analysis Controlled Voice TTS leaderboard, ElevenLabs holds the top two spots, with Eleven v4 Turbo at 1155 Elo and Eleven v4 at 1154. Cartesia's Sonic 3.6 is close behind at 1148, and Inworld's Realtime TTS-2 is at 1143. [[controlled-voice-leaderboard-top-ai-voice-models-0313c536]]

## Open questions

- [ ] What are Qwen-Audio-3.1-TTS-Plus's per-character/per-minute pricing and commercial-use terms for shipping generated voice in a game? No allowlisted source states them [[text-to-speech-leaderboard-top-ai-speech-models-provider-voice-1c7bcb6e]].
- [ ] Is the model open-weights or proprietary, and what is its exact release date? Reports conflict.
- [ ] AA TTS boards disagree on its standing (provider-voice #1/1353 vs Controlled Voice ~#2/~1215 on a different Elo scale) — which methodology best predicts quality for game NPC narration? Only the provider-voice board is ingested so far [[text-to-speech-leaderboard-top-ai-speech-models-provider-voice-1c7bcb6e]].

## See also

- [[generative-media-models]] — parent topic
- [[audio-tools]] — per-modality comparison
- [[elevenlabs]] — Eleven v4 Turbo, #2 on the same provider-voice arena
- [[inworld-realtime-tts-2]] — realtime-TTS arena leader
