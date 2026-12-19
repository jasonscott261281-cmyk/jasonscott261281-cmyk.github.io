---
title: "Riesz Representation of Demonstration-Conditioned Policy Functionals for Measure-Theoretic Adapter Initialization in Frozen-Backbone Visuomotor Fine-Tuning"
authors:
  - "Martín Valcárcel, Diego"
  - "Ceballos, Irene Sofía"
  - "Esteban Montalvo, Álvaro"
  - "Santamaría, Nuria Isabel"
  - "Aranda, Sergio Pablo"
date: 2026-12-01
category: preprints
pdf: rieszinit.pdf
paperurl: /publications/rieszinit/rieszinit.pdf
---

Diego Martín Valcárcel, Irene Sofía Ceballos, Álvaro Esteban Montalvo, Nuria Isabel Santamaría, Sergio Pablo Aranda

Universidad de Cantabria

## Abstract

Low-rank adapter initialization for vision-language-action (VLA) model specialization is conventionally treated as either zero initialization or random Gaussian initialization, ignoring the rich geometric structure imposed by the available demonstrations on the adapter parameter space. We propose RieszInit, a principled initialization strategy derived from the Riesz representation theorem: we model the mapping from demonstrations to optimal adapter corrections as a continuous linear functional on a Hilbert space of demonstration measures, then invoke the Riesz theorem to identify the unique representer element that encodes the functional's action. This representer—a vector in the adapter parameter space—serves as a demonstration-informed initialization that is provably optimal in the sense of minimizing the expected squared distance to the full-data optimizer among all linear initializers. We show that the Riesz representer can be computed in closed form from the demonstration-conditioned kernel mean embedding and the frozen-backbone Gram matrix, requiring no iterative optimization. Experiments on LIBERO, Meta-World, and a physical Kinova Gen3 platform demonstrate that RieszInit reduces convergence time by 41–58% and improves final success rate by 2.4–4.7 percentage points over zero and random initialization, while adding less than 0.8 seconds of one-time preprocessing.