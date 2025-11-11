# 🏠 Zillow U.S. Housing Market Analysis (2000–2025)

Exploratory Data Analysis of Zillow’s Home Value Index (ZHVI) to uncover housing trends, regional differences, and investment insights across the U.S.

---

## 📘 1. Understanding the Dataset

### 🧾 Dataset Overview
- **Source:** [Zillow Home Value Index (ZHVI)](https://www.zillow.com/research/data/)
- **Coverage:** 2000–2025 (monthly data)
- **Geography:** U.S. National, State, and Metro levels  
- **Metric:** Typical home value (35th–65th percentile range), smoothed and seasonally adjusted  

### 🏡 About ZHVI
The Zillow Home Value Index (ZHVI) measures the *typical* home value across regions and housing types, covering single-family residences, condos/co-ops, and homes with 1–5+ bedrooms.  
Zillow also provides tiered ZHVI data:  
- **Top-tier:** 65th–95th percentile  
- **Bottom-tier:** 5th–35th percentile  

Since **January 2023**, ZHVI has been upgraded to harness the power of the **Neural Zestimate**, Zillow’s ML-based valuation model.

### 💰 Additional Fields
- **Mortgage Payment:** Estimated monthly mortgage based on average interest rate.  
- **Total Monthly Payment:** Includes mortgage, insurance, taxes, and maintenance (~0.5% of value).

### 🧹 Data Preparation
- Removed missing and duplicate values.  
- Converted date columns to `datetime`.  
- Transformed dataset from **wide → long** format for time series analysis.  
- Focused on **Metro** and **U.S. National** level data.  

---

## 📈 2. Exploring National and Regional Trends

### 🧮 Q1: What are the average, median, and range of home values across the country?
![Zillow Key Metrics](images/KEYMATRICS.png)

**Insights:**  
- The **average U.S. home value** as of Sept 2025 is **$292,478**, with a **median of $246,430**.  
- The **range** exceeds **$1.5M**, highlighting extreme price disparities between markets.

---

### 📊 Q2: How have home values evolved over time nationally?
![National Average Home Value](images/NAHV.png)

**Insights:**  
- Home values nearly **tripled between 2000 and 2025**.  
- The **2008 housing crash** caused a ~20% decline, followed by a decade-long recovery.  
- The **COVID-19 period (2020–2021)** saw an unprecedented surge in home prices driven by low interest rates.

---

### 🗺️ Q3: Which states currently have the highest and lowest home values?
![State-Level Home Value Comparison](images/S_LVL_HVC.png)

**Insights:**  
- **Highest:** Hawaii, Massachusetts, and California dominate with average home values above **$600K**.  
- **Lowest:** Mississippi, West Virginia, and Arkansas remain most affordable, averaging below **$180K**.  
- Clear geographic divide: **Coastal states** are significantly more expensive than inland regions.

---

### 🚀 Q4: Which regions have experienced the fastest or slowest growth since 2000?
![Fastest and Slowest Growing Regions](images/FASTEST_SLOWEST_REGIONS.png)

**Insights:**  
- **Fastest Growth:** Jackson (WY), Breckenridge (CO), and Bozeman (MT) — all tourism and lifestyle-driven markets.  
- **Slowest Growth:** Parsons (KS), Clarksdale (MS), and Portales (NM) — smaller, stagnant local economies.  
- Western and mountain states led the **post-2020 boom** due to remote work migration.

---

## 📊 3. Analyzing Price Dynamics Over Time

### 💥 Q1: How did the 2008 financial crisis and COVID-19 pandemic affect prices?
![Impact of Major Events](images/IMPACTOFMAJOREVENTS.png)

**Insights:**  
- The **2008 Financial Crisis** led to a ~20% decline in national home values (2007–2012).  
- During **COVID-19 (2020–2021)**, prices surged **30–40%**, reflecting high demand and limited supply.  
- From 2023 onward, growth stabilized as mortgage rates climbed.

---

### 🔄 Q2: What long-term cyclical patterns exist across regions?
![Cyclical Home Value Trends](images/CYCLICAL_HVT.png)

**Insights:**  
- **California** shows the strongest cyclical swings — large booms followed by corrections.  
- **Colorado** follows a similar trajectory but with slightly lower volatility.  
- **Texas** and **New York** exhibit steadier, moderate growth — more resistant to major shocks.

---

### ⚖️ Q3: Which regions show stable vs. volatile growth?
![Stable vs Volatile Regions](images/VOLATILE_STABLE.png)

**Insights:**  
- **Most Stable:** Kennett (MO), Jacksonville (IL), Lake Charles (LA) — low variation, consistent markets.  
- **Most Volatile:** Key West (FL), Jackson (WY), Bozeman (MT) — highly responsive to tourism, migration, and economic cycles.  
- Volatile regions tend to be **smaller, lifestyle-oriented markets**.

---

### 🌤️ Q4: Are there clear seasonal or cyclical patterns in certain states?
![Seasonal Home Value Patterns](images/SEASONAL_HVP.png)

**Insights:**  
- Home prices show **mild seasonality** — peaking in **spring and summer (Mar–Aug)**, dipping in **winter (Nov–Jan)**.  
- States like **California** and **Colorado** show stronger seasonality than **New York** or **Texas**.  
- Reflects buyer demand cycles and favorable moving seasons.

---
## 💡 5. Insights and Takeaways

### 🧭 **Overall Summary**
This analysis of Zillow’s Home Value Index (ZHVI) reveals how the U.S. housing market evolved between 2000 and 2025 — reflecting both macroeconomic shocks and regional diversity.

#### 🏠 **National Growth**
- Home values **tripled nationally**, growing from ~\$100K in 2000 to nearly **\$300K in 2025**.  
- The market demonstrated resilience with strong recoveries after downturns.

#### 💥 **Economic Impacts**
- The **2008 housing crash** caused a steep decline and a slow recovery lasting until 2012.  
- The **COVID-19 pandemic** triggered the fastest housing boom in two decades, with a **35%+ surge**.

#### 🌍 **Regional Highlights**
- **Highest Prices:** Hawaii, Massachusetts, and California.  
- **Most Affordable:** Mississippi, West Virginia, and Arkansas.  
- **Fastest Growth:** Wyoming, Colorado, and Montana metros (remote work & tourism hubs).  
- **Most Stable:** Midwest and Southern metros (Missouri, Louisiana, Texas).  

#### 🔁 **Patterns & Cycles**
- Seasonal peaks in **spring and summer**, reflecting buyer activity.  
- Long-term cycles align with national economic expansions and contractions.  

#### ⚖️ **Stability vs Volatility**
- Mature metros (e.g., New York, Chicago) show **low volatility**.  
- Tourist and luxury markets (Key West, Jackson Hole) show **high price swings**.

---

### 🧩 **Key Takeaways**
- 🏡 The U.S. housing market is **cyclical but resilient**, recovering stronger after each crisis.  
- 🌆 Coastal and mountain states drive **price growth**, while Midwest remains **affordable and stable**.  
- 💸 The **COVID era reshaped migration and affordability**, with remote work fueling demand in smaller metros.  
- 📊 Long-term investors can find balance by targeting **stable growth regions** with **low volatility**.

---
---

## 🧰 Tech Stack
| Category | Tools |
|-----------|--------|
| **Language** | Python |
| **Libraries** | Pandas, Matplotlib, Seaborn, Statsmodels, Plotly |
| **Visualization** | Matplotlib, Power BI |
| **Environment** | Jupyter Notebook |
| **Data Source** | Zillow Research Data Portal |

---

## 📎 References
- [Zillow Research Data Portal](https://www.zillow.com/research/data/)  
- ZHVI User Guide — Zillow Research  
- Neural Zestimate Model (2023 upgrade)

---

## ✍️ Author
**Mohammad Adil**  
🔗 [LinkedIn](https://www.linkedin.com/in/mohammad-adil-56440310) | [GitHub](https://github.com/mohammad01-tech)
