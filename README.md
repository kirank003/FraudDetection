# IEEE Fraud Detection Dashboard

Multi-page Streamlit fraud operations dashboard for monitoring IEEE transaction risk,
exploring model scores, and explaining predictions with SHAP.

## Live App

Streamlit Community Cloud URL: _pending deployment_

## Pages

- Overview: total transactions, total fraud count, detection rate, average fraud amount, and Plotly charts.
- Transaction Explorer: sidebar filters, searchable table, and live risk score by `TransactionID`.
- SHAP Explainer: transaction lookup, SHAP waterfall plot, and plain-English explanation of the top risk drivers.

## Run Locally

```bash
pip install -r requirements.txt
streamlit run fraud_dashboard/app.py
```

## Deploy on Streamlit Community Cloud

1. Push this project to GitHub.
2. In Streamlit Community Cloud, create a new app from the repository.
3. Set the app entry point to `fraud_dashboard/app.py`.
4. Add the deployed app URL above before submission.

Note: `fraud_dashboard/data.csv` is larger than GitHub's normal single-file limit.
For Community Cloud, store the data/model with Git LFS or load them from external storage.
