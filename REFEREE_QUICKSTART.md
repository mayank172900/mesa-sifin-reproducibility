# Referee Quickstart

## Offline verification from a clean checkout

Run from the repository root with Python 3.12 and Make. Set up a fresh
environment first. Installing dependencies requires network access unless
you already have the packages locally.

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
```

With the environment active, these checks run without downloads or raw
market data. They leave the published tables and figures in `results/` intact.

```bash
make test
PYTHONPATH=src python3 scripts/run_all.py --quick --jobs 2 --results .verify-offline
PYTHONPATH=src python3 scripts/fit_lobster_hawkes.py --skip-panel --validate-estimator --results .verify-offline
```

The quick run uses a reduced simulation grid. Check
`.verify-offline/tables/scaling_exponent_fits.csv` and
`.verify-offline/tables/policy_stress_metrics.csv`. The last command checks
the univariate and marked estimators on synthetic events. Its tables are
`.verify-offline/tables/lobster_hawkes_estimator_validation.csv` and
`.verify-offline/tables/lobster_marked_hawkes_estimator_validation.csv`.

## External market-data reproduction

Read [Data availability](DATA_AVAILABILITY.md) before fetching data.
Raw LOBSTER and Binance files are excluded from Git. Only download samples
you have permission to use. These targets write to `results/` and can
replace committed outputs.

First acquire the inputs with network access. If the fetch fails, stop here.
For individual downloads or to check the expected tickers, depths and dates,
see [Public data sanity checks](README_REPRODUCE.md#public-data-sanity-checks).

```bash
make data
```

This fetches level-1 and level-10 LOBSTER samples into `data/raw/lobster/`,
crypto depth samples and Binance aggregate trades into their respective
directories under `data/raw/`. The Binance fits read `data/raw/binance/aggTrades/`.

Once the inputs are available, run the Hawkes diagnostics, then the LOBSTER
replays and reconstruction audit. Even with `--skip-panel`, the LOBSTER
`--diagnostics` flag reads market data.

```bash
make hawkes
make replay
make reconstruct
```

For the optional level-50 replay, `make deepest-replay` first downloads the
AAPL and MSFT samples and then runs the replay. The separate hardware
benchmark (`make benchmark`) needs no market data and rewrites the benchmark
tables and `paper/m_series_optimization_report.md`.

## Committed outputs

You can inspect these files directly, including the empirical results,
without running either workflow.

- `results/tables/scaling_exponent_fits.csv`
- `results/tables/spectral_gap_ablation_fits.csv`
- `results/tables/policy_stress_metrics.csv`
- `results/tables/policy_pairwise_tests.csv`
- `results/tables/policy_dt_convergence_summary.csv`
- `results/tables/policy_ogata_audit_summary.csv`
- `results/tables/event_queue_backtest_summary.csv`
- `results/tables/lobster_top_of_book_replay_summary.csv`
- `results/tables/lobster_l1_quote_replay_summary.csv`
- `results/tables/lobster_depth_quote_replay_summary.csv`
- `results/tables/lobster_priority_depth_quote_replay_summary.csv`
- `results/tables/lobster_priority_depth_sensitivity_summary.csv`
- `results/tables/lobster_deepest_public_priority_replay_summary.csv`
- `results/tables/lobster_orderbook_reconstruction_summary.csv`
- `results/tables/robust_dp_quotes.csv`
- `results/tables/dp_ablation_table.csv`
- `results/tables/quote_sensitivity_diagnostic_summary.csv`
- `results/tables/m_series_benchmark.csv`
- `results/tables/m_series_benchmark_environment.csv`
- `results/tables/sota_comparison.csv`
- `paper/m_series_optimization_report.md`
- `results/tables/lobster_hawkes_fit_by_event_type.csv`
- `results/tables/lobster_marked_hawkes_estimator_validation.csv`
- `results/tables/lobster_timestamp_resolution_sensitivity.csv`
- `results/tables/lobster_hawkes_multiscale_best.csv`
- `results/tables/lobster_marked_hawkes_multivariate_best.csv`
- `results/tables/lobster_side_marked_hawkes_multivariate_best.csv`
- `results/tables/lobster_side_marked_state_residuals_summary.csv`
- `results/tables/binance_aggtrades_sanity_summary.csv`
- `results/tables/binance_aggtrades_hawkes_best.csv`
- `results/figures/criticality_scaling.png`
- `results/figures/spectral_gap_ablation.png`
- `results/figures/policy_stress.png`
- `results/figures/policy_dt_convergence.png`
- `results/figures/policy_ogata_audit.png`
- `results/figures/event_queue_backtest.png`
- `results/figures/lobster_top_of_book_replay.png`
- `results/figures/lobster_l1_quote_replay.png`
- `results/figures/lobster_depth_quote_replay.png`
- `results/figures/lobster_priority_depth_quote_replay.png`
- `results/figures/lobster_priority_depth_sensitivity.png`
- `results/figures/lobster_orderbook_reconstruction.png`
- `results/figures/robust_dp_quotes.png`
- `results/figures/quote_sensitivity_diagnostic.png`
- `results/figures/lobster_hawkes_event_type_rho_beta.png`
- `results/figures/lobster_marked_hawkes_estimator_validation.png`
- `results/figures/lobster_hawkes_multiscale.png`
- `results/figures/lobster_marked_hawkes_multivariate.png`
- `results/figures/lobster_side_marked_hawkes_multivariate.png`
- `results/figures/lobster_side_marked_state_residuals.png`
- `results/figures/binance_aggtrades_hawkes.png`

The package is intentionally small enough to audit. The current implementation
has a scalar and finite-dimensional Perron reduced-form proof appendix, a
conditional multitype HJBI/control proof chain for the stated exponential
Hawkes class (`paper/control_proof_completion_map.md`), a reduced quote/no-quote
DP, an event-queue stress test, offset-aware L1 public replay, displayed-depth
and residual-volume priority-aware level-10 replay with an auditable
queue-position note (`paper/queue_position_replay_completeness.md`), a
deepest-public level-50 AAPL/MSFT priority replay, a priority-assumption
sensitivity grid, observable order-book reconstruction audit,
state-conditioned residual diagnostics, Binance aggregate-trade event
diagnostics, and a reproducible numerical spine.
It verifies the finite-state Bellman layer, gives a compact truncated
continuous-intensity multitype HJBI bridge under compact-PDMP DPP/comparison
hypotheses, proves an untruncated Lyapunov stability/truncation bridge with
`p>1` tail control, proves weighted comparison for fixed-boundary weighted
subclasses, and gives local differentiability for smooth interior robust quote
optimizers.
The paper claim should therefore be stated as:

> The structural ambiguity premium follows the spectral resolvent in the
> controlled minimal model; full Hawkes simulations confirm near-critical
> amplification, expose normalization-dependent exponent changes, and show why
> public-data Hawkes calibration must be treated as a diagnostic rather than a
> black-box structural input.
