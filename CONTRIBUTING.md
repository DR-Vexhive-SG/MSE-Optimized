# Contributing to MSE-Optimized

MSE is a research prototype; fixes, tests and documentation are welcome. The
project stays under GPLv3, so every contribution is published under the same
license (see [LICENSE](LICENSE)).

## Before you start

- Open an issue for anything larger than a typo. The scope is narrow — axioms
  A1–A16, regime-aware sizing, pattern crystallization — and a PR that does not
  fit it is closed even when the code is good.
- Do not send results or profitability claims. This repository has no signal
  service; the market files are samples and the replays are fixed-order tests.

## Local checks

Run the supported entry point before opening a PR:

```sh
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python -m pytest tests -v
```

`tests/` is the supported path. The `test_*.py` scripts at the repository root
are v5/v6 scratch runs and are known to drift from the current API; a change that
only keeps a scratch script working is not a fix.

## What a good PR contains

- The smallest change that fixes the problem, with a test in `tests/` when the
  behavior is testable.
- A note on what was measured and on what machine, if the change touches the
  numbers in the README.
- No reformatting of unrelated files and no new dependencies unless they are
  necessary and GPLv3-compatible.
