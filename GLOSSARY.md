# Ledger Lab

Money transfers recorded on an event-sourced, double-entry ledger, implemented by two backends whose results are compared by a bench.

## Language

### Ledger

**Ledger**:
The double-entry record of all money movement; every movement debits and credits accounts by equal amounts in the same currency.
_Avoid_: Book, journal

**Account**:
A balance-bearing bucket on the ledger, denominated in exactly one currency. The ledger is the bank's own books, so every account is classed as an asset, liability, income or expense of the bank.
_Avoid_: Wallet, multi-currency account

**Normal side**:
The side (debit or credit) on which an account's class increases; balances are reported on that side so they read as positive.
_Avoid_: Sign, polarity

**Customer**:
A person or business that owns one or more customer accounts.
_Avoid_: User, client, account holder

**Customer account**:
An account a customer owns. It is a liability of the bank (money the bank owes the customer), so it is credit-normal: a deposit *credits* it and a transfer *debits* it, the reverse of how a customer's own bank statement reads.
_Avoid_: Wallet, user account

**Internal account**:
An account the bank itself owns rather than a customer; there is a fixed set of them per currency.
_Avoid_: System account, house account, GL account

**Rail clearing account**:
An internal liability account per rail and currency, holding money taken from customers that the bank still owes the rail until settlement.
_Avoid_: In-flight account, pending account

**Rail settlement account**:
An internal asset account per rail and currency, representing the bank's own funds at that rail's settlement provider (the Fed for ACH, the card network for card).
_Avoid_: Nostro, cash account, operating account

**Fee revenue account**:
An internal income account per currency into which transfer fees are credited.
_Avoid_: Fee account, earnings account

**Minor unit**:
The smallest unit of a currency; every supported currency has exactly two decimal places, so one minor unit is one cent.
_Avoid_: Fractional amount, decimal amount

**Posting**:
One line of the ledger: a single account, a direction (debit or credit) and a positive amount.
_Avoid_: Line item, journal line, transaction

**Entry**:
An atomic, balanced set of two or more postings recording one money movement.
_Avoid_: Journal entry, transaction, batch

**Ledger balance**:
An account's balance computed from its postings alone.
_Avoid_: Book balance, current balance

**Hold**:
A reservation against a customer account's available balance for a transfer whose money has not yet moved; it is not a posting. It is released exactly once: at submission (inside the debit) or on cancellation. A rejection comes after submission, so it never releases a hold.
_Avoid_: Block, authorization, pending debit

**Available balance**:
A customer account's ledger balance minus its active holds; it is what the customer can still spend and never goes negative.
_Avoid_: Spendable balance, free balance

**Transfer**:
A customer's request to move money from their customer account to an external beneficiary over a rail, together with its fee.
_Avoid_: Payment, transaction, book transfer

**Beneficiary**:
The external party at another bank that receives a transfer; it has no account on the ledger.
_Avoid_: Payee, recipient, destination account

**Deposit**:
Money arriving into a customer account from outside, modelled as an inbound credit over a rail.
_Avoid_: Top-up, funding, load

**Rail**:
The payment network a transfer travels on: ACH (standard, next-day) or card (push-to-card). All rails here are fictional simulations.
_Avoid_: Channel, method, network

**Transfer status**:
Where a transfer is in its lifecycle: Pending, Submitted, Settled, Cancelled, Rejected or Returned.
_Avoid_: State (in prose), stage

**Pending**:
A transfer that has been accepted and holds its amount plus fee, but has not yet been handed to the rail.
_Avoid_: Requested, created, authorized

**Submission**:
The moment a pending transfer is handed to its rail; the customer account is debited and the hold released.
_Avoid_: Posting, execution, dispatch

**Settled**:
A submitted transfer the rail has paid out to the beneficiary.
_Avoid_: Completed, done, cleared

**Cancellation**:
The customer withdrawing a transfer while it is still pending; no money moves.
_Avoid_: Void, reversal

**Rejection**:
The rail refusing a submitted transfer before settling it; amount and fee go back to the customer.
_Avoid_: Decline, failure, bounce

**Return**:
An ACH transfer coming back after settlement because the beneficiary's bank could not apply it; amount and fee go back to the customer. Card transfers are never returned.
_Avoid_: Reversal, refund, chargeback

**Rail simulator**:
The fictional stand-in for the rails that submits, settles, rejects and returns transfers when its clock advances.
_Avoid_: Mock rail, rail stub, scheduler

**Business date**:
The New York calendar date a moment belongs to; ACH only moves on business dates, which exclude weekends and the fictional holiday calendar.
_Avoid_: Value date, posting date

**Fee schedule**:
A versioned, immutable set of fee rules, one per rail; a transfer's fee is computed once from the schedule in force when it is requested.
_Avoid_: Price list, tariff, pricing

**Fee quote**:
A preview of the fee a transfer would be charged, computed exactly as at request time but pinning nothing.
_Avoid_: Estimate, fee preview (in the contract)

**Idempotency key**:
A client-chosen key that makes repeating a command return the first outcome instead of acting twice.
_Avoid_: Request id, dedupe key

### Risk

**Inline risk check**:
The cheap rules evaluated synchronously when a transfer is requested; the only one is the daily limit.
_Avoid_: Risk engine (ambiguous)

**Daily limit**:
The most a customer account may send in transfer amounts (fees excluded) per calendar day in New York time, across all rails; cancelled and rejected transfers give their amount back.
_Avoid_: Velocity limit, spending cap

### Event sourcing

**Event**:
An immutable, versioned fact appended to a stream; the source of truth for everything else.
_Avoid_: Message, log entry, record

**Stream**:
The ordered events of one customer, customer account or transfer.
_Avoid_: Aggregate log, topic, channel

**Projection**:
A read model derived only from events, such as balances or the transfers list.
_Avoid_: View, read table, cache

**Projection rebuild**:
Recomputing projections from scratch by replaying the whole event log.
_Avoid_: Reindex, migration, backfill

**Replay engine**:
The component that performs a projection rebuild; the only part of the system with a Rust implementation.
_Avoid_: Rebuilder, Rust engine (ambiguous)

### Comparison

**Backend**:
One of the two interchangeable implementations of the same contract: ledger-py, or ledger-py-rust.
_Avoid_: Server, service, implementation

**Golden corpus**:
A seeded, generated set of scenarios whose expected outputs are committed and which both backends must reproduce exactly.
_Avoid_: Fixtures, test data, snapshot

**Bench dataset**:
A large generated event log (1M or 10M events) used only to time projection rebuilds.
_Avoid_: Golden corpus (different purpose), load data

**Demo seed**:
A small hand-written set of customers, accounts and transfers that shows every transfer status in the frontend.
_Avoid_: Fixtures, sample data, golden corpus

**Bench run**:
One recorded comparison of both backends across all scenarios, with its environment, raw runs and verdicts.
_Avoid_: Benchmark (as a noun for one run), test run

**Verdict**:
The outcome of comparing a metric between backends: no difference, faster, slower or inconclusive.
_Avoid_: Result, score, winner

**Golden test**:
A test asserting that both backends produce byte-identical outputs from the same seeded inputs.
_Avoid_: Snapshot test, parity test
