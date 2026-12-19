---
title: "Vitali Covering Arguments for Greedy Buffer Compaction with Overlap-Bounded Redundancy in Frozen-Encoder Visuomotor Replay"
authors:
  - "Pramana, I Gusti Ngurah Aditya"
  - "Maharani, Ni Luh Putu Ratih"
  - "Dharmawan, Made Surya"
  - "Lestari, Kadek Ayu Citra"
  - "Pratista, I Wayan Gede"
date: 2026-05-19
category: conferences
pdf: vitalipack.pdf
paperurl: /publications/vitalipack/vitalipack.pdf
---

I Gusti Ngurah Aditya Pramana, Ni Luh Putu Ratih Maharani, Made Surya Dharmawan, Kadek Ayu Citra Lestari, I Wayan Gede Pratista

Universitas Udayana

*Proceedings of the 25th International Conference on Autonomous Agents and Multi-Agent Systems (AAMAS '26), Detroit, USA*

## Abstract

Experience replay buffers for deployment-time specialization of vision-language-action (VLA) models store frozen-backbone embeddings that often exhibit substantial pairwise redundancy: nearby embeddings cover overlapping regions of the observation space and contribute near-identical gradient signals during adapter training. Existing buffer compaction methods—random eviction, reservoir sampling, k-center coresets—lack formal guarantees on the degree of residual overlap after compaction. We propose VitaliPack, a greedy buffer compaction algorithm grounded in the Vitali covering lemma from geometric measure theory. Given a buffer of N embeddings in ℝᵈ, VitaliPack treats each embedding as the center of a ball whose radius is proportional to its local density, then applies the Vitali 5r-covering argument to extract a disjoint subcollection whose 5×-dilations cover the entire buffer. The resulting compact buffer has provably bounded overlap: no region of the embedding space is covered by more than a constant number of retained embeddings, and the total volume covered is within a factor of 5ᵈ of optimal. We further derive a gradient approximation bound showing that the compacted buffer's empirical gradient is an ε-approximation of the full buffer's gradient, with ε controlled by the covering radius. Experiments on LIBERO, RLBench, and a physical xArm platform demonstrate that VitaliPack achieves 4×–8× buffer compression with less than 1.3 percentage points of success rate degradation, outperforming random eviction by 4.8 points, reservoir sampling by 3.2 points, and k-center coresets by 1.7 points at equivalent compression ratios.