---
title: "Seedance"
kind: entity
aliases: ["Seedance by ByteDance", "seed.bytedance.com"]
sources:
  - "[[seedance-wins-artificial-analysis-image-to-video-with-audio-output-benchmark-1-a7869d54]]"
  - "[[aa-video-i2v-v1-1-leaderboard-top-ai-video-models-d50415cf]]"
  - "[[introducing-seedance-2-5-78d1ddb7]]"
  - "[[seedance-2-5-us-image-to-video-api-on-fal-f520e761]]"
  - "[[aa-video-i2v-v2-1-leaderboard-top-ai-video-models-7458c112]]"
  - "[[seedance-2-5-api-mcp-ai-video-generator-48e78313]]"
  - "[[aa-video-i2v-v2-1-leaderboard-top-ai-video-models-a11b5311]]"
last_updated: 2026-12-13
last_verified: 2026-12-06
freshness_window_days: 30
profile: tool
modality: video
tasks: ["image-to-video", "text-to-video"]
vendor: "ByteDance"
model_ids: ["seedance"]
access: ["api", "fal"]
open_weights_license: unknown
hardware_floor: unknown
pricing: "Seedance 2.5 Flash on fal: ~$0.1345/s (480p), ~$0.3024/s (720p), $0.014/1K tokens (2026-11-12); Seedance 2.5 US on fal: ~$0.2205/s (480p), ~$0.4730/s (720p), ~$1.164/s (1080p), $0.0214/1K tokens (2026-10-28); Seedance 2.0 AA-measured $9.07-$22.45/min"
pricing_source: "[[seedance-2-5-api-mcp-ai-video-generator-48e78313]]"
commercial_use: unknown
commercial_use_source: null
status: active
status_source: "[[seedance-2-5-us-image-to-video-api-on-fal-f520e761]]"
last_release: unknown
arena_rank:
  - "Artificial Analysis Image-to-Video v2.1 (silent): #2 behind MAGI-2, Elo 1127 (2026-12-06)"
  - "Artificial Analysis Image-to-Video v1.1 (audio output, Seedance 2.0 720p): #1, Elo 1197 (2026-10-26)"
arena_rank_source:
  - "[[aa-video-i2v-v2-1-leaderboard-top-ai-video-models-a11b5311]]"
  - "[[aa-video-i2v-v1-1-leaderboard-top-ai-video-models-d50415cf]]"
---

# Seedance

## Summary

Seedance is ByteDance's video generation model, supporting image-to-video and text-to-video with synchronized audio output [[seedance-wins-artificial-analysis-image-to-video-with-audio-output-benchmark-1-a7869d54]]. As of October 26, 2026, Seedance 2.0 720p ranks #1 on the Artificial Analysis Image-to-Video audio-output board (Elo 1197, AA-measured $9.07/min) and Seedance 2.0 is listed at $22.45/min on the AA-Video-I2V v1.1 (no-audio) board [[aa-video-i2v-v1-1-leaderboard-top-ai-video-models-d50415cf]]. Seedance 2.5 (announced 2026-10-26) generates 30-second audio-video clips in a single pass with multi-round extension and up to 50 reference inputs [[introducing-seedance-2-5-78d1ddb7]].

Seedance 2.5 is now live on fal under `bytedance/seedance-2.5/us`, billed by output tokens at $0.0214/1K tokens for 480p/720p, yielding roughly $0.2205/s (480p), $0.4730/s (720p), and $1.164/s (1080p) — no subscription or minimum required [[seedance-2-5-us-image-to-video-api-on-fal-f520e761]].

**Seedance 2.5 Flash tier (released 2026-11-12) adds a faster, cheaper option at $0.014/1K tokens.** The Flash tier costs approximately $0.1345/s at 480p and $0.3024/s at 720p — roughly 60% less than the US tier — and targets 4–30 seconds of video at 480p or 720p with native audio [[seedance-2-5-api-mcp-ai-video-generator-48e78313]]. Flash model IDs on fal: `bytedance/seedance-2.5/flash/text-to-video`, `bytedance/seedance-2.5/flash/image-to-video`, `bytedance/seedance-2.5/flash/reference-to-video`. The Flash endpoint also supports MCP, allowing coding agents to trigger Seedance 2.5 video generation directly [[seedance-2-5-api-mcp-ai-video-generator-48e78313]].

> Seedance 2.5 Flash is the fast tier of Seedance 2.5, released on November 12, 2026, generating 4 to 30 seconds of video with native audio at 480p or 720p. [[seedance-2-5-api-mcp-ai-video-generator-48e78313]]

> On fal, Seedance 2.5 Flash costs about $0.1345 per second at 480p and $0.3024 per second at 720p, billed at $0.014 per 1,000 tokens. [[seedance-2-5-api-mcp-ai-video-generator-48e78313]]

> Seedance by ByteDance ranks first on the Artificial Analysis Image-to-Video (audio output) benchmark as of October 25, 2026. Available via the Seedance API. Supports image-to-video and text-to-video with synchronized audio output.

> Dreamina Seedance 2.0 720p currently leads among Image to Video models with audio output in the Artificial Analysis Image to Video Arena with an Elo score of 1197. In that table, it is listed at $9.07 /min. [[aa-video-i2v-v1-1-leaderboard-top-ai-video-models-d50415cf]]

