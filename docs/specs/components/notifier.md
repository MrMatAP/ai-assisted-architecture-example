---
id: notifier
kind: component
owners:
  engineering: null
  runtime: { ops_team: null, ops_head: null, hotline: null }
---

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
