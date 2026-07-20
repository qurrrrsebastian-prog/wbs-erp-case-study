<p align="center">
  <img src="https://raw.githubusercontent.com/qurrrrsebastian-prog/qurrrrsebastian-prog/main/assets/pt-wbs-logo.png" height="64" alt="PT WBS" />
</p>

<h1 align="center">PT WBS Management System</h1>

<p align="center">
  <strong>Case study</strong> — an inventory &amp; finance ERP replacing paper-based operations<br />
  at a medical supplies distributor in Indonesia.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Laravel-12-FF2D20?style=flat-square&logo=laravel&logoColor=white" alt="Laravel 12" />
  <img src="https://img.shields.io/badge/Filament-4-FDAE4B?style=flat-square&logo=filament&logoColor=black" alt="Filament 4" />
  <img src="https://img.shields.io/badge/PHP-8.2-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP 8.2" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/tests-139%20passing-16A34A?style=flat-square" alt="139 tests passing" />
  <img src="https://img.shields.io/badge/status-in%20production-16A34A?style=flat-square" alt="In production" />
</p>

---

> **Why this repository exists**
>
> The system itself is client-owned and lives in a private repository. This is a
> write-up of the engineering decisions behind it — the reasoning, the trade-offs,
> and the things I got wrong before getting them right.
>
> **No client data appears here**: no financial figures, customer names, tax IDs,
> credentials, or production URLs.

---

## The Problem

A medical supplies distributor ran its entire operation on paper and spreadsheets:

- **Stock was a guess.** Quantities lived in a spreadsheet updated from memory, days late. Sales staff regularly promised stock that no longer existed.
- **Every document was retyped.** An invoice, a delivery note, and a receipt for the same sale were typed three separate times — so the three documents routinely disagreed with each other.
- **Books were reconstructed monthly.** Accounting happened after the fact, by reading back through invoices. Errors surfaced weeks later, if at all.
- **Everyone saw everything.** Purchase prices and margins were visible to anyone who opened the spreadsheet.

The goal was not "digitise the spreadsheet." It was to make the *transaction* the
single source of truth, and let stock, documents, and accounting fall out of it
automatically.

---

## Architecture

### Posting services, not model observers

The first version used Eloquent observers to update stock and write journal
entries when a record was saved. That broke down quickly:

- Observers fire on every save, including seeding, imports, and test fixtures — producing phantom stock movements.
- Ordering between observers is implicit, so a journal could be written before the stock movement it described.
- Failures were hard to trace: a stack trace pointed at `save()`, not at the business action that caused it.

Replaced with **explicit posting services** invoked from the point where the
business action actually happens:

```
CreateRecord::afterCreate()
        │
        ▼
  PostingService::post($record)
        │
        ├── stock movement  (stock card)
        ├── batch / lot     (expiry tracking)
        └── journal entry   (balanced, or throw)
```

The trade-off is honest: posting is no longer automatic, so a new code path that
forgets to call the service will silently skip it. That risk is covered by tests
asserting the *effects* of each transaction, not just that the row was written.

### Balance enforced at write time, not read time

A journal entry that does not balance is rejected before it reaches the database.
Reports never need to defend against malformed data, because malformed data
cannot exist. The whole write runs inside a database transaction — a failure at
any step rolls back the stock movement too, so stock and books can never drift
apart.

### Field-level security

Role-based access is usually about *pages*. Here it also had to work at the level
of individual **columns**, because of a genuine conflict in the requirements:

> Warehouse staff must be able to **enter** the purchase price when recording a
> supplier invoice — they are the ones holding the paper invoice.
> Warehouse staff must **never see** cost price anywhere else, because margin is
> confidential.

Resolved by gating on the *operation* rather than the role alone: the field is
writable during `create`, and invisible everywhere else — list views, detail
views, and **CSV exports**.

One subtlety that cost me a round of review: hiding a table column with a
`visible()` callback stops it from *rendering*, but the column definition —
including its name and label — was still serialised into the page payload. Not a
data leak, but a structure leak. Fixed by not constructing the column at all for
roles without permission:

