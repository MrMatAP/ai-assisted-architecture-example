<!-- arc42 §11 Risks and Technical Debt: Known technical risks and technical debt, ordered by priority. Open deferrals follow from docs/deferrals.yml. -->

# Risks and Technical Debt

This section is for architects and Library operations. After reading it you know which risks the decisions so far
carry, what already limits them, and what is still open. Open deferrals, when there are any, are generated from
`docs/deferrals.yml`.

## Copies exist only in the catalogue

The library's copies, with their barcodes, home branches, shelf marks (where a copy stands on the shelves) and states,
exist only in `catalogue`. The regional union catalogue holds titles but no copies, so losing `catalogue`'s data cannot
be repaired by a fresh import. `catalogue` needs backups of its own.

**Open:** no decision yet sets how often `catalogue` is backed up or how quickly it must be restored. Backups with
regular restore tests are proposed in
[issue #6](https://github.com/MrMatAP/ai-assisted-architecture-example/issues/6), which is still open.

## The regional union catalogue is outside our control

Every title except local titles comes from the union catalogue. It can be unavailable, deliver an incomplete run, or
drop and merge many records at once. Several measures limit the effect:

- Each nightly import applies completely or not at all, so a failed run leaves the previous titles in place
- A failed import never blocks a checkout or a return
- An import never deletes a copy; a title that an import drops or merges keeps its copies and is flagged for a
  librarian
- Library operations are alerted when the last successful import is more than 36 hours old or one import flags more
  than 1 % of titles

What remains: a wrong imported field stays wrong in Library lending until the union catalogue corrects it, because
imported fields are never edited locally. A large import change also creates work for librarians, who resolve the
flagged titles.

## Copy history can outlive the logs

The state history of a copy is reconstructed from logs. Where log retention is shorter than a copy's life, the older
history comes from `catalogue`'s own records instead.

**Open:** the log retention period and what `catalogue` keeps as its own state history are not yet decided. A log
retention period is proposed in
[issue #6](https://github.com/MrMatAP/ai-assisted-architecture-example/issues/6), which is still open.

## Returns at another branch are undecided

Each copy has exactly one home branch, and there is no state for a copy that is between branches. Whether a copy can
be returned at a branch other than its home branch, and whether an *in transit* state is needed for that, is open in
[issue #4](https://github.com/MrMatAP/ai-assisted-architecture-example/issues/4), "How is a loan recorded and
returned?".

> **Learn more**
> See the Consequences of
> [ADR-5](../adr/0005-the-catalogue-owns-titles-copies-and-their-states.md) for the source of these risks.

## Related sections

- See [Quality Requirements](10-quality-requirements.md) for the alerting and observability targets
- See [Context and Scope](03-context-and-scope.md) for the role of the regional union catalogue
- See [Crosscutting Concepts](08-crosscutting-concepts.md#one-owner-for-copy-state) for the current copy states
