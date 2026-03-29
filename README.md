# 🇳🇬 Naija FX Tracker — Nigeria Currency Market Analysis

## Overview
A full end-to-end financial data analytics project tracking the Nigerian 
Naira (NGN) against the US Dollar (USD), British Pound (GBP), and Euro (EUR) 
covering the most dramatic period in Nigerian currency history — 
President Tinubu's election through the CBN float reform (May 2023 → March 2026).

---

## 📊 Key Findings
- **Pre-Float avg:** ₦469 per USD (pegged era)
- **Post-Float avg:** ₦1,512 per USD (reform era)
- **All-Time High:** ₦1,709 per USD (September 2024)
- **Current Rate:** ~₦1,375 per USD (March 2026)
- **Naira lost 3x its value** within 6 months of the float announcement
- **Recovery underway** — rate has dropped ~19% from its peak

---

## 🛠️ Tech Stack
- **Python** (requests, pandas, matplotlib, seaborn)
- **Jupyter Notebook**
- **ExchangeRate API**
- **Power BI Desktop**
- **GitHub**

---

## 📁 Project Structure
```
fx-tracker/
├── data/
│   ├── raw/          # Raw API pulls
│   └── cleaned/      # Cleaned + historical dataset
├── notebooks/
│   ├── 01_fx_data_pull.ipynb      # API automation
│   ├── 02_fx_cleaning.ipynb       # Data cleaning
│   └── 03_fx_analysis.ipynb       # EDA + visualizations
├── visuals/          # 6 saved charts
├── dashboard/        # Power BI .pbix file
└── README.md
```

---

## 📓 Notebooks
| Notebook | What it does |
|---|---|
| `01_fx_data_pull.ipynb` | Connects to ExchangeRate API, automates data collection, saves to CSV |
| `02_fx_cleaning.ipynb` | Fixes data types, removes duplicates, engineers new features |
| `03_fx_analysis.ipynb` | 6 charts telling the full Naira story |

---

## 📈 Dashboard Pages
| Page | What it shows |
|---|---|
| The Naira Story | 6 KPI cards + full USD/NGN timeline + yearly averages |
| Currency Deep Dive | NGN/GBP, NGN/EUR trends + monthly average + volatility |
| Rate Movement Table | Filterable daily detail table with conditional formatting |

---

## 💡 Key Insights
1. The CBN float on June 14, 2023 caused an **immediate 67% devaluation** overnight
2. The Naira hit its worst point in **September 2024 at ₦1,709**
3. **Pound costs 3x more Naira** today vs pre-float era
4. Recovery has been gradual — down ~19% from peak by March 2026
5. Only **9 high-volatility days** out of 1,061 — most movement was gradual not sudden

---

## 🔗 Data Source
- **Live data:** ExchangeRate API (exchangerate-api.com)
- **Historical anchors:** CBN official rates / Bloomberg verified data

---

*Built as part of a Financial Data Analyst portfolio — Alex The Analyst Bootcamp*  
*Author: Temmy Gabriel | [github.com/Temmygabriel](https://github.com/Temmygabriel)*
