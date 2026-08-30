# Insurance Data Analysis Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Project Type](https://img.shields.io/badge/Project-Data%20Analytics-blue)
![Domain](https://img.shields.io/badge/Domain-Insurance-2E8B57)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📊 Project Overview

**Insurance Data Analysis Dashboard** is an interactive **Microsoft Power BI** business intelligence project designed to analyze insurance policy, premium, coverage, and claim information.

The dashboard brings important insurance metrics into a single view and allows users to explore the data using interactive filters and visualizations. It is designed to support faster analysis of **policy performance, claim distribution, premium contribution, customer demographics, and policy activity**.

The project is built around a central **`InsuranceData`** dataset and uses Power BI visuals to transform insurance records into an easy-to-understand analytical report.

---

## 🎯 Project Objectives

The main objectives of this dashboard are to:

- Monitor overall **premium, coverage, and claim amounts**.
- Analyze the **number of claims by claim status**.
- Compare **premium amounts across policy types**.
- Understand **claim amounts across different age groups**.
- Analyze the distribution of customers/policies by **gender**.
- Monitor the proportion of **active and inactive policies**.
- Provide policy-level analysis using **Policy Number, Claim Number, and Customer ID** filters.
- Create a clear, interactive dashboard that can support insurance business decisions.

---

## 🗂️ Dashboard Structure

### Interactive Filters

The dashboard includes slicers for:

| Filter | Purpose |
|---|---|
| **Policy Number** | Focus analysis on specific policies |
| **Claim Number** | Investigate individual claims |
| **Customer ID** | Analyze records belonging to a specific customer |

### KPI Cards

The dashboard presents three major financial KPIs:

- **Total Premium Amount**
- **Total Coverage Amount**
- **Total Claim Amount**

These KPIs provide a quick overview of the financial scale represented in the selected data.

### Analytical Visuals

| Visualization | Analysis |
|---|---|
| **Gender Distribution** | Counts records by gender |
| **Claims by Claim Status** | Shows the number of claims under each claim status |
| **Premium Amount by Policy Type** | Compares premium contribution across policy types |
| **Claim Amount by Age Group** | Compares claim amounts across age groups |
| **Active vs Inactive Policies** | Shows policy activity status |
| **Coverage Amount by Policy Type & Claim Status** | Provides a more detailed cross-category view of coverage |

---

## 🧩 Data Model

The report is centered on the following table:

### `InsuranceData`

The dashboard references fields including:

- `PolicyNumber`
- `ClaimNumber`
- `CustomerID`
- `Gender`
- `PolicyType`
- `ClaimStatus`
- `Age Group`
- `Active/Inactive`
- `PremiumAmount`
- `CoverageAmount`
- `ClaimAmount`

These fields support both categorical and financial analysis.

### Data Categories

**Identification**
- Policy Number
- Claim Number
- Customer ID

**Customer / Demographic**
- Gender
- Age Group

**Policy**
- Policy Type
- Active/Inactive Status

**Claims**
- Claim Number
- Claim Status
- Claim Amount

**Financial**
- Premium Amount
- Coverage Amount

---

## 📈 Key Business Questions Answered

This dashboard can be used to answer questions such as:

1. What is the total premium represented in the dataset?
2. What is the total insurance coverage amount?
3. What is the total claim amount?
4. Which claim statuses have the highest number of claims?
5. Which policy types contribute the most premium?
6. Which age groups account for higher claim amounts?
7. How are policies distributed between active and inactive status?
8. How does coverage vary by policy type and claim status?
9. What changes when a specific customer, policy, or claim is selected?
10. Which areas of the insurance portfolio may require further investigation?

---

## 🔍 Analytical Approach

The dashboard follows a simple business intelligence workflow:

```text
Insurance Data
      ↓
Data Preparation
      ↓
Data Modeling
      ↓
Field & Category Analysis
      ↓
KPI Aggregation
      ↓
Interactive Visualizations
      ↓
Business Insights
```

The report uses Power BI's native aggregation and visualization capabilities to summarize the underlying insurance records.

---

## 💼 Business Use Cases

This dashboard can be useful for several insurance-related functions:

### Underwriting
Analyze premium and coverage distribution across different policy types and customer segments.

### Claims Management
Review claim volumes by status and identify categories that may require closer monitoring.

### Portfolio Management
Compare policy activity and premium contribution to understand the overall insurance portfolio.

### Customer Analysis
Use customer, gender, and age-group dimensions to understand the distribution of the analyzed records.

### Management Reporting
Use the KPI cards and summary charts as a compact management-level overview.

---

## 🛠️ Tools & Technologies

- **Microsoft Power BI Desktop**
- **Power BI Report Visualizations**
- **Power BI Data Modeling**
- **Interactive Slicers & Filters**
- **Aggregated Business Metrics**
- **Insurance Analytics**

> **Note:** The report structure was reviewed from the supplied `.pbix` file. The dashboard uses Power BI's built-in aggregation logic for the displayed KPI and chart calculations.

---

## 🎨 Dashboard Design

The report uses Power BI's **Innovate** theme and combines multiple visual types to create a compact analytical dashboard.

The design includes:

- KPI cards for high-level metrics
- Slicers for interactive filtering
- Bar chart for policy-type comparison
- Line chart for age-group claim analysis
- Ribbon chart for claim-status comparison
- Donut chart for active/inactive policy distribution
- Matrix-style visual for multi-dimensional coverage analysis
- Consistent report-level visual formatting

---

## 📸 Dashboard Screenshots

Add screenshots of the Power BI report here after opening `InsuranceDA.pbix` in Power BI Desktop.

### Full Dashboard

```text
docs/images/insurance-dashboard.png
```

### KPI & Filter Section

```text
docs/images/insurance-kpis.png
```

### Claims & Policy Analysis

```text
docs/images/insurance-claims-analysis.png
```

> **Recommended:** Capture screenshots at the full report-page resolution so the visuals remain readable when viewed on GitHub.

---

## 📁 Project Structure

A professional repository can be organized as follows:

```text
Insurance-Data-Analysis/
│
├── InsuranceDA.pbix
├── README.md
│
└── docs/
    └── images/
        ├── insurance-dashboard.png
        ├── insurance-kpis.png
        └── insurance-claims-analysis.png
```

---

## 🚀 How to Use the Dashboard

1. Download or clone this repository.
2. Open **`InsuranceDA.pbix`** using Microsoft Power BI Desktop.
3. Allow Power BI to load the report.
4. Use the slicers for:
   - Policy Number
   - Claim Number
   - Customer ID
5. Select values in the charts to cross-filter other visuals.
6. Review the KPI cards to understand the selected financial totals.
7. Use the policy, claim, demographic, and activity visuals for deeper analysis.

---

## 📌 Recommended Dashboard Enhancements

The current report provides a strong foundation for insurance analysis. The following additions could make it even more suitable for advanced portfolio or management reporting:

### Additional KPIs
- Claim-to-Premium Ratio
- Average Premium per Policy
- Average Claim Amount
- Average Coverage per Policy
- Number of Policies
- Number of Claims
- Claim Approval Rate

### Additional Analysis
- Premium vs. Claim trend over time
- Claims by policy type
- Coverage-to-premium ratio
- Claim frequency by customer segment
- Geographic analysis, if location fields are available
- Top policies by claim amount
- Top policy types by profitability

### Advanced Power BI Features
- Dedicated tooltip pages
- Drill-through pages
- Dynamic KPI cards
- Bookmarks and navigation buttons
- Conditional formatting
- Date-based trend analysis
- Row-level security for role-based reporting

---

## 📊 Suggested KPI Definitions

For future enhancements, the following metrics can provide additional business value:

| KPI | Example Definition |
|---|---|
| **Total Premium** | Sum of all premium amounts |
| **Total Coverage** | Sum of all coverage amounts |
| **Total Claims** | Sum of all claim amounts |
| **Claim-to-Premium Ratio** | Total Claims ÷ Total Premium |
| **Average Claim** | Total Claims ÷ Number of Claims |
| **Average Premium** | Total Premium ÷ Number of Policies |
| **Claim Frequency** | Number of Claims ÷ Number of Policies |

> These additional KPIs are recommendations for future development and are not being presented as existing measures in the supplied report.

---

## ⚠️ Data & Scope Notes

- The analysis is based on the data available inside the supplied **`InsuranceDA.pbix`** report.
- The dashboard should be interpreted according to the source data and its definitions.
- Financial totals are dependent on the records and filters applied in Power BI.
- No unsupported business conclusions or numerical insights are assumed without access to the underlying row-level data.
- If the source data is refreshed or replaced, dashboard results may change accordingly.

---

## 🌟 Project Highlights

- Interactive insurance analytics dashboard
- Financial KPI monitoring
- Claim-status analysis
- Policy-type premium comparison
- Age-group claim analysis
- Active vs. inactive policy analysis
- Customer and policy-level filtering
- Multi-dimensional coverage analysis
- Professional Power BI report design

---

## 📚 Learning Outcomes

This project demonstrates practical skills in:

- Business Intelligence
- Power BI dashboard development
- Data visualization
- KPI design
- Interactive filtering
- Insurance-domain analytics
- Data storytelling
- Business-oriented analytical thinking

---

## 🔮 Future Scope

The dashboard can be expanded into a complete insurance analytics solution by introducing:

1. **Time-series analysis** for premiums and claims.
2. **Customer segmentation** based on policy and claim behavior.
3. **Fraud-risk indicators** using unusual claim patterns.
4. **Predictive analytics** for claim likelihood.
5. **Profitability analysis** by policy type.
6. **Automated Power BI Service refreshes** where supported by the data source.
7. **Role-based dashboards** for management, underwriting, and claims teams.

---

## 👨‍💻 Project

**Project Name:** Insurance Data Analysis Dashboard  
**File:** `InsuranceDA.pbix`  
**Platform:** Microsoft Power BI  
**Domain:** Insurance / Business Intelligence  
**Report Pages:** 1

---

## ⭐ Conclusion

The **Insurance Data Analysis Dashboard** provides a structured and interactive way to understand key insurance metrics from policy, customer, coverage, premium, and claims data.

By combining financial KPIs with claim, policy, demographic, and activity analysis, the report provides a strong foundation for **insurance portfolio monitoring and business intelligence reporting**.

The project can be further enhanced with time-based analysis, advanced KPIs, profitability metrics, predictive analytics, and additional drill-down capabilities.
