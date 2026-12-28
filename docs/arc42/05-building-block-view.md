<!-- arc42 §5 Building Block View: The static decomposition into building blocks. The overview and the black-box table follow from the model; explain the rationale here. -->

# Building Block View

This section is for engineers who build on or change Library lending's building blocks. After reading it you know why
each building block exists and what it is responsible for. The overview diagram and the black-box table are generated
from the model. This page gives the reasoning behind them.

## Catalogue

`catalogue` owns titles, copies and copy states. It is their single source of truth.

### Why one building block owns copy state

`catalogue` is the only writer of a copy's state; `lending` changes it only by calling `catalogue` at checkout and at
return. If both `lending` and `catalogue` could write a copy's state, the desk and the portal could disagree about
whether a copy is available. [One owner for copy state](08-crosscutting-concepts.md#one-owner-for-copy-state) gives
the full reasoning.

### Responsibilities

- Import titles nightly from the regional union catalogue, all-or-nothing per run
- Keep local titles and replace each one with the union record when one appears, keeping its copies
- Let librarians add, change and withdraw copies: barcode, home branch, shelf mark (where the copy stands on the
  shelves) and state
- Accept state changes from `lending` at checkout and return, and from librarians
- Look up a copy by its barcode, and show patrons which branches hold a copy of a title on the shelf
- Log every copy state change and report metrics on copies and imports

`catalogue` does not edit imported fields, and it never deletes a copy because an import dropped or merged its title.
It keeps the copies and flags the title for a librarian instead.

### Neighbours

- **Regional union catalogue:** the external source of titles, read by the nightly import. This is the only
  relationship `catalogue` has in the model so far.
- **`lending`:** calls `catalogue` at checkout and return. It is not yet part of the model; how a loan is recorded and
  returned is still open in [issue #4](https://github.com/MrMatAP/ai-assisted-architecture-example/issues/4).
- **Librarians:** the only people with a write path for copies. Patrons and other components have no write path, apart
  from the state changes `lending` makes.

> **Learn more**
> See [ADR-5](../adr/0005-the-catalogue-owns-titles-copies-and-their-states.md) for the decision and the
> [catalogue specification](../specs/components/catalogue.md) for its user stories and requirements.

## Related sections

- See [Crosscutting Concepts](08-crosscutting-concepts.md) for the rules on titles, copies and copy states
- See [Quality Requirements](10-quality-requirements.md) for the load, latency and import targets of `catalogue`
- See [Context and Scope](03-context-and-scope.md) for the regional union catalogue as an external neighbour
