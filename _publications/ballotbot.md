---
title: "Ballot-Polling Audit Procedures for Statistical Verification of Reported Manipulation Success Rates in Few-Demonstration Robot Adaptation"
authors:
  - "Montes de Oca, Guillermo Rafael"
  - "Paredes Blanco, Lucía Mercedes"
  - "Castañeda Ruiz, Andrés Felipe"
  - "Fuentes Robles, Noelia Carmen"
date: 2025-12-01
category: preprints
pdf: ballotbot.pdf
paperurl: /publications/ballotbot/ballotbot.pdf
---

Guillermo Rafael Montes de Oca, Lucía Mercedes Paredes Blanco, Andrés Felipe Castañeda Ruiz, Noelia Carmen Fuentes Robles

Universidad de Alcalá (UAH)

## Abstract

Reported manipulation success rates for few-demonstration robot adaptation methods are typically computed from small evaluation sets—often 20 to 50 rollouts per task—yet are presented without confidence intervals or statistical significance tests. We argue that the robotics community lacks a standard protocol for certifying whether a reported success rate reflects true policy competence or is an artifact of evaluation noise. Drawing on risk-limiting audit (RLA) methodology from election verification, we propose BallotBot, a sequential testing framework in which each rollout is treated as a ballot, the reported success rate is the announced outcome, and the audit determines whether the evidence supports the claim at a user-specified risk limit α. We instantiate two audit procedures: a ballot-polling method based on Wald's sequential probability ratio test (SPRT) and a ballot-comparison method that leverages per-rollout predicted success probabilities from a calibrated value head. On LIBERO, RLBench, and a 6-DoF physical manipulation setup, we show that conventional fixed-n evaluation with 20 rollouts fails to detect true success-rate differences below 8% with 80% power, whereas BallotBot-SPRT achieves equivalent detection power with a median of 14 rollouts by exploiting early stopping. We release audit sample-size tables and recommend minimum reporting standards for few-shot robotic manipulation evaluation.