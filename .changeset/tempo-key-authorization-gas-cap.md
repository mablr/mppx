---
'mppx': patch
---

Fixed the default Tempo sponsor gas cap for transactions that install an access key: it is now 2 million gas plus what the node charges to store the key's limits and call scopes, at least 8 million and at most 20 million, instead of a fixed 8 million that refused the measured Tempo ID key.
