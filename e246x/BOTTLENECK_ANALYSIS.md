# CAIN-42 — RSI bottleneck analysis (2026-12-01)

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · Level E: NOT ESTABLISHED.**

This analysis is derived from the sealed artifacts (see `BASELINE_2026-12-01.json`) and from the two
campaigns executed in this session (`E246-X`, `ASCENT-1`). It does not upgrade any prior verdict.

## A. Depth saturation

**What the record shows.** `DEPTH-100` (OMEGA-000001336) reports *linear coverage* across 100 levels but
**no compounding**: more levels buy more coverage, not a better discovery process. `LVE-7` (1507) ran six
generations and found the feedback rule did **not** help (G 5.42 vs A 5.52; G−A −0.104, MDE 0.125), while the
compute-matched stronger search solved **10.0 (+4.48)**: the gain was *compute*, not a better rule. `LVE-8`
(1511) replaced the scalar rule with a grammar rewrite and was **underpowered** (MDE 3.16 of 8).

**Diagnosis.** Depth is not the binding variable. When a deeper arm wins, a stronger compute-matched search
usually wins by at least as much. The two campaigns in this session replicate the pattern:

- `E246-X`: the recursive proposal lost to **uniform random search** at the same 72-sweep budget (E−B =
  −0.030 / −0.034).
- `ASCENT-1`: a carried, evidence-updated discovery prior lost to **four independent uniform searches** at the
  same total budget (−0.021 on salt 1), and made its own process slightly worse (G3−G0 −0.008 / −0.009).

**What would break it.** A depth-matched comparison where the *process* (not the product) is the endpoint, with
a compute-matched search that is forced to choose one fixed process rather than re-searching per generation,
and a substrate whose optimal process differs across families so that a learned process can be strictly better
than any fixed one. Neither campaign satisfied all three; that is the next falsifiable design.

## B. Dependence on human-declared mechanisms

**What the record shows.** `MAL-1` (1345) reports a mechanism library raising **functional depth** (11/11), but
the library is declared. The attempts to remove that dependence are partial:

- `OEL-2` (1019) tried to **invent** a macro and returned `INVENTED_MACRO_NOT_SUPPORTED`: the declared pipeline
  identifies stage-1 by marginal fit, so a parity stage masked by a balanced residual is not identifiable.
- `OEL-3` (1023) fixed identifiability with **joint** search and returned `JOINT_IDENTIFICATION_PARTIAL`
  (5/7): it beat the incumbent on the diagnosed family, but the unseen-family gap did not replicate and the
  random-joint control was not as weak as predicted.
- `SYNTH-1` synthesised a residual-peeling operator and was `PARTIAL`: the gain is **depth + held-out selection
  + the table**, and an untargeted deeper search also beats the declared baseline; inheritance missed its gate
  by 0.0005. `SYNTH-2` showed the inheritance advantage is a **two-evaluation window**, not a curve.

**Diagnosis.** Every "novel mechanism" result in the line is bounded by a **declared grammar** (of macros,
compositions or edit operators). No sealed result demonstrates the discovery of a mechanism class outside the
declared grammar. The provenance distinction in the AGENTS memory is correct: *automatically generated* and
*automatically discovered* are not *independently reproduced*.

**What would break it.** A held-out mechanism class absent from the library, an independent implementation
that reproduces the mechanism's behaviour on fresh inputs, and a compute-matched baseline given the same
search budget over a strictly larger declared class.

## C. Cross-lineage transfer

**What the record shows.** `CLT-1` (1342) is `CROSS_LINEAGE_TRANSFER_PARTIAL`. `OEL-1` (1007) and its fresh-salt
replication `OEL-1R` (1014) support **verified exchange** on constructed open-ended families (OEL ≈0.96–1.00 vs
0.67–0.83 for single-mechanism arms). But `XLT-1` (1031) tried to port the joint-search macro to a different
design problem and returned `NOT_SUPPORTED`: the apparent per-world headroom (**0.115 / 0.281**) did **not**
transfer (split-half gain −0.052 / +0.094; ranking correlation 0.163 / 0.400). `BLIND-GRAMMAR-1` (1512) is
`NOT_SUPPORTED` 2/5, with two published design flaws.

**Diagnosis.** Transfer works when the lineages share a **designed complementary structure** and the imported
object is verified by re-execution. It does not work when the question is whether a **selection** learned on one
distribution predicts another. The line conflates the two.

**Independence level actually achieved:** separate OS processes on one host; provenance roots are study keys.
**Not** separate organizations, not separate administrative domains, and not independently reproduced.

## D. The superorganism improving its own research process

**What the record shows.** `SML-1` (1339) supports the mission loop on constructed tasks (8/8 hypotheses,
including verified exchange and rejection of a capture). `E425-L` measured the equal-experience ledger:
at equal total experience a governed memory is **parity** for identical content, **+0.25** only when the task
needs foreign content, and **+0.042** for a bounded ensemble gain that carries a false-accept cost. `E456-S`
showed per-family routing beats one best agent (245/247 vs 110/115) but the four private-shard control is not
strictly dominated.

**Diagnosis.** The superorganism is a **coordination and verification fabric**, not a capability multiplier.
No sealed study has shown the collective **improving the research process itself** across generations under a
compute-matched control. `ASCENT-1` is the closest direct test in this session and is negative.

## The four invariant bottlenecks (ranked)

1. **Compute-matched dominance.** When the improved process is compared with an equally funded search over the
   same or a larger space, the search matches or wins (LVE-7, prior E246, E246-X, ASCENT-1).
2. **Evidence resolution.** Paired effects are often smaller than the MDE at the planned n (LVE-8; RSD-1: 80% of
   the line's contrasts underpowered at a 5-point SESOI). A tie is a design failure, not a result.
3. **Declared-grammar ceiling.** The organism selects/composes inside a human-declared space; the sealed record
   contains no demonstration of discovering a mechanism class outside it.
4. **No external reproduction.** 0 independent researchers, 0 independent organizations, 0 external scientific
   reviews. Every "verification" in the line is internal or same-team clean-copy.

## What was executed in this session (and what was not)

| item | state |
|---|---|
| Direct Level-E test (single generation, held-out family, compute-matched) | **executed** — E246-X, OMEGA-000001522, `LEVEL_E_NOT_SUPPORTED` 3/7 |
| Multi-generation discovery-process test (4 generations, carried prior) | **executed** — ASCENT-1, OMEGA-000001524, `LEVEL_E_NOT_SUPPORTED` 3/6 |
| RSI-DEPTH-2, MAL-2, CLT-2, SML-2 new campaigns | **not executed this session**; prior MAL-1/CLT-1/SML-1 exist and are cited above |
| Model-backed research | **blocked** — no API budget/credential was allocated; 0 model calls |
| External reproduction | **blocked** — 0 external reviewers; reproduction invitation exists |

**Bottom line.** The evidence does not support Level E. It supports a narrower, still-useful claim: *a
discovered feature→method map transfers to a held-out family and beats a frozen baseline*, but the **recursion
of the discovery process is not additive** at the tested budgets, and random or compute-matched search is the
stronger control. That is the honest state of the organism.
