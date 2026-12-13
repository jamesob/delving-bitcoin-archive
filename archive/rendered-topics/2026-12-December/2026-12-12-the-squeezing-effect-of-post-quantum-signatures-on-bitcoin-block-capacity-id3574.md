# The Squeezing Effect of Post-Quantum Signatures on Bitcoin Block Capacity

ohyijia | 2026-12-12 03:51:21 UTC | #1

The threat of quantum computing to the elliptic-curve discrete logarithm problem has moved the post-quantum (PQ) migration of Bitcoin’s signature system from a theoretical topic into the community agenda. A central cost of migration is data volume: an ECDSA signature is about 72 bytes, while NIST-standardized and standard-track PQ signatures range from 666 to 49,856 bytes—an expansion of roughly 9× to 690×.

Holding the BIP-141 block weight limit (4,000,000 WU) fixed, we build a transaction weight model with three complementary calibration benchmarks (an empirically anchored average transaction, a 1-in-2-out standard payment transaction, and a bottom-up reference transaction) and multiple scenarios (witness discount kept/removed, 2-of-3 multisig, and BIP-360 P2MR outputs), and measure the block capacity squeeze for all 11 mainstream parameter sets of ML-DSA, SLH-DSA, and FN-DSA in a fully reproducible pipeline.

**Key findings:**

1. Even the smallest scheme, **FN-DSA-512**, cuts block throughput to about **29%–34%** of current levels (roughly **1.3–3.1 TPS** depending on the benchmark);
2. **ML-DSA-44** retains about **14%–17%** (**0.7–1.6 TPS**; calibration-sensitivity band 13%–24%), and **ML-DSA-87** falls below **10%**;
3. The hash-based **SLH-DSA** family retains under **9%**, with **SLH-DSA-256f** fitting only **35 transactions per block** (**0.06 TPS**), making it functionally unusable;
4. The squeeze deepens with input count and multisig structure—within the same benchmark, **2-of-3 multisig** raises ML-DSA-44’s capacity shrink to **16.3×** versus **9.6×** for single-sig (**1.69× amplification**);
5. The SegWit witness discount provides a roughly **3.5–3.9× buffer**, and removing it drops capacity by another **∼4×** (squeeze rising to **91%–99.7%**), making the discount a key policy lever for PQ migration;
6. Under full blocks, annual chain growth rises from about **75 GB/yr** to **164–205 GB/yr**—the squeeze manifests in throughput and the fee market rather than storage;
7. Modeled per **BIP-360 v0.13.0**, the structural overhead of P2MR outputs erodes only **0–4.0%** more capacity: the output type is a second-order issue, while the signature scheme is the first-order one.

We conclude that no NIST-standard or standard-track PQ signature can sustain Bitcoin’s current on-chain throughput without capacity expansion; the PQ migration is fundamentally a **capacity–security–decentralization trilemma** that requires an explicit trade-off between security level and capacity loss, or the concurrent introduction of capacity expansion and signature aggregation.

---

[![DOI](upload://aEAsxHi2ej0btLMi2kYbbJsgKYg.svg)](https://doi.org/10.5281/zenodo.25103584)

**Github:** [https://github.com/PyXMR2025/bitcoin-pq-squeeze](https://github.com/PyXMR2025/bitcoin-pq-squeeze)

-------------------------

gmaxwell | 2026-12-12 05:55:34 UTC | #2

It's unprofessional, impolite, and harmful to the public discourse to post this sort of conclusionary message without considering and responding the state of proposal in Bitcoin, which include [hash based signature options](https://github.com/SHRINCS/shrincs-bip/blob/9a04e765197b8699ba694a9e4be7e29d257aae34/SHRINCS.md) at a fraction of the sizes you're assuming-- 548 and 5777 bytes.  

**IMPORTANT NOTICE**: By responding to my message you hereby grant a nonexclusive, irrevocable (except as below), royalty-free, fully paid-up, worldwide patent license to make, have made, use, sell, offer for sale, and import implementations of Bitcoin (defined as any open and public system stemming from the Bitcoin genesis block) under any patent claims that you or your employer(s) have the authority to license and that are necessarily infringed by implementing any technique you have proposed on this forum, the Bitcoin development list, or in the Bitcoin Core repository. You may, at your option, terminate this license for any party that brings or threatens claims over any implementation of Bitcoin. You further certify that if you have actual knowledge of any patent encumbrance relevant to your proposals, you will disclose it, and agree that concealment of such an encumbrance as part of these standard-setting discussions constitutes serious misconduct.  If you do not wish to accept these terms you do not need to respond to this post.

-------------------------

ohyijia | 2026-12-12 06:15:19 UTC | #3

SHRINCS is still just a BIP draft, so it’s unlikely we’ll end up using it. 
And I didn’t take it into account in my analysis. My apologies.

-------------------------

gmaxwell | 2026-12-12 06:17:37 UTC | #4

I suspect you have entirely misunderstood the BIP process.

-------------------------

ohyijia | 2026-12-12 06:21:49 UTC | #5

Could you please elaborate? (my paper mainly focuses on measurement/calculation.)

-------------------------

ohyijia | 2026-12-12 10:27:18 UTC | #6

|||TPS I|TPS II|
|---|---|---|---|
|L1，q=2（340 B）|344 B|76.4% / 3.00|68.9% / 7.46|
|L1，about 580 B|584 B|61.7% / 2.42|54.3% / 5.88|
|L3，q=1（660 B）|664 B|57.9% / 2.27|50.7% / 5.49|
|5,777 B|5,781 B|11.9% / 0.47|9.7% / 1.05|

-------------------------

