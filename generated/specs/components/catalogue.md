# Catalogue

Owns titles, copies, copy states and each copy's replacement price and is their single source of truth; mirrors the states on loan, in transit and on shelf that lending sets, and imports titles nightly from the regional union catalogue.

[![Catalogue](../../diagrams/element-catalogue.svg)](../../diagrams/element-catalogue.png)

## User stories
- **US-1** As a librarian, I want to add a copy with its barcode and home branch to an imported title, so that it can be lent.
  - *From:* #5
- **US-2** As a librarian, I want to mark a copy in repair, lost or withdrawn, so that it is not offered for loan.
  - *From:* #5
- **US-3** As a librarian, I want to create a local title for a donated item the union catalogue lacks, so that it can be lent before the regional record exists.
  - *From:* #5
- **US-4** As a patron, I want to see which branches hold a copy of a title on shelf, so that I know where to go.
  - *From:* #5
- **US-5** As a librarian, I want to set and correct a copy's replacement price, so that a lost or damaged copy is charged at what it costs to replace.
  - *From:* #4
- **US-6** As a librarian at a home branch, I want to scan copies arriving from other branches back on shelf, so that the catalogue shows where they are.
  - *From:* #4

## Requirements
- **R-1** Each copy state has exactly one kind of writer: only `lending` sets *on loan*, sets *in transit*, and returns a copy from *on loan* to *on shelf*; only a librarian sets *in repair*, *lost*, *withdrawn*, returns a copy from them to *on shelf*, and returns a copy from *in transit* to *on shelf* by the arrival scan at its home branch. *Withdrawn* is terminal.
  - *Success:* a request from the wrong kind of writer for any target state is rejected, and no state leaves *withdrawn*, shown by a test per target state and writer.
  - *From:* ADR-5, ADR-4
- **R-2** Titles are imported nightly from the regional union catalogue, all-or-nothing per run; imported fields are never edited locally, and an import never deletes a copy. A title dropped or merged by the import keeps its copies and is flagged for a librarian.
  - *Success:* an import that fails halfway leaves the previous titles unchanged, and an import that drops a title with copies leaves every copy in place, so loans in `lending` that refer to the copy stay valid; `catalogue` stores no loan references.
  - *From:* ADR-5
- **R-3** A librarian can create a local title, identified by ISBN, which is replaced by the union record when one appears, matched by ISBN or by a librarian, keeping its copies.
  - *Success:* after the replacement, every copy of the local title belongs to the union title and none is lost.
  - *From:* ADR-5
- **R-4** Every copy state change is logged with barcode, cause and actor; metrics cover copies per state and branch, import duration, records added, changed and flagged, and the age of the last successful import; every state change requested by `lending` is traced. Logs, traces and metrics of `catalogue` carry no patron data: no card number, patron id, name or loan id. The actor of a change `lending` requests is `lending`, with the staff account when it happens at the desk; the actor of a librarian's change is the staff account; the patron or their card is never the actor, including self-checkout at a kiosk.
  - *Success:* the state history of any copy can be reconstructed from logs alone, within the log retention period; and a test checkout and return with a known card number leaves no trace of that card number, or of any patron id, in `catalogue`'s logs, traces, metric labels or stored data.
  - *From:* ADR-5, ADR-4
- **R-5** An alert reaches Library operations when the last successful import is more than 36 hours old or one import flags more than 1% of titles; a failed import leaves the previous data in place while lending continues.
  - *Success:* a failed import never blocks a checkout or a return.
  - *From:* ADR-5
- **R-6** Holds about 400,000 titles and 650,000 copies across 6 branches, takes peaks of 20 state changes per second, is available 99.5% during opening hours and answers a copy lookup by barcode within 200 ms at the 95th percentile.
  - *Success:* these hold in a load test at twice the peak.
  - *From:* ADR-5
- **R-7** `lending` has `catalogue` set a copy *in transit* when it is returned at a branch other than its home branch, and the librarian's arrival scan at the home branch sets it back *on shelf*; a copy in transit can be looked up for checkout when it is in hand.
  - *Success:* a test return at another branch leaves the copy *in transit* until the arrival scan at its home branch, and a checkout of a copy *in transit* in hand succeeds.
  - *From:* ADR-4
