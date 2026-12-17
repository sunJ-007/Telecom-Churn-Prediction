# Telecom-Churn-Prediction
Telecom Customer Churn Prediction & Proactive Retention Pipeline


Business Problem

Customer attrition in the telecom industry directly erodes recurring revenue and inflates customer acquisition costs (CAC). Rather than analyzing churn after customers leave, the goal of this project was to identify high-risk profiles early—specifically targeting newly onboarded customers—so retention teams can intervene before dissatisfaction leads to cancellation.

Solution & Technical Approach

• Data Preparation: Processed 6,007 historical customer records (vw_churndata), removing identifiers and post-churn leakage fields (Churn_Category, Churn_Reason) while encoding 19 categorical service and contract attributes.
• Predictive Modeling: Trained a Random Forest Classifier (80/20 train-test split) and extracted relative feature importances to pinpoint the primary behavioral and billing indicators of churn.
• Deployment & Scoring: Applied the trained model and fitted encoders to score newly acquired customers (vw_joindata), isolating predicted churners into an actionable predicted_churn.csv target list for CRM campaigns.

Key Results & Business Impact

• 82% Churn Precision & 85% Overall Accuracy: Ensures over 8 out of 10 flagged customers represent genuine churn risks, protecting retention marketing budgets from unnecessary discounting.
• Proactive Onboarding Defense: Enables customer success teams to trigger early check-ins, network quality reviews, or tailored plan upgrades during a customer's vulnerable first few months.
