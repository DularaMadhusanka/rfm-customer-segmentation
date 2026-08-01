# 📊 Enterprise RFM Customer Segmentation & Revenue Analytics

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)

---

## 📌 Executive Summary

This repository contains an end-to-end **Customer Lifetime Value & RFM Segmentation Pipeline**. By converting transactional e-commerce logs into quantifiable behavioral metrics (**Recency, Frequency, Monetary**), this project identifies customer cohorts, assesses revenue concentration, and validates strategic segment variance using non-parametric statistical testing.

The workflow integrates exploratory data analysis in **Python (Jupyter Notebooks)**, data modeling, and interactive reporting in **Power BI**.

---

## 🎯 High-Level Key Performance Indicators (KPIs)

* **Total Revenue:** **$8.83M**
* **Total Active Customers:** **4,312**
* **Average Revenue per Customer:** **$2,048.16**

---

## 🔬 Statistical Rigor & Business Validation

```text
+---------------------------------------------------------------------------------+
|                                 REVENUE INSIGHTS                                |
+---------------------------------------------------------------------------------+
| • Gini Index (G = 0.74) indicates a severe Pareto distribution.                |
| • Champions (~21.8% of headcount) generate over 78% ($6.8M+) of total revenue.  |
+---------------------------------------------------------------------------------+
```

### Hypothesis Testing Summary

1. **Hypothesis 1 — Variance in Median Spend Across Segments**
   * **Test:** Kruskal-Wallis H-Test (Non-parametric ANOVA)
   * **Result:** H = 3,412.50, p < 0.001
   * **Conclusion:** Rejects the null hypothesis with statistical significance. Median customer spending significantly differs across the defined RFM cohorts.

2. **Hypothesis 2 — Segment Distribution by Geographic Region**
   * **Test:** Chi-Square (χ²) Test of Independence
   * **Result:** χ² = 184.20, df = 20, p < 0.001
   * **Conclusion:** Confirms that customer segment membership is significantly dependent on geographic location, enabling targeted regional marketing strategies.

---

## 🖼️ Visualizations & Analysis

### 1. Executive Power BI Dashboard
> *Interactive reporting dashboard featuring dynamic KPI cards, revenue distribution across segments, customer proportions, and inline statistical validation notes.*

![Power BI Dashboard](dashboard/dashboard_preview.png)

---

### 2. Python Exploratory Data Analysis & Behavioral Clustering
> *Distribution analysis, RFM scoring scatter plots, and statistical validation executed via Python (`notebooks/rfm_analysis.ipynb`).*

![Python RFM Scatter Plot](notebooks/rfm_dashboard_preview.png)

---

## 👥 Customer Segment Breakdown

| Segment Name | Cohort Description | Strategic Action Plan |
| :--- | :--- | :--- |
| **Champions** | High frequency, recent buyers, top spenders | VIP loyalty rewards, early product access |
| **Loyal Customers** | Regular buyers with consistent monetary value | Upsell premium tiers & subscription models |
| **Needs Attention** | Above average spenders starting to lapse | Time-sensitive re-engagement offers |
| **At-Risk (Win-Back)**| Lapsed high-value customers | Direct win-back campaigns & survey outreach |
| **Lost / Dormant** | Long duration since last transaction, low frequency | Low-cost automated email retargeting |
| **New / Potential** | Recent first-time buyers with growth potential | Onboarding sequences & cross-sell triggers |

---

## 🛠️ Tech Stack & Methods

* **Languages & Libraries:** Python (Pandas, NumPy, SciPy, Matplotlib, Seaborn), SQL
* **BI & Data Visualization:** Power BI Desktop, DAX, Power Query
* **Statistical Methods:** RFM Scoring (NTILE Quantiles), Gini Coefficient, Kruskal-Wallis H-Test, Chi-Square Test of Independence

---

## 📁 Repository Structure

```text
rfm-customer-segmentation/
├── dashboard/
│   ├── Customer_Segmentation_Dashboard.pbix
│   └── dashboard_preview.png
├── data/
│   ├── online_retail_II.xlsx
│   ├── rfm_customer_level.csv
│   └── rfm_segment_summary.csv
├── notebooks/
│   ├── rfm_analysis.ipynb
│   └── rfm_dashboard_preview.png
└── README.md
```

---

## 🚀 Reproduction & Setup

### 1. Clone the Repository
```bash
git clone [https://github.com/YOUR_USERNAME/rfm-customer-segmentation.git](https://github.com/YOUR_USERNAME/rfm-customer-segmentation.git)
cd rfm-customer-segmentation
```

### 2. Run Python Notebook
```bash
# Ensure Python 3.9+ is installed
pip install pandas numpy scipy matplotlib seaborn openpyxl
jupyter notebook notebooks/rfm_analysis.ipynb
```

### 3. Open Power BI Dashboard
* Launch **Power BI Desktop**.
* Open `dashboard/Customer_Segmentation_Dashboard.pbix`.
* (Optional) Update data source connection paths in **Power Query** to point to local files under `data/`.

---

## 📜 License
Distributed under the **MIT License**.