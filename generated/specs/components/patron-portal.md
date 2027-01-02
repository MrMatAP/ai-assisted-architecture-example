# Patron portal

Where patrons, guardians, responsible teachers and children with a guardian-linked account see and renew their loans. Signs patrons in through the city identity provider, keeps no passwords, and offers catalogue search without sign-in while the provider is down.

[![Patron portal](../../diagrams/element-patron-portal.svg)](../../diagrams/element-patron-portal.png)

# Patron portal

Where patrons see and renew their loans. Adults sign in only through `city-identity-provider` and the portal keeps no
passwords; children sign in with a guardian-linked account that `membership` holds. Which cards a signed-in person
reaches is decided by `membership`: their own card through its card link, child and institutional cards through being
named on them as guardian or responsible teacher.

## User stories

- As a guardian, I want to create and revoke a sign-in for my child, so that my child can see and renew their own loans
  under my control. *From:* #7
- As a guardian, I want to see my child's open loans and fees, so that I know what I am liable for. *From:* #7
- As a child patron, I want to sign in with my username and PIN, so that I can renew my books myself. *From:* #7

## Requirements

1. A guardian sign-in shows only the open loans and fees of child cards the guardian co-signs. Success when it shows no
   returned loan and nothing of any adult card, including a former child card after its 16th birthday. *From:* ADR-7
2. `patron-portal` logs every sign-in, failure, card link, refused link attempt, lock and link notice with a keyed hash
   (HMAC) of the subject identifier and of the card number, both only ever hashed, whose key is kept outside the log
   store and is not readable by anyone who can read the logs. No log holds a name, e-mail address, date of birth, card
   number or subject identifier in clear, PIN, username of a guardian-linked account in clear, or client IP address.
   It emits metrics for sign-ins, failures by cause, refused link attempts, provider latency and locked accounts, and
   traces each sign-in through to `membership`. Its application logs are kept 30 days (ADR-6). Success when any
   disputed sign-in or link within that time can be explained from the logs alone, and a log sample of every event
   type contains none of the fields above, checked in the test suite. *From:* ADR-7
3. An alert fires when more than 20% of sign-ins fail for 5 minutes or the provider does not answer for 2 minutes; the
   portal banner comes on automatically when it fires and goes off when the provider answers again, and Library
   operations raises a ticket with the city's identity service desk at once during staffed hours (07:00–19:00) and at
   the morning check otherwise. Success when the banner is up within 10 minutes of a provider outage at any hour the
   portal is available. *From:* ADR-7
4. `patron-portal` refuses a link attempt after 5 failures within 24 hours for the same city identity or card, and
   serves its part of a sign-in within 1 second at the 95th percentile at 5 sign-ins per second, 07:00 to 23:00.
   Satisfies `patron-sign-in` requirements 1 and 2. Success when the load test and the link-attempt test of
   `patron-sign-in` pass against the portal. *From:* ADR-7
5. A guardian-linked sign-in shows only the open loans and open fees of its child card, never returned loans. Success
   when it shows no returned loan in a test with a child card that has returned loans. *From:* ADR-7

## Flows

- [Patron sign-in](../flows/patron-sign-in.md): steps 1, 2, 3
- [Renew loan](../flows/renew-loan.md): steps 1, 2

## Interfaces

*No interfaces in the model.*

## Boundary relationships

| Relationship | From | To | Protocol |
|---|---|---|---|
| Patrons, guardians and responsible teachers sign in with their city identity, children with a guardian-linked account, to see and renew loans; anyone may search the catalogue without signing in. | Patron | Patron portal |  |
| The portal signs patrons in with OpenID Connect (authorization code flow with PKCE) and receives only the subject identifier, display name and verified e-mail address. | Patron portal | City identity provider | HTTPS |
| The portal shows a signed-in patron's open loans and renews them through the same lending operation as the desk and kiosks, also for a guardian-linked account; it never checks out. | Patron portal | Lending | HTTPS |
| The portal resolves a signed-in city identity to its card link and to the cards that name it as guardian or responsible teacher, creates card links, and checks guardian-linked accounts and their PINs. | Patron portal | Membership | HTTPS |

## Contracts

| Contract | Provider | Relationships | Realization |
|---|---|---|---|
| [lending-api.openapi.yaml](../../../drafted/contracts/lending/lending-api.openapi.yaml) | Lending | patron-portal-uses-lending | *Not yet provided* |

## Controls and disciplines

*None.*

## Decisions

- [ADR-4](../../../drafted/adr/0004-lending-owns-loans-lent-for-21-days-and-returned-at-any-branch.md): Lending owns loans, lent for 21 days and returned at any branch
- [ADR-6](../../../drafted/adr/0006-patron-data-is-kept-for-fixed-periods-and-erased-nightly.md): Patron data is kept for fixed periods and erased nightly
- [ADR-7](../../../drafted/adr/0007-patrons-sign-in-with-their-city-identity-children-with-a-guardian-linked-pin-librarians-with-the-staff-directory.md): Patrons sign in with their city identity, children with a guardian-linked PIN, librarians with the staff directory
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

Source: [drafted/specs/components/patron-portal.md](../../../drafted/specs/components/patron-portal.md) · [Contents](../../index.md)

---

*Architecture v1.1.53. Generated from the sources; do not edit.*
