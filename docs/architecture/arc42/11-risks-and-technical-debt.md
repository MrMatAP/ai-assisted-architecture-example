# 11. Risks and Technical Debt

<!-- arc42 §11 Risks and Technical Debt: Known technical risks and technical debt, ordered by priority. Open deferrals follow from docs/deferrals.yml. -->

# Risks and Technical Debt

This section is for architects, Library operations and the privacy expert. It names the known risks, what keeps each in
check, and who acts when it happens.

## Risks

### A late erasure may be a privacy breach

A record kept past its erasure date breaks the retention rules. There is no night on-call, so a failed or late run is
first seen at the morning check, Library operations' check at 07:00.

What keeps it in check (ADR-6, point 24):

1. An alert reaches Library operations when an erasure run fails or has not finished by 06:00, or when a record is past
   its erasure date
2. At 1 day past, the morning check re-runs the job and opens an operations ticket
3. At 3 days past, or after two failed runs in a row, Library operations tells the privacy expert the same day
4. The privacy expert decides whether it is a breach

A late erasure counts as a possible breach, but one night late is not an emergency.

### A backup forced at 05:00 lacks that night's journal entries

The nightly backup waits for both erasure runs, but starts at 05:00 at the latest so that a backup exists before the
branches open. If a run is still going at 05:00, the backup holds records whose erasure journal entries only the next
night's backup carries.

What keeps it in check (ADR-6, points 20, 24 and 25):

- A restore is always followed at once by both erasure runs, which erase again whatever is past its date, so a restore
  from such a backup still does not bring erased records back
- An alert reaches Library operations when the backup starts at 05:00 while an erasure run is still going
- Erasure runs are load-tested to finish a three-night backlog within 15 minutes, and the morning check is warned when a
  run takes more than 10 minutes

## Technical debt

None recorded.

> **Learn more**
> [ADR-6: Patron data is kept for fixed periods and erased nightly](../adr/0006-patron-data-is-kept-for-fixed-periods-and-erased-nightly.md)
> explains why the backup does not wait for the erasure runs however late they are.

## Related pages

- See [Crosscutting Concepts](08-crosscutting-concepts.md#backups-and-restores) for how backups and restores handle
  erased records.
- See [Quality Requirements](10-quality-requirements.md#late-erasures-are-caught-and-escalated) for the tests behind
  these alerts.

| Finding | Issue | Reason |
|---|---|---|
| `AIA-E006 ADR-3 lending` | #4 | ADR-3 concerns lending, which only asks membership whether a patron may borrow now; lending itself is introduced by the decision on |
| `AIA-E006 ADR-6 lending` | #4 | ADR-6 changes lending's retention of returned loans and its nightly erasure run; lending itself, and its spec that will carry these requirements, is introduced by the decision on #4. |
| `AIA-E006 ADR-6 city-payment-service` | #4 | ADR-6 only relies on charges staying traceable by loan id in city-payment-service; the external system is introduced by the decision on #4. |
| `AIA-E006 ADR-6 catalogue` | #5 | ADR-6 only sets the 30-day retention of catalogue's application logs; catalogue itself is introduced by the decision on #5 (pull request #11). |
| `AIA-E006 ADR-6 patron-portal` | #7 | ADR-6 changes what patron-portal shows and the opt-in reading history it keeps; patron-portal itself is introduced by the decision on #7. |

[← Quality Requirements](10-quality-requirements.md) · [Contents](../index.md) · [Glossary →](12-glossary.md)

---

*Architecture v1.0.5. Generated from the sources; do not edit.*
