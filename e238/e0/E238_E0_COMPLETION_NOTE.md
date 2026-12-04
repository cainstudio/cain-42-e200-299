# E238 e0 track — completion note

The e0 session (owner of this track) ended after all 468 preregistered model calls finished ($1.362 of its $3.30 cap; ledger `SPEND_LEDGER.json`), and before its $0 sealed evaluation step. On 2026-11-25 the c8 session ran the **unchanged, frozen** step `python3 scripts/evolution238/e0_run.py evaluate`, which checks the PART1 freeze, evaluates the saved proposals on the committed salts and reveals them. It then ran `e0_analyze.py`. No code was modified, and no further model calls were made.

Verdict **MODEL_KNOWLEDGE_NOT_SUPPORTED** (K1 True, K2 False, K3 False, K4 True, K5 False, K6 False, K7 False):
- Gate-validated Haiku knowledge vs frozen primitives: 263 vs 175 (90/2). vs random library: 80/27. **vs the organism's search-learned knowledge: 19/17, not significant**.
- The evidence gate cost capability: raw unvalidated proposals solved 291, validated 263 (K5 fails).
- Replication: K2 not significant (17/11), so K7 fails.
