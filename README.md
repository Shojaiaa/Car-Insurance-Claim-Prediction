# Car insurance claim prediction

I compared five models to predict whether a customer would file an insurance claim. On 2,500 test records, the selected neural network identified **588 of 783 customers who filed a claim**. It missed 195 claims and flagged 209 customers who did not file one.

[View the notebook and saved results](Car_Insurance_Claim_Prediction.ipynb)

## How well did the model identify claims?

| Test metric | Tuned neural network |
| --- | ---: |
| Accuracy | 83.84% |
| Claim precision | 73.78% |
| Claim recall | 75.10% |
| Claim F1 score | 74.43% |

Accuracy counts correct predictions for both groups. For an insurer planning how many claims to review, two other numbers matter. The model flagged 797 customers, of whom 588 filed a claim. It also missed about one in four actual claims.

| Actual outcome | Predicted claim | Predicted no claim | Total |
| --- | ---: | ---: | ---: |
| Claim | 588 | 195 | 783 |
| No claim | 209 | 1,508 | 1,717 |
| Total | 797 | 1,703 | 2,500 |

## How I chose the model

The dataset contains 10,000 customer records with demographic, vehicle and driving information. The target, `OUTCOME`, equals 1 for a claim and 0 otherwise.

1. I used stratified splits to preserve the claim rate across training (6,000 rows), validation (1,500) and testing (2,500).
2. I fitted preprocessing on the training data and compared three random forests using the original features, engineered features and a selected subset of features.
3. I trained a baseline neural network and used Keras Tuner to test 15 configurations. I selected the model by validation accuracy and evaluated the selected checkpoint on the test split.

## What the results leave open

An earlier version of the analysis used the same test split. A fresh sample would provide a stronger test of how the model performs on new customers. If missed claims cost more than extra reviews, the next step is to compare decision thresholds on validation data using those costs.

## Run the analysis

Open the notebook in Jupyter or Google Colab. Place the original `Car_Insurance_Claim.csv` in the working directory or update `DATA_PATH`. The notebook reports the input file hash so you can check which data produced the results. Run the cells in order to repeat preprocessing, model selection and evaluation.

**Tools** · Python, pandas, scikit-learn, TensorFlow, Keras Tuner and Matplotlib

Ali Nedal Odah
