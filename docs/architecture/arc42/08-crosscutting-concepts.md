# 8. Crosscutting Concepts

<!-- arc42 §8 Crosscutting Concepts: Overall principles and solution ideas relevant across several parts of the system. Controls and discipline labels follow from the model. -->

# Crosscutting concepts

This page is for library staff, engineers and the city's privacy and operations people. After reading it, you know
what `membership` keeps of the checks that decide who may borrow, how long it keeps it, and how its logs explain a
block without holding personal data.

## Privacy of eligibility data

A commuter shows a librarian an employment contract to get a card. The librarian records that the proof is of
employment, when it expires and who checked it. Nothing of the document itself is stored.

The same principle holds for every check: proving eligibility needs the outcome of a check, not the evidence behind
it.

### Register checks

For a check against the city resident register, `membership` stores only the result and its date. It never stores the
address or any other field of the register.

### Commuter proof

For commuter proof, the librarian records only the kind of proof (employment or enrolment), its expiry date and who
checked it. `membership` never keeps a copy or scan of the document. Keeping scans for audits was rejected, because the
kind, expiry and checking librarian answer every audit question without the library holding identity documents.

### The move-out file

The nightly move-out file lists every resident who left the city, and most of them are not patrons. `membership`
handles it as follows:

1. It matches the file against active resident cards.
2. It keeps nothing of entries that match no card.
3. Of a match, it keeps only "left the register on <date>", until the card becomes a commuter card or closes.
4. It deletes the file within 7 days of receipt.

Eight days after any run, no record of a non-patron from the file remains anywhere in `membership` or its logs.

### How long records are kept

A card shows at most one register result or commuter proof. Each record is kept only until the next renewal replaces
it or the card closes. What is kept of a closed card and of a guardian link will be decided in issue #6.

## Logging and observability without personal data

When a patron disputes a block, Library operations needs to explain it from the logs alone. `membership` therefore:

- Logs every state change of a card with its cause, the actor and the card number, and no other personal data
- Emits metrics for active cards by kind, suspensions, register-check failures and the age of the last move-out file
- Traces every eligibility check

The alerts built on these metrics are described in
[Quality requirements](10-quality-requirements.md#alerting-without-night-on-call).

> **Learn more**
> The decision behind this page is architecture decision record (ADR) 3,
> [Library cards of four kinds, owned by membership, decide who may borrow](../adr/0003-library-cards-of-four-kinds-owned-by-membership-decide-who-may-borrow.md).

## Related pages

- See [Context and scope](03-context-and-scope.md) for the city resident register and its move-out file
- See [Building block view](05-building-block-view.md) for card kinds and states
- See [Quality requirements](10-quality-requirements.md) for how these rules are tested

*No controls or discipline labels on elements.*

[← Deployment View](07-deployment-view.md) · [Contents](../index.md) · [Architecture Decisions →](09-architecture-decisions.md)

---

*Architecture v1.0.4. Generated from the sources; do not edit.*
