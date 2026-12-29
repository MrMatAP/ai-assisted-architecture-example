# 11. Risks and Technical Debt

<!-- arc42 §11 Risks and Technical Debt: Known technical risks and technical debt, ordered by priority. Open deferrals follow from docs/deferrals.yml. -->

# Risks and Technical Debt

This section is for architects, Library operations and the privacy expert. It names the known risks, what keeps each in
check, who acts when it happens, and what is still open. Open deferrals, when there are any, are generated from
`docs/deferrals.yml`.

## Risks

### A late erasure may be a privacy breach

A record kept past its erasure date breaks the retention rules. There is no night on-call, so a failed or late run is
first seen at the morning check, Library operations' check at 07:00.

What keeps it in check (ADR-6, point 24):

1. An alert reaches Library operations when an erasure run fails or has not finished by 06:00, or when a record is past
   its erasure date
2. At 1 day past, the morning check re-runs the job and opens an operations ticket
3. At 3 days past, or after two failed runs in a row, Library operations tells the privacy expert the same day
4. The privacy expert decides whether it is a breach

A late erasure counts as a possible breach, but one night late is not an emergency.

### A backup forced at 05:00 lacks that night's journal entries

The nightly backup waits for both erasure runs, but starts at 05:00 at the latest so that a backup exists before the
branches open. If a run is still going at 05:00, the backup holds records whose erasure journal entries only the next
night's backup carries.

What keeps it in check (ADR-6, points 20, 24 and 25):

- A restore is always followed at once by both erasure runs, which erase again whatever is past its date, so a restore
  from such a backup still does not bring erased records back
- An alert reaches Library operations when the backup starts at 05:00 while an erasure run is still going
- Erasure runs are load-tested to finish a three-night backlog within 15 minutes, and the morning check is warned when a
  run takes more than 10 minutes

### Patron sign-in depends on the city identity provider

Adult patrons, guardians and responsible teachers can sign in to `patron-portal` only through the city identity
provider, which the library does not run or control. While it is down, they cannot see or renew their loans online.

What keeps it in check (ADR-7, points 15 and 20):

- `patron-portal` keeps offering catalogue search without sign-in, children keep signing in with their guardian-linked
  accounts, and the desk is unaffected because librarians sign in with the library staff directory
- An alert fires when more than 20% of sign-ins fail for 5 minutes or the provider does not answer for 2 minutes, and
  the portal banner comes on automatically, within 10 minutes of an outage at any hour
- Library operations raises a ticket with the city's identity service desk at once during staffed hours (07:00–19:00),
  and at the morning check otherwise

The library can tell patrons of an outage, but cannot shorten it.

### Commuters can sign in only if the city issues guest accounts

Commuters and teachers who live outside the city have no resident account with the city. ADR-7 assumes that the city
issues guest accounts to non-residents with a verified e-mail address, at no cost and without a residency check. This
is not yet confirmed.

What keeps it in check (ADR-7, point 2):

- The assumption is to be confirmed in writing with the city identity service, and hand-off of `patron-portal` waits
  for that confirmation
- If the city does not confirm it, a new issue decides how commuters sign in

