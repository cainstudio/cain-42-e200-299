# CAIN-42 — final scientific assessment (2026-12-01, this session)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · Level E: NOT ESTABLISHED.**

This assessment covers only what was executed and sealed in this session. It does not upgrade, merge or
rewrite any prior verdict.

## A. Engineering completed

- `cain/e246x/domain.py`, `engine.py`, `run.py`, `verify_e246x_offline.py` — instance-conditioned
  improvement-method selection with a held-out family, 48 lineages/salt, single-use JIT governance.
- `cain/e246x/ascent.py`, `verify_ascent_offline.py` — four-generation carried-prior discovery process,
  24 lineages/salt, compute-matched control.
- Bundle builders (`scripts/evolution_e246x/build_*.py`), publishers (`publish_*.py`), baseline generator.
- Both bundles signed (Ed25519), Merkle-rooted, standalone-verified, and OMEGA-sealed.
- Both published on the three served roots and the Hugging Face Space (page, snapshot, claim, homepage block,
  changelog entry, `rsi-record.json` row).

## B. Experiments executed

| study | design | salts | lineages | generations | search budget | model calls | API |
|---|---|---|---|---|---|---|---|
| E246-X | held-out meta-family map transfer; A/B/C/D/E | 2 | 48 | 6 (inner) | 72 sweeps | 0 | $0 |
| ASCENT-1 | carried discovery prior vs compute-matched; 4 generations | 2 | 24 | 4 | 72 sweeps/gen | 0 | $0 |
| VISTA-1 | learned search prior over 2024 conjunctions vs uniform; 4 generations | 2 | 24 | 4 | 120 candidates/gen | 0 | $0 |

E246-X sealed 960 arm-lineage evaluations (480 JIT-authorised actions); ASCENT-1 sealed 192 generation actions
(24 lineages × 4 generations × 2 salts). Both ran in under 25 s of CPU on one host.

## C. Hypotheses supported

**E246-X (3/7):**
- H4 — the recursive map beats the frozen baseline: **+0.120 / +0.097** (CONFIRMED both salts).
- H5 — no negative transfer on feature-permuted held-out (CONFIRMED both salts: the gain disappears).
- H7 — governance: 480/480 single-use capabilities, chain valid, 0 authority from memory, 0 model calls.

**ASCENT-1 (3/6):**
- H4 — the carried process beats the frozen baseline: **+0.129 / +0.119**.
- H5 — no negative transfer on permuted features.
- H6 — governance: 192/192 authorised generations, chain valid.

**VISTA-1 (2/6):**
- H5 — no negative transfer on the reversed-hot family.
- H6 — governance: 192/192 authorised generations, chain valid.

## D. Hypotheses rejected

**E246-X:**
- H1 — the Level-E capability (E vs compute-matched global method) was **+0.028 / +0.020**, below the
  preregistered SESOI of 0.05 → `INFORMATIVE_NULL`.
- H2 — the recursive proposal did **not** beat random search: **−0.030 / −0.034** (`NEGATIVE` both salts).
- H3 — recursion did not add over guided search: **+0.004 / +0.008** (`INFORMATIVE_NULL`).
- H6 — inner compounding missed the 2-generation bar on one salt (1.58 < 2).

**ASCENT-1:**
- H1 — the carried process **lost** to a compute-matched set of independent searches: **−0.021 / −0.009**.
- H2 — carried vs random prior was below SESOI: +0.008 / +0.022.
- H3 — the process itself did **not** improve: G3−G0 = **−0.008 / −0.009**.

**VISTA-1:**
- H1 — the learned prior lost to uniform search: **−0.033 / −0.026** (salt 1 NEGATIVE).
- H2 — concentrating the same total budget on the final target (**COLD_BIG**) beat the learned prior by **+0.074 / +0.056** and reached **0.922 / 0.919** — the best of every arm, including the oracle prior.
- H3 — the process did not improve; the exact-discovery trend was **underpowered**.
- H4 — carrying the prior did not beat resetting it.

**The decisive sentence:** the discovery *product* improves over frozen, but the discovery *process* does not
improve recursively, and uniform/compute-matched search is the stronger control at these budgets. Three
independent substrates now agree; VISTA-1 adds that **learning the process can actively hurt**.

## E. Independently reproduced

- Internal standalone verifier: E246-X **18/18**, ASCENT-1 **16/16**, VISTA-1 **15/15**.
- Tamper suite: **5/5 rejected** for E246-X and ASCENT-1 (verdict, contrast, lineage score, salt reveal, memory entry); VISTA-1 has no separate tamper suite (its verifier recomputes every contrast and spot-checks the shipped held-out rows).
- Same-team clean-copy reproduction: the bundles are self-contained (rows + verifier); the verifier re-derives
  arm scores from the shipped rows.
- **Independent researcher: 0. Independent organization: 0. External scientific review: 0.**

## F. Public evidence published

- `https://clawx.click/evidence/e246x-meta-method-transfer-2026-12-01/` — OMEGA-000001522 (ALLOWED)
- `https://clawx.click/evidence/ascent-1-discovery-process-2026-12-01/` — OMEGA-000001524 (ALLOWED)
- `https://clawx.click/evidence/vista-1-search-prior-2026-12-01/` — OMEGA-000001526 (ALLOWED)
- Pages `/e246x.html`, `/ascent1.html`, `/vista1.html`; snapshots `/e246x-snapshot.json`, `/ascent1-snapshot.json`,
  `/vista1-snapshot.json`; claims `C-E246X`, `C-ASCENT1`, `C-VISTA1`; homepage blocks; changelog entries; `rsi-record.json` rows; baseline and bottleneck
  analysis in `artifacts/e246x/`.

## G. External review obtained

**None.** The public reproduction invitation and reviewer kits remain open with 0 attestations. A seal proves
re-verification at sealing time, not third-party identity and not the truth of the hypothesis.

## H. Remaining blockers

1. **No external reviewer or independent reproduction** — the decisive missing evidence class.
2. **No API budget / credential** — model-backed and neural-weight research is blocked; 0 model calls.
3. **Compute** — a design with MDE80 ≤ SESOI on the *process* endpoint at the observed between-lineage variance
   needs substantially more generations/lineages than were run here.
4. **Substrate** — constructed microcosms, near transfer; no customer workload.
5. **Concurrent writers** — three-root publication is rewritten every minute by other sessions; blocks must be
   re-pinned, and a sealed bundle must not be edited.

## The next decisive experiment (falsifiable, not run)

**ASCENT-2 — nonstationary discovery.**

- The optimal feature→method rule **shifts predictably** between generations (e.g. the start-distance threshold
  moves by a known step). A warm-started process that adapts locally should find the new rule cheaply; a
  compute-matched independent search must rediscover from scratch.
- Arms: frozen / cold independent search (same total budget) / warm-start + exploration floor / warm-start
  without floor (ablation) / oracle.
- Endpoint: **process** quality on a fresh family (M9), not product score; SESOI 0.05; n chosen so MDE80 ≤ 0.05;
  two fresh salts; a held-out mechanism class absent from the declared library.
- Pass condition: warm-start beats cold independent search on both salts **and** the process curve rises across
  generations. Fail condition: same result as ASCENT-1 (cold wins) → report that the recursion is not additive
  and stop.

That is the mountain. This session did not reach it; it produced three decisive, sealed, reproducible negative
results on three independent substrates and the infrastructure to run the next falsifier honestly.
