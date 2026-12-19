---
title: "Queueing-Theoretic Load Balancing of Demonstration Arrivals Across Parallel Adapter Training Streams in Multi-Task Visuomotor Policies"
authors:
  - "Santamaría Rueda, Álvaro Miguel"
  - "Valcárcel Martín, Irene Lucía"
  - "Rebollo Prieto, Sergio Daniel"
  - "Herrero Gil, Marta Isabel"
  - "Villanueva Sanz, Pablo Andrés"
date: 2026-12-01
category: preprints
pdf: queueadapt.pdf
paperurl: /publications/queueadapt/queueadapt.pdf
---

Álvaro Miguel Santamaría Rueda, Irene Lucía Valcárcel Martín, Sergio Daniel Rebollo Prieto, Marta Isabel Herrero Gil, Pablo Andrés Villanueva Sanz

Universidad de Valladolid (UVa)

## Abstract

Multi-task specialization of pre-trained Vision-Language-Action (VLA) models requires fine-tuning separate low-rank adapter modules on demonstrations arriving from concurrent task streams. When demonstrations arrive at heterogeneous and time-varying rates across tasks—as is typical in live production workcells—naïve round-robin or first-come-first-served scheduling of training batches leads to adapter starvation for low-arrival-rate tasks and wasted compute for high-arrival-rate tasks. We formalize this problem as a multi-class M/G/c queueing system in which each task corresponds to an arrival class, each parallel adapter training stream is a server, and the service time distribution is governed by per-task gradient complexity. We propose QueueAdapt, a dispatching policy derived from the cµ-rule generalized to heterogeneous service rates and task-dependent urgency weights defined through adapter staleness. We prove that QueueAdapt minimizes weighted mean sojourn time under Markovian arrivals and validate it empirically on LIBERO (5 suites, 50 tasks), MetaWorld ML-45, and a 12-task physical assembly benchmark. Results show 11–18% reduction in time-to-convergence compared to round-robin and 7–13% improvement in final success rate over first-come-first-served scheduling, with stable performance under bursty arrival patterns modeled as Markov-modulated Poisson processes.