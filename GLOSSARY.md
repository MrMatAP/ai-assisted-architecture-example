# Glossary

<!-- Terms of Library lending, one per entry: **Term**: definition. -->

**Anonymised loan**: A returned loan whose card number has been erased, kept for statistics with copy, branches, channel and the checkout and return month only. In a small branch, the copy, branch and exact day together can point at one person; a month cannot.

**Erasure journal**: The list of records erased by the nightly erasure runs, holding only record id, rule and date erased, never the erased values. It lets a restore re-apply erasures without becoming a copy of the erased data.

**Reading history**: The returned loans that still carry a card number. The term names what the retention rules of ADR-6 protect, as distinct from loan statistics.
