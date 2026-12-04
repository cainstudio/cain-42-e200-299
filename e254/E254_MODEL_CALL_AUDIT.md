# E254 — E250 model-call audit

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

| call | request id | input / output tokens | estimated USD | prompt SHA-256 | response SHA-256 |
|---|---|---|---|---|---|
| 1 | msg_011ChPWGfSET7mpHUZVBJ1Wv | 5,959 / 142 | 0.013338 | f69038b4… | a847246b… |
| 2 | msg_011ChPWJ35WjqZoaj6obKgjr | 5,959 / 136 | 0.013278 | f69038b4… | 040f3911… |
| 3 | msg_011ChPWKfPbViFFbYpaDkJ4C | 5,959 / 142 | 0.013338 | f69038b4… | a847246b… |

- Same prompt three times; calls 1 and 3 returned the same text. The response text was not stored, so the proposals can only be
  read from the checkpoint candidate lists (gen-1 tail: hybrid 0.45/0.55/0.65/0.75/2.0, diverse 0.01/0.02/0.03).
- Traces contained MI scores and conditional gains for every edge (unchosen alternatives included), chosen edges, the bit of the
  first training example, and final accuracy. They did not contain the observations the policy used, or outcomes for unchosen choices.
- The model never saw an evaluation of its own proposals.
