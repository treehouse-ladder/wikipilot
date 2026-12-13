---
title: "HyperFlow H3 Flash"
kind: entity
profile: tool
modality: video
tasks: ["image-to-video", "text-to-video"]
vendor: "Video Rebirth"
model_ids: ["hyperflow-h3-flash", "hyperflow-h3-flash-fl2va", "hyperflow-h3-flash-ref2va"]
access: ["open-weights"]
open_weights_license: "MiniMax H3 Community License Agreement"
hardware_floor: unknown
pricing: unknown
pricing_source: null
commercial_use: "restricted (not licensed in EU, UK, South Korea, or US without prior MiniMax authorization)"
commercial_use_source: "[[videorebirthai-hyperflow-h3-flash-hugging-face-0d64e297]]"
status: active
status_source: "[[videorebirthai-hyperflow-h3-flash-hugging-face-0d64e297]]"
last_release: 2026-12-06
arena_rank: ["Artificial Analysis AA-Video-I2V v2.1 Open Weights: #2, Elo 1121 (2026-12-06)", "Artificial Analysis AA-Video-I2V-Silent v2.1 Open Weights: #1, Elo 1123 (2026-12-06)"]
arena_rank_source: ["[[aa-video-i2v-v2-1-open-weights-leaderboard-top-ai-video-models-f591b69a]]", "[[aa-video-i2v-v2-1-leaderboard-top-ai-video-models-a11b5311]]"]
sources: ["[[videorebirthai-hyperflow-h3-flash-hugging-face-0d64e297]]", "[[aa-video-i2v-v2-1-open-weights-leaderboard-top-ai-video-models-f591b69a]]", "[[aa-video-i2v-v2-1-leaderboard-top-ai-video-models-a11b5311]]", "[[aa-video-i2v-v2-1-leaderboard-top-ai-video-models-7458c112]]"]
last_updated: 2026-12-13
last_verified: 2026-12-06
freshness_window_days: 30
---

# HyperFlow H3 Flash

## Summary

HyperFlow H3 Flash is Video Rebirth's compressed distillation of MiniMax-H3, available in two variants: a 13.7B fl2va model and a 13.9B ref2va model [[videorebirthai-hyperflow-h3-flash-hugging-face-0d64e297]]. It runs in just 4 to 8 sampling steps without classifier-free guidance, and is distributed as INT8 and GGUF checkpoints for consumer-grade hardware and ComfyUI pipelines [[videorebirthai-hyperflow-h3-flash-hugging-face-0d64e297]]. It produces joint video-and-audio output with synchronized 32 kHz stereo audio and 24 fps video [[videorebirthai-hyperflow-h3-flash-hugging-face-0d64e297]].

On Artificial Analysis it is the #2 open-weights image-to-video model on AA-Video-I2V v2.1 (Elo 1121), behind [[minimax-h3]] (768p, Elo 1135) and ahead of [[pika-h3-flex]] (Elo 1116) [[aa-video-i2v-v2-1-open-weights-leaderboard-top-ai-video-models-f591b69a]], and it leads the open-weights silent I2V board (Elo 1123) [[aa-video-i2v-v2-1-leaderboard-top-ai-video-models-a11b5311]].

> HyperFlow H3 Flash is Video Rebirth's 13.7B (fl2va) / 13.9B (ref2va), 4- to 8-step compressed MiniMax-H3 for joint video and audio generation, distributed as INT8 and GGUF checkpoints. [[videorebirthai-hyperflow-h3-flash-hugging-face-0d64e297]]

> By downloading or using these weights, you accept the MiniMax H3 Community License Agreement. The agreement restricts territory: not licensed in the EU, UK, South Korea, or the US without prior authorization from MiniMax. [[videorebirthai-hyperflow-h3-flash-hugging-face-0d64e297]]

> MiniMax H3 (768p) currently leads among open weights models on AA-Video-I2V v2.1 with an Elo score of 1135, followed by Hyperflow H3 (Elo 1121) and Pika H3 Flex (Elo 1116). [[aa-video-i2v-v2-1-open-weights-leaderboard-top-ai-video-models-f591b69a]]

> Among open-weights models on AA-Video-I2V-Silent v2.1, Hyperflow H3 leads at Elo 1123, ahead of MiniMax H3 (768p) at 1109 and Pika H3 Flex at 1097. [[aa-video-i2v-v2-1-leaderboard-top-ai-video-models-a11b5311]]

Because HyperFlow H3 Flash is derived from MiniMax-H3, it inherits the MiniMax H3 Community License Agreement — a territory-restricted license not cleared for use in the EU, UK, South Korea, or the US without prior authorization from MiniMax [[videorebirthai-hyperflow-h3-flash-hugging-face-0d64e297]]. This makes it not cleanly shippable in a commercial game in those regions without a separate license.

## Disputes

_no contradictions or gaps known yet (last reviewed: 2026-12-06)_

- [[aa-video-i2v-v2-1-open-weights-leaderboard-top-ai-video-models-f591b69a]] claims Hyperflow H3 is an open-weights model ranked #2 among open weights on AA-Video-I2V v2.1 (Elo 1121); [[aa-video-i2v-v2-1-leaderboard-top-ai-video-models-7458c112]] (fetched 2026-10-31) already listed Hyperflow H3 at Elo 1123 on the same board but left it out of the open-weights ranking (MiniMax H3 followed directly by LTX-2.5 Fast at 917), implying it was not then classed as open weights. That also conflicts with `last_release: 2026-12-06`. Weights published after 2026-10-31 would explain the difference, and it is not confirmed that AA's "Hyperflow H3" is the same checkpoint as HyperFlow H3 Flash. Status: unresolved (confidence: low; sweep: 2026-12-13)
  > MiniMax H3 (768p) currently leads among open weights models on AA-Video-I2V v2.1 with an Elo score of 1135, followed by Hyperflow H3 (Elo 1121) and Pika H3 Flex (Elo 1116).
  > Among open-weights models, MiniMax H3 (768p) is first at Elo 1129, followed by LTX-2.5 Fast (917) and LTX-2.5 Pro (909).

## Open questions

- [ ] Does Video Rebirth or any host publish a vendor/API price? Only an Artificial-Analysis-measured hosted cost (~$9.00/min) is known; there is no stated self-serve price [[aa-video-i2v-v2-1-open-weights-leaderboard-top-ai-video-models-f591b69a]].
- [ ] What is the single-GPU VRAM floor for the INT8 / GGUF HyperFlow H3 Flash checkpoints (hardware_floor currently unknown)?

## See also

- [[minimax-h3]]
- [[pika-h3-flex]]
- [[magi-2]]
- [[generative-media-models]]
