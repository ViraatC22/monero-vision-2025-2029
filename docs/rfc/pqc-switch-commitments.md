# Design Note: Switch Commitments for Post-Quantum Migration

## Summary
This note outlines a strategy to introduce switch commitments enabling a future transition to post-quantum cryptography (PQC) while preserving current privacy and usability. Switch commitments provide a controlled mechanism to reveal amounts during migration without compromising historical confidentiality under present assumptions.

## Objectives
- Enable PQC transition without chain split or mass breakage
- Preserve privacy guarantees until migration activation criteria are met
- Maintain compatibility for wallets, nodes, and third-party tooling

## Approach
- Commitments: Adopt commitment schemes that support both current hiding and future transparent reveal under defined conditions
- Encoding: Versioned outputs with dual-interpretation support across migration phases
- Policy: Clear activation rules, opt-in behaviors, and social contract around reveal semantics

## Migration Phases
1. Preparation: Introduce switch commitment-capable outputs alongside legacy formats; wallet tooling updates
2. Testnet: Rehearse activation, reveal flows, and rollback paths; compatibility harnesses for invariants
3. Activation: Enable reveal operations per policy; transition fee and mempool policies; comprehensive monitoring
4. Post-Activation: Decommission legacy-only paths; stabilize PQC primitives and toolchains

## Compatibility & Tooling
- Wallets: Scanning, display, and accounting models for mixed output types; deterministic fee handling
- Nodes: Consensus validation for switchable commitments; RPC extensions for reveal and verification
- SDKs: Portable libraries exposing migration-safe APIs for mobile and desktop clients

## Security Considerations
- Leakage: Avoid partial amounts or metadata leaks pre-activation; strict validation paths
- Forward Secrecy: Ensure revealed amounts do not trivially deanonymize unrelated data
- Audit: Formal and community review of commitment construction and activation policy

## Testing
- Unit/Property Tests: Encoding/decoding, reveal edge cases, validation correctness
- Fuzzing: Serialization and policy enforcement fuzzing
- Testnets: Staged rollouts, failover drills, and observability pipelines

## Open Questions
- PQC Primitive Choice: Evaluate candidates based on performance, auditability, and ecosystem readiness
- Economic Impacts: Fee dynamics and UX implications during migration
- Long-Term Maintenance: Decommission plans for legacy paths and documentation strategy

