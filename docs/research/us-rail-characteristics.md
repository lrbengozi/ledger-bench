# US rail characteristics for plausible fictional fees

Research for issue #6 (child of map #1). Researched 2026-12-20.

**Question.** For ACH, same-day ACH, domestic wire, international wire, push-to-card, and instant (RTP / FedNow), what are the typical cutoffs, settlement windows, return/reversal windows and reason codes, transaction limits, and fee shapes? The goal is a plausible *fictional* fee schedule and lifecycle rules for a portfolio ledger. Amounts are integer cents and nothing real is charged.

**How to read this.** Sections 1-6 state facts and cite sources, preferring primary ones (Federal Reserve Financial Services, Nacha, The Clearing House, CFPB / eCFR, Swift, Visa, Mastercard). A claim marked **[secondary]** comes from a processor's or vendor's docs because no primary text was reachable. A claim marked **[unverified]** has no source I could reach. Section 7 is the **fictional** schedule. Nothing in it is a real price.

**Key distinction.** Network/operator fees, the interbank fees banks pay the Fed or TCH, are fractions of a cent to about $1. What customers pay is set by each bank and is much higher ($0 to $50 or more per transfer). A believable fictional schedule should copy the customer-side *shapes* and treat the network fee as a cost line.

---

## 1. ACH (standard, next-day) and Same Day ACH

### Windows and settlement (FedACH Processing Schedule)

