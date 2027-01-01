# Cross-Dataset Cyberattack Classification

**Dissertation title:** Cyber Attack Detection through Machine Learning Algorithms Using the CICIoT2023

Can a model trained on one network's attack traffic recognise the same kinds of attack in a different environment?
Logistic Regression, Random Forest and a bidirectional LSTM are trained on CSE-CIC-IDS2018 (enterprise-style traffic)
and tested on CICIoT2023 (IoT traffic). MSc Data Science research project, University of Chester, 2026.

## Key finding

Models scoring about 99.8% accuracy on their own dataset failed on the other one. Adding **labelled target data**
to training recovered much of the performance.

Results on the CICIoT2023 test set (majority-class baseline accuracy: 49.1%):

| Model | Source only: accuracy | Source only: macro F1 | Target-adapted: accuracy | Target-adapted: macro F1 |
|---|---|---|---|---|
| Random Forest | 21.7% | 0.239 | **82.7%** | **0.788** |
| LSTM | 17.8% | 0.174 | 78.1% | 0.669 |
| Logistic Regression | 3.5% | 0.025 | 74.0% | 0.630 |

The adapted results are supervised adaptation, not evidence that a model generalises to unseen environments.
LSTM figures come from the notebook run in this repository and differ slightly from those in the written dissertation.

## Method

- Four attack families: DoS, DDoS, Brute Force, Web Attack (benign traffic excluded)
- 28 features harmonised across the two datasets
- Class-weighted training, temperature scaling fitted on validation data
- Reported: accuracy, balanced accuracy, macro F1, macro false positive rate, RMSE, MAE, bootstrap intervals

## Limitations

- Duplicate and contradictory rows are removed before the data is split, so test data influences cleaning.
- Feature selection uses statistics from the target training data.
- Models are ranked on the external test set, so the ranking is not an independent evaluation.
- Some harmonised features may not measure the same thing in both datasets.
- The LSTM reads features in a fixed order, not a time sequence.
- The CICIoT2023 train/validation/test files come from a third-party Kaggle copy. The notebook calls this split
  "official", but its publisher provenance has not been verified.
- One training run per model; no benign traffic, so this is not a deployable intrusion detector.

## Run it

Built for Kaggle notebooks (Python 3.11, GPU).

1. Add the CICIoT2023 dataset: https://www.kaggle.com/datasets/himadri07/ciciot2023
2. Add CSE-CIC-IDS2018 as one CSV per attack type, using the file names in the configuration cell.
   This prepared copy is not included here.
3. Update the two data paths in the configuration cell and run all cells.

Outside Kaggle: `pip install -r requirements.txt`.

## Files

- `Cyberattack Cross Dataset Classification Updated Code.ipynb`: code and outputs
- [`dissertation.pdf`](dissertation.pdf): full report (administrative appendices removed)
- `requirements.txt`: dependencies

## Data sources

- CSE-CIC-IDS2018, Canadian Institute for Cybersecurity and Communications Security Establishment:
  https://www.unb.ca/cic/datasets/ids-2018.html
- CICIoT2023, Canadian Institute for Cybersecurity (Neto et al., 2023):
  https://www.unb.ca/cic/datasets/iotdataset-2023.html
