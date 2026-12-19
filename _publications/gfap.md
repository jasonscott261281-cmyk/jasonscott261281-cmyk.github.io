---
title: "Graph Fourier Analysis of Inter-Layer Feature Coupling for Frequency-Selective Adapter Injection in Visuomotor Policy Adaptation"
authors:
  - "Shibasaki, Takumi"
  - "Endo, Misaki"
  - "Sugawara, Kaito"
  - "Hoshino, Nanako"
  - "Kanzaki, Yuto"
  - "Matsukawa, Rina"
  - "Kurose, Satoshi"
date: 2026-12-01
category: preprints
pdf: gfap.pdf
paperurl: /publications/gfap/gfap.pdf
---

Takumi Shibasaki, Misaki Endo, Kaito Sugawara, Nanako Hoshino, Yuto Kanzaki, Rina Matsukawa, Satoshi Kurose

Graduate School of Engineering, University of Hyogo

## Abstract

Parameter-efficient fine-tuning of Vision-Language-Action (VLA) models injects low-rank adapters uniformly across transformer layers, ignoring the spectral structure of inter-layer feature interactions. We propose Graph Fourier Adapter Placement (GFAP), a method that constructs a weighted graph over transformer layers, where edge weights encode the magnitude of feature coupling between adjacent and non-adjacent layers, and applies Graph Fourier Transform (GFT) analysis to decompose the coupling signal into frequency components. Low-frequency components correspond to slowly varying, globally shared feature structure, while high-frequency components capture localized, layer-specific variations. GFAP allocates adapter rank preferentially to layers whose coupling profiles have high energy in the deployment-sensitive frequency band, identified via a small calibration set. We prove that the GFT-based allocation minimizes an upper bound on the adaptation loss under a spectral smoothness assumption on the optimal weight perturbation. Experiments on LIBERO, Meta-World, and RLBench show that GFAP improves mean success rate by 3.1–5.4 points over uniform LoRA while using 51% fewer trainable parameters. Physical robot experiments on a FANUC CRX-10iA confirm these gains across five industrial manipulation tasks. The spectral analysis further provides interpretable diagnostics: frequency-band energy profiles reveal which layers encode deployment-invariant structure versus deployment-specific features, guiding both adapter placement and architecture understanding.