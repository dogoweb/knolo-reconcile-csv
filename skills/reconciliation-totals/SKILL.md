---
name: reconciliation-totals
description: Compare money values exactly without mixing currencies or hiding unmatched amounts.
---
# Reconciliation totals
Compare amounts only after the identity and currency match. Parse decimal values into integer minor units according to the source currency exponent. Never merge totals from different currencies. Report unmatched, duplicate, and amount-mismatch rows separately. Publish totals separately for the two inputs and by currency, without treating exceptions as settled.
Example: if invoice A3 is USD 9.99 and settlement A3 is USD 10.00, record a one-cent amount variance, not a clean match.
