# 🧭 Zillow U.S. Housing Market EDA — Project Overview & Task Breakdown

## 🏠 Project Title
**Zillow U.S. Housing Market Analysis (2000–2025)**  
_Exploratory Data Analysis (EDA) using Zillow’s Home Value Index (ZHVI) to uncover national and regional housing market trends._

---

## 🎯 Project Objective
The goal of this analysis is to explore Zillow’s **Home Value Index (ZHVI)** dataset to understand how housing prices have evolved across the United States over the past 25 years.  
By performing this exploratory analysis, we aim to identify **growth patterns, regional disparities, market volatility, and cyclical behaviors** that define the U.S. housing landscape.

This analysis provides valuable insights for:
- 🏦 **Investors** — identifying stable vs. high-growth regions  
- 🏘️ **Policymakers** — understanding affordability and long-term housing trends  
- 💼 **Real estate platforms** — visualizing consumer markets and demand shifts  

---

## 🧩 Dataset Description

**Source:** [Zillow Research Data Portal](https://www.zillow.com/research/data/)  
**Dataset:** Zillow Home Value Index (ZHVI) — Metro and U.S. Levels  
**Coverage:** 2000–2025 (monthly data)  
**Metric:** Typical home value (35th–65th percentile range), seasonally adjusted  
**Geographic Coverage:** All major U.S. metros and national aggregates  

### 📘 Key Dataset Details
- **ZHVI:** Measures the typical home value for a region’s middle housing tier.  
- **Top-tier ZHVI:** Homes within the 65th–95th percentile range.  
- **Bottom-tier ZHVI:** Homes within the 5th–35th percentile range.  
- **Mortgage & Total Payment:** Estimated monthly costs including taxes and insurance.  
- Since **January 2023**, ZHVI uses the **Neural Zestimate** (AI-driven valuation model).

---

## 🧹 Data Preparation Tasks
| Step | Description |
|------|--------------|
| **1. Data Loading** | Load Zillow ZHVI dataset for U.S. and metro levels. |
| **2. Initial Exploration** | Inspect shape, column structure, and coverage period. |
| **3. Missing Values** | Identify and handle missing or inconsistent records. |
| **4. Transformations** | Convert wide monthly columns → long format using `melt`. |
| **5. Data Types** | Convert date columns to `datetime`; ensure numeric data types. |
| **6. Filtering** | Focus on metro-level and national data for consistency. |
| **7. Validation** | Verify values, time coverage (2000–2025), and region counts. |

---

## 🧠 Analytical Framework

The project is divided into **five main analytical sections**, each answering key questions.

---

### 📘 **1. Understanding the Dataset**
**Goal:** Gain familiarity with data structure, scope, and quality.

**Questions:**
- How is the dataset organized (columns, regions, date range)?  
- What time period does it cover, and how many regions are included?  
- Are there missing values or inconsistencies?  
- What transformations make the data easier to analyze (e.g., long vs wide format)?  

**Expected Outcome:**  
A cleaned, analysis-ready dataset suitable for temporal and geographic comparison.

---

### 📈 **2. Exploring National and Regional Trends**
**Goal:** Identify high-level market behaviors across the U.S. and by region.

**Questions:**
- What are the **average, median, and range** of home values across the country?  
- How have **home values evolved nationally** over time?  
- Which states or metro areas have the **highest and lowest home values**?  
- Which regions have shown the **fastest or slowest growth since 2000**?  

**Expected Outcome:**  
A clear picture of national market dynamics and key regional contrasts.

---

### 📊 **3. Analyzing Price Dynamics Over Time**
**Goal:** Study housing market behavior through historical events, volatility, and cycles.

**Questions:**
- How did the **2008 Financial Crisis** and **COVID-19 pandemic** affect home values?  
- Which regions have shown **stable growth vs high volatility**?  
- Are there **seasonal or cyclical patterns** in certain states or metros?  

**Expected Outcome:**  
Insights into how economic shocks, stability, and seasonality influence long-term price behavior.





---

## 📊 Deliverables
| Deliverable | Description |
|--------------|-------------|
| **Cleaned Dataset** | Processed Zillow ZHVI long-format dataset |
| **EDA Notebook** | Step-by-step exploration and visual analysis |
| **Visuals** | Charts, maps, and statistical insights |
| **README.md** | Summary of findings and interpretations |
| **Project Overview (this file)** | Task plan, objectives, and analysis questions |

---

## 🧰 Tools & Technologies
- **Language:** Python  
- **Libraries:** Pandas, Matplotlib, Seaborn, Statsmodels, Plotly  
- **Data Visualization:** Power BI  
- **Environment:** Jupyter Notebook  
- **Source:** [Zillow Research Data Portal](https://www.zillow.com/research/data/)

---

## 🧾 References
- Zillow Research Data Portal  
- ZHVI User Guide  
- Neural Zestimate (2023 Upgrade)

---

## ✍️ Author
**Mohammad Adil**  
📧 [mohammad01.tech@gmail.com](mailto:mohammad01.tech@gmail.com)  
🔗 [LinkedIn](https://www.linkedin.com/in/mohammad-adil-56440310) | [GitHub](https://github.com/mohammad01-tech)

