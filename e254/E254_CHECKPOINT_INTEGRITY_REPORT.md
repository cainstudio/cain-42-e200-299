# E254 — E250 checkpoint integrity report

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

| gen | candidates | record hash recomputed | parent link | best (dev) |
|---|---|---|---|---|
| 0 | 1 (G0) | ✓ | ✓ (genesis) | max, 0.6576 |
| 1 | 37 | ✓ | ✓ | hybrid 2.0, 0.6750 |
| 2 | 44 | ✓ | ✓ | hybrid 2.0, 0.6750 |
| 3 | 43 | ✓ | ✓ | hybrid 2.0, 0.6750 |

The chain is intact. What it does **not** contain: the model's response text (only its SHA-256 in `E250_MODEL_RAW.jsonl`), the
prompt (reconstructible from source; reproduced exactly), per-call cost, or any execution state that would let a crashed run resume.
Checkpoint gen *g* is written after generation *g*'s model call and evaluation, so each call is preceded by the previous generation's
checkpoint; the call's own result is not durably recorded before its candidates are evaluated.

E254 adds: a pre-call checkpoint (state, remaining budget, call id, prompt hash), a durable call journal (intent before, full response
after, fsync + atomic rename), a post-call checkpoint, idempotent replay, and six crash-injection tests (H08).
