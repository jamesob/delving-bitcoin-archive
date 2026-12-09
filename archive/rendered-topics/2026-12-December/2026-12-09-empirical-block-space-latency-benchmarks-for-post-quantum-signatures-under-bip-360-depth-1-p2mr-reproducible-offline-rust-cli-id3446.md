# Empirical Block-Space & Latency Benchmarks for Post-Quantum Signatures Under BIP-360 Depth-1 P2MR (Reproducible Offline Rust CLI)

AntPower | 2026-12-09 15:40:52 UTC | #1

---

## Motivation

With active discussion around BIP-360 (Pay-to-Merkle-Root / P2MR), BIP-362 (Output Public Key Exposure Classification), and upcoming post-quantum signature opcode proposals, wallet and custody engineers frequently ask two concrete engineering questions:

1. **How much block space and verification CPU do NIST-standardized post-quantum signature schemes actually consume** when modeled inside a BIP-360 Draft v0.12.1 depth-1 P2MR script-path spend under Bitcoin's existing 4M weight limit and 1/4 SegWit witness discount?
2. **How can operators audit UTXO / address inventories offline today** using fail-closed BIP-362 exposure rules without uploading addresses or keys to third-party servers?

To provide concrete, independently reproducible numbers rather than back-of-the-envelope estimates, I built a small pure-Rust (`#![deny(unsafe_code)]`, `MIT OR Apache-2.0`) offline toolkit ([qnexora/bitcoin-pqc-toolkit](https://github.com/qnexora/bitcoin-pqc-toolkit)) that combines:

* An offline **BIP-362 exposure classifier** (`EXPOSED_AT_REST`, `EXPOSED_ON_SPEND`, `NOT_EXPOSED`, `UNDETERMINED`) operating on both addresses and raw `scriptPubKey` bytes with fail-closed behavior when spend history is missing.
* A **BIP-360 Draft v0.12.1 P2MR script-tree helper** enforcing depth-1 default trees (`<xonly> OP_CHECKSIG` + unspendable `OP_RETURN` sibling, 33-byte control block) and explicitly rejecting depth-0 empty-Merkle-path witnesses (anyone-can-spend per Draft v0.12.1).
* A reproducible **10-algorithm local benchmark** (`qw-btc-cli benchmark`) built on `k256`, `fips204`, `fips205`, and `fn-dsa`.

---

## Benchmark Model & Assumptions

* **Transaction shape:** 1-in-2-out SegWit v2 / BIP-360 Draft v0.12.1 depth-1 P2MR spend (`base = 137 B`, `control_block = 33 B`, standard 1/4 SegWit witness discount, 4,000,000 WU / 1,000,000 vB block ceiling).
* **Iterations:** 20 iterations for classical and lattice schemes; 3 iterations for slower `SLH-DSA-*-s` hash-based schemes (compiled in `--release` mode on commodity x86_64 hardware).
* **Important caveat:** Bitcoin mainnet does **not** currently activate BIP-360 or post-quantum signature opcodes. The witness sizes below model raw public-key + signature reveal inside a BIP-360 depth-1 script-path spend under current SegWit discount rules.

---

## Results

### 1. Cryptographic Sizes & Local Latency

| Scheme | Standard | Family | PubKey (B) | Sig (B) | Keygen (ms) | Sign (ms) | Verify (ms) |
|---|---|---|---:|---:|---:|---:|---:|
| BIP-340 Schnorr (baseline) | BIP-340 / BIP-360 v0.12.1 | Classic ECC | 32 | 64 | 0.277 | 0.922 | 0.212 |
| ECDSA secp256k1 (baseline) | Legacy BTC | Classic ECC | 33 | 64 | 0.114 | 0.204 | 0.145 |
| ML-DSA-44 | NIST FIPS 204 (L2) | Lattice | 1312 | 2420 | 0.324 | 0.581 | 0.115 |
| ML-DSA-65 | NIST FIPS 204 (L3) | Lattice | 1952 | 3309 | 0.343 | 0.831 | 0.182 |
| ML-DSA-87 | NIST FIPS 204 (L5) | Lattice | 2592 | 4627 | 0.498 | 0.834 | 0.291 |
| FN-DSA-512 (Falcon) | NIST FIPS 206 draft (L1) | NTRU Lattice | 897 | 666 | 3.706 | 0.258 | 0.017 |
| FN-DSA-1024 (Falcon) | NIST FIPS 206 draft (L5) | NTRU Lattice | 1793 | 1280 | 14.210 | 0.484 | 0.035 |
| SLH-DSA-SHA2-128s | NIST FIPS 205 (L1) | Hash-Based | 32 | 7856 | 156.590 | 1350.957 | 1.212 |
| SLH-DSA-SHA2-256s | NIST FIPS 205 (L5) | Hash-Based | 64 | 29792 | 151.436 | 1978.191 | 2.591 |
| Hybrid ECDSA + ML-DSA-65 | Transition Hybrid | ECC + Lattice | 1985 | 3377 | 0.392 | 0.741 | 0.264 |

### 2. Bitcoin Block-Space & Migration Throughput Impact (1-in-2-out P2MR)

| Scheme | Witness (B) | Est. vsize (vB) | Fee @10 sat/vB | Fee @50 sat/vB | Fee @100 sat/vB | Max tx/block | Days for 10M UTXOs (100% blocks) |
|---|---:|---:|---:|---:|---:|---:|---:|
| BIP-340 Schnorr (baseline) | 140 | 172 | 1720 sats | 8600 sats | 17200 sats | 5813 | 11.9 d |
| ECDSA secp256k1 (baseline) | 141 | 173 | 1730 sats | 8650 sats | 17300 sats | 5780 | 12.0 d |
| ML-DSA-44 | 3776 | 1081 | 10810 sats | 54050 sats | 108100 sats | 925 | 75.1 d |
| ML-DSA-65 | 5305 | 1464 | 14640 sats | 73200 sats | 146400 sats | 683 | 101.7 d |
| ML-DSA-87 | 7263 | 1953 | 19530 sats | 97650 sats | 195300 sats | 512 | 135.6 d |
| FN-DSA-512 (Falcon) | 1607 | 539 | 5390 sats | 26950 sats | 53900 sats | 1855 | 37.4 d |
| FN-DSA-1024 (Falcon) | 3117 | 917 | 9170 sats | 45850 sats | 91700 sats | 1090 | 63.7 d |
| SLH-DSA-SHA2-128s | 7932 | 2120 | 21200 sats | 106000 sats | 212000 sats | 471 | 147.4 d |
| SLH-DSA-SHA2-256s | 29900 | 7612 | 76120 sats | 380600 sats | 761200 sats | 131 | 530.1 d |
| Hybrid ECDSA + ML-DSA-65 | 5406 | 1489 | 14890 sats | 74450 sats | 148900 sats | 671 | 103.5 d |

---

## Key Engineering Observations

1. **Verification CPU is NOT the primary bottleneck for lattice schemes; witness weight is.** On pure Rust without custom AVX2 assembly, `FN-DSA-512` verifies in `0.017 ms` and `ML-DSA-65` in `0.182 ms` (comparable to or faster than pure-Rust `k256` BIP-340 Schnorr at `0.212 ms`). However, block-space throughput drops by **3.1x** for `FN-DSA-512` (`1,855 tx/block`) and **8.5x** for `ML-DSA-65` (`683 tx/block`) under the current 1/4 witness discount.
2. **Hybrid transition overhead is negligible relative to pure lattice.** Combining `ECDSA + ML-DSA-65` adds only `+25 vB` (`1,489 vB` vs `1,464 vB`, `<1.8%`) over pure `ML-DSA-65`, making hybrid signing cheap during a transition window if both classical and PQ assumptions are desired.
3. **Hash-based fallback (`SLH-DSA-SHA2-128s`) is viable as a conservative backup but severe at Level 5.** `SLH-DSA-SHA2-128s` (`2,120 vB`, `1.212 ms` verify) is ~1.45x the vsize of `ML-DSA-65`, whereas `SLH-DSA-SHA2-256s` (`7,612 vB`, `131 tx/block`) would consume >530 days of 100% block space for 10M 1-in-2-out transactions.
4. **Signing latency matters for hardware signers.** `SLH-DSA-SHA2-128s` signing takes `~1.35 s` on a desktop CPU (and far longer on constrained MCU hardware wallets), whereas `ML-DSA-65` (`0.83 ms`) and `FN-DSA-512` (`0.26 ms`, noting floating-point caveats in hardware) are sub-millisecond.

---

## Reproducing Locally (100% Offline)

```bash
git clone https://github.com/qnexora/bitcoin-pqc-toolkit.git
cd bitcoin-pqc-toolkit
cargo build --release -p qw-btc-cli

# Reproduce the 10-algorithm benchmark
./target/release/qw-btc-cli benchmark --iterations 20

# Test offline BIP-362 classification (address and raw scriptPubKey)
./target/release/qw-btc-cli classify bc1p0xlxvlhemja6c4dqv22uapctqupfhlxm9h8z3k2e72q4k9hcz7vqzk5jj0
./target/release/qw-btc-cli audit-file examples/sample-btc-inventory.csv
```

---

## Open Questions for Feedback

1. **Multi-input consolidation & witness discount modeling:** For wallet migration planners, what representative input/output consolidation shapes (e.g., 5-in-1-out, 20-in-1-out) and candidate witness-discount ratios (e.g., 1/4 vs 1/8 vs 1/16) would be most useful to add next to the benchmark suite?
2. **BIP-362 fail-closed edge cases:** In `qw-risk-engine::bip362`, we classify hash-commitment outputs (`P2PKH`, `P2WPKH`, `P2SH`, `P2WSH`) with unknown spend history as `UNDETERMINED` (never `NOT_EXPOSED`), and classify `P2MR` as `EXPOSED_ON_SPEND` until PQ leaf opcodes are activated. Are there subtle descriptor / script-tree edge cases (such as Miniscript policies mixing hash-locked and key-locked branches) that we should capture as explicit test vectors?
3. **SLH-DSA parameter variants:** Would benchmarking `SLH-DSA-SHA2-128f` / `SLH-DSA-SHAKE-128s` alongside stateful hash-based schemes (XMSS/LMS) add meaningful signal for the current BIP discussions?

Feedback, corrections, and additional test vectors are very welcome.

-------------------------

