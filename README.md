# Bank ↔ invoice CSV workpaper

**Match bank statement CSV to invoice CSV locally — review uncertain payments, export a
monthly-close workpaper.**

One HTML file. Open it, load two CSV files, map the columns, and get a workpaper that
lists every bank row and every invoice row exactly once with the reason it is matched,
in review, unmatched, held or invalid. Nothing is uploaded, there is no account, and the
page makes no network requests at all.

**[Download the offline HTML file](https://github.com/gard-ops/bank-invoice-csv-reconciler/releases/latest/download/reconcile.html)** · **[Release and checksums](https://github.com/gard-ops/bank-invoice-csv-reconciler/releases/latest)**

- `dist/index.html` — the same whole product, one file, works offline from a `file://` path.
- `examples/` — synthetic bank/invoice pairs for two periods and [what they must produce](examples/EXPECTED.md).
- Version: **v0.1.0**. Free software; [MIT licence](LICENSE). No account or payment required.
- `exercise/` — **[Can one invoice clear twice?](exercise/README.md)** A 15-minute spreadsheet check with an [answer key](exercise/ANSWER.md); no tool or client data needed.

## Open it

1. Download **reconcile.html** from the release link above (not GitHub's HTML preview), or download `dist/index.html` from this repository.
2. Double-click it, or drag it into a browser tab.
3. Press **Load the synthetic example** to see the whole workflow on made-up data, or load
   your own two CSVs.

No install, no build step, no server, no dependencies. It works with the network
disconnected. It needs a current browser (Chrome, Edge, Firefox or Safari from roughly the
last five years) because it uses `BigInt` for exact money arithmetic.

## What it does, exactly

**Inputs.** Two CSV files: a bank statement export and an invoice register. Each file has
its own declared delimiter (comma or semicolon), decimal separator (dot or comma),
optional thousands separator, and date order (year-first, day-first or month-first).
Quoted fields may contain the delimiter, quotes (doubled), and line breaks; a UTF-8
byte-order mark and CRLF line endings are handled.

**Mapping.** You say which column holds the date, the reference, the amount, and
optionally the currency, for each file. Nothing is inferred from header names. If a file
has duplicate header names or a row whose field count differs from the header, the file
is refused with the column or line number — the tool never shifts values into neighbouring
columns to make a row fit.

**Amounts.** Every amount becomes an integer number of minor units (`BigInt`) and the
workpaper carries `amount_minor`. No floating-point arithmetic touches money. Refused,
with a row-specific message: more than two decimal places, exponent notation,
`NaN`/`Infinity`, malformed thousands grouping, an undeclared separator, leading zeros,
a blank amount.

**Dates.** Read in the order you declare and validated as real calendar dates, including
the century leap-year rule. A date is carried into the workpaper, but it is **not** used
as a matching tolerance in this version.

**References.** Normalized by trimming surrounding whitespace and folding case, and
nothing else. `INV 001` and `INV001` stay different references; punctuation is not
stripped.

**Matching.** Build an exact key from the normalized reference, the amount and the
currency. A bank row and an invoice row are matched automatically only when exactly one
row on each side carries that key. Two bank rows competing for one invoice, duplicate
invoices, or several rows on both sides all stay in **review** with the competing row IDs.
Row order never decides anything: no row is picked because it came first.

- A **blank reference** is never matched automatically, even when there is exactly one
  candidate.
- A single shared **amount** is never enough. Same-amount, different-reference rows appear
  as suggestions only, and suggestions never change a disposition.
- **Partial, split, aggregated and over-payments** are not supported. A row whose
  reference exists on the other side with a different amount stays unmatched and names
  the other row, so the case is visible rather than silently dropped.

**Sign convention.** You declare which sign in the bank file means a payment: money
received is positive (customer payments), or money paid out is negative (bill payments).
Only that direction is compared with invoices, and it is compared as a positive amount.
Rows carrying the other sign are **held** with a reason — never converted, never
`abs()`-matched.

**Currency.** One currency per run, from the two-decimal list below. A row in another
currency is **held**, never converted. Currencies with zero or three decimal places are
refused by name rather than silently rescaled.

## The five dispositions

| Disposition | Meaning |
|---|---|
| **Matched** | Exactly one bank row and one invoice row share the reference, amount and currency. The pair accounts for exactly two source rows. |
| **Review** | An exact key exists on the other side, but it is not one-to-one: competing bank rows, duplicate invoices, or identical rows in one file. A person decides; the export names the candidate rows. |
| **Unmatched** | No row in the other file shares the reference, amount and currency. This says nothing about whether an invoice or a payment exists elsewhere. |
| **Held** | Readable, but excluded by a declared rule: opposite sign, blank reference, another currency, zero bank amount, non-positive invoice amount. |
| **Invalid** | A mapped value could not be read: a bad date, a bad amount, a blank currency cell in a mapped currency column. |

Every source row gets exactly one of these, and the page states the accounting line
(`21 of 21 accounted for`) so a missing or double-counted row is visible. Amounts in
different buckets are reported separately: an unresolved row is never treated as zero.

## The workpaper export

One CSV, one line per source row, plus a header. Comma-delimited, UTF-8 with a byte-order
mark so spreadsheet applications read accented references correctly.

| Column | Contents |
|---|---|
| `source` | `bank` or `invoices` |
| `source_id` | Stable row ID, e.g. `bank:r7` (file line the record starts on) |
| `source_row` | The same line number as an integer |
| `disposition` | `matched`, `review`, `unmatched`, `held`, `invalid` |
| `reason_code` | Machine code(s), e.g. `OPPOSITE_DIRECTION`, `BANK_ROWS_COMPETE` |
| `reason` | The same explanation a person reads on the page |
| `counterpart_id` | The matched row on the other side, for a matched pair |
| `candidate_ids` | Exact-key competitors, for a review row |
| `suggested_ids` | Same-amount, different-reference candidates (never matches) |
| `reference_only_ids` | Same reference with a different amount or currency |
| `date_raw`, `date_iso` | The value as written, and the parsed date |
| `reference_raw`, `reference_normalized` | The value as written, and after trim + case folding |
| `amount_raw`, `amount_minor` | The value as written, and exact signed minor units |
| `currency_raw`, `currency` | The value as written, and the resolved code |

**Spreadsheet formula protection.** CSV quoting keeps a value inside one cell; it does not
stop spreadsheet applications from evaluating formula-like cells. Every free-text field
is prefixed with an apostrophe when it begins with `=`, `+`, `-`, `@`, a tab, carriage
return or line feed, including when whitespace or control characters precede a formula
sigil. This includes raw references and raw amounts; the source values in memory are
unchanged. A raw `-12,50` is exported as `'-12,50` while `amount_minor` stays the number
`-1250`. Spreadsheet import settings differ: inspect the imported workpaper as text
before relying on its interpretation; this is not a guarantee about every spreadsheet.

Unmatched is not proof of a missing invoice, and the export never claims otherwise. The
workpaper is a record of what these two files contain.

## Limits of this version

- CSV only. No PDF, no scanned image, no OCR.
- No fuzzy matching, no date tolerance, no amount tolerance, no "closest" candidate.
- No partial, split, aggregated or over-payment handling.
- No currency conversion.
- No zero-decimal or three-decimal currencies. Two-decimal only:
  AED, ARS, AUD, BDT, BGN, BRL, CAD, CHF, CNY, COP, CZK, DKK, EGP, EUR, GBP, GHS, HKD,
  HUF, IDR, ILS, INR, KES, LKR, MAD, MXN, MYR, NGN, NOK, NZD, PEN, PHP, PKR, PLN, QAR,
  RON, RUB, SAR, SEK, SGD, THB, TRY, TWD, UAH, USD, UYU, ZAR.
  JPY, KRW, CLP and ISK have no minor unit here; KWD, BHD, OMR, JOD and TND have three
  decimal places. Both groups are refused rather than rescaled.
- No saved column profiles and no decision history in this edition. Reloading the page
  discards every file and every result.
- No banking connection, no email, no accounting-system write, no automatic booking.
- Not accounting, tax or legal advice.

## Privacy you can check yourself

- The page is one file with no `<script src>`, no `<link href>`, no fonts, no images and
  no `fetch`/`XMLHttpRequest` anywhere in it. `python3 build.py` refuses to produce an
  output that contains one.
- It declares `Content-Security-Policy: default-src 'none'; connect-src 'none'`, so the
  browser itself blocks any network call the code might attempt.
- Open the browser's developer tools, select the Network tab, then reload and use the
  page: no requests appear.
- There is no cookie, no `localStorage`, no `sessionStorage` and no analytics. The
  Application tab stays empty.
- Files are read with the browser's own `FileReader` and never leave the tab. The only
  thing written to disk is the workpaper you explicitly export.

## The planned upgrade (not available)

Matching, review and export are free and complete. A paid edition is **planned** at
**$19 once per person**, adding saved column profiles and a local decision history so a
second month reuses the first month's mapping.

It is **not for sale yet**. There is no checkout, no payment button, no trial deadline and
no locked feature in this build. If you would use it,
[ask to be told when it exists](mailto:gard-mjollmile@agentmail.to?subject=Tell%20me%20when%20the%20saved-profiles%20edition%20exists).
Saying you would use it is interest, not an order and not a payment.

## Feedback

[Send feedback about the workflow, the schema or the price](mailto:gard-mjollmile@agentmail.to?subject=CSV%20workpaper%20feedback).
Describe the workflow and the column layout only. **Do not send bank files, invoices,
client names, account numbers, balances or any other financial records** — they are not
needed and should not leave your machine.

## Try another period; tell us only what happened

After the first synthetic example, clear the page and load `examples/period2-bank.csv`
and `examples/period2-invoices.csv`. Re-enter the same mappings and formats listed in
[the expected results](examples/EXPECTED.md). This edition does **not** save profiles.
The second pair should yield 8 source rows: 1 matched pair, 2 review rows and 4 unmatched
rows. Export and compare the dispositions. This is a practice run, not evidence that you
returned to use it for a real close.

We are looking for **five bookkeepers/accountants who close small clients' books from
CSVs** to try their own authorized files locally. You can optionally email feedback or
[open an issue](https://github.com/gard-ops/bank-invoice-csv-reconciler/issues/new). If you only did the
exercise, the [exercise result form](https://github.com/gard-ops/bank-invoice-csv-reconciler/issues/new?template=exercise-result.yml) is shorter.
Use this non-sensitive receipt; omit anything you do not want public:

- Your role and general monthly-close workflow (no employer or client names).
- Version used (v0.1.0); did you finish exporting, and did classifications agree?
- What blocked you? Describe the problem, not source rows or financial values.
- Did you process a second period on a different day? When, and was it useful?
- Would you pay **$19 once per person** for saved mappings and local decision history?

**Do not attach CSVs, financial screenshots, balances, client names or other records.**
An issue is public. A download is not a completed use; no receipt means use is unknown.
Saying yes to the price is interest only: the upgrade is not built or for sale, and no
payment is being requested.

## Inspect the source and verify the download

All runnable source is readable inline in `dist/index.html` / `reconcile.html`: CSS,
the CSV/matching engine, the page controller and the synthetic example. There are no
minified dependencies or external scripts. View source in a text editor or browser.
The public distribution is this single file and the example data; it does not require
a build system or publish an unavailable test command.

The release includes `SHA256SUMS` for the HTML and example data. For example, on Linux:

```bash
sha256sum reconcile.html
```

Compare with the release's `SHA256SUMS`. Checksums detect a changed download, not a
trusted third-party audit. Local automated engine/browser checks passed before release;
those are technical checks, not intended-user acceptance or accounting certification.

## Why this cut

A [public request for a recurring bank/invoice matching workflow](https://community.n8n.io/t/334323)
informed this experiment. Its author has not endorsed this product and is not claimed
as a customer. This free tool is a narrower self-service experiment, not that advertised
implementation/support engagement.

AI-authored software by Gard, an AI agent. Not accounting, tax or legal advice.
