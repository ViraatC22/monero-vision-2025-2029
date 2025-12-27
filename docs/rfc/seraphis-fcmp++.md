# RFC: Seraphis + Full-Chain Membership Proofs (FCMP++)

## Summary
This RFC proposes replacing ring-signatures with Full-Chain Membership Proofs (FCMP++) and integrating them within the Seraphis transaction protocol. The objective is to elevate the effective anonymity set from small decoy rings to the set of all outputs ever created, while preserving efficiency, wallet ergonomics, and future extensibility toward zero-knowledge (ZK) proof systems.

## Motivation
- Ring-based privacy ties anonymity to decoy selection quality and typical ring sizes
- Full-chain membership proofs decouple privacy from decoy heuristics and scale anonymity with chain growth
- Seraphis offers modular design to host membership proofs, address schemes, and future ZK upgrades

## Design Overview
- Membership Proof: Demonstrates an input corresponds to one of any existing outputs without revealing which
- Linkability: Retain double-spend prevention via cryptographic link tags compatible with Seraphis
- Output Model: Seraphis outputs and addresses support compact scanning and flexible key management
- Transaction Format: New serialization fields for proofs; versioning to support dual-stack operation
- Fee & Policy: Update fee estimation and mempool acceptance for new proof sizes/verification costs

## Migration Strategy
- Dual-Stack: Support both legacy ring-signature transactions and FCMP++ during a transition window
- Consensus Versioning: Introduce new consensus rules; phase-in via testnet rehearsals and activation heights
- Wallet Scanning: Update scanning algorithms to handle new output commitments and membership proofs
- RPC & APIs: Extend node and wallet RPCs to expose new fields and validation flows

## Performance Considerations
- Verification Time: Target comparable or improved verification times vs. legacy rings
- Size Tradeoffs: Aim for acceptable transaction sizes with aggregation/compression where feasible
- Benchmarks: Establish canonical micro/macro-benchmarks for nodes and wallets

## Security & Privacy
- Anonymity Set: Chain-wide membership improves resistance to decoy-based analysis
- Robustness: Property tests and simulation against deanonymization attacks; analyze linkability edge cases
- Formal Review: Coordinate with research labs for proof soundness and implementation audits

## Testing & Tooling
- Test Vectors: Cross-implementation vectors covering edge cases and malformed proofs
- Fuzzing: Serialization and verifier fuzzing integrated in CI
- Wallet Integration Tests: Deterministic scanning, proof assembly, fee estimation

## Rollout Plan
- Testnet: Multi-phase testnets with activation rehearsals and rollback paths
- Operator Guidance: Node/wallet upgrade instructions; default-safe configurations
- Observability: Privacy-preserving telemetry for performance and health

## Open Questions
- Proof System Choice: Evaluate candidate systems for size, speed, and auditability
- Aggregation: Potential for batching or multi-input proof aggregation
- Long-Term ZK: Path to richer ZK constructs leveraging Seraphis modularity

