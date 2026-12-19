---
title: "Borel-Cantelli Convergence Guarantees for Streaming Buffer Admission Under Stochastic Demonstration Arrivals in Vision-Language-Action Specialization"
authors:
  - "Al-Khatib, Omar Samir"
  - "Al-Masri, Dana Fadi"
  - "Haddadin, Yazan Khaled"
  - "Abu-Rumman, Rawan Nasser"
date: 2025-12-01
category: preprints
pdf: bcc.pdf
paperurl: /publications/bcc/bcc.pdf
---

Omar Samir Al-Khatib, Dana Fadi Al-Masri, Yazan Khaled Haddadin, Rawan Nasser Abu-Rumman

University of Jordan

## Abstract

In deployment-time specialization of vision-language-action (VLA) models, demonstrations arrive as a stochastic stream—teleoperated corrections, human interventions, or autonomous successes and failures—rather than as a fixed batch. The buffer admission policy that decides which arriving demonstrations to store and which to discard has a profound impact on adaptation quality, yet existing methods rely on heuristic criteria (recency, reward magnitude, random reservoir sampling) without formal convergence guarantees. We formalize the streaming admission problem as a sequential hypothesis test on each arriving demonstration's marginal contribution to the buffer's coverage of the deployment embedding space, and we apply the Borel-Cantelli lemma to derive conditions under which the buffer's empirical coverage measure converges almost surely to the deployment occupation measure. Concretely, we propose BC-ADMIT, an admission policy that accepts demonstration n with probability proportional to its novelty—measured as the minimum distance to existing buffer entries in the frozen-backbone embedding space—and show that if the novelty probabilities satisfy a divergence condition (∑ pₙ = ∞) while the squared probabilities satisfy a convergence condition (∑ pₙ² < ∞), then the buffer achieves almost-sure distributional convergence. Experiments on LIBERO, RLBench, and a physical Franka Emika Panda platform demonstrate that BC-ADMIT achieves 3.4–5.9 percentage point improvements over reservoir sampling and recency-based admission at equivalent buffer capacities.