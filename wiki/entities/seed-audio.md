---
title: "Seed Audio"
kind: entity
aliases: ["Seed Audio 1.5", "ByteDance Seed Audio", "seed-audio-1.5"]
sources:
  - "[[introducing-seed-audio-1-5-audio-creation-for-professional-production-10c49621]]"
  - "[[seed-audio-1-5-ai-audio-generation-dubbing-and-video-translation-73d40df5]]"
last_updated: 2026-12-02
last_verified: 2026-12-02
freshness_window_days: 30
profile: tool
modality: voice
tasks: ["text-to-audio", "video-dubbing", "video-translation", "stem-separation"]
vendor: "ByteDance"
model_ids: ["seed-audio-1.5"]
access: ["api", "fal"]
open_weights_license: unknown
hardware_floor: unknown
pricing: "On fal (2026-12-02): text-to-audio $0.15/min, stem separation $0.05/min, video dubbing $0.60/min, video translation $0.90/min"
pricing_source: "[[seed-audio-1-5-ai-audio-generation-dubbing-and-video-translation-73d40df5]]"
commercial_use: unknown
commercial_use_source: null
status: active
status_source: "[[introducing-seed-audio-1-5-audio-creation-for-professional-production-10c49621]]"
last_release: 2026-12-02
arena_rank: []
arena_rank_source: []
---

# Seed Audio

## Summary

Seed Audio 1.5 is ByteDance's professional audio creation model, covering text-to-audio generation, video dubbing, video translation into 30 target languages, and stem separation [[introducing-seed-audio-1-5-audio-creation-for-professional-production-10c49621]]. The 1.5 release extended the maximum single-generation duration from 2 to 6 minutes [[introducing-seed-audio-1-5-audio-creation-for-professional-production-10c49621]].

On fal, the model is live as four endpoints at: text-to-audio $0.15/min, stem separation $0.05/min, video dubbing $0.60/min, video translation $0.90/min [[seed-audio-1-5-ai-audio-generation-dubbing-and-video-translation-73d40df5]]. Text-to-audio accepts up to 6 reference audio clips (WAV or MP3, 2–30 s, up to 15 MB each). Video translation accepts Chinese or English source speech and re-dubs into any of 30 target languages, aligned to the original cadence and timing; dubbing and translation accept MP4 or MOV clips of 4–360 s at 12–60 fps up to 200 MB [[seed-audio-1-5-ai-audio-generation-dubbing-and-video-translation-73d40df5]]. The 30-language video translation pipeline positions Seed Audio 1.5 as a viable game-localization tool for Chinese and English source content.

> Seed Audio 1.5 is ByteDance's audio creation model for professional production, supporting text-to-audio generation, video dubbing, video translation into 30 target languages, and stem separation. [[introducing-seed-audio-1-5-audio-creation-for-professional-production-10c49621]]

> The maximum duration of a single generation rose from two minutes to six minutes. [[introducing-seed-audio-1-5-audio-creation-for-professional-production-10c49621]]

> Video translation takes a source video with Chinese or English speech and dubs it into any of 30 target languages. Dubbing re-performs supplied script lines aligned to the original cadence and timing. Stem separation can output voices and sound effects as separate tracks. [[introducing-seed-audio-1-5-audio-creation-for-professional-production-10c49621]]

> Seed Audio 1.5 is live on fal as four endpoints: text-to-audio, video dubbing, video translation into 30 languages, and stem separation. [[seed-audio-1-5-ai-audio-generation-dubbing-and-video-translation-73d40df5]]

> Pricing on fal: text to audio costs $0.15 per minute, stem separation $0.05 per minute, video dubbing $0.60 per minute and video translation $0.90 per minute. [[seed-audio-1-5-ai-audio-generation-dubbing-and-video-translation-73d40df5]]

## Disputes

_no contradictions or gaps known yet (last reviewed: 2026-12-02)_

## Open questions

- [ ] Does Seed Audio 1.5 hold any Artificial Analysis audio-arena placement (Controlled Voice TTS or other), and how does its text-to-audio quality compare to [[elevenlabs]] (Eleven v4 Turbo, AA Controlled Voice #1) and [[cartesia]] (Sonic 3.6, #3)? No arena score has been ingested for Seed Audio 1.5 [[introducing-seed-audio-1-5-audio-creation-for-professional-production-10c49621]].
- [ ] What are the commercial-use terms for audio generated via Seed Audio 1.5 — does the ByteDance API TOS or the fal endpoint permit commercial distribution in a shipped game? [[seed-audio-1-5-ai-audio-generation-dubbing-and-video-translation-73d40df5]]
- [ ] Is Seed Audio 1.5 available directly via a ByteDance API endpoint (beyond fal), and if so what are the direct pricing and rate limits? [[introducing-seed-audio-1-5-audio-creation-for-professional-production-10c49621]]

## See also

- [[generative-media-models]] — parent topic
- [[audio-tools]] — per-modality comparison
- [[elevenlabs]] — AA Controlled Voice TTS #1
