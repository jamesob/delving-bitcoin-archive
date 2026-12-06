# Making Bitcoin and Elliptic-Curve Assets Quantum-Safe: A Comprehensive Migration Roadmap

DeepakGhengat | 2026-12-06 12:12:03 UTC | #1

I have published a comprehensive research paper examining how Bitcoin and other elliptic-curve digital assets can be made quantum-safe. The paper is motivated by the NSA advisory PP-26-4956 (December 2, 2026) and the subsequent market crash, as well as the nine Bitcoin developers' joint statement on post-quantum signature prioritization (December 3, 2026).

## Key findings

**Exposure**: Approximately 7.16 million BTC (35.6% of the UTXO set) already has public keys exposed on-chain, making them vulnerable to quantum attack via Shor's algorithm. Google's latest resource estimate places the break threshold at fewer than 500,000 physical qubits.

**Signature candidates evaluated**: ML-DSA-65 (3,732 bytes), Falcon-512 (1,563 bytes), SLH-DSA-128s (7,856 bytes), and the community SHRINCS proposal (548-5,777 bytes) — each scored against Bitcoin's witness size, verification throughput, and mempool bandwidth constraints.

**Migration design**: A five-phase roadmap anchored to BIP-360 (Pay-to-Merkle-Root / SegWit v2) and BIP-361 (legacy-signature sunset), including hybrid classical-PQ schemes, deterministic legacy-coin rules, and fork-sequencing that preserves backward compatibility.

**Cross-chain analysis**: The paper extends the analysis to Ethereum (2029 target, leanXMSS), Solana (Q1 2027), XRP Ledger (2028), Algorand (already has PQ accounts), and Cardano.

**Design-space matrix**: Eight combinations of holding method, signature scheme, and legacy-coin policy are scored against four threat scenarios (no quantum break through 2035, gradual capability, sudden break, P=BQP classical breakthrough).

## Links

* **Zenodo (open access)**: https://zenodo.org/records/24887505
* * **IACR ePrint**: Submitted, Paper ID xxxx/113879 (in review)
  * * **Academia.edu**: https://independent.academia.edu/DGhengat
  * The paper concludes that coordination, not cryptography, is the limiting factor — and that a standards-driven transition begun now can neutralise the quantum threat before cryptographically relevant hardware is deployed.
* I welcome technical feedback, especially on the witness-size trade-offs between lattice-based and hash-based candidates, and on the legacy-coin sunset timeline proposed in BIP-361.

-------------------------

