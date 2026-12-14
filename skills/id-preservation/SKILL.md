---
name: id-preservation
description: Preserve external identifiers while reconciling two exports.
---
# ID preservation
Import join keys as opaque text. Do not cast them to decimal, strip leading zeros, remove punctuation, or case-fold unless the two source contracts explicitly define the same equivalence. Never infer identity from a display label. If normalization is contracted, preserve the raw value and reject any normalization collision before joining.
Example: 00017 and 17 are distinct reference identifiers even if both amounts are 100. Report equality of amounts separately from identity of IDs.
