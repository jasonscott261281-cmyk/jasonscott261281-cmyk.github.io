---
title: "Birkhoff Ergodic Averages of Adapter Gradient Streams for Stationary-Phase Detection in Prolonged Vision-Language-Action Specialization"
authors:
  - "Vávra, Matěj Ondřej"
  - "Havelková, Klára Tereza"
  - "Dvořák, Filip Marek"
  - "Procházková, Veronika Eliška"
date: 2026-12-19
category: preprints
pdf: BEA.pdf
paperurl: /publications/bea/bea.pdf
---

Matěj Ondřej Vávra, Klára Tereza Havelková, Filip Marek Dvořák, Veronika Eliška Procházková

University of West Bohemia (ZČU)

## Abstract

When vision-language-action (VLA) models are specialized to deployment environments through prolonged low-rank adapter training, practitioners face a subtle but consequential decision: when to stop. Standard validation-loss criteria are unreliable with the small demonstration budgets typical of on-site adaptation, and fixed epoch counts ignore the varying convergence dynamics across tasks and environments. We propose BirkhoffStop, an early-stopping criterion rooted in the Birkhoff ergodic theorem that monitors the time-averaged gradient stream of adapter parameters and detects the onset of a stationary phase—the point beyond which continued training yields diminishing returns or risks overfitting. Concretely, we model the sequence of per-step adapter gradients as a measure-preserving dynamical system acting on the parameter tangent space and compute running Birkhoff averages over sliding windows. When the Birkhoff average converges to within a theoretically motivated tolerance of the Cesàro mean, we certify stationarity and terminate training. We derive finite-sample convergence rates for the Birkhoff average under sub-Gaussian gradient noise and establish a connection between the convergence rate and the effective rank of the adapter Hessian. Experiments on LIBERO, RLBench, and a physical Franka Emika Panda platform show that BirkhoffStop halts training within 3% of the oracle-optimal epoch with 94.7% reliability, reducing unnecessary compute by 38–52% compared to fixed schedules while matching or exceeding final task success rates.