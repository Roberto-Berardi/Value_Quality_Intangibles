# What the Factors Miss: Correcting Value and Quality for Industries and Intangible Capital

**In one sentence:** buy US stocks that are cheap for their industry and generate real cash (once R&D and brand spending are counted as investment, not cost), short the opposite. The strategy earns a significant alpha after trading costs, including on 10 years of data it never saw during design.

Group project by Marco D'Amico, Roberto Berardi, Roatanak Cédric Nim, Viola Brignoli, Ana Lucía Clavijo Martínez and Claudio Marcoli. Applied Investments, Prof. Amit Goyal, MSc Finance, HEC Lausanne, November 2026.

## Where to start

| Item | What it is |
|---|---|
| [`What_the_Factors_Miss_Value_Quality_Intangibles.pdf`](What_the_Factors_Miss_Value_Quality_Intangibles.pdf) | **The report** (22 pages): question, literature, method, results, robustness, limits. Start here. |
| [`docs/STRATEGY.md`](docs/STRATEGY.md) | Technical write-up: every rule, result and command. |
| [`src/signals/qvi_timely.py`](src/signals/qvi_timely.py) | **The final strategy** in code. |
| [`scripts/run_final_analysis.py`](scripts/run_final_analysis.py) | Runs every analysis of the final strategy in one command. |
| [`configs/final.yaml`](configs/final.yaml) | The settings of the final strategy. |
| [`holdout_log.txt`](holdout_log.txt) | Proof the 2016-2025 holdout was run only once. |

## The idea

1. **Cheap for its industry.** A bank always looks cheap next to a software firm, so we compare each stock only with its own industry (12 Fama-French industries), using four valuation ratios.
2. **Real cash, not accounting profit.** Quality is cash-based operating profitability.
3. **Intangibles counted.** R&D and part of SG&A are treated as investment (knowledge and organisation capital), so firms like tech and pharma are not unfairly marked as expensive.
4. **Portfolio.** Long the best 10% (cheap and profitable), short the worst 10%, value-weighted, rebalanced every 3 months, after realistic trading costs for a $100m fund.

**Data:** CRSP and Compustat, US stocks 1963 to 2025, tested against the CAPM, Fama-French and q-factor models. The years 2016 to 2025 were kept untouched as a holdout and run only once at the end.

## Main results

**Value-weighted, net of trading costs, % per month (t-stat in brackets):**

| | 1963-2015 (research) | 2016-2025 (holdout, run once) |
|---|---|---|
| Net return | 0.33 (2.6) | 0.73 (2.2) |
| Fama-French 6-factor alpha | 0.53 (3.8) | 0.75 (2.7) |
| q5 alpha (Hou, Mo, Xue and Zhang) | 0.41 (2.6) | 0.58 (2.4) |

![Growth of 1 dollar](figures/growth_of_1_dollar.png)

Value of $1 invested in July 1963. The shaded area is the 2016-2025 holdout.

![Returns by decile](figures/returns_by_decile.png)

Average return and q5 alpha for each decile, from the most expensive and unprofitable (1) to the cheapest and most profitable (10).

## Project structure

```
configs/
  final.yaml            settings of the final strategy (sample, universe, costs, robustness)
  annual.yaml           settings of the annual version used for comparison
  default.yaml          settings for the replication of published anomalies
src/
  data/                 cleaning of the WRDS files, trading-cost inputs, factor data
  signals/              one file per signal
    qvi_timely.py       THE FINAL STRATEGY (built in _qvi_ext.py)
    qvi_intan_full.py   its annual version (built in _qvi_plus.py)
    asset_growth.py, book_to_market.py, momentum.py
                        published anomalies, used to check the pipeline
    _*.py               helpers: industries, intangible capital, value and quality scores
  portfolio/            portfolio sorts and the trading-cost model
  evaluation/           factor-model regressions and performance statistics
What_the_Factors_Miss_Value_Quality_Intangibles.pdf   the final report
scripts/
  run_signal.py         backtest one signal (portfolios, costs, alphas, robustness)
  run_final_analysis.py every analysis of the final strategy in one command
  analyse_strategy.py   luck (bootstrap), dependence on a few years, crises, overlay
  run_capacity.py       fund size and cost-model sensitivity
  overfit_tests.py      placebo, random half universes, neighbouring parameters
  yearly_performance.py year-by-year returns as a fund
  make_charts.py        interactive chart (results/charts/performance.html)
  compare_strategies.py final strategy vs its annual version
  run_asset_growth.py   reproduces the professor's asset-growth numbers
  validate_signal.py    compares a signal's portfolios with Ken French's
holdout_log.txt         every use of the 2016-2025 holdout
```

## How to run

Run every command from the project folder. Python 3.10+, then once:
`pip install -r requirements.txt`.

1. **Data (once).** The CRSP and Compustat files come from WRDS (licensed, not in git).
   Put `crsp_monthly.csv`, `ccm_funda.csv` and `crsp_daily.csv` in `data/raw/`, then:
   ```
   python convert_to_parquet.py crsp_daily.csv
   python src/data/clean.py
   ```
   The factor file `data/external/factors_monthly.csv` is in git (public Fama-French and
   q-factor data), so every run uses the same vintage.
2. **Check the pipeline.**
   ```
   python scripts/run_asset_growth.py                     # professor's numbers
   python scripts/validate_signal.py --signal momentum    # vs Ken French's portfolios
   ```
3. **Final strategy, everything.**
   ```
   python scripts/run_final_analysis.py
   python scripts/compare_strategies.py
   ```

**Holdout discipline.** The years from 2016 are fixed as holdout in `scripts/run_signal.py`
(`HOLDOUT_START`): without `--holdout` every period is cut at 2015-12, whatever the config
says. Each `--holdout` run is recorded in `holdout_log.txt`. The holdout of the final
strategy has been run once.

## Team

Marco D'Amico, Roberto Berardi, Roatanak Cédric Nim, Viola Brignoli, Ana Lucía Clavijo Martínez, Claudio Marcoli.
