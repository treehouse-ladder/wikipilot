---
title: "Hyper3D Rodin"
kind: entity
aliases: ["Rodin", "Rodin Gen-2.5", "Hyper3D", "hyper3d.ai"]
sources:
  - "[[how-hyper3d-rodin-gen-2-5-is-bringing-production-level-control-to-ai-3d-generation-41af1fa2]]"
  - "[[pricing-plans-for-ai-3d-generation-ceafc9f6]]"
  - "[[hyper3d-changelog-latest-rodin-updates-new-features-0b754bd2]]"
  - "[[it-s-leaving-us-rodin-gen-1-5-farewell-f2819db3]]"
last_updated: 2026-12-16
last_verified: 2026-12-16
freshness_window_days: 30
profile: tool
modality: 3d
tasks: ["3d-generation", "smart-low-poly-topology", "3d-native-texturing", "part-level-editing", "batch-generation"]
vendor: "Hyper3D"
model_ids: ["rodin-gen-2.5"]
access: ["web", "api"]
open_weights_license: unknown
hardware_floor: unknown
pricing: "Free $0/mo (direct credits $1.5/credit; Rodin Gen-2.5 Extreme-Low and Low tiers free for non-subscribers from 2026-12-23); Creator $30/mo ($24/mo billed yearly); Business $120/mo ($96/mo billed yearly, adds full API access); Enterprise custom; API usage-based from 0.5 credits/generation (2026-12-16)"
pricing_source: "[[it-s-leaving-us-rodin-gen-1-5-farewell-f2819db3]]"
commercial_use: paid plans include commercial-use rights for generated models (games/products/client projects); Rodin output use not limited by vendor; ChatAvatar output needs separate purchased licence (2026-11-17)
commercial_use_source: "[[hyper3d-rodin-terms-of-service-fdae09c1]]"
status: active
status_source: "[[hyper3d-changelog-latest-rodin-updates-new-features-0b754bd2]]"
last_release: 2026-11-03
arena_rank: []
arena_rank_source: []
---

# Hyper3D Rodin

## Summary

Rodin is Hyper3D's AI-to-3D product; the current generation, Rodin Gen-2.5, is positioned around *control* across the full pipeline — generation speed, geometry complexity, texture quality, local detail, part-level editing, topology and downstream optimization — for game, VFX, real-time, 3D-printing and enterprise workflows [[how-hyper3d-rodin-gen-2-5-is-bringing-production-level-control-to-ai-3d-generation-41af1fa2]]. Its "Smart Low-Poly" topology mode produces animation-ready meshes and supports high-to-low-poly baking with normal maps [[how-hyper3d-rodin-gen-2-5-is-bringing-production-level-control-to-ai-3d-generation-41af1fa2]].

> Rodin Gen-2.5 is designed to bring more control into the full AI-to-3D production pipeline, from generation speed and geometry complexity to texture quality, local detail, part-level editing, topology, and downstream optimization.

> Smart Low-Poly topology generation produces production-ready meshes with proper topology for animation and support for high-poly to low-poly baking with normal maps for real-time performance.

The hyper3d.ai pricing page (October 2026) shows tiered subscription plans and a free credits-based entry tier, confirming both a web app and a public API access path [[pricing-plans-for-ai-3d-generation-ceafc9f6]]. The Business tier ($120/mo or $96/mo billed annually) is described as adding full API access, implying lower tiers have limited or no API access [[pricing-plans-for-ai-3d-generation-ceafc9f6]].

> Free: $0/mo, direct credits at $1.5/credit; Creator: $30/mo ($24/mo annually); Business: $120/mo ($96/mo annually) — adds full API access; Enterprise: custom pricing. [[pricing-plans-for-ai-3d-generation-ceafc9f6]]

Commercial-use terms are not stated in the ingested pricing source; that gap is filed under Open questions.

**Automatic rigging with prompt-editable skeletons added November 2026.** Rodin's November 2026 changelog reveals automatic rigging for characters (humans, animals, fantasy creatures down to individual fingers), prompt-editable skeleton customization ("Add tail bones", "Add ear bones"), and motion preset fine-tuning [[hyper3d-changelog-latest-rodin-updates-new-features-0b754bd2]]. The rigging capability first launched October 23, 2026, with a major prompt-editable update on November 3, 2026, making Rodin a full generation-to-rigging pipeline rather than a geometry-only tool.

> Bring humans, animals, and fantasy creatures to life with automatic rigging—even down to individual fingers. Need a different skeleton? Just describe it. Type Add tail bones or Add ear bones to customize your rig with a prompt. [[hyper3d-changelog-latest-rodin-updates-new-features-0b754bd2]]

> Choose a motion preset to get moving, then fine-tune the animation with interactive controls. [[hyper3d-changelog-latest-rodin-updates-new-features-0b754bd2]]

> If you use Rodin to generate Output, we will not limit your use of such Output, subject to any restrictions set forth in these Agreements, the Applicable Laws and any third-party terms. Paid plans include commercial-use rights, so you can use generated models in games, products, and client projects. [[hyper3d-rodin-terms-of-service-fdae09c1]]

**Free tier expansion for Gen-2.5 Extreme-Low and Low (from 2026-12-23).** When Rodin Gen-1.5 retires on December 23, 2026, the vendor is expanding the free tier to include Gen-2.5 Extreme-Low and Low generation tiers for non-subscribers, while paid plans retain access to higher-quality tiers [[it-s-leaving-us-rodin-gen-1-5-farewell-f2819db3]].

> On December 23, 2026, Rodin Gen-1.5 will officially retire from the Hyper3D platform. With this change, two generation tiers of Rodin Gen-2.5, Extreme-Low and Low, will be free for non-subscribers. [[it-s-leaving-us-rodin-gen-1-5-farewell-f2819db3]]

## Disputes

_no contradictions or gaps known yet (last reviewed: 2026-10-30)_

## Open questions

- [ ] Does Hyper3D Rodin grant full commercial-use rights on paid tiers, and does it offer any open weights? The pricing page does not address licensing [[pricing-plans-for-ai-3d-generation-ceafc9f6]].
- [ ] Does the Creator tier ($30/mo) include any API access, or is API usage restricted to Business and above?
- [ ] fal / Replicate aggregator endpoints — not mentioned on the pricing page.
- [ ] Rodin Gen-2.5 release date.
- [ ] Third-party arena placement.

## See also

- [[ai-in-game-dev]]
- [[3d-tools]]
- [[meshy]]
- [[tripo]]
