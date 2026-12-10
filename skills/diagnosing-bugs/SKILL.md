---
name: diagnosing-bugs
description: Use for bugs, failing tests, regressions, flaky or slow behavior when the cause is not already obvious. Gated loop - reproduce, minimise, hypothesise, instrument, fix, regression-test.
---

No fix before phase 1 passes. Each phase ends with evidence, not belief.

1. **Reproduce.** Build the cheapest loop that goes red on this bug: command, test, script, or notebook cell. Run it; quote the failure. Cannot reproduce: say so, get logs or inputs from the user; do not guess a fix.
2. **Minimise.** Shrink input, config, and code path until the failure stays red with the least moving parts. Note what removing each piece did.
3. **Hypothesise.** Write 2-3 candidate causes, ranked, each with the observation that would falsify it. One-line each.
4. **Instrument.** Add temporary prints, asserts, or a debugger to test the top hypothesis. Read output; confirm or kill it. Repeat. Remove instrumentation afterwards.
5. **Fix.** Root cause, smallest change (`ponytail`). Symptom patch, retry, or broad catch is not a fix.
6. **Regression test.** Failing test through the public interface (`behavior-tests`), red without the fix, green with it. Run the repro loop and the neighbors (callers, same-module tests).

Two failed hypotheses in a row: stop, re-read the code path end to end, widen the question; consider escalating the model.
Report: root cause, evidence line, fix, the test, what you ran to check neighbors. Hard-to-reproduce or user-visible bug: also a demo cell (`demo-notebook`) showing the old failure and the new result.