> Seedance 2.5 is able to generate high-quality, 30-second audio-video clips in a single pass, with multi-round extensions. Seedance 2.5 features one-take creation and flexible referencing, with up to 50 reference inputs. [[introducing-seedance-2-5-78d1ddb7]]

> Seedance 2.5 is reachable on fal under bytedance/seedance-2.5/us. [[seedance-2-5-us-image-to-video-api-on-fal-f520e761]]

> For 480p, your request will cost roughly $0.2205 per second of generated video, for 720p, you will be charged roughly $0.4730 per second of generated video, and for 1080p, roughly $1.164 per second of generated video. You're charged $0.0214 per 1,000 tokens at both 480p and 720p, with no subscription and no minimum. [[seedance-2-5-us-image-to-video-api-on-fal-f520e761]]

As of the 2026-12-06 Artificial Analysis snapshot, Dreamina Seedance 2.5 is **no longer the measured image-to-video leader** — MAGI-2 now tops AA-Video-I2V v2.1 (silent board Elo 1153) with Seedance 2.5 at #2 (Elo 1127) [[aa-video-i2v-v2-1-leaderboard-top-ai-video-models-a11b5311]]. Seedance 2.0 720p still holds the AA-Video-I2V v1.1 (audio-output) board [[aa-video-i2v-v1-1-leaderboard-top-ai-video-models-d50415cf]]. ByteDance's fal availability and pricing are unchanged.

> MAGI-2 currently leads AA-Video-I2V-Silent v2.1 with an Elo score of 1153. [[aa-video-i2v-v2-1-leaderboard-top-ai-video-models-a11b5311]]

> Dreamina Seedance 2.5 follows on AA-Video-I2V-Silent v2.1 at an Elo score of 1127. [[aa-video-i2v-v2-1-leaderboard-top-ai-video-models-a11b5311]]

## Disputes

_no contradictions or gaps known yet (last reviewed: 2026-10-26)_

- Seedance Summary claims the Seedance 2.5 Flash tier is "roughly 60% less than the US tier", attributed to [[seedance-2-5-api-mcp-ai-video-generator-48e78313]]; the rates actually given in [[seedance-2-5-api-mcp-ai-video-generator-48e78313]] (Flash: ~$0.1345/s 480p, ~$0.3024/s 720p, $0.014/1K tokens) against [[seedance-2-5-us-image-to-video-api-on-fal-f520e761]] (US: ~$0.2205/s 480p, ~$0.4730/s 720p, $0.0214/1K tokens) imply Flash is only ~35–39% cheaper (Flash costs ~61–65% of the US price), and neither source states a 60% figure. Status: unresolved (confidence: high; sweep: 2026-12-06)

  > On fal, Seedance 2.5 Flash costs about $0.1345 per second at 480p and $0.3024 per second at 720p, billed at $0.014 per 1,000 tokens. [[seedance-2-5-api-mcp-ai-video-generator-48e78313]]

  > For 480p, your request will cost roughly $0.2205 per second of generated video, for 720p, you will be charged roughly $0.4730 per second of generated video, and for 1080p, roughly $1.164 per second of generated video. You're charged $0.0214 per 1,000 tokens at both 480p and 720p, with no subscription and no minimum. [[seedance-2-5-us-image-to-video-api-on-fal-f520e761]]

- [[minimax-h3-max-ai-video-generator-ranked-1-post-trained-by-fal-9ff754c7]] (fal, 2026-12-08) claims [[minimax-h3-max]] is #1 on Artificial Analysis' image-to-video leaderboard with audio (Elo 1,201); [[aa-video-i2v-v1-1-leaderboard-top-ai-video-models-d50415cf]] (2026-10-26) claims Seedance 2.0 720p leads the AA image-to-video audio-output board (Elo 1197), as recorded in this entity's `arena_rank`. Status: unresolved
- This page's Summary claims Dreamina Seedance 2.5 is "no longer the measured image-to-video leader" because MAGI-2 now tops AA-Video-I2V v2.1, citing [[aa-video-i2v-v2-1-leaderboard-top-ai-video-models-a11b5311]]. That source (`audio-output=false`) covers only the silent board. [[aa-video-i2v-v2-1-leaderboard-top-ai-video-models-7458c112]] (2026-10-31) claims Seedance 2.5 leads the with-audio AA-Video-I2V v2.1 board (Elo 1152), and no ingested source supersedes that result. `arena_rank` also has no entry for that with-audio v2.1 board. Status: unresolved (confidence: medium; sweep: 2026-12-13)

  > Dreamina Seedance 2.5 currently leads AA-Video-I2V v2.1 with an Elo score of 1152. [[aa-video-i2v-v2-1-leaderboard-top-ai-video-models-7458c112]]

  > MAGI-2 currently leads AA-Video-I2V-Silent v2.1 with an Elo score of 1153. [[aa-video-i2v-v2-1-leaderboard-top-ai-video-models-a11b5311]]

## Open questions

- [ ] Commercial-use terms — no ingested source states whether output may ship in a commercial game.
- [ ] Artificial Analysis text-to-video benchmark placement for Seedance 2.0 / 2.5.
- [x] Seedance 2.5 API availability date and fal/Replicate endpoint ids — **resolved 2026-10-28**: `bytedance/seedance-2.5/us` live on fal [[seedance-2-5-us-image-to-video-api-on-fal-f520e761]].

## See also

- [[generative-media-models]]
- [[minimax-h3-max]]
- [[flux-3-1-video]]
