# Bank Customer Churn Analysis Dashboard

## 📊 Project Overview
This repository contains a comprehensive **Bank Customer Churn Analysis Dashboard** built using **Power BI**, **Power Query**, and **DAX**. The project identifies key risk factors contributing to customer attrition, provides actionable data-driven insights, and assists stakeholders in designing proactive retention strategies.

Customer churn is a critical metric for retail banking operations. Retaining an existing customer is significantly more cost-effective than acquiring a new one. This interactive dashboard provides a deep dive into customer demographics, financial behaviors, product engagement, and geographical patterns to segment high-risk customers.

---

## 🛠️ Tech Stack & Architecture
* **Data Visualization:** Power BI Desktop
* **Data Transformation & ETL:** Power Query (M Language)
* **Analytical Computations:** DAX (Data Analysis Expressions) for custom metrics and dynamic time-intelligence calculations
* **Data Model:** Star Schema configuration optimization for performance

---

## 🔑 Key Insights & Analytics Covered
1. **Attrition Metrics:** Overall Churn Rate, Total Churned vs. Active Customers.
2. **Demographic Breakdown:** Breakdown of attrition by age cohorts, gender, and tenure.
3. **Financial Risk Analysis:** Correlation between credit scores, account balances, estimated salaries, and churn propensity.
4. **Product & Engagement Profiling:** Analysis of how product holdings (number of products) and active membership status impact loyalty.
5. **Geographical Mapping:** Regional insights identifying churn hotspots across branches.

---

## 🔍 Recommended Analysis & Analytical Deep Dives

### 1. High-Risk Churn Attributes (Churners vs. Non-Churners)
* **Age Cohorts:** Churn rates are significantly higher among older demographics (specifically the 45–60 age bracket) compared to younger customer segments.
* **Product Engagement:** Customers holding only **1 product** or more than **2 products** exhibit a higher propensity to churn. A sweet spot of 2 products shows maximum retention.
* **Activity Status:** Inactive members churn at nearly double the rate of active members.
* **Predictive Capability:** Yes, churn can be predicted effectively. Machine Learning models (such as Logistic Regression, Random Forests, or XGBoost) can leverage variables like `Age`, `IsActiveMember`, `NumOfProducts`, and `Balance` to classify high-risk profiles.

### 2. Overall Customer Demographics
* **Age & Tenure:** The core customer base is primarily distributed within the 30–45 age range, with a steady distribution across tenures (1 to 10 years).
* **Gender Distribution:** The dataset shows a balanced split, though male customers exhibit slightly higher overall retention rates compared to female customers.

### 3. Cross-Border Account Behavior (Germany vs. France vs. Spain)
* **German Market:** German customers exhibit distinct behavior, showing a significantly higher churn rate compared to France and Spain, often correlated with higher average account balances.
* **French & Spanish Markets:** France represents the largest customer volume with stable, lower churn rates. Spain mirrors French retention patterns closely but with a smaller overall customer footprint.

### 4. Strategic Customer Segmentation
Based on behavioral and financial attributes, the customer base can be segmented into four primary quadrants for targeted marketing:
* **The Core Loyalists:** High balance, active members, holding 2 products, low churn risk. Target with wealth management offers.
* **The At-Risk Transactors:** Inactive, holding 1 product, mid-to-high balance. Highly volatile; target with re-engagement campaigns and product bundles.
* **The Disengaged Youth:** Low tenure, inactive, low balance. Target with digital-first incentives.
* **The High-Value Flight Risks (Primarily German Segment):** High balance, older age demographic, single product holding. Requires immediate proactive relationship management interventions.

## 📐 Key DAX Measures Implemented
The repository leverages optimized DAX formulas for dynamic KPI cards and advanced slicing. Examples include:

```dax
// Calculate Total Customers
Total Customers = COUNT(Bank_Churn[CustomerID])

// Calculate Churn Rate
Churn Rate = DIVIDE(
    CALCULATE(COUNT(Bank_Churn[CustomerID]), Bank_Churn[Exited] = 1),
    [Total Customers],
    0
)

// Active Member Churn Comparison
Active Member Churn = CALCULATE([Churn Rate], Bank_Churn[IsActiveMember] = 1)
```

---

## 📂 Repository Structure
```text
├── Data/
│   └── Bank_Churn.csv          # Raw customer transaction and demographic dataset
├── Dashboard/
│   └── Bank_Churn_Report.pbix  # Power BI Dashboard file
├── Assets/
│   └── screenshots/            # Visual documentation of dashboard tabs
└── README.md                   # Project documentation (this file)
```

---

## 🚀 How to Use the Dashboard
1. Ensure you have **Power BI Desktop** installed.
2. Clone this repository to your local machine.
3. Open the `Bank_Churn_Report.pbix` file located in the `Dashboard/` folder.
4. Interact with visual slices like **Geography**, **Gender**, and **Age Group** to filter reports dynamically.
