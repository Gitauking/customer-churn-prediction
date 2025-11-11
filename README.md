Customer Churn Prediction Project
📌 Project Overview
This project focuses on predicting customer churn using open retail datasets. The goal was to build a practical, end-to-end workflow that not only produces accurate predictions but also delivers measurable business insights for retention strategies.

We followed a structured pipeline:

Data Exploration (01_data_exploration.ipynb)

Loaded raw CSV data with Pandas.

Inspected columns, checked for missing values, and defined the churn label.

Saved a cleaned dataset into data/processed/.

Feature Engineering (02_feature_engineering.ipynb)

Built RFM metrics (Recency, Frequency, Monetary).

Added behavioral features (average basket size, product usage, activity flags).

Encoded categorical variables into numeric form.

Saved engineered features into data/processed/churn_features.csv.

Modeling (03_modeling.ipynb)

Trained Logistic Regression and Decision Tree models.

Evaluated accuracy, precision, recall, and ROC-AUC.

Saved trained models using joblib for reuse.

Evaluation (04_evaluation.ipynb)

Compared model performance with confusion matrices and ROC curves.

Analyzed feature importance to understand churn drivers.

Connected results to business impact and ROI estimation.

🔍 Business Insights
Recency: Customers inactive for >90 days are significantly more likely to churn.

Frequency: Occasional buyers show higher churn risk compared to frequent buyers.

Monetary Value: Low spenders are more likely to churn, while high-value customers remain loyal.

Activity Flags: Inactive members churn at a much higher rate.

Multi-product customers: Those using multiple products are stickier and less likely to churn.

These insights suggest that targeted retention campaigns should focus on:

Customers with high recency and low frequency.

Low-value customers who could be upsold or re-engaged.

Inactive members who need personalized nudges.

💰 ROI Estimation
Using model recall and campaign effectiveness assumptions:

Baseline churn rate: ~47.3%

Retention campaign effectiveness: ~30%

Average CLV: $250

Estimated impact:

~304 customers saved → $76000 retained revenue.


🛠 Tools & Technologies Used
Python (core language)

Pandas (data manipulation)

NumPy (numerical operations)

Matplotlib & Seaborn (visualizations)

Scikit-learn (modeling, metrics, train/test split)

Joblib (model persistence)

Jupyter Notebooks (workflow organization)

GitHub (version control & project sharing)

✅ Conclusion
This project demonstrates how churn prediction can move beyond reporting into actionable business strategy. By combining RFM analysis, machine learning models, and ROI estimation, we created a framework that:

Identifies at-risk customers.

Provides clear retention strategies.

Quantifies financial impact for stakeholders.