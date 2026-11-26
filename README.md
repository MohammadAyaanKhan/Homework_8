# DSCI 552 Homework 8

Author: Mohammad Ayaan Khan (GitHub: MohammadAyaanKhan)

Supervised, semi-supervised and unsupervised learning on the Breast Cancer Wisconsin (Diagnostic) data, and passive versus active learning with SVMs on the banknote authentication data.

## Contents

| Path | Description |
|---|---|
| `notebook/Khan_MohammadAyaan_HW8.ipynb` | Executed notebook with all code, outputs and answers |
| `data/wdbc.data` | Breast Cancer Wisconsin (Diagnostic) data (UCI) |
| `data/wdbc.names` | Description of the breast cancer data set (UCI) |
| `data/data_banknote_authentication.txt` | Banknote authentication data (UCI) |
| `requirements.txt` | Python packages used |

## Problems

1. **Supervised, semi-supervised and unsupervised learning** (Monte-Carlo simulation, M = 30 runs): L1-penalized SVM, self-training SVM with 50% of the labels, k-means (k = 2) as a classifier, spectral clustering (RBF kernel) as a classifier, and a comparison of their accuracy, precision, recall, F1-score and AUC.
2. **Active learning using SVMs**: passive learning versus active learning (adding the points closest to the hyperplane), 50 repetitions of 90 SVMs each, and the averaged learning curves.

## How to run

```bash
pip install -r requirements.txt
cd notebook
jupyter notebook Khan_MohammadAyaan_HW8.ipynb
```

The notebook reads the data through the relative path `../data`. Run it with **Restart & Run All**.
