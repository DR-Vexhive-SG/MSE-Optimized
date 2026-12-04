---
name: Bug report
about: Something in the framework does not work as the README says
labels: bug
---

**What did you run?** The exact command and the commit (`git rev-parse --short HEAD`).

**Was it the supported path?** `python -m pytest tests` is supported; the
`test_*.py` scripts at the repository root are scratch and drift from the API.

**What did you expect?**

**What happened?** Full traceback or the printed state transitions.

**Environment:** Python and PyTorch versions, OS, GPU if the run used one.

**Is there a report in `docs/` that covers this?** Link it, so a disagreement
between a report and the current code is visible instead of silently preferring one.
