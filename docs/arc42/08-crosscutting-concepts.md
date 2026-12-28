<!-- arc42 §8 Crosscutting Concepts: Overall principles and solution ideas relevant across several parts of the system. Controls and discipline labels follow from the model. -->

# Crosscutting concepts

This page is for library staff, engineers and the city's privacy and operations people. After reading it, you know
what `membership` keeps of the checks that decide who may borrow, how long it keeps it, and how its logs explain a
block without holding personal data. You also know the rules that apply wherever titles and copies appear.

## Privacy of eligibility data

A commuter shows a librarian an employment contract to get a card. The librarian records that the proof is of
employment, when it expires and who checked it. Nothing of the document itself is stored.

The same principle holds for every check: proving eligibility needs the outcome of a check, not the evidence behind
it.

### Register checks

For a check against the city resident register, `membership` stores only the result and its date. It never stores the
address or any other field of the register.

### Commuter proof

For commuter proof, the librarian records only the kind of proof (employment or enrolment), its expiry date and who
checked it. `membership` never keeps a copy or scan of the document. Keeping scans for audits was rejected, because the
kind, expiry and checking librarian answer every audit question without the library holding identity documents.

### The move-out file

The nightly move-out file lists every resident who left the city, and most of them are not patrons. `membership`
handles it as follows:

1. It matches the file against active resident cards.
2. It keeps nothing of entries that match no card.
3. Of a match, it keeps only "left the register on <date>", until the card becomes a commuter card or closes.
4. It deletes the file within 7 days of receipt.

Eight days after any run, no record of a non-patron from the file remains anywhere in `membership` or its logs.

### How long records are kept

A card shows at most one register result or commuter proof. Each record is kept only until the next renewal replaces
it or the card closes. What is kept of a closed card and of a guardian link will be decided in issue #6.

## Logging and observability without personal data

When a patron disputes a block, Library operations needs to explain it from the logs alone. `membership` therefore:

- Logs every state change of a card with its cause, the actor and the card number, and no other personal data
- Emits metrics for active cards by kind, suspensions, register-check failures and the age of the last move-out file
- Traces every eligibility check

The alerts built on these metrics are described in
[Quality requirements](10-quality-requirements.md#alerting-without-night-on-call).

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
the title is flagged for a librarian. A deletion that cascades from an external feed would break the loans in
`lending` that refer to those copies. Loans and their links to patrons live only in `lending`; `catalogue` holds no
loan reference or patron key.

### Local titles

A donation or a local pamphlet may be missing from the union catalogue but must still be lendable. A librarian then
creates a *local title*, identified by its ISBN and flagged as local. When a union record for it appears, the union
record replaces the local title, matched by ISBN or by a librarian, and every copy moves to the union title.

## Copy state history without patron data

Librarians and operations must be able to explain where a copy went, without `catalogue` learning who borrowed it.
`catalogue` therefore logs every copy state change with the barcode, the cause and the actor, and it traces every
state change that `lending` requests. The history of any copy within the log retention period can be reconstructed
from these logs. Where log retention is shorter than a copy's life, the older history comes from `catalogue`'s own
records.

The logs, traces and metrics of `catalogue` carry no patron data: no card number, patron id, name or loan id. A trace
of a checkout is where a card number would most easily slip in, as extra data attached to the trace or passed on from
`lending` with the request, so the rule covers traces as much as logs.

The actor is never the patron or their card:

| **Change**                                                     | **Actor**                                     |
| :------------------------------------------------------------- | :-------------------------------------------- |
| Checkout or return at the desk                                 | `lending`, with the staff account at the desk |
| Self-checkout in the portal                                    | `lending`                                     |
| Any change by a librarian (repair, loss, withdrawal, on shelf) | The librarian's staff account                 |

A test checkout and return with a known card number shows the rule holds: afterwards, that card number and any patron
id appear nowhere in `catalogue`'s logs, traces, metric labels or stored data.

How long `catalogue` keeps its logs and its own state history is still open in
[issue #6](https://github.com/MrMatAP/ai-assisted-architecture-example/issues/6). The period matters for privacy too,
because copy state changes with barcode and time could be joined with `lending`'s loans to rebuild what a patron read.

> **Learn more**
> The decisions behind this page are architecture decision record (ADR) 3,
> [Library cards of four kinds, owned by membership, decide who may borrow](../adr/0003-library-cards-of-four-kinds-owned-by-membership-decide-who-may-borrow.md),
> and ADR-5,
> [The catalogue owns titles, copies and their states](../adr/0005-the-catalogue-owns-titles-copies-and-their-states.md),
> with its rejected alternatives. The exact terms are in the [glossary](../../GLOSSARY.md).

## Related pages

- See [Context and scope](03-context-and-scope.md) for the city resident register and its move-out file, and the
  regional union catalogue
- See [Building block view](05-building-block-view.md) for card kinds and states, and for the `catalogue` component
  that applies the rules on titles and copies
- See [Quality requirements](10-quality-requirements.md) for how these rules are tested
- See [Risks and technical debt](11-risks-and-technical-debt.md) for what remains open
