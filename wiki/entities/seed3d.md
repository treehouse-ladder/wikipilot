---
title: "Seed3D"
kind: entity
aliases: ["Seed3D 3.0", "ByteDance Seed3D", "bytedance/seed3d", "Seed3D v3"]
sources:
  - "[[bytedance-seed3d-3-0-image-to-3d-on-fal-454bb95c]]"
last_updated: 2026-12-16
last_verified: 2026-12-16
freshness_window_days: 30
profile: tool
modality: 3d
tasks: ["image-to-3d", "multi-image-to-3d", "retexture", "pbr-texturing"]
vendor: "ByteDance"
model_ids: ["fal:bytedance/seed3d/v3", "fal:bytedance/seed3d/v3/texture"]
access: ["fal"]
open_weights_license: unknown
hardware_floor: unknown
pricing: unknown
pricing_source: null
commercial_use: unknown
commercial_use_source: null
status: active
status_source: "[[bytedance-seed3d-3-0-image-to-3d-on-fal-454bb95c]]"
last_release: unknown
arena_rank: []
arena_rank_source: []
---

# Seed3D

## Summary

Seed3D (current version Seed3D 3.0) is ByteDance's image- and multi-view-to-3D generator, available on fal under the model id `bytedance/seed3d/v3`. It turns one front view — or up to six views — into a textured 3D model with PBR maps, producing meshes of up to 2.5M faces and textures up to 8K [[bytedance-seed3d-3-0-image-to-3d-on-fal-454bb95c]]. A companion endpoint, `bytedance/seed3d/v3/texture`, is a 3D-to-3D model that applies PBR textures (up to 8K) to a mesh you already have, driven by a reference image [[bytedance-seed3d-3-0-image-to-3d-on-fal-454bb95c]]. Its 2.5M-face / 8K-PBR ceiling places it level with Tencent's cloud-only [[hunyuan3d]] Hy3D 3.6 (2M faces / 8K PBR) on headline capacity, while being reachable through fal's API rather than a vendor-only cloud.

> ByteDance Seed3D 3.0 turns one front view, or up to six views, into a textured 3D model with PBR maps, up to 2.5M faces and 8K textures. [[bytedance-seed3d-3-0-image-to-3d-on-fal-454bb95c]]

> The bytedance/seed3d/v3/texture endpoint textures an existing 3D mesh from a reference image, with PBR maps up to 8K. [[bytedance-seed3d-3-0-image-to-3d-on-fal-454bb95c]]

Pricing, commercial-use/licence terms, hardware floor, a confirmed GA date, and any third-party arena placement are not stated on the fal model page and are recorded as `unknown` pending a sourced value.

## Disputes

_no contradictions or gaps known yet (last reviewed: 2026-12-16)_

## Open questions

- [ ] Per-generation price on fal for `bytedance/seed3d/v3` and the `v3/texture` endpoint.
- [ ] Commercial-use / licence terms for Seed3D 3.0 outputs, and whether a vendor-native (ByteDance) API or open-weights release exists alongside the fal endpoints.
- [ ] Confirmed GA/release date (secondary reporting gave conflicting Dec 2 vs Dec 14 2026 dates).
- [ ] Does Seed3D 3.0's 2.5M-face / 8K-PBR output export clean, animatable topology/UV into Unity/Unreal without manual retopology, or carry the hero-asset cleanup hand-off documented for other generators?
- [ ] Third-party arena placement (Artificial Analysis image-to-3D or equivalent).

## See also

- [[ai-in-game-dev]]
- [[3d-tools]]
- [[hunyuan3d]]
- [[trellis-2]]
- [[meshy]]
- [[tripo]]
