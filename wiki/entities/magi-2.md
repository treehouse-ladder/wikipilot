---
title: "MAGI-2"
kind: entity
aliases: ["MAGI-2-preview", "sand-ai/MAGI-2-preview", "MAGI2"]
sources:
  - "[[magi-2-preview-326020b4]]"
  - "[[aa-video-i2v-v2-1-leaderboard-top-ai-video-models-a11b5311]]"
last_updated: 2026-12-06
last_verified: 2026-12-02
freshness_window_days: 30
profile: tool
modality: video
tasks: ["text-to-video", "image-to-video", "audio-video-generation"]
vendor: "Sand AI"
model_ids: ["sand-ai/MAGI-2-preview"]
access: ["open-weights"]
open_weights_license: "Apache-2.0"
hardware_floor: unknown
pricing: "open-weights (self-hosted), 307 GB total; no API pricing stated (2026-12-02)"
pricing_source: null
commercial_use: "Apache-2.0 permits commercial use (2026-12-02)"
commercial_use_source: "[[magi-2-preview-326020b4]]"
status: active
status_source: "[[magi-2-preview-326020b4]]"
last_release: 2026-12-02
arena_rank: []
arena_rank_source: []
---

# MAGI-2

## Summary

MAGI-2-preview is a 114-billion-parameter mixture-of-experts unified audio-video generation model from Sand AI, activating just 6 billion parameters per token [[magi-2-preview-326020b4]]. It generates video from a text prompt (T2V) or from a prompt plus a still image (I2V), with sound generated alongside the video [[magi-2-preview-326020b4]]. The Apache 2.0 license and roughly 307 GB of total weights make it the largest Apache-licensed audio-video generation model added to this topic's scope to date [[magi-2-preview-326020b4]]. The hardware floor for running MAGI-2 at full precision is not stated in the ingested source.

> MAGI-2-preview is a 114B-parameter unified audio-video generation model that activates just 6B parameters per token. [[magi-2-preview-326020b4]]

> The inference code generates video from a text prompt (T2V) or from a prompt plus a still image (I2V), with sound generated alongside the video. [[magi-2-preview-326020b4]]

> The repository is released under the Apache 2.0 license. The weights total roughly 307 GB. [[magi-2-preview-326020b4]]

## Disputes

_no contradictions or gaps known yet (last reviewed: 2026-12-02)_

- [[magi-2]] (tool-profile `commercial_use: "Apache-2.0 permits commercial use (2026-12-02)"`, `commercial_use_source: [[magi-2-preview-326020b4]]`) claims MAGI-2 has stated commercial-use terms; [[generative-media-models]] (topic Summary, "Key open caveats") claims MAGI-2 has no stated commercial-use terms for shipping generated assets in a game. The underlying source only states that "the repository" is Apache 2.0. It does not mention commercial use, the weights' license, or rights to generated output, so the entity field may be an inference rather than a stated term. Status: unresolved (confidence: medium; sweep: 2026-12-06)

> The repository is released under the Apache 2.0 license. The weights total roughly 307 GB. [[magi-2-preview-326020b4]]

> From [[generative-media-models]] Summary: "[[magi-2]], [[seed-audio]] and [[mirelo-sfx]] each have **no stated commercial-use terms** for shipping generated assets in a game"

## Open questions

- [ ] What is the hardware floor to run MAGI-2-preview (single-GPU minimum, BF16 vs quantization options), given that the 307 GB weights far exceed a single consumer GPU? No VRAM floor is stated in the HuggingFace model card [[magi-2-preview-326020b4]].
- [ ] Does MAGI-2 hold any Artificial Analysis video arena placement (AA-Video-T2V or AA-Video-I2V), and what is its quality relative to [[seedance]] (I2V #1), [[wan-3]] (T2V leader) and other video models? No arena score has been ingested [[magi-2-preview-326020b4]].
- [ ] What are the latency and throughput characteristics of MAGI-2-preview on modern GPU clusters — does the MoE architecture (6B active/114B total) make it cheaper to serve per token than a dense model of similar quality? [[magi-2-preview-326020b4]]
- [ ] Is the "MAGI-2" that leads AA-Video-I2V-Silent v2.1 (Elo 1153, 2026-12-06) the same model as this entity's open-weights `MAGI-2-preview`, or a separately-hosted MAGI-2 variant? `arena_rank` is left empty until confirmed [[aa-video-i2v-v2-1-leaderboard-top-ai-video-models-a11b5311]].
- [ ] Does MAGI-2 have a public API or hosted endpoint, or is it only available as open weights on Hugging Face?

## See also

- [[generative-media-models]] — parent topic
- [[seedance]] — AA-Video-I2V v1.1 (audio-output) leader; #2 on AA-Video-I2V-Silent v2.1 behind "MAGI-2" as of 2026-12-06
- [[hyperflow-h3-flash]] — open-weights I2V peer (#2 open-weights on AA-Video-I2V v2.1)
- [[wan-3]] — open-weights T2V leader
