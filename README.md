# Financial Data Simulation — Synthetic Data Generation System

This project implements a synthetic financial data generation system using historical stock prices as a reference. The system models the distribution of daily log-returns using a Gaussian Mixture Model (GMM), generates synthetic return sequences, reconstructs synthetic price paths, and evaluates their similarity to real market data through statistical tests and visual diagnostics.

---

## 1. Project Motivation

Real financial datasets are sensitive, costly, and sometimes unavailable for certain research or experimentation settings. Synthetic data provides an alternative that:

- preserves key statistical properties of the market,
- avoids data privacy concerns,
- enables experimentation without production data,
- allows controlled scenario testing.

This project explores the feasibility of using statistical modeling to generate synthetic market data closely resembling historical price dynamics.

---

## 2. Dataset

The project uses daily historical price data for Apple Inc. (AAPL). The dataset contains:

- Date
- Open, High, Low, Close
- Adjusted Close
- Volume

Data source: Kaggle.

---

## 3. Methodology

### 3.1 Preprocessing

- Chronological sorting
- Data type parsing
- Extraction of closing prices
- Computation of log-prices
- Computation of stationary log-returns

### 3.2 Return Distribution Modeling

A Gaussian Mixture Model (GMM) is fitted on log-returns to account for multi-modal behavior commonly observed in financial markets. The model captures:

- volatility regimes
- heavy-tailed characteristics
- deviations from pure Gaussian assumptions

### 3.3 Synthetic Data Generation

- Synthetic return samples are drawn from the fitted GMM
- Synthetic price paths are reconstructed through exponential accumulation of returns

### 3.4 Evaluation

Real vs. synthetic data are compared using:

- Kolmogorov–Smirnov (KS) test for distributional similarity
- Histogram comparison
- Q-Q plots
- ECDF comparison
- Time-series overlay

These diagnostics assess similarity in distributional shape, tail behavior, and temporal structure.

---

## 4. Project Structure

```
.
├── gmm-stock-simulation.ipynb
├── data/
│   └── AAPL_stock_prices.csv
└── README.md
```

---

## 5. Applications

Synthetic financial data can be used for:

- algorithmic trading research
- portfolio management simulations
- stress-testing scenarios
- privacy-preserving analytics
- ML model training and benchmarking
- academic experimentation

---

## 6. Key Learnings

Through this project, the following key concepts were explored and understood:

- Return distributions often deviate from a single Gaussian and exhibit regime behavior
- GMMs provide a flexible approach for modeling financial return distributions
- Synthetic returns can reconstruct realistic price paths through exponential accumulation
- Statistical validation is essential for assessing the credibility of synthetic data
- Synthetic datasets can serve as substitutes in research settings where real data is constrained

---

## 7. Author

**Kshitish Kumar**  
Data Science Undergraduate  
Interests: Statistical Modeling, Machine Learning & Applied Analytics