<!-- arc42 §10 Quality Requirements: Quality requirements as scenarios. Flow budgets follow from the flow specs. -->

# Quality Requirements

This section is for engineers who build and test Library lending, and for Library operations who run it. After
reading it you know which qualities `catalogue` must show, in which situations, and, where decided, how each one is
verified. Flow budgets are generated from the flow specifications.

## Quality scenarios

### A checkout at the desk feels instant

A librarian scans a copy's barcode at the desk during a busy hour. Checkout calls `membership`, which is not yet part
of the model, and `catalogue` one after the other, so each call has to be fast for the desk to feel instant.
`catalogue` answers a copy lookup by barcode within 200 ms at the 95th percentile, even at peak load.

### The catalogue carries the whole collection at peak load

`catalogue` holds the whole collection of all branches and takes the peak rate of state changes from checkouts,
returns and librarians. It is available during opening hours. The targets are in the table below, and they are met
when they hold in a load test at twice the peak.

| **Measure**                               |       **Value** |
| :---------------------------------------- | --------------: |
| Titles                                    |   about 400,000 |
| Copies                                    |   about 650,000 |
| Branches                                  |               6 |
| Peak copy state changes per second        |              20 |
| Availability during opening hours         |          99.5 % |
| Copy lookup by barcode, 95th percentile   |          200 ms |

### A nightly import fails

The import from the regional union catalogue stops halfway through a night's run. Because each run applies completely
or not at all, the titles from the previous successful import stay in place, and checkouts and returns go on as normal.
The scenario is met when a failed import never blocks a checkout or a return.

### The union catalogue goes quiet or changes a lot at once

The union catalogue is outside our control. An alert reaches Library operations when either of these happens:

- The last successful import is more than 36 hours old
- A single import flags more than 1 % of titles for a librarian

### A librarian asks where a copy went

A copy is missing from the shelf, and a librarian or operations wants to know what happened to it. Every copy state
change is logged with barcode, cause and actor, without patron data, and every state change that `lending` requests is
traced. The scenario is met when the state history of any copy can be reconstructed from the logs alone, within the
log retention period.

`catalogue` also reports these metrics:

- Copies per state and branch
- Import duration
- Records added, changed and flagged per import
- Age of the last successful import

> **Learn more**
> These scenarios come from
> [ADR-5](../adr/0005-the-catalogue-owns-titles-copies-and-their-states.md) and appear as requirements R-4 to R-6 in
> the [catalogue specification](../specs/components/catalogue.md).

## Related sections

- See [Crosscutting Concepts](08-crosscutting-concepts.md#copy-state-history-without-patron-data) for the rules on copy
  state history in logs
- See [Risks and Technical Debt](11-risks-and-technical-debt.md) for the risks these alerts and logs address
