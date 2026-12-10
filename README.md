# fraud-detection
# Fraud Detection Analysis: 1 Million Banking Transactions

An exploratory analysis of banking fraud built with Python, Pandas, NumPy and Matplotlib. The project works through four linked datasets (accounts, fraud types, fraud-ring networks and three years of hourly transactions) to find out who commits fraud, how, when, and which signals separate fraudsters from legitimate customers.

Completed for **NDAV741 – Advanced Data Analysis and Visualization**, Sol Plaatje University, 2026.

## Key findings

- **Fraud prevalence:** 17,143 of 1,000,000 transactions were fraudulent (1.71%), but 13,336 of 50,000 accounts (26.7%) are fraudster accounts. Fraudulent accounts commit relatively few fraudulent transactions each, which is consistent with trying to avoid detection.
- **Dominant fraud type:** Card-not-present fraud makes up 34.89% of cases, followed by account takeover (20.02%) and stolen card-present fraud (18.20%).
- **Costliest vs. smallest:** Account takeover has the highest average transaction value (about $1,203). Money laundering has the lowest (about $93.59), which fits the pattern of splitting activity into small amounts to stay under detection thresholds.
- **Risk score works:** Fraudster accounts are concentrated at higher risk scores. `risk_score` and `avg_ip_risk` are the strongest positive correlates of `is_fraudster`, and together they separate the two groups better than either does alone.
- **2FA matters:** Accounts without two-factor authentication show a higher fraud rate. Between 39% and 44% of accounts in each fraud type had no 2FA.
- **Night-time risk:** Fraud peaks between 00:00 and 05:00 across all days of the week, with roughly 40% of each fraud type occurring in that window.
- **Fraud rings:** IP address (28.8%) and email domain (28.1%) are the most common shared attributes linking accounts, and 59.5% of network edges connect two confirmed fraudsters.

## Dataset

**Fraud Detection – 1M Transactions · 7 Fraud Types** by Sergio Nefedov, on Kaggle:
https://www.kaggle.com/datasets/sergionefedov/fraud-detection-1m-transactions-7-fraud-types

The data is synthetic and contains no personally identifiable information. Four files from the dataset are used:

| File | Rows | Columns | Contents |
| --- | --- | --- | --- |
| `account_profiles.csv` | 50,000 | 23 | Behaviour and risk profile per account |
| `fraud_patterns.csv` | 7 | 11 | Summary statistics for each fraud type |
| `network_edges.csv` | 7,411 | 6 | Shared-attribute links between accounts |
| `time_series_stats.csv` | 26,280 | 10 | Hourly transaction and fraud totals, 2022–2024 |

The data files are not included in this repository. See **How to run** for where to put them.

## What the notebook does

1. **Loading and inspection:** reads the four CSV files and checks dimensions, data types, missing values and key distributions.
2. **Cleaning and preparation:** converts the hourly timestamp column to datetime, casts count columns to integers, checks for duplicates, and finds outliers with the IQR method. Outliers are kept on purpose, because in fraud detection the extreme values are the cases that matter most.
3. **Feature engineering:** adds `risk_category` (Low, Medium, High, Critical), `account_age_group`, `credit_utilisation`, and year, month and day-name columns for the time analysis.
4. **Numerical analysis (NumPy):** compares fraudsters and legitimate accounts on risk score, average transaction amount, IP risk and fraud amount, with a Pearson correlation matrix and peak fraud hours.
5. **Pandas analysis:** fraud rate by account type and by risk category, fraud patterns ranked by share, 2FA impact, fraud-ring connection types, the monthly fraud trend, and the top 20 highest-value fraudster accounts.
6. **Visualisation (Matplotlib):** seven chart types, each chosen to fit the question it answers:

| Chart | Shows |
| --- | --- |
| Horizontal bar | Share of fraud by pattern |
| Grouped bar | Average vs. median amount per fraud type |
| Overlapping histogram | Risk score: fraudsters vs. legitimate accounts |
| Line chart with fill | Monthly fraud rate, 2022–2024 |
| Heatmap | Fraud rate by hour of day and day of week |
| Pie chart | Fraud-ring connections by shared attribute |
| Scatter plot | Account risk score vs. IP risk score |

## Tools

Python · Pandas · NumPy · Matplotlib · Jupyter Notebook

## How to run

1. Download the four CSV files from the Kaggle link above.
2. Create a `data/` folder in this repository and place the files in it.
3. Install the libraries:
   ```
   pip install -r requirements.txt
   ```
4. Open the notebook in Jupyter and choose **Run All**.

## Repository contents

- `[your notebook file name].ipynb`: the full analysis
- `requirements.txt`: the Python libraries used
- `README.md`: this file

## Author

Qolani Moloi
