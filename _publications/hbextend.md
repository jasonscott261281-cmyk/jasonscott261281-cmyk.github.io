---
title: "Hahn-Banach Extension of Demonstration-Conditioned Policy Functionals Beyond Observed Support for Extrapolative Vision-Language-Action Adaptation"
authors:
  - "Hawthorne, Mitchell James"
  - "Wijesinghe, Amara Elise"
  - "Ashcombe, Daniel Robert"
date: 2026-12-01
category: preprints
pdf: hbextend.pdf
paperurl: /publications/hbextend/hbextend.pdf
---

Mitchell James Hawthorne, Amara Elise Wijesinghe, Daniel Robert Ashcombe

Torrens University Australia

## Abstract

Low-rank adapter training for vision-language-action (VLA) model specialization operates exclusively on the support of the available demonstration distribution—the set of observation-action pairs actually demonstrated. When the deployment environment presents observations outside this support (novel object configurations, unseen lighting, shifted camera angles), the adapted policy must extrapolate, yet standard adapter training provides no mechanism for principled extrapolation. We formalize this challenge using the Hahn-Banach theorem from functional analysis: the demonstration set defines a bounded linear functional on a subspace of the observation-action Hilbert space, and the Hahn-Banach theorem guarantees the existence of a norm-preserving extension of this functional to the full space. We propose HB-Extend, a method that computes an approximate Hahn-Banach extension of the demonstration-conditioned policy correction functional by solving a constrained optimization problem: find the adapter parameters that (i) exactly reproduce the demonstrated corrections on the observed support and (ii) have minimal operator norm, which corresponds to the most conservative (smallest-magnitude) extrapolation beyond the support. We show that this reduces to a minimum-norm interpolation problem in the adapter parameter space, solvable in closed form via pseudoinverse computation. Experiments on LIBERO, RLBench, and a physical Franka Emika Panda platform demonstrate that HB-Extend improves out-of-distribution success rate by 6.3–9.8 percentage points over standard adapter training while maintaining in-distribution performance, with the largest gains on tasks with high observation variability.