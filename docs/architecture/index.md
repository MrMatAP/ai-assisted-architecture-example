# Library lending

An invented example of a city library's lending system: patrons borrow books through a portal backed by catalogue, membership and lending services, with fee payments, reminders and sign-in through the city's identity provider.

**Version v1.1.25**

[![System context](diagrams/context.svg)](diagrams/context.png)

## Contents

1. [Introduction and Goals](arc42/01-introduction-and-goals.md)
2. [Constraints](arc42/02-constraints.md)
3. [Context and Scope](arc42/03-context-and-scope.md)
4. [Solution Strategy](arc42/04-solution-strategy.md)
5. [Building Block View](arc42/05-building-block-view.md)
6. [Runtime View](arc42/06-runtime-view.md)
7. [Deployment View](arc42/07-deployment-view.md)
8. [Crosscutting Concepts](arc42/08-crosscutting-concepts.md)
9. [Architecture Decisions](arc42/09-architecture-decisions.md)
10. [Quality Requirements](arc42/10-quality-requirements.md)
11. [Risks and Technical Debt](arc42/11-risks-and-technical-debt.md)
12. [Glossary](arc42/12-glossary.md)

## Engineering specs

- Component [Catalogue](specs/components/catalogue.md)
- Component [Lending](specs/components/lending.md)
- Component [Membership](specs/components/membership.md)
- Component [Notifier](specs/components/notifier.md)
- Component [Patron portal](specs/components/patron-portal.md)
- Flow [Borrow book](specs/flows/borrow-book.md)
- Flow [Patron sign-in](specs/flows/patron-sign-in.md)
- Flow [Renew loan](specs/flows/renew-loan.md)
- Flow [Return book](specs/flows/return-book.md)

## Diagrams

- [System context](diagrams/context.svg) ([PNG](diagrams/context.png))
- [Building blocks](diagrams/overview.svg) ([PNG](diagrams/overview.png))

## Model

[The assembled CALM model](calm/architecture.json)

---

*Architecture v1.1.25. Generated from the sources; do not edit.*
