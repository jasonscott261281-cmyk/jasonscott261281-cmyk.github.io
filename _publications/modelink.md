---
title: "Mode Connectivity of Adapter Optima Under Varying Retrieval Configurations in Vision-Language-Action Specialization"
authors:
  - "Westbrook, Nolan Patrick"
  - "El-Amin, Safiya Mariam"
  - "Carroway, Ethan Miles"
  - "Bhatnagar, Kavita Renu"
  - "Callow, Dominic Fraser"
date: 2025-12-01
category: preprints
pdf: modelink.pdf
paperurl: /publications/modelink/modelink.pdf
---

Nolan Patrick Westbrook, Safiya Mariam El-Amin, Ethan Miles Carroway, Kavita Renu Bhatnagar, Dominic Fraser Callow

Ontario Tech University

## Abstract

Adapting pre-trained Vision-Language-Action (VLA) models to narrow deployment domains typically involves low-rank adapter fine-tuning augmented with retrieval from a frozen-backbone embedding buffer. Different retrieval hyperparameters—neighbor count k, similarity threshold, and buffer composition—yield adapter weight vectors that occupy distinct basins in parameter space. Whether these basins are connected by low-loss paths, and what this connectivity implies for robustness and ensembling, remains unexplored. We present MODELINK-VLA, a framework that (i) trains a population of specialized adapters under systematically varied retrieval configurations, (ii) constructs piecewise-linear paths and quadratic Bézier curves between pairs of converged adapter solutions, and (iii) evaluates manipulation success rate along these paths on the LIBERO and MetaWorld benchmarks. Our results show that adapters trained with overlapping retrieval neighborhoods are linearly mode-connected with a barrier of less than 1.3% success-rate drop, whereas disjoint neighborhoods induce barriers exceeding 11%. We further demonstrate that averaging adapters along connected paths produces a single checkpoint whose performance matches or exceeds the best individual adapter on four out of five task suites, reducing per-task storage by 4×. Ablation studies isolate the role of buffer overlap fraction, adapter rank, and replay priority in determining connectivity strength. These findings provide both a diagnostic tool for retrieval configuration selection and a practical recipe for checkpoint consolidation in multi-task VLA deployment.