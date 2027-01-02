---
id: ADR-9
date: 2027-01-01
issue: 9
author: MrMatAP
claimed_by: MrMatAP
contributors: [imfeldma-machine, { name: Olu, via: imfeldma-machine }]
dissent: [Olu]
introduces: [city-mail-relay, notifier-uses-membership, notifier-sends-messages-through-city-mail-relay]
changes: [notifier, membership, lending, lending-publishes-loan-events-to-notifier]
removes: []
concerns: [patron-portal, patron]
---

# Reminders reveal no reading history and their delivery records are erased on fixed periods

Lending publishes reminder events and notifier delivers them, but no decision says through which channels, what a message may reveal, who receives it for a child or school card, or what notifier may keep. E-mail travels in clear text and letters are opened at home, so a reminder that names a title would disclose what a patron reads.

1. `notifier` delivers by e-mail and by letter only: e-mail when the card holds an address, a letter otherwise. The desk records the choice at sign-up and the patron can change it in `patron-portal`. Both need nothing beyond what `membership` already holds.
2. There is no SMS, and any later channel needs its own decision that names the data it adds. SMS would add a phone number we do not collect.
3. A message names the due date and the number of items, never a title or author, and points to `patron-portal` for the list; the same holds for an e-mail subject line and the outside of a letter's envelope. E-mail travels in clear text and letters are opened by others at home, so a message must not reveal what someone reads.
4. For a child card the guardian receives every reminder; the child receives none, and `notifier` is never given a child's own contact data. The guardian is liable (#3 point 5).
5. For an institutional card the responsible teacher named on the card is reminded, at the school's address on the card.
6. A patron may opt out of the "due in 3 days" reminder only, by a flag on the card that `membership` owns, so it is erased with the card (ADR-6 point 4). Service messages cannot be opted out of, and the contact data is never used for marketing or newsletters.
7. `notifier` keeps no copy of contact data: it asks `membership` for the address or postal address at send time and holds it only in the outbound message until it is accepted. Its stores hold the delivery record and nothing that names or locates a patron.
8. An accepted delivery record is erased 30 days after the outcome. A bounced or failed record is erased 7 days after its desk worklist entry is closed, or, while the entry is still open, 60 days after the outcome, and 90 days for an institutional card. 30 days answers disputes raised against the relay's own 30-day logs, and a handled case needs no evidence; 5 of about 40 disputes last year came between 46 and 90 days, so the longer period goes where the delay is built in (schools after holidays) and not to every card. Olu's dissent is recorded under Considered Options.
9. The desk worklist reminds the desk in week 6 about every open "address bounced" entry, so that a case is handled or consciously left open before the cap, and not left to expire unnoticed.
10. A nightly erasure run of `notifier` erases what fell due under point 8 and writes each erasure to an erasure journal like those of ADR-6 point 18, holding no values. A pending message of a card that closes is erased with the card within 30 days. A late erasure here is a breach like any other (ADR-6 point 24).
11. The delivery record is the guard against duplicates: `notifier` refuses a second message for the same event key, even after a restore. The delivery record is replayed after a restore like the erasure journal, and the replay is a step of the restore runbook.
12. The delivery record is kept for one purpose, investigating a reported failure, and only Library operations can read it.
13. Anonymous counts (sent, bounced, failed per channel per night) are kept 13 months and hold no event key and no card. They answer "did the night run", where the delivery record answers one patron's case.
14. `notifier` logs event key, channel and outcome only, one line per reminder, never an address, a name or a message body; bounce details from a provider that contain an address are dropped before logging. Application logs live 30 days (ADR-6 point 15).
15. If a mail or print provider delivers on our behalf it is a processor that sees addresses and names. It needs a processing agreement before hand-off and keeps nothing beyond its own delivery logs, for at most 30 days. If the city's relay is the provider the city is the processor and the agreement is with the city.
16. The one e-mail or letter of the move-out notice (#3 point 11) goes through `notifier` with the same rules, so that no second path for contact data exists.
17. The city's existing mail relay sends the e-mail and one daily letter batch goes out with a cut-off at 06:00, so the 07:00 morning check can see whether it went out. The library runs no mail servers.
18. A delivery failed when the relay reports a bounce or a rejection, or when there is no accepted answer within 24 hours. `notifier` retries for 24 hours, then puts the card on the desk worklist with outcome "address bounced" and no address in the entry; the desk asks for a new address or switches the patron to letter.
19. When `notifier` is down, `lending` keeps its ordered outbox (#4 point 22) and reminders go late, not never. A "due in 3 days" reminder is sent only up to its due date; overdue reminders are always sent. A missed night is caught up without a manual step, rate-limited so that it does not swamp the city relay.
20. Requirement: a card that opted out receives no "due in 3 days" message and still receives every overdue reminder; success when a test shows both.
21. Requirement: `notifier` holds no contact data and no reading history; success when a search of its stores 1 day after sending finds no address, postal address, name, title or barcode, only event keys, channels, times and outcomes.
22. Requirement: delivery records and pending messages are erased on time; success when a test record past its date is gone within 3 days, a test accepted record is gone 31 days after its outcome, a test record with outcome bounced and an open worklist entry is gone 1 day after its cap (61 days; 91 days for an institutional card), a restore replays the journal and the delivery record, and a search of the `notifier` stores finds no address, name, title or barcode.
23. Requirement: `notifier` logs carry no personal data; success when a search of 30 days of `notifier` logs finds no address, name or message body.
24. Requirement: no processing by a provider without an agreement, and no personal data left at the provider; success when no address or name is found at the provider 31 days after sending.
25. Requirement: signals. `notifier` emits one log line per reminder, metrics for sent, bounced and failed by channel, the age of the oldest undelivered message and the last successful run, and a trace from `lending` to the provider; success when the morning check can tell from metrics alone whether last night's reminders went out.
26. Requirement: incident handling. An alert reaches Library operations when messages are older than 6 hours undelivered or bounces exceed 5% of a night; it waits for the 07:00 morning check (no night on-call), and the Head of library operations hears of an outage longer than a day; success when a test message held undelivered for 6 hours and a test night with 6% bounces each raise the alert.
27. Requirement: capacity. `notifier` plans for 4,000 reminders a night and up to 15,000 within 30 minutes and catches a missed night up without a manual step; success when a load test of 15,000 reminders finishes within 30 minutes and a skipped night is caught up by the next run.

## Considered Options

- SMS as a channel: rejected because it needs a phone number the library does not collect.
- Titles in the reminder: rejected because e-mail travels in clear text and letters are opened by others at home.
- Opt-out of every reminder: rejected because the day-14 reminder announces a suspension and the patron must be told first.
- `notifier` keeping a copy of contact data: rejected because a second store of addresses would need its own erasure and could drift from `membership`.
- A flat 30 days for every delivery record (Priya's first position): rejected because a failed reminder is often reported after the relay's own logs are gone.
- 90 days for every bounced or failed record with an open entry (Olu's position): rejected because it keeps a record of who was reminded about which loan for about 5 cases a year on no reason specific to the card.
- 45 days as the cap for an open entry: rejected because 5 of 40 disputes last year came later, and institutional cards are foreseeably among them.
- Held by Olu (operations): 90 days for every bounced or failed record whose worklist entry is still open, because 5 of 40 disputes last year came between 46 and 90 days, from letters lost over the summer closure and institutional cards noticed after school holidays, and a shorter cap ends such cases in "we cannot tell". Settled by the lead architect: 60 days, and 90 days for institutional cards only, because the late institutional cases are foreseeable while a long default for every card keeps a quarter of a year of patron data for about one case in eight; reopened if the desk shows closure-related disputes regularly arriving after day 60.
