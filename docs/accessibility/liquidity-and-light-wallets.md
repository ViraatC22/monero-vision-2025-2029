# Accessibility Plan: Trust-Minimized Liquidity and Light Wallets

## Summary
This plan reduces dependency on centralized gateways by maturing decentralized liquidity (DEX and atomic swaps) and broadening access with efficient, trust-minimized light clients using client-side block filtering.

## Objectives
- Onboard users via non-custodial, decentralized routes
- Integrate atomic swaps directly in wallets
- Lower bandwidth and storage needs for mobile and low-resource users

## DEX Integration (Haveno)
- Wallet UX: Flows for listing, offers, escrow, dispute resolution
- RPC & APIs: Endpoints for orderbook retrieval, trade execution, and settlement
- Safety: Reputation systems and mediation processes; sandboxed interactions
- Compliance: Documentation on legal boundaries and user responsibilities

## Atomic Swaps (XMR<->BTC/ETH)
- Protocol Integration: Implement swap flows with watchtowers/timeouts/refunds
- UI/UX: Clear status, fee estimates, and failure recovery steps
- Security: Handling of adversarial counterparties; robust timeout logic
- Monitoring: Swap success rates and latency metrics; wallet-side telemetry

## Light Clients
- Client-Side Filtering: Compact filters enabling view-key-respecting scanning without full chain download
- Sync Model: Progressive sync, checkpointing, and bandwidth-aware modes
- Privacy: Minimize leakage; avoid deterministic query patterns; local caching policies
- SDKs: Portable libraries for mobile (iOS/Android) and desktop

## Testing & Rollout
- End-to-End Tests: Wallet swap flows, DEX interactions, and filter-based sync correctness
- Performance Tests: Bandwidth, latency, CPU usage on constrained devices
- Staged Releases: Beta channels with rollback paths and operator documentation

