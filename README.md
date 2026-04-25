# Bank Customer Churn Prediction

This project focuses on predicting which bank customers are likely to leave (churn) using machine learning. The idea is to move from reacting after customers leave to identifying them early and taking action in advance.

## Problem

Customer churn is a major challenge for banks. When customers stop using services or switch to competitors, it directly impacts revenue and long-term growth. Instead of treating all customers the same, banks need a way to identify high-risk customers and focus their retention efforts more effectively.

## Approach

I worked with customer-level data and followed a structured approach:

* Cleaned and prepared the dataset
* Removed non-useful columns like CustomerId and Surname
* Converted categorical variables into numerical form
* Created additional features to better capture customer behavior
* Split the data into training and testing sets
* Built and compared different machine learning models
* Evaluated performance using standard metrics
* Generated churn probability scores for each customer

## Feature Engineering

To improve model performance, I created a few additional features such as:

* Balance-to-salary ratio
* Product density (number of products vs tenure)
* Age and tenure interaction
* Customer engagement score

These helped capture patterns that are not obvious from raw data.

## Models Used

* Logistic Regression (baseline model)
* Random Forest (final model for better performance)

## Evaluation Metrics

The models were evaluated using:

* Accuracy
* Precision
* Recall
* F1 Score
* ROC-AUC

This helped ensure the model is not just accurate but also good at identifying actual churn cases.

## Key Insights

* Customers who are inactive are more likely to churn
* Customers with fewer products tend to leave more often
* Engagement plays a big role in retention
* Combining multiple behavioral factors gives better predictions than using demographics alone

## Risk Scoring

Instead of only predicting churn (yes/no), the model assigns a probability score to each customer. Based on this, customers are grouped into:

* High Risk
* Medium Risk
* Low Risk

This makes it easier to prioritize which customers need attention.

## Project Structure

```
bank-churn-prediction/
│
├── data/              # Dataset
├── notebooks/         # Jupyter notebook (EDA + model building)
├── models/            # Saved model and scaler
├── app/               # Streamlit application
├── reports/           # Insights and observations
├── requirements.txt   # Dependencies
└── README.md
```

## How to Run

1. Install dependencies:
   pip install -r requirements.txt

2. Run the Streamlit app:
   streamlit run app/app.py

## Tools & Libraries

* Python
* Pandas, NumPy
* Scikit-learn
* Matplotlib, Seaborn
* Streamlit

## Final Note

This project focuses not just on building a model, but on understanding customer behavior and using those insights to support better business decisions.
