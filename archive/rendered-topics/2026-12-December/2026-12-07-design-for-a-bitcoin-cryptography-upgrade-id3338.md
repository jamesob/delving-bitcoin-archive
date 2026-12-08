# Design for a Bitcoin cryptography upgrade

AntoineP | 2026-12-07 22:58:47 UTC | #1

Andrew, Cory, Greg, Jonas, Matt, Michael, Murch, Pieter, Tim and I have been collaborating closely with the intention of producing BIP drafts (with code) for a proposal addressing the recently [claimed cryptanalysis breakthrough](https://www.anthropic.com/news/joint-statement-cryptography). We would like to share a concrete high level design around these lines.

Bitcoin was created with a set of cryptographic assumptions, and none has ever been removed. Confidence in one of these assumptions, secp256k1's ECDLP, seems to be eroding today, which may undermine Bitcoin's value proposition. To address that, we propose a way to move to more conservative cryptographic assumptions.

We are not the only ones working on this. Building on the past few years of research and development towards a practical migration to PQ cryptographic assumptions, many in the technical community have been investigating appropriate responses and appear to be arriving at similar ideas. See for instance Laolu’s [recent post](https://gnusha.org/pi/bitcoindev/CAO3Pvs_sXvnAVzVbzUmhFggqbYe6jcc571g=YVacoKiDxAqPXQ@mail.gmail.com/) to the mailing list, and numerous discussions among experts on social networks.

Thus, we propose a Merkle tree of Tapscript-like Scripts (like P2MR), with [SHRINCS](https://github.com/SHRINCS/shrincs-bip/blob/f6ec72bce4835a4b881a759c464c34c1aeb6d7a8/SHRINCS.md) as a cornerstone, and a P-521 (secp521r1) option to ease adoption.

SHRINCS is intended as a permanent foundation for Bitcoin’s signature security. P-521 complements it for as long as elliptic curves remain secure: it lets us maintain the properties of elliptic curves many of us rely on, such as small signatures, homomorphic key derivation (BIP32 xpubs and related schemes) and benefits from the community’s 15+ years of experience building on top of elliptic curves.

This combination addresses immediate concerns about the security of 256-bit elliptic curves while providing a conservative foundation for Bitcoin’s long-term security in the face of future advances in cryptanalysis and emergence of cryptographically relevant quantum computers. It is consistent with the [US government advisories](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) and the actions of [Google](https://blog.google/security/keeping-https-connections-safe-in-chrome), [Microsoft](https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge) and [OpenSSH](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8).

### Details

We propose introducing an output type that commits to the root of a Merkle tree of scripts (like P2MR), with two different leaf versions available. Signatures in the first leaf version (PQC leaves) are either SHRINCS, or a hybrid SHRINCS+P-521. Signatures in the second leaf version (ECC leaves) are P-521. ECC leaves may be disabled in a later soft fork if/when funds secured solely by P-521 are at imminent risk of being stolen, and this expectation is enshrined with a [Tripwire](https://gnusha.org/pi/bitcoindev/td8wPWxRVg0rQIdP41uibTvWuIoCvGYpvfX022TaDurf-qu1TMm1TmWogw-JTs4C7Mt-97cvJCBW66z4g-Vc2fsSoo-Qxfm8Lcnd384Uink=@wuille.net/) to disable that leaf version. Therefore wallets must provide a SHRINCS spending path to prevent funds from becoming unspendable if/when this soft fork is deployed or the Tripwire is tripped.

![image|688x500](upload://tXUuu4fnJW0FRBGpeWHTX7oxVgP.png)

### Rationale

**Why P-521?**

P-521 is the largest standardized prime-field elliptic curve. Using a standardized curve reduces migration friction, which is critical to its success. [Recent discoveries](https://www.anthropic.com/research/ecdsa-curve-origins) revealed the origins of the curve’s parameters, making it exceedingly unlikely they were chosen with intentional weaknesses.

**Why not P-384 instead?**

Once relied upon, it is very hard to remove security assumptions from Bitcoin. We would rather err on the side of safety to reduce the likelihood of another migration in the short term. Given recent concerns about the security of elliptic curve cryptography, we believe the additional security margin offered by P-521 is warranted.

**Why not P-384 as an additional option?**

Given the availability of P-521, we do not believe the benefits of also supporting P-384 justify the added complexity and potential cost of coordinating its eventual disabling.

**Why add a Tripwire / an expectation of disabling for the P-521 spending path?**

This is a migration attempt to new cryptography, but we cannot assume in today’s climate that it will be the last one, as P-521 may be subject to CRQCs or breakthroughs in classical cryptanalysis. We have an opportunity however to make future upgrades less painful. By establishing an expectation that all P-521 uses come with an emergency SHRINCS-based branch, the aim is for the future Bitcoin ecosystem to have the option to disable the P-521 leaves without confiscation.

[Tripwire](https://gnusha.org/pi/bitcoindev/td8wPWxRVg0rQIdP41uibTvWuIoCvGYpvfX022TaDurf-qu1TMm1TmWogw-JTs4C7Mt-97cvJCBW66z4g-Vc2fsSoo-Qxfm8Lcnd384Uink=@wuille.net/) is a way to build that expectation into the consensus rules, so no ambiguity can exist about the fact that P-521 disabling is expected in case of a cryptographic break. It is not a security mechanism as it can only be triggered by a benign ECDLP breaker. Instead, it is a game-theoretical mechanism to incentivize usage that makes future upgrades easy.

**Does supporting disabling P-521 in this new output type means you support a general ECC disabling for existing output types?**

No, we consider that to be unrelated. This work is focused on, and limited to, making a new secure output type available. We do not take a stance as a group on the orthogonal question of “freezing” or burning vulnerable coins.

**Why add a hybrid option to the SHRINCS leaf?**

While we are very confident in the security assumptions underlying SHRINCS, wallet implementation problems are a concern. The fact that we are proposing adopting this on a short timeline does not help, and it is especially true in the case of its stateful usage. For that reason we believe it is advisable for implementations to have an option to safeguard using P-521 elliptic curve logic, which resembles today's cryptographic implementations much more closely.

**Why add the P-521 spending path as a separate leaf?**

The semantics of EC disabling are significantly easier to reason about when it works at the level of entire script leaves rather than individual opcodes. For more details, see yesterday’s [post](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288) on the topic.

**Why no secp256k1?**

Several of us previously advocated a post-quantum migration output type that retained a secp256k1 spending path, to be disabled if and when the CRQC threat materialized.

The rationale was to ease migration by allowing users to preserve their existing ECC-based workflows with a static SHRINCS key as backup. Disabling ECC-only spending paths within the new output type was considered a distant and uncertain prospect. This approach also rested on the premise of widespread adoption of the migration output type.

This rationale no longer holds in a scenario where secp256k1 security is weakened through classical cryptanalysis, which this proposal aims to address. The secp256k1 spending path could then need to be disabled shortly after its introduction, creating confusion, increasing the risk of errors, and complicating the ECC disabling process.

A P-521 spending path preserves much of the benefit originally sought through secp256k1: users can retain ECC-based workflows with a static SHRINCS key as backup.

**Why not ML-DSA or other standardized post-quantum cryptography?**

The recent breakthrough in lattice-based cryptography, and other non-hash-based post-quantum cryptographic systems’ relative youth, drives some concern that particular parameters we pick today might not be considered secure in the future. While we believe it will likely make sense to add other post-quantum cryptographic systems to Bitcoin in the future, picking a system and parameters for it today that we expect to be secure long into the future feels impractical, especially on a compressed timeline.

**Why SHRINCS?**

SHRINCS is hash-based: it is designed so that its security rests only on SHA256, which Bitcoin already depends on in fundamental ways. It produces up to 5,777-byte signatures, compared with 7,856 bytes for SLH-DSA-SHA2-128s. Signing and verification of this path matches FIPS 205 standardized algorithms, allowing post-quantum HSMs to sign Bitcoin transactions. Signers that can reliably manage state, can use an optimized signing path that produces signatures as small as 548 bytes.

**Why a P2MR construction instead of a Taproot construction?**

The design of Segwit forbids non-segwit outputs from having witness data and witness programs are limited to 40 bytes. As we intend not to offer secp256k1 signatures in this output type, a Taproot construction is not feasible. Using longer witness programs would either require a hardfork or new segwit-like soft fork including a new wtxid format, new P2P messages, transaction serialization, and more.

-------------------------

adiabat | 2026-12-07 23:43:29 UTC | #2

Question about the Tripwire part:

Would the tripwire for disabling the  this use a P-521 based NUMS point, or a secp256k1 one?

On one hand, if there an algorithmic break which allows secp256k1 to be computed, but P-521 to still be infeasible, then the tripwire should be P-521 based.  On the other hand, the confirmation of such a break could mean it's better to turn off the EC path and activate a different output type with (possibly) P-521 after the break is better understood.

Wondering what your thoughts are on that.

EDIT: I see in the image it says P-521 NUMS point, didn't catch that.  I guess since it's P2MR people can stop using the EC side whenever they want.  Then again if it's QCs we're worried about, P-521 might be broken only a little while after secp256k1, so triggering on the smaller curve might be safer.

-------------------------

sipa | 2026-12-07 23:42:29 UTC | #3

A P-521 NUMS point based Tripwire to disable the P-521 leaf type.

Tripwire is not intended as a security feature, but to set an unambiguous expectation that EC disabling will happen when the relevant ECC is broken. It isn't expected to trigger; the disabling should be done by the future ecosystem when they judge the threat to be too severe.

Canaries to observe progress towards a cryptography break are something else, but they don't need to live in consensus. Surely a demonstrated break of secp256k1 would immediately affect ecosystem sentiment around ECC in general.

-------------------------

roasbeef | 2026-12-08 00:11:46 UTC | #4

[quote="AntoineP, post:1, topic:3338"]
Signatures in the second leaf version (ECC leaves) are P-521. ECC leaves may be disabled in a later soft fork if/when funds secured solely by P-521 are at imminent risk of being stolen, and this expectation is enshrined with a [Tripwire](https://gnusha.org/pi/bitcoindev/td8wPWxRVg0rQIdP41uibTvWuIoCvGYpvfX022TaDurf-qu1TMm1TmWogw-JTs4C7Mt-97cvJCBW66z4g-Vc2fsSoo-Qxfm8Lcnd384Uink=@wuille.net/) to disable that leaf version. Therefore wallets must provide a SHRINCS spending path to prevent funds from becoming unspendable if/when this soft fork is deployed or the Tripwire is tripped.
[/quote]

Just to clarify, in the context of this proposal, would the second leaf have access to `SHRINCS`? As otherwise a wallet can't have a back up `SHRINCS` spending path if that leaf version doesn't permit access. 

If that's the case, then perhaps the two proposed leaf versions would be better expressed as:
  1. A leaf version wherein `SHRINCS` is the root cryptographic trust anchor. All signatures must either use the hash based scheme, or a hybrid version. 
  2. A second more permissive leaf version that gives wallets/users the option of which signature scheme(s) to rely on. By opting into usage of this second leaf version, the wallet/user implicitly accepts that ECC spends may be disabled in the future, and they should plan accordingly.


EDIT: nvm, I misunderstood the proposal: there's a single new segwit version, a wallet can therefore commit to _both_ leaves in an output to ensure they're protected from future flag days

-------------------------

sipa | 2026-12-08 00:15:36 UTC | #5

Right (on the edit). it's P2MR, you can have as many leaves as you want. The expectation would be that you have 0 or more ECC leaves, and (at least) 1 PQC leaf as an emergency backup in case the ECC leaves need to be disabled.

-------------------------

jamesob | 2026-12-08 00:21:26 UTC | #6

A lack of secp256k1 support in this proposed output type is very surprising. It prevents the strictly additive security of locking coins with both a known-good and foward-looking scheme.

If ECC is broken, secp256k1 will become a logical OP_TRUE, so there doesn't seem to be a lot of harm in adding it as an option for those who are wary of migrating wholesale to new schemes.

I would recommend adding secp256k1 as an option, otherwise I think many will be (rightfully) wary of migrating.

-------------------------

roasbeef | 2026-12-08 00:47:05 UTC | #7

P-521 is a prime order curve (like secp256k1) so IIUC the existing scheme we know and love like BIP-32, Musig2, etc -- should be able to be ported over. However AFAICT, the fact that the order of the curve is 521-bits makes things a bit awkward (no standard hash function for outputs that wide). 

For example, BIP-340 uses (tagged) SHA2 to derive the secret nonce (`k'`) for the schnorr signature. An updated version of BIP-340 would then need to use a larger hash function to retain the same level of security. However, even if SHA-512 is used there, the top 9 bits of the derived nonces would be zero. [PuTTY had a recent CVE where biased nonce generation allowed an attacker to recover a secret key after roughly 60 P-521 ECDSA signatures](https://nvd.nist.gov/vuln/detail/cve-2024-31497). We should take care to avoid such biases that may leak a secret key across signatures. 

Similarly, BIP-32 uses HMAC-SHA512 to split a secret value into a 256-bit key and chaincode. BIP-32 ported to P-521 would then demand a larger hash function output to maintain similar levels of security. 

May be jumping ahead a bit, but have y'all started to work through some of the details here caused by the slightly awkward order size of P-521? Perhaps it's as simple as inserting SHAKE256 (reducing as needed) where applicable to obtain arbitrary output lengths for our uses?

-------------------------

