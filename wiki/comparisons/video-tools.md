---
compare_fields:
- access
- pricing
- commercial_use
- status
- arena_rank
comparison_of:
- kling
- seedance
- minimax-h3
- flux-3-max
- sora
- gemini-omni-flash
- sana-video
- pixverse-v6-max
freshness_window_days: 30
kind: comparison
last_updated: 2026-12-17
last_verified: 2026-10-25
sources: []
title: Video generation tools
---

# Video generation tools

## Summary

This comparison aggregates `access, pricing, commercial_use, status, arena_rank` across 8 entities. Cells marked _unknown_ are missing on the source entity page; backfill the value there and re-run `wikipilot compare regen video-tools` to refresh.

| Entity | access | pricing | commercial_use | status | arena_rank |
| --- | --- | --- | --- | --- | --- |
| [[kling]] | api, fal, replicate | Kling 4.5 Preview on fal: $0.049/s (480p Draft Mode), $0.197/s (1080p) (2026-12-14); Kling 4.0 preview rates (klingai.com dev): 720p 1.0 unit/s, 1080p 1.5 units/s | unknown | active | _none_ |
| [[seedance]] | api, fal | Seedance 2.5 Flash on fal: ~$0.1345/s (480p), ~$0.3024/s (720p), $0.014/1K tokens (2026-11-12); Seedance 2.5 US on fal: ~$0.2205/s (480p), ~$0.4730/s (720p), ~$1.164/s (1080p), $0.0214/1K tokens (2026-10-28); Seedance 2.0 AA-measured $9.07-$22.45/min | unknown | active | Artificial Analysis Image-to-Video v2.1 (silent): #2 behind MAGI-2, Elo 1127 (2026-12-06), Artificial Analysis Image-to-Video v1.1 (audio output, Seedance 2.0 720p): #1, Elo 1197 (2026-10-26) |
| [[minimax-h3]] | api, open-weights, replicate | Replicate hosted (768p): H3 Lite $0.04/s, H3 Highspeed $0.06/s, H3 $0.08/s (Lite/Highspeed 50% off through year-end) (2026-11-05); also AA-measured $34.12/min (768p I2V v1.1) | permitted with attribution for organizations below an annual-revenue threshold (figure illegible in source); open weights regionally restricted (2026-08-03) | active | Artificial Analysis Image-to-Video v2.1 (open weights): #1 open-weights, Elo 1135 (2026-12-06), Artificial Analysis Image-to-Video v1.1 (768p): #1, Elo 1140 (2026-10-28), Artificial Analysis Text-to-Video (AA-Video-T2V v2.1, open weights): #1, Elo 1158 (2026-10-28) |
| [[flux-3-max]] | api, fal | Text-to-video: $0.17/s at 720p, $0.29/s at 1080p (fal; 50% off through 2026-11-22, regular rates from 2026-11-23) (2026-11-14) | unknown | active | Artificial Analysis Image-to-Video (preliminary, vendor-reported): joint #1 tied with Seedance 2.5, Elo 1139 (2026-10-26) |
| [[sora]] | none | unknown | unknown | shutdown | _none_ |
| [[gemini-omni-flash]] | fal, api | On fal: $0.0273/s (360p), $0.0819/s (720p), $0.1229/s (1080p), $0.2457/s (4K); input tokens $1.50/M. Google direct API: $0.07/s at 720p (2026-12-04) | unknown | active | _none_ |
| [[sana-video]] | open-weights | open weights (free, Apache 2.0) (2026-12-14) | Apache 2.0 — commercial use allowed (2026-12-14) | active | _none_ |
| [[pixverse-v6-max]] | fal, api | fal image-to-video: $0.054/s (360p) to $0.198/s (1080p) without audio, $0.081–$0.252/s with audio; multi-clip no surcharge; an 8-s 1080p clip with audio ~$2.016 (2026-12-16) | unknown | active | _none_ |