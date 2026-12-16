---
fetched_at: &id001 2026-12-16
freshness_window_days: 365
image_count: 0
kind: source
last_updated: *id001
last_verified: *id001
sha256: 17d88b8b3750d6b7108b285a6778fc073b742daa858682a480d0faed57b174d2
sources: []
title: Introducing the Artificial Analysis Decision Index v2
topic: frontier-models
url: https://artificialanalysis.ai/articles/decision-index-v2
---

## Excerpts

> Introducing the Artificial Analysis Decision Index v2: a new proprietary evaluation, updated benchmarks, and a headline metric that rewards model calibration; 45% of the Index is now built on private datasets, up from 25% in v1.

> The Decision Score measures the average payoff across all thresholds, so it does not depend on choosing a single cutoff. Each question is scored as 50 x (1 + c - (p - c)^2), where p is the probability given to the chosen answer and c is 1 if correct.

> The Decision Index v2.1 is the weighted average of the Decision Score on AA-Paperclip (30%), EvalSafe-O*NET-AA (15%), When2Call (10%), AA-Omniscience-Decision v1.1 (15%) and HLE-MultiChoice v1.1 (15%), and the Symmetry Score on AA-Symmetry (15%).

> We have retained When2Call from NVIDIA in the Index at a decreased weighting of 10% (down from 25%), and removed WildGuardTest given its high saturation.

> Claude Haiku 5.5 (Max) scores 77 and GPT-6 Luna (Max) scores 76 on Decision Index v2, putting them about 3 points ahead of Drex Max v1.1 and GLiDE v1.2, which score 73.