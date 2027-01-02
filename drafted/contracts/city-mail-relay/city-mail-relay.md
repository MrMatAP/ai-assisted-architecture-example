# City mail relay: what the notifier relies on

Contract Proposal of `notifier` for the city's mail relay (ADR-79, which amends ADR-32 decision 4). The relay is
external and no published document of it is known, so this page records in prose what the library relies on. It is
written by the notifier's owner, who alone knows what is sent, and it is replaced by a URL in `metadata.realization`
of the relationship `notifier-sends-messages-through-city-mail-relay` once the city publishes one. The engineer may
depart from it when realizing it; only a change of protocol, of the contract's owner or of the relationship is a
challenge (ADR-76).

## What is sent to the relay

Per message, exactly:

- the recipient's address (an e-mail address, or for the daily letter batch a postal address), and
- the message text: a subject line and a body that name the due date and the number of items and point to the patron
  portal for the list (ADR-9).

Nothing else. In particular the relay receives **no title, no author, no barcode, no card number and no other
reading history**, and no name other than what a postal address needs on an envelope. The recipient is the patron,
the guardian of a child card, or the school for an institutional card. `notifier` asks `membership` for the address at
send time and holds it only until the message is accepted.

The e-mail goes to the relay as it is sent. The letters go as one daily batch, accepted up to a cut-off at 06:00, so
that the 07:00 morning check can see whether it went out. Sending is rate-limited so that a catch-up does not swamp the
relay. Each delivery is asked for an outcome (accepted, bounced, rejected); a delivery with no accepted answer within
24 hours counts as failed and bounce details that hold an address are dropped before `notifier` logs them.

## What the library requires the relay to do

- **Processing:** the city is the processor and the agreement is with the city, in place before hand-off (ADR-9).
- **Keeping:** the relay keeps no personal data beyond its own delivery logs, for at most 30 days, so that no address
  or name is found at the relay 31 days after sending.

## Open points

- **Retention is not confirmed by the city.** Whether the relay keeps messages or logs, and for how long, is not
  stated by the city in any document the library has. The 30 days above are what the library *requires*, not what
  the city has said; nothing is assumed about what the relay keeps. The notifier's owner asks the city for a written
  statement of whether it keeps messages or logs and for how long, and records the answer here. Until then
  **Privacy does not approve this contract.**
- **No published interface.** The protocol towards the relay (SMTP, as the model has it) and its message format are
  whatever the city offers; the relationship names this page until a URL replaces it.

## Public content

This page is public. It holds no real address, patron name, host name, secret or key.
