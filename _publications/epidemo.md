---
title: "Epidemiological Contact Tracing on Demonstration Dependency Graphs for Identifying Super-Spreader Trajectories in Replay-Driven Policy Training"
authors:
  - "Prakoso, Dimas Arya"
  - "Wulandari, Sekar Ayu"
  - "Putra, Bagas Mahendra"
  - "Lestari, Citra Puspita"
  - "Ramadhan, Fajar Rizky"
date: 2026-12-01
category: preprints
pdf: epidemo.pdf
paperurl: /publications/epidemo/epidemo.pdf
---

Dimas Arya Prakoso, Sekar Ayu Wulandari, Bagas Mahendra Putra, Citra Puspita Lestari, Fajar Rizky Ramadhan

Universitas Jember (UNEJ)

## Abstract

When a pre-trained Vision-Language-Action (VLA) policy is specialized via experience replay, each demonstration influences gradient updates not only directly but also indirectly through the replay batches in which it co-occurs with other demonstrations. Some demonstrations exert disproportionately large indirect influence—analogous to super-spreader individuals in epidemiological contact networks—because they are frequently retrieved as nearest neighbors and therefore participate in many training batches. We formalize these transitive influence relationships as a demonstration dependency graph and apply epidemiological contact-tracing metrics—basic reproduction number R0, secondary attack rate, and generation interval—to identify super-spreader trajectories. We propose EPIDEMO, a framework that constructs the dependency graph from retrieval logs, computes per-demonstration epidemiological centrality scores, and uses these scores to reweight or quarantine demonstrations whose outsized influence destabilizes training. Experiments on LIBERO, RLBench, and a 6-DoF physical bin-picking setup show that quarantining the top 5% super-spreader demonstrations improves final success rate by 2.8–5.1% and reduces gradient variance by 34%, while removing random demonstrations of the same fraction degrades performance. Ablation studies confirm that epidemiological centrality outperforms standard graph-centrality measures (degree, betweenness, PageRank) for identifying destabilizing demonstrations.