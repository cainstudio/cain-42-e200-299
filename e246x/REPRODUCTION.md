# Reproduction protocol — E246-X and ASCENT-1

Both bundles are self-contained: a report, the shipped rows, the preregistration, the revealed salts and a
standalone verifier that imports no CAIN code.

## 1. Verify the sealed record (no dependencies beyond Python + `cryptography`)

```bash
python3 -I verify_e246x_offline.py .      # E246-X   -> expect 18/18, exit 0
python3 -I verify_ascent_offline.py .     # ASCENT-1 -> expect 16/16, exit 0
```

These check: the Ed25519 manifest signature, every file hash and the Merkle root, the preregistration hash, the
salt commitment, every arm's held-out score recomputed from the shipped per-instance tables and per-lineage
maps, every paired contrast and outcome class, the inner/process curve, the hypotheses and the verdict, the
single-use governance chain, and the no-authority declaration.

## 2. Tamper checks (expected to fail verification)

Edit any of: the report `verdict`, a contrast mean, a per-lineage score, the revealed salt, or a memory-chain
entry. The verifier must exit non-zero. The sealed tamper suite reported 5/5 rejected for each study.

## 3. Recompute a headline number

E246-X held-out score for arm *a*, lineage *l*:

```
score = mean over the 240 held instances of  methods[ map_a_l(features) ]
```

where `map_a_l` is `rows.arms[salt][a].maps[l]` and `methods` is the per-instance table in
`rows.tables[salt].held`. The report's `results[salt][a].held_per_lineage[l]` must match within 1e-5.

## 4. Full re-execution (needs the engine)

The engine source is withheld from the public bundle under the CAIN-42 IP rule. The report binds the engine
SHA-256 in `*_ENGINE_FREEZE.json`. With the private engine:

```bash
python3 -m cain.e246x.run --sealed
python3 -m cain.e246x.ascent --sealed
```

The revealed salts reproduce the tables deterministically; the sealed numbers must match.

## 5. What is NOT reproduced

- The engine is not re-executed by the public verifier (record-level verification).
- No independent researcher or organization has reproduced these results (0 attestations).
- No model was called; there are no API logs to compare.

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL.**
