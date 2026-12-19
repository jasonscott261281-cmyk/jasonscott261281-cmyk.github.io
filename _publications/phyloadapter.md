---
title: "Phylogenetic Reconstruction of Adapter Weight Lineages for Tracing Specialization Ancestry Across Sequential Deployment Episodes"
authors:
  - "Ashbury, Mitchell Rowan"
  - "Reddy, Priya Anjali"
  - "Fairweather, Lachlan George"
  - "Carmichael, Bridget Elise"
  - "Chatterjee, Arjun Neil"
  - "Kearney, Madeleine Rose"
  - "Whitely, Connor James"
date: 2025-12-01
category: preprints
pdf: phyloadapter.pdf
paperurl: /publications/phyloadapter/phyloadapter.pdf
---

Mitchell Rowan Ashbury, Priya Anjali Reddy, Lachlan George Fairweather, Bridget Elise Carmichael, Arjun Neil Chatterjee, Madeleine Rose Kearney, Connor James Whitely

Charles Sturt University (CSU)

## Abstract

When a Vision-Language-Action (VLA) policy is specialized sequentially to a series of deployment environments (factory A, then factory B, then factory C), the adapter weights at each stage descend from the previous stage's final checkpoint, forming a lineage. Understanding this lineage is valuable for debugging (which ancestor introduced a regression?), for transfer planning (which historical adapter is the best starting point for a new site?), and for intellectual-property provenance (which organization's data contributed to the current model?). We propose PhyloAdapter, a framework that borrows tools from molecular phylogenetics to reconstruct the evolutionary tree of adapter weight vectors. Each adapter checkpoint is treated as a "species," the flattened weight vector as its "genome," and the pairwise Euclidean distance matrix is used to infer a phylogenetic tree via neighbor-joining and maximum-likelihood methods. We define mutation operators (gradient updates), selection pressure (task loss), and genetic drift (learning-rate noise) in adapter-weight space and show that the resulting trees recover the true deployment order with 94% topological accuracy on synthetic lineages of up to 15 episodes. On real LIBERO and RLBench deployment chains, PhyloAdapter identifies the optimal historical checkpoint for warm-starting a new deployment 2.3× faster than brute-force evaluation, and detects the ancestor responsible for a performance regression in 87% of cases.