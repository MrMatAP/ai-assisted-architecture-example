---
id: ADR-5
date: 2026-12-28
issue: 5
author: MrMatAP
claimed_by: MrMatAP
contributors: []
introduces: [catalogue, regional-union-catalogue]
changes: []
removes: []
concerns: []
---

# The catalogue owns titles, copies and their states

Lending needs one unambiguous physical item per loan, and patrons search for works, not items. Bibliographic records are maintained regionally in a union catalogue outside our control, while the library's copies exist only locally. Desk and portal must agree on whether a copy can be lent.

1. A loan always refers to a copy, never to a title. Two copies of the same title are lent, returned and lost independently.
2. `catalogue` owns titles, copies and copy states and is their single source of truth; `lending` changes a copy's state only by calling `catalogue` at checkout and return. One owner keeps the state testable and stops desk and portal from drifting.
3. Copy states are *on shelf*, *on loan*, *in repair*, *lost* and *withdrawn* (terminal). Only `lending` sets on loan and back to on shelf; only a librarian sets in repair, lost, withdrawn, and back to on shelf. Each change of state then has exactly one kind of writer.
4. Titles are imported nightly from `regional-union-catalogue`, all-or-nothing per run, and imported fields are never edited locally. The union catalogue is maintained regionally and corrections belong there.
5. Librarians add, change and withdraw copies (barcode, home branch, shelf mark, state); patrons and other components have no write path except the state changes of point 3. Copies exist only locally; the union catalogue holds no copies.
6. A librarian may create a *local title* for an item missing from the union catalogue; it is replaced by the union record when one appears, matched by ISBN or by a librarian, and keeps its copies. Donations and local pamphlets must still be lendable.
7. An import that drops or merges a title with copies keeps the copies attached and flags the title for a librarian; it never deletes copies. A cascading delete from an external feed would lose loan history.
8. Requirement: `catalogue` logs every copy state change with barcode, cause and actor but no patron data, emits metrics for copies per state and branch, import duration, records added, changed and flagged, and the age of the last successful import, and traces every state change requested by `lending`; success when the state history of any copy can be reconstructed from logs alone. Librarians and operations must be able to explain where a copy went.
9. Requirement: an alert reaches Library operations when the last successful import is more than 36 hours old or one import flags more than 1% of titles, and a failed import leaves the previous data in place while lending continues; success when a failed import never blocks a checkout or a return. The union catalogue is outside our control.
10. Requirement: `catalogue` holds about 400,000 titles and 650,000 copies across 6 branches, takes peaks of 20 state changes per second, is available 99.5% during opening hours and answers a copy lookup by barcode within 200 ms at the 95th percentile; success when these hold in a load test at twice the peak. Checkout calls `membership` and `catalogue` in sequence and the desk must feel instant.

## Considered Options

- Copy state owned by lending: rejected because two writers of one state cannot be tested or reconciled.
- Editing imported titles locally: rejected because the next nightly import would overwrite the edits.
- An in-transit state now: rejected for this ticket because returns at another branch are decided in #4.
- Deleting copies when the import drops their title: rejected because loan history would be lost.

## Consequences

- Copies exist only in `catalogue`, so its data cannot be rebuilt from the union catalogue; it needs backups of its own.
- Where log retention is shorter than a copy's life, the state history beyond it comes from `catalogue`'s own records.
- The decision on #4 settles returns at another branch, and with them a possible *in transit* state.
