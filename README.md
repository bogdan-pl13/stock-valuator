# 📈 StockValuator

> **Regression-based equity valuation tool** that estimates intrinsic share price from historical valuation multiples using log-linear OLS — built for S&P 500 stocks via Yahoo Finance.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.0+-150458?style=flat&logo=pandas&logoColor=white)
![yfinance](https://img.shields.io/badge/yfinance-latest-green?style=flat)
![matplotlib](https://img.shields.io/badge/matplotlib-3.7+-11557c?style=flat)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat)

---

## 🧠 What It Does

StockValuator fetches 6 years of financial statements and daily stock prices for any S&P 500 ticker, constructs key valuation multiples, fits a **log-linear OLS regression** to estimate their historical growth trajectory, and projects a forward-looking intrinsic price estimate — compared directly against the current market price.

**Three valuation methods run in parallel:**

| Multiple | Formula | Interpretation |
|---|---|---|
| **P/E** | Price / Basic EPS | Earnings-based value |
| **P/CF** | Price / Operating Cash Flow per Share | Cash-based value |
| **P/S** | Price / Sales per Share | Revenue-based value |

---

## 🏗️ Architecture

```
StockValuator
│
├── financials_load()      → Pulls income statement, balance sheet, cash flow (yfinance)
├── stock_prices_load()    → Downloads 6Y daily OHLCV data
├── data_clean()           → Retains 4 core financial rows, aligns indexes
├── index_validation()     → Detects fiscal year-end month, sets resampling anchor
├── calculations()         → Computes per-share metrics, price ratios, average ratios
├── reg_growth_rate()      → Log-linear OLS: ln(y) = b0 + b1·t → g = e^b1 - 1
├── summary()              → Returns comparison DataFrame (estimated vs. market price)
└── graphs()               → 3 publication-ready matplotlib charts
```

---

## ⚙️ Methodology

The core valuation logic follows a **3-step forward projection**:

```
1. Growth Rate (OLS):     ln(ratio_t) = β₀ + β₁·t  →  g = e^(β₁) - 1
2. Forward Ratio:         ratio_forward = ratio_current × (1 + g)
3. Price Estimate:        P_estimated = ratio_forward × average_ratio
```

Growth rates are **winsorized** at `[-95%, +100%]` to prevent extreme outlier distortion.

---

## 📊 Output

### Summary Table (`company.comparison`)

| Method | Estimated Share Price | Actual Market Price | Deviation % |
|---|---|---|---|
| PE | $XXX.XX | $XXX.XX | +X.X% |
| PCF | $XXX.XX | $XXX.XX | -X.X% |
| PS | $XXX.XX | $XXX.XX | +X.X% |

### Charts Generated

- **Chart 1** — Monthly average stock price (6-year trend)
- **Chart 2** — EPS, CF per Share, Sales per Share over fiscal years
- **Chart 3** — P/E, P/CF, P/S ratio evolution over fiscal years

---

## 🚀 Quick Start

### Installation

```bash
pip install yfinance pandas numpy matplotlib
```

### Usage

```python
from stock_valuator import StockValuator

company = StockValuator('MSFT')
company.main()

# Access the summary table
company.comparison
```

### Example Output (MSFT)

```
   Method  Estimated Share Price  Actual Market Price  Deviation %
       PE                 432.10               415.32         4.04
      PCF                 398.76               415.32        -3.99
       PS                 451.22               415.32         8.64
```

---

## 📁 Project Structure

```
stock-valuator/
│
├── stock_valuator.py      # Main class — all logic
├── requirements.txt       # Dependencies
└── README.md
```

---

## 🔬 Technical Stack

| Tool | Purpose |
|---|---|
| `yfinance` | Financial data ingestion (statements + prices) |
| `pandas` | Data wrangling, resampling, index alignment |
| `numpy` | OLS regression via `polyfit`, log transformations |
| `matplotlib` | Visualization of price and ratio trends |

---

## ⚠️ Limitations & Disclaimer

- Valuation estimates are **model-derived** and based on historical trend extrapolation — not a financial advisory output.
- Accuracy depends on the consistency of a company's fiscal year reporting and the quality of yfinance data.
- Negative or zero fundamentals (EPS, CF) are **excluded** from regression by design to preserve log-linearity.
- Best suited for **mature, profitable companies** with stable multi-year reporting history.

> *This project was built for educational and portfolio purposes. It does not constitute investment advice.*

---

## 👤 Author

**Bogdan Plokhotnichenko**  
BSc Accounting & Finance (Cyprus International University, 2026) | admitted to MSc Finance (University of Pavia)
📍 Cyprus

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/YOUR_HANDLE)
[![GitHub](https://img.shields.io/badge/GitHub-bogdan--pl13-181717?style=flat&logo=github&logoColor=white)](https://github.com/bogdan-pl13)# stock-valuator
