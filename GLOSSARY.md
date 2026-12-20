# Ledger Lab

Money transfers recorded on an event-sourced, double-entry ledger, implemented by two backends whose results are compared by a bench.

## Language

### Ledger

**Ledger**:
The double-entry record of all money movement; every movement debits and credits accounts by equal amounts in the same currency.
_Avoid_: Book, journal

**Account**:
A balance-bearing bucket on the ledger, denominated in exactly one currency.
_Avoid_: Wallet, multi-currency account

**Transfer**:
A customer's request to move money from one account to another over a rail, together with its fee.
_Avoid_: Payment, transaction

**Rail**:
The payment network a transfer travels on: ACH, same-day ACH, domestic wire, international wire, card, or instant/RTP. All rails here are fictional simulations.
_Avoid_: Channel, method, network

### Risk

**Inline risk check**:
The cheap rules evaluated synchronously when a transfer is requested.
_Avoid_: Risk engine (ambiguous)

**Risk rescreen**:
The batch evaluation of the heavier risk rules over transfer history.
_Avoid_: Risk engine (ambiguous), batch scoring

### Comparison

**Backend**:
One of the two interchangeable implementations of the same contract: ledger-py, or ledger-py-rust.
_Avoid_: Server, service, implementation

**Golden test**:
A test asserting that both backends produce byte-identical outputs from the same seeded inputs.
_Avoid_: Snapshot test, parity test
