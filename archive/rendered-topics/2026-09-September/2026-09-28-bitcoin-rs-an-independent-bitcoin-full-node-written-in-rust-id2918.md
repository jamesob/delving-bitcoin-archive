# Bitcoin-rs: an independent Bitcoin full node written in Rust

gosunuts | 2026-09-28 10:13:17 UTC | #1

I’d like to share early work on [bitcoin-rs](https://github.com/gosuda/bitcoin-rs), an independent Bitcoin full node written in Rust.

Like [btcd](https://github.com/btcsuite/btcd), it's an independent implementation, built to explore architectural and performance changes that are difficult to pursue within Bitcoin Core while remaining externally verifiable.

Some of the main differences are:

1. Integrated UTXO and script-index model — the node owns the canonical UTXO set used for validation. It also provides a read-only, Esplora-compatible script index for common wallet and explorer queries, reducing reliance on separate Electrum indexers.
2. Modular architecture with explicit failure boundaries — consensus, chainstate, storage, networking, mempool, indexing, and orchestration are kept deliberately small and separated, so failures and implementation complexity stay contained instead of propagating across the node.
3. Whole-node performance — synchronization, storage, memory usage, concurrency, I/O, and indexing are optimized together, with the goal of achieving competitive whole-node performance against Bitcoin Core.
4. Native and kernel-backed script validation — script validation can run either through bitcoin-rs’s native Rust implementation or through libbitcoinkernel. The kernel path can also be used as an oracle to cross-check the native implementation.

We are also building out a verification framework around multiple independent references. The plan is to use libbitcoinkernel as a consensus reference path, bitcoinfuzz for differential and adversarial testing, Bitcoin Core's qa-assets corpus for known edge cases, and our own regression tests and whole-node benchmarks for synchronization, reorgs, recovery, storage, and performance.

The goal is to steadily increase confidence in both correctness and performance claims by making the inputs, workloads, configurations, and results reproducible against Bitcoin Core.

Feedback and independent verification of the architecture and, especially, the verification approach would be very welcome.

Repository:

https://github.com/gosuda/bitcoin-rs

Live mainnet explorer:

https://bitcoin-rs-explorer.gosunuts.xyz

-------------------------

alexanderwiederin | 2026-10-13 09:28:25 UTC | #2

Nice, great to see this!

I ran into an issue getting it running on mainnet: header sync stays stuck at height 0. I opened an issue here: https://github.com/gosuda/bitcoin-rs/issues/1567

I would love to hear about your experience integrating libbitcoinkernel. What worked well, and where did you run into friction? If there's anything we can do to make that experience better, I would be glad to know.

-------------------------

gosunuts | 2026-10-16 10:05:25 UTC | #3

Thanks for trying bitcoin-rs and reporting [#1567](https://github.com/gosuda/bitcoin-rs/issues/1567)! We've fixed the header presync issue in [#1571](https://github.com/gosuda/bitcoin-rs/pull/1571) and [#1582](https://github.com/gosuda/bitcoin-rs/pull/1582). Could you try the latest `main` and let us know if it's working now?

Regarding `libbitcoinkernel`, we initially planned to use it directly for consensus validation. However, once we started using AI, building an independent Rust implementation became much more practical, with more room for performance optimization and simpler cross-platform builds. We now prefer using `libbitcoinkernel` as a reference oracle for differential testing.

That said, `libbitcoinkernel` remains an important part of our project and continues to be invaluable in verifying our implementation. We really appreciate all your work on it. Thank you!

-------------------------

poyuholu | 2026-10-26 20:38:18 UTC | #4

One distinction worth making in the verification plan is that libbitcoinkernel is a compatibility oracle, but not an independent consensus implementation: it shares code with Bitcoin Core. Agreement with it can catch integration errors in bitcoin-rs, while agreement with another implementation or carefully specified test vectors provides a different kind of evidence. Recording minimized differential failures as permanent regression cases would make that distinction useful over time.

-------------------------

gosunuts | 2026-12-05 05:15:06 UTC | #5

Recent discussions around quantum threats highlight the need for faster experimentation and response in Bitcoin development.

We aim to make bitcoin-rs an independent platform for actively implementing, testing, and evaluating emerging BIPs and experimental protocol proposals, without waiting for their adoption in Bitcoin Core.

Our initial research priorities include:

* [BIP 360 — Pay-to-Merkle-Root (P2MR)](https://bips.dev/360/)

* [BIP 361 — Post-Quantum Migration and Legacy Signature Sunset](https://bips.dev/361/)

* [BIP 362 — Output Public Key Exposure Classification](https://github.com/bitcoin/bips/pull/2294)

* [BIP 54 — Consensus Cleanup](https://bips.dev/54/)

* [BIP 95 — Testnet5](https://bips.dev/95/)

* [SHRINCS](https://delvingbitcoin.org/t/shrincs-324-byte-stateful-post-quantum-signatures-with-static-backups/2158) and emerging post-quantum signature proposals

If you are working on a BIP or an early-stage protocol proposal, please feel free to open an issue or submit a PR to bitcoin-rs, even if your proposal has not yet received a BIP number.

We are eager to explore and adopt promising proposals and contribute to the broader Bitcoin ecosystem by shortening the feedback loop between research and implementation.

https://github.com/gosuda/bitcoin-rs/issues

-------------------------

