<!-- arc42 §10 Quality Requirements: Quality requirements as scenarios. Flow budgets follow from the flow specs. -->

# Quality Requirements

This section is for developers, testers and Library operations. It lists the quality scenarios the system must pass,
each with the test that shows it does.

## Privacy and data retention

These scenarios test the retention rules described in
[Crosscutting Concepts: Privacy and data retention](08-crosscutting-concepts.md#privacy-and-data-retention). They come
from ADR-6, points 22 to 26. The morning check is Library operations' check at 07:00 each morning.

### Restores never bring erased data back

- **Scenario:** A backup is restored
- **Response:** The erasure journal is replayed, then both erasure runs follow at once
- **Success:** A quarterly restore test runs this whole procedure, and each test ends with the journal replayed, both
  runs finished and no erased record back in the restored copy (ADR-6, point 22).

### Erasure health is visible from metrics alone

- **Scenario:** The nightly erasure runs of `lending` and `membership` finish, fail or overrun
- **Response:** Each run writes one log line with run id, start and end time and counts per rule, with no card numbers.
  It emits metrics for records erased per rule, records past their erasure date and not yet erased, the age of the
  oldest such record, run duration, when the last successful run finished and when the journal was last replayed.
- **Success:** The morning check can tell from metrics alone whether last night's runs succeeded (ADR-6, point 23).

### Late erasures are caught and escalated

- **Scenario:** An erasure run fails or has not finished by 06:00, the nightly backup starts at 05:00 while a run is
  still going, or a record is past its erasure date
- **Response:** An alert reaches Library operations and is picked up at the morning check, then escalated as described
  in [Risks and Technical Debt](11-risks-and-technical-debt.md#a-late-erasure-may-be-a-privacy-breach).
- **Success:** All of the following hold (ADR-6, point 24):
  - A test record past its date is erased within 3 days
  - A second run on the same night leaves every record and the erasure journal unchanged
  - A backup forced at 05:00 while a test erasure run is still going raises the alert
  - A test record held 3 days past its date produces a notice to the privacy expert the same day

### Erasure runs fit before the backup

- **Scenario:** An erasure run meets about 4,000 erasures on a normal night, or a backlog after a missed night
- **Response:** The run handles up to 15,000 erasures within 15 minutes and catches a missed night up without a manual
  step. The morning check is warned when a run takes more than 10 minutes.
- **Success:** A load test over a three-night backlog of 45,000 erasures finishes within 15 minutes, repeated whenever
  an erasure rule changes (ADR-6, point 25).

### Reading history stays at the desk with the patron

- **Scenario:** A desk session is left idle, a hotline or desk session has no recorded "patron present", or a patron
  asks the desk for their data
- **Response:** The session shows no returned loan, and the desk answers the request
- **Success:** A desk session left idle for 5 minutes, and any hotline or desk session without a recorded "patron
  present", shows no returned loan, and a test access request at the desk is answered completely within 30 days
  (ADR-6, point 26).

> **Learn more**
> [ADR-6: Patron data is kept for fixed periods and erased nightly](../adr/0006-patron-data-is-kept-for-fixed-periods-and-erased-nightly.md)
> states each requirement with the reason behind it.

## Related pages

- See [Crosscutting Concepts](08-crosscutting-concepts.md) for the retention periods and erasure runs these scenarios
  test.
- See [Risks and Technical Debt](11-risks-and-technical-debt.md) for the escalation path and the risks these scenarios
  watch.
