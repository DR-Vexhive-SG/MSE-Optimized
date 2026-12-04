# MSE-Optimized

[![CI](https://github.com/DR-Vexhive-SG/MSE-Optimized/actions/workflows/ci.yml/badge.svg)](https://github.com/DR-Vexhive-SG/MSE-Optimized/actions/workflows/ci.yml)
![License: GPL v3](https://img.shields.io/badge/license-GPLv3-blue)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![Status](https://img.shields.io/badge/status-research%20prototype-orange)

**Multi-agent Stochastic Engine** — a research framework for regime-aware trading agents built from
reinforcement learning, variational meta-learning, Hinton's Forward-Forward algorithm and an explicit axiom
system (A1–A16).

> **Status: research prototype.** MSE is an experiment in how far a self-modifying agent can go with formal
> invariants, not a trading product, a strategy or a signal service. Nothing here is a profitability claim:
> the market files are samples and the recorded sessions are small, fixed-order replays.

## Why MSE-Optimized?

A trading agent that learns from price bars fails in a specific way: it overfits the regime it was trained
in. A breakout pattern that pays in a trending market destroys capital in a lateral one, and the loss shows
up after the agent has already adapted to the wrong regime.

MSE attacks that with four ideas that have to hold at the same time:

1. **Patterns crystallize, they are not declared.** A pattern starts soft and only becomes usable after its
   evidence `E(pt)` crosses a configurable threshold (`0.70`). New regimes do not inherit old patterns.
2. **Regimes are detected, not assumed.** Each bar is classified (bull, bear, lateral, volatile) and the
   position sizing — stop-loss, take-profit, max holding — is chosen per regime.
3. **Learning has two speeds.** Twenty-four immutable meta-meta-parameters (`Psi`) define how the system
   learns; fifteen optimizable meta-parameters (`Phi`) are trained with REINFORCE and finite-difference
   variational optimization.
4. **Axioms are invariants, not documentation.** A1–A16 are checked at runtime, so inconsistent state fails
   loudly instead of silently teaching the agent something false.

The Forward-Forward pass (Hinton) is used as a meta-pattern: when crystallization stalls, it offers a second
objective that can escape the stagnation without discarding the crystallized set.

## Architecture

```
src/python/
├── core/                      # Psi: 24 immutable meta-meta-parameters, core constants
├── learning/                  # Phi: variational meta-learner, meta-optimizer, pattern learner
└── market/                    # the trading domain
    ├── axioms.py                    # market axioms (A1-A16)
    ├── axiom_validator.py           # runtime validation of those axioms
    ├── regime_validator.py          # regime detection per bar
    ├── market_pattern_database.py    # 15 built-in patterns across three regimes
    ├── structural_induction.py      # emergent pattern discovery
    ├── time_series_state.py         # one state per bar window
    ├── trading_bot.py               # TradingBot, Backtester, TradingBotAutonomous
    └── meta/                        # Forward-Forward pass, trading meta-learner
```

## Repository map

| Path | What lives there |
|---|---|
| `src/python/` | the framework: core, learning and the trading domain |
| `tests/` | the supported test entry point (`pytest`) |
| `docs/v5/`, `docs/v6/` | formal specification, operator manual, pattern catalog, phase reports |
| `data/market/` | 12 sample OHLCV files (BTC, ETH, SOL, ADA, DOT, LINK, MATIC, UNI, XRP, AVAX, ATOM, REP) |
| `data/patterns/` | persisted meta-policy (`meta_policy.pkl`) |
| `data/test_results/` | recorded session replays used by the phase reports |
| `test_*.py` (repository root) | research scratch scripts from the v5/v6 iterations, not a supported entry point |
| `scripts/archive/` | one-off analysis scripts kept for reproducibility of past reports |

## Quick start

Requires Python 3.10+ and PyTorch. Verified here on Python 3.14 with PyTorch 2.9.1.

```bash
git clone https://github.com/DR-Vexhive-SG/MSE-Optimized.git
cd MSE-Optimized
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt

# supported entry point: the pytest suite (one test today)
python -m pytest tests -v
```

Expected output ends with `1 passed`; the test returns its result instead of asserting, which is what the
pytest warning is about.

A manual run of the engine, using one sample market file (`500` bars):

```python
import sys; sys.path.insert(0, '.')
import pandas as pd
from src.python.market.market_pattern_database import MarketPatternDatabase, create_builtin_patterns
from src.python.market.trading_bot import TradingBotAutonomous
from src.python.market.time_series_state import TimeSeriesState

bars = pd.read_csv('data/market/BTC_USDT.csv')
patterns = MarketPatternDatabase()
patterns.stored_patterns.extend(create_builtin_patterns())   # 15 patterns across three regimes
bot = TradingBotAutonomous(symbol='BTC_USDT', initial_capital=100_000, pattern_db=patterns)

for index in range(50, len(bars)):
    bot.process_state(TimeSeriesState(data=bars.iloc[:index + 1], symbol='BTC_USDT', window_size=50))
```

The `test_*.py` scripts at the repository root are the v5/v6 scratch runs and several of them have drifted
from the current `TimeSeriesState` API; `pytest tests` is the supported path. They are kept because the
reports in `docs/` cite their output.

## What the framework contains

- **Psi** — 24 immutable meta-meta-parameters that govern learning dynamics: how fast patterns may
  crystallize, how much exploration is allowed, how the regime classifier is weighted.
- **Phi** — 15 optimizable meta-parameters trained with REINFORCE gradients plus finite-difference
  variational optimization.
- **Pattern crystallization** — soft patterns from structural induction, usable above `E(pt) >= 0.70`.
- **Regime-adaptive sizing** — triple-barrier positions (stop-loss, take-profit, max holding) per regime.
- **Intrinsic motivation (A14–A16)** — a Lagrangian cost that pays for exploration and logs
  meta-consciousness decisions.
- **Forward-Forward** — a second objective used as a meta-pattern when crystallization stalls.

The design started on Sudoku as a domain-agnostic reasoning test and was specialized to crypto markets,
which is why the framework separates `core/`, `learning/` and `market/` instead of hardcoding prices.

## Documentation

Start with the formal specification, then the operator manual:

| Document | What it answers |
|---|---|
| [Formal specification v5.0.1-R](docs/v6/ESPECIFICACI%C3%93N%20FORMAL%20v5.0.1-R.txt) | the axioms, the state machine and the invariants |
| [Operator manual v5.0.2-R](docs/v6/MANUAL%20OFICIAL%20DEL%20M%C3%89TODO%20DE%20RAZONAMIENTO%20EVOLUTIVO%20%28MSE%29.txt) | how to run a session and read its output |
| [Pattern catalog](docs/v6/PATTERN_CATALOG.md) | the 15 built-in patterns, regime by regime |
| [Phase 1D improvements](docs/v6/1D.4_CODE_IMPROVEMENTS.md) | what changed in the last iteration and why |
| [Crystallization fix report](docs/v6/CRYSTALLIZATION_FIX_REPORT.md) | the threshold bug and its calibration |
| [v5 directory](docs/v5/) | the v5 specification and reports this framework grew from |

## Results and limits

`data/test_results/` holds three recorded replays: a fixed symbol order, a reset on the same order, and a
reset with a different order (BTC, ETH, SOL, ADA). They exist to show that the state resets deterministically
and that a session can be replayed — not to show an edge.

Known limits:

- The framework is validated on sample data and short replays; there is no walk-forward study over years of
  history.
- Regime detection is rule-based and calibrated by hand, not learned end to end.
- `data/patterns/meta_policy.pkl` is a small persisted meta-policy; the pattern database starts empty when
  `data/patterns/hybrid_pattern_db.pkl.gz` is absent, which is the default in a fresh clone.
- Root `test_*.py` scripts are scratch: expect API drift.

## Roadmap

- Rebuild the scratch scripts as pytest cases with fixtures, so the reports become reproducible tests.
- Run a walk-forward study with explicit costs and out-of-sample splits.
- Replace the hand-calibrated regime thresholds with a learned classifier and compare against the current
  rule-based one.
- Persist the crystallized pattern database in a versioned format with migrations.

## Contributing

Contributions are welcome under the GPLv3: improvements stay open. Read [CONTRIBUTING.md](CONTRIBUTING.md)
first, then open a bug with the issue template — it asks for the exact command and for whether you used the
supported `pytest` path, so scratch-script drift is visible instead of hidden.

## License

GNU General Public License v3.0 — see [LICENSE](LICENSE), whose header names the holder: **Copyright (C)
2026 Vexhive**. If you distribute a modified version, disclose its source and license it under GPLv3 as well; a
private build or a fork that is never distributed does not need to publish anything.

## Citation

```bibtex
@software{MSE-Optimized,
  author = {Vexhive},
  title = {MSE-Optimized: Multi-agent Stochastic Engine for Autonomous Trading},
  year = {2026},
  url = {https://github.com/DR-Vexhive-SG/MSE-Optimized}
}
```
