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

AdamISZ | 2026-12-09 17:14:26 UTC | #2

Have you done comparisons with SHRINCS? Also P-521 perhaps?

-------------------------

mansonz | 2026-12-09 19:33:41 UTC | #3

I have SHRINCS numbers for the same depth-1 P2MR payment (one input, two outputs), and my weights for the other schemes agree with @AntPower's to within a byte. @Zaenus and I first posted these in 2749 (his verification times in [2749/43](https://delvingbitcoin.org/t/2749/43), my weights in [2749/46](https://delvingbitcoin.org/t/2749/46)), and here I've put the two together to check whether today's weight rules already pay for the extra verification work.

The verification numbers are from @Zaenus's measurements on one machine, with libsecp256k1 for Schnorr and OpenSSL 3.5 for ML-DSA and SLH-DSA, and are given as how many Schnorr verifications each one is worth. For SHRINCS he converted the spec's worst-case compression counts using how many SHA-256 compressions one Schnorr verification is worth, which is about 599 with SHA-NI, about 197 without it, and 127 in the SHRINCS spec's own figure, so the SHRINCS rows have three numbers in that order.

| Scheme | Weight vs P2TR | Payments per block | Verification vs Schnorr |
|---|---|---|---|
| SHRINCS stateful | 1.93x | 3,367 | 0.85 / 2.6 / 4.0 |
| SHRINCS stateless | 10.42x | 623 | 4.7 / 14.2 / 22 |
| ML-DSA-44 | 7.02x | 924 | 3.6 |
| ML-DSA-65 | 9.51x | 683 | 5.5 |
| ML-DSA-87 | 12.69x | 511 | 8.5 |
| Falcon-512 | 3.50x | 1,853 | - |
| SLH-DSA-SHA2-128s | 13.76x | 471 | 9.7 |
| SLH-DSA-SHA2-128f | 28.75x | 225 | 28.4 |

The SHRINCS stateful row is for the first signature, which is the smallest one at 548 bytes, and each signature after that gets about 16 bytes bigger.

If you multiply the payments per block by the verification cost, you get how long it takes to verify all the signatures in a block holding nothing but that payment, counted in Schnorr verifications:

| Block filled with | Schnorr-equivalents |
|---|---|
| P2TR | 6,493 |
| SHRINCS stateful | 2,862 / 8,754 / 13,468 |
| SHRINCS stateless | 2,928 / 8,847 / 13,706 |
| ML-DSA-44 | 3,326 |
| ML-DSA-87 | 4,344 |
| SLH-DSA-SHA2-128f | 6,390 |

