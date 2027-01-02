# Notifier

Delivers reminders to patrons from the loan events lending publishes, by e-mail or letter only; decides how a patron is reminded, while lending decides when. A message names a due date and a number of items, never a title. It keeps no contact data, asking membership for the address at send time, and holds only delivery records, erased on fixed periods.

[![Notifier](../../diagrams/element-notifier.svg)](../../diagrams/element-notifier.png)

## User stories
- As a patron, I want a reminder that says when my loans are due and never what I borrowed, so that a reminder in a shared mailbox reveals nothing about what I read. *From:* #9
- As a guardian, I want to receive the reminders for my child's loans, so that I can get the books back before a suspension. *From:* #9
- As a patron, I want to switch off the "due in 3 days" reminder, so that I am not nagged, while still being told before I am suspended. *From:* #9
- As a teacher responsible for an institutional card, I want the overdue reminders at the school's address, so that the class does not lose its borrowing rights unnoticed. *From:* #9
- As an operations engineer, I want to tell from metrics alone whether last night's reminders went out and why one failed, so that the morning check needs no search through patron data. *From:* #9

## Requirements
- **R-1** `notifier` delivers the reminders among the loan events `lending` publishes (due in 3 days, overdue on day 1, 7 and 14) and decides how a patron is reminded; `lending` decides when. An event it has already accepted, identified by loan id, event kind and due date, is not delivered twice, also not after a restore.
  - *Success:* a test event published twice produces one reminder, also when the delivery record was restored between the two.
  - *From:* ADR-4, ADR-9
- **R-2** A loan event from `lending` carries only the loan id, event kind, due date and card number, and `notifier` uses the card number only to find the recipient. A message, its subject line and the outside of a letter name the due date and the number of items, never a card number, barcode, title or author, and point to `patron-portal` for the list.
  - *Success:* a test reminder of each event kind, with its subject line and envelope, holds no card number, barcode, title or author, and a test event published to `notifier` carries no field beyond loan id, event kind, due date and card number.
  - *From:* ADR-4, ADR-9
- **R-3** A card that opted out of the "due in 3 days" reminder receives none and still receives every overdue reminder and the closing notice of the move-out grace period; an institutional card is reminded at the school's address, a child card's guardian receives every reminder and a child is never given a message.
  - *Success:* a test shows a card that opted out receives no "due in 3 days" message and every overdue reminder, and a test child card sends every reminder to its guardian and none to an address of the child.
  - *From:* ADR-9
- **R-4** `notifier` holds no contact data and no reading history: it asks `membership` for the address at send time and holds it only until the message is accepted.
  - *Success:* a search of its stores 1 day after sending finds no address, postal address, name, title or barcode, only event keys, channels, times and outcomes.
  - *From:* ADR-9
- **R-5** Delivery records and pending messages are erased on time: an accepted record 30 days after its outcome; a bounced or failed record 7 days after its desk worklist entry is closed, or 60 days after the outcome while the entry is open (90 days for an institutional card). A nightly run erases what fell due, writes each erasure to an erasure journal without values and catches a missed night up; after a restore the journal and the delivery record are replayed. The desk is reminded in week 6 of every open "address bounced" entry.
  - *Success:* a test record past its date is gone within 3 days, a test accepted record is gone 31 days after its outcome, a test record with outcome bounced and an open worklist entry is gone 1 day after its cap (61 days; 91 days for an institutional card), a restore replays the journal and the delivery record, and a search of the `notifier` stores finds no address, name, title or barcode.
  - *From:* ADR-9
- **R-6** `notifier` logs carry no personal data: one line per reminder with event key, channel and outcome, and bounce details that contain an address are dropped before logging.
  - *Success:* a search of 30 days of `notifier` logs finds no address, name or message body.
  - *From:* ADR-9
- **R-7** No provider processes messages without an agreement before hand-off, and none keeps personal data beyond its own delivery logs of at most 30 days.
  - *Success:* no address or name is found at the provider 31 days after sending.
  - *From:* ADR-9
