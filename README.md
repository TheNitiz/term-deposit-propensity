# Term Deposit Subscription Propensity Model

Which clients should a bank call first? This project scores each client by how likely they are to subscribe to a term deposit, using only information available **before** the call.

## Data
[UCI Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing), `bank-additional-full.csv`: a Portuguese bank, May 2008 to November 2010. About 11% of clients subscribed. The data is not included in this repository.

## Approach
- Removed 12 duplicate rows and dropped `duration` (known only after the call, so it leaks the answer)
- Stratified 80/20 split; exploration on training data only
- Preprocessing pipeline: `contacted_before` feature, imputation, scaling, one-hot encoding
- Compared logistic regression, random forest and gradient boosting with 5-fold cross-validation
- Tuned gradient boosting with randomised search
- Chose a threshold on out-of-fold scores (target: 60% recall)

## Results

| Model (cross-validation) | PR-AUC | ROC AUC |
|---|---|---|
| Logistic regression | 0.452 | 0.790 |
| Random forest | 0.409 | 0.772 |
| Gradient boosting | 0.470 | 0.799 |
| Gradient boosting, tuned | 0.470 | 0.801 |

**Test set:** PR-AUC 0.494, ROC AUC 0.815, precision 0.449, recall 0.629.

**Business view:** calling the top 20% of clients reaches about 67% of subscribers, 3.3 times better than random calling.

## Limitation: performance over time
Trained on the first 80% of records and tested on the last 20%, ROC AUC falls to 0.634 and recall to 0.251. Subscription behaviour changed a lot over the period, so the model would need monitoring and retraining before real use.

## Run it
1. `pip install -r requirements.txt`
2. Download the data and unzip it so that `bank-additional/bank-additional-full.csv` sits next to the notebook.
3. Open `bank_marketing.ipynb` and run all cells.

## Note on AI use
I used AI tools (Gemini and Claude) for syntax help, parts of the testing and analysis, and for cleaning up the notebook and write-up.
