<!-- arc42 §3 Context and Scope: Delimit the system from its communication partners. The context diagram and the partner table follow from the model; explain the business context here. -->

# Context and Scope

This section is for anyone who needs to know where Library lending ends: which data it owns, which it takes from
outside, and who maintains each. After reading it you know which corrections belong in Library lending and which
belong elsewhere. The context diagram and the table of communication partners are generated from the model. This page
explains the business context behind them.

## Business context

A library describes its books at two levels. A *title* is a work in one edition, with author, title, edition and
subjects. Patrons search for titles. A *copy* is one physical item of a title, with its own barcode and one home
*branch*. The desk lends copies, and librarians maintain them. Library lending keeps both titles and copies,
but they come from different places.

### Regional union catalogue

The regional union catalogue is the bibliographic catalogue maintained for the region. It supplies every title except
local titles. `catalogue`, the part of Library lending that owns titles and copies, imports its titles once a night,
and each run either applies completely or not at all.

The union catalogue is outside our control. Its records are maintained regionally, so a wrong author or a missing
subject is corrected there and not in Library lending. Imported fields are never edited locally, and the next nightly
import would overwrite such an edit anyway. The union catalogue holds no copies.

### Librarians and patrons

Librarians maintain the library's own holdings. They add and change copies, mark them as in repair, lost or withdrawn,
and put them back on shelf. When an item such as a donation or a local pamphlet is missing from the union catalogue,
a librarian creates a *local title* for it so that it can still be lent. Patrons look for titles and see which branches
hold a copy of a title on the shelf. Librarians and patrons are not yet part of the model, so they do not appear in the
generated context diagram.

## Scope

- **Inside Library lending:** copies with their barcodes, home branches, shelf marks (where a copy stands on the
  shelves) and states, and local titles, which exist only here; and imported titles, held read-only and replaced only
  by the nightly import
- **Outside Library lending:** maintaining and correcting the bibliographic records of titles, which happens in the
  regional union catalogue

> **Learn more**
> The decision behind this split is
> [ADR-5: The catalogue owns titles, copies and their states](../adr/0005-the-catalogue-owns-titles-copies-and-their-states.md).
> The terms are defined in the [glossary](../../GLOSSARY.md).

## Related sections

- See [Building Block View](05-building-block-view.md) for the `catalogue` component that imports titles and owns copies
- See [Crosscutting Concepts](08-crosscutting-concepts.md#imported-titles-are-read-only) for how imported and local
  titles are handled
- See [Risks and Technical Debt](11-risks-and-technical-debt.md) for what depending on the union catalogue means
