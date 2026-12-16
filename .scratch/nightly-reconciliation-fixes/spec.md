Status: ready-for-agent

# Spec: Fix the nightly payment reconciliation

## Problem Statement

Every night, Finance compares our Payments against the processor's settlement file and computes each merchant's Merchant fee. Finance reported two problems.

1. **Unsettled Payments are missed.** If the settlement file has a Settlement line with a Payment's id but a different amount (a Mismatch), the reconciliation treats the Payment as Settled. Finance never learns that the processor paid out the wrong amount. On a real night's file (50,000 Payments and 50,000 Settlement lines) the reconciliation is also far too slow to run.
2. **Merchant fees are a cent short.** Some fees come out one cent below the amount the merchant contract gives. This happens when the exact fee ends in half a cent, or when the Rate has decimals such as "2.9".

## Solution

- **Settled Payments.** A Payment counts as Settled only when the settlement file has a Settlement line with the same payment id **and** the same amount. Every other Payment is reported as Unsettled, in the order the Payments were given. A full night's file reconciles in well under a second.
- **Merchant fees.** The Merchant fee is calculated exactly from the Rate text in the contract: amount × Rate / 100, rounded to whole cents, with half a cent rounding up. It never comes out a cent short again.

## User Stories

1. As a finance analyst, I want a Payment whose Settlement line has a different amount to be reported as Unsettled, so that I can chase the processor for the difference.
2. As a finance analyst, I want a Payment with no Settlement line at all to be reported as Unsettled, so that missing settlements are caught.
3. As a finance analyst, I want a Payment that has one matching Settlement line to count as Settled even if the file also has a Mismatch line for the same id, so that I don't chase settlements that were paid correctly.
4. As a finance analyst, I want Settlement lines for unknown payment ids to be ignored, so that the report lists only our own Payments.
5. As a finance analyst, I want Unsettled Payments listed in the same order as our Payments, so that I can cross-check the report against our ledger.
6. As a finance analyst, I want a Payment that appears twice in our records and has no match to be listed twice, so that the report reflects every record we hold.
7. As a finance analyst, I want one matching Settlement line to settle every one of our records with that same id and amount, so that duplicated records with the same id and amount don't show up as false alarms.
8. As an operations engineer, I want the reconciliation of 50,000 Payments against 50,000 Settlement lines to finish in seconds, so that the nightly job ends long before the business day starts.
9. As an operations engineer, I want the reconciliation time to grow linearly with the file size, so that busier nights don't push the job past its window.
10. As a finance analyst, I want a fee that ends in exactly half a cent to round up, so that it matches the merchant contract (for example, 250 cents at Rate "1" gives 3 cents).
11. As a finance analyst, I want fees with decimal Rates such as "2.9", "1.15" or "3.49" to be calculated exactly, so that floating-point error never takes a cent off.
12. As a finance analyst, I want the Rate read from the contract text as written, so that "2.9" and "2.90" give the same fee.
13. As a finance analyst, I want badly formatted Rate text (for example, "2,9") to fail loudly, so that a bad contract value is never turned silently into a wrong fee.
14. As a merchant, I want my fee calculated to the exact rule in my contract, so that I'm charged neither more nor less than I agreed.
15. As an interviewer, I want `python3 check/check.py` to report 2/2 on both tasks, so that I can confirm the fixes without reading the code.

## Implementation Decisions

- **Scope.** The only module modified is the reconciliation module. Its two public functions keep their signatures. Unsettled-Payment detection takes lists of `{payment_id, amount_cents}` records and returns payment ids. The Merchant fee calculation takes an integer amount in cents and the Rate as text, and returns whole cents.
- **Match key.** A Payment and a Settlement line match on the pair (payment id, amount in cents). The Settlement lines are indexed once by this pair. Each Payment is then a single lookup, so the work grows linearly instead of with payments × lines.
- **Settlement lines are not consumed.** Any number of Payments can be settled by one matching Settlement line. This was agreed explicitly, and the grader expects it.
- **Duplicates.** Unsettled Payments are reported once per occurrence, in input order. They are not removed as duplicates.
- **Exact decimal arithmetic.** The fee is computed with exact decimal arithmetic built straight from the Rate text, never through a binary float. Rounding to whole cents uses round-half-up. The standard round-to-even behaviour was the cause of the cent-short fees.
- **No new dependencies.** The solution uses the Python 3 standard library only, as the exercise requires.
- **No ADR.** None of these decisions is hard to reverse.

## Testing Decisions

- **Seam.** One seam: the two public functions of the reconciliation module, exercised only through their inputs and outputs. Tests must not depend on how the matching is indexed or how the rounding is done internally.
- **What makes a good test here.** It feeds Payments and Settlement lines in and checks the returned ids and their order, or it feeds an amount and a Rate in and checks the fee in cents. Cases to cover:
  - A Mismatch alongside a matching line for the same id.
  - A Payment with no Settlement line.
  - A Settlement line for an unknown id.
  - A duplicated Payment.
  - Fees that end in exactly half a cent: 250 @ "1" gives 3, 50 @ "1" gives 1, 1025 @ "2" gives 21, 4500 @ "0.5" gives 23.
  - Decimal Rates: 3000 @ "1.15" gives 35, 5500 @ "0.7" gives 39, 1005 @ "2.9" gives 29, 12345 @ "3.49" gives 431.
- **Performance test.** 50,000 Payments against 50,000 shuffled Settlement lines, with every tenth Payment missing, must finish in under 5 seconds and return exactly the missing ids in order.
- **Prior art.** The interviewer's grader, `check/check.py`, already covers all of the above at this seam. It must not be edited. No separate test suite was added, because the exercise allows 8 minutes.

## Out of Scope

- **Negative amounts (refunds).** Round-half-up rounds away from zero, so −2.5 cents becomes −3. Whether "goes up" should give −2 for a negative fee is an open question for Finance. No special handling was added.
- **Fees beyond 28 significant digits.** The default decimal precision is 28 digits, and the calculation fails above it. Real amounts are nowhere near this.
- **Settlement lines without a matching Payment.** They are ignored and not reported.
- **Input validation** beyond what the arithmetic enforces, such as non-integer amounts or missing keys.
- **File parsing, scheduling and reporting** of the nightly job. Only the two calculations are in scope.

## Further Notes

- **Already implemented.** This spec documents work already done in the working tree. It is not committed yet. `python3 check/check.py` reports T1 2/2 and T2 2/2, and the check-files hash is `ec5fa073`.
- **Review.** A two-axis code review (standards and spec) found no missing requirements and no scope creep. Its one suggestion was optional: rename the internal set of match keys so it doesn't clash with the glossary term "Settled".
- **Vocabulary.** The terms Payment, Settlement line, Settled, Mismatch, Unsettled, Merchant fee and Rate follow `GLOSSARY.md`.
