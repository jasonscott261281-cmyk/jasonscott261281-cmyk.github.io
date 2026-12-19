---
title: "Sparse Bayesian Estimation of Per-Layer Adaptation Necessity via Automatic Relevance Determination in Visuomotor Transformer Fine-Tuning"
authors:
  - "Jayawardena, Kavindu Lakshan"
  - "Wijesinghe, Tharushi Imalka"
  - "Abeyratne, Dinuka Pasan"
  - "Perera, Nethmi Sewwandi"
  - "Fernando, Ashen Madhuranga"
date: 2026-12-01
category: preprints
pdf: bard.pdf
paperurl: /publications/bard/bard.pdf
---

Kavindu Lakshan Jayawardena, Tharushi Imalka Wijesinghe, Dinuka Pasan Abeyratne, Nethmi Sewwandi Perera, Ashen Madhuranga Fernando

University of Peradeniya

## Abstract

Parameter-efficient fine-tuning of Vision-Language-Action (VLA) models requires deciding which transformer layers to adapt and at what capacity. Existing approaches rely on gradient magnitudes, Fisher information diagonals, or heuristic layer selection, none of which provides a principled uncertainty-aware mechanism for determining whether a given layer requires adaptation at all. We propose Bayesian Adapter Relevance Determination (BARD), a sparse Bayesian framework that places hierarchical priors over per-layer adapter weight matrices and infers their relevance through Automatic Relevance Determination (ARD). Each layer's adapter is parameterized with a shared precision hyperparameter whose posterior, estimated via variational inference, determines whether that layer's adapter contributes meaningfully to adaptation or should be pruned to zero. The ARD mechanism provides a natural Occam's razor: layers whose adaptation is unnecessary are automatically silenced without manual threshold selection. We derive a closed-form variational lower bound and show that the resulting Evidence Lower Bound (ELBO) decomposes into a task-fit term and a per-layer complexity penalty that is interpretable as an adaptation cost. Experiments on LIBERO, Meta-World, and RLBench demonstrate that BARD identifies a sparse subset of 8–12 layers (of 32) as adaptation-critical, achieving 88.1% success on LIBERO-Spatial with 61% fewer trainable parameters than uniform LoRA. Physical experiments on a Franka Emika Panda across five tasks confirm these findings with 94.2% mean success rate.