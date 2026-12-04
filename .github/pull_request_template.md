**What does this change?** The problem and the smallest fix; link the issue if
there is one.

**What did you run?** The exact command and the commit
(`git rev-parse --short HEAD`).

**Was it the supported path?** `python -m pytest tests` is supported; the
`test_*.py` scripts at the repository root are scratch and drift from the API.

**Does it touch the numbers in the README?** If it does, say what was measured,
on what machine and with which command; otherwise say "No".

**Did you add a test?** `tests/` is the supported path. Name the file that covers
the behavior, or explain why it is not testable.

**Does a report in `docs/` cover this?** Link it, so a disagreement between a
report and the current code is visible instead of silently preferring one.

**License.** Contributions are published under GPLv3 (see
[LICENSE](../LICENSE)); no new dependencies unless they are necessary and
GPLv3-compatible.
