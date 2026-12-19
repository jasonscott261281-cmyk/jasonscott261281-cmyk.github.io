---
title: "Relative Interior Feasibility of Adapter Polytopes Under Demonstration-Induced Affine Constraints for Certifiable Vision-Language-Action Narrowing"
authors:
  - "Whitaker, Adrian Cole"
  - "Raman, Priya Nandini"
  - "Sinclair, Gabriel Mateo"
  - "Callahan, Evelyn Rose"
  - "Everett, Marcus Julian"
date: 2026-12-19
category: preprints
pdf: polyadapt.pdf
paperurl: /publications/polyadapt/polyadapt.pdf
---

Adrian Cole Whitaker, Priya Nandini Raman, Gabriel Mateo Sinclair, Evelyn Rose Callahan, Marcus Julian Everett

University of Central Florida (UCF)

## Abstract

Low-rank adaptation of vision-language-action (VLA) models at deployment time is typically framed as unconstrained optimization over adapter parameters. We argue that the available demonstrations implicitly define affine half-space constraints on the adapter parameter space, and that the intersection of these constraints forms a polytope whose geometry governs both the feasibility and the certifiability of the resulting specialized policy. We develop PolyAdapt, a framework that (i) constructs the demonstration-induced adapter polytope via per-demonstration gradient inequalities, (ii) tests relative interior feasibility using linear programming to certify that a non-degenerate specialization exists before training begins, and (iii) projects gradient updates onto the polytope's relative interior throughout training to guarantee monotone policy improvement on all demonstrated behaviors. We derive sufficient conditions for relative interior non-emptiness as a function of demonstration count, adapter rank, and task diversity, and show that these conditions tighten known PAC-Bayes generalization bounds for low-rank imitation. Experiments on LIBERO, RLBench, and a physical UR5e platform demonstrate that PolyAdapt provides certifiable non-regression guarantees while matching or exceeding unconstrained baselines in task success rate, and identifies infeasible adaptation requests—where the demonstration set is too sparse or contradictory—before wasting compute.