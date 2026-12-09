# What the synthetic example should produce

`bank.csv` and `invoices.csv` in this directory are made up. They exist so you can
run the tool once, on data that never belonged to anyone, and see every classification
before you touch your own files. There is no customer, client or real statement here.

## Settings the example declares

Press **Load the synthetic example** and the page sets these for you. If you load the
files by hand instead, choose exactly these values:

| Setting | Bank statement file | Invoice register file |
|---|---|---|
| Field delimiter | Semicolon (`;`) | Comma (`,`) |
| Decimal separator | Comma (`,`) | Dot (`.`) |
| Thousands separator | Dot (`.`) | None declared |
| Date order | Day first (`03/02/2026`) | Year first (`2026-02-03`) |
| Date column | 1. `date` | 1. `invoice_date` |
| Reference column | 3. `reference` | 2. `invoice_number` |
| Amount column | 4. `amount` | 4. `amount` |
| Currency column | 5. `currency` | 5. `currency` |

Shared settings: currency `EUR`, and the bank sign convention
**“Money received is positive”**.

`bank.csv` is deliberately awkward: it uses semicolons, comma decimals, dot thousands,
day-first dates, quoted fields containing both a semicolon and a doubled quote, and one
description that spans two lines. A correct tool reads it without moving any value into
the wrong column.

## Expected result: 21 rows

Row IDs name the file line the record starts on (`bank:r2` is bank.csv, line 2).

| Row | Reference | Amount (raw) | Disposition | Reason | Counterpart |
|---|---|---|---|---|---|
| bank:r2 | INV-2026-001 | 1.250,00 | matched | EXACT_KEY_MATCH | invoices:r2 |
| bank:r3 | INV-2026-002 | 300,00 | review | BANK_ROWS_COMPETE | — |
| bank:r4 | INV-2026-002 | 300,00 | review | BANK_ROWS_COMPETE | — |
| bank:r5 | INV-2026-003 | 450,00 | review | INVOICE_DUPLICATES_TIE | — |
| bank:r6 | (blank) | 780,00 | held | BLANK_REFERENCE | — |
| bank:r7 | FEES-02 | -12,50 | held | OPPOSITE_DIRECTION | — |
| bank:r8 | INV-2026-005 | 2.100,00 | unmatched | NO_MATCH | — |
| bank:r9 | INV-2026-006 | 1.234,567 | invalid | AMOUNT_PRECISION | — |
| bank:r10 | INV-2026-007 | 99,00 | invalid | DATE_RANGE | — |
| bank:r11 | INV-2026-009 | 500,00 | unmatched | NO_MATCH | — |
| bank:r12 | INV-2026-099 | 88,00 | unmatched | NO_MATCH | — |
| invoices:r2 | INV-2026-001 | 1250.00 | matched | EXACT_KEY_MATCH | bank:r2 |
| invoices:r3 | INV-2026-002 | 300.00 | review | BANK_ROWS_COMPETE | — |
| invoices:r4 | INV-2026-003 | 450.00 | review | INVOICE_DUPLICATES_TIE | — |
| invoices:r5 | INV-2026-003 | 450.00 | review | INVOICE_DUPLICATES_TIE | — |
| invoices:r6 | INV-2026-004 | 780.00 | unmatched | NO_MATCH | — |
| invoices:r7 | INV-2026-005 | 1000.00 | unmatched | NO_MATCH | — |
| invoices:r8 | INV-2026-006 | 1234.56 | unmatched | NO_MATCH | — |
| invoices:r9 | INV-2026-007 | 99.00 | unmatched | NO_MATCH | — |
| invoices:r10 | INV-2026-009 | 500.00 | held | CURRENCY_MISMATCH | — |
| invoices:r11 | INV-2026-010 | -50.00 | held | INVOICE_NOT_POSITIVE | — |

| Bucket | Bank | Invoices | All |
|---|---|---|---|
| matched | 1 | 1 | 2 |
| review | 3 | 3 | 6 |
| unmatched | 3 | 4 | 7 |
| held | 2 | 2 | 4 |
| invalid | 2 | 0 | 2 |
| **rows** | **11** | **10** | **21** |

One matched pair, `bank:r2` + `invoices:r2`, worth EUR 1,250.00.

## What each case is teaching

- **Unique match.** `INV-2026-001` appears once in each file with the same amount and
  currency. Exactly one row on each side, so it is matched.
- **Two bank rows to one invoice.** `INV-2026-002` was paid twice at 300.00, and the
  invoice register has one such invoice. Both bank rows stay in review with each other
  and the invoice as candidates. The tool does not pick the earlier or later row.
- **Duplicate invoice tie.** `INV-2026-003` is in the register twice at 450.00 and one
  bank row matches the pair. All three stay in review: identical invoices cannot be told
  apart by this data.
- **Blank reference.** `bank:r6` has no reference and exactly one invoice at 780.00.
  It is held, not matched, and that invoice points back at it as a same-amount
  suggestion. A single candidate is never enough.
- **Opposite direction.** `bank:r7` is `-12,50` while the declared convention says money
  received is positive. It is held with that reason, never matched on its magnitude.
- **Partial payment.** `INV-2026-005` is 1000.00 and `bank:r8` pays 2100.00 against the
  same reference. Both stay unmatched, and each names the other as “same reference,
  different amount”. Partial, split and over-payments are out of scope for this version.
- **Excess precision.** `bank:r9` says `1.234,567`. Three decimal places are refused
  rather than rounded, so the row is invalid and its amount is not read.
- **Impossible date.** `bank:r10` says `30/02/2026`. February 2026 has 28 days, so the
  row is invalid.
- **Currency mismatch.** `invoices:r10` is 500.00 USD while the run is configured for EUR.
  It is held; the 500,00 EUR bank row opposite it stays unmatched. Nothing is converted.
- **Negative invoice.** `invoices:r11` is `-50.00`. Invoice amounts must be positive, so
  it is held.
- **No candidate at all.** `bank:r12` matches nothing in either direction.

## A second synthetic period

Clear the page, then load `period2-bank.csv` and `period2-invoices.csv`. These are also
entirely made up. Set the same mappings/formats/sign/currency as the first pair above.
No saved mapping is available in this edition; enter it again. Dates are in March but
are not used as a matching tolerance.

Expected: **8 source rows: 1 matched pair (2 rows), 2 in review, 4 unmatched, 0 held,
0 invalid.** Matched pair value: **EUR 250.00**.

| Row | Reference | Disposition | Explanation |
|---|---|---|---|
| bank:r2 | INV-MAR-001 | matched | Exactly one invoice counterpart, invoices:r2 |
| bank:r3 | INV-MAR-002 | unmatched | EUR 40 bank payment versus EUR 100 invoice; partial is not matched |
| bank:r4 | INV-MAR-003 | review | Shares exact key with bank:r5; no matching invoice |
| bank:r5 | INV-MAR-003 | review | Shares exact key with bank:r4; row order does not decide |
| invoices:r2 | INV-MAR-001 | matched | Counterpart bank:r2 |
| invoices:r3 | INV-MAR-002 | unmatched | Same reference as bank:r3, different amount |
| invoices:r4 | INV-MAR-010 | unmatched | Same EUR 75 amount is only a suggestion; reference differs |
| invoices:r5 | INV-MAR-011 | unmatched | No matching bank row |

Every row appears once in the exported workpaper. Loading an additional historical
period is a practice run, not proof of organic return use. The public file contains its
readable source inline; no build or test tooling is required to reproduce either example.
