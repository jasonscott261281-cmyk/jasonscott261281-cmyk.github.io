---
title: "Tensor Network Decomposition of Multi-Task Adapter Parameter Spaces for Shared-Structure Discovery in VLA Fine-Tuning"
authors:
  - "Huxley, Malcolm Everett"
  - "Whitestone, Aaliyah Noor"
  - "Montoya, Rafael Ignacio"
  - "Calder, Beatrix Louise"
  - "Vaughn, Cyrus Nathaniel"
  - "Markovic, Helena Sofia"
date: 2026-12-19
category: preprints
pdf: tnad.pdf
paperurl: /publications/tnad/tnad.pdf
---

Malcolm Everett Huxley, Aaliyah Noor Whitestone, Rafael Ignacio Montoya, Beatrix Louise Calder, Cyrus Nathaniel Vaughn, Helena Sofia Markovic

University of New Orleans (UNO)

## Abstract

When a Vision-Language-Action (VLA) model must be specialized to multiple manipulation tasks simultaneously, standard parameter-efficient fine-tuning allocates independent low-rank adapters per task, ignoring cross-task structure that could reduce parameter count and improve generalization. We propose Tensor Network Adapter Decomposition (TNAD), a framework that reshapes the collection of per-task adapter weight matrices into a higher-order tensor and factorizes it using tensor-train decomposition, explicitly separating shared structural components from task-specific residuals. The tensor-train cores corresponding to shared modes capture manipulation primitives common across tasks (approach, grasp, retract), while task-specific cores encode the geometric and semantic particularities of individual targets. We derive a rank-selection criterion based on the singular-value spectrum of mode-n unfoldings and prove that the approximation error is bounded by the sum of truncated singular values across modes. Experiments on LIBERO, Meta-World, and RLBench show that TNAD achieves comparable or superior performance to independent per-task LoRA while using 63% fewer total parameters, and that the extracted shared cores transfer to held-out tasks with zero-shot success rates 12.4 percentage points above the pre-trained base model. Physical robot experiments on a UR5e platform confirm these findings across six assembly and pick-and-place tasks.