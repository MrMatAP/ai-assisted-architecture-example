---
id: ADR-79
date: 2027-01-02
issue: 79
author: MrMatAP
claimed_by: MrMatAP
contributors: [MrMatAP (Ada, lead architect; Erin, engineer; Priya, privacy expert)]
introduces: []
changes: [patron-portal-uses-lending, lending-uses-membership, notifier-uses-membership, lending-uses-catalogue, lending-publishes-loan-events-to-membership, lending-publishes-loan-events-to-notifier, catalogue-reports-lost-copies-to-lending, notifier-sends-messages-through-city-mail-relay, lending-raises-charges-in-city-payment-service, city-payment-service-reports-charge-state-to-lending]
removes: []
concerns: [lending, membership, catalogue, patron-portal, notifier, city-payment-service, city-mail-relay]
---

# Boundary contracts are Contract Proposals under drafted/contracts, amending ADR-32 decision 4

ADR-32 placed the instance's OpenAPI and AsyncAPI documents under docs/interfaces/, but docs/ no longer exists and nothing was written there. ADR-161 and ADR-165 place an instance's contracts as Contract Proposals under drafted/contracts/<provider-id>/, so eight relationships pointed at documents that cannot resolve and verify reports them.

This decision amends decision 4 of ADR-32 in prose: wherever that decision says the documents live under `docs/interfaces/`, they live under `drafted/contracts/<provider-id>/` as set out below, and the major version is kept inside each document rather than in a file name. ADR-32 itself stays as it was written, and its other decisions stand.

1. The instance's own contracts are Contract Proposals under `drafted/contracts/<provider-id>/`, and the decision corrects the `metadata.specification` of the eight relationships that name `docs/interfaces/` to the paths below. `docs/` no longer exists, and ADR-161 and ADR-165 fix this location.
2. Five proposals are drafted by the owner of the providing component and land with the decision, so that `aia verify` passes at merge: `drafted/contracts/lending/lending-api.openapi.yaml` and `drafted/contracts/lending/loan-events.asyncapi.yaml` (lending), `drafted/contracts/membership/membership-api.openapi.yaml` (membership), `drafted/contracts/catalogue/catalogue-api.openapi.yaml` and `drafted/contracts/catalogue/copy-events.asyncapi.yaml` (catalogue). Lending provides two of them, which Erin reviews as builder of lending; she reviews the other three as a consumer. The engineer may depart from a proposal when realizing it, with no challenge and no change to the proposal; only a change of protocol, of the contract's owner or of the relationship is a challenge (ADR-76).
3. Depth: every operation or channel has its request and response or message schema, its declared error responses (status codes and error body) per operation, and one example message. That is enough to generate a client, a stub and a contract test, and no more.
4. `patron-portal-uses-lending`: HTTPS, defined by lending, OpenAPI, `drafted/contracts/lending/lending-api.openapi.yaml`, including the receiving endpoint `/v1/webhooks/payment-state`.
5. `lending-uses-membership` and `notifier-uses-membership`: HTTPS, defined by membership, OpenAPI, sharing `drafted/contracts/membership/membership-api.openapi.yaml`.
6. `lending-uses-catalogue`: HTTPS, defined by catalogue, OpenAPI, `drafted/contracts/catalogue/catalogue-api.openapi.yaml`.
7. `lending-publishes-loan-events-to-membership` and `lending-publishes-loan-events-to-notifier`: AMQP 0-9-1 with TLS, defined by lending, AsyncAPI, sharing `drafted/contracts/lending/loan-events.asyncapi.yaml`.
8. `catalogue-reports-lost-copies-to-lending`: AMQP 0-9-1 with TLS, defined by catalogue, AsyncAPI, `drafted/contracts/catalogue/copy-events.asyncapi.yaml`.
9. `notifier-sends-messages-through-city-mail-relay`: the city mail relay is external and Erin knows of no published document, so the instance records a prose proposal at `drafted/contracts/city-mail-relay/city-mail-relay.md` of what it relies on, written by the notifier's owner, who alone knows what is sent. It is replaced by a URL in `metadata.realization` once the city publishes one. The prose must state what is sent to the relay (recipient address and message text, with no title, author or other reading history) and whether the relay keeps messages or logs and for how long; if the city does not say, that is recorded as an open point and nothing is assumed. Privacy does not approve this contract without that statement.
10. `lending-raises-charges-in-city-payment-service` and `city-payment-service-reports-charge-state-to-lending`: HTTPS, defined by the city payment service, OpenAPI for the REST API and the published webhook description for the callback. Erin confirmed that both URLs resolve and are the city's official v3 publication. No proposal is needed: the URLs move from `metadata.specification` to `metadata.realization` and `metadata.specification` is removed from both. We build against the pinned version v3, read on 2027-01-02, recorded here and in the model's description, not in the URL fields.
11. Privacy of the two AsyncAPI documents: `additionalProperties: false` on every payload object, nested ones included, and no `anyOf`, `oneOf` or free-form `object` or `string` field. The `loan-events` payload has exactly four required properties: card number, loan id, event kind (an enumeration) and due date. The `copy-events` payload has the copy and nothing that identifies a patron. The contracts state that a card number is patron identity and that, with loan id and due date, it is loan history, so the broker must not log message bodies.
12. Success criterion for point 11: the contract test fails when a payload carries a fifth field and fails when an example carries a field its schema does not declare.
13. Privacy of the payment boundary: our charge wrapper and our receiving endpoint `/v1/webhooks/payment-state` declare only charge id, amount or state, and timestamp. Any other field in a callback is dropped on receipt and never logged, and neither request nor response to the city carries a card number. Success criterion: the contract test sends a callback with an extra field, including a card number, and shows that it is neither stored nor logged. The charge id is the only link between a charge and a patron and stays inside lending.
14. Contracts and examples are public: no real card number, patron name, e-mail address, host name, secret or HMAC key appears in any of them. The HMAC secret is named as a configuration item without a value or example value. Example card numbers are synthetic with a reserved prefix that the card-number issuer can never hand out, and each contract names that prefix.
15. Operability is unchanged: the signals, alerts and availability of these boundaries stay as ADR-32 (points 11 to 13 and 19 to 21) settled them. A contract stores nothing, so no retention period changes.

## Considered Options

- Keep the contracts in a `drafted/interfaces/` folder: rejected, because ADR-165 places an instance's contracts under `drafted/contracts/<provider-id>/`.
- Restore `docs/interfaces/`: rejected, because `docs/` no longer exists and the contracts belong beside the model.
- Keep the city's payment URLs in `metadata.specification`: rejected, because a URL never goes there; an externally published contract goes in `metadata.realization`.
- Wait for the city to publish a relay contract: rejected, because that would leave the E018 report open; our prose proposal stands until a URL replaces it.
