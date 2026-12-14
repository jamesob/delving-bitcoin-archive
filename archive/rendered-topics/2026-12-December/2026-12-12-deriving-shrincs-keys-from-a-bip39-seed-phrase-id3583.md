# Deriving SHRINCS keys from a BIP39 seed phrase

21Fruits | 2026-12-12 09:35:41 UTC | #1

In the [cryptography upgrade thread](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/209), @kassandra asked whether there is any public work on deriving SHRINCS keys from a BIP39 seed phrase. As new users we cannot reply there any more, so we open this topic. The question also concerns us in our hardware wallet development.

As far as we understand the current SHRINCS specification, no deterministic key derivation is defined so far. This applies to `4a01ad5` as well as to [#167](https://github.com/SHRINCS/shrincs-bip/pull/167). Key generation expects 48 bytes (`sk_seed`, `sk_prf` and `pk_seed`, 16 bytes each) and the two bytes of the tree structure (`sf_structure`). How this key material is generated or derived is left to the implementation.

Besides the limits already discussed in that thread regarding [unhardened derivation](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/183) and a possible [decoupling of the stateless and stateful parts](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/184), we see four SHRINCS-specific aspects a derivation standard should take into account.

**1. Restoring the key does not restore the state**

In our view this is the most important difference from BIP32. A derivation restores the key material, never the counter; the specification explicitly forbids backing up and restoring state counters. A derivation standard has to reflect this: a key restored from the seed phrase signs only statelessly. The signature size then grows from 548 bytes (shallowest leaf) to 5,777 bytes.

**2. The tree structure is part of the key's identity**

A different `sf_structure` gives a different public key. A derivation standard would therefore have to bind the tree structure unambiguously to the derivation path or back it up as additional information. Restoring from the seed phrase alone requires that the assignment of the tree structure is deterministic and standardized as well.

**3. Computational cost of key generation**

In our implementation on the ESP32-P4, using its SHA peripheral, we measured these key generation times:

| Tree structure | Key generation |
|---|---|
| UXMSS 5 | 0.70 s |
| UXMSS 31 | 0.72 s |
| BXMSS 10 | 1.94 s |

For UXMSS most of it is the roughly 292,000 hash compressions for the stateless root; for BXMSS 10 about 530,000 more are added for its 1,024 leaves. Measurement details: [shrincs-c, firmware README](https://github.com/21Fruits/shrincs-c/blob/7642f1dc5c0283382c2dc53a8838b6cfc1edfec5/firmware/esp32p4/README.md#on-a-board-waveshare-esp32-p4-pico)

While classic BIP32 derivations can typically take microseconds, SHRINCS adds considerable cost per fully generated key pair. This should be taken into account especially for address generation, wallet recovery and hardware signers.

**4. Limits for watch-only wallets**

As already mentioned in that thread, there is no unhardened public key derivation comparable to BIP32. A classic xpub-based watch-only architecture therefore cannot be carried over to SHRINCS directly. Instead, the public keys would have to be generated, exported and provided to the watch-only wallet one by one.

**Our experimental groundwork so far**

Independently of SHRINCS, we have internally developed a first experimental approach for deterministically deriving ML-DSA and SLH-DSA keys from a BIP39 seed phrase. It is based on a hardened BIP32 node below `m/20561'/…`. The basic mechanism follows BIP85, and the key material is expanded with HKDF-SHA512 and scheme-specific domain separation. Our Python reference implementation uses only the standard library. The corresponding C implementation gives byte-identical results to the Python reference for twelve test vectors based on BIP39 test words.

Expanding the 48 bytes SHRINCS needs in the same way would be an obvious next step in our view. However, we have neither implemented nor validated this so far. The purpose number `20561'` we use experimentally is not registered either. This is explicitly internal groundwork, not a published standardization proposal.

**A further thought**

In our view it could make sense not to define only a SHRINCS-specific derivation, but a general, versioned standard, common to several schemes, for deterministically deriving keys for post-quantum schemes from BIP39 seed phrases. It could define common requirements such as hardened derivation, domain separation, scheme identification, parameter sets and reproducible test vectors. For stateful schemes such as SHRINCS it would additionally need binding rules for state management, recovery and the fallback to stateless signatures.

This might achieve interoperability comparable to what BIP32, BIP43 and BIP44 provide for classic Bitcoin wallets today, while taking the fundamentally different cryptographic properties into account.

Are there already further considerations or concrete standardization drafts on this? We would be interested in contributing our implementation experience and experimental results to such a discussion.

_Written by us in German, translated with AI assistance._

-------------------------

bruce-104 | 2026-12-14 10:21:09 UTC | #2

Hi,

Thanks for raising the distinction between restoring the key and restoring the signing state. In my tests against SHRINCS main (`aba7b302`), the same 48 bytes of seed material and tree configuration reproduced both test public keys and byte-identical 5,777-byte stateless signatures. The stateful signer refused to sign when the counter state was missing or uncertain.

I’d suggest a recovery vector with fixed seed material and tree configuration, an expected public key and stateless signature, and a check that changing the tree configuration produces a different public key. Another implementation could then verify recovery without assuming a BIP39 derivation scheme or restoring a signing counter. I have a synthetic fixture I can share if useful.

As a separate stateless comparison, an independent ML-DSA-44 implementation restored the same receive and change addresses from a synthetic backup, and a seed-free watch-only view found the same outputs. That seems like a useful check for wallet-level recovery vectors too.

The related stateful signing benchmarks are in [SHRINCS #174](https://github.com/SHRINCS/shrincs-bip/issues/174), separate from these recovery tests.

Thanks,

Bruce

-------------------------

bruce-104 | 2026-12-14 11:31:07 UTC | #3

Following up on the recovery vector I mentioned above, here's a [link to the synthetic fixture and a small replay script](https://gist.github.com/bruce-104/7ff6dabde6a654b6dd64f51d78e020ff). I checked it against the SHRINCS reference at `aba7b302`. It uses 48 fixed, public test bytes and tree configuration `010a`.

| Check | Result |
|----|----|
| Regenerate the key from the same inputs | Full public key matches byte for byte |
| Regenerate the stateless signature for the fixed test message | All 5,777 bytes match |
| Verify the signature against the expected key | Accepted |
| Verify the same signature against the key derived with configuration `0109` | Rejected |

The vector starts at raw seed material. It doesn’t propose a BIP39 derivation path or try to reconstruct a stateful signing counter. In separate tests, the stateful signer refused to sign when the counter state was missing or uncertain.

If anyone has an independent implementation, I’d be interested to know whether it reproduces the full public key and stateless signature byte for byte.

Thanks,

Bruce

https://gist.github.com/bruce-104/7ff6dabde6a654b6dd64f51d78e020ff

-------------------------

