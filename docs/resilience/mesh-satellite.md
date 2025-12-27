# Global Physical Resilience: Mesh Networks and Satellite TX

## Mesh Networking (LoRa/Meshtastic-like)
- Objective: Local, off-grid transaction propagation over mesh/radio
- Protocol: Gossip extension for compact TX envelopes; retry and dedup policies
- Envelope: Encrypted payloads with size-efficient framing and acknowledgements
- Gateways: Bridge nodes syncing mesh clusters to internet nodes; buffer queues
- KPIs: Delivery success under outage, latency, and energy usage

## Satellite Broadcasting
- Uplink/Downlink: One-way encrypted broadcast of TXs via LEO satellites or relays
- Encoding: Forward error correction, chunking, and reassembly; integrity checks
- Censorship Resistance: Alternative uplinks; passive receive for wallets/nodes
- Operations: Regional deployment guidance, device specs, and safety considerations

## Rollout & Testing
- Pilots: Regional mesh clusters and satellite relays with staged caps
- Testing: Field tests, RF compliance checks, and resilience drills
- Documentation: Operator handbooks and device provisioning guides

