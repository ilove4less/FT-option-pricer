# FT-option-pricer
A Python quantitative finance project exploring European call option pricing, Monte Carlo convergence, and empirical return distributions ("fat tails") across traditional equities and digital assets.

## Current MVP 
- **Black–Scholes vs. Monte Carlo Convergence:** Implements the analytical Black–Scholes European call formula and compares it against Monte Carlo simulations under Geometric Brownian Motion with standard Normal shocks across `100` to `100,000` paths, reporting standard errors and 95% confidence intervals[cite: 2, 4].
- **Empirical Fat Tails vs. Normal Distribution:** Downloads daily closing prices for `^GSPC` and `BTC-USD` via `yfinance`, computes daily log returns $\ln(P_t / P_{t-1})$, and compares sample mean, standard deviation, skewness, and excess kurtosis against a fitted Normal distribution[cite: 2, 4].
- **Visualization:** Generates a two-panel summary figure (`project1_results.png`) showing Monte Carlo convergence (with 95% error bars and Black–Scholes reference line) alongside `BTC-USD` daily log returns overlaid with a fitted Normal PDF[cite: 2, 4].

## Repository Layout
- `README.md` — Project overview, current MVP scope, and planned extensions.
- `project1_fat_tails_mc.py` — Starter MVP script (run in Google Colab / Python).
- `requirements.txt` — Python dependencies (`numpy`, `scipy`, `matplotlib`, `yfinance`).
- `project1_results.png` — Saved two-panel convergence and return-distribution chart.

## Planned Extensions
- **Fat-Tailed Shocks & Jump Models:** Replace Gaussian shocks with variance-scaled Student-$t$ distributions (e.g., low degrees of freedom such as `df=3`) or jump-diffusion processes, comparing out-of-the-money option valuations and tail-risk metrics (such as Value-at-Risk)[cite: 2, 5].
- **Greeks & Delta-Hedging:** Compute option sensitivities ($\Delta, \Gamma, \nu$) numerically via finite differences and simulate discrete delta-hedging paths to inspect hedging error under volatility, transaction costs, and jumps[cite: 2, 5].

## Notes & Academic Framing
This repository documents an active, in-progress learning project connecting A-Level mathematics and exploratory observations of high-volatility markets to stochastic simulation and risk modeling—keeping completed work clearly separated from planned extensions[cite: 2, 5].
