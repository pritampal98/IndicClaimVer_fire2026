# IndicClaimVer Dataset

## 1. Dataset Overview

IndicClaimVer is a multilingual dataset for claim verification and evidence retrieval, developed for the **IndicClaimVer@FIRE 2026** shared task. It covers four language settings: English, Hindi, Bengali, and Hindi-English CodeMix, across three domains: politics, law and order, and health.

The dataset supports three subtasks:

- **Subtask 1A – Closed-domain Evidence Retrieval:** Retrieve and rank the three most relevant passages from a predefined evidence pool.
- **Subtask 1B – Evidence-conditioned Veracity Prediction:** Predict whether the provided evidence `SUPPORTS` or `REFUTES` a claim.
- **Subtask 2 – Open-domain Claim Verification:** Retrieve evidence independently and predict the veracity of a claim.

## 2. Access

**The dataset archive is intended to be password-protected.** To request the password and access the dataset, please complete the [IndicClaimVer Dataset Access Form](https://forms.gle/pDyGfkUYXpXYcGKm7). Ignore this if you already complete the dataset access form.

## 3. File Format and Structure

The dataset is distributed in **JSON** format. Each data file contains a JSON array of records.

```text
IndicClaimVer_Dataset/
├── Subtask_1/
│   ├── Train_Dev/
│   │   ├── train_subtask1.json
│   │   ├── dev_subtask1.json
│   │   └── evidence_pool_train.json
│   └── Test/
│       ├── test_english.json
│       ├── test_hindi.json
│       ├── test_bengali.json
│       ├── test_codemix.json
│       └── evidence_pool_test.json
└── Subtask_2/
    ├── dev_subtask2.json
    └── Test/
        ├── test_english.json
        ├── test_hindi.json
        ├── test_bengali.json
        └── test_codemix.json
```

### Subtask 1: Claims and Evidence

Each claim record contains the following fields:

```json
{
  "ID": "S1/2072",
  "Text": "<claim text>",
  "Evidence": "<gold evidence passage>",
  "Label": "REFUTES"
}
```

The evidence-pool records contain an evidence identifier (`ID`) and an evidence passage (`Evidence` in the training pool; `evidence` in the test pool).

### Subtask 2: Open-domain Claim Verification

Development records contain the claim identifier, text, and veracity label:

```json
{
  "ID": "S2/1001",
  "Text": "<claim text>",
  "Label": "SUPPORTS"
}
```

The test files included in this release also contain reference `Evidence` and `Label` fields for evaluation.

For all subtasks, `Label` is either `SUPPORTS` or `REFUTES`. Claims are retained in their original language and script.

## 4. Evaluation Metrics

| Subtask | Evaluation metrics |
|---|---|
| **Subtask 1A – Evidence Retrieval** | Success@3, MRR@3, nDCG@3 |
| **Subtask 1B – Veracity Prediction** | Macro-F1 (primary), Precision, Recall |
| **Subtask 2 – Open-domain Claim Verification** | Macro-F1 (primary), Precision, Recall |

Subtask 1A metrics evaluate whether the gold evidence is retrieved within the top three results and how highly it is ranked. Subtasks 1B and 2 evaluate predictions over the `SUPPORTS` and `REFUTES` labels using Macro-F1 as the primary metric.

## 5. Required Citations

Please cite the following papers when using the dataset in research publications or other scholarly work.

### IndicClaimBuster

Pritam Pal, Shyamal Krishna Jana, and Dipankar Das. 2025. *IndicClaimBuster: A Multilingual Claim Verification Dataset*. In Proceedings of the 14th International Joint Conference on Natural Language Processing and the 4th Conference of the Asia-Pacific Chapter of the Association for Computational Linguistics, pp. 2478–2489. https://doi.org/10.18653/v1/2025.ijcnlp-long.133

**Paper link:** https://aclanthology.org/2025.ijcnlp-long.133/

### IndicClaimVer@FIRE 2026 Shared Task Overview

Pritam Pal, Saptarshi Ghosh, Dipankar Das, and Biswajit Paul. 2026. *Overview of the IndicClaimVer@FIRE 2026 Shared Task on Claim Verification and Evidence Retrieval for Indian Languages*. In Proceedings of Forum for Information Retrieval Evaluation (FIRE ’26). ACM, New York, NY, USA.

**Paper link:** [Will Update Soon]
