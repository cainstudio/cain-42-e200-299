# E254 — Forensic inheritance report (Phase Zero)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Audited 2026-11-25 against E250 commit `88b93141d` (OpenCode session). No E250 artifact was modified; this report and the
reanalysis files are new files in `artifacts/e254/`. (The owner's prompt calls this evolution E251; see Namespace.)

## Reproduced
| Item | Result |
|---|---|
| E250 offline verifier, clean copy, `python3 -I` | **28/28** |
| E250 tamper fixtures (re-run `tamper_e250.py`; results file restored afterwards) | **7/7 rejected**, control passes |
| Replication kit `scripts/replication/run_all.py` | **25/25** bundles pass |
| Four sealed means recomputed from `dsl.py` + revealed salt | **exact match** (G0 0.6885, final 0.6922, compute48 0.6917, random 0.6682) |
| Checkpoint gen0–gen3: file hashes, `prev` links, and record hashes | **all valid** (the E250 verifier checks links and file hashes but not the record hash itself; E254 recomputed it) |
| E250 model prompt rebuilt from source | **SHA-256 reproduced** (`f69038b4…`, 9,419 chars) |

## Findings (what E250 actually did, versus how it was described)
1. **All three model calls received the identical prompt.** The three `prompt_sha256` values are equal. The traces are always the
   G0 (`max`) traces on the 12 dev worlds; no evaluation of earlier candidates was fed back. Responses 1 and 3 are byte-identical.
   The "three LLM research calls" were therefore one experiment repeated three times, not a feedback loop.
2. **The model chose among parameters, not programs.** The schema allowed `{kind ∈ 6 fixed kinds, param: number}`. Calling these
   "direct LLM proposals of executable DSL programs" overstates them: the model picked one of 6 operators and a number.
3. **Counterfactual content is partial.** Each step lists MI scores and conditional gains for all 10 edges (so unchosen alternatives'
   scores are present), but the only observed outcome reported is `bit_on_train_example`, the bit of the *first training example*,
   not the outcomes the policy acted on. No counterfactual accuracy for unchosen edges was supplied.
4. **The E250 winner was model-proposed.** `hybrid(param=2.0)` is not in the 40-program grid; it entered from the model's gen-1 tail.
5. **"48 candidates per generation" was 37, 44, 43** after deduplication. The 48-program compute-matched grid has only **7 distinct
   behaviours** on the dev worlds (most hybrid weights select the same edges).
6. **No resume path.** `run.py` has no recovery logic; a crash re-runs everything, including paid calls. "Checkpoint before every
   model call" is true for the record, but nothing reads the checkpoint back to avoid repeating work. Files were not fsynced, although
   the design text says "fsynced".
7. **The task is feature selection, not experimentation.** "Queries" choose which 3 of 10 edges to read for a lookup table; there are
   no costs, no noise model and no interventions. That is why E254 builds new environments rather than extending this one.
8. **Report typo:** `E250_FINAL_REPORT.md` says "not G0 (0.6885 vs 0.6922)"; the numbers are in the wrong order (final 0.6922, G0 0.6885).
   The verdict is unaffected.

## E245 causal failure (preserved as history)
E245 H05 `causal_world_model_complete` was NOT_SUPPORTED: active revision after a structural shift scored 2.3166 vs 3.6953 for a frozen
model (Δ −1.38). E254 includes a structural-shift condition and reports it separately; it does not reuse E245 code.

## Namespace
This session claimed E251 (`870150829`) for the owner's E251 specification. The OpenCode session then committed and sealed a
different E251 (`fa6cd8d66`, `98ba999d9`, OMEGA-000000201; cost-aware sequential DNF feature acquisition, 16 sealed worlds, final lost
to G0). E252 and E253 were already claimed by other sessions, so this study runs as **E254** (`EVOLUTION254_COORDINATION.md`,
`d341819ae`). OpenCode's E251 is not modified. Its committed tree contains early copies of four of this session's files
(`dsl.py`, `envs.py`, `infotheory.py`, `runner.py`), swept in by its commit; they are unused by its run and are left as committed.
