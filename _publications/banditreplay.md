---
title: "Stochastic Bandit Formulation of Demonstration Index Selection for Exploration-Aware Replay in Online VLA Specialization"
authors:
  - "Alarcón Figueroa, Nicolás Esteban"
  - "Mardones Silva, Daniela Paz"
  - "Oyarzún Riquelme, Cristóbal Andrés"
  - "San Martín Lagos, Javiera Belén"
  - "Cifuentes Vera, Tomás Ignacio"
  - "Jara Contreras, Emilia Fernanda"
date: 2026-12-01
category: preprints
pdf: banditreplay.pdf
paperurl: /publications/banditreplay/banditreplay.pdf
---

Nicolás Esteban Alarcón Figueroa, Daniela Paz Mardones Silva, Cristóbal Andrés Oyarzún Riquelme, Javiera Belén San Martín Lagos, Tomás Ignacio Cifuentes Vera, Emilia Fernanda Jara Contreras

Universidad de La Frontera (UFRO)

## Abstract

Adapting pre-trained Vision-Language-Action (VLA) models to specific deployment environments relies on selecting which demonstrations to replay from a compressed embedding buffer. Current approaches treat demonstration selection as a static optimization problem, using fixed cosine-similarity rankings or uniform priority schedules. We argue that demonstration selection is inherently sequential and non-stationary: the marginal value of replaying a given demonstration changes as the adapter parameters evolve, and unexplored demonstrations may hold undiscovered value. We formalize this as a stochastic multi-armed bandit problem, where each demonstration index is an arm, the reward is the per-step policy improvement attributable to that demonstration, and the exploration-exploitation trade-off governs whether to replay well-understood high-value demonstrations or probe under-sampled ones. We propose BanditReplay, instantiating both Upper Confidence Bound (UCB1) and Thompson Sampling strategies with Bayesian reward models over demonstration-conditioned gradient norms. Experiments on LIBERO, RLBench, and a 6-DoF physical pick-and-place setup show that BanditReplay with Thompson Sampling improves specialization success rate by 3.7–6.2% over static cosine retrieval and 2.1–4.8% over prioritized experience replay, while requiring 30% fewer replay steps to reach target performance. Ablation studies reveal that the exploration bonus is most valuable in the early adaptation phase and can be safely annealed after approximately 60% of training, and that the bandit formulation remains effective under buffer sizes ranging from 50 to 2000 demonstrations.