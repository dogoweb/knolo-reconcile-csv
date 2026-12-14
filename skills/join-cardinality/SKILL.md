---
name: join-cardinality
description: Prevent duplicated amounts and ambiguous links in a reconciliation.
---
# Join cardinality
Declare the intended match cardinality before a join. For a one-to-one match, count occurrences of each join key in both sources first. Quarantine any key that occurs more than once on either side; do not silently keep the first row. Report missing keys separately from duplicated keys. Keep source row numbers with every exception.
Example: two settlement lines with the same reference are two rows to investigate, not two independent matches to the same invoice.
