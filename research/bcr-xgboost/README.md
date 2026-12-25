# XGBoost Backdoor Mitigation — Research Overview

**Final Year Design Project (FYDP) · Machine Learning Security · UNSW-NB15**

This public research summary presents the research theme, methodology, recorded outcomes, and limitations. It intentionally contains no source notebooks or implementation code.

[**Open the animated research showcase**](https://asif0319.github.io/Asif0319/research/bcr-xgboost/)

## Research question

Can backdoor behaviour in an XGBoost-based network intrusion detection model be mitigated while retaining useful clean classification performance?

## Selected whole-model repair results

| Approach | Trigger ASR (%) | F1 (%) | Assessment |
|---|---:|---:|---|
| Poisoned XGBoost | 99.995 | 80.637 | Backdoored reference |
| Iterative RF repair | 25.129 | 80.823 | Unsuccessful |
| KNN repair | 67.810 | 81.069 | Unsuccessful |
| Iterative BCR repair | ~25 | ~81 | Unsuccessful; chart estimate |
| Ensemble label repair | **0.806** | **81.231** | **Successful against <5% target** |
| Clean oracle reference | 0.174 | 80.516 | Clean reference |

The successful ensemble label-repair result also reported 83.913% accuracy, 70.103% precision, and 96.559% recall.

## Methodology overview

1. BCR-guided suspicious-record detection.
2. Feature assessment and selected numeric feature reconstruction.
3. Ensemble label verification using Random Forest, Extra Trees, and Logistic Regression.
4. XGBoost retraining and evaluation using ASR and clean classification metrics.

## Earlier shard-based phase

The 1-slice affected shard recorded 100% validation ASR before selective unlearning and 0.09% after unlearning. The unlearned ensemble recorded 93.25% validation accuracy, 93.21% validation F1, and 0.11% validation ASR. The affected shard's test ASR after unlearning was 0.03%. These results are separate from the later whole-model repair comparison.

## Interpretation and limitations

- 0.806% ASR is non-zero; describe it as substantial mitigation, not complete elimination.
- Iterative BCR figures are approximate chart readings.
- The reported results apply to the tested configurations and are not a universal guarantee.
- Clean F1 alone does not demonstrate successful backdoor mitigation.
- Reproduction requires the exact data preparation, trigger setup, split, seeds, and runtime environment.

## Code access

The implementation repository is private. This public folder and the linked showcase are for reading research documentation and results only; they do not provide experiment notebooks.
