# Customer Churn Analysis

End-to-end data science project analyzing customer churn using the Telco Customer Churn dataset — covering data cleaning, exploratory analysis, statistical testing, machine learning, and a Power BI dashboard.

## Key Findings
- **Tenure strongly predicts churn**: churn rate drops steadily from 47.7% for customers in their first year to just 9.5% for customers with 4-6 years of tenure — newer customers are by far the highest risk group.
- **Contract type is the strongest predictor found**: month-to-month customers churn at 42.7%, compared to 11.3% for one-year contracts and only 2.8% for two-year contracts — a ~15x difference between the highest and lowest risk groups.
- **Monthly charges correlate with churn**: customers who churned had a higher average monthly charge (~$80) compared to customers who stayed (~$65), suggesting price sensitivity plays a role in customer attrition.

## Statistical Validation
Both key relationships were tested for statistical significance, not just visual inspection:
- A chi-square test on Contract vs. Churn produced a p-value effectively at zero (5.86 × 10⁻²⁵⁸), confirming contract type has an extremely strong, non-random relationship with churn.
- A t-test on MonthlyCharges vs. Churn produced a p-value of 2.7 × 10⁻⁶⁰, confirming the difference in charges between churned and retained customers is statistically significant, not sampling noise.

## Model Comparison
Two models were built and compared on the same data:
- **Logistic Regression** (baseline): 81.5% accuracy, 68.2% precision, 56.3% recall. Adjusting the classification threshold to 0.3 improved recall to 78.8% at the cost of precision (53.8%) — a deliberate trade-off, since in a subscription business, missing a real churner is more costly than a false alarm.
- **Neural Network (TensorFlow)**: an initial model overfit severely (99.8% training accuracy vs. ~64% validation accuracy). After adding early stopping, the model instead underfit, predicting "no churn" for every customer (0% recall). Logistic Regression outperformed the neural network on every metric — likely because churn in this dataset is driven by a small number of strongly linear relationships (contract type, tenure), which simpler models capture well, while the dataset is too small for a neural network's added complexity to pay off.

## Dashboard
A Power BI dashboard visualizes the key findings for a non-technical audience, including overall churn rate, total customer count, and churn breakdowns by tenure, contract type, and monthly charges.

## Tech Stack
- **Python** — Pandas/NumPy for data cleaning and feature engineering
- **SciPy** — statistical significance testing (chi-square, t-test)
- **Matplotlib/Seaborn** — exploratory visualizations
- **Scikit-learn** — baseline classification model and evaluation metrics
- **TensorFlow** — neural network comparison model
- **Power BI** — interactive business dashboard

## Files
- `eda.ipynb` — full analysis notebook (cleaning, EDA, stats, modeling)
- `churn_cleaned.csv` — cleaned dataset used for analysis and Power BI
- `churn_predictions.csv` — model predictions on the held-out test set
- `churn_dashboard.pbix` — Power BI dashboard file

## Setup
\`\`\`bash
python -m venv venv
venv\Scripts\activate
pip install pandas numpy matplotlib seaborn scikit-learn tensorflow scipy jupyter
jupyter notebook eda.ipynb
\`\`\`