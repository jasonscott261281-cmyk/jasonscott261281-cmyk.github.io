---
title: "Jacobian Spectrum Analysis of Action Decoder Sensitivity for Input-Aware Adapter Gating in Vision-Language-Action Policy Adaptation"
authors:
  - "Merrivale, Alexander Hugh"
  - "Bellamy, Kiara Simone"
  - "Ashcombe, Nathaniel Owen"
  - "Chandran, Meera Anjali"
date: 2026-12-01
category: preprints
pdf: jga.pdf
paperurl: /publications/jga/jga.pdf
---

Alexander Hugh Merrivale, Kiara Simone Bellamy, Nathaniel Owen Ashcombe, Meera Anjali Chandran

Abedian School of Architecture and Faculty of Society and Design, Bond University

## Abstract

Low-rank adapters injected into Vision-Language-Action (VLA) models apply the same weight perturbation to every input, regardless of how sensitive the action decoder is to that input's particular feature composition. We introduce Jacobian-Gated Adapters (JGA), a method that modulates adapter contributions on a per-input basis using the singular-value spectrum of the action decoder's Jacobian with respect to its input features. For each observation-instruction pair, JGA computes a lightweight approximation of the Jacobian's top-k singular values, derives a scalar sensitivity index, and uses it to gate the adapter output through a learned sigmoidal scaling function. When the frozen model's decoder is already highly sensitive to the input (large singular values), the adapter is attenuated to avoid destabilizing a confident prediction; when sensitivity is low (the input lies in a poorly covered region of the pre-trained feature space), the adapter is amplified to provide the necessary correction. We prove that JGA's gating is equivalent to an input-dependent trust-region constraint on the adapter perturbation, with the trust-region radius inversely proportional to the Jacobian spectral norm. Experiments on LIBERO, Meta-World, and RLBench show that JGA improves mean success rate by 3.6–5.9 points over ungated LoRA while maintaining identical parameter count. Physical experiments on a Franka Emika Panda across five tasks confirm a 4.1-point improvement with negligible inference overhead (<2ms per step).