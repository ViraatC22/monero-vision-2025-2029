# Monero 2025 Technical Roadmap

## Executive Summary
Monero’s 2025 focus is upgrading privacy guarantees, strengthening network-level resilience, and expanding utility via decentralized liquidity and financial infrastructure. The roadmap centers on Full-Chain Membership Proofs (FCMP++) alongside Seraphis, a pragmatic path to post-quantum safety via switch commitments, robust peer selection and transport defenses, and user accessibility through trust-minimized DEX onboarding, atomic swaps, and efficient light clients. Ecosystem efforts explore payment channels and sidechains for scalable private settlement, while preserving decentralization with P2Pool.

## Goals
- Expand effective anonymity set from ring-based decoys to full-chain membership proofs
- Enable safe future migration to post-quantum primitives via switch commitments
- Improve resilience against network-level surveillance and sybil/spy-node strategies
- Reduce reliance on centralized exchanges with trust-minimized liquidity and swaps
- Broaden access via efficient light wallets and client-side block filtering
- Grow utility through L2 experiments and decentralized commerce/data services
- Maintain decentralization and censorship resistance with P2Pool and solo mining

## Q1–Q4 Milestones (Indicative)
- Q1: FCMP++ protocol RFCs and Seraphis spec stabilization; initial test vectors and wallet scanning prototypes
- Q2: Testnet activation of FCMP++ + Seraphis; dual-stack transaction support; mempool policy updates; benchmarking
- Q3: Switch commitments scaffolding; PQC migration plan and compatibility harness; rollout plan; wallet SDK updates
- Q4: Network resilience release (peer selection hardening, transport obfuscation); accessibility integrations (Haveno, atomic swaps, light client filtering); ecosystem pilots for payment channels/sidechains; P2Pool improvements

## Workstreams

### 1. Privacy Evolution: FCMP++ + Seraphis
- Protocol: Replace legacy ring signatures with full-chain membership proofs; integrate with Seraphis for modularity and future ZK flexibility
- Dual-Stack Migration: Maintain backward-compatibility window; consensus versioning; wallet and node support for both formats
- Wallet/Node Changes: Output model updates; address/keys handling; serialization; scanning and proof verification pipelines
- Performance & UX: Keep transaction sizes and proof times acceptable; deterministic fee estimation; mempool policy alignment
- Validation: Property tests; adversarial decoy selection analyses; effective anonymity set measurement

### 2. Post-Quantum Migration: Switch Commitments
- Design: Commitments that support transparent amount reveal upon migration without breaking current privacy guarantees
- Policy: Activation criteria and social contract; opt-in reveal policy for safe upgrades
- Compatibility: Transitional encoding; testnet rehearsals; regression harness for pre-/post-migration invariants
- Risk Control: Avoid information leakage; preserve forward secrecy; staged rollout with revert path

### 3. Network Resilience (Fluorine Fermi)
- Peer Selection: Diversity-aware outbound selection; subnet dispersion; anti-sybil scoring and churn controls
- Transport: Pluggable transports; traffic shape/obfuscation; Tor/i2p integration guidance; DoS hardening
- Telemetry: Privacy-preserving metrics for peer health and resilience KPIs; simulation of spy-node strategies
- Rollout: Backward compatibility; default-safe configs; operator guidance

### 4. Accessibility & Liquidity
- DEX: Mature Haveno integration paths; wallet UX for onboarding without centralized gateways
- Atomic Swaps: Native flows for XMR<->BTC and XMR<->ETH swaps; watchtower/timeouts; failure recovery
- Light Clients: Client-side block filtering to reduce bandwidth/trust; view-key-safe scanning; compact block support
- SDK: Portable libraries for mobile; RPC endpoints and wallet APIs

### 5. Ecosystem Expansion
- L2: Payment channel prototypes; sidechain interoperability (e.g., private settlement with token experiments); preserve base-layer privacy
- Commerce & Data: XMR-native marketplace proposals; decentralized data storage/payment integrations
- Mining: P2Pool improvements for decentralization; solo-mining guidance and tooling

## Dependencies
- Protocol specs and reference implementations (FCMP++, Seraphis)
- Wallet core, RPC, and GUI changes
- Node consensus and mempool policy updates
- Security review and research lab participation
- DEX and swap service coordination

## Risks & Mitigation
- Protocol Complexity: Incremental rollout; formal verification where feasible; extensive testnets
- Performance Regressions: Benchmarks and optimization passes; fee policy tuning
- Privacy Regressions: Red-team analyses; conservative defaults; measurable anonymity KPIs
- Network Attacks: Anti-sybil modeling; diversified peers/transports; operator practices
- Ecosystem Fragmentation: Clear RFCs; compatibility matrices; reference SDKs

## KPIs
- Effective anonymity set achieved and sustained (chain-wide membership)
- Transaction size and verification time targets met
- Peer diversity and resilience metrics improved
- Non-custodial liquidity volume through swaps/DEX
- Light client bandwidth and sync time reductions
- P2Pool participation and hash rate dispersion

## Testing & Verification
- Unit/property tests for proofs, serialization, wallet scanning
- Cross-implementation test vectors and fuzzing
- Testnet rehearsals for activation/rollback
- Privacy and network simulation frameworks

## Governance & Process
- RFCs for all protocol and network changes
- Coordinated reviews with research community
- Public testnet phases with operator documentation
- Secure disclosures via vulnerability response processes

