<!-- arc42 §5 Building Block View: The static decomposition into building blocks. The overview and the black-box table follow from the model; explain the rationale here. -->

# Building Block View

This section is for engineers who build on or change Library lending's building blocks. After reading it you know why
each building block exists and what it is responsible for. The overview diagram and the black-box table are generated
from the model. This page gives the reasoning behind them.

## Catalogue

`catalogue` owns titles, copies and copy states. It is their single source of truth.

### Why one building block owns copy state

When a patron checks out a copy at the desk, the copy is no longer on the shelf, and the desk and the portal must
agree that it is no longer available. If both the lending side and the catalogue could write a copy's state, the desk and the portal could disagree
about whether the copy is available, and nobody could test or reconcile the two writers.

So `catalogue` is the only owner. `lending` changes a copy's state only by calling `catalogue` at checkout and at
return. Letting `lending` own the copy state was considered and rejected for the reason above.

### Responsibilities

- Import titles nightly from the regional union catalogue, all-or-nothing per run
- Keep local titles and replace each one by the union record when that appears, keeping its copies
- Let librarians add, change and withdraw copies: barcode, home branch, shelf mark and state
- Accept state changes from `lending` at checkout and return, and from librarians
- Look up a copy by its barcode, and show patrons which branches hold a copy of a title on the shelf
- Log every copy state change and report metrics on copies and imports

`catalogue` does not edit imported fields, and it never deletes a copy because an import dropped or merged its title.
It keeps the copies and flags the title for a librarian instead.

### Neighbours

- **Regional union catalogue:** the external source of titles, read by the nightly import. This is the only
  relationship `catalogue` has in the model so far.
- **`lending`:** calls `catalogue` at checkout and return. It is not yet part of the model; how a loan is recorded and
  returned is still open in issue #4.
- **Librarians:** the only people with a write path for copies. Patrons and other components have no write path, apart
  from the state changes `lending` makes.

> **Learn more**
> See [ADR-5](../adr/0005-the-catalogue-owns-titles-copies-and-their-states.md) for the decision and the
> [catalogue specification](../specs/components/catalogue.md) for its user stories and requirements.

## Related sections

- See [Crosscutting Concepts](08-crosscutting-concepts.md) for the rules on titles, copies and copy states
- See [Quality Requirements](10-quality-requirements.md) for the load, latency and import targets of `catalogue`
- See [Context and Scope](03-context-and-scope.md) for the regional union catalogue as an external neighbour
