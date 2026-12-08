# Predicting Bank Customer Churn

Algorithmic Machine Learning (Fall 2026), Rutgers Business School
Hibba Ahmed, Terrence Ho, Jibran Savul

## Question and findings

Given recorded customer attributes, predict whether a customer exits the bank. On 33,007 held-out synthetic customer records, tuned LightGBM achieved ROC-AUC 0.8904 and average precision (AP) 0.7348, compared with 0.5000 and 0.2116 for the always-stays baseline. Feature-engineered logistic regression achieved ROC-AUC 0.8752 versus 0.8175 for plain logistic regression. In training-only cross-validation, adding pairwise interactions closed approximately 73% of the remaining ROC-AUC gap to LightGBM. At a cutoff of 0.2046 chosen from training out-of-fold scores, LightGBM identified 80.3% of test-set leavers, with 53.5% precision and 4,873 false positives. These results are specific to the synthetic data; they do not establish real-world performance, causal effects, or an economically optimal retention policy.

## Data

Kaggle Playground Series S4E1, Binary Classification with a Bank Churn Dataset:
https://www.kaggle.com/competitions/playground-series-s4e1

The data is not included in this repository. To get it, sign in to Kaggle, accept the competition rules, and download `train.csv` from the Data tab.

## How to run

1. Put `train.csv` in the same folder as `churn_final_reviewed.ipynb`.
2. Install the package versions from the original run (Python 3.14.6):

   ```
   python -m pip install -r requirements.txt
   ```

3. Open the notebook in Jupyter (install Jupyter separately if needed) and choose Restart Kernel and Run All Cells.

A full run takes about 10–15 minutes, most of it in section 12, which runs randomized hyperparameter searches. Every random step uses seed 0. Small numerical differences are possible with other package versions.

## Repository contents

- `churn_final_reviewed.ipynb`: analysis, methodology, results, limitations and references
- `Bank_Churn_Presentation.pptx`: presentation slides
- `requirements.txt`: package versions from the original executed notebook

AI-use disclosure and references are in the notebook.
