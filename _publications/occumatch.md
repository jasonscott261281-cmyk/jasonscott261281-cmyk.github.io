---
title: "Occupation Measure Matching Between Deployment Rollouts and Replay Trajectories for Distributional Fidelity in Post-Training Visuomotor Binding"
authors:
  - "Ellison, Nathaniel Brooks"
  - "Qureshi, Farah Yasmin"
  - "Pembroke, Elliot James"
  - "Ashford, Simone Claire"
  - "Maddox, Caleb Orion"
  - "Haddad, Leila Maren"
date: 2026-08-03
category: preprints
pdf: occumatch.pdf
paperurl: /publications/occumatch/occumatch.pdf
---

Nathaniel Brooks Ellison, Farah Yasmin Qureshi, Elliot James Pembroke, Simone Claire Ashford, Caleb Orion Maddox, Leila Maren Haddad

University of Central Missouri (UCMO)

## Abstract

When a pretrained vision-language-action (VLA) model is specialized to a target site through replay-augmented fine-tuning, the replay buffer's state-action distribution can diverge substantially from the distribution encountered during actual deployment rollouts. This distributional mismatch biases the adapted policy toward replay artifacts rather than deployment-relevant behaviors, degrading real-world success rates. We formalize this mismatch through the lens of occupation measures—the discounted state-action visitation distributions induced by a policy—and propose OccuMatch, a method that explicitly minimizes the integral probability metric (IPM) between the occupation measure of deployment rollouts and the empirical measure of the replay buffer during adapter training. OccuMatch operates by (i) estimating the deployment occupation measure from a small set of on-policy rollouts collected intermittently, (ii) reweighting replay trajectories via density ratio estimation in the frozen-backbone embedding space, and (iii) regularizing the adapter loss with a kernel maximum mean discrepancy (MMD) penalty between the reweighted replay distribution and the deployment distribution. We prove that the reweighted replay gradient is an unbiased estimator of the deployment-distribution gradient under mild support conditions, and we bound the variance overhead of the importance weights. Experiments on LIBERO, Meta-World, and a physical Kinova Gen3 platform show that OccuMatch improves success rate by 3.8–6.2 percentage points over uniform replay while reducing the number of on-policy rollouts required for effective adaptation by 40%.