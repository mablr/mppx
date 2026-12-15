---
'mppx': patch
---

Fixed `tempo.session` not attributing an open or top-up to its payer when a TIP-1166 configurable account authorized the signing access key in the same transaction. A failed config commitment read for a configurable account payer now returns a retryable error instead of rejecting the open or broadcasting it unsponsored.
