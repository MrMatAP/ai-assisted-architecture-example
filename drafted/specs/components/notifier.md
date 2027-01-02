---
id: notifier
kind: component
owners:
  engineering: null
  runtime: { ops_team: null, ops_head: null, hotline: null }
---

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
