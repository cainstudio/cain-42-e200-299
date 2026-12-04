# E254 — Statistical reanalysis of E250

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Recomputed from the 16 sealed per-world rows in `E250_RUN_REPORT.json`.

| Comparison | mean diff | SD of diff | SE | wins/losses/ties | E250 bootstrap 95% CI | E250 verdict |
|---|---|---|---|---|---|---|
| final − G0 | +0.0036 | 0.0418 | 0.0105 | 7 / 4 / 5 | [−0.0156, +0.0229] | NOT_SUPPORTED |
| final − compute48 | +0.0005 | 0.0246 | 0.0062 | 2 / 2 / 12 | [−0.0109, +0.0125] | NOT_SUPPORTED |
| final − random | +0.0240 | 0.0433 | 0.0108 | 10 / 6 / 0 | [+0.0047, +0.0432] | SUPPORTED |

## Problems found
1. **The reported `p_one_sided` is inverted.** It is computed as the share of bootstrap means ≥ 0, which is the probability of
   *improvement*, not a p-value. For H3 it reads 0.990 although the CI excludes 0. Verdicts used the CI and are unaffected, but the
   published p-values should be read as `1 − p`.
2. **Power.** With 16 worlds the SE is 0.006–0.011. Detecting a +0.01 improvement with 80% power at one-sided α = 0.05 needs about
   **108** worlds vs G0 and **37** vs compute48 (from the observed SDs). E250 could not have detected the effect sizes it was
   looking for. The NOT_SUPPORTED verdicts mean "not shown", not "shown absent".
3. **Ceiling.** The best 3-edge subset per sealed world (exhaustive, 120 subsets) averages **0.7714**; all arms sit 0.08–0.10 below
   it. Per property: triangle 0.725 (ceiling 0.788), connected 0.697 (0.773), isolated 0.648 (0.750). There was room to improve, but
   the DSL's 7 distinct behaviours could not reach it.
4. **H3 alone.** A paired t-test gives t = 2.2 (one-sided p ≈ 0.02); a sign test on 10 vs 6 gives p ≈ 0.23. The "beats random"
   result is weak and depends on the test chosen.

## Consequence for E254
E254 uses 300 sealed worlds per domain per salt (×3 CRN episodes), a preregistered practical-effect floor (0.02), one-sided paired
t-tests with Holm correction over all 28 primary tests, and reports Wilcoxon and sign tests alongside.