Thus, with SHA-NI a block of SHRINCS payments is faster to verify than a block of P2TR payments, and without SHA-NI it takes about 1.4x as long (or about 2x using the spec's figure). I'll note that the stateful row is a bit high, since it uses the weight of the first signature, which is the smallest, with the worst-case verification cost.

However, a block full of P2TR payments isn't actually the worst case today, since with tapscript's validation budget (50 plus the witness size, 50 per signature check) a block can already ask for about 80,000 Schnorr verifications, which is way more than any of the blocks above. If PQ signature checks were charged against that same budget, this is how many Schnorr verifications each input's witness would pay for, compared to what its signature actually costs to verify:

| Scheme | Witness size | Budget (Schnorr-equivalents) | Actual cost |
|---|---|---|---|
| SHRINCS stateful | 638 B | 13 | 0.85 - 4.0 |
| SHRINCS stateless | 5,867 B | 118 | 4.7 - 22 |
| ML-DSA-44 | 3,777 B | 76 | 3.6 |
| SLH-DSA-SHA2-128f | 17,161 B | 344 | 28.4 |

So with one signature check per input, every scheme's witness pays for its own verification at least 3 times over, with the closest being stateful SHRINCS using the spec's figure (13 vs 4.0). This is one machine and single verifications only, and we haven't done P-521, the hybrid leaves from [3338](https://delvingbitcoin.org/t/3338), or multisig yet.

The weights are from [pqweight](https://github.com/zachmanson/pqweight) at commit [`e81efbb`](https://github.com/zachmanson/pqweight/commit/e81efbbe80ce6d67a1cd25ebe9a3b82d04228e81), where `cargo run -p pqweight-cli -- table` prints all of them (the witness sizes are the weight minus the 550 WU for the rest of the payment), and the verification code is in [Zaenus/btc-safe](https://github.com/Zaenus/btc-safe).

-------------------------

Faycal | 2026-12-09 20:04:15 UTC | #4

@mansonz
Please consider adding these two rows to your tables, from the following study I posted today [Reducing the stateless SHRINCS signature
  size](https://delvingbitcoin.org/t/reducing-the-stateless-shrincs-signature-size-constructions-trade-offs-and-open-research/3454). 

Both are stateless designs at the draft's 2^40 budget, priced with its own cost model, and placed in your payment with your overheads (90 B of witness beyond the signature, 550 WU for the rest) and @Zaenus 's conversions:

  | Stateless signature | Size | Weight vs P2TR | Payments per block | Verify, worst case (Schnorr-eq.) | Block filled with it (Schnorr-eq.) |
  |---|---:|---:|---:|---|---|
  | SHRINCS draft | 5,777 B | 10.42x | 623 | 4.7 / 14.2 / 22 | 2,928 / 8,847 / 13,706 |
  | Mixed layers | 5,131 B | 9.37x | 693 | 2.6 / 8.0 / 12.4 | 1,802 / 5,544 / 8,593 |
  | Fixed-sum chains, message filter | 4,987 B | 9.13x | 710 | 3.8 / 11.4 / 17.7 | 2,698 / 8,094 / 12,567 |

  The mixed-layer design gives 11% more payments per block, and without SHA-NI a block of it verifies in fewer Schnorr-equivalents than a block of P2TR payments (5,544 against 6,493). The
  4,987-byte design is smaller still, but costs more than the draft on an average valid signature.

  Both use the checksum-free, fixed-sum one-time signature that the draft already has on its stateful path, plus a message filter on FORS. Neither is FIPS 205, and their security figures are a
  classical accounting only for now. In that topic, I also describe a way for several inputs under one key to share 704 bytes per added input.

-------------------------

AntPower | 2026-12-10 10:54:27 UTC | #5

 Great question — we have not added live CPU timing benchmarks for **SHRINCS** or **P-521** to `qw-btc-cli` yet (the current CLI only wraps `k256` plus the NIST `fips204` / `fips205` / `fn-dsa` Rust crates).

 However, applying the exact same **1-in-2-out depth-1 P2MR** weight model (`base = 137 B`, `control_block = 33 B`, 1/4 SegWit witness discount, 4M WU blocks) gives a useful side-by-side block-space
    projection against our measured baselines:

| Scheme / Spend Path | PubKey (B) | Sig (B) | Est. Witness (B) | Est. vsize (vB) | Max tx/block | Days for 10M UTXOs (100% blocks) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| BIP-340 Schnorr (measured ref) | 32 | 64 | 140 | 172 | 5,813 | 11.9 d |
| **P-521** (transitional path, x-only / 132 B sig) | 66 | 132 | 242 | 198 | 5,050 | 13.8 d |
| **SHRINCS** stateful happy path (324 B variant) | 32 | 324 | 400 | 237 | 4,219 | 16.5 d |
| **SHRINCS** stateful happy path (548 B variant) | 32 | 548 | 624 | 293 | 3,412 | 20.4 d |
| FN-DSA-512 (measured ref) | 897 | 666 | 1,607 | 539 | 1,855 | 37.4 d |
| ML-DSA-65 (measured ref) | 1,952 | 3,309 | 5,305 | 1,464 | 683 | 101.7 d |
| **SHRINCS** stateless fallback (5,777 B variant) | 32 | 5,777 | 5,853 | 1,601 | 624 | 111.3 d |
| SLH-DSA-SHA2-128s (measured ref) | 32 | 7,856 | 7,932 | 2,120 | 471 | 147.4 d |

 Two things stand out immediately from this comparison:

1. **Dual-leaf P2MR fits P-521 + SHRINCS cleanly with no extra Merkle depth**: Putting a P-521 transitional leaf and a SHRINCS fallback leaf as the two leaves of a depth-1 P2MR tree keeps the control block
    at **33 bytes** (replacing our unspendable `OP_RETURN` padding leaf), keeping the P-521 happy path at only **+15% vsize** over BIP-340 Schnorr (`198 vB` vs `172 vB`) while retaining a hash-based fallback if     a future soft-fork tripwire disables P-521.
    
2. **SHRINCS bridges the block-space gap dramatically on the stateful path**: Even the `548 B` stateful variant (`293 vB`, `3,412 tx/block`) is roughly 1.8x smaller than `FN-DSA-512` and roughly 5x smaller than `ML-DSA-65`, while its `5,777 B` stateless fallback (`1,601 vB`) still beats `SLH-DSA-SHA2-128s` (`2,120 vB`) by roughly 24% under hash-only assumptions.

 I would like to add real Rust CPU + vsize benchmarks for both **P-521** (via `p521`) and **SHRINCS** in a follow-up update to `qw-btc-cli`. If you have a preferred canonical SHRINCS reference implementation
    or specific stateful/stateless parameter set (including recent stateless compaction variants) you'd like included in the table, please share a link!

-------------------------

AntPower | 2026-12-10 11:05:34 UTC | #6

Thank you for the independent cross-check and for combining the `pqweight` weights with `@Zaenus`'s verification ratios from thread 2749 — seeing the 1-in-2-out depth-1 P2MR weights match to within a byte across `ML-DSA-44/65/87`, `Falcon-512`, and `SLH-DSA-SHA2-128s` is really reassuring.

Two points in your analysis are especially important corrections/additions to my original table:

1. **Pure-Rust `k256` vs. `libsecp256k1` baseline**: In my original post, comparing pure-Rust `fips204` against pure-Rust `k256` (`0.212 ms`) made `ML-DSA-65` look slightly faster than Schnorr, which understates how fast Bitcoin Core's `libsecp256k1` actually is. Using `@Zaenus`'s `libsecp256k1` baseline (`3.6x–8.5x` for ML-DSA, `0.85x–4.0x` for stateful SHRINCS, `4.7x–22x` for stateless SHRINCS) gives a much more realistic view of node CPU impact — and makes your tapscript validation-budget check (`50 + witness_size`, 50 per sigop) the decisive DoS-safety result: even against `libsecp256k1`, every scheme's witness still pays for its own verification at least 3x over (with first-signature stateful SHRINCS as the tightest case at `13` vs `4.0`, and later signatures only getting wider by about 16 bytes per spend).
2. **Exact witness accounting & stateful growth**: Good catch noting both the exact `638 B` first-signature stateful SHRINCS witness (`3,367 tx/block`) and the worst-case pairing (smallest first signature + worst-case compression count). That's a much sharper way to evaluate DoS bounds than using a static signature size.

I'll review `pqweight` (`e81efbb`) and `Zaenus/btc-safe` so our `qw-btc-cli` accounting stays aligned byte-for-byte (including the 550 WU non-witness baseline), and look at covering the remaining gaps you noted — **P-521**, the **hybrid leaves from thread 3338**, and **k-of-n multisig / multi-input** weight + validation-budget comparisons — against a `libsecp256k1` Schnorr baseline rather than pure-Rust `k256`.

-------------------------

AntPower | 2026-12-10 11:18:04 UTC | #7

Thanks for sharing your study here — two numbers in your table jump out immediately when set beside our earlier benchmarks:

1. **Stateless hash-based parity with `ML-DSA-65`**: At `5,131 B` (`693` payments/block), the mixed-layer stateless fallback actually nudges slightly ahead of `ML-DSA-65` (`683` payments/block) in block-space throughput while verifying faster than a full P2TR block even without SHA-NI (`5,544` vs `6,493` Schnorr-equivalents).
2. **Multi-input consolidation (`704 B` shared per added input)**: This directly connects to Open Question 1 in the OP about multi-input UTXO sweeps (e.g., 5-in-1-out / 20-in-1-out consolidation) — same-key sharing could meaningfully change migration fee budgets for wallets consolidating exposed UTXOs.

I'll read through your *Reducing the stateless SHRINCS signature size* topic in detail. When we extend `qw-btc-cli benchmark` with multi-input consolidation and SHRINCS variants, I'll make sure any non-FIPS-205 research variants are clearly labeled alongside their classical-only security accounting caveat.

-------------------------

Faycal | 2026-12-10 19:36:33 UTC | #8

@AntPower Thanks for reading it. Some updates since my post:

1. The 5,131-byte mixed-layer design now has a working implementation: every signature is 5,131 bytes, verification costs 1,571 compressions (message plus context up to 53 bytes), and the mean signing work over 20 signatures is within one standard error of the model. Code and test vectors, including negative ones, are [here](https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/mixed-layers/impl).
2. The shared-certificate test signatures are now checked against the draft's reference code: accepted at four revisions, and its signer reproduces all nine byte for byte ([details](https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/shared-certificate/reference-check)).
3. On consolidation: the saving applies once the witness format lets inputs under one key share the certificate, so it is a choice for the upgrade's design, in the same family as cross-input signature aggregation. If it is made, twenty inputs under one key save 13,293 B net of framing (about 3,323 vB), for about 0.2% more signing work per added input.

Since you are extending qw-btc-cli, Rust timings for the 5,131-byte design beside the draft's 5,777 B would be the natural next step. The repository is Apache-2.0; issues and pull requests are welcome.

-------------------------

AntPower | 2026-12-11 16:02:50 UTC | #9

Congrats on shipping the working 5,131-byte mixed-layer implementation with negative vectors, and getting byte-for-byte reproduction of all nine shared-certificate signatures against the draft reference code — that is a solid empirical milestone.



Also appreciate the framing on consolidation: treating the grouped-witness sharing (\`13,293 B\` / roughly \`3,323 vB\` saved across 20 inputs under one key) as an explicit upgrade-level witness design choice alongside cross-input aggregation makes the trade-off much clearer.



I've bookmarked your Apache-2.0 repository and vectors. Once I wrap up our current offline BIP-362 UTXO/descriptor auditing updates in \`qw-btc-cli\`, benchmarking the 5,131-byte mixed-layer construction alongside the 5,777-byte draft (against a \`libsecp256k1\` Schnorr baseline, with the non-FIPS-205 / classical-accounting caveat clearly noted) fits nicely into our planned benchmark expansion — I'll gladly open an issue or PR if anything comes up while testing against your vectors.

-------------------------

jonathanbulkeley | 2026-12-13 05:42:02 UTC | #10

On the first open question, multi-input consolidation: I measured one case from the other end, moving *legacy* coins after a secp256k1 break, under a settlement rule I've posted here: evidence-graded settlement. After its trigger, any transaction that spends an elliptic-curve input must also include one post-quantum input. If an owner has no evidence from before the trigger, the coin first goes into an escrow output and settles after a window. That makes two transactions, each with its own post-quantum input.

I built the transactions with the prototype and had its model node validate them (not Bitcoin Core). I then replaced the stand-in post-quantum signature with SHRINCS sizes, using the same depth-1 P2MR model as above: a 50-byte leaf script and a 33-byte control block. These are the results for P2WPKH coins, compared with a one-input, one-output P2WPKH spend (110 vB):

| Signature | One coin, escrow and settlement | Per coin, 100 coins per transaction |
|----|----|----|
| SHRINCS stateful, 548 B | 726 vB (6.6×) | 222 vB (2.0×) |
| SHRINCS stateful, 4,619 B | 2,762 vB (25×) | 242 vB (2.2×) |
| Faycal's mixed-layer, 5,131 B | 3,018 vB (27×) | 244 vB (2.2×) |
| SHRINCS stateless, 5,777 B | 3,340 vB (30×) | 248 vB (2.3×) |

At 50 sat/vB and $48.5k, a single stateless spend costs about $81, so coins under roughly $800 cost more than 10% of their value to move alone. Consolidation does most of the work: one post-quantum input serves every legacy input in the transaction, whoever owns them, so the signature's cost is shared. That leaves a floor of about 217 vB per coin, because the escrow output and the settlement input each add weight per coin. This needs no change to the witness format. It is a different lever from Faycal's shared certificate, which saves about 704 B per added input under one key, and the two would add up. It also depends on someone gathering many owners' inputs, which nobody does yet.

The script is `carrier_cost.py` in the repository linked from that thread (open question 12 of the strawman). The batch size is a parameter, so it can produce the 5-in and 20-in shapes from the open question; add 5,131 to `SIGS` to reproduce Faycal's row.

The script does take the batch size as a parameter (`e5_batch(n)`), so the offer in the last line is accurate. As before, post this one after the edit to your own post and the reply to the flamer.

-------------------------

AntPower | 2026-12-13 13:47:01 UTC | #11

Thanks for running the batching numbers with `carrier_cost.py` — that directly answers Open Question 1 from the post-break recovery angle, and the amortization curve is striking.

What stands out most in your table is how strongly a shared PQ carrier input compresses the difference between signature schemes: at 100 coins per transaction, the gap between `548 B` stateful SHRINCS (`222 vB`/coin) and `5,777 B` stateless SHRINCS (`248 vB`/coin) shrinks to just `26 vB`/coin (dominated by the roughly `217 vB` per-coin escrow/settlement floor), which is what makes migrating sub-$800 UTXOs economically viable without losing over 10% to fees.

From a wallet-engineering perspective, this also highlights a clean split between two distinct regimes:

1. **Single-entity consolidation (custodians / exchanges / large wallets):** Batching 20–100 legacy inputs owned by the same entity behind one PQ carrier input captures that `222–248 vB`/coin floor immediately, without needing multi-party coordination.
2. **Independent retail UTXOs:** Pre-break proactive sweeps can still prioritize privacy-preserving UTXO grouping (avoiding naive common-input-ownership clustering), whereas post-break emergency recovery for small UTXOs would likely need a CoinJoin-style batching coordinator to share the carrier input without pricing out small holders.

I'll take a look at `carrier_cost.py` when we add 5-in / 20-in consolidation modeling to `qw-btc-cli benchmark`, keeping pre-break sweeps and post-break shared-carrier batching clearly separated in the output.

-------------------------

jonathanbulkeley | 2026-12-13 16:22:30 UTC | #12

Thanks, and I agree with the split into the two regimes. Since you're adding the 5-in and 20-in shapes, here they are from the same script (vB per coin, escrow and settlement, every transaction validated by the prototype's model node):

| Coins per transaction | 548 B | 4,619 B | 5,131 B | 5,777 B |
|----|----|----|----|----|
| 5 | 318 | 725 | 777 | 841 |
| 20 | 242 | 344 | 357 | 373 |

Most of the saving arrives by 20 coins: stateless falls from 3,340 vB at one coin to 373 at 20, and only to 248 at 100. So a coordinator for small holders doesn't need hundreds of participants. One detail that supports your CoinJoin comparison: legacy inputs sign with SIGHASH_ALL, so every owner in a shared batch has to sign the final transaction, which makes it interactive in the same way. And before the trigger no carrier is needed at all, so pre-break sweeps cost what they do today.

-------------------------

bruce-104 | 2026-12-14 10:59:20 UTC | #13

Hi,

Thanks for putting these comparisons together. I ran a benchmark using the same depth-one P2MR model with one input and two outputs.

The following table separates measured verification CPU from modelled transaction weight.

| Verifier | Signature | Median CPU | p95 CPU | Modelled vsize |
|----|---:|---:|---:|---:|
| Native libsecp256k1 Schnorr | 64 B | 33.57 µs | 41.91 µs | 172 vB |
| SHRINCS reference, stateful depth 1 | 548 B | 1.049 ms | 1.283 ms | 297 vB |
| SHRINCS reference, stateful depth 10 | 693 B | 1.127 ms | 1.313 ms | 334 vB |
| **Optimised SHRINCS**, stateful depth 10 | 693 B | 196.58 µs | 292.30 µs | 334 vB |
| SHRINCS reference, stateless fallback | 5,777 B | 6.97 ms | 8.20 ms | 1,605 vB |
| Retained SHRINCS build, stateless fallback | 5,777 B | 6.91 ms | 8.92 ms | 1,605 vB |
|  |  |  |  |  |


At the same 693-byte signature size, median CPU fell from 1.127 ms to 0.197 ms; stateless fallback was essentially unchanged. The SHRINCS paths still use Python, whereas Schnorr is native. These aren’t Bitcoin Core script-execution timings.

I can share the synthetic fixtures, raw timings and offline replay if useful.

A native SHRINCS verifier measured against the same libsecp256k1 baseline seems like the next useful comparison.

Thanks,

Bruce

-------------------------

