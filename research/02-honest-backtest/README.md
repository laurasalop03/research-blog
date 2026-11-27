# An Honest Backtest: SMA Crossover on SPY

## Overview

This project tests a 20/50 simple moving-average (SMA) crossover on the S&P 500 ETF (`SPY`) against buy-and-hold, once with a common shortcut (trading at the same close that produced the signal) and once with realistic execution at the next open, interest on cash and transaction costs.

## Research Questions

1. How much does trading at the next open, instead of the same close, change the results?
2. How do return, Sharpe ratio and drawdown change as costs increase?
3. At what cost per trade does the strategy's advantage over buy-and-hold (if it has one) disappear?
4. Do the results hold in both halves of the sample?

## Data

- **Assets:** `SPY` daily prices, adjusted for splits and dividends, and the 3-month US T-bill yield (`^IRX`) for cash.
- **Source:** Yahoo Finance (`yfinance`), read from local snapshots `data/SPY.csv` and `data/IRX.csv`, both downloaded 2026-11-26. The snapshots are not committed, because Yahoo's terms restrict redistribution. The notebook records their SHA-256 checksums, includes the download code that recreates them, and warns if a file doesn't match. Yahoo revises adjusted prices, so a new download may give slightly different results.
- **Period:** January 2010 - October 2026 (evaluation from March 2010, once both SMAs exist)

## Methodology

- Long-only state rule: hold `SPY` when SMA(20) > SMA(50), otherwise hold cash.
- The signal is known after the close of day *t* and traded at the open of day *t+1*. A look-ahead check, a hand-worked example and an exact buy-and-hold check verify the timing.
- Cash earns approximately the T-bill yield.
- Costs per side: commission of 0, 1 or 2 bps and slippage of 1, 3 or 5 bps (9 scenarios).
- Metrics: CAGR, volatility, Sharpe and Sortino ratios (on returns above the cash rate) and maximum drawdown, over the full period and each half.

## Main Findings

- Even before costs, the strategy is behind buy-and-hold: CAGR 8.02% vs 13.95%, Sharpe ratio 0.60 vs 0.78.
- Costs barely matter here: the strategy trades about 4.9 times a year, so 7 bps per side lowers CAGR by 0.37 pp.
- The same-close shortcut did slightly worse than next-open execution on every metric in this sample.
- The strategy's smaller maximum drawdown (-26.4% vs -32.0% before costs) comes from avoiding most of the 2020 crash. In the first half of the sample its worst drawdown was larger than buy-and-hold's.

These findings are specific to `SPY`, this period, the 20/50 windows and the cost assumptions used.

## Reproducing the Analysis

From the repository root, activate the virtual environment and install the dependencies as described in the main README. Put the two snapshots in `data/` (or recreate them with the download cell in the notebook), then open the notebook from this folder and run its cells. The notebook saves its figures (`sma_signal.png`, `equity_gross.png`, `drawdowns.png`) next to it.

## Full Article

[Read the research article](https://laurasalop03.github.io/blog/posts/02_honest_backtest.html)

## Limitations

One asset, one period without a long bear market, one fixed pair of windows, assumed costs, no taxes and no statistical test.
