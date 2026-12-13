# Hashcover and beyond: a three-tier path with SHRINCS, bigger curves, and tripwires

reardencode | 2026-12-11 22:28:35 UTC | #1

# Hashcover and beyond: a three-tier path with SHRINCS, bigger curves, and tripwires

This post presents an alternative path for the cryptography upgrade discussed in [Design for a Bitcoin cryptography upgrade](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338). It comes as three separate soft forks. Each has one or more draft BIPs, a reference implementation in Bitcoin Core, and a second independent implementation in [rbitcoin](https://github.com/rbitcoin-org/rbitcoin), a Rust full node. Both implementations pass the same shared test vectors.

In brief: P2MR is pay-to-merkle-root (BIP360), a new output type. SHRINCS is a hash-based signature scheme built only on SHA-256. bk383 and bk511 are two new elliptic curves with 383- and 511-bit fields. A tripwire is an on-chain switch: spending a special leaf publicly proves that a key type is broken, and scripts can opt into disabling keys of that type once it has tripped.

The three soft forks, or tiers:

1. **P2MR + OP_CHECKSHRINCS.** A hash-based signature in tapscript, activated together with BIP360.
2. **bk383 and bk511 keys in tapscript.** Larger elliptic curves with the same structure as secp256k1, as new `OP_CHECKSIG*` key types.
3. **OP_TRIPSIG and OP_TRIPSHRINCS.** Tripwires that each script can opt into, key by key.

**Tier 1 is exactly the Hashcover proposal** ([hashcover.org](https://hashcover.org), James O'Beirne's [Delving post](https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559) and [X post](https://x.com/jamesob/status/2131475522525831211)): P2MR plus the SHRINCS opcodes, and nothing else. Its BIP and Core branch live in the [bitcoin-hashcover](https://github.com/bitcoin-hashcover) organization. As I [said when it was announced](https://x.com/reardencode/status/2131475989620502959), I think Hashcover is the right first step. Tiers 2 and 3 are optional further soft forks: they can be adopted alongside Hashcover or not. Neither changes how SHRINCS keys work; Tier 3's only change to Tier 1 is that a 2-byte key, its dead key, can never verify.

The code is stacked: each tier's branch builds on the one before it. The deployments are not: each tier is its own soft fork and can be adopted, delayed, or dropped on its own.

* Tier 2 needs nothing from Tier 1: its keys work in P2TR script paths.
* Tier 3's opcodes can also activate alone. Each tripwire only takes effect once its key type exists, though: secp256k1's with Tier 3 itself, SHRINCS's with `OP_CHECKSHRINCS` (Tier 1), and bk383's and bk511's with Tier 2.

Like hashcover, these all operate within BIP342 tapscript (leaf version 0xc0) to minimize the cost of upgrading wallet and signing infrastructure across the industry. New signature schemes arrive through tapscript's two built-in upgrade hooks: redefining an `OP_SUCCESSx` opcode, and giving meaning to a public key length that is unknown today. Neither needs a new leaf version or output type, so every scheme works in P2TR script paths and in P2MR leaves alike. Schemes combine through ordinary script, for example:

```
<secp256k1> OP_CHECKSIGVERIFY <bk511> OP_CHECKSIGVERIFY <shrincs> OP_CHECKSHRINCS
```

## Tier 1: P2MR + OP_CHECKSHRINCS (hashcover)

[bip-checkshrincs](https://github.com/bitcoin-hashcover/bips/blob/4419bc3d6027cd6222b1774e1b37e110b4c41a2a/bip-checkshrincs.md) adds `OP_CHECKSHRINCS`, `OP_CHECKSHRINCSVERIFY` and `OP_CHECKSHRINCSADD` (0xd2–0xd4, replacing `OP_SUCCESS210`–`212`). They verify [SHRINCS](https://github.com/bitcoin/bips/pull/2407) signatures: a hash-based scheme that relies only on SHA-256, with a stateful variant (the signer keeps track of which one-time keys it has used) and a larger stateless fallback. Tier 1 activates BIP360 (P2MR) and the opcodes in one deployment, so a new output type with no bare key spend and a correspoding hash-based signature scheme activate together. The opcodes themselves do not strictly depend on P2MR: they also work in P2TR script paths, while they could activate without BIP360, there would be little reason to use SHRINCS in an output with a secp256k1 key spend path.

* **Keys and signatures.**
  * A key is the bare 48-byte SHRINCS public key.
  * Signatures commit to the BIP342 signature message with `key_version` 0x03 and the context `bitcoin/tapscript`.
  * The SHRINCS indicator byte fixes the signature's length (548 to 4,619 bytes for stateful, 5,777 for stateless), so one optional extra byte is the hash type, as in BIP342.
* **Unknown key types.** As in `OP_CHECKSIG*`, an empty key fails the script. A non-empty key of any length other than 48 bytes counts as an unknown key type, which any non-empty signature passes.
* **Large stack elements: consume, never produce.** SHRINCS signatures are larger than tapscript's 520-byte element limit. In a script that contains an `OP_CHECKSHRINCS*` opcode, elements supplied by the witness may exceed it. No opcode may create a new oversized element: copying one (`OP_DUP`, `OP_PICK`, …) or computing one that large fails the script, while moving or consuming one is allowed. So each oversized element is read at most once, and validation work stays linear in witness size, even if opcodes such as `OP_CAT` are added later.
* **Validation weight.** Tapscript gives each input a signature budget of 50 plus its witness size in bytes, and charges each check with a non-empty signature against it (50 for BIP340). An empty signature costs nothing.
  * **Weights:** from benchmarks, 75 for a stateful signature and 750 for a stateless one. The indicator byte says which before anything is hashed, so the budget is still charged before verification.
  * **Keys of unknown lengths:** not charged until a soft fork defines them. This differs from BIP342, which charges unknown key types 50.
  * **Effect:** a SHRINCS signature (548 bytes or more) adds more witness bytes than its charge, so a valid one always brings in more budget than it costs. The charge only matters when a script mixes `OP_CHECKSHRINCS*` with `OP_CHECKSIG*` checks.

Implementations:

* **Bitcoin Core:** the [`p2mr-checkshrincs`](https://github.com/bitcoin-hashcover/bitcoin/tree/p2mr-checkshrincs) branch. The SHRINCS verifier is PortlandHodl's.
* **rbitcoin:** [#2472](https://github.com/rbitcoin-org/rbitcoin/pull/2472).
* **Test vectors:** 86 script-level vectors in `script_assets_test` form.

## Tier 2: bk383 and bk511 keys in tapscript

[bip-bk-curves](https://github.com/rbitcoin-org/bips/blob/d01d3010983f1f6e0a2d97770389eca0bcc261e8/bip-bk-curves.md) specifies two curves with the same structure as secp256k1: short Weierstrass with *a* = 0, prime order, cofactor 1, and a GLV endomorphism.

* **Parameters:** they come from a rigid, published selection rule, and ECPP certificates prove the primes.
* **Encoding:** each curve leaves one spare top bit in its 48- and 64-byte encodings, which carries the *y* parity.

[bip-bk-schnorr](https://github.com/rbitcoin-org/bips/blob/d01d3010983f1f6e0a2d97770389eca0bcc261e8/bip-bk-schnorr.md) follows BIP340 over them, with full points with parity as keys, full-width hashing to scalars, and messages of any length. Signatures are 96 and 128 bytes.

[bip-bk-tapscript](https://github.com/rbitcoin-org/bips/blob/d01d3010983f1f6e0a2d97770389eca0bcc261e8/bip-bk-tapscript.md) uses BIP342's unknown-key-type hook, so it adds no opcodes, leaf versions or output types:

* 48- and 64-byte keys in `OP_CHECKSIG*` become bk383 and bk511 keys, with `key_version` 0x01 and 0x02.

The motivation is a hedge that stays within elliptic curves: a much wider margin against progress on the elliptic-curve discrete logarithm problem (ECDLP), against special-purpose hardware, and against a quantum computer that can break secp256k1 but not the larger curves. The signatures are far smaller than hash-based ones such as SHRINCS, and they combine with SHRINCS in script for users who want both.

* **Verification:** libbkcurves, a port of libsecp256k1 to both curves, measures 2.2–2.8× (bk383) and 3.2–3.9× (bk511) the cost of BIP340 verification.
* **Weights:** 147 and 195, equal to the number of witness bytes one more key+signature adds to an n-of-n script. So n-of-n with a distinct key per check never runs out of budget, and validation stays within today's worst case.
  * The exception is bk511 on machines without libbkcurves' assembly: so far, in portable C it is 4.4–5.1×, so a worst-case block of bk511 checks takes up to about 30% longer to validate than today's worst case. bip-bk-tapscript gives the numbers.
* **48-byte overlap:** SHRINCS keys are also 48 bytes. Today a 48-byte key in `OP_CHECKSIG*` is an unknown key type, so a SHRINCS key used there by mistake can be spent with any non-empty signature. After Tier 2 it is read as a bk383 key: its owner cannot sign for it, and when it happens to decode as a point, only someone able to break bk383 can. Either way, wallets must keep SHRINCS keys with `OP_CHECKSHRINCS*`. The BIP discusses separating the two lengths in consensus but does not do it.

Implementations:

* **Bitcoin Core:** [`bk-tapscript`](https://github.com/rbitcoin-org/bitcoin/tree/bk-tapscript), which vendors libbkcurves.
* **rbitcoin:** [#2473](https://github.com/rbitcoin-org/rbitcoin/pull/2473), using libbkcurves through C FFI.
* **Test vectors:** 130 shared vectors in all, 44 of them for this tier, plus the bip-bk-schnorr vectors.

## Tier 3: OP_TRIPSIG and OP_TRIPSHRINCS

[bip-tripwire](https://github.com/rbitcoin-org/bips/blob/664eb539f0b5e348cd725876d60bae87b143f1d4/bip-tripwire.md) keeps the Tripwire trigger from the cryptography upgrade thread, proposed by Pieter Wuille after an idea of Tadge Dryja. The tripwire leaf is `<K> OP_CHECKSIG`, or `<K> OP_CHECKSHRINCS` for SHRINCS, where *K* is a nothing-up-my-sleeve (NUMS) key: derived so that nobody knows its secret. A signature under *K* can only come from breaking the scheme, so spending that leaf publicly proves the key type is broken. Unlike the thread's version, honoring a trip is a per-script choice rather than mandatory. That answers the thread's main objection: with a mandatory tripwire, holders who prefer secp256k1-only paths cannot use the new output type without accepting it. Opt-in lets them.

* **Tripwires:** four, one per key type, each with its own NUMS key. They are named SIG32 (secp256k1), SIG48 (bk383), SIG64 (bk511) and SHRINCS.
* **Tripping:** anyone can put a tripwire leaf in the script tree of an output they create (P2TR today, or P2MR once BIP360 is active). Spending that leaf by script path trips the tripwire network-wide, from the next block on. It affects only keys placed behind a trip opcode. A key-path spend never trips anything and is never blocked.
* **Trip opcodes:** `OP_TRIPSIG` (0xd5) replaces the key on top of the stack with the 2-byte dead key if the SIG tripwire for its length (32, 48 or 64 bytes) has tripped, and `OP_TRIPSHRINCS` (0xd6) does the same for a 48-byte key if SHRINCS has tripped. Having one trip opcode per signature-opcode family is what lets bk383 and SHRINCS keys share the 48-byte length.
* **Dead keys:** a 2-byte key never verifies, in any tapscript. With a non-empty signature the whole script fails, so a tripped key can never be satisfied. With an empty signature the opcode acts as for any key that did not sign, so thresholds degrade instead of locking funds:

```
<secp256k1> OP_TRIPSIG OP_CHECKSIG <shrincs> OP_TRIPSHRINCS OP_CHECKSHRINCSADD 1 OP_NUMEQUAL
```

This keeps working through the SHRINCS key after secp256k1 trips.

* **Opt-in:** a trip affects only keys behind a trip opcode; scripts without the opcodes are unaffected. Holders who accept the risk of secp256k1-only paths can keep them.

Implementations:

* **Bitcoin Core:** [`tripwire`](https://github.com/rbitcoin-org/bitcoin/tree/tripwire).
* **rbitcoin:** [#2477](https://github.com/rbitcoin-org/rbitcoin/pull/2477), which records trips in a per-block sidecar.
* **Test vectors:** 319 shared vectors in all, 189 of them for this tier.

## Test vectors and the second implementation

Each Core branch dumps its functional tests into `src/test/data/pq_script_assets.json`, in the `script_assets_test` format: a transaction, its prevouts, flags, and a valid or invalid witness with the expected error.

* Each entry lists the deployments it `requires`, so an implementation of only some tiers can run the entries that apply to it.
* rbitcoin runs every entry of each tier and must accept or reject exactly as Core does.
* Mutating the consensus constants, for example a validation weight off by one or a wrong `key_version`, fails the vectors.

## Status and open questions

Everything is a draft; deployment parameters are TBD, and the opcode values are provisional (chosen to avoid every `OP_SUCCESSx` used by merged BIPs and open BIP pull requests). I'd especially welcome feedback on:

* the consume-but-never-produce rule for large elements, and whether it is the right way to admit large signatures into tapscript;
* the SHRINCS weights, 75 and 750, and leaving unknown key lengths uncharged;
* the bk curves' selection rule, and whether bk511's weight of 195 is acceptable given its 4.4–5.1× cost on portable builds;
* the 48-byte overlap between bk383 and SHRINCS keys;
* an opt-in, per-key tripwire versus the mandatory one.

Thanks to PortlandHodl for the SHRINCS verifier in Core, Ethan Tuttle for edits to bip-checkshrincs, fractalencrypt for reviewing the bk curves and BIPs, the SHRINCS authors, and everyone else engaging in this conversation about bitcoin's future.

-------------------------

zipadoodlez | 2026-12-12 20:58:28 UTC | #2

Appreciate you writing up the detailed proposal, and splitting it up into digestable bites, which should help in adoption. The p2mr direction first makes sense regardless of how the LLM story shapes out.

I am wary however about bundling SHRINCS in with tier 1: the security analysis is only 3 weeks old and the parameters are still not settled.

Tier 2 and beyond are worthy of drafting, but perhaps not sequence yet, despite credible parties pushing for them.

Why wouldn't we begin with the first half of your tier 1 (p2mr), along with support for SLH-DSA/SPHINCS+? Yes it does take more block space, but granted, this will only be required in the hypothetical post-quantum future. What it does do is simplify the proposal *significantly*.

The cost is only 36% more blockspace for a pq spend, but 3x less verifier surface. Plus SPHINCS+ support is still progress towards SHRINCS rather than a detour.

Thoughts?

-------------------------

