<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/qedran-dark.svg">
  <img src="assets/qedran-light.svg" width="360" alt="QEDRAN — Quod Erat Demonstrandum.">
</picture>

# IS-IS routing for IPv4 and IPv6

A malformed reachability field must not change a link-state database. The first step is a bounded walk over one packet.

**Planning stage.** This repository describes a proposed library for [Qedran](https://github.com/glebvmx/rattler). It has no executable, checked protocol proofs or release.

[Design](DESIGN.md) · [Roadmap](ROADMAP.md) · [Proof goals](PROOFS.md) · [RFC scope](docs/RFC.md) · [Next task](HANDOFF.md)

## First acceptance case

Use a TLV body 08 02 00 00 for two padding octets. Reject the same field with its last octet missing. Append a zero-length padding TLV and verify that the cursor advances by its two-byte header.

## Qedran

**Designed for AI. Verified by mathematics.**

AnTT checks individual properties against explicit models and assumptions. The language's positioning makes no claim of full compiler correctness or verification of this design.

[Apache-2.0](LICENSE) · [Brand guide](https://github.com/glebvmx/rattler/blob/main/BRAND.md)
