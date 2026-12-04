---
title: "Gemini Omni Flash"
kind: entity
aliases: ["Gemini Omni 1.2 Flash", "Gemini Omni Flash 1.2", "google/gemini-omni-flash"]
sources:
  - "[[gemini-omni-1-2-flash-15-second-video-and-lower-pricing-485654c1]]"
  - "[[gemini-omni-flash-1-2-image-to-video-api-on-fal-a2828850]]"
last_updated: 2026-12-02
last_verified: 2026-12-02
freshness_window_days: 30
profile: tool
modality: video
tasks: ["text-to-video", "image-to-video"]
vendor: "Google"
model_ids: ["google/gemini-omni-flash/v1.2/image-to-video", "google/gemini-omni-flash/v1.2/text-to-video"]
access: ["fal"]
open_weights_license: unknown
hardware_floor: unknown
pricing: "On fal: $0.0273/s (360p), $0.0819/s (720p), $0.1229/s (1080p), $0.2457/s (4K); input tokens $1.50/M. Google direct: $0.07/s at 720p (2026-12-02)"
pricing_source: "[[gemini-omni-flash-1-2-image-to-video-api-on-fal-a2828850]]"
commercial_use: unknown
commercial_use_source: null
status: active
status_source: "[[gemini-omni-1-2-flash-15-second-video-and-lower-pricing-485654c1]]"
last_release: 2026-12-02
arena_rank: []
arena_rank_source: []
---

# Gemini Omni Flash

## Summary

Gemini Omni Flash is Google's video generation model, producing clips with synchronized native audio up to 15 seconds [[gemini-omni-1-2-flash-15-second-video-and-lower-pricing-485654c1]]. The 1.2 release extended maximum clip length from 10 to 15 seconds, improved reference-frame adherence, and reduced pricing by 30% to $0.07/s at 720p via the Google API [[gemini-omni-1-2-flash-15-second-video-and-lower-pricing-485654c1]].

On fal, the image-to-video endpoint (`google/gemini-omni-flash/v1.2/image-to-video`) animates a start frame and optionally interpolates to an end frame (capped at 10 s for I2V). The text-to-video endpoint supports 3–15 s at 360p through 4K in 16:9 or 9:16 [[gemini-omni-flash-1-2-image-to-video-api-on-fal-a2828850]]. Input tokens are billed at $1.50/M. At 720p, the fal price ($0.0819/s) differs from the Google API direct price ($0.07/s), which is typical fal markup.

> Gemini Omni 1.2 Flash adds support for 15-second videos and improved reference adherence, generating video with synchronized native audio. [[gemini-omni-1-2-flash-15-second-video-and-lower-pricing-485654c1]]

> We're dropping the price by 30%, making it available at $0.07 per second for 720p video. [[gemini-omni-1-2-flash-15-second-video-and-lower-pricing-485654c1]]

> Gemini Omni Flash 1.2 generates video with synchronized native audio. The image-to-video endpoint animates a start frame; an optional end frame enables interpolation, which caps the clip at 10 seconds. Resolution defaults to 720p. The text-to-video endpoint produces 360p, 720p, 1080p or 4K in 16:9 or 9:16, with durations from 3 to 15 seconds. [[gemini-omni-flash-1-2-image-to-video-api-on-fal-a2828850]]

> Pricing: 360p is $0.0273 per second; 720p is $0.0819 per second; 1080p is $0.1229 per second; and 4K is $0.2457 per second. Input tokens are billed at $1.50 per million tokens. [[gemini-omni-flash-1-2-image-to-video-api-on-fal-a2828850]]

## Disputes

_no contradictions or gaps known yet (last reviewed: 2026-12-02)_

## Open questions

- [ ] Does Gemini Omni Flash hold any Artificial Analysis video-generation arena placement (AA-Video-T2V or AA-Video-I2V), and if so where does it rank relative to [[seedance]] (I2V #1) and [[wan-3]] (T2V leader)? Neither the Google blog post nor the fal API page mentions an AA score [[gemini-omni-1-2-flash-15-second-video-and-lower-pricing-485654c1]] [[gemini-omni-flash-1-2-image-to-video-api-on-fal-a2828850]].
- [ ] What are the commercial-use terms for video generated via Gemini Omni Flash — does Google's standard Developer API TOS allow commercial distribution of generated video in a game or interactive product? [[gemini-omni-flash-1-2-image-to-video-api-on-fal-a2828850]]

## See also

- [[generative-media-models]] — parent topic
- [[seedance]] — I2V arena leader
