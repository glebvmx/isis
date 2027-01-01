# Proposed IS-IS properties

**Open.** No AnTT proof or runtime result is available.

## First obligation

Each successfully parsed TLV advances the cursor without exceeding the PDU boundary. Parsing terminates even for a stream of zero-length values.

Specify the valid inputs and error cases from the [design](DESIGN.md). Model the transition with explicit inputs and no hidden effects. Show a failing negative control by changing one premise or expected result. Keep the original statement and checker output alongside the exact source revision.

## Limits

Adjacency formation, reliable flooding, full ISO conformance and SPF correctness remain outside this obligation. A successful replay would be test evidence only. An AnTT result for a model would still require a correspondence argument for the implementation.
