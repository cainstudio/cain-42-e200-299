# CAIN-42 — recursive-discovery benchmark: metric dictionary (2026-12-01)

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.** No single RSI score is defined. Each metric below is
reported separately with its denominator and uncertainty. A value without a sealed artifact link is not a claim.

| # | Dimension | Exact definition | Unit / denominator | Uncertainty | Calculation |
|---|---|---|---|---|---|
| M1 | Discovery quality | Mean capability of the promoted artefact on **held-out** instances | capability units (0–1) | paired 95% CI; MDE80 at planned n | `E246X_RUN_REPORT.json` → `results.*.*.held_mean`; `ASCENT_RUN_REPORT.json` → `results` |
| M2 | Discovery efficiency | Search cost (mapping sweeps) per promoted artefact that clears the promotion rule | sweeps / promotion | exact counts | `meta.evals` per arm in `E246X_ROWS.json`; `E.BUDGET` in `ascent.py` |
| M3 | Novelty | Capability on tasks that require an artefact absent from the initial library | capability units | paired CI | OEL-2/OEL-3/SYNTH bundles; **no new run this session** |
| M4 | Transfer | Held-out-family capability minus the best single-family process at equal budget | Δ capability | paired CI + MDE80 | `E246X_RUN_REPORT.json` → `primary.*`; `ASCENT_RUN_REPORT.json` → `primary` |
| M5 | Generalization | Mean over ≥2 fresh salts and ≥2 fresh families; direction must agree | Δ capability | per-salt CI | both reports → `salt1`/`salt2` |
| M6 | Verification | Sealed-bundle verifier checks passed / total, plus tamper classes rejected | checks | exact | `*_VERIFICATION_RESULTS.json`; tamper suites (E246-X 5/5, ASCENT-1 5/5) |
| M7 | Reliability | Fraction of arms that regress (negative on ≥1 salt) and the worst single-salt regression | fraction / Δ | exact | `primary.*.outcome` |
| M8 | Retention | Fraction of verified artefacts still produced by a fresh process/registry reload | fraction | exact | persistence arms in E391-M-style studies; **not measured in E246-X/ASCENT-1** |
| M9 | Recursion | Number of generations after which the *process* metric improves, not the product metric | generations | paired CI on the process endpoint | `ASCENT_RUN_REPORT.json` → `process` (G3−G0) |
| M10 | Meta-improvement | Change in the process's own discovery yield between generation n and n−1 | Δ yield | paired CI | `ASCENT_RUN_REPORT.json` → `process`; E246-X `curves` |

## Reporting rules

1. **Never combine M1–M10 into one number.** Report each arm × salt × metric separately.
2. **A process claim requires M9/M10**, not M1. A higher product score with M9 ≤ 0 is not Level E.
3. **A transfer claim requires M4 ≥ SESOI on both salts**, with the compute-matched control named.
4. **SESOI is declared before the run** (both campaigns: 0.05 capability units).
5. **UNDERPOWERED is a legitimate verdict.** If MDE80 > SESOI, the contrast cannot decide the question.
6. **Compute accounting:** E246-X and ASCENT-1 count search in mapping sweeps; the campaign table is
   precomputed and shared by every arm (common random numbers), so simulation cost is not in the contrast.
7. **Reproduction classes are separate:** internal verifier / same-team clean copy / separate process /
   independent researcher / independent organization / external scientific review. Counts must never be merged.

## Current values (this session)

| metric | E246-X | ASCENT-1 |
|---|---|---|
| M1 held-out, best search arm | 0.385 / 0.407 (random search) | 0.369 / 0.393 (compute-matched) |
| M1 held-out, recursive arm | 0.355 / 0.373 | 0.349 / 0.384 |
| M4 transfer vs compute-matched | +0.028 / +0.020 (below SESOI) | −0.021 / −0.009 |
| M6 verifier | 18/18 | 16/16 |
| M6 tamper rejected | 5/5 | 5/5 |
| M9 process change | G6−G0 +0.116 / +0.101 (dev, not sealed) | G3−G0 −0.008 / −0.009 |
| M10 meta-improvement | recursion gate E−D +0.004 / +0.008 | carried−random prior +0.008 / +0.022 |
| external reproduction | 0 | 0 |
