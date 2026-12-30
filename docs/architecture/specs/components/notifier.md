# Notifier

Delivers reminders to patrons from the loan events lending publishes; decides how a patron is reminded, while lending decides when.

[![Notifier](../../diagrams/element-notifier.svg)](../../diagrams/element-notifier.png)

## User stories

## Requirements
- **R-1** `notifier` delivers the reminders among the loan events `lending` publishes (due in 3 days, overdue on day 1, 7 and 14) and decides how a patron is reminded; `lending` decides when. An event it has already accepted, identified by loan id, event kind and due date, is not delivered twice.
  - *Success:* a test event published twice produces one reminder.
  - *From:* ADR-4
- **R-2** A loan event from `lending` carries only the loan id, event kind, due date and card number, and `notifier` uses the card number only to find the recipient. Reminder texts carry no card number and no barcode, and no title until #9 decides otherwise (for example "1 item is due on 12 March, see the portal").
  - *Success:* a test reminder of each event kind holds no card number, barcode or title, and a test event published to `notifier` carries no field beyond loan id, event kind, due date and card number.
  - *From:* ADR-4

## Notes
- Channels, opt-outs and recipients are decided in #9, which may also allow a reminder to name the title (R-2).

## Flows

*Takes part in no flow yet.*

## Interfaces

*No interfaces in the model.*

## Boundary relationships

| Relationship | From | To | Protocol |
|---|---|---|---|
| Lending publishes the due-in-3-days and overdue day 1, 7 and 14 events, each keyed by loan id, event kind and due date and carrying only those and the card number, and the notifier delivers them as reminders with no card number or barcode, and no title until issue #9 decides otherwise. | Lending | Notifier | AMQP |

## Controls and disciplines

*None.*

## Decisions

- [ADR-4](../../../adr/0004-lending-owns-loans-lent-for-21-days-and-returned-at-any-branch.md): Lending owns loans, lent for 21 days and returned at any branch
- [ADR-32](../../../adr/0032-lending-s-boundaries-name-a-protocol-and-a-specification-and-loan-events-keep-patron-data-out-of-the-broker.md): Lending's boundaries name a protocol and a specification, and loan events keep patron data out of the broker

## Owners

| Role | Owner |
|---|---|
| Engineering | *not yet assigned* |
| Operations team | Library operations |
| Head of operations | Head of library operations |
| Hotline | +00 000 0000 |

Source: [docs/specs/components/notifier.md](../../../specs/components/notifier.md) · [Contents](../../index.md)

---

*Architecture v1.0.20. Generated from the sources; do not edit.*
