# E254 — Cost baseline

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

- **E250 spend:** 3 settled calls, **$0.039954**. `cost_basis` in the ledger: "estimate from returned token counts x published list
  prices; not provider billing". No provider invoice or usage export exists in the repository, so this is an **estimate**.
- **E250 cap:** $5.60 (application-level, in `trace.py`); 0.7% used.
- **E254 cap:** no E254 budget was configured (only `ANTHROPIC_API_KEY` exists in `.env`; no budget variable). Paid execution was
  stopped and the owner was asked. **Owner answer 2026-11-25: $5.00 hard cap**, per-call worst case ≤ $0.25, ≤ 40 calls,
  ≤ 3,000 output tokens, ≤ 1 retry, stop-loss after 3 consecutive empty calls.
- **Provider-side limits:** not verifiable from this host (no admin/usage API key). The cap is enforced by the application (E154
  metered client reserve/settle + E254 gate + MCPGate permit units = cents, unit cap 500).
- **Prices used:** claude-sonnet-5-5 $2 / $10 per MTok input / output (E154 client table, published list prices 2026-11).