- **R-8** Each copy carries a replacement price that a librarian sets when adding the copy and only a librarian changes; the nightly import never touches it, copies migrated without one get 25.00, and `lending` reads it when it raises a replacement or damage charge.
  - *Success:* a copy cannot be added without a replacement price, a change by anything but a librarian's staff account is rejected, an import run leaves every price unchanged, and every migrated copy has a price.
  - *From:* ADR-4
- **R-9** `catalogue` tells `lending` when a librarian marks a copy lost, in repair or withdrawn, so that `lending` can turn the loan lost or close it.
  - *Success:* a librarian marking a copy on loan lost turns its loan lost in `lending`, and marking a copy on loan in repair or withdrawn closes its loan.
  - *From:* ADR-4

## Notes
- Copies exist only here and cannot be rebuilt from the union catalogue, so `catalogue` needs backups of its own.
- *In transit* (R-7) and the replacement price (R-8) amend ADR-5 by ADR-4.

## Flows

- [Borrow book](../flows/borrow-book.md): steps 3, 4
- [Return book](../flows/return-book.md): steps 2, 5

## Interfaces

*No interfaces in the model.*

## Boundary relationships

| Relationship | From | To | Protocol |
|---|---|---|---|
| Catalogue imports titles nightly from the regional union catalogue, all-or-nothing per run. | Catalogue | Regional union catalogue |  |
| Catalogue tells lending when a librarian marks a copy lost, in repair or withdrawn, so that lending turns its loan lost or closes it and raises the charge. | Catalogue | Lending | AMQP |
| Lending looks up a copy by barcode at checkout, reads its replacement price for a charge, and has catalogue set the copy on loan, in transit or on shelf, through its ordered outbox. | Lending | Catalogue | HTTPS |
| The librarian sets and corrects a copy's replacement price, marks copies lost, in repair or withdrawn, and scans copies arriving at their home branch back on shelf. | Librarian | Catalogue |  |

## Contracts

| Contract | Provider | Relationships | Realization |
|---|---|---|---|
| [catalogue-api.openapi.yaml](../../../drafted/contracts/catalogue/catalogue-api.openapi.yaml) | Catalogue | lending-uses-catalogue | *Not yet provided* |
| [copy-events.asyncapi.yaml](../../../drafted/contracts/catalogue/copy-events.asyncapi.yaml) | Catalogue | catalogue-reports-lost-copies-to-lending | *Not yet provided* |

## Controls and disciplines

*None.*

## Decisions

- [ADR-4](../../../drafted/adr/0004-lending-owns-loans-lent-for-21-days-and-returned-at-any-branch.md): Lending owns loans, lent for 21 days and returned at any branch
- [ADR-5](../../../drafted/adr/0005-the-catalogue-owns-titles-copies-and-their-states.md): The catalogue owns titles, copies and their states
- [ADR-6](../../../drafted/adr/0006-patron-data-is-kept-for-fixed-periods-and-erased-nightly.md): Patron data is kept for fixed periods and erased nightly
- [ADR-32](../../../drafted/adr/0032-lending-s-boundaries-name-a-protocol-and-a-specification-and-loan-events-keep-patron-data-out-of-the-broker.md): Lending's boundaries name a protocol and a specification, and loan events keep patron data out of the broker
- [ADR-79](../../../drafted/adr/0079-boundary-contracts-are-contract-proposals-under-drafted-contracts-amending-adr-32-decision-4.md): Boundary contracts are Contract Proposals under drafted/contracts, amending ADR-32 decision 4

## Owners

| Role | Owner |
|---|---|
| Engineering | *not yet assigned* |
| Operations team | Library operations |
| Head of operations | Head of library operations |
| Hotline | +00 000 0000 |

Source: [drafted/specs/components/catalogue.md](../../../drafted/specs/components/catalogue.md) · [Contents](../../index.md)

---

*Architecture v1.1.54. Generated from the sources; do not edit.*
