# 03 — UDP Multicast Ingest

## Owner / Status / ETA
- Owner: hans2001
- Status: Not started
- ETA: TBD


## Goal
Receive multicast packets with minimal overhead and strong validation.

## Checklist
- Add multicast receiver with configurable NIC, group, and port.
- Implement sequence tracking and gap detection.
- Decide on buffer strategy (ring buffer, pre-allocated slabs).
- Add socket options (reuse, timestamping if needed).
- Define packet drop/backpressure behavior.

## Planned Files
- `include/net/udp_receiver.hpp`
- `src/net/udp_receiver.cpp`

## Acceptance
- Can join a multicast group and receive packets.
- Logs or counters show gaps and drops.
- Receiver can be started/stopped cleanly.
