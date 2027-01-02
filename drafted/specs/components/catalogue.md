---
id: catalogue
kind: component
owners:
  engineering: null
  runtime: { ops_team: null, ops_head: null, hotline: null }
---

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
