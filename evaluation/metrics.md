# Model Evaluation

The fine-tuned RoBERTa model was evaluated on a held-out test split.

| Smell category | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Subjective | 0.73 | 0.79 | 0.76 |
| Ambiguous | 0.54 | 0.59 | 0.57 |
| Vague | 0.53 | 0.94 | 0.67 |
| Non-verifiable | 0.51 | 0.76 | 0.61 |
| Negative | 1.00 | 0.88 | 0.94 |
| Comparative / Superlative | 0.96 | 0.53 | 0.69 |
| Passive Voice | 0.94 | 0.65 | 0.77 |
| **Macro average** | **0.74** | **0.74** | **0.71** |

**Overall macro F1-score: 0.715**

## Evaluation context

- Dataset: 1,394 samples across seven smell categories.
- Test split: 140 samples.
- The training run contained no uploaded real-world requirements; the dataset was primarily LLM-generated synthetic data.
- The test split was held out from this synthetic dataset. These results are preliminary and do not establish performance on real-world SRS documents.
- **0.715 is the macro F1-score, not accuracy.**

A key next step is to create a manually reviewed, real-world test set and evaluate generalization on unseen SRS documents.
