---
id: ADR-32
date: 2026-12-30
issue: 32
author: MrMatAP
claimed_by: imfeldma-machine
contributors: [{ name: Olu, via: imfeldma-machine }]
introduces: []
changes: [lending-uses-membership, lending-uses-catalogue, patron-portal-uses-lending, lending-publishes-loan-events-to-membership, lending-publishes-loan-events-to-notifier, catalogue-reports-lost-copies-to-lending, lending-raises-charges-in-city-payment-service]
removes: []
concerns: [lending, membership, catalogue, notifier, patron-portal, city-payment-service, city-payment-service-reports-charge-state-to-lending]
---

# Lending's boundaries name a protocol and a specification, and loan events keep patron data out of the broker

Lending has seven boundary relationships that name neither a protocol nor a specification, so engineers cannot build or test their side. The payment webhook of ADR-29 is one of them, and the privacy rules of ADR-6 must hold across the broker and the logs.

1. `lending-uses-membership` is HTTPS with a JSON body, specified by the OpenAPI document `docs/interfaces/membership-api.openapi.yaml`, owned by `membership`. Synchronous calls need one shape that every component can read.
2. `lending-uses-catalogue` is HTTPS with a JSON body, specified by `docs/interfaces/catalogue-api.openapi.yaml`, owned by `catalogue`; copy-state changes from lending's outbox are idempotent PUTs, so a retry changes nothing.
3. `patron-portal-uses-lending` is HTTPS with a JSON body, specified by `docs/interfaces/lending-api.openapi.yaml`, owned by `lending`; the desk and the kiosks use the same API, so there is one contract to test.
4. OpenAPI documents live in this repository under `docs/interfaces/`, owned by the providing component, with the major version in the path (`/v1/`); a breaking change is a new major version run side by side until every consumer has moved. The reference must resolve from the architecture, and the service repositories do not exist yet.
5. `lending-publishes-loan-events-to-membership` and `lending-publishes-loan-events-to-notifier` are loan events on one topic exchange `loan-events` of the city's managed broker, over AMQP 0-9-1 with TLS, specified by the AsyncAPI document `docs/interfaces/loan-events.asyncapi.yaml`, owned by `lending`. The city already runs the broker and the volume is small, so Kafka is not worth its cost.
6. `membership` and `notifier` share the stream, each with its own durable queue bound to the event kinds it consumes, so one slow consumer never holds back the other.
7. Delivery is at-least-once; order per loan is kept by routing on loan id to a single active consumer; consumers are idempotent on (loan id, event kind, due date); a message is dead-lettered after 5 failed attempts. Duplicates and retries are normal and must change nothing.
8. `catalogue-reports-lost-copies-to-lending` is an event on the exchange `copy-events` of the same broker, over AMQP 0-9-1 with TLS, specified by `docs/interfaces/copy-events.asyncapi.yaml`, owned by `catalogue`; it carries the copy only and no patron data. A call would need an outbox in catalogue too.
9. `lending-raises-charges-in-city-payment-service` is HTTPS with a JSON body through the payment service's published REST API v3, specified by its OpenAPI document `https://developer.city.example/payments/v3/openapi.json`, owned by `city-payment-service`; lending pins v3 and uses the charge id as the idempotency key. It sends charge id and amount only, never a card number, name or title.
10. `city-payment-service-reports-charge-state-to-lending` (from #29) is an HTTPS-only POST with a JSON body signed with HMAC-SHA256 in the header `X-Payment-Signature`, specified by the payment service's published webhook description `https://developer.city.example/payments/v3/webhooks.html`, owned by `city-payment-service`; lending documents its receiving endpoint as `/v1/webhooks/payment-state` in `docs/interfaces/lending-api.openapi.yaml`. The payload carries charge id, state and a timestamp, never a card number, as #29 requires.
11. Requirement: every call and event handler of these relationships logs and measures status, latency and retries, and carries a W3C traceparent (as an AMQP header for events); success when a loan can be followed across lending and its neighbours by trace id alone.
12. Requirement: an alert reaches Library operations when a dead-letter queue holds a message for 15 minutes, a queue holds more than 1,000 messages for 15 minutes, or a synchronous error rate exceeds 5% for 10 minutes (on-duty phone during staffed hours, otherwise the 07:00 morning check); Operations replays dead letters once the owner has fixed the cause; success when each alert fires in a test of its condition.
13. Requirement: the synchronous APIs reach 99.5% availability during opening hours; about 2,000 loan events a day are published within 5 seconds at the 99th percentile; each provider's build runs a contract test that validates its specification and its example messages; success when a load test at twice these figures holds.
14. Requirement (privacy, loan events): the events carry the library card number, loan id, event kind and due date, and never the patron's name or contact details, nor the title; `notifier` looks up the contact through `membership` at send time; success when the contract test of point 13 fails any example message or schema with a field outside that list.
15. Requirement (privacy, broker retention): a message not consumed or replayed is deleted after 7 days and the broker is not backed up, because queues and dead letters hold the card number and #6 sets only 30 days for logs and 35 days for backups; success when a test message left in a dead-letter queue is gone on day 8, and a replay never restores a message that the nightly erasure of #6 has already anonymised.
16. Requirement (privacy, webhook): the signature is checked over the raw body, in constant time, before anything is parsed; a failure is rejected and logged without the body; an event whose timestamp is older than 5 minutes is rejected; success when tests with a wrong signature, a body altered after signing, and a replay at 6 minutes are all rejected.
17. Requirement (privacy, logs): logs may hold the library card number (30 days, #6 point 12) but no name, no contact, no title, no payment card number, and no webhook or event body, in every relationship of this decision; success when a log scan after the load test of point 13 finds none of these.
18. Requirement (privacy, sessions): the APIs of points 1 to 3 accept only authenticated, authorised callers, and desk and kiosk sessions keep the rules of #6 (5-minute idle, "patron present"); success when a call without credentials is refused and a kiosk session idle for 5 minutes is ended.
19. Requirement (operations, broker): the city's IT department runs and patches the broker; Library operations owns only the queues, bindings and dead-letter replay of the library's components; a named city contact and an escalation path for a broker outage are recorded, and the broker's queue depth and dead-letter counts are exposed to the library's monitoring (access requested from the city now, as it is outside the library's control); success when the contact and path are written down and the alerts of point 12 read the broker's figures.
20. Requirement (operations, certificates and secrets): every certificate of the AMQP connections and HTTPS calls has a named owner and an expiry alert 30 days ahead, and the HMAC secret of `X-Payment-Signature` can be rotated without downtime, accepting the old and the new secret during an overlap; success when a rotation test loses no webhook and a certificate set to expire in 29 days raises the alert.
21. Requirement (operations, runbook): the owner of each consumer writes a short runbook entry for replaying the dead-letter queue of its queue; success when every queue has an entry before hand-off.

## Considered Options

- Kafka for loan events: rejected because the city already runs the managed AMQP broker and the volume is small.
- A synchronous call for lost copies from catalogue: rejected because it would need an outbox in catalogue as well.
- OpenAPI documents in each service's repository: rejected because those repositories do not exist yet and the reference must resolve from the architecture.
- Polling the payment service only: rejected in #29; the webhook stays with a reconciliation behind it.
- Patron name and contact in the loan events: rejected because the notifier can look them up through membership at send time.
