# IS-IS design

## First boundary

Start with point-to-point IIH packets and a bounded TLV decoder. Validate the fixed header, length indicator and PDU length before walking type, length and value fields. Keep unrecognized TLV bytes available to the caller. Use ISO/IEC 10589 as the base protocol reference.

## Host interface

The host provides link-layer frames. A later topology engine may submit routes to the RIB. No TCP or UDP transport is assumed.

Represent each input explicitly and return a result or a classified error. Keep clocks, sockets and writes to the operating system outside the Qedran core. A malformed input must leave the caller's last accepted state intact.

## Integration

Add adjacency transitions, LSP sequence and lifetime handling, and IPv4 and IPv6 reachability. Test SPF against hand-calculated small topologies before exporting candidates.

The current Qedran NOS static router has no dependency on this proposal. Record replay results and live interoperability separately before considering integration. See the [standards matrix](docs/RFC.md).
