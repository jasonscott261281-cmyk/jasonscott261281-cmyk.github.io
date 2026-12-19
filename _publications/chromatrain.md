---
title: "Chromatic Number Constraints on Demonstration Conflict Graphs for Interference-Free Parallel Adapter Training"
authors:
  - "Ellsworth, Callum Reid"
  - "Banerjee, Anika Louise"
  - "Corbett, Matthew Elias"
  - "Fernando, Sahana Priyanka"
  - "Merriweather, Oliver James"
date: 2026-12-01
category: preprints
pdf: chromatrain.pdf
paperurl: /publications/chromatrain/chromatrain.pdf
---

Callum Reid Ellsworth, Anika Louise Banerjee, Matthew Elias Corbett, Sahana Priyanka Fernando, Oliver James Merriweather

James Cook University (JCU)

## Abstract

When multiple task-specific adapters of a pre-trained Vision-Language-Action (VLA) model are fine-tuned in parallel on shared hardware, demonstrations from different tasks may produce conflicting gradient directions on shared backbone representations. This gradient interference degrades adapter quality and wastes compute. We formalize the problem by constructing a demonstration conflict graph in which each demonstration is a vertex and an edge connects two demonstrations whose adapter gradients conflict (negative cosine similarity). We prove that an interference-free parallel training schedule—one in which no two conflicting demonstrations are trained simultaneously—corresponds to a proper vertex coloring of this graph, and that the minimum number of parallel streams required equals the graph's chromatic number χ(G). We propose ChromaTrain, a framework that (i) constructs the conflict graph from a gradient probing phase, (ii) computes an approximate coloring via a greedy DSatur heuristic, and (iii) assigns demonstrations to parallel training streams according to their color classes. Experiments on LIBERO, MetaWorld, and a 10-task physical assembly benchmark show that ChromaTrain reduces gradient interference by 72%, improves final success rate by 3.4–6.8% over naïve parallel training, and achieves near-optimal coloring (χ + 1 colors) on conflict graphs with up to 2000 demonstrations. Ablation studies confirm that the conflict threshold, graph sparsification, and the choice of coloring heuristic are the key design parameters.