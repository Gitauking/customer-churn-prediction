# Customer Churn Prediction Project — Business Impact Report

## 1. Executive Summary
- **Objective:** Predict customer churn and identify at-risk customers.
- **Key Findings:** 
  - Overall churn rate: 47%
  - Model accuracy: 99.6%
  - Top churn drivers: [e.g., High Recency, Low Frequency, Inactivity]
- **Business Value:** Enables proactive retention campaigns targeting high-risk customers.

---

## 2. Data Overview
- **Dataset Source:** [ Kaggle Retail Churn Dataset]
- **Size:** 12878 customers
- **Time Period:** [e.g., Jan 2019 – Dec 2020]
- **Key Variables Used:**
  - Recency (days since last purchase)
  - Frequency (number of purchases)
  - Monetary (total spend)
  - Demographics (age, region, etc.)
  - Engagement (active member flag, promo response)

---

## 3. Modeling Results
- **Models Tested:** Logistic Regression, Decision Tree
- **Performance Metrics:**
  - Logistic Regression: Accuracy 97.5%, Recall 96.8%, AUC 97.0
  - Decision Tree: Accuracy 99.6%, Recall 99.6%, AUC 99.6
- **Best Model Chosen:** [Model Name] due to [reason: e.g., higher recall on churners]

---

## 4. Feature Insights
- **Top Predictors of Churn:**
  - Recency (customers inactive >90 days are XX% more likely to churn)
  - Frequency (low purchase frequency strongly linked to churn)
  - Monetary (low spenders churn at higher rates)
  - Inactivity flag (inactive members churn XX% more often)

---

## 5. Business Recommendations
- **Retention Campaigns:**
  - Target customers with high Recency + low Frequency with personalized offers.
  - Offer loyalty rewards to multi-product customers to reinforce stickiness.
  - Design salary/region-specific promotions for high-risk segments.

- **Operational Actions:**
  - Integrate churn scores into CRM for real-time alerts.
  - Automate monthly churn risk scoring pipeline.

---

## 6. ROI Estimation
- **Baseline Churn Rate:** 47.3%
- **Target Reduction:** e.g., 5% reduction in churn
- **Financial Impact:**
  - Average customer lifetime value (CLV): $250
  - Customers retained:304
  - Estimated savings: $76000 annually

---

## 7. Next Steps
- Deploy churn model into production (batch scoring or API).
- Run A/B test on retention campaigns to measure uplift.
- Expand feature set with external data (seasonality, marketing touchpoints).
- Monitor model drift and retrain quarterly.

---

## 8. Appendix
- Confusion matrices
- ROC curves
- Feature importance charts
- Sample SQL/Pandas queries for churn definition
