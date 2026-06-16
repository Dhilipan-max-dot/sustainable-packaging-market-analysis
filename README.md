# 🌱 Sustainable Packaging Market Demand & User Behavior Analysis

![Python](https://img.shields.io/badge/Python-3.12-blue?style=flat&logo=python)
![SQL](https://img.shields.io/badge/SQL-SQLite-lightblue?style=flat&logo=sqlite)
![ML](https://img.shields.io/badge/ML-KMeans%20Clustering-orange?style=flat&logo=scikitlearn)
![Status](https://img.shields.io/badge/Status-Complete-green?style=flat)

---

## 📌 Business Problem

A sustainable packaging company needs to understand demand patterns
across 5,000 B2B survey respondents — which business types are most
likely to switch, what barriers prevent adoption, which regions offer
the highest revenue potential, and how to segment the market for
targeted sales strategy.

**My Role:** Data Analyst commissioned to analyse survey responses,
segment buyers using clustering, and deliver regional revenue mapping
to inform product positioning and go-to-market strategy.

---

## 🔍 Key Findings

| Finding | Detail | Business Impact |
|---|---|---|
| Cost is #1 barrier in ALL regions | 35% cite "Cost too high" | Price strategy must address SME affordability |
| FMCG has highest purchase intent | 64% likely buyers | Primary target segment for sales team |
| South India = highest opportunity | ₹24.9 Cr potential revenue | Prioritise South India GTM expansion |
| 4 distinct buyer segments identified | Via KMeans clustering | Enables personalised outreach per segment |

---

## 📈 Analysis Components

### SQL Analysis (5 Queries)
- Purchase intent by business type
- Willingness to pay by company size
- Top pain points by region
- Market segments by awareness and intent
- Revenue potential by region

### Python Visualizations (6 Charts)
- Purchase intent distribution
- Likely buyer % by business type
- Pain points pie chart
- Revenue potential by region (₹ Crore)
- Willingness to pay by company size
- Sustainability score by region

### KMeans Clustering (4 Segments)
- 🟢 High-Value Prospects
- 💰 High Spenders
- 🔴 Price Sensitive
- 🟡 Awareness Gap

---

## 📊 Dashboard Preview

![Market Demand Dashboard](market_demand_dashboard.png)

---

## 💡 Business Recommendations

1. **Target FMCG segment first** — 64% purchase intent, fastest
   conversion potential. Build case studies from FMCG early adopters.

2. **Launch South India GTM first** — ₹24.9 Cr potential revenue,
   highest buyer concentration. Open regional sales office in Chennai.

3. **Address cost barrier directly** — introduce SME-friendly pricing
   tier or subscription model to convert Price Sensitive segment.

4. **Run awareness campaign for Low Awareness segment** — 1,287
   respondents show high intent but low awareness. Educational content
   marketing would convert this segment efficiently.

---

## 🗂️ Project Structure

```
sustainable-packaging-market-analysis/
├── Market_Demand_Analysis.ipynb       # Full analysis notebook
├── market_demand_survey.csv           # Raw survey dataset (5,000 responses)
├── market_demand_clustered.csv        # Clustered dataset with segments
├── market_demand_dashboard.png        # 6-chart analysis dashboard
└── README.md
```

---

## 🛠️ Tech Stack

| Layer | Tools |
|---|---|
| Data Generation | Python (numpy, pandas) |
| Storage | SQLite |
| Analysis | SQL (5 queries) · pandas · scipy |
| Clustering | scikit-learn (KMeans) |
| Visualization | matplotlib |
| Environment | Google Colab |

---

## 📁 Dataset

**Type:** Synthetic B2B survey dataset (realistic distributions)
**Size:** 5,000 responses · 13 columns
**Key columns:** business_type · region · willingness_to_pay ·
pain_points · purchase_intent · monthly_spend_inr ·
sustainability_score · awareness_score

---

## 👤 Author

**Dhilipan Shelly M**
MBA in AI & Data Science · Data & Business Analyst
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://linkedin.com/in/dhilipan-shelly-94799b231)
[![Email](https://img.shields.io/badge/Email-Contact-red?style=flat&logo=gmail)](mailto:dhilipanshelly@gmail.com)
