---
title: "Mirelo SFX"
kind: entity
aliases: ["Mirelo SFX 2.0", "SFX2.0", "mirelo-ai/sfx2.0"]
sources:
  - "[[mirelo-sfx-now-available-on-fal-63330b23]]"
  - "[[mirelo-sfx2-0-video-to-video-api-on-fal-09523d7a]]"
  - "[[changelog-fal-creative-infrastructure-for-generative-media-3d24766f]]"
last_updated: 2026-12-13
last_verified: 2026-12-02
freshness_window_days: 30
profile: tool
modality: sfx
tasks: ["video-to-audio", "text-to-audio", "sfx-generation"]
vendor: "Mirelo AI"
model_ids: ["mirelo-ai/sfx2.0/video-to-video"]
access: ["fal"]
open_weights_license: unknown
hardware_floor: unknown
pricing: "$0.015/s (introductory pricing through 2026-12-13; standard $0.015/s from 2026-12-14); billed per second of generated audio, per sample (2026-12-02)"
pricing_source: "[[mirelo-sfx2-0-video-to-video-api-on-fal-09523d7a]]"
commercial_use: unknown
commercial_use_source: null
status: active
status_source: "[[mirelo-sfx-now-available-on-fal-63330b23]]"
last_release: 2026-12-02
arena_rank: []
arena_rank_source: []
---

# Mirelo SFX

## Summary

Mirelo SFX 2.0 adds synchronized sound effects to video from a text prompt, with speech preserved by default; it also supports a video-to-audio variant (returns soundtrack as separate audio files) and a text-to-audio-only mode [[mirelo-sfx-now-available-on-fal-63330b23]]. Available on fal under `mirelo-ai/sfx2.0/video-to-video` [[mirelo-sfx2-0-video-to-video-api-on-fal-09523d7a]].

**Deprecation notice (2026-12-10):** fal's generative-media changelog confirms that the older Mirelo SFX endpoints — SFX v1.5 and SFX v1.6 — are scheduled to stop on **December 15, 2026** and will redirect to SFX 2.0 (`mirelo-ai/sfx2.0`) [[changelog-fal-creative-infrastructure-for-generative-media-3d24766f]]. Pipelines still pointing at the v1.5 or v1.6 endpoints should migrate to SFX 2.0 before that date.

Accepted input formats: mp4, mov, webm, m4v, gif. The request can return 1–4 audio variations and defaults to 2 [[mirelo-sfx2-0-video-to-video-api-on-fal-09523d7a]]. Standard pricing is $0.015/s, billed per second of generated audio, per sample; introductory pricing runs through December 13, 2026, with standard rates resuming December 14 [[mirelo-sfx2-0-video-to-video-api-on-fal-09523d7a]].

> Mirelo SFX is now available on fal. SFX2.0 adds synchronized sound effects to video from a text prompt or generates sound from a prompt alone. [[mirelo-sfx-now-available-on-fal-63330b23]]

> Mirelo SFX2.0 adds synchronized sound effects to a video and returns the video with the sound mixed in. Speech is preserved by default, with text prompts for off-screen sounds and ambience. [[mirelo-sfx2-0-video-to-video-api-on-fal-09523d7a]]

> Price: $0.015/s. Billed per second of generated audio, per sample. [[mirelo-sfx2-0-video-to-video-api-on-fal-09523d7a]]

## Disputes

_no contradictions or gaps known yet (last reviewed: 2026-12-02)_

- [[mirelo-sfx2-0-video-to-video-api-on-fal-09523d7a]] claims the price on fal (fetched 2026-12-02, during the introductory window) is $0.015/s, which this page's `pricing` field records as the introductory rate; [[mirelo-sfx-now-available-on-fal-63330b23]] claims standard pricing of $0.015/s "resumes" on December 14, which implies the introductory rate through December 13 is not $0.015/s. The introductory rate cannot both equal and differ from the standard rate. Neither source states the introductory figure. Status: unresolved (confidence: medium; sweep: 2026-12-06)

  > Price: $0.015/s. Billed per second of generated audio, per sample. [[mirelo-sfx2-0-video-to-video-api-on-fal-09523d7a]]

  > Introductory pricing runs through December 13, 2026, and standard pricing of $0.015 per second resumes December 14. [[mirelo-sfx-now-available-on-fal-63330b23]]

- This page's deprecation notice claims, citing [[changelog-fal-creative-infrastructure-for-generative-media-3d24766f]], that SFX v1.5 **and v1.6** stop on December 15, 2026 and both redirect to SFX 2.0 (`mirelo-ai/sfx2.0`); the [[changelog-fal-creative-infrastructure-for-generative-media-3d24766f]] source itself claims only "Mirelo SFX" and SFX V1.5 point to SFX2.0, while SFX1.6 has no single named replacement. The source also lists a "Mirelo SFX" endpoint as stopping, which the notice omits. Status: unresolved (confidence: high; sweep: 2026-12-13)

  > fal's generative-media changelog confirms that the older Mirelo SFX endpoints — SFX v1.5 and SFX v1.6 — are scheduled to stop on December 15, 2026 and will redirect to SFX 2.0 (`mirelo-ai/sfx2.0`) [[changelog-fal-creative-infrastructure-for-generative-media-3d24766f]] (this page's Summary, 2026-12-10)

  > Mirelo SFX, SFX V1.5, and SFX1.6 stop on Dec 15, 2026. The first two point to Mirelo SFX2.0; SFX1.6 says to check each endpoint for its replacement. [[changelog-fal-creative-infrastructure-for-generative-media-3d24766f]] (verbatim source excerpt)

## Open questions

- [ ] Does Mirelo SFX 2.0 hold any Artificial Analysis audio arena placement, and how does its sound-effects quality compare to [[elevenlabs-sfx]] (ElevenLabs SFX v3)? No arena score has been ingested for Mirelo SFX [[mirelo-sfx-now-available-on-fal-63330b23]].
- [ ] What are the commercial-use terms for sound effects generated via Mirelo SFX 2.0 on fal — does the license permit commercial distribution in a shipped game? [[mirelo-sfx2-0-video-to-video-api-on-fal-09523d7a]]
- [ ] What pricing does Mirelo charge for the December 14 "standard" rate — will $0.015/s remain or change? [[mirelo-sfx2-0-video-to-video-api-on-fal-09523d7a]]

## See also

- [[generative-media-models]] — parent topic
- [[audio-tools]] — per-modality comparison
- [[elevenlabs-sfx]] — another SFX generation tool
