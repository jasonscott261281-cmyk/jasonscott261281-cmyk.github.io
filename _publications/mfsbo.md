---
title: "Multi-Fidelity Surrogate Modeling of Replay Buffer Configurations for Automated Hyperparameter Selection in VLA Specialization"
authors:
  - "Téllez Cárdenas, Mauricio Alejandro"
  - "Robledo Vargas, Ximena Isabel"
  - "Cruz Valenzuela, Emiliano"
  - "Pacheco Solís, Renata Lucía"
date: 2026-12-01
category: preprints
pdf: mfsbo.pdf
paperurl: /publications/mfsbo/mfsbo.pdf
---

Mauricio Alejandro Téllez Cárdenas, Ximena Isabel Robledo Vargas, Emiliano Cruz Valenzuela, Renata Lucía Pacheco Solís

Universidad Veracruzana (UV)

## Abstract

Adapting pre-trained Vision-Language-Action (VLA) models to specific deployment environments requires configuring a complex landscape of replay buffer hyperparameters—buffer capacity, retrieval neighborhood size, embedding compression ratio, replay-to-new-data sampling ratio, and eviction policy—whose joint effect on task performance is expensive to evaluate through full adaptation runs. We introduce Multi-Fidelity Surrogate-Guided Buffer Optimization (MFSBO), a Bayesian optimization framework that constructs a Gaussian process surrogate over the buffer configuration space using multi-fidelity evaluations at varying training horizons. Low-fidelity evaluations (50 gradient steps) provide coarse performance estimates at 1/10th the cost of full runs, while a learned inter-fidelity correlation kernel propagates information across fidelity levels. We derive an augmented expected improvement acquisition function that explicitly accounts for fidelity cost, and prove that the cumulative regret of our multi-fidelity scheme is bounded by O(√(N log N)) under standard regularity assumptions. Experiments on the LIBERO, Meta-World, and FrankaKitchen benchmarks show that MFSBO identifies buffer configurations achieving 95% of oracle performance using only 18% of the total compute budget required by grid search, and outperforms single-fidelity Bayesian optimization by 2.3–4.1 percentage points in final success rate. Physical experiments on a Kinova Gen3 arm validate the approach on five tabletop tasks with 15 demonstrations each.