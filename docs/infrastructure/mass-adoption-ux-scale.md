# Mass Adoption Infrastructure: Sub-Second L2, Hardware Wallets, Wasm

## Sub-Second Confirmations (L2)
- Objective: Near-instant UX for everyday purchases with private settlement on L1
- Design: Payment channels or rollup-like constructs with privacy-preserving aggregation
- Watchtowers: Dispute monitoring and recovery; fee markets for timely responses
- KPIs: Median confirmation latency, failure rates, and settlement integrity

## Hardware Wallet Integration
- Scope: Default support for Trezor, Ledger, Coldcard with hardened key paths
- UX: Streamlined signing flows, clear confirmations, and recovery guidance
- Compatibility: Wallet SDK alignment, RPC extensions, and test suites
- KPIs: Adoption rates, support coverage, and user error reductions

## Wasm Light Wallets
- Goal: Client-side, browser-based private light wallets via Wasm
- Client-Side Scanning: Compact filters, privacy-preserving queries, local caching
- Security: Sandboxed execution, CSP best practices, and integrity checks
- KPIs: Bandwidth, sync time, and active user counts

## Rollout & Testing
- Pilots: Beta releases with telemetry boundaries and opt-in channels
- Testing: End-to-end flows, performance benchmarks, and cross-device compatibility
- Documentation: User guides and operator manuals