- **R-8** `notifier` emits one log line per reminder, metrics for sent, bounced and failed by channel, the age of the oldest undelivered message and the last successful run, and a trace from `lending` to the provider. Anonymous counts per channel and night hold no event key and no card and are kept 13 months.
  - *Success:* the morning check can tell from metrics alone whether last night's reminders went out.
  - *From:* ADR-9
- **R-9** An alert reaches Library operations when messages are older than 6 hours undelivered or bounces exceed 5% of a night; it waits for the 07:00 morning check (no night on-call), and the Head of library operations hears of an outage longer than a day.
  - *Success:* a test message held undelivered for 6 hours and a test night with 6% bounces each raise the alert.
  - *From:* ADR-9
- **R-10** `notifier` plans for 4,000 reminders a night and up to 15,000 within 30 minutes, retries a failed delivery for 24 hours before it puts the card on the desk worklist without an address, and catches a missed night up without a manual step, rate-limited so that it does not swamp the city mail relay. A "due in 3 days" reminder is sent only up to its due date.
  - *Success:* a load test of 15,000 reminders finishes within 30 minutes and a skipped night is caught up by the next run.
  - *From:* ADR-9

## Notes
- The delivery record is read only by Library operations and only to investigate a reported failure (ADR-9 point 12).

## Flows

*Takes part in no flow yet.*

## Interfaces

*No interfaces in the model.*

## Boundary relationships

| Relationship | From | To | Protocol |
|---|---|---|---|
| Lending publishes the due-in-3-days and overdue day 1, 7 and 14 events, each keyed by loan id, event kind and due date and carrying only those and the card number, and the notifier delivers them as reminders with no card number, barcode or title. | Lending | Notifier | AMQP |
| Notifier hands e-mails to the relay as they fall due and one letter batch a day with a cut-off at 06:00. A message carries a due date and a number of items, never a title or author, also not in a subject line or on an envelope. The library requires that the relay keeps nothing beyond its own delivery logs, for at most 30 days; the city has not confirmed it. | Notifier | City mail relay | SMTP |
| At send time notifier asks membership for the recipient of a card's reminder (the guardian of a child card, the responsible teacher of an institutional card), the channel, the address or postal address and the due-in-3-days opt-out flag. It holds the answer only in the outbound message until it is accepted. | Notifier | Membership | HTTPS |

## Contracts

| Contract | Provider | Relationships | Realization |
|---|---|---|---|
| [city-mail-relay.md](../../../drafted/contracts/city-mail-relay/city-mail-relay.md) | City mail relay | notifier-sends-messages-through-city-mail-relay | *Not yet provided* |
| [loan-events.asyncapi.yaml](../../../drafted/contracts/lending/loan-events.asyncapi.yaml) | Lending | lending-publishes-loan-events-to-notifier | *Not yet provided* |
| [membership-api.openapi.yaml](../../../drafted/contracts/membership/membership-api.openapi.yaml) | Membership | notifier-uses-membership | *Not yet provided* |

## Controls and disciplines

*None.*

## Decisions

- [ADR-4](../../../drafted/adr/0004-lending-owns-loans-lent-for-21-days-and-returned-at-any-branch.md): Lending owns loans, lent for 21 days and returned at any branch
- [ADR-9](../../../drafted/adr/0009-reminders-reveal-no-reading-history-and-their-delivery-records-are-erased-on-fixed-periods.md): Reminders reveal no reading history and their delivery records are erased on fixed periods
- [ADR-32](../../../drafted/adr/0032-lending-s-boundaries-name-a-protocol-and-a-specification-and-loan-events-keep-patron-data-out-of-the-broker.md): Lending's boundaries name a protocol and a specification, and loan events keep patron data out of the broker
- [ADR-79](../../../drafted/adr/0079-boundary-contracts-are-contract-proposals-under-drafted-contracts-amending-adr-32-decision-4.md): Boundary contracts are Contract Proposals under drafted/contracts, amending ADR-32 decision 4

## Owners

| Role | Owner |
|---|---|
| Engineering | *not yet assigned* |
| Operations team | Library operations |
| Head of operations | Head of library operations |
| Hotline | +00 000 0000 |

Source: [drafted/specs/components/notifier.md](../../../drafted/specs/components/notifier.md) · [Contents](../../index.md)

---

*Architecture v1.1.56. Generated from the sources; do not edit.*
