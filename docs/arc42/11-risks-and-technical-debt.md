<!-- arc42 §11 Risks and Technical Debt: Known technical risks and technical debt, ordered by priority. Open deferrals follow from docs/deferrals.yml. -->

# Risks and Technical Debt

This section is for architects, Library operations and the privacy expert. It names the known risks, what keeps each in
check, and who acts when it happens.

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

## Technical debt

None recorded.

> **Learn more**
> [ADR-6: Patron data is kept for fixed periods and erased nightly](../adr/0006-patron-data-is-kept-for-fixed-periods-and-erased-nightly.md)
> explains why the backup does not wait for the erasure runs however late they are.
> [ADR-7: Patrons sign in with their city identity, children with a guardian-linked PIN, librarians with the staff directory](../adr/0007-patrons-sign-in-with-their-city-identity-children-with-a-guardian-linked-pin-librarians-with-the-staff-directory.md)
> explains why sign-in relies on the city identity provider and how card linking is guarded.

## Related pages

- See [Crosscutting Concepts](08-crosscutting-concepts.md#backups-and-restores) for how backups and restores handle
  erased records.
- See [Crosscutting Concepts](08-crosscutting-concepts.md#authentication-and-identity) for how patrons, children and
  librarians sign in.
- See [Quality Requirements](10-quality-requirements.md#late-erasures-are-caught-and-escalated) for the tests behind
  the erasure alerts.
- See [Quality Requirements](10-quality-requirements.md#sign-in) for the tests behind the sign-in alert and card-link
  limits.
