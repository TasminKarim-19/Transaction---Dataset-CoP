# Consistency over Permutations (CoP) for Label Reliability in Function-Level Vulnerability Datasets

A research repository for auditing label reliability in function-level software vulnerability datasets using calibrated CodePTMs and permutation-based agreement analysis.

---

## Overview

This repository contains the implementation and experimental workflow for **Consistency over Permutations (CoP)**, a permutation-based annotation and label-auditing framework for vulnerability datasets.

Instead of depending on a single model, CoP combines calibrated probabilities from multiple pretrained code models and evaluates agreement across all model subsets. This helps identify stable labels, disagreement-heavy samples, and suspicious instances that may require further review.

The framework is designed to support:

- label reliability analysis
- disagreement-aware sample triage
- majority-vote auditing across model permutations
- calibration-aware annotation using CodePTMs
- dataset-level comparison across multiple vulnerability benchmarks

---

## Motivation

Building high-quality vulnerability datasets is expensive and time-consuming because annotation often requires expert review. CoP is designed as a scalable alternative that uses calibrated model agreement to check how reliable dataset labels are before using them in downstream vulnerability detection tasks.

---

## Proposed Method: CoP

For each sample, CoP performs the following steps:

1. obtains calibrated probabilities from multiple CodePTMs  
2. generates all model-subset permutations  
3. applies majority voting within each subset  
4. measures agreement consistency  
5. flags unstable or disagreement-prone samples for further inspection  

This makes CoP useful as a lightweight and scalable dataset auditing framework.

---

## Datasets

The experiments are conducted on four C/C++ vulnerability datasets:

- **MegaVul**
- **CVEFixes**
- **Devign**
- **Big-Vul**

---

## Models

The repository uses the following pretrained code models:

- **CodeBERT**
- **GraphCodeBERT**
- **UniXcoder**
- **Qwen2.5-Coder-1.5B**

---

## Main Results

### Best overall dataset
- **Big-Vul** achieved the strongest overall result in this study.
- Best single-model result: **80.00% Accuracy** and **80.45% F1**
- Best CoP combination result: **78.70% Accuracy** and **80.55% F1**

### MegaVul
- Strong ensemble consistency was observed.
- The full 4-model CoP setup achieved **78.24% F1**
- Unanimous agreement coverage was high, indicating relatively stable labels

### CVEFixes
- More disagreement-heavy than MegaVul
- Best single-model result came from **QwenCoder**
- **66.08% Accuracy** and **64.62% F1**

### Devign
- More difficult and disagreement-prone than MegaVul and Big-Vul
- Best single-model result came from **CodeBERT**
- **66.83% Accuracy** and **61.06% F1**

---

## Repository Structure

```text
cop-label-reliability/
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
│
├── data/
│   ├── raw/
│   │   ├── megavul/
│   │   ├── cvefixes/
│   │   ├── devign/
│   │   └── bigvul/
│   ├── processed/
│   └── splits/
│
├── configs/
│   ├── training/
│   ├── calibration/
│   └── evaluation/
│
├── src/
│   ├── data/
│   │   ├── load_data.py
│   │   ├── preprocess.py
│   │   └── split_data.py
│   ├── models/
│   │   ├── codebert.py
│   │   ├── graphcodebert.py
│   │   ├── unixcoder.py
│   │   └── qwencoder.py
│   ├── calibration/
│   │   ├── temperature_scaling.py
│   │   └── calibrate_probs.py
│   ├── cop/
│   │   ├── permutations.py
│   │   ├── voting.py
│   │   ├── agreement.py
│   │   └── triage.py
│   ├── evaluation/
│   │   ├── metrics.py
│   │   ├── error_analysis.py
│   │   └── compare_cleanlab.py
│   └── utils/
│       ├── seed.py
│       ├── logger.py
│       └── io.py
│
├── notebooks/
│   ├── 01_data_preparation.ipynb
│   ├── 02_model_training.ipynb
│   ├── 03_calibration.ipynb
│   ├── 04_cop_analysis.ipynb
│   ├── 05_error_analysis.ipynb
│   └── 06_plots_tables.ipynb
│
├── results/
│   ├── tables/
│   ├── figures/
│   ├── logs/
│   └── predictions/
│
├── scripts/
│   ├── train_all.sh
│   ├── calibrate_all.sh
│   ├── run_cop.sh
│   └── evaluate_all.sh
│
└── paper/
    ├── manuscript.pdf
    ├── supplementary.pdf
    └── figures/
