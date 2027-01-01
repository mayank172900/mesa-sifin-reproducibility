# MESA Criticality Experiments

[Preprint on Zenodo](https://zenodo.org/records/20341461) · [Full text and appendix](mesa_sifin_ssrn_source_bundle/mesa_sifin_ssrn_full.pdf) · [Referee quickstart](REFEREE_QUICKSTART.md)

This repository accompanies *Structural Hawkes Ambiguity in Near-Critical
Market Making*. It contains the simulations, empirical diagnostics and
derived results for the study of robust control in Hawkes-driven limit order books.

The experiments cover

- rigorous minimal-model tests of the repaired scaling laws:
  relative critical-slack ambiguity gives
  `robustness premium ~ epsilon_rel / (1-rho)^2`, while absolute branching
  matrix ambiguity gives one extra critical factor;
- Monte Carlo checks that Hawkes count variability diverges near criticality;
- robust-vs-nominal market-making stress tests under structural misspecification;
- policy time-step convergence audits for the stressed near-critical cases;
- Ogata-binned arrival audits for headline robust policy comparisons;
- reduced event-queue backtests with quote/no-quote side-time accounting;
- public LOBSTER top-of-book, offset-aware L1, displayed-depth level-10,
  residual-volume priority-aware level-10, deepest-public level-50 AAPL/MSFT,
  and priority-assumption sensitivity replay with transparent queue-position
  diagnostics;
- observable level-10 order-book reconstruction audits against official
  LOBSTER snapshots;
- a finite-scenario robust DP with explicit bid/ask quote/no-quote actions;
- an interior quote-map sensitivity diagnostic matching the smooth optimizer
  derivative theorem and flagging capped/no-quote regions as nonsmooth;
- finite-population error proxies for the mean-field degradation claim;
- Ogata simulator validation, discretization-bias checks, and corrected
  public-data Hawkes calibration diagnostics on LOBSTER samples, including
  grouped and side-aware marked multivariate Hawkes fits plus
  state-conditioned residual diagnostics;
- public Binance BTCUSDT/ETHUSDT/SOLUSDT aggregate-trade event panels with
  one-second clustering summaries and fixed-beta Hawkes diagnostics.

Layout:

```text
src/mesa/                       mesa package: Hawkes simulation, spectral, control, DP, calibration, replay
scripts/                        Entry points: run_all.py, data fetchers, Hawkes fits, LOBSTER replays, benchmark
tests/                          pytest suite
results/                        Committed raw/, tables/ and figures/ outputs (indexed in README_REPRODUCE.md)
paper/                          Manuscript and appendix (TeX and PDF) and experiment reports
mesa_sifin_ssrn_source_bundle/  SSRN version: TeX, PDFs, and a copy of results/figures
Makefile                        test, quick, full, data, hawkes, replay, paper, reproduce targets
DATA_AVAILABILITY.md            What data is and is not included
```

The SSRN version is titled "Structural Hawkes Ambiguity in Near-Critical
Market Making". The [combined PDF](mesa_sifin_ssrn_source_bundle/mesa_sifin_ssrn_full.pdf) includes the appendix. `paper/mesa_sifin_manuscript.pdf` is a separate manuscript build
titled "Structural Ambiguity Amplification in Near-Critical Hawkes Market
Making". `configs/default.json` is not read by the scripts; run settings come
from `ExperimentConfig` in `src/mesa/experiments.py`.

## Verification and reproduction

Start with the [offline checks](REFEREE_QUICKSTART.md#offline-verification-from-a-clean-checkout)
to run the tests, a small simulation grid and synthetic estimator validation
without changing the published results.

Raw market data is excluded. Read [Data availability](DATA_AVAILABILITY.md)
and follow the [acquisition and replay steps](REFEREE_QUICKSTART.md#external-market-data-reproduction)
before running the LOBSTER or Binance diagnostics. The
[reproduction guide](README_REPRODUCE.md) lists the full experiments,
benchmark commands and outputs.

Paper-facing artifacts:

- `paper/control_proof_completion_map.md`
- `paper/queue_position_replay_completeness.md`
- `paper/m_series_optimization_report.md`
- `paper/experiment_report.md`
- `paper/ablation_sota_report.md`
- `paper/datasets_and_empirical_scope.md`
- `paper/mesa_scalar_theory_appendix.pdf`
- `paper/mesa_sifin_manuscript.pdf`
- `mesa_sifin_ssrn_source_bundle/mesa_sifin_ssrn_full.pdf`
- `README_REPRODUCE.md`
- `REFEREE_QUICKSTART.md`

The current scientific stance is deliberately conservative: the first
publishable paper should center the reduced scalar and finite-dimensional
Perron-visible Hawkes robust-control theorem, reproducible Perron/multitype
experiments, and honest calibration diagnostics. The appendix now verifies the
finite-state robust Bellman layer, compact truncated continuous-intensity
multitype HJBI bridge, untruncated Lyapunov stability/truncation bridge,
weighted comparison for the untruncated HJBI in the corresponding weighted
class, local differentiability for strictly concave interior robust quote
optimizers with a smooth active worst-case selector, and an assembled
end-to-end multitype control theorem for that stated class. The broader
graphon/MFG, boundary/no-quote active-set smoothness, and richer
state-dependent Hawkes extensions remain follow-up work unless fully proved.
