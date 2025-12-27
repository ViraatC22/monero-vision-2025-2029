# Hybrid PQC Hard Fork Implementation (2027)

## Summary
Implement a hybrid PQC-resistant signature scheme via hard fork, combining current cryptography with a vetted PQC candidate to safeguard stored funds against future quantum threats.

## Objectives
- Hybrid Signatures: Dual or composite schemes ensuring backward compatibility and future safety
- Migration Tooling: Wallet upgrades, re-signing flows, and educational materials
- Policy: Activation criteria, deprecation timelines, and opt-in/mandatory phases

## Design
- Schemes: Evaluate candidates for signatures and commitments; prioritize widely reviewed primitives
- Encoding: Transaction and output formats extended to include hybrid artifacts
- Verification: Node validation paths optimized for performance and robust error handling

## Compatibility
- Wallets: Deterministic migration flows; hardware wallet coordination
- Nodes: Consensus changes, mempool policy updates, and RPC extensions
- SDKs: Unified APIs for hybrid operations across languages and platforms

## Testing & Rollout
- Testnets: Multi-phase rehearsals; rollback paths and failure drills
- Audits: Formal review, independent audits, and bug bounties
- Monitoring: Privacy-preserving telemetry for performance and adoption KPIs

## KPIs
- Adoption rates of hybrid signatures
- Verification latency and resource usage within targets
- Audit findings resolved and bug bounty participation

