---
id: ADR-7
date: 2026-12-28
issue: 7
author: MrMatAP
claimed_by: imfeldma-machine
contributors: [MrMatAP, { name: Olu, via: imfeldma-machine }]
introduces: [patron-portal, patron-sign-in, city-identity-provider, library-staff-directory]
changes: [membership]
removes: []
concerns: [patron, librarian]
---

# Patrons sign in with their city identity, children with a guardian-linked PIN, librarians with the staff directory

Patrons need to sign in to the patron portal to see and renew their loans, and librarians need to sign in to the desk tooling. The city already runs an identity provider for residents and guests but issues no accounts under 16, and the library does not want to secure passwords of its own. Whoever signs in must reach only the cards they answer for, because a card's loans are its holder's reading history.

1. Patrons sign in to `patron-portal` only through `city-identity-provider` with OpenID Connect (authorization code flow with PKCE), and the library keeps no passwords for adults. The city already runs and secures the identity, so we do not duplicate it.
2. Assumption: the city issues guest accounts to non-residents with a verified e-mail address, at no cost and without a residency check; to be confirmed in writing with the city identity service before hand-off. Commuters can sign in only if this holds; if it does not, a new ticket decides their sign-in.
3. A card link is created at the first sign-in when the card number and date of birth entered match an active card that has an e-mail address on record; a card without one, or a patron who loses the link, links at the desk. The card number is what both the desk and the patron already know, and the e-mail address makes the notice in point 5 possible.
4. Failed link attempts are limited to 5 per city identity and 5 per card within 24 hours; after that the card can be linked only at the desk. Each failed attempt is recorded in `membership` with the keyed hash of the card number and of the subject identifier only, never the date of birth entered, and is erased 24 hours after the attempt or when the card is linked at the desk, whichever comes first, as it falls due rather than by the nightly erasure run. Card numbers and birth dates are easy to come by, and a wrong link exposes a patron's reading history; the record of an attempt is itself personal data and is kept no longer than the limit needs it.
5. Every new card link sends a notice to the e-mail address on the card, naming the date and time and how to report a link the patron did not make; a reported link is removed by the desk the same day. A patron must learn when someone else links their card.
6. A responsible teacher signs in with their own city identity, linked to their own card if they hold one, and reaches the institutional card because `membership` names them as its responsible teacher, never through a second card link. One card per city identity, as the *card link* requires, stays true for teachers who also hold a resident card.
7. A guardian signs in with their own city identity and reaches each child card they co-sign because `membership` names them as its guardian, never through a card link; they see the child card's open loans and fees, because they are liable for them, and no returned loans. The guardian needs what they answer for, not the child's reading history.
8. A guardian loses all access to a child card on the day it becomes an adult card (ADR-3). From 16 the card and its history belong to the teenager alone.
9. From `city-identity-provider` the library takes only the subject identifier, display name and verified e-mail address. Nothing else is needed to link and greet the patron, and less data is less to protect.
10. Librarians sign in to the desk tooling with `library-staff-directory` over OpenID Connect, never with the city identity, and their role comes from directory groups. Staff accounts and their leavers process already live in the staff directory.
11. A guardian-linked account may view loans, renew and search, but never change personal data or link cards; it shows the child card's open loans and open fees, never returned loans. A child needs the everyday actions only and the guardian stays in charge of the card; the guardian can reset the PIN at any time, so anything the account showed the guardian could see too, and a child card is never offered an opted-in history (ADR-6 point 3). From 16 the teenager links their own city identity and may opt in to a history then.
12. A guardian-linked account is closed on the day its child card becomes an adult card, and the teenager then links their own city identity. Accounts must follow the card rules of #3.
13. While a child card is suspended, its guardian-linked account can still sign in but only reads. The child can still see what is due and return it.
14. Five wrong PINs lock a guardian-linked account for 15 minutes, and only the guardian or the desk resets the PIN. A 6-digit PIN must not be guessable by trying.
15. While `city-identity-provider` is unavailable, `patron-portal` offers catalogue search without sign-in and a banner, guardian-linked accounts keep working, and the desk is unaffected. The provider is outside our control, so its outage must not stop lending.
16. A portal session ends after 30 minutes idle or 8 hours in total, and after 5 minutes idle on the library's public terminals. Public terminals are shared by strangers.
17. Requirement: `patron-sign-in` refuses a sixth failed link attempt within 24 hours per city identity or per card, and sends a link notice to the card's e-mail address within 5 minutes of every new card link; success when a sixth wrong attempt within 24 hours is refused in a test and the patron receives a notice for every new link. Linking someone else's card must be neither guessable nor silent.
18. Requirement: a guardian sign-in shows only the open loans and fees of child cards they co-sign; success when it shows no returned loan and nothing of any adult card, including a former child card after its 16th birthday. The guardian sees only what they are liable for.
19. Requirement: `patron-portal` logs every sign-in, failure, card link, refused link attempt, lock and link notice with a keyed hash (HMAC) of the subject identifier and of the card number, both only ever hashed, whose key is kept outside the log store and is not readable by anyone who can read the logs; no log ever holds a name, e-mail address, date of birth, card number or subject identifier in clear, PIN, username of a guardian-linked account in clear, or client IP address. It emits metrics for sign-ins, failures by cause, refused link attempts, provider latency and locked accounts, and traces each sign-in through to `membership`; success when any disputed sign-in or link can be explained from the logs alone, and a log sample of every event type contains none of the fields above, checked in the test suite. Operations must answer "why can't I sign in" without seeing personal data; card numbers and subject identifiers are short and predictable, so a plain hash could be reversed by trying every value, and operations works from the hashed identifiers, not from where a request came from.
20. Requirement: an alert fires when more than 20% of sign-ins fail for 5 minutes or the provider does not answer for 2 minutes; the portal banner comes on automatically when it fires and goes off when the provider answers again, and Library operations raises a ticket with the city's identity service desk at once during staffed hours (07:00–19:00) and at the morning check otherwise; success when the banner is up within 10 minutes of a provider outage at any hour the portal is available. Patrons should learn of an outage from us, not by failing, and operations has no night on-call to turn the banner on by hand.
21. Requirement: `patron-sign-in` handles peaks of 5 sign-ins per second at 99.5% availability from 07:00 to 23:00, and the library's part of a sign-in completes within 1 second at the 95th percentile, excluding the provider; success when these hold in a load test at twice the peak. Evening and term-start peaks must not lock patrons out.
22. Requirement: a guardian-linked sign-in shows only the open loans and open fees of its child card; success when it shows no returned loan, in a test with a child card that has returned loans. The child account must not become a back door to the history the guardian may not see (point 7).
23. Requirement: `membership` holds at most one card link per city identity and per card, stores a guardian-linked account's PIN only as a salted hash and locks the account for 15 minutes after five wrong PINs, and keeps failed link attempts as in point 4; success when a second link for the same identity or card is refused in a test, no stored record holds a PIN in clear, a sixth PIN after five wrong ones within the lock is refused, and a test attempt record is gone 24 hours after the attempt. `membership` holds what decides who reaches a card, so its rules must be testable where they live.

