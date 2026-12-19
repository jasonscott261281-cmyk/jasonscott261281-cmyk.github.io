---
title: "Fredholm Integral Operator Characterization of Retrieval Kernel Degeneracy in Compressed-Replay Visuomotor Adaptation Pipelines"
authors:
  - "Arrieta, Lucía Belén"
  - "Ferreyra, Tomás Ezequiel"
  - "Pereyra, Valentina Sol"
  - "Ledesma, Joaquín Andrés"
date: 2026-12-01
category: preprints
pdf: spectralguard.pdf
paperurl: /publications/spectralguard/spectralguard.pdf
---

Lucía Belén Arrieta, Tomás Ezequiel Ferreyra, Valentina Sol Pereyra, Joaquín Andrés Ledesma

Universidad de San Andrés (UdeSA)

## Abstract

Retrieval-augmented adaptation of vision-language-action (VLA) models relies on cosine-similarity kernels over frozen-backbone embeddings to recall relevant past demonstrations at deployment time. When the embedding buffer is compressed—via dimensionality reduction, quantization, or aggressive eviction—the induced retrieval kernel may lose rank, causing the associated Fredholm integral operator to become degenerate and collapsing the effective diversity of retrieved batches. We formalize this failure mode by casting the retrieval mechanism as a Fredholm operator of the second kind acting on a Hilbert space of trajectory-conditioned policy corrections, and we derive spectral conditions under which the operator's eigenvalue decay guarantees retrieval diversity or, conversely, signals degeneracy. Building on this analysis, we propose SpectralGuard, a lightweight diagnostic-and-repair module that monitors the leading eigenvalues of the empirical kernel Gram matrix during deployment and applies rank-corrective whitening when spectral concentration exceeds a theoretically motivated threshold. Experiments on the LIBERO benchmark and a physical Franka Emika Panda platform across three compression regimes (PCA, product quantization, coreset eviction) show that SpectralGuard recovers 4.1–7.3 percentage points of success rate lost to kernel degeneracy while adding less than 6 ms of per-retrieval overhead. Our analysis further reveals a phase transition in retrieval effectiveness as a function of buffer compression ratio, providing practical guidelines for practitioners balancing storage and adaptation quality.