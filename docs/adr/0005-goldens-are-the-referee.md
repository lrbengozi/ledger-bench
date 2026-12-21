---
status: accepted
---

# Goldens are the referee; each backend pins a ledger-bench ref

The two backends live in separate repos (ADR 0004) and must agree byte for byte. CI never runs one backend against the other's live code. Each backend repo pins a ledger-bench commit in `ledger-bench.ref` (contracts + goldens), and its merge-blocking check proves that *its own* engine reproduces the goldens at that pin. Goldens are regenerated only by ledger-py, the reference implementation, in a ledger-bench PR. A change to a reducer or event therefore lands as ledger-bench → ledger-py → ledger-py-rust, each step gated, and a backend that hasn't caught up simply stays on the old pin.

## Considered Options

- **Cross-repo live parity (build both at their latest main and compare):** catches drift sooner, but any change to one engine turns the other repo's CI red until both land, and merges deadlock.
- **Goldens vendored into each backend repo:** no pin to manage, but two copies of the referee can drift apart, which defeats it.
