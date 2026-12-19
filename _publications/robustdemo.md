---
title: "Robust Bayesian Demonstration Weighting Under Model Misspecification in Retrieval-Augmented Visuomotor Imitation"
authors:
  - "Gagnon, Étienne Marc-Antoine"
  - "Desrochers, Maëlle Sophie"
  - "Beaulieu, Félix Olivier"
  - "Bouchard, Amélie Florence"
date: 2026-12-19
category: preprints
pdf: robustdemo.pdf
paperurl: /publications/robustdemo/robustdemo.pdf
---

Étienne Marc-Antoine Gagnon, Maëlle Sophie Desrochers, Félix Olivier Beaulieu, Amélie Florence Bouchard

Université du Québec à Trois-Rivières (UQTR)

## Abstract

Retrieval-augmented fine-tuning of pre-trained Vision-Language-Action (VLA) policies weights incoming demonstrations implicitly through cosine-similarity-based nearest-neighbor scoring. When the frozen encoder's embedding space is misspecified with respect to the target deployment distribution (due to domain shift, sensor degradation, or lighting variation), these similarity scores become unreliable, leading to biased replay batches and degraded adaptation performance. We propose RobustDemo, a Bayesian demonstration weighting framework that replaces point-estimate cosine scores with posterior predictive weights derived from a Dirichlet-Multinomial model over discretized embedding neighborhoods. Our formulation introduces a contamination parameter ε following Huber's ε-contamination model, bounding the influence of any single misspecified demonstration on the posterior. We further derive a closed-form variational approximation that adds negligible overhead (under 2 ms per retrieval call) to the adaptation loop. Experiments on LIBERO, MetaWorld, and a custom kitchen manipulation suite demonstrate that RobustDemo improves success rates by 4.1–7.3% over standard cosine retrieval under moderate domain shift, and by 9.8–14.2% under severe shift, while matching standard retrieval performance when no shift is present. Ablation studies confirm that the contamination parameter and the discretization granularity are the primary factors governing robustness-performance trade-offs.