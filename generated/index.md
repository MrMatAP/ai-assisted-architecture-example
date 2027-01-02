# Library lending

An invented example of a city library's lending system: patrons borrow books through a portal backed by catalogue, membership and lending services, with fee payments, reminders and sign-in through the city's identity provider.

**Version v1.1.43**

[![System context](diagrams/context.svg)](diagrams/context.png)

## Contents

1. [Introduction and Goals](architecture/01-introduction-and-goals.md)
2. [Constraints](architecture/02-constraints.md)
3. [Context and Scope](architecture/03-context-and-scope.md)
4. [Solution Strategy](architecture/04-solution-strategy.md)
5. [Building Block View](architecture/05-building-block-view.md)
6. [Runtime View](architecture/06-runtime-view.md)
7. [Deployment View](architecture/07-deployment-view.md)
8. [Crosscutting Concepts](architecture/08-crosscutting-concepts.md)
9. [Architecture Decisions](architecture/09-architecture-decisions.md)
10. [Quality Requirements](architecture/10-quality-requirements.md)
11. [Risks and Technical Debt](architecture/11-risks-and-technical-debt.md)
12. [Glossary](architecture/12-glossary.md)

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

*Architecture v1.1.43. Generated from the sources; do not edit.*