Source: [FedACH Processing Schedule](https://www.frbservices.org/resources/resource-centers/same-day-ach/fedach-processing-schedule.html).

| Same Day eligible forward items: transmission deadline (ET) | Settlement (ET) |
|---|---|
| 10:30 a.m. | 1:00 p.m., current day |
| 2:45 p.m. | 5:00 p.m., current day |
| 4:45 p.m. | 6:00 p.m., current day |

- Future-dated (next-day) forward items have transmission deadlines at 10:30 a.m., 2:45 p.m., 4:45 p.m., 8:00 p.m., 10:45 p.m. and 2:15 a.m. ET. They all settle at **8:30 a.m. ET on a future business day**. The 8:00 p.m. window runs only Sunday through Thursday.
- "Settlement for ACH items not eligible for same day will occur at 8:30 a.m. ET on the later of (i) the next banking day or (ii) the settlement date…" (same page, footnote).
- Return items use the same three same-day windows, so a return can also settle the same day.
- ACH runs on banking days only. There is no weekend or holiday settlement.

### Limits

- Same Day ACH limit: **$1,000,000 per payment**, effective March 18, 2022. An entry over the limit is not rejected. It settles next-day in the next available window. Splitting a payment to dodge the limit is prohibited. ([Nacha $1M guidance](https://www.nacha.org/sites/default/files/2022-03/Same_Day_ACH_Guidance_%241M.pdf), [Nacha news](https://www.nacha.org/news/same-day-ach-expansion-1-million-begins-today))
- An adopted rule raises the limit to **$10,000,000 per payment, effective September 17, 2027**. IAT entries remain ineligible for Same Day ACH. ([Nacha rule](https://www.nacha.org/rules/increasing-same-day-ach-dollar-limit-10-million-0))
- Standard next-day ACH has no network per-entry cap. Limits come from the originating bank's (ODFI's) exposure limits for each originator. **[unverified: no primary text fetched]**

### Returns and reversals (Nacha Operating Rules)

- **Most return reasons (R01 insufficient funds, R02 account closed, R03 no account / unable to locate, R04 invalid account number, and others):** the return must be "made available to the ODFI no later than the opening of business on the second banking day following the settlement date." That gives about **2 banking days**. ([Nacha: Differentiating Unauthorized Return Reasons](https://www.nacha.org/rules/differentiating-unauthorized-return-reasons))
- **Unauthorized debits to consumer accounts (R05, R07, R10, R11):** the window is **60 calendar days** ("opening of business on the banking day following the 60th calendar day following the settlement date"), and the claim needs a Written Statement of Unauthorized Debit. R11 moved from a 2-day to a 60-day timeframe. (same page)
- **Unauthorized debits to non-consumer (corporate) accounts (R29):** 2 banking days. ([Nacha: Micro-Entries](https://www.nacha.org/micro-entries))
- **Reversals by the originator:** allowed for a duplicate entry, the wrong receiver, the wrong amount, a debit dated earlier than intended, or a credit dated later than intended. The reversal must reach the RDFI "within 5 banking days following the Settlement Date of the Erroneous Entry." A receiver returns an improper reversal with R11 (consumer, 60 days) or R17 (non-consumer, 2 banking days). ([Nacha: Reversals and Enforcement](https://www.nacha.org/rules/reversals-and-enforcement))
- The full R-code list is in Appendix Four of the Nacha Operating Rules, which is paid and was not read here. The code meanings above (R01 to R04) agree across processor docs **[secondary]**: [Column](https://column.com/docs/ach/returns), [Modern Treasury R10](https://www.moderntreasury.com/ach-return-codes/r10).

### Fee shapes

- **Operator fees (FedACH 2026):** the per-item origination fee is tiered by volume, plus a same-day surcharge "incremental to the standard origination item fee." On top of that, Nacha sets interbank fees that pass through FedACH:
  - **Same Day Entry Fee: $0.052 per item**, paid by the ODFI and credited to the RDFI.
  - **Unauthorized Entry Fee: $4.50 per item**, charged on unauthorized returns.

  ([FedACH Services 2026 Fee Schedule](https://frbservices.org/resources/fees/ach-2026))
- **Customer-facing shape:** a flat fee per entry, about $0 to $1 for standard ACH, plus a flat premium for same-day. Some platforms charge bps with a cap instead (for example 0.8% capped at $5). Returns usually carry a flat return fee of about $2 to $5, plus a larger fee for unauthorized returns. **[unverified: no first-party rate card fetched; indicative only]**

---

## 2. Domestic wire (Fedwire Funds Service)

### Hours and cutoffs

Sources: [Fedwire Funds Service operating hours](https://www.frbservices.org/resources/financial-services/wires/operating-hours.html), [Federal Reserve: Fedwire Funds Services](https://www.federalreserve.gov/paymentsystems/fedfunds_about.htm).

- The funds-transfer business day opens at **9:00 p.m. ET on the preceding calendar day** and closes at **7:00 p.m. ET**, Monday to Friday. Weekends and Fed holidays are closed.
- The cutoff for **customer transfers** (pacs.008 CTRC, drawdowns, and returns of customer transfers) is **6:45 p.m. ET**. Bank transfers (pacs.009) cut off at 7:00 p.m. ET. Tax payments cut off at 5:00 p.m. ET.
- Banks set earlier customer cutoffs of their own, commonly mid-afternoon ET. **[unverified]**
- An expansion to 22x6 operation has been proposed. It is not in effect as of this writing.

### Settlement and finality

- Fedwire is a real-time gross settlement (RTGS) system. Transfers are "immediate, final, and irrevocable once processed." ([Federal Reserve](https://www.federalreserve.gov/paymentsystems/fedfunds_about.htm))
- **There is no return window or reason-code regime.** A sender who wants money back sends a *return request* (a non-value message). The receiving bank may return the funds as a new transfer (pacs.004), but nothing obliges it to. The legal basis is UCC Article 4A and Regulation J. ([operating hours page, message list](https://www.frbservices.org/resources/financial-services/wires/operating-hours.html))

### Limits

- Fedwire does not publish a practical per-transfer cap. The Federal Reserve page lists none. Limits come from each bank's risk controls. **[the message field maximum is unverified]**

### Fee shapes

- **Operator fee (Fedwire 2026):** tiered by monthly volume. The pre-incentive price is $0.97 per transfer for the first 14,000 transfers, $0.30 for transfers 14,001 to 90,000, and $0.195 above 90,000, with incentive discounts available. ([Fedwire Funds Service 2026 Fee Schedules](https://www.frbservices.org/resources/service-fees/wires-2026))
- **Customer-facing shape:** a **flat fee per outgoing wire**. Retail banks commonly charge about $15 to $35 per outgoing domestic wire and $0 to $15 per incoming wire. Business treasury pricing is lower. Fees are never bps-based. **[unverified: no first-party bank fee schedule fetched; indicative only]**

---

## 3. International wire (Swift correspondent banking)

### Timing

- Cutoffs depend on the bank and the currency, set by the bank's correspondent and the destination market's hours. USD-funded outgoing wires usually follow the bank's domestic wire cutoff. **[unverified]**
- **Swift gpi speed:** about 50% of payments are credited within 30 minutes and "almost 100%" within 24 hours, per Swift's 2018 figures. Swift's current product page says "nearly 60%" within 30 minutes. ([Swift press release](https://www.swift.com/news-events/press-releases/swift-gpi-reduces-cross-border-payment-times-minutes-even-seconds), [Swift gpi](https://swift.com/products/swift-gpi)) A planning assumption of T+0 to T+2 business days is reasonable.

### Consumer protections for remittances (Regulation E, Subpart B)

These rules apply when a consumer sends money abroad through a remittance transfer provider.

- **Cancellation:** the sender may cancel within **30 minutes** after paying, and the provider must refund all funds, including fees, within **3 business days**. ([12 CFR 1005.34](https://www.consumerfinance.gov/rules-policy/regulations/1005/34/))
- **Error notice:** the sender has **180 days** after the disclosed date of availability to report an error. ([12 CFR 1005.33(b)(1)(i)](https://www.law.cornell.edu/cfr/text/12/1005.33))
- Required disclosures include the exchange rate, fees, and the amount received. In fee terms, this means the **FX rate, the transfer fee, and third-party (correspondent) fees** each have to be shown separately.

### Return/reversal

- Swift has no return reason-code clock like Nacha's. A sender recalls a payment with a cancellation request (gpi Stop and Recall / camt.056), which the receiving bank need not honour. Rejected or returned payments come back minus correspondent fees, sometimes at a different FX rate. **[secondary/unverified]**

### Fee shapes

- Fees have **three components**:
  1. A flat sender fee, commonly about $35 to $50 at retail banks **[unverified]**.
  2. An **FX markup** over the mid-market rate, in bps. This is typically the largest cost **[unverified; card-network cross-border assessments of 0.6% to 1.4% are a comparable order of magnitude, [secondary](https://www.airwallex.com/en-sg/blog/cross-border-fees)]**.
  3. Correspondent or intermediary deductions of about $10 to $30, charged under the OUR, SHA or BEN charge codes **[unverified]**.

---

## 4. Push-to-card (Visa Direct / Mastercard Send)

### Timing

- **Visa Direct:** Visa "requires U.S. issuers to make funds available to its cardholders within a maximum of 30 minutes of approving the transaction" for Fast Funds–enabled cards. ([Visa Direct funds disbursement sell sheet](https://usa.visa.com/dam/VCOM/global/partner-with-us/documents/visa-direct-funds-disbursement-sell-sheets.pdf)) Visa has also announced a move to availability within one minute or less. ([Visa press release](https://corporate.visa.com/en/sites/visa-perspectives/press-releases/visa-direct-funds-available-us-cardholders.html))
- **Mastercard Send:** "near real-time", with funds available in seconds and up to 30 minutes. ([Mastercard Send developer docs](https://developer.mastercard.com/mastercard-send/documentation/send-at-a-glance/); timing wording via [Checkout.com, secondary](https://www.checkout.com/blog/what-is-mastercard-send))
- Cards that are not Fast Funds–enabled fall back to standard card settlement, typically 1 to 2 business days. ([Moov push-to-card docs, secondary](https://docs.moov.io/guides/money-movement/send-payments/push-to-card))
- The rail runs 24/7 and settles on card-network clearing cycles between banks.

### Limits

- Visa Direct funds disbursement cap: **$50,000 per transaction**, per a Visa marketing PDF. ([Visa Direct online lending](https://usa.visa.com/dam/VCOM/regional/na/us/run-your-business/documents/vd-online-lending.pdf)) Processors report $50,000 per transaction for money transfer and up to $125,000 for funds disbursement, plus per-card velocity caps over time. **[secondary: [J.P. Morgan](https://developer.payments.jpmorgan.com/docs/treasury/global-payments/capabilities/global-payments/push-to-card), [Moov](https://docs.moov.io/guides/money-movement/send-payments/push-to-card)]**
- Consumer-platform example: Stripe Instant Payouts allow **$0.50 minimum and $9,999 maximum per payout** in the US, at most 10 per day, typically settled within 30 minutes. ([Stripe docs](https://docs.stripe.com/payouts/instant-payouts))

### Return/reversal

- An OCT (original credit transaction) is a push credit, and the sender generally cannot reverse it once approved. Mastercard documents a **funding reversal that must be submitted within 30 minutes** of the funding request. **[secondary: Mastercard developer page as quoted by search; not fetched directly]** Disputes follow card-network rules, not a Nacha-style return-code clock.

### Fee shapes

- Visa does not publish Visa Direct pricing ("contact your Visa representative").
- Customer-facing pricing is commonly **a percentage with a minimum**, for example around 1% to 1.75% with a $0.25 to $0.50 minimum, and sometimes a cap. Cross-border pushes add an FX markup and a cross-border fee in bps. **[unverified: Stripe's percentage fee is not on the fetched page]**

---

## 5. Instant: RTP (The Clearing House)

- **Hours:** "The RTP network operates 24/7." It runs 365 days a year, including weekends and holidays. ([TCH RTP FAQ](https://www.theclearinghouse.org/payment-systems/rtp/institution))
- **Limit:** "the credit transfer limit on the RTP network is currently **$10 million**." (same page; also [TCH RTP](https://www.theclearinghouse.org/payment-systems/rtp))
- **Settlement:** "Settlement is final and irrevocable." The network is credit-push only. (same page)
- **Return:** there is no return right. A sending bank can send a **Request for Return of Funds** (camt.056). The receiving bank has no obligation to return the funds. The 2022 operating rules give it **10 banking days** to respond (the 2017 rules said 2), with longer allowed for fraud or warranty claims. If it agrees, it returns the money as a new credit. ([RTP Operating Rules 2022](https://www.theclearinghouse.org/-/media/new/tch/documents/payment-systems/rtp_operating_rules_effective_06-10-2022.pdf), [Intro to the RTP System](https://www.theclearinghouse.org/-/media/new/tch/documents/payment-systems/introduction_to_the_rtp_system_october_2020.pdf))
- **Network pricing:** "a single price for all participants regardless of size" ([TCH FAQ](https://www.theclearinghouse.org/payment-systems/rtp/institution)). The fee is reported as $0.045 per credit transfer and $0.01 per Request for Payment **[secondary: the TCH fee PDF was not opened; [Vixio](https://www.vixio.com/insights/pc-high-price-pay-fednow-prices-unveiled)]**.

## 6. Instant: FedNow (Federal Reserve)

- **Hours:** continuous, every calendar day. Each "FedNow Service Funds Transfer Business Day" rolls over at about **7:01 p.m. ET** "with no disruption in message or transaction processing". Some support activities are available only on standard business days. ([FedNow operating hours](https://www.frbservices.org/resources/financial-services/fednow/operating-hours.html))
- **Limit:** the network limit for customer credit transfers and returns is **$10 million**, effective November 12, 2025. It was $500k at launch and $1M in mid-2025. Participants can set lower limits. The historical default participant limit is **$100,000**; I could not confirm the default after November 2025. ([FRB communication](https://www.frbservices.org/news/communications/111225-fednow-transaction-limit-increase), [FRB press release](https://frbservices.org/news/press-releases/090525-fednow-transaction-limit-increase))
- **Settlement:** real-time gross settlement in master accounts. Payments are final and irrevocable. A return travels as a separate pacs.004 message, at the receiving bank's discretion, after a return request. ([FedNow 2026 fee schedule](https://www.frbservices.org/resources/service-fees/fednow-2026) lists pacs.004 returns as their own item)
- **Network pricing (2026):** **$0.045 per pacs.008 credit transfer**, $0.045 per pacs.004 return, **$0.01 per Request for Payment**, $1.00 per liquidity management transfer, and $0 for on-us transactions. The $25/month participation fee per RTN is discounted to $0 in 2026, and the first 2,500 credit transfers per month are discounted. ([FedNow 2026 Fee Schedule](https://www.frbservices.org/resources/service-fees/fednow-2026))
- **Customer-facing shape (both instant rails):** a flat fee, often $0 to $5, or a percentage with a cap for business payouts. **[unverified]**

---

## Summary table (facts)

| Rail | Submission | Settlement | Reversibility | Per-txn limit | Network fee shape |
|---|---|---|---|---|---|
| ACH next-day | Batches; last same-day-date deadline 2:15 a.m. ET | 8:30 a.m. ET next banking day | Returns: 2 banking days (most codes), 60 days (consumer unauthorized). Reversal within 5 banking days | No network cap (ODFI limits) | Tiered per item, a few cents or less |
| Same Day ACH | 10:30 a.m. / 2:45 p.m. / 4:45 p.m. ET | 1:00 / 5:00 / 6:00 p.m. ET | Same as ACH | $1M ($10M from 2027-09-17) | Per item + same-day surcharge + $0.052 Same Day Entry Fee |
| Fedwire | 9 p.m. (prior day) to 6:45 p.m. ET for customer transfers, business days | Immediate RTGS | Irrevocable; return request only | None published | Tiered $0.97 to $0.195 per transfer |
| Swift intl wire | Bank and currency specific | Minutes to about 24h (gpi) | Recall request only; Reg E 30-minute cancel / 180-day error notice for consumers | Bank-set | Flat fee + FX markup + correspondent fees |
| Push-to-card | 24/7 | Up to 30 minutes for Fast Funds | Generally irreversible; network disputes | About $50k (Visa disbursement) | Undisclosed; customer side is % with a minimum |
| RTP | 24/7/365 | Instant, final | Request for Return of Funds, not binding | $10M | Flat, uniform (about 4.5 cents) |
| FedNow | 24/7/365, rolls over at 7:01 p.m. ET | Instant, final | Return request; pacs.004 return | $10M network ($100k historical default) | $0.045 per credit transfer |

---

## 7. Suggested FICTIONAL fee schedule and lifecycle rules

> **FICTIONAL. Not real pricing.** These numbers are invented for the ledger-bench portfolio project. They follow the *shapes* above and copy no real provider's prices. All amounts are integer cents (USD). bps means basis points, where 1 bps = 0.01%.

### Fee rules (fictional)

| Rail code | Fee shape | Fixed | Variable | Min | Max | Notes |
|---|---|---|---|---|---|---|
| `ACH_STANDARD` | fixed | 25 | — | — | — | Flat per transfer |
| `ACH_SAME_DAY` | fixed | 150 | — | — | — | Flat premium; amount must be ≤ 100,000,000 (i.e. $1M) or fall back to standard |
| `WIRE_DOMESTIC` | fixed | 2,500 | — | — | — | Flat per outgoing wire; incoming wire free |
| `WIRE_INTERNATIONAL` | fixed + bps (FX markup) | 4,000 | 50 bps of the source amount as FX markup | — | — | A separate fictional correspondent fee of 1,500 may be deducted on SHA/BEN |
| `CARD_PUSH` | bps with min and max | — | 150 bps | 50 | 1,500 | Cap keeps large payouts sane |
| `INSTANT_RTP` / `INSTANT_FEDNOW` | bps with min and max | — | 25 bps | 50 | 500 | Mirrors "cheap but not free" |

Rounding rule, suggested and parity-critical: compute `amount_cents * bps / 10_000` in integer arithmetic and **round half up** (or half-even; pick one and record it in an ADR), *then* clamp to [min, max]. A test vector for each rail should cover a boundary on each side of the min and the max, plus a value that rounds at .5.

### Limits (fictional, derived from real caps)

| Rail | Min | Max per transfer |
|---|---|---|
| `ACH_STANDARD` | 1 | 2,500,000,000 ($25M, fictional ODFI limit) |
| `ACH_SAME_DAY` | 1 | 100,000,000 ($1M, real Nacha cap) |
| `WIRE_DOMESTIC` | 100 | none (or a fictional 10,000,000,000) |
| `WIRE_INTERNATIONAL` | 100 | 5,000,000,000 (fictional) |
| `CARD_PUSH` | 50 | 5,000,000 ($50k) |
| `INSTANT_RTP` / `INSTANT_FEDNOW` | 1 | 1,000,000,000 ($10M network cap). A fictional participant default of 10,000,000 ($100k) is also realistic |

### Lifecycle rules (fictional, simplified from the real rules)

- **ACH_STANDARD:** `PENDING → SUBMITTED` at the next batch cutoff. Then `→ SETTLED` at 08:30 ET on the next business day. Then the transfer is **returnable**: an R01, R02, R03 or R04 return is accepted up to 2 business days after settlement, and R10 (consumer unauthorized) up to 60 calendar days after. Allow `REVERSED` within 5 business days for duplicate, wrong-amount or wrong-account errors. Business days only.
- **ACH_SAME_DAY:** cutoffs at 10:30, 14:45 and 16:45 ET map to settlement at 13:00, 17:00 and 18:00 ET. A transfer submitted after 16:45 ET, or one over the cap, *downgrades* to standard (keep the same-day fee or refund it; decide in the spec). The return rules are the same as ACH.
- **WIRE_DOMESTIC:** cutoff at 18:45 ET on business days, or a stricter fictional bank cutoff of 17:00 ET. `SUBMITTED → SETTLED` happens immediately and is **final**. A transfer cannot be returned, only recalled through a `RETURN_REQUESTED` state that may end in a separate inbound credit.
- **WIRE_INTERNATIONAL:** the sender has a **30-minute cancellable window** (modelled on Reg E §1005.34). After it, `→ SUBMITTED → SETTLED` happens at T+0 to T+2 business days. A rejection returns the principal minus the correspondent fee, and the FX rate is locked at submission.
- **CARD_PUSH:** 24/7. `→ SETTLED` happens within 30 minutes, or T+1 to T+2 if the card is not fast-funds. The transfer is final, with no returns, only a 30-minute funding-reversal window if you want to model one.
- **INSTANT_RTP / INSTANT_FEDNOW:** 24/7/365. `→ SETTLED` happens in seconds and is final. A return happens only through `RETURN_REQUESTED`, and the receiver may decline. Model the receiver's response deadline as 10 business days (from RTP 2022 rules).
- **All rails:** the fee is computed and posted at submission as a separate ledger entry, in a double-entry posting to a fee income account. Whether a return refunds the fee is a per-rail flag. Fictional default: ACH refunds the fee on R01 to R04 and does not refund it on unauthorized returns; wires and instant rails never refund it.

---

## Facts I could not verify from primary sources

- The Nacha Appendix Four return-code text. It is paid, so the code meanings are corroborated by processor docs only.
- The current TCH RTP fee schedule PDF. The $0.045 and $0.01 figures come from secondary sources.
- The current FedNow default participant limit after November 2025. $100k is the last figure confirmed.
- Mastercard Send per-transaction limits and the exact funding-reversal wording. There is no official Visa Direct or Mastercard Send price list.
- All customer-facing retail price ranges: wire fees, ACH fees, push-to-card %, instant fees, FX markups and correspondent fees.
- The Fedwire maximum transfer amount.
- The current RTP response deadline for a Request for Return of Funds. The 2022 rules say 10 banking days, and later rule versions were not checked.
