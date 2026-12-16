# smart-motion-detection-group-14
Human activity recognition from smartphone sensors using Random Forest, CNN and LSTM, with encrypted IoT data and attack tests. IoT Group 14.
# Smart Motion Detection – IoT Group 14

Human activity recognition from smartphone sensors (accelerometer, gyroscope and linear acceleration), recorded with the phyphox app.

**Activities:** Walking, Walking Upstairs, Walking Downstairs, Sitting, Standing
**Data:** 6 members (P01–P06) × 5 activities × 3 trials = 90 recordings, 292,029 rows after cleaning
**Kaggle notebook:** https://www.kaggle.com/code/riiayesha/smart-motion-detection-group-14

## Team

| Section | Part | Member |
|---|---|---|
| 1 | Private dataset and Random Forest | Ayesha |
| 2 | CNN and LSTM | Ayesha and Yvone |
| 3 | Public dataset (UCI HAR) | Sidrah |
| 4 | Encryption and attack tests | Bilal and Hiba |
| 5 | Individual testing | Zyle |

## Results

| Test | Result |
|---|---|
| Random Forest, leave-one-person-out | 51.33% (macro F1 0.491) |
| Random Forest, held-out split (4 train / 2 test) | 53.66% |
| Personal models (average of 6 members) | 67.0% |
| CNN, leave-one-person-out | 48.1% |
| LSTM, leave-one-person-out | 39.6% |
| Random Forest on public UCI HAR test set | 90.41% |
| Tampered packets accepted: no encryption / with AES-GCM | 42/42 vs 0/42 |
| Extra data per packet from encryption and signature | +2.0% |

## Repository contents

- `smart-motion-detection-group-15.ipynb` – the full notebook (sections 1–5)
- `.png` files – charts and confusion matrices used in the presentation

## Data

The group dataset is private and is not stored in this repository. It is available to the marker through the private Google Drive / Kaggle dataset links in the portfolio.
The public dataset is UCI HAR (Anguita et al., 2013): https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones

## How to run

Open the Kaggle notebook above, or download the `.ipynb` file, add `Cleaned_Labeled_IoT.csv` and the UCI HAR Dataset as inputs, and run all cells from the top.
Requirements: Python 3, numpy, pandas, matplotlib, scikit-learn, torch, cryptography.