```php
// SENSITIVE: the column is never built for roles without permission,
// so its name and label never reach the browser either.
...((auth()->user()?->canSeeCostPrice() ?? false) ? [
    TextColumn::make('cost_price')->label('HPP')->money('IDR', locale: 'id'),
] : []),
```

---

## Domain Logic Worth Explaining

### Indonesian VAT (PPN) at an effective rate

Indonesia applies VAT at 12%, but for most goods the taxable base is 11/12 of the
gross amount — an effective rate of 11%. Encoding this as a flat 11% multiplier
would produce numbers that look right but reconcile incorrectly against tax
filings, because the *base* would be wrong.

```
DPP (taxable base) = gross × 11 / 12
PPN                = DPP × 12%
```

Both values are stored, not just the total, so input and output VAT ledgers can
be produced directly.

### Moving-average cost

Cost of goods sold uses a moving average recalculated on each receipt, rather
than FIFO. Chosen deliberately: the client's staff needed to be able to explain
any number to an auditor without tracing individual layers of inventory. Moving
average trades some precision for something more valuable here — an explanation
that fits in one sentence.

### Bonus and sample items

Sales frequently include free goods. These reduce stock but must not increase the
invoice total, and must not distort revenue. They are marked at the line level
and excluded from monetary totals while still generating stock movements.

### Amount in words (*terbilang*)

Indonesian invoices are expected to spell the amount in words. Implemented as a
pure function so it can be unit-tested against edge cases — the point where most
implementations fail is the "eleven" (*sebelas*) family and repeated zero groups.

---

## Testing

139 automated tests, in three layers:

| Layer | What it proves |
|---|---|
| **Access matrix** | Every role × every page, asserting `200` where permitted and `403` where not — one test case per combination |
| **Real transactions** | A purchase increases stock *and* writes a balanced journal; a sale with bonus items reduces stock without inflating revenue; unbalanced journals are rejected |
| **Confidentiality** | Cost price is absent from pages *and* CSV exports for roles without permission, while remaining intact in the database |

The confidentiality tests exist because that requirement is invisible to normal
QA: nothing looks broken when data leaks. A test is the only thing that notices.

---

## What I Got Wrong

Included because the mistakes taught more than the successes.

**Cached navigation made my role audit meaningless.** I verified which menus each
role could see by logging in as each role in a single process. Filament caches
navigation, so every role returned the first role's menu. The results looked
clean and were worthless. Fixed by running each role in a separate process — and
the corrected audit immediately found a real bug: the sales role could reach the
payments module, a separation-of-duties violation.

**A test rewrote a real user's password.** The suite ran against the development
database, and a password-change test left the warehouse account with an unknown
password. It looked like a login bug for a day. The lesson was not "be careful"
but "tests must never share a database with anything a human logs into."

**I introduced the truncation bug I was later asked to fix.** To stop long
currency values from wrapping, I set `text-overflow: ellipsis` on dashboard
figures. It worked — and quietly turned a figure like `Rp 123.456.789` into
`Rp 123.456.…`. A
financial system that hides digits is worse than one that wraps them. Replaced
with a fluid font size that shrinks to fit, so the number stays whole.

---

## Stack

| | |
|---|---|
| **Backend** | Laravel 12, PHP 8.2 |
| **Admin UI** | Filament 4, Livewire |
| **Database** | MySQL / MariaDB — 16 tables, 3 SQL views |
| **Access control** | Filament Shield (spatie/laravel-permission) + custom field-level rules |
| **Documents** | dompdf — invoice, delivery note, receipt |
| **Import** | maatwebsite/excel, for migrating years of spreadsheet history |
| **Frontend** | PWA, responsive down to 375px for warehouse phones |

---

## Outcome

Five roles use the system for daily operations: warehouse, sales, finance, owner,
and admin. Stock updates the moment a transaction is recorded. Invoice, delivery
note, and receipt are generated from one input, so they can no longer disagree.
Journals are produced automatically and are balanced by construction.

---

<p align="center">
  <sub>Written by <a href="https://github.com/qurrrrsebastian-prog">Avatar Putra Sigit</a> ·
  Happy to walk through the architecture in more detail on request.</sub>
</p>
