# First IS-IS task

Start with a deterministic fixture for the [initial boundary](DESIGN.md). No network access or privileged host operation is required for the fixture.

Use a TLV body 08 02 00 00 for two padding octets. Reject the same field with its last octet missing. Append a zero-length padding TLV and verify that the cursor advances by its two-byte header.

Write down the expected result and the first invalid input before implementing the operation. For each case record the input, expected and actual output or rejection, source revision and test command. Report [proof obligations](PROOFS.md) separately. Documentation CI does not run protocol tests.
