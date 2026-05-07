# Trend Demand Intelligence
### Forecasting India's Hype-Driven Retail Demand Using Avocados as a Proxy

> *Can we predict demand surges before they happen? This project builds a surge-risk forecasting system using avocado retail data as a behavioral proxy for India's fast-growing hype economy.*

---

## Project Overview

India's retail market is increasingly driven by viral, trend-led demand — from Korean snacks to bubble tea — where products can surge 300%+ above baseline within weeks. Traditional inventory planning fails in this environment: stockouts cost revenue, overstock erodes margins.

This project tackles that problem by building a **demand-surge prediction model** using the Hass Avocado dataset as a behavioral proxy. The avocado's trajectory — from niche import to mainstream commodity — mirrors how viral categories scale in India, making it an ideal training ground for generalisable demand intelligence.

The output: a logistic regression model, an executive analytics dashboard, and a business recommendation to pilot the system on Korean snacks across 5 Indian metro markets.

---

## Repository Structure

```
trend-demand-intelligence/
│
├── data/
│   └── avocado.csv                  # Raw Hass Avocado Board dataset (Kaggle)
│
├── notebooks/
│   ├── analysis.ipynb               # Exploratory data analysis & descriptive stats
│   ├── visrep.ipynb                 # Visual representations & demand pattern charts
│   ├── logit.ipynb                  # Logistic regression surge model
│   └── graph.ipynb                  # Graph-based visualisations
│
├── dashboard/
│   └── Avocado_Dashboard.xlsx       # Executive analytics dashboard
│
├── presentation/
│   └── Hype_Driven_Markets.pdf      # Full 15-slide project presentation
│
└── README.md
```

---

## Dataset

