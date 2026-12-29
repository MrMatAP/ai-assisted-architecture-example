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

## Notes
- Channels, opt-outs, recipients and what a reminder may say about a title are decided in #9.
