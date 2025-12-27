# Monero Roadmap 2027–2028

## Executive Summary
The 2027–2028 roadmap elevates Monero to sovereignty-level infrastructure, off-grid operational resilience, and a privacy-tech utility role across crypto. It delivers a hardened “Monero OS,” off-grid transaction propagation via mesh and satellite channels, ZKP interoperability for external chains to leverage Monero’s privacy guarantees, opt-in zk-KYC/AML proofs for regulatory negotiation, and advanced private synthetic assets—while keeping core privacy principles intact.

## Priority Goals
- Security: Supply chain attack mitigation via “Monero OS”
- Resilience: Off-grid transaction capability via mesh networks and satellites
- Integration: Privacy utility provider through ZKP interoperability standards
- DeFi: Advanced private synthetic assets on XMR collateral
- UX Policy: Hardware wallet as the official default for key generation by 2028

## Milestones
- 2027 H1: Monero OS architecture and beta; mesh protocol extension spec; satellite relay pilot
- 2027 H2: ZKP interop protocol draft and pilots; zk-KYC attestations alpha; private synthetics design
- 2028 H1: Hardware wallet default policy enforcement; mesh/satellite production; interop standardization
- 2028 H2: Private synthetics testnets and audits; ecosystem-wide rollout and operator documentation

## Workstreams
### Monero OS (Tails/Whonix Fork)
- Minimal, auditable OS for nodes/wallets with hardened defaults (Tor/i2p)
- Secure boot, encrypted storage, and physical extraction resistance (e.g., wipe-on-power-loss modes)
- Operational profiles for node, wallet, and relay roles; reproducible builds and attestation

### Global Physical Resilience
- Mesh Networks: Protocol extensions for LoRa/mesh propagation (Meshtastic-like), local cluster gossip
- Satellite Broadcasting: One-way encrypted transaction uplink/downlink with LEO relays; censorship resistance
- Gateways: Bridge nodes between radio/mesh/satellite and internet; queueing and retry policies

### Integrated Privacy-Tech Stack
- ZKP Interoperability: Standard for external chains to consume Monero membership proofs as a service
- zk-KYC/AML: Opt-in proofs proving compliance (e.g., non-sanctioned sources) without revealing specifics
- Audits & Standards: Reference circuits, auditors’ verification paths, and revocation policies

### Financial Product Innovation
- Private Derivatives/Synthetics: Overcollateralized private synthetics, privacy-preserving liquidations, oracle design
- Risk Controls: Parameter tuning, circuit-breakers, and governance oversight

### Policy: Hardware Wallet Default
- Official GUI/CLI key generation restricted to certified hardware wallets by 2028
- SDK alignment, vendor coordination, and user migration tooling

## KPIs
- OS adoption, reproducible build attestation rates, and hardware wallet usage
- Mesh/satellite transaction success rates and latency under outage conditions
- ZKP interop usage by external chains; zk-KYC adoption by auditors
- Synthetics TVL, liquidation efficacy, and audit outcomes

## Risks & Mitigations
- Operational Complexity: Clear operator guides, reproducible builds, and automated health checks
- Radio/Regulatory Constraints: Jurisdiction-aware deployment practices and opt-in modes
- Security: Independent audits, bug bounties, conservative defaults
- Economic: Safeguards in synthetics and oracle integrity

## Testing & Rollout
- Testnets for mesh, satellite, interop, and synthetics with staged caps
- Pilots with privacy-preserving telemetry and rollback paths

