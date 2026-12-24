<p align="center">
  <img src="https://raw.githubusercontent.com/qurrrrsebastian-prog/qurrrrsebastian-prog/main/assets/pt-wbs-logo.png" height="64" alt="PT WBS" />
</p>

<h1 align="center">PT WBS Management System</h1>

<p align="center">
  <strong>Case study</strong> — an inventory &amp; finance ERP replacing paper-based operations<br />
  at a medical supplies distributor in Indonesia.
</p>

<p align="center">
  Laravel 12 · Filament 4 · PHP 8.2 · MySQL<br />
  Live since July 2026, the company's main record since September · 860+ automated tests
</p>

---

> **Why this repository exists**
>
> The system itself is company-owned and lives in a private repository. This is a
> write-up of the engineering decisions behind it — the reasoning, the trade-offs,
> and the things I got wrong before getting them right.
>
> **No company data appears here**: no financial figures, customer names, tax IDs,
> credentials, or production URLs.

---

## My Role and How I Directed AI

I worked with the directors and the sales, warehouse and finance staff to define
what the system had to do. I set the business rules, decided the priorities,
tested each role's workflow, and compared results with the company's own records.

**Claude Code wrote most of the code.** Nearly every commit credits it as
co-author. That is how one person could take an ERP from first version to daily
use in weeks and keep improving it for months. What made it work:

- **A shared rulebook.** Rules, decisions and known traps live in the repository, so every new AI session starts with the same context.
- **A second opinion.** GPT and Codex have their own rules in the repository: read-only by default, with every change to money submitted as a proposal.
- **Simulate, back up, then run.** Corrections to live data show their effect before anything is saved.
- **A human decision.** AI proposes. I decide what goes live.

The rulebook grew out of real mistakes. When something went wrong, the lesson
became a permanent rule for every session after it.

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

The usual shortcut is to let Eloquent observers update stock and write journal
entries whenever a record is saved. This system avoids them:

- Observers fire on every save, including seeding, imports and test fixtures, which risks phantom stock movements.
- An invoice header is saved before its line items, so an observer on the header would run too early.
- Failures are hard to trace: the stack trace points at `save()`, not at the business action that caused it.

Instead, **explicit posting services** are invoked from the point where the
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

One subtlety found in review: hiding a table column with a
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

### Cost follows the lot that ships

The first version used a moving average across all lots. When lots of the same
product had very different purchase prices, the ledger and the warehouse value
drifted apart. Since September 2026, cost of goods sold uses the cost of the lots
that actually leave the warehouse, so both move by the same amount.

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

The suite started at 139 tests in July 2026 and had grown past 860 by December.
The first three layers are still the core of it:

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
but "tests must never touch a database people work in." The suite now runs on a
local copy, never on production.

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
| **Database** | MySQL / MariaDB — 60+ tables, plus SQL views for reporting |
| **Access control** | Filament Shield (spatie/laravel-permission) + custom field-level rules |
| **Documents** | dompdf — invoice, delivery note, receipt |
| **Import** | maatwebsite/excel, for migrating years of spreadsheet history |
| **Frontend** | PWA, responsive down to 375px for warehouse phones |

---

## What Changed After Launch

Going live was the start of the real work. Between July and December 2026 the
system grew from a stock-and-invoice tool to 34 modules and 49 report and tool
pages. The main additions:

- **Sales documents:** quotations that convert to invoices, product trials, and delivery notes handled separately from stock movements
- **Warehouse:** goods receipts ahead of the supplier invoice, returns, stock counts, and tracing a single lot from purchase to sale
- **Finance:** a central cash book, installment payments, bank reconciliation, and VAT reports
- **Management:** an executive summary, target tracking, cash projection, and an analyst dashboard for board meetings

The recurring lesson was that two reports showing the same figure must read it
from the same place. Several bugs came from reports that each calculated a total
their own way. They were moved onto one shared source, so they agree by design.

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
