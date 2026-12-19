---
title: "Uniform Integrability of Retrieval-Weighted Gradient Sequences as a Sufficient Condition for Consistent Vision-Language-Action Adaptation"
authors:
  - "Fairbairn, Lachlan Edward"
  - "Chandrasekar, Anika Rose"
  - "Wycliffe, Benjamin Thomas"
  - "Kavanagh, Sienna Mae"
  - "Narayanan, Arjun Dev"
  - "Winslet, Chloe Margaret"
date: 2026-12-01
category: preprints
pdf: uiclip.pdf
paperurl: /publications/uiclip/uiclip.pdf
---

Lachlan Edward Fairbairn, Anika Rose Chandrasekar, Benjamin Thomas Wycliffe, Sienna Mae Kavanagh, Arjun Dev Narayanan, Chloe Margaret Winslet

Australian Catholic University (ACU)

## Abstract

Retrieval-augmented adaptation of vision-language-action (VLA) models weights each replay gradient by the cosine similarity between the query observation and the retrieved demonstration embedding. These importance-like weights can exhibit heavy tails (a few highly similar retrievals dominate the gradient signal), leading to inconsistent parameter updates that oscillate rather than converge. We identify uniform integrability (UI) of the retrieval-weighted gradient sequence as the precise mathematical condition that separates consistent from inconsistent adaptation. We prove that when the weighted gradient sequence {wₙgₙ} is uniformly integrable, the Cesàro mean of the adapter updates converges in L¹ to the deployment-distribution gradient, guaranteeing consistent adaptation. Conversely, we construct counterexamples showing that without UI, convergence can fail even when the unweighted gradients converge. Building on this analysis, we propose UI-CLIP, a weight-clipping scheme derived from the de la Vallée-Poussin criterion for uniform integrability: we clip retrieval weights using a slowly growing convex function (specifically, w ↦ w · 1[w ≤ h(n)] with h(n) = n¹ᐟ⁴) that provably preserves UI while introducing asymptotically vanishing bias. Experiments on LIBERO, Meta-World, and a physical Kinova Gen3 platform show that UI-CLIP reduces gradient variance by 62–78% and improves final success rate by 2.1–4.6 percentage points over uncorrected retrieval weighting, with improvements most pronounced on tasks with high retrieval weight variance.