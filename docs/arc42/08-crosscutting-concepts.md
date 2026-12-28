<!-- arc42 §8 Crosscutting Concepts: Overall principles and solution ideas relevant across several parts of the system. Controls and discipline labels follow from the model. -->

# Crosscutting Concepts

This section is for engineers who design any part of Library lending that deals with books, loans or their history.
After reading it you know the rules that apply wherever titles and copies appear. The controls and discipline labels
are generated from the model.

## Titles and copies

Suppose a branch holds three copies of the same novel. One is on loan, one is in repair and one is on the shelf. A
patron searching for the novel finds a single title. The desk scans a barcode and lends one particular copy. If that
copy is lost later, the other two are not affected.

The rule behind the example is that a loan always refers to a copy, never to a title. Two copies of the same title are
lent, returned and lost independently. Search and display work on titles, because titles are what patrons look for.

- A **title** is a work in one edition. It is identified by its regional union catalogue record id, or by its
  International Standard Book Number (ISBN) for a local title.
- A **copy** is one physical item of a title. It is identified by a unique barcode and has exactly one home branch.

## One owner for copy state

`catalogue` is the single source of truth for titles, copies and copy states. `lending` changes a copy's state only by
calling `catalogue` at checkout and return. No other component has a write path.

A copy is in one of five states: *on shelf*, *on loan*, *in repair*, *lost* or *withdrawn*. *Withdrawn* is terminal.
Each change of state has exactly one kind of writer:

| **Writer** | **Sets**                                                                       |
| :--------- | :----------------------------------------------------------------------------- |
| `lending`  | *On loan* at checkout, and *on shelf* again at return                          |
| Librarian  | *In repair*, *lost* and *withdrawn*, and *on shelf* again after repair or loss |

Any change not in this table is rejected. Because `catalogue` is the only owner, the desk and the portal cannot drift
apart; because each change has one kind of writer, every transition can be tested.

> **Note**
> There is no *in transit* state yet. Returns at a branch other than the copy's home branch are still open in
> [issue #4](https://github.com/MrMatAP/ai-assisted-architecture-example/issues/4), and with them the question of
> whether such a state is needed.

## Imported titles are read-only

Titles come from the regional union catalogue through a nightly import that applies completely or not at all. Imported
fields are never edited locally, because the union catalogue is where corrections belong, and the next import would
overwrite a local edit.

An import never deletes a copy. When an import drops or merges a title that has copies, the copies stay attached and
the title is flagged for a librarian. A deletion that cascades from an external feed would lose the copies' loan
history.

### Local titles

A donation or a local pamphlet may be missing from the union catalogue but must still be lendable. A librarian then
creates a *local title*, identified by its ISBN and flagged as local. When a union record for it appears, the union
record replaces the local title, matched by ISBN or by a librarian, and every copy moves to the union title.

## Copy state history without patron data

Librarians and operations must be able to explain where a copy went. `catalogue` therefore logs every copy state
change with the barcode, the cause and the actor, but never patron data, and it traces every state change that
`lending` requests. The history of any copy within the log retention period can be reconstructed from these logs.
Where log retention is shorter than a copy's life, the older history comes from `catalogue`'s own records.

> **Learn more**
> See [ADR-5](../adr/0005-the-catalogue-owns-titles-copies-and-their-states.md) for the decision and the rejected
> alternatives, and the [glossary](../../GLOSSARY.md) for the exact terms.

## Related sections

- See [Building Block View](05-building-block-view.md) for the `catalogue` component that applies these rules
- See [Quality Requirements](10-quality-requirements.md) for the measurable targets behind logging and import
- See [Risks and Technical Debt](11-risks-and-technical-debt.md) for what remains open
