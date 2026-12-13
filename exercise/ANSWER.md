# Answer key: Can one invoice clear twice?

Try [the exercise](README.md) first.

## Counts per key

| Key (reference, amount, currency) | Bank rows | Invoice rows | Label |
|---|---|---|---|
| INV-1001, 500.00, USD | 1 | 1 | matched |
| INV-1002, 240.00, USD | **2** | 1 | review: two credits compete for one invoice |
| INV-1003, 180.00, USD | 1 | **2** | review: one credit, two identical invoices |
| INV-1005, 75.00, USD | 1 | 0 | unmatched |
| INV-1004, 320.00, USD | 0 | 1 | unmatched |

## Every row, once

Row numbers are file lines (line 1 is the header).

| Row | Reference | Label |
|---|---|---|
| bank line 2 | INV-1001 | matched with invoices line 2 |
| bank line 3 | INV-1002 | review |
| bank line 4 | INV-1002 | review |
| bank line 5 | INV-1003 | review |
| bank line 6 | INV-1005 | unmatched |
| invoices line 2 | INV-1001 | matched with bank line 2 |
| invoices line 3 | INV-1002 | review |
| invoices line 4 | INV-1003 | review |
| invoices line 5 | INV-1003 | review |
| invoices line 6 | INV-1004 | unmatched |

**Totals: 10 rows = 2 matched + 6 review + 2 unmatched.** One matched pair, worth
USD 500.00.

## What the naive lookup gets wrong

- A lookup from each bank row "finds" INV-1002 for **both** line 3 and line 4. Cleared
  that way, one 240.00 invoice absorbs 480.00 of credits, or one credit is silently
  counted as applied when it is really a duplicate or an unapplied payment.
- A lookup from bank line 5 finds the **first** INV-1003 row and stops. The second
  identical invoice now looks open (or both look paid, depending on how the lookup is
  copied), and row order decided it.
- Neither mistake shows up as an error message. The only signal is a count above 1.

## What to do with the review rows

That is a judgement call for a person, not a formula: ask whether the second 240.00 is
a duplicate payment, a payment of a different invoice with a mistyped reference, or a
bank duplicate; and whether INV-1003 was issued twice by mistake. The point of the
exercise is that these rows are flagged for you instead of being cleared quietly.

## If you used the offline page

Its export should have 10 data rows, with `BANK_ROWS_COMPETE` on the three INV-1002 rows,
`INVOICE_DUPLICATES_TIE` on the three INV-1003 rows, `EXACT_KEY_MATCH` on the INV-1001
pair and `NO_MATCH` on INV-1004 and INV-1005, and the page should say
`10 of 10 accounted for`.