If the city does not confirm it, commuters (about 8% of today's cardholders) and responsible teachers who live outside
the city have no way to sign in to the portal until the new issue is decided.

### A card is linked by someone else

A card link rests on the card number and date of birth, which are easy to come by. A wrong link would show a stranger
the patron's loans and reading history.

What keeps it in check (ADR-7, points 3 to 5 and 17):

- A link is made only to an active card with an e-mail address on record; other cards link at the desk
- After 5 failed attempts within 24 hours, per city identity or per card, the card links only at the desk
- Every new card link sends a notice to the e-mail address on the card within 5 minutes, and the desk removes a
  reported link the same day

Cards without an e-mail address, and cards locked after failed attempts, add desk work at first.

### Copies exist only in the catalogue

The library's copies, with their barcodes, home branches, shelf marks (where a copy stands on the shelves) and states,
exist only in `catalogue`. The regional union catalogue holds titles but no copies, so losing `catalogue`'s data cannot
be repaired by a fresh import. `catalogue` needs backups of its own.

**Open:** ADR-6 sets the nightly backups and quarterly restore tests for patron data, but no decision yet says how often
`catalogue` is backed up or how quickly it must be restored.

### The regional union catalogue is outside our control

Every title except local titles comes from the union catalogue. It can be unavailable, deliver an incomplete run, or
drop and merge many records at once. Several measures limit the effect:

- Each nightly import applies completely or not at all, so a failed run leaves the previous titles in place
- A failed import never blocks a checkout or a return
- An import never deletes a copy; a title that an import drops or merges keeps its copies and is flagged for a
  librarian
- Library operations are alerted when the last successful import is more than 36 hours old or one import flags more
  than 1% of titles

What remains: a wrong imported field stays wrong in Library lending until the union catalogue corrects it, because
imported fields are never edited locally. A large import change also creates work for librarians, who resolve the
flagged titles.

### Copy history can outlive the logs

The state history of a copy is reconstructed from logs, which are kept 30 days (ADR-6, point 12). Older history comes
from `catalogue`'s own records instead.

**Open:** how long `catalogue` keeps its own state history is not yet decided. Copy state changes with barcode and time
could be joined with `lending`'s loans to rebuild what a patron read, so the period needs the privacy expert.

### Returns at another branch are undecided

Each copy has exactly one home branch, and there is no state for a copy that is between branches. Whether a copy can
be returned at a branch other than its home branch, and whether an *in transit* state is needed for that, is open in
[issue #4](https://github.com/MrMatAP/ai-assisted-architecture-example/issues/4), "How is a loan recorded and
returned?".

## Technical debt

None recorded.

> **Learn more**
> [ADR-6: Patron data is kept for fixed periods and erased nightly](../adr/0006-patron-data-is-kept-for-fixed-periods-and-erased-nightly.md)
> explains why the backup does not wait for the erasure runs however late they are.
> [ADR-7: Patrons sign in with their city identity, children with a guardian-linked PIN, librarians with the staff directory](../adr/0007-patrons-sign-in-with-their-city-identity-children-with-a-guardian-linked-pin-librarians-with-the-staff-directory.md)
> explains why sign-in relies on the city identity provider and how card linking is guarded. The Consequences of
> [ADR-5](../adr/0005-the-catalogue-owns-titles-copies-and-their-states.md) are the source of the risks about copies
> and the union catalogue.

## Related pages

- See [Crosscutting Concepts](08-crosscutting-concepts.md#backups-and-restores) for how backups and restores handle
  erased records, and [the current copy states](08-crosscutting-concepts.md#one-owner-for-copy-state)
- See [Crosscutting Concepts](08-crosscutting-concepts.md#authentication-and-identity) for how patrons, children and
  librarians sign in
- See [Quality Requirements](10-quality-requirements.md#late-erasures-are-caught-and-escalated) for the tests behind
  the erasure alerts, and the alerting and observability targets of `catalogue`
- See [Quality Requirements](10-quality-requirements.md#sign-in) for the tests behind the sign-in alert and card-link
  limits
- See [Context and Scope](03-context-and-scope.md) for the role of the regional union catalogue

| Finding | Issue | Reason |
|---|---|---|
| `AIA-E006 ADR-3 lending` | #4 | ADR-3 concerns lending, which only asks membership whether a patron may borrow now; lending itself is introduced by the decision on #4. |
| `AIA-E006 ADR-6 lending` | #4 | ADR-6 changes lending's retention of returned loans and its nightly erasure run; lending itself, and its spec that will carry these requirements, is introduced by the decision on #4. |
| `AIA-E006 ADR-6 city-payment-service` | #4 | ADR-6 only relies on charges staying traceable by loan id in city-payment-service; the external system is introduced by the decision on #4. |

[← Quality Requirements](10-quality-requirements.md) · [Contents](../index.md) · [Glossary →](12-glossary.md)

---

*Architecture v1.0.10. Generated from the sources; do not edit.*
