# Reconcile CSVs without losing identifiers

A Knolo Lane 3 knowledge pack for reviewing a one-to-one reconciliation between two tabular exports. Only synthetic example records. No registry, model, real invoices, credentials or private source material is needed.

The example distinguishes the text keys `00017` and `17`, quarantines duplicate settlement rows for `A2`, and records a one-cent variance for `A3`. It reconciles and reports USD and MXN separately. The fixture result is in `evidence/fixture-result.json`.

The exported image is `export/skills.v5`. Its byte SHA-256 is `b48eeaffdd20c77f2c8c4d0205081703568e5abae22adb42b3ee6564ad4aec9d`, and its state root is `sha256-75ee8a91f62d36f9efd0b7a64848b86761c0ff33d26a2bcd623ccb334dca47a3`.

Using Knolo CLI 6.2.11, run:

```sh
for topic in identity duplicates totals; do
  knolo receipt verify "evidence/$topic.receipt.json" --pack export/skills.v5
  knolo receipt cite "evidence/$topic.receipt.json" --pack export/skills.v5
done
```

The receipts provide offline evidence that the named rules were retrieved from this pinned image. They do not establish that the rules alone prove a reconciliation, or that the included fixture was used in a real transaction. The fixture was separately checked against its expected result using exact minor units. The contents were prepared and tested with an AI agent; the human is the entrant if submitted.

License: Apache-2.0 for the original pack material. Knolo is an external dependency, not redistributed here.
