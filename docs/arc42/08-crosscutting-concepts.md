<!-- arc42 §8 Crosscutting Concepts: Overall principles and solution ideas relevant across several parts of the system. Controls and discipline labels follow from the model. -->

# Crosscutting Concepts

This section is for architects, developers and operations engineers who build or run `membership`, `lending`,
`patron-portal` and `catalogue`. After reading it, you know how long patron data is kept, how it is erased, and who may
see a patron's reading history.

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

The move-out file is the nightly list from `city-resident-register` of residents who moved out. Residents in the file
who are not patrons must be deleted within 7 days (ADR-3); keeping the file out of backups means no backup ever holds
them. It lands in a staging area excluded from the
backup, and only the result of the matching ("left the register on <date>") enters the backed-up card records. A file
lost before matching is requested again from the register.

### Who sees reading history

Each channel shows a patron's data to a different person, under different conditions:

- **Patron in `patron-portal`:** sees their card record, open loans, open charges and, if opted in, their own history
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
card number and time, never which loans were viewed, so the audit log does not become a second reading history. Only
the privacy expert and the Head of library operations read the audit log, and each read is itself audited.

> **Learn more**
> [ADR-6: Patron data is kept for fixed periods and erased nightly](../adr/0006-patron-data-is-kept-for-fixed-periods-and-erased-nightly.md)
> gives every rule with its reason and the options that were rejected.

## Related pages

- See [Quality Requirements](10-quality-requirements.md) for the tests that prove erasure, restore and desk access work.
- See [Risks and Technical Debt](11-risks-and-technical-debt.md) for what can still go wrong with late erasures and
  forced backups.
