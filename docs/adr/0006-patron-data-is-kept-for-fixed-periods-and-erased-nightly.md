---
id: ADR-6
date: 2026-12-28
issue: 6
author: MrMatAP
claimed_by: MrMatAP
contributors: [imfeldma-machine, { name: Olu, via: imfeldma-machine }]
introduces: []
changes: [membership, lending, patron-portal]
removes: []
concerns: [catalogue, city-payment-service, city-resident-register, patron, librarian]
---

# Patron data is kept for fixed periods and erased nightly

Membership, lending, the patron portal and their logs hold who our patrons are and what they read. Without fixed retention periods this data would pile up into a reading history nobody asked for, in live stores and in backups alike. The library must keep only what serves a purpose it can name, for as long as that purpose lasts, and be able to show it.

1. `lending` erases the card number from a returned loan 30 days after return, or, while a charge on that loan is open, on the day the charge is paid or cancelled; the loan then becomes an *anonymised loan* that keeps copy, branches, channel and the checkout and return month only. 30 days settles "I returned that" disputes without keeping a reading history.
2. A lost or presumed-lost loan keeps its card number for 1 year after it became lost and is then anonymised whatever its charge state; the charge stays traceable through its loan id in `city-payment-service`. The 1-year window is the lost-copy window of #4.
3. A patron may opt in to keep their own reading history in `patron-portal` for as long as they like, by an active choice that is never pre-ticked, never offered on a child card or a guardian-linked account; opting out erases the history kept so far on the same day. Patrons want "what did I read last year", but it must never be the default.
4. On closure `membership` erases name, date of birth, contact details, register-check result, commuter proof and the card's state history within 30 days, and keeps a tombstone (card number, kind, closure date and a closure reason from the fixed list: patron's request, left the register, expired) for 2 years. The number is never reissued and a late dispute can still be matched, without free text about the patron.
5. While a card is open, each entry of its state history (state change, cause, actor) is kept 2 years and then erased. Disputes older than the 30-day application logs are explained from this history, the loan record and the charge by loan id.
6. Only the latest register-check result and commuter proof are kept, each replaced at renewal, and none outlives the card. This rests on #3 points 15 and 16, which keep the outcome of a check, never the evidence.
7. A guardian link is erased on the day the child card becomes an adult card or is closed; charges raised before then stay on the child card's number in `city-payment-service`. The guardian's liability ends with the child card.
8. A card link is erased when its card is closed or relinked, and a guardian-linked account (username and PIN hash) is erased on the day it is revoked or closed, with no grace period. Neither has a purpose once the link ends.
9. The *unchecked* marker of a loan and the result of its re-check are kept 30 days after the re-check, then dropped from the loan. The re-check settles the loan; the marker is only needed for disputes about it.
10. A manual suspension carries a reason from a fixed list (dispute, damaged card, suspected misuse, other) and an optional note; the note is erased when the suspension is lifted and never reaches a log, while the reason stays in the state history. Free text about a patron must not outlive its purpose.
11. A patron sees their card record, open loans, open charges and, if opted in, reading history in `patron-portal`; any other request for their data, including the audit entries on their card (branch and time, not the librarian's name), is answered by the desk within 30 days. Patrons have a right to know what we hold and who looked.
12. Application logs of `membership`, `lending`, `catalogue` and `patron-portal` are kept 30 days and the audit log of reading-history look-ups 1 year, each then deleted from every log store and its copies. Operations does not use older application logs, and the audit log must last long enough to answer a patron.
13. Every "explained from logs alone" success criterion in other decisions (#3 point 17, #4 point 24, ADR-7 point 19) holds within the 30-day application-log retention; older disputes are explained from the retained records (card state history, loan record, charge by loan id). Retention is stated once here so it changes in one place.
14. At the desk a librarian sees a card's current loans only (open loans, unchecked loans, open charges), and only after scanning or typing its number. The desk serves today's loans, not what a patron read.
15. A librarian sees a card's reading history at the desk only while the patron is present and asks, after recording "patron present" in the desk tooling; it covers only returned loans still carrying the card number (point 1), never an opted-in history, and ends when the card is closed in the desk tooling or after 5 minutes without activity. The patron at the desk is the consent, and an idle screen must not show the history to the next person.
16. The hotline never records "patron present" and never sees reading history; a caller is pointed to `patron-portal` or the desk. The patron is not present on the phone.
17. Every card look-up goes to the application log; every reading-history look-up goes to the audit log with librarian, branch, card number and time, never which loans were viewed. Only the privacy expert and the Head of library operations read the audit log, and each read is itself audited. The audit log records that history was opened, so it never becomes a second reading history.
18. `lending` and `membership` each run one nightly erasure run that erases and anonymises what fell due under points 1 to 10, writes each erasure to the *erasure journal* (record id, rule and date erased, never the erased values) and removes journal entries older than 35 days. Erasure has to happen without desk or operations work.
19. The nightly order is: overdue run, then the erasure runs of `lending` and `membership`, then the nightly backup, which starts once both erasure runs have finished or at 05:00 at the latest. Every backup then carries the journal entries for everything it no longer holds; a backup forced at 05:00 does not, which point 24 makes visible.
20. Backups run nightly, are encrypted and kept 35 days; the erasure journal is backed up on the same schedule and is replayed after every restore, followed at once by both erasure runs, and it is never copied into application logs. A record is erased from live stores on its due date and from backups when the last backup holding it expires, at most 35 days later; no restore can bring it back, not even from a backup forced at 05:00 whose journal lacks that night's last erasures, because the runs erase again whatever is past its date.
21. The nightly move-out file of `city-resident-register` is received into a staging area that is excluded from the nightly backup; only the result of the matching ("left the register on <date>") enters backed-up card records, and a file lost before matching is requested again from the register. This keeps the 7-day deletion of #3 point 15 true in backups as well, since no backup ever holds a non-patron from the file.
22. Requirement: a quarterly restore test runs the whole restore procedure of point 20, replaying the erasure journal and then both erasure runs; success when each test ends with the journal replayed, both runs finished and no erased record back in the restored copy. A backup never restored is a hope, not a backup.
23. Requirement: each erasure run writes one log line with run id, start and end time and counts per rule, no card numbers, and emits metrics for records erased per rule, records past their erasure date and not yet erased, the age of the oldest such record, run duration, when the last successful run finished and when the journal was last replayed; success when the morning check can tell from metrics alone whether last night's runs succeeded. Operations must see erasure health without opening logs.
24. Requirement: an alert reaches Library operations when an erasure run fails or has not finished by 06:00, when the nightly backup starts at 05:00 while an erasure run is still going, or when a record is past its erasure date, picked up at the 07:00 morning check (no night on-call); at 1 day past, the morning check re-runs the job and opens an operations ticket, and at 3 days past or after two failed runs in a row Library operations tells the privacy expert the same day, who decides whether it is a breach; success when a test record past its date is erased within 3 days, a second run on the same night leaves every record and the journal unchanged, a backup forced at 05:00 while a test erasure run is still going raises the alert, and a test record held 3 days past its date produces a notice to the privacy expert the same day. A late erasure is a privacy breach, but one night late is not an emergency, and a backup that did not wait holds records whose journal entries only the next night's backup carries.
25. Requirement: each erasure run handles about 4,000 erasures a night and up to 15,000 within 15 minutes, catches a missed night up without a manual step, and warns the morning check when a run takes more than 10 minutes; success when a load test over a three-night backlog of 45,000 finishes within 15 minutes, repeated whenever an erasure rule changes. The runs must fit before the backup.
26. Requirement: success when a desk session left idle for 5 minutes, and any hotline or desk session without a recorded "patron present", shows no returned loan, and when a test access request at the desk is answered completely within 30 days. These are the testable edges of points 11, 15 and 16.

## Considered Options

- 90-day application logs: rejected because operations does not use logs that old and 30 days holds less personal data.
- Never showing reading history at the desk: rejected because it would send patrons away with the very disputes the 30 days of point 1 exist to settle.
- Opted-in reading history on by default: rejected because keeping reading habits must be the patron's active choice.
- An erasure journal holding the erased values: rejected because it would itself be the data we erased.
- Backing up before the erasure runs: rejected because a restore would bring back that night's erasures.
- Holding the backup until the erasure runs finish, however late: rejected because a backup must exist before the branches open; a forced 05:00 backup raises the alert instead.
- Keeping the move-out file in backed-up storage: rejected because non-patrons would live on in backups for 35 days.
- Free-text closure reasons and suspension notes kept with the card: rejected because free text about a patron outlives its purpose.

## Consequences

- The library holds no reading history beyond 30 days after return unless a patron chose to keep it; loan statistics rest on anonymised loans only.
- Disputes older than 30 days are settled from the retained records, never from application logs.
- `lending` and `membership` each gain a nightly erasure run and an erasure journal; restores take up to 15 minutes longer because both runs follow the journal replay before the desk tooling reopens.
- Library operations owns the morning check of erasure health, and the privacy expert decides on breaches when an erasure is 3 days late.
