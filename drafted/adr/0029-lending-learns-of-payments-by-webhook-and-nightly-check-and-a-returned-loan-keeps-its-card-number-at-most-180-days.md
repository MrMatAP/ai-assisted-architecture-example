---
id: ADR-29
date: 2026-12-30
issue: 29
author: MrMatAP
claimed_by: MrMatAP
contributors: [imfeldma-machine, { name: Olu, via: imfeldma-machine }]
introduces: [city-payment-service-reports-charge-state-to-lending]
changes: [lending, city-payment-service, lending-raises-charges-in-city-payment-service]
removes: []
concerns: [return-book, patron, librarian]
---

# Lending learns of payments by webhook and nightly check, and a returned loan keeps its card number at most 180 days

ADR-6 erases the card number from a returned loan on the day its open charge is paid or cancelled, but no decision says how `lending` learns of that, nor what happens when it never does. Without an answer a card number could stay on a returned loan for good, and the loan id kept to explain a charge could be joined back to a copy. This decision closes that gap and amends four points of earlier decisions (see "What this amends").

1. `city-payment-service` tells `lending` when a charge is paid or cancelled through a signed webhook (HTTPS, JSON body, HMAC signature with a shared secret rotated yearly), the new relationship `city-payment-service-reports-charge-state-to-lending`. It is the payment service's standard integration, already used for parking and waste fees, and keeps the card number no longer than needed.
2. Every night, after the overdue run and before the erasure run, `lending` asks `city-payment-service` for the state of every open charge on a returned loan, as part of `lending-raises-charges-in-city-payment-service`. A webhook lost after the payment service's 72 hours of retries must not keep a card number on a loan indefinitely. The erasure run does not wait for the reconciliation (see "What this amends").
3. The webhook is idempotent on charge id and state; one failing its signature is refused with 401 and counted, and one for an unknown or anonymised loan is acknowledged, logged and otherwise ignored. Retries and duplicates are normal and must change nothing.
4. Term *Open charge*: a charge raised by `lending` that is not yet paid in full, cancelled by `lending`, or written off by the city (reported as cancelled); a partial payment leaves it open. This gives the card-number rule of ADR-6 point 1 a precise end.
5. A returned loan keeps its card number at most 180 days after return, whatever the state of its charges, and is then anonymised; from then on the debt is tracked by `city-payment-service` alone. The payment service starts dunning at 90 days and ends the library's part at 120, so 180 days covers the debt process with margin and roughly halves the 1 year proposed.
6. Requirement: an anonymised loan keeps no loan id, whether it was returned or lost, so the loan id and card number kept on a charge in `city-payment-service` can never be joined back to a copy; success when a test anonymised loan, returned and lost, holds no loan id. Keeping the loan id would quietly undo the anonymisation.
7. Once a loan is anonymised, `lending` no longer raises, cancels or explains its charges; the desk explains such a charge from what `city-payment-service` shows (fee kind, amount, date, loan id), never from a title, and a waiver is made in the payment service's own tooling. The library cannot explain what it no longer holds, and must not try to.
8. Requirement: neither the webhook payload nor the reconciliation response is modelled with a card number, so the relationship carries only charge id and state; if the payment service sends one anyway, `lending` drops it before logging or storing; success when a test webhook carrying a card number leaves no trace of it in logs, metrics or the loan store.
9. Requirement: `lending` logs every webhook and reconciliation result with charge id, loan id, state and signature outcome but no card number; emits metrics for webhooks received, rejected and duplicate, reconciliation duration and finish time, settlements found only by reconciliation, open charges on returned loans by age and loans anonymised under the 180-day cap; and traces the webhook path to the loan update; success when any settled charge can be traced from webhook or reconciliation to the erasure of its card number from logs and metrics alone, within the 30-day log retention of ADR-6. The loan ids of webhooks for anonymised loans are logged only within that retention. Operations must see whether settlements arrive without reading loan data.
10. Requirement: an alert reaches Library operations when more than 10 webhooks fail their signature within 15 minutes (on-duty phone during staffed hours, otherwise the 07:00 morning check), when the reconciliation fails or has not finished before the erasure run starts (morning check, which re-runs it), or when more than 5% of the settlements of the last 7 days were found only by reconciliation (an operations ticket to the payment service's support desk); every alert and ticket text carries counts only, never a card number, loan id or title; success when each alert fires in a test of its condition and no alert or ticket text holds a card number, loan id or title. A 7-day window keeps a quiet night from raising noise. At the morning check, operations can see whether last night's reconciliation finished and re-run it by hand, from metrics and a re-run command that read no loan data; success when a test re-run after a failed night finishes and changes nothing already settled.
11. Requirement: the webhook endpoint takes about 250 webhooks a day and peaks of 5 per second at 99.5% availability during opening hours, relying on the payment service's 72-hour retries outside them, and the reconciliation checks up to 5,000 open charges within 10 minutes; success when a load test at twice these figures holds and a test returned loan with an unpaid charge holds no card number one day after its 180th day. The work must fit between the overdue run and the erasure run.

## What this amends

- **ADR-6 point 1:** a returned loan with an open charge no longer waits for the charge without limit. The card number goes on the day the charge is paid or cancelled, as before, or 180 days after return at the latest (point 5), and *Open charge* now has the meaning of point 4.
- **ADR-6 point 2:** a lost or presumed-lost loan still keeps its card number for 1 year, but when it is then anonymised it also drops its loan id (point 6). The charge is no longer traceable "through its loan id" from `lending`; only `city-payment-service` holds it.
- **ADR-6 point 19:** the nightly order is now overdue run, then the reconciliation of this decision, then the erasure runs, then the backup. The erasure run does not wait for the reconciliation: when it has failed or not finished, the alert of point 10 is raised and the erasure run goes on, so that a failing payment service never delays other erasures.
- **ADR-4 point 22:** "the desk explains a charge through its loan id" holds only while the loan is not anonymised; afterwards the desk explains a charge from what `city-payment-service` shows (point 7).

## Considered Options

- Nightly query only, no webhook: rejected because the card number would stay up to a day longer after every payment and the payment service offers a push as standard.
- Webhook only, no reconciliation: rejected because a webhook lost after 72 hours of retries would keep a card number until the 180-day cap.
- Not learning about payment at all and erasing at the cap: rejected because it keeps reading history for paid charges for months.
- A cap of 1 year after return, as for lost loans: rejected because the payment service's debt process ends at 120 days and a lost copy's year exists only because the copy can still come back.
- Keeping the loan id on anonymised loans: rejected because joined with the charge it re-identifies who read what.

## Consequences

- A returned loan never holds a card number beyond 180 days, so an unpaid fee cannot turn into a permanent reading history.
- After anonymisation the library cannot explain a charge on its own; patrons and the desk are pointed to what the payment service shows.
- `lending` gains a webhook endpoint and a nightly reconciliation, and the nightly order of ADR-6 gains a step.
- Operations rotates the shared secret yearly. The rotation is a runbook item and must keep working while the payment service retries, so that no webhook is lost during the change; it is not a requirement of this decision.
