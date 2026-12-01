# Market Analysis and Stock Segmentation Using RFM

Business intelligence analysis of S&P 500 shares using weekly return, weekly beta and an adapted
Recency, Frequency and Monetary (RFM) framework. Clusters based on risk and return are compared
with clusters based on trading activity.

Module 6BUIS017W, individual coursework.

## What this does

| Stage | Output |
|---|---|
| Collect | S&P 500 constituents from Wikipedia, daily prices, volume, dividends, splits and the `^GSPC` benchmark for 2021-01-01 to 2025-01-01 (end exclusive) |
| Validate | Duplicate dates, missing values, non-positive prices, volume errors, unequal histories, corporate actions; 17 shares excluded with logged reasons |
| Features | Mean weekly return, weekly beta, and volume-based Recency, Frequency and Monetary at a single observation date |
| Cluster | Ward and K-means on two separate feature matrices, k = 5, on an identical set of 486 shares |
| Compare | Adjusted Rand index between solutions, sector composition, and a sensitivity test removing Monetary |

## Headline results

- 503 tickers retrieved, 17 excluded, **486 retained**; 1,005 trading days and 207 aligned weeks
- Observation date **31 December 2024**
- The risk-return and activity clusterings are **close to independent**, ARI 0.043
- Removing Monetary changes activity memberships substantially, ARI 0.335
- Ten shares record a Frequency of zero while holding among the highest turnover: a relative
  volume threshold cannot detect shares whose volume is consistently heavy

## Repository contents

```
Market_Analysis_and_Stock_Segmentation_Using_RFM.ipynb   full analysis, Task 1 to Task 3
data/
  sp500_<date>.csv                constituent list as retrieved
  sp500_prices_<date>.csv.gz      price, volume and corporate-action snapshot
  sp500_exclusions_<date>.csv     excluded shares with reasons
  features_<date>.csv             one row per retained share
  clusters_<date>.csv             cluster assignments for every solution
  feature_summary_<date>.csv      distribution of the five features
  provenance_<date>.json          sources, windows, parameters, package versions
figures/
  dendrograms.png                 Ward dendrograms, both matrices
  elbow.png                       K-means inertia against k
  cluster_plots.png               cluster scatter plots, with PCA for activity
  sector_composition.png          sector mix by cluster
```

## Reproducing the analysis

Open the notebook in Google Colab or Jupyter and run all cells. The first cell installs
dependencies; restart the session if prompted.

```bash
pip install yfinance pandas numpy scikit-learn scipy matplotlib seaborn lxml openpyxl
```

The download cell checks `data/` before calling the network, so a second run reads the saved
snapshot rather than re-downloading. This makes results reproducible even though the live data
source can revise historical values.

### Verifying the run

Two checks confirm the pipeline before any result is interpreted:

- `Market beta (should be 1): 1.0` — the benchmark regressed on itself must return exactly 1, so
  this proves share and benchmark weeks are correctly aligned
- `np.polyfit beta` agrees with the covariance ratio to fifteen decimal places

## Method notes

Missing prices are never filled. Filling forward repeats a stale price and filling backwards
copies a later price into an earlier date, which would use information unavailable at the time.
Shares with gaps before their first traded price are excluded instead.

Incomplete first and final calendar weeks are removed, while holiday-shortened weeks are kept.
A week counts as complete when its Monday-to-Friday span falls inside the study period.

A high-volume day is one whose volume exceeds twice the mean volume of the preceding 20 sessions,
with the tested day excluded from its own baseline. The threshold is recalculated for every share
and every day, so Frequency detects departures from a share's own habit rather than absolute
liquidity.

## Limitations

The constituent list is current membership applied to a historical window, so the universe carries
survivorship and membership-selection bias. `^GSPC` is a price index while share prices are
dividend-adjusted. Monetary estimates turnover at closing prices and counts both sides of each
trade, so it is neither market capitalisation nor net inflow. All features are computed from the
same period they describe, so none has been shown to predict future returns, and differences in
beta between clusters do not establish portfolio diversification.

## Data source

Price and volume data from Yahoo Finance via `yfinance`, an unofficial client with no service
guarantee. Constituent list from Wikipedia. Both are recorded with retrieval dates in
`provenance_<date>.json`.
