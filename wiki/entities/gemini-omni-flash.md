---
title: "Gemini Omni Flash"
kind: entity
profile: tool
modality: video
tasks: ["text-to-video", "image-to-video", "video-editing"]
vendor: "Google"
model_ids: ["google/gemini-omni-flash/v1.2/image-to-video", "google/gemini-omni-flash/v1.2/text-to-video", "gemini-omni-1.2-flash"]
access: ["fal", "api"]
open_weights_license: unknown
hardware_floor: unknown
pricing: "On fal: $0.0273/s (360p), $0.0819/s (720p), $0.1229/s (1080p), $0.2457/s (4K); input tokens $1.50/M. Google direct API: $0.07/s at 720p (2026-12-04)"
pricing_source: "[[gemini-omni-flash-1-2-image-to-video-api-on-fal-a2828850]]"
commercial_use: unknown
commercial_use_source: null
status: active
status_source: "[[gemini-omni-1-2-flash-fast-and-cost-effective-with-longer-clips-485654c1]]"
last_release: 2026-12-02
arena_rank: []
arena_rank_source: []
aliases: ["Gemini Omni 1.2 Flash", "Gemini Omni Flash 1.2", "google/gemini-omni-flash", "gemini-omni-1-2-flash"]
sources:
  - "[[gemini-omni-1-2-flash-15-second-video-and-lower-pricing-485654c1]]"
  - "[[gemini-omni-flash-1-2-image-to-video-api-on-fal-a2828850]]"
  - "[[gemini-omni-1-2-flash-fast-and-cost-effective-with-longer-clips-485654c1]]"
  - "[[gemini-omni-flash-model-card-a2cadac0]]"
last_updated: 2026-12-06
last_verified: 2026-12-02
freshness_window_days: 30
---

# Gemini Omni Flash

## Summary

Gemini Omni Flash is Google's video generation model (Gemini 3 series), producing clips with synchronized native audio [[gemini-omni-1-2-flash-15-second-video-and-lower-pricing-485654c1]]. The 1.2 release (November 2026) extended maximum clip length to 15 seconds, improved reference-frame adherence, and reached general availability at a 30% lower price — $0.07/s at 720p via the Google API [[gemini-omni-1-2-flash-fast-and-cost-effective-with-longer-clips-485654c1]].

> Gemini Omni 1.2 Flash adds support for 15-second videos and improved reference adherence, generating video with synchronized native audio. [[gemini-omni-1-2-flash-15-second-video-and-lower-pricing-485654c1]]

> Gemini Omni 1.2 Flash is making it generally available across the Gemini API and Gemini for business, all at a 30% lower cost. [[gemini-omni-1-2-flash-fast-and-cost-effective-with-longer-clips-485654c1]]

On fal, the image-to-video endpoint (`google/gemini-omni-flash/v1.2/image-to-video`) animates a start frame and optionally interpolates to an end frame (capped at 10 s for I2V). The text-to-video endpoint supports 3–15 s at 360p through 4K in 16:9 or 9:16 [[gemini-omni-flash-1-2-image-to-video-api-on-fal-a2828850]]. Input tokens are billed at $1.50/M. At 720p, the fal price ($0.0819/s) differs from the Google API direct price ($0.07/s), which is typical fal markup.

> Gemini Omni Flash 1.2 generates video with synchronized native audio. The image-to-video endpoint animates a start frame; an optional end frame enables interpolation, which caps the clip at 10 seconds. [[gemini-omni-flash-1-2-image-to-video-api-on-fal-a2828850]]

> Pricing: 360p is $0.0273 per second; 720p is $0.0819 per second; 1080p is $0.1229 per second; and 4K is $0.2457 per second. Input tokens are billed at $1.50 per million tokens. [[gemini-omni-flash-1-2-image-to-video-api-on-fal-a2828850]]

The model card (dated 2026-11-05) notes a speech-alteration-on-edit capability that is currently restricted [[gemini-omni-flash-model-card-a2cadac0]].

> Gemini Omni 1.2 Flash is our next step towards models that can create and edit anything from any input - starting with video. [[gemini-omni-flash-model-card-a2cadac0]]

## Disputes

_no contradictions or gaps known yet (last reviewed: 2026-12-04)_

- [[gemini-omni-flash]] frontmatter claims `last_release: 2026-12-02` (no `_source`; the date matches only the fetch date of [[gemini-omni-1-2-flash-15-second-video-and-lower-pricing-485654c1]], which states no release date); [[gemini-omni-flash-model-card-a2cadac0]] claims the Gemini Omni 1.2 Flash model card is dated 2026-11-05 and already lists the Gemini API as a distribution channel, and the topic log of 2026-11-26 recorded a reported Gemini API GA of ~2026-11-05. The 1.2 release cannot be both 2026-11-05 and 2026-12-02. Status: unresolved (confidence: medium; sweep: 2026-12-06)

  > The Gemini Omni 1.2 Flash model card is dated 5 November 2026 and lists the Gemini API as a distribution channel. [[gemini-omni-flash-model-card-a2cadac0]]

  > We're dropping the price by 30%, making it available at $0.07 per second for 720p video. [[gemini-omni-1-2-flash-15-second-video-and-lower-pricing-485654c1]] (no release date stated; fetched 2026-12-02)

## Open questions

- [ ] Does Gemini Omni Flash hold any Artificial Analysis video-generation arena placement (AA-Video-T2V or AA-Video-I2V), and if so where does it rank relative to [[seedance]] (I2V #1) and [[wan-3]] (T2V leader)? [[gemini-omni-1-2-flash-15-second-video-and-lower-pricing-485654c1]] [[gemini-omni-flash-1-2-image-to-video-api-on-fal-a2828850]]
- [ ] What are the commercial-use terms for video generated via Gemini Omni Flash — does Google's standard Developer API TOS allow commercial distribution of generated video in a game or interactive product? [[gemini-omni-flash-1-2-image-to-video-api-on-fal-a2828850]]

## See also

- [[generative-media-models]] — parent topic
- [[video-tools]]
- [[seedance]] — AA-Video-I2V v1.1 (audio-output) leader; #2 on AA-Video-I2V-Silent v2.1 behind MAGI-2 as of 2026-12-06
