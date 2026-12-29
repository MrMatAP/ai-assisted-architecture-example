# 6. Runtime View

<!-- arc42 §6 Runtime View: The behaviour of the building blocks as runtime scenarios. Every flow of the model is drawn below. -->

# Runtime view

This page is for library staff, engineers and the city's privacy and operations people. After reading it, you know how
a patron signs in to `patron-portal`, how a card is linked to a city identity, how a child signs in with a
guardian-linked account, what still works while the city identity provider is down and how a librarian signs in to the
desk tooling.

The patron sign-in (`patron-sign-in`) is a flow of the model and is drawn below this text. Card linking and the child's
sign-in are variations of it; the provider outage and the librarian sign-in are described in text only.

## Patron sign-in

Take a patron who holds a resident card and has linked it before. They open the portal to renew a book:

1. The patron chooses to sign in at `patron-portal`.
2. The portal sends them to the city identity provider, which signs them in with OpenID Connect (authorization code
   flow with Proof Key for Code Exchange, PKCE). The portal receives the subject identifier, display name and verified
   e-mail address, and nothing else.
3. The portal asks `membership` for the card link of that subject identifier and for any cards that name it as
   guardian or responsible teacher.
4. The portal shows the patron the cards they reach, and they renew their book.

A guardian and a responsible teacher sign in the same way, with their own city identity. In step 3 `membership` returns
the child cards the guardian co-signs and the institutional card that names the teacher, alongside their own card if
they hold one. A guardian sees only the open loans and fees of each child card, never its returned loans.

The session then ends after 30 minutes idle or 8 hours in total, or after 5 minutes idle on one of the library's public
terminals.

## Card linking at the first sign-in

A patron who signs in for the first time has no card link yet. After step 2 above:

1. `membership` finds no card link for the subject identifier, so the portal asks the patron for their card number and
   date of birth.
2. `membership` checks them against its cards. The link is made only if they match an active card that has an e-mail
   address on record.
3. `membership` stores the card link and sends a link notice to the e-mail address on the card within 5 minutes. The
   notice names the date and time of the link and how to report a link the patron did not make.
4. The patron continues as in a normal sign-in.

If the card number and date of birth do not match, the attempt counts as failed. After 5 failed attempts within 24
hours, for the same city identity or for the same card, the card can be linked only at the desk. A card without an
e-mail address on record, and a patron who has lost their link, also link at the desk.

If a patron reports a link they did not make, the desk removes it the same day.

## Sign-in with a guardian-linked account

A child under 16 cannot hold a city identity, so their guardian creates a guardian-linked account for the child card: a
username and a 6-digit PIN (personal identification number).

1. The child enters their username and PIN at `patron-portal`.
2. The portal checks them against `membership`, which holds the PIN only as a salted hash.
3. The child sees their loans and may renew them and search the catalogue. They cannot change personal data or link
   cards.

Five wrong PINs lock the account for 15 minutes, and only the guardian or the desk can reset the PIN. While the child
card is suspended, the child can still sign in but only read. On the day the child card becomes an adult card the
account closes, and the teenager then links their own city identity.

## When the city identity provider is down

The provider is outside the library's control. When more than 20% of sign-ins fail for 5 minutes, or the provider does
not answer for 2 minutes, an alert fires. Throughout the outage, children keep signing in with their guardian-linked
accounts, which do not depend on the provider, and the desk works as usual, because librarians sign in with the library
staff directory. Then:

1. `patron-portal` turns on a banner automatically and keeps offering catalogue search without sign-in.
2. Library operations raises a ticket with the city's identity service desk at once during staffed hours
   (07:00–19:00), and at the morning check otherwise.
3. The banner goes off on its own when the provider answers again.

## Librarian sign-in

A librarian opens the desk tooling and signs in with their staff account in the library staff directory, over OpenID
Connect. Their role in the desk tooling comes from their directory groups, and their access ends when the directory's
leavers process removes them.

> **Learn more**
> The decision behind these scenarios is architecture decision record (ADR) 7,
> [Patrons sign in with their city identity, children with a guardian-linked PIN, librarians with the staff directory](../adr/0007-patrons-sign-in-with-their-city-identity-children-with-a-guardian-linked-pin-librarians-with-the-staff-directory.md).
> The [patron sign-in flow specification](../specs/flows/patron-sign-in.md) lists its requirements.

## Related pages

- See [Building block view](05-building-block-view.md) for what `patron-portal` and `membership` each own
- See [Crosscutting concepts](08-crosscutting-concepts.md#authentication-and-identity) for the rules behind these
  scenarios
- See [Quality requirements](10-quality-requirements.md#sign-in) for how the sign-in targets are tested
- See [Risks and technical debt](11-risks-and-technical-debt.md) for the dependence on the city identity provider

### Patron sign-in

A patron signs in to the patron portal with their city identity and reaches the cards they answer for: their own through its card link, child and institutional cards through being named on them in membership.

[![Patron sign-in](../diagrams/flow-patron-sign-in.svg)](../diagrams/flow-patron-sign-in.png)

| # | Step | From | To |
|---|---|---|---|
| 1 | The patron chooses to sign in at the portal. | Patron | Patron portal |
| 2 | The portal sends the patron to the city identity provider and receives the subject identifier, display name and verified e-mail address. | Patron portal | City identity provider |
| 3 | The portal asks membership for the card link of the subject identifier and the cards naming it as guardian or responsible teacher; at the first sign-in it links a card by card number and date of birth and membership sends the link notice. | Patron portal | Membership |

Spec: [patron-sign-in](../specs/flows/patron-sign-in.md)

[← Building Block View](05-building-block-view.md) · [Contents](../index.md) · [Deployment View →](07-deployment-view.md)

---

*Architecture v1.0.10. Generated from the sources; do not edit.*
