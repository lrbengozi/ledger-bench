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
An internal asset account per rail and currency, representing the bank's own funds at that rail's settlement provider (the Fed, a network or a correspondent bank).
_Avoid_: Nostro (for domestic rails), cash account, operating account

**Fee revenue account**:
An internal income account per currency into which transfer fees are credited.
_Avoid_: Fee account, earnings account

**Correspondent fee expense account**:
An internal expense account per currency for fees that correspondent banks deduct on international wires.
_Avoid_: Bank charges, lifting fees

**FX position account**:
An internal account per currency that absorbs the conversion legs of a cross-currency transfer.
_Avoid_: FX account, conversion account

**Suspense account**:
An internal account per currency holding money that reconciliation cannot yet match to its rightful account.
_Avoid_: Unallocated, holding account, miscellaneous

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
A reservation against a customer account's available balance for a transfer whose money has not yet moved; it is not a posting.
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
