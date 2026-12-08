---
title: "MiniMax H3 Max"
kind: entity
profile: tool
modality: video
tasks: ["text-to-video", "image-to-video", "native-audio", "realtime-continuous-video"]
vendor: "MiniMax / fal"
model_ids: []
access: ["fal"]
open_weights_license: unknown
hardware_floor: "n/a"
pricing: "fal T2V/I2V: $0.05/s (480p), $0.08/s (768p), $0.16/s (1080p); H3 Max Turbo half that; H3 Max Director $0.08/s, 60 s minimum (2026-12-08)"
pricing_source: "[[minimax-h3-max-ai-video-generator-ranked-1-post-trained-by-fal-9ff754c7]]"
commercial_use: unknown
commercial_use_source: null
status: active
status_source: "[[minimax-h3-max-ai-video-generator-ranked-1-post-trained-by-fal-9ff754c7]]"
last_release: unknown
arena_rank: ["Artificial Analysis Image-to-Video (with audio): #1, Elo 1201 ±11 (fal-reported, 2026-12-08)"]
arena_rank_source: ["[[minimax-h3-max-ai-video-generator-ranked-1-post-trained-by-fal-9ff754c7]]"]
aliases: ["H3 Max", "MiniMax-H3-Max"]
sources: ["[[minimax-h3-max-ai-video-generator-ranked-1-post-trained-by-fal-9ff754c7]]"]
last_updated: 2026-12-08
last_verified: 2026-12-08
freshness_window_days: 30
---

# MiniMax H3 Max

## Summary

**MiniMax H3 Max** is fal's post-trained version of [[minimax-h3]], offering text-to-video and image-to-video at 480p, 768p or 1080p, 5 to 15 seconds, with natively synchronized audio [[minimax-h3-max-ai-video-generator-ranked-1-post-trained-by-fal-9ff754c7]].

> MiniMax H3 Max is fal's post-trained version of MiniMax H3, offering text-to-video and image-to-video at 480p, 768p, or 1080p, 5 to 15 seconds, with natively synchronized audio. [[minimax-h3-max-ai-video-generator-ranked-1-post-trained-by-fal-9ff754c7]]

fal reports that Artificial Analysis ranks it **#1 on the image-to-video leaderboard with audio** (Elo 1,201, 95% CI ±11, 2,177 samples) [[minimax-h3-max-ai-video-generator-ranked-1-post-trained-by-fal-9ff754c7]]. This is a vendor-page restatement of an AA placement, not a direct AA snapshot — see Disputes.

> Artificial Analysis ranks MiniMax H3 Max first on its image-to-video leaderboard with audio, at an Elo of 1,201 with a 95% confidence interval of plus or minus 11 over 2,177 samples. [[minimax-h3-max-ai-video-generator-ranked-1-post-trained-by-fal-9ff754c7]]

Pricing on fal is per second: $0.05 at 480p, $0.08 at 768p, $0.16 at 1080p, with text-to-video and image-to-video billed at the same rate; H3 Max Turbo is half of H3 Max at every resolution. H3 Max Director, a realtime continuous variant, costs $0.08 per second generated with a 60-second minimum [[minimax-h3-max-ai-video-generator-ranked-1-post-trained-by-fal-9ff754c7]].

> Image-to-video pricing is $0.05 per second at 480p, $0.08 per second at 768p, and $0.16 per second at 1080p. Text-to-video and image-to-video bill at the same rate, and H3 Max Turbo is half of H3 Max at every resolution. [[minimax-h3-max-ai-video-generator-ranked-1-post-trained-by-fal-9ff754c7]]

## Disputes

- [[minimax-h3-max-ai-video-generator-ranked-1-post-trained-by-fal-9ff754c7]] (fal, 2026-12-08) claims MiniMax H3 Max is #1 on Artificial Analysis' image-to-video leaderboard with audio (Elo 1,201); [[aa-video-i2v-v1-1-leaderboard-top-ai-video-models-d50415cf]] (2026-10-26) claims Dreamina Seedance 2.0 720p leads the AA image-to-video audio-output board (Elo 1197), and [[seedance]] still records that #1. Status: unresolved — the fal claim is newer but vendor-reported; needs a fresh citable AA snapshot.

## Open questions

- [ ] Is the AA placement fal cites the same board/version (I2V v1.1 vs v2.1, audio output) that the wiki tracks for [[seedance]] and [[minimax-h3]]?
- [ ] What are the commercial-use terms for H3 Max output — fal's terms, or the base [[minimax-h3]] Community License (revenue threshold, regional restrictions)?
- [ ] fal endpoint ids for H3 Max, H3 Max Turbo and H3 Max Director; exact release date (`last_release` is `unknown`).

## See also

- [[generative-media-models]]
- [[video-tools]]
- [[minimax-h3]]
- [[seedance]]
- [[happywan]]
- [[ltx-2-3]]
