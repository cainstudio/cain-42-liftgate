# LiftGate — CAIN-42

**A/B testing for AI features that refuses to call a winner the data cannot support.**

**CAIN-42 is an AGI–RSI superorganism on a Byzantine trust fabric. It doesn't read prompts; it gates actions.**
LiftGate is one of the gates. Main repo: [CAIN-42-Superorganism](https://github.com/cainstudio/CAIN-42-Superorganism) · **AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

Two-proportion z-test (pooled variance for the statistic, unpooled for the CI), a ship / keep / inconclusive verdict that refuses underpowered tests, and a required-sample-size calculator.

It runs in production on the **San Jose node** of the CAIN-42 cluster. List price: $349 one-time self-hosted licence.

## Measured on 2026-12-04 — check it yourself in 10 seconds

We started a disposable copy of the **production image** (fresh database, no customer data) and sent it inputs whose right answers we computed independently. Every response is recorded verbatim in `EVAL_RECORD.json`.

| Test | Result |
|---|---|
| Experiments (40 to 20,000 users per arm) | **44** |
| z, p, 95% CI and verdict matching our recomputation | **44/44** |
| Largest p-value error | **5.0e-07** |
| Verdicts | 17 ship · 7 keep control · 16 not significant · **4 refused as underpowered** |
| Sample sizes within 1% of the textbook formula | **5/5** (product is 2–5 users per group lower: it uses a 6-digit z table) |

```bash
git clone --depth 1 https://github.com/cainstudio/cain-42-liftgate && cd cain-42-liftgate
python3 verify_sjc_products.py EVAL_RECORD.json     # standard library only
```

`verify_sjc_products.py` trusts no number the product reported. It recomputes every expected answer from the recorded inputs with its own code — hashes, fairness ratios, vote tallies, z-tests, cycle detection, trust updates — and ends with `RECORDED SCORECARD MATCHES RECOMPUTATION: True`. The same record covers all eight San Jose products: LeakGuard, CiteGate, DriftGuard, FairGate, QuorumSeal, LiftGate, FlowGate, TrustLedger.

`probe_sjc_products.py` is the exact test client we ran (seed `20261204`). It needs a licensed instance to re-run live.

## Honest status
- Black-box test of one disposable copy on one host, by the CAIN-42 team. Not an independent audit.
- The product's source code is not published (FIRME AI CORPORATION IP). You verify its **behaviour**, not its code.
- The verifier proves the recorded responses agree with independent arithmetic. It cannot prove the record was not edited before publication; the record's SHA-256 is in `SHA256SUMS`, and the full run can be repeated against any licensed instance.
- No paying-customer, certification or third-party claim is made here.
