# Customer Segmentation & Churn Analysis

## Problem Statement
A telecom company wants to understand the natural groups its customers fall into and predict which customers are likely to churn, so marketing and retention teams can target each segment with tailored strategies.

## Dataset
- **Name:** Telco Customer Churn Dataset
- **Source:** Kaggle (blastchar)
- **Link:** https://www.kaggle.com/datasets/blastchar/telco-customer-churn
- **Rows / Columns:** 7043 rows, 21 columns

## Tools Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- SciPy (chi-square, t-test)

## Workflow
1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Model Building (K-Means Clustering + Logistic Regression)
6. Comparison (with vs. without cluster feature)
7. Insights & Recommendations

## Results
- **Models:** K-Means Clustering (k=4, chosen via elbow method) + Logistic Regression (churn prediction)
- **Key Metric(s):** Logistic Regression — Accuracy = 0.7984, Precision = 0.6500, Recall = 0.5214, F1 = 0.5786 (without cluster feature). Adding the cluster label as a feature did not improve performance (F1 = 0.5765) — a negative result explained below.
- **Top Factors / Drivers:** Contract type (month-to-month customers churn far more than one/two-year contracts), tenure (new customers churn more than long-tenured ones), and monthly charges combined with short tenure (the "New high-spenders at risk" segment churns at 48.2%, by far the highest of any group).

### Customer segments identified

| Segment | Count | Avg Tenure | Avg Monthly Charges | Churn Rate |
|---|---|---|---|---|
| New budget customers | 1703 | 10.2 mo | $31.78 | 24.7% |
| Loyal premium holders | 1904 | 59.5 mo | $93.31 | 15.4% |
| New high-spenders at risk | 2276 | 15.4 mo | $80.78 | **48.2%** |
| Loyal low-spend, stable | 1160 | 53.6 mo | $34.91 | 5.0% |

### Does adding the cluster label improve churn prediction?

| Metric | Without cluster | With cluster |
|---|---|---|
| Accuracy | 0.7984 | 0.7956 |
| Precision | 0.6500 | 0.6405 |
| Recall | 0.5214 | 0.5241 |
| F1 | 0.5786 | 0.5765 |

No — the cluster label is derived entirely from features (tenure, MonthlyCharges, TotalCharges) already present in the model, so it adds no new signal. **Recommended model for deployment: Logistic Regression without the cluster feature** — equal or marginally better performance with a simpler feature set. The value of clustering here is in producing interpretable segments for business strategy, not in boosting predictive accuracy.

## Screenshots
![Elbow Method](Images/elbow_method.png)
*Elbow method justifying k=4 for customer segmentation.*

![Customer Segments](Images/cluster_visualization.png)
*The four segments plotted by tenure and monthly charges.*

![Tenure vs Monthly Charges by Churn](Images/tenure_vs_charges_scatter.png)
*Churn visually concentrates in the low-tenure, high-charge region — confirming the "New high-spenders at risk" segment.*

![Confusion Matrix Comparison](Images/confusion_matrices_comparison.png)
*Logistic Regression performance with vs. without the cluster feature — negligible difference.*

## Business Recommendations by Segment

- **New budget customers (24.7% churn):** Not price-driven — likely low engagement. Offer a free 3-6 month trial of premium add-ons (security, tech support, streaming) to build reliance before reverting to base rate.
- **Loyal premium holders (15.4% churn):** Highest-value segment. Protect with priority support; best target for upselling additional premium services.
- **New high-spenders at risk (48.2% churn):** Short tenure + high cost = highest risk. Offer a 15-20% introductory discount for the first 6-12 months to ease early price shock.
- **Loyal low-spend, stable (5.0% churn):** No retention risk. Opportunity is growth — offer a modest optional upsell given years of demonstrated loyalty.

## Future Improvements
- Try Random Forest or Gradient Boosting for churn prediction and compare against Logistic Regression
- Use silhouette score alongside the elbow method to further validate k=4
- Deploy the churn model as a simple web app for live retention-team use
- Build out the existing Power BI dashboard to include segment-level views

## Author
Suryansh Raghav