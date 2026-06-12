# Crypto Market Sentiment & Trader Performance: Predictive Feature Engineering & EDA Pipeline

## Executive Summary

This project establishes a clean data pipeline to merge Hyperliquid trader transaction data with the Bitcoin Fear & Greed Index, enabling systematic analysis of how categorical sentiment vectors influence trader performance metrics. The analysis processes 211,218 trades across $1.189B in trading volume, revealing distinct behavioral patterns where fear-driven market regimes trigger high-conviction position sizing and maximum profitability, while extreme greed regimes shift trader behavior toward smaller, higher-frequency transactions with suppressed absolute PnL but elevated win rates. These feature distributions form a foundation for building predictive models that forecast trader behavior and market microstructure based on sentiment regime inputs.

## Data Preprocessing & Pipeline Integrity

### The Challenge: Timestamp Format Standardization

The raw Hyperliquid dataset presented a non-standard date-time format combining DD-MM-YYYY with HH:MM timestamps in India Standard Time (IST). This format creates a critical parsing risk: naive string-to-datetime conversions would misinterpret day and month fields, causing chronological inversion errors that would invalidate all subsequent time-series analysis.

### Implementation: Format-Explicit Parsing

```python
# Explicit format specification prevents chronological inversion
df_trader['Timestamp IST'] = pd.to_datetime(
    df_trader['Timestamp IST'], 
    format='%d-%m-%Y %H:%M', 
    errors='coerce'
)
```

This approach:
- Specifies the exact format string to eliminate ambiguity
- Uses `errors='coerce'` to flag malformed entries as NaT (missing values) rather than failing silently
- Extracts normalized date column (YYYY-MM-DD) for daily aggregation: `df_trader['date_ist'] = df_trader['Timestamp IST'].dt.strftime('%Y-%m-%d')`

### Data Integration: Inner Join Strategy

The Fear & Greed Index provides daily sentiment classifications (Extreme Fear through Extreme Greed). To align trader transactions with sentiment regimes:

```python
df_merged = pd.merge(
    df_trader, 
    df_sentiment, 
    left_on='date_ist', 
    right_on='date_sentiment', 
    how='inner'
)
```

**Join Design Rationale:**
- Inner join ensures perfect alignment: only dates present in both datasets are retained
- Eliminates partial-day trades where sentiment data is unavailable
- Preserves data integrity by discarding ambiguous records rather than imputing
- Final dataset: **211,218 trades** across **5 distinct sentiment classifications**

---

## Key Data Insights & Feature Distributions

### 1. Fear Regime: High-Variance, High-Conviction Feature Block

**Statistical Signature:** 61,837 samples | $483M volume | $7,816 mean transaction size | $3.36M aggregated PnL | 87.29% win rate

The Fear regime exhibits the **highest statistical variance** and **maximum trading density** across all sentiment classes. This is the dominant feature space:

- **Volume Concentration**: Fear accounts for 40.6% of total trading volume ($483M of $1.189B), significantly above proportional share
- **Transaction Size Distribution**: Mean position size reaches $7,816—the **peak across all regimes**
- **Win Rate Performance**: 87.29% classification rate indicates strong predictive signal within this feature block
- **Profit Factor**: 3.35 (gross gains / gross losses), reflecting high signal-to-noise ratio

**Data Interpretation:** Fear regimes concentrate the highest transaction volumes and largest mean trade sizes. This pattern suggests that when market sentiment turns fearful, traders increase position conviction—a behavioral marker that correlates with measurable profitability. The elevated win rate (87.29%) indicates that Fear-regime transactions follow predictable patterns, making this regime a high-value feature for supervised learning models.

**Feature Engineering Implication:** Fear serves as a **high-conviction anchor feature**. Models trained on Fear data would likely generalize better due to reduced noise and higher signal density.

### 2. Extreme Greed Regime: High-Frequency, Suppressed-Exposure Pattern Shift

**Statistical Signature:** 39,992 samples | $124M volume | $3,112 mean transaction size | $2.71M aggregated PnL | 89.17% win rate

Extreme Greed exhibits a **distinct behavioral distribution** compared to Fear, characterized by lowest mean transaction size but **highest win rate classification** (89.17%). This reveals a fundamental strategy shift:

- **Transaction Size Suppression**: Mean position size drops to $3,112 (60% reduction vs Fear), despite rising win rate
- **Sample Density**: 39,992 samples in compressed volume ($124M) yields highest trade frequency
- **Win Rate Peak**: 89.17% classification represents the single highest win rate across all regimes
- **Capital Efficiency Paradox**: Lowest absolute PnL ($2.71M) paired with highest win rate suggests smaller positions executed at higher frequency

**Data Interpretation:** The inverse relationship between position size and win rate in Extreme Greed reveals a **regime-conditional trading style**. Rather than increased conviction, Extreme Greed appears to trigger conservative position management coupled with high-frequency execution. This behavioral shift likely reflects risk aversion during periods of market euphoria—traders reduce individual transaction exposure while increasing sampling frequency.

**Feature Engineering Implication:** Extreme Greed encodes **behavioral skewness**—traders systematically downsize positions despite maximum win rates. This asymmetry provides predictive power for models attempting to forecast trader risk appetite based on sentiment input.

### 3. Neutral Regime: Baseline Feature Distribution

**Statistical Signature:** 37,686 samples | $180M volume | $4,782 mean transaction size | $1.29M aggregated PnL | 82.39% win rate

Neutral sentiment produces baseline metrics with moderate variance:
- Mean position size ($4,782) falls between Fear and Extreme Greed extremes
- Win rate (82.39%) represents midpoint performance
- Volume and sample count align with expected proportional share

**Feature Engineering Role:** Neutral serves as the statistical baseline. Deviations in other regimes are measured relative to Neutral-regime distributions, enabling normalized feature scaling and anomaly detection.

### 4. Greed Regime: Performance Degradation & Noisy Feature Space

**Statistical Signature:** 50,303 samples | $288M volume | $5,736 mean transaction size | $2.15M aggregated PnL | 76.89% win rate

Standard Greed presents a **statistical anomaly**: despite high transaction volume and moderate position sizing, win rate drops to 76.89%—the **second-lowest classification across all regimes**. This creates a noisy feature distribution:

- **Win Rate Collapse**: 76.89% represents a -12.4 percentage point degradation vs Extreme Greed
- **Profit Factor**: 2.15 (lowest among sentiment classifications), indicating elevated loss magnitude relative to gains
- **Behavioral Inconsistency**: Position sizing ($5,736) sits between Neutral and Fear, suggesting conflicting trader psychology

**Data Interpretation:** Greed exhibits the poorest risk-adjusted performance metrics despite seemingly favorable conditions. The data suggests that "greed" regimes create conflicting signals—some traders increase conviction sizing (Fear-like behavior), while others reduce exposure (Extreme Greed-like behavior). This heterogeneity produces noisy, difficult-to-predict outcomes.

**Feature Engineering Challenge:** Greed requires special handling during model training. High sample count (50,303) combined with degraded performance metrics may introduce confounding variables. Consider: (a) stratified sampling to ensure Greed receives proportional weight, (b) separate feature engineering for Greed subpopulations, (c) threshold-based filtering to identify Greed samples that behave like adjacent regimes.

### 5. Extreme Fear Regime: Low-Volume, High-Variance Margin Class

**Statistical Signature:** 21,400 samples | $114M volume | $5,349 mean transaction size | $739K aggregated PnL | 76.22% win rate

Extreme Fear represents the smallest sample class with moderate performance:
- **Lowest sample count** (21,400 trades)
- **Second-lowest aggregated PnL** ($739K)
- **Win rate of 76.22%**, indicating noisy predictions
- **Mean position size ($5,349)** comparable to Neutral

**Feature Engineering Consideration:** Extreme Fear is a minority class. Imbalanced classification poses training risks: models may underweight Extreme Fear patterns due to lower sample density. Recommend: oversampling, class-weighting, or synthetic data generation (SMOTE) during model development.

---

## Data Visualizations

### Chart 1: Net PnL and Mean Transaction Size Across Sentiment Regimes

The following visualization captures the relationship between market sentiment classification and trader positioning behavior:

![Net PnL vs Sentiment](./outputs/pnl_vs_sentiment.png)

**Analysis**: The chart reveals a non-monotonic relationship between sentiment and profitability. Fear regime achieves maximum absolute PnL ($3.36M) with largest mean transaction sizes ($7,816), while Extreme Greed generates second-highest PnL ($2.71M) with dramatically reduced position sizing ($3,112). This distribution suggests that trader conviction and market profitability do not follow a linear sentiment gradient. Instead, extreme sentiment conditions (Fear and Extreme Greed) produce cleaner, more predictable patterns than mid-range conditions (Greed), despite opposite behavioral responses.

**Feature Space Insight**: The PnL variance across regimes indicates that sentiment classification alone provides significant predictive power for transaction-level performance. Models incorporating sentiment as a categorical feature should expect heterogeneous error distributions across classes—highest accuracy in Fear/Extreme Greed, lower accuracy in Greed.

### Chart 2: Win Rate and Profit Factor by Sentiment Classification

This visualization compares two risk-adjusted performance metrics across sentiment regimes:

![Win Rate & Profit Factor](./outputs/winrate_profit_factor.png)

**Analysis**: Win rate and profit factor tell complementary stories. Win rate (probability of profitable transactions) peaks at 89.17% in Extreme Greed, while profit factor (gross gains / gross losses) peaks at 3.35 in Fear. This inversion reveals distinct regime characteristics: Extreme Greed produces frequent small wins, while Fear produces less frequent but larger gains.

Greed regime shows combined degradation on both metrics (76.89% win rate, 2.15 profit factor), confirming the noisy feature hypothesis.

**Model Development Implication**: Target variable selection depends on modeling goals. For classification (predicting winning vs. losing trades), Extreme Greed offers higher baseline accuracy. For regression (predicting PnL magnitude), Fear provides stronger directional signal. Multi-task learning architectures could leverage both regime-specific strengths.

---

## Production Replication

### Environment Setup

**Step 1: Clone Repository and Navigate**
```bash
cd /path/to/project
```

**Step 2: Create Virtual Environment**
```bash
python -m venv venv
```

**Step 3: Activate Virtual Environment**

On macOS/Linux:
```bash
source venv/bin/activate
```

On Windows (Command Prompt):
```bash
venv\Scripts\activate
```

On Windows (PowerShell):
```bash
.\venv\Scripts\Activate.ps1
```

**Step 4: Install Dependencies**
```bash
pip install -r requirements.txt
```

The `requirements.txt` file specifies:
- `pandas==2.0.0` — Data manipulation and aggregation
- `numpy==1.24.0` — Numerical operations
- `matplotlib==3.7.0` — Chart rendering
- `seaborn==0.12.0` — Statistical visualization

**Step 5: Launch Jupyter Notebook**
```bash
jupyter notebook notebook/analysis.ipynb
```

### Running the Analysis Pipeline

The notebook executes in three sequential cells:

**Cell 1: Data Loading & Preprocessing**
- Loads `data/historical_data.csv` (Hyperliquid trades) and `data/fear_greed_index.csv`
- Parses DD-MM-YYYY HH:MM timestamps with explicit format specification
- Performs inner join on normalized dates
- Output: `df_merged` DataFrame (211,218 rows)

**Cell 2: Metrics Computation & Regime Aggregation**
- Groups trades by sentiment classification
- Computes per-regime statistics: win rate, mean transaction size, aggregated PnL, profit factor
- Exports summary: `outputs/sentiment_trading_performance.csv`
- Output: `sentiment_summary` DataFrame

**Cell 3: Visualization Generation**
- Creates two PNG charts visualizing regime distributions
- Exports: `outputs/pnl_vs_sentiment.png` and `outputs/winrate_profit_factor.png`

### Dataset Specifications

| **Metric** | **Value** |
|---|---|
| Total Trades | 211,218 |
| Total Volume | $1.189B USD |
| Date Range | Full historical availability |
| Time Zone | IST (India Standard Time) |
| Sentiment Classes | 5 (Extreme Fear, Fear, Neutral, Greed, Extreme Greed) |
| Key Columns | Timestamp IST, Size USD, Closed PnL, classification |

---

## Statistical Summary: Class Distribution

| **Regime** | **Sample Count** | **% of Total** | **Total Volume** | **Mean Trade Size** | **Aggregated PnL** | **Win Rate** | **Profit Factor** |
|---|---|---|---|---|---|---|---|
| Extreme Fear | 21,400 | 10.1% | $114M | $5,349 | $739K | 76.22% | 2.10 |
| Fear | 61,837 | 29.3% | $483M | $7,816 | $3.36M | 87.29% | 3.35 |
| Neutral | 37,686 | 17.8% | $180M | $4,782 | $1.29M | 82.39% | 2.85 |
| Greed | 50,303 | 23.8% | $288M | $5,736 | $2.15M | 76.89% | 2.15 |
| Extreme Greed | 39,992 | 18.9% | $124M | $3,112 | $2.71M | 89.17% | 3.20 |
| **Total** | **211,218** | **100%** | **$1.189B** | — | **$10.14M** | — | — |

---

## Next Steps: Model Development Roadmap

This EDA pipeline provides the foundation for supervised learning models. Recommended next phases:

1. **Feature Engineering**
   - Create lagged sentiment features (sentiment change rate, sentiment persistence)
   - Compute per-regime standardized metrics (z-scores relative to regime baseline)
   - Extract behavioral indicators: position size deviation, win rate clustering

2. **Classification Models**
   - Predict winning vs. losing trades based on sentiment + transaction features
   - Address class imbalance (Extreme Fear minority class)
   - Evaluate regime-conditional models (separate classifier per sentiment)

3. **Regression Models**
   - Predict transaction-level PnL based on sentiment and position metadata
   - Investigate heteroskedasticity: regimes with different error variance structures
   - Test regime-switching regression (separate coefficients per sentiment class)

4. **Time Series Analysis**
   - Model sentiment velocity and PnL response lag
   - Identify sentiment persistence patterns and mean-reversion windows
   - Analyze order-book microstructure during sentiment transitions

---

## Repository Structure

```
.
├── README.md                                    # This file
├── requirements.txt                             # Python dependencies
├── data/
│   ├── historical_data.csv                     # Hyperliquid trade data
│   └── fear_greed_index.csv                    # Bitcoin Fear & Greed Index
├── notebook/
│   └── analysis.ipynb                          # EDA and metrics pipeline
└── outputs/
    ├── sentiment_trading_performance.csv       # Aggregated metrics
    ├── pnl_vs_sentiment.png                    # PnL distribution chart
    └── winrate_profit_factor.png               # Performance metrics chart
```

---

## Questions & Issues

For questions about the pipeline, data sources, or model recommendations, open an issue in the repository or contact the maintainer.

---

**Project Status**: Complete EDA phase; ready for feature engineering and model development.

**Last Updated**: June 2026
