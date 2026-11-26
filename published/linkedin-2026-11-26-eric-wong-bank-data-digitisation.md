# Eric Wong - LinkedIn Post (2026-11-26) - v2 (published)

**Status**: Published on LinkedIn (2026-11-26)
**Author**: Eric Wong
**Topic**: Bank open-API data quality across HK / EU / US, and what it means for scoping agentic AI in finance
**Pillar**: 2 - Audit framework + AI agent (build in public). The authority is "I built it, then I extended it and hit a wall in one market."

**Version history**: v1 (evidence-led, opened with the personal build trigger)
-> v2 (Eric's frame added: companies talk about AI empowerment without thinking about digitisation;
the frame was sharpened so it does not read as the vendor cliche "you need digital transformation first",
and the closing question was re-aimed at the reader's own process)

---

## Post text (verbatim, ready to copy-paste)

Most conversations about agentic AI in finance are about what it will change. Very few start with the question that actually decides whether it works: how digitised are the inputs?

I hit this myself. My prototype is an agent that reads supplier invoices, checks the arithmetic, flags duplicates and queues them for approval. Extending it to receivables forced a question I had never asked: what does my bank tell me when money arrives?

So I read the specifications. Three markets, same task.

Hong Kong's Open API spec is the HKAB Phase III standard. Its transaction object has twelve fields, including amount, currency, balance, status and one free-text description. The spec's own example value for it is "Bill Payment."

Twelve fields. None of them is the name of the person who paid you. None of them is an invoice number. I searched the whole standard for "webhook": zero hits. The only notification endpoint is poll-based, and the standard says it is for consent revocation.

Europe is different. Under PSD2 the Berlin Group standard returns debtorName, debtorAccount and a structured remittance block with a scheme and a reference. SEPA gives that field 140 characters; Hong Kong's FPS reference about 35. The payer types the creditor reference into the payment form and the bank relays it, so matching there is deterministic.

The US sits in between. Plaid returns the name on the transaction and, for inter-bank transfers, the payer. But I found no US equivalent of the creditor reference, so US matching still depends on whether someone typed something useful.

Same agent. Same code. Same task. Close to deterministic in Europe, workable with effort in the US, largely unbuildable in Hong Kong. The model never changed. The digitisation of the environment did.

So "is our company ready for AI" is the wrong question. "Which process, and how digitised is its input data" is the right one. Digitisation is not a state you have or have not. It is a property of a process, and it is measurable.

Here is how to measure it. Pick one process. Pull one live feed. Take your last 100 transactions. Count how many carry the identifier you need, in a form a machine can act on. That ratio is your ceiling.

Which process in your finance team would you automate first, and have you checked what the data behind it actually contains?

#AI #Finance #CPA #FutureOfWork #AIinFinance #OpenBanking

---

## Hashtags
#AI #Finance #CPA #FutureOfWork #AIinFinance #OpenBanking

---

## Structure (for Eric's reference)

| Section | Purpose | Source |
|---------|---------|--------|
| Hook | The frame: the question that decides feasibility is digitisation, and almost nobody asks it | Eric's own framing (2026-11-26) |
| Personal trigger | The prototype, then extending it to receivables forced the question | Eric's own build |
| Signpost | Three markets, same task | - |
| Evidence 1 | HK: 12 fields, no counterparty, no invoice reference, no webhook | HKAB Phase III Banking Open API Standards |
| Evidence 2 | Europe: structured remittance with scheme + reference, 140 characters | Berlin Group AIS TransactionDetails; EPC125-05 SCT Rulebook v1.1 |
| Evidence 3 | US: counterparty name available, but no standard creditor reference | Plaid payment_meta model; no US equivalent found |
| Verdict | Same agent, same code, same task - three different outcomes | Eric's conclusion |
| Reframe | "Is our company ready for AI" is the wrong question; digitisation is a measurable property of a process | Eric's frame, sharpened |
| Action | Pull one live feed, count 100 transactions, count usable identifiers | The reader's next move |
| Closing | Engagement question, aimed at the reader's own process | Baseline style |

---

## Word count
400 words, 2394 characters (LinkedIn post ceiling 3,000; Eric's working cap 2,400)

## Style match to baseline
- Zero emoji, zero tick marks, zero decorative symbols
- 6 hashtags, closing engagement question
- One idea per post: digitisation level decides automation feasibility
- Every number carries a primary source, listed below
- No venture name, no employer, no personal data

## Source notes

- **12 fields / example value "Bill Payment" / no webhook** - HKAB Phase III Banking Open API Standards (14 Dec 2021), 163KB PDF.
  `AccountTransactionData` fields: accountId, accountNumber, transactionCode, transactionId, transactionDescription, datetime,
  creditDebitIndicator, status, amount, currency, currencyExchange, balance. No counterparty field, no reference field.
  "webhook" 0 hits, "push notification" 0 hits; section 9.4.1.2 states the poll-based `POST /events` exists for consent revocation.
  https://www.hkab.org.hk/files/record/fintech/2/Phase_III_Banking_Open_API_Standards-1675854120.pdf
- **debtorName / debtorAccount / remittanceInformationStructured** - Berlin Group AIS TransactionDetails (XS2A), fields confirmed
  against a bank developer portal rendering the spec. Also creditorName, creditorAccount, creditorId,
  remittanceInformationUnstructured, endToEndId, entryReference, bankTransactionCode.
  https://banking.sperrer.de/xs2a/documentation/json_TransactionDetails.html
- **140 characters** - EPC SEPA Credit Transfer Scheme Rulebook EPC125-05 / 2025 v1.1: the remittance data field may carry structured
  remittance data of up to a maximum of 140 characters.
  https://www.europeanpaymentscouncil.eu/sites/default/files/kb/file/2025-09/EPC125-05%202025%20SCT%20Rulebook%20version%201.1.pdf
- **Structured Creditor Reference scheme exists in SCT and SDD** - EPC Guidance EPC142-08.
  https://www.europeanpaymentscouncil.eu/sites/default/files/KB/files/EPC142-08-EPC-Guidance-on-Creditor-Reference-ISO-Std.pdf
- **Plaid counterparty name and payer** - Plaid `PaymentMeta` carries `payer`, `payee`, `reference_number`, documented as
  "Transaction information specific to inter-bank transfers"; `merchant_name` carries the merchant name.
  https://docs.rs/plaid/latest/plaid/model/struct.PaymentMeta.html and https://plaid.com/docs/api/products/transactions/
- **No US equivalent of the creditor reference** - stated as "I found no US equivalent", not asserted as a proven negative.
- **About 35 characters for the HK FPS reference** - HK practitioner sources (Lin Fung Accounting, May 2026) and the HKMA
  Common QR Code Specification allow only a short reference field. This figure was NOT read from a primary standard.
