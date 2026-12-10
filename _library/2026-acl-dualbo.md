---
title: "DualBO: Diversity-Aware Candidate Generation and Semantics-Behavior Coupled Bayesian Optimization for Prompt Search"
year: 2027
type: publication
venue: "Proceedings of the 2027 Conference of the European Chapter of the Association for Computational Linguistics (EACL 2027)"
authors: "Ruotian Wu, Ahmad Rashid, Syed Shariyar Murtaza, Utkarsh Soni, Eugene Wen, Pascal Poupart"
external_url: https://arxiv.org/abs/2612.02673v1
pdf_url: https://arxiv.org/pdf/2612.02673v1
code_url: https://github.com/manulife-ai/dualbo
summary: "This paper presents a prompt-search method combining diversity-aware candidate generation with semantics-behavior coupled Bayesian optimization."
---

This paper addresses two limitations of black-box prompt optimization: reflection-based rewriting tends to produce similar local variants, and Bayesian optimization (BO) based only on prompt behavior over a small minibatch can have high posterior uncertainty when observations are sparse.

**Approach:** DualBO first uses staged, strategy-oriented generation to propose distinct rewriting strategies before turning them into prompt candidates, which reduces average pairwise F1 between candidates from 0.68 to 0.32. It then selects candidates with a dual-view Gaussian Process surrogate that combines task-grounded correctness vectors with semantic prompt embeddings.

**Results:** Across 10 runs on ETHOS, ARC, MMLU-Pro, and HotpotQA, DualBO consistently outperforms behavior-only and semantic-only BO and is competitive with reflection-based optimizers while using substantially fewer model calls.

Accepted to EACL 2027.
