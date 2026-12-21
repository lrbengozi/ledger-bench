---
status: accepted
---

# ledger-py-rust holds only the replay engine

ledger-py-rust must run *the same* request path as ledger-py, so that the comparison isolates the replay engine. It therefore contains no app code. It is a PyO3/maturin wheel that registers a replay engine under ledger-py's `ledger_py.replay_engines` entry-point group, plus a Dockerfile that installs ledger-py **at an exact git tag** alongside that wheel and sets `LEDGER_REPLAY_ENGINE=rust`. The request path is identical by construction, not by discipline.

## Considered Options

- **A vendored copy of ledger-py:** the handlers drift silently, contradicting the "same app" given.
- **A monorepo with a backend switch:** the simplest option, but it dissolves the separate ledger-py-rust repo and spec that the effort's destination names.