**Source:** [Hass Avocado Board via Kaggle](https://www.kaggle.com/datasets/neuromusic/avocado-prices)

| Property | Value |
|---|---|
| Rows | 18,249 |
| Regions | 54 |
| Time Period | 2015 – 2018 |
| Granularity | Weekly |
| Total Volume Tracked | 15.5 Billion units |

**Key Variables:**

| Column | Description | Type |
|---|---|---|
| `Date` | Weekly observation timestamp | datetime |
| `AveragePrice` | Average unit retail price | float (USD) |
| `Total Volume` | Units sold per week | float |
| `type` | Organic or conventional | categorical |
| `region` | 52 markets + national aggregates | categorical |
| `Total Bags` | Small / large / XL bag breakdown | float |

**Why this dataset?** The avocado's demand curve — awareness spike, peak hype, and decay — directly mirrors how trend-driven SKUs behave in India's premium retail market. It offers strong price-demand relationships, clear regional variation, weekly granularity, and a premium vs. mass split that enables premiumization modeling.

---

## Research Question & Hypothesis

> **Can price and product type predict demand-surge risk in a hype-driven retail category?**

**Unit of Analysis:** Product × Region × Week

**Surge Definition:**
```
Demand Surge = 1  →  Weekly Volume > 1.3 × 4-week rolling baseline
Demand Surge = 0  →  Otherwise
```

| | Hypothesis |
|---|---|
| **H₀ (Null)** | Price and product type do *not* meaningfully predict demand-surge risk |
| **H₁ (Alternate)** | Price and product type *do* meaningfully predict demand-surge risk |

---

## Methodology

The project follows a 6-stage forecasting framework:

```
01 Raw Data  →  02 Cleaning  →  03 Feature Engineering  →  04 Surge Labeling  →  05 Modelling  →  06 Dashboard
```

**Stage 1 — Raw Data**
Weekly Hass avocado retail sales across 54 U.S. regions, 2015–2018.

**Stage 2 — Cleaning**
De-duplicated regional aggregates, parsed dates, type-cast columns, removed nulls.

**Stage 3 — Feature Engineering**
Created the following features:
- `month`, `quarter`, `year` — temporal signals
- `organic_dummy` — binary premium indicator (1 = organic, 0 = conventional)
- `rolling_baseline` — 4-week rolling mean of Total Volume
- `lag_volume` — prior week's volume (demand momentum)
- `volatility` — rolling standard deviation of volume (pre-surge instability)

**Stage 4 — Surge Labeling**
Binary target variable: surge = 1 when weekly volume exceeds 1.3× the 4-week rolling baseline.

**Stage 5 — Modelling**
Logistic regression (logit) chosen over linear regression because the key question is *when* demand crosses into a surge phase, not *how much* it increases. The model estimates:

```
Pr(Surge = 1) = 1 / (1 + e^-(β₀ + β₁·Price + β₂·Type + β₃·Lag + β₄·Volatility))
```

**Stage 6 — Dashboard**
Surge probabilities converted into inventory action signals: normal week → maintain stock; surge-risk week → increase buffer by 15–25%.

---

## Key Findings

### Finding 01 — Awareness Drives the Curve, Not Season
Total volume rose +12.5% from 2015 to 2017, with January–February peaks consistently exceeding fall by ~80%. Discovery moments, not weather, anchor demand.

### Finding 02 — Price Elasticity is Real but Bounded
Volume responds meaningfully to price changes (elasticity ≈ −1.7), but premium organic SKUs sustain demand at $0.40–0.65 above conventional — establishing a defensible price floor for trend products.

### Finding 03 — Early-Adopter Regions Cluster Sharply
Just 5 metros (L.A., N.Y., Dallas, Houston, Phoenix) drive ~33% of national volume. Regional clustering is the leading signal of category breakout.

### Finding 04 — Premium Tier Holds Pricing Power
Organic prices grew from $1.67 to $1.74 (2015–17) while volume continued expanding. Premium positioning sustains margin even into mainstream adoption.

---

## Model Results

| Metric | Value |
|---|---|
| Model | Logistic Regression (Logit) |
| ROC–AUC | **0.72** |
| Key Predictor | Product Type (organic dummy) |
| Type Odds Ratio | **OR ≈ 5.2** (premium products 5.2× more likely to surge) |
| Price Odds Ratio | OR < 1 (higher price reduces surge odds) |
| Weak predictors | Lag volume, volatility (removed after controlling for type) |

**Interpretation:**
- Premium identity is the dominant driver of surge risk — far outweighing price or recent momentum signals.
- The model achieves 72% discrimination between surge and stable weeks.
- Demand follows a **recurring hype cycle pattern**, not a classic S-curve adoption wave: a stable baseline with repeated short-term spikes.

---

## Visual Narrative (Noise → Structure → Signal)

| Layer | What It Shows |
|---|---|
| **Noise** | Aggregate weekly volume: stable base + repeated spikes → weak direct signal |
| **Structure** | Surge probability concentrated in organic products and Q1 — not randomly distributed |
| **Signal** | Predicted surge probability: dense low-risk base + scattered high-risk spikes that can trigger inventory action |

---

## Business Recommendation

**Proposed Pilot:** 90-Day Surge-Risk Dashboard for Korean Snacks

| Parameter | Detail |
|---|---|
| Target | Head of Category & Inventory Planning, Quick-Commerce Platform |
| Pilot Cities | Delhi NCR, Mumbai, Bangalore, Hyderabad, Pune |
| Trigger Threshold | Predicted surge probability > 60% |
| Inventory Response | 15–25% stock buffer increase |
| Review Cycle | Weekly category planning meetings |

**Success Metrics:**
- Stockouts reduced by 10–20%
- Excess inventory reduced by 10–15%
- ROC-AUC improvement vs. baseline
- Enhanced 4-week surge recall

> *Avocado validates the demand-intelligence logic. Korean snacks validate the business application.*

---

## Tech Stack

| Tool | Usage |
|---|---|
| Python | Core analysis and modelling |
| Pandas | Data wrangling and feature engineering |
| Statsmodels / Scikit-learn | Logistic regression, ROC-AUC |
| Matplotlib / Seaborn | Data visualisation |
| Excel | Executive dashboard |

---

## Getting Started

```bash
# Clone the repository
git clone https://github.com/your-username/trend-demand-intelligence.git
cd trend-demand-intelligence

# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels jupyter

# Launch notebooks
jupyter notebook
```

**Recommended notebook order:**
1. `analysis.ipynb` — Start here for EDA and descriptive patterns
2. `visrep.ipynb` — Visual demand patterns and seasonal heatmaps
3. `graph.ipynb` — Graph-based regional and temporal analysis
4. `logit.ipynb` — Surge model, odds ratios, and ROC curve

---

## Limitations & Future Work

- The dataset is U.S.-based and used as a *behavioral proxy* for India. Direct Indian retail data would strengthen the model's applicability.
- The logit model achieves 0.72 AUC — adequate for early-warning use but not production-grade without further features (e.g., social media trend signals, Google Trends integration).
- Future extensions: XGBoost or LSTM models for improved surge detection; real-time dashboard integration with quick-commerce APIs; expansion beyond 5 cities.

## License

This project is for academic and educational purposes. Dataset sourced from the [Hass Avocado Board via Kaggle](https://www.kaggle.com/datasets/neuromusic/avocado-prices) under public license.

---