## Considered Options

- Library-managed passwords for all patrons: rejected because the city identity already exists and we would have to secure and reset passwords ourselves.
- No sign-in for children, guardian acts for them: rejected because children want to renew their own loans and guardians would not sign in for them.
- Librarians signing in with the city identity: rejected because staff roles and leavers are managed in the staff directory.
- Linking by e-mail address instead of card number: rejected because e-mail addresses change and are not on every card.
- A second card link for teachers and guardians: rejected because it breaks one card per identity; being named on the card in `membership` already says who may act on it.
- Notice by letter for cards without an e-mail address: rejected because a letter arrives days after the link; those cards link at the desk instead.
- Guardian sees the child's full loan history: rejected because liability covers only open loans and fees.

## Consequences

- The library stores no adult passwords; `membership` holds card links and guardian-linked accounts (username and salted PIN hash only), whose retention ADR-6 sets, and failed link attempts for 24 hours at most (point 4).
- Sign-in logs depend on an HMAC key kept outside the log store; operations looks up a patron's events by having the key holder's tooling hash the card number the patron gives.
- Patron sign-in depends on `city-identity-provider`; during its outages only catalogue search and guardian-linked accounts work in `patron-portal`, and the desk is unaffected.
- Cards without an e-mail address on record, and cards locked after five failed link attempts, are linked at the desk, which adds desk work at first.
- Hand-off of `patron-portal` waits for the city's written confirmation of guest accounts (point 2).
