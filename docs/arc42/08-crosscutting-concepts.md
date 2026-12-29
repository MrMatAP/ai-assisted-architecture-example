<!-- arc42 §8 Crosscutting Concepts: Overall principles and solution ideas relevant across several parts of the system. Controls and discipline labels follow from the model. -->

# Crosscutting concepts

This page is for library staff, engineers and the city's privacy and operations people. After reading it, you know
what `membership` keeps of the checks that decide who may borrow, how patrons, children and librarians sign in and
which cards each reaches, how logs explain a block or a failed sign-in without holding personal data, how long patron
data is kept and how it is erased, and who may see a patron's reading history.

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
it or the card closes. What is kept of a closed card and of a guardian link is described under
[Privacy and data retention](#privacy-and-data-retention).

> **Learn more**
> The decision behind this section is architecture decision record (ADR) 3,
> [Library cards of four kinds, owned by membership, decide who may borrow](../adr/0003-library-cards-of-four-kinds-owned-by-membership-decide-who-may-borrow.md).

## Authentication and identity

A teacher who lives outside the city opens the patron portal. She signs in with a guest account at the city identity
provider, and the portal shows her own commuter card and her school's institutional card. She never chose a library
password, and the library learned only her subject identifier, display name and e-mail address. Her guest account
rests on an assumption the city has still to confirm in writing (ADR-7, point 2); see
[Risks and technical debt](11-risks-and-technical-debt.md#commuters-can-sign-in-only-if-the-city-issues-guest-accounts).

The principle behind it: the library keeps no passwords for adult patrons. Each group signs in where its accounts
already live, and `membership` decides which cards a signed-in person may act on (ADR-7).

| **Who** | **Signs In With** | **Into** |
| --- | --- | --- |
| Adult patron, guardian, responsible teacher | Their city identity at the city identity provider | `patron-portal` |
| Child under 16 | A guardian-linked account (username and personal identification number, PIN) held by `membership` | `patron-portal` |
| Librarian | Their staff account in the library staff directory | The desk tooling |

### City identity

A city identity is a person's account at the city identity provider: a resident account, or a guest account the city
issues to anyone with a verified e-mail address. Commuters and teachers who live elsewhere use a guest account. That
the city issues guest accounts to non-residents at no cost and without a residency check is an assumption still to be
confirmed in writing (ADR-7, point 2); see
[Risks and technical debt](11-risks-and-technical-debt.md#commuters-can-sign-in-only-if-the-city-issues-guest-accounts).
`patron-portal` signs them in with OpenID Connect, using the authorization code flow with Proof Key for Code Exchange
(PKCE), and keeps no passwords for adults. Building library passwords was rejected because the city already runs and
secures these accounts, and the library would have to secure and reset passwords itself.

### Minimal claims

From the city identity provider the library takes only three things: the subject identifier, the display name and the
verified e-mail address. The subject identifier is the provider's identifier for the person's account. Nothing else is needed to link and greet the patron, and less data is less to protect.

### Which cards a person reaches

A signed-in person reaches a card in one of two ways:

- **Through a card link.** A card link pairs one city identity's subject identifier with exactly one library card
  number, held by `membership`. One identity per card and one card per identity keeps "who is this patron"
  unambiguous.
- **By being named on the card.** A guardian reaches each child card they co-sign, and a responsible teacher reaches
  their school's institutional card, because `membership` names them on it. They never get a second card link, so a
  teacher who also holds a resident card still has one card link.

A guardian sees a child card's open loans and fees, because they are liable for them, and no returned loans: they need
what they answer for, not the child's reading history. On the day the child card becomes an adult card, the guardian
loses all access to it.

### Linking a card safely

Card numbers and birth dates are easy to come by, and a wrong link exposes a patron's reading history. Linking is
therefore limited and never silent:

- A card link is made at the first sign-in only when the card number and date of birth match an active card with an
  e-mail address on record. Other cards link at the desk.
- After 5 failed attempts within 24 hours, per city identity or per card, the card links only at the desk.
- Every new card link sends a notice to the e-mail address on the card, with the date and time and how to report a
  link the patron did not make. The desk removes a reported link the same day.

Linking by e-mail address was rejected because e-mail addresses change and are not on every card. A notice by letter
for cards without an e-mail address was rejected because it would arrive days after the link.

### Guardian-linked accounts

The city identity provider issues no accounts to anyone under 16, yet children want to see and renew their own loans.
A guardian-linked account fills this gap: a username and a 6-digit PIN, created and
revoked by the child's guardian and held by `membership`, which stores the PIN only as a salted hash.

- The child may view loans, renew and search, but never change personal data or link cards; the guardian stays in
  charge of the card
- While the child card is suspended, the account can still sign in but only reads, so the child can still see what is
  due and return it
- Five wrong PINs lock the account for 15 minutes, and only the guardian or the desk resets the PIN, so a 6-digit PIN
  cannot be guessed by trying
- The account closes on the day the child card becomes an adult card, and the teenager then links their own city
  identity

### Librarians

Librarians sign in to the desk tooling with the library staff directory over OpenID Connect, never with a city
identity, and their role comes from their directory groups. Staff accounts and the process for staff who leave already
live in the directory.

### Sessions

A portal session ends after 30 minutes idle or 8 hours in total. On the library's public terminals it ends after 5
minutes idle, because strangers share them.

> **Learn more**
> [ADR-7: Patrons sign in with their city identity, children with a guardian-linked PIN, librarians with the staff directory](../adr/0007-patrons-sign-in-with-their-city-identity-children-with-a-guardian-linked-pin-librarians-with-the-staff-directory.md)
> gives each rule with its reason and the options that were rejected.

## Logging and observability without personal data

When a patron disputes a block or asks "why can't I sign in", Library operations needs to explain it from the logs
alone, without seeing personal data.

`membership`:

- Logs every state change of a card with its cause, the actor and the card number, and no other personal data
- Emits metrics for active cards by kind, suspensions, register-check failures and the age of the last move-out file
- Traces every eligibility check

`patron-portal`:

- Logs every sign-in, failure, card link, lock and link notice with a hash of the subject identifier or the card
  number, never a name or e-mail address
- Emits metrics for sign-ins, failures by cause, refused link attempts, provider latency and locked accounts
- Traces each sign-in through to `membership`

Application logs are kept 30 days, so a block, a sign-in or a card link is explained from logs alone within that time;
older disputes are explained from the retained records (see [Retention periods](#retention-periods)). The alerts built
on these metrics are described in [Quality requirements](10-quality-requirements.md#alerting-without-night-on-call),
and the sign-in alert in
[Patrons learn of a provider outage from the library](10-quality-requirements.md#patrons-learn-of-a-provider-outage-from-the-library).

> **Learn more**
> The logging rules come from
> [ADR-3](../adr/0003-library-cards-of-four-kinds-owned-by-membership-decide-who-may-borrow.md) for `membership` and
> [ADR-7](../adr/0007-patrons-sign-in-with-their-city-identity-children-with-a-guardian-linked-pin-librarians-with-the-staff-directory.md)
> for `patron-portal`; the 30-day retention comes from
> [ADR-6](../adr/0006-patron-data-is-kept-for-fixed-periods-and-erased-nightly.md).

## Privacy and data retention

`membership`, `lending`, `patron-portal` and their logs hold who our patrons are and what they read. The library keeps
only what serves a purpose it can name, for as long as that purpose lasts, and erases the rest in nightly runs that need
no desk or operations work; Library operations checks at the morning check, its check at 07:00 each morning, that they
succeeded (ADR-6).

### Retention periods

Take a book returned on 1 March. Until 31 March the loan still carries the card number, so a librarian can settle an
"I returned that" question. On 31 March `lending` erases the card number, and the loan becomes an anonymised loan: it
keeps only copy, branches, channel and the checkout and return month for statistics. A month, unlike an exact day,
cannot point at one person in a small branch. If a charge on that loan is still open, the card number goes on the day
the charge is paid or cancelled instead.

The same idea, a fixed period tied to a purpose, applies to all patron data:

| **Data** | **Kept** | **ADR-6 Point** |
|:--|:--|--:|
| Returned loan with card number (reading history) | 30 days after return, or until its open charge is paid or cancelled | 1 |
| Lost or presumed-lost loan with card number | 1 year after it became lost, whatever its charge state | 2 |
| Opted-in history in `patron-portal` | Until the patron opts out; then erased the same day | 3 |
| Name, date of birth, contact details, register-check result, commuter proof and state history of a closed card | Up to 30 days after closure | 4 |
| Tombstone of a closed card: the few fields kept after closure (card number, kind, closure date, closure reason) | 2 years after closure | 4 |
| State history entry of an open card | 2 years | 5 |
| Register-check result and commuter proof | Latest only, replaced at renewal, never beyond the card | 6 |
| Guardian link | Until the child card becomes an adult card or is closed | 7 |
| Card link | Until the card is closed or relinked | 8 |
| Guardian-linked account | Until it is revoked or closed | 8 |
| *Unchecked* marker and re-check result | 30 days after the re-check | 9 |
| Note on a manual suspension | Until the suspension is lifted | 10 |
| Application logs | 30 days | 12 |
| Audit log of reading-history look-ups | 1 year | 12 |
| Erasure journal entries | 35 days | 18 |
| Backups | 35 days | 20 |

A few rules shape these periods:

- A patron opting in to keep their own history makes an active choice in `patron-portal`. It is never pre-ticked and
  never offered on a child card or a guardian-linked account.
- The tombstone takes its closure reason from a fixed list (patron's request, left the register, expired). The card
  number is never reissued, so a late dispute can still be matched to the card.
- A manual suspension takes its reason from a fixed list (dispute, damaged card, suspected misuse, other), which stays
  in the card's state history. Its optional note is erased when the suspension is lifted and never written to a log,
  so free text about a patron does not outlive its purpose.

Disputes older than the 30 days of application logs are explained from the retained records: the card's state history,
the loan record and the charge by its loan id in `city-payment-service`. Where another decision promises that a case
can be explained from logs alone, that promise holds within the 30 days.

### Nightly erasure runs

`lending` and `membership` each run one erasure run a night. The run erases and anonymises the records that have reached
their date under ADR-6 points 1 to 10, writes each erasure to the erasure journal, and removes journal entries older
than 35 days. The erasure journal holds only record id, rule and date erased, never the erased values.

Logs and backups fall outside the erasure runs. Application logs and the audit log are deleted from every log store and
its copies when their own period ends (point 12), and backups expire after 35 days (point 20).

The night runs in a fixed order:

1. The overdue run
2. The erasure runs of `lending` and `membership`
3. The nightly backup, which starts once both erasure runs have finished, or at 05:00 at the latest

A second run on the same night leaves every record and the journal unchanged, so a run can be repeated safely. A missed
night is caught up by the next run without a manual step.

### Backups and restores

Backups run nightly, are encrypted and are kept 35 days. The erasure journal is backed up on the same schedule and is
never copied into application logs.

After every restore, the erasure journal is replayed and both erasure runs follow at once, before the desk tooling
reopens. Because the runs erase again whatever is past its date, no restore brings an erased record back, not even
from a backup forced at 05:00 whose journal lacks that night's last erasures. A record leaves the live stores on its
due date and the backups at most 35 days later, when the last backup holding it expires. The journal replay and the
runs make a restore take up to 15 minutes longer.

The [move-out file](#the-move-out-file) is kept out of backups so that its 7-day deletion holds in backups too: no
backup ever holds a non-patron from it. It lands in a staging area excluded from the backup, and only the result of the
matching ("left the register on <date>") enters the backed-up card records. A file lost before matching is requested
again from the register.

### Who sees reading history

Each channel shows a patron's data to a different person, under different conditions:

- **Patron in `patron-portal`:** sees their card record, open loans, open charges and, if opted in, their own history
- **Guardian in `patron-portal`:** sees the open loans and fees of each child card they co-sign, never its returned
  loans, and nothing of it once it becomes an adult card (ADR-7)
- **Librarian at the desk:** sees a card's current loans only (open loans, unchecked loans, open charges), after
  scanning or typing its number
- **Librarian with the patron present:** sees the card's reading history only while the patron stands at the desk and
  asks, after recording "patron present" in the desk tooling. This never includes an opted-in history, and the view
  ends when the card is closed in the desk tooling or after 5 minutes without activity.
- **Hotline:** never records "patron present" and never sees reading history; callers are pointed to `patron-portal` or
  the desk

Any other request from a patron for their data is answered by the desk within 30 days. It includes the audit entries
on their card: when and where their reading history was opened at the desk (branch and time, not the librarian's
name).

### Audit log

Every card look-up goes to the application log. Every reading-history look-up goes to the audit log with librarian,
branch, card number and time, never which loans were viewed, so the audit log does not become a second reading
history. Only the privacy expert and the Head of library operations read the audit log, and each read is itself
audited.

> **Learn more**
> [ADR-6: Patron data is kept for fixed periods and erased nightly](../adr/0006-patron-data-is-kept-for-fixed-periods-and-erased-nightly.md)
> gives every rule with its reason and the options that were rejected.

## Related pages

- See [Context and scope](03-context-and-scope.md) for the city resident register, the city identity provider and the
  library staff directory
- See [Building block view](05-building-block-view.md) for card kinds and states, and what `patron-portal` shows
- See [Runtime view](06-runtime-view.md) for sign-in, card linking and a provider outage step by step
- See [Quality requirements](10-quality-requirements.md) for how these rules are tested, including sign-in, erasure,
  restore and desk access
- See [Risks and technical debt](11-risks-and-technical-debt.md) for what can still go wrong with sign-in, late
  erasures and forced backups
