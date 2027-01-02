
<div align="center">

# 📊 CUSTOMER CHURN INVESTIGATION

### Turning Customer Data into Actionable Business Insights

**A Data Science & Exploratory Data Analysis Project**

<br/>

<img src="https://img.shields.io/badge/INTERNSHIP-ARROWSTACK-2563EB?style=for-the-badge" />
<img src="https://img.shields.io/badge/PROJECT-01-7C3AED?style=for-the-badge" />
<img src="https://img.shields.io/badge/STATUS-COMPLETED-16A34A?style=for-the-badge" />

<br/><br/>



**Discover Churn Patterns • Analyze Customer Behavior • Improve Retention**

</div>

---


<p align="center">
  <img src="https://img.shields.io/badge/Python-Data%20Analysis-blue?logo=python" />
  <img src="https://img.shields.io/badge/Status-Completed-success" />
  <img src="https://img.shields.io/badge/Focus-EDA-orange" />
  <img src="https://img.shields.io/badge/Dataset-Telco%20Churn-purple" />
</p>

---

## 🎯 Project at a Glance

An exploratory data analysis project to discover **why customers leave a telecommunications company** and identify opportunities to improve customer retention.

## 📂 Dataset Source

<p align="center">
  <a href="https://www.kaggle.com/datasets/blastchar/telco-customer-churn">
    <img src="https://img.shields.io/badge/Download%20Dataset-Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" />
  </a>
</p>

**Dataset:** Telco Customer Churn  
**Platform:** Kaggle  
**Records:** 7,043  
**Features:** 21

🔗 [Access and Download Original Dataset on Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

## 📈 Dataset Overview

| 👥 Total Customers | 📉 Churned | 💚 Retained |
|:---:|:---:|:---:|
| **7,043** | **1,869** | **5,174** |
| Total Records | 26.54% | 73.46% |

**21 original features** · Customer demographics · Services · Contracts · Billing

## 🔍 Key Discoveries

| Customer Segment | Churn Rate |
|---|---:|
| 💳 Electronic Check | **45.29%** |
| 📝 Month-to-Month Contract | **42.71%** |
| 🌐 Fiber Optic Users | **41.89%** |
| 🛠️ No Technical Support | **41.64%** |
| 🆕 New Customers (0–12 months) | **47.44%** |
| ⭐ Senior Citizens | **41.68%** |

## 📊 Churn Comparison

| Segment | Churn Rate |
|---|---:|
| Month-to-Month | 🟥 42.71% |
| One-Year Contract | 🟨 11.27% |
| Two-Year Contract | 🟩 2.83% |

## 💡 What Does the Business Need?

- 🎯 Improve onboarding for new customers.
- 📄 Encourage long-term contracts.
- 🛠️ Improve technical support services.
- 💳 Investigate electronic payment experience.
- ❤️ Develop targeted customer retention strategies.

## ⚙️ Technology Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />
</p>

## 📁 Explore Project Files

| File | Description |
|---|---|
| 📓 [Project 1.ipynb](Project%201.ipynb) | Complete EDA notebook |
| 📄 [Cleaned Dataset](cleaned_customer_churn.csv) | Processed customer data |
| 📋 [Recommendations](customer_churn_recommendations.csv) | Business recommendations |

## 🔬 Project Methodology

<details>
<summary><strong>View the analysis workflow</strong></summary>



## 🔬 Project Methodology

<p align="center">
  <b>End-to-End Customer Churn Analysis Workflow</b>
</p>

```mermaid
flowchart TD
    A(["📂 DATASET COLLECTION<br/>Telco Customer Churn"])
    --> B["🔍 Data Loading & Understanding"]

    B --> C["🧹 Data Cleaning & Preprocessing"]

    C --> D["✅ Data Quality Validation"]

    D --> E["📊 EXPLORATORY DATA ANALYSIS"]

    E --> F["📈 Univariate Analysis"]
    E --> G["🔗 Bivariate Analysis"]
    E --> H["📉 Correlation Analysis"]

    F --> I["👥 Customer Segmentation"]
    G --> I
    H --> I

    I --> J["💡 KEY BUSINESS INSIGHTS"]

    J --> K["🎯 Retention Recommendations"]

    K --> L(["📁 FINAL PROJECT OUTPUTS<br/>Notebook · Cleaned Dataset · Recommendations"])

    style A fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A,stroke-width:2px
    style B fill:#EFF6FF,stroke:#3B82F6,color:#1E40AF
    style C fill:#EFF6FF,stroke:#3B82F6,color:#1E40AF
    style D fill:#DCFCE7,stroke:#16A34A,color:#14532D
    style E fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95,stroke-width:2px
    style F fill:#F3E8FF,stroke:#A855F7,color:#581C87
    style G fill:#F3E8FF,stroke:#A855F7,color:#581C87
    style H fill:#F3E8FF,stroke:#A855F7,color:#581C87
    style I fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:2px
    style J fill:#FFEDD5,stroke:#EA580C,color:#9A3412,stroke-width:2px
    style K fill:#FCE7F3,stroke:#DB2777,color:#831843,stroke-width:2px
    style L fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:2px
```

<p align="center">
  <i>From raw customer data to actionable business insights.</i>
</p>




</details>

<details>
<summary><strong>View data quality results</strong></summary>


## ✅ Data Quality Report

<p align="center">
  <img src="https://img.shields.io/badge/Data_Quality-Validated-success?style=for-the-badge&logo=checkmarx&logoColor=white" />
</p>

<table align="center">
  <tr>
    <td align="center" width="50%">
      <h2>7,043 × 21</h2>
      <b>📊 Original Dataset</b><br/>
      <sub>Rows × Columns</sub>
    </td>
    <td align="center" width="50%">
      <h2>0</h2>
      <b>❌ Missing Values</b><br/>
      <sub>After Cleaning</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <h2>0</h2>
      <b>🔁 Duplicate Rows</b><br/>
      <sub>No duplicate records</sub>
    </td>
    <td align="center" width="50%">
      <h2>0</h2>
      <b>🆔 Duplicate Customer IDs</b><br/>
      <sub>Unique customer records</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <h2>0</h2>
      <b>⚠️ Invalid Negative Numeric Values</b><br/>
      <sub>No negative values in checked numeric columns</sub>
    </td>
  </tr>
</table>

<p align="center">
  <b>✨ Dataset successfully cleaned and validated!</b>
</p>


</details>

<details>

This analysis identifies associations, not causation. Findings are limited to the available dataset and should be validated with additional customer feedback and business data.

</details>

---

<p align="center">
  <strong>🚀 Project 01 · ArrowStack Data Science Internship</strong><br>
  <sub>Explore Data · Discover Patterns · Generate Insights</sub>
</p>
