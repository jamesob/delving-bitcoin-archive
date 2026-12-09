# Design for a Bitcoin cryptography upgrade

AntoineP | 2026-12-09 03:38:51 UTC | #1

Andrew, Cory, Greg, Jonas, Matt, Michael, Murch, Pieter, Tim and I have been collaborating closely with the intention of producing BIP drafts (with code) for a proposal addressing the recently [claimed cryptanalysis breakthrough](https://www.anthropic.com/news/joint-statement-cryptography). We would like to share a concrete high level design around these lines.

Bitcoin was created with a set of cryptographic assumptions, and none has ever been removed. Confidence in one of these assumptions, secp256k1's ECDLP, seems to be eroding today, which may undermine Bitcoin's value proposition. To address that, we propose a way to move to more conservative cryptographic assumptions.

We are not the only ones working on this. Building on the past few years of research and development towards a practical migration to PQ cryptographic assumptions, many in the technical community have been investigating appropriate responses and appear to be arriving at similar ideas. See for instance Laolu’s [recent post](https://gnusha.org/pi/bitcoindev/CAO3Pvs_sXvnAVzVbzUmhFggqbYe6jcc571g=YVacoKiDxAqPXQ@mail.gmail.com/) to the mailing list, and numerous discussions among experts on social networks.

Thus, we propose a Merkle tree of Tapscript-like Scripts (like P2MR), with [SHRINCS](https://github.com/SHRINCS/shrincs-bip/blob/f6ec72bce4835a4b881a759c464c34c1aeb6d7a8/SHRINCS.md) as a cornerstone, and a P-521 (secp521r1) option to ease adoption.

SHRINCS is intended as a permanent foundation for Bitcoin’s signature security. P-521 complements it for as long as elliptic curves remain secure: it lets us maintain the properties of elliptic curves many of us rely on, such as small signatures, homomorphic key derivation (BIP32 xpubs and related schemes) and benefits from the community’s 15+ years of experience building on top of elliptic curves. For both options, a hybrid alternative is available that is additive with today's time-tested secp256k1. *(Edited)*

This combination addresses immediate concerns about the security of 256-bit elliptic curves while providing a conservative foundation for Bitcoin’s long-term security in the face of future advances in cryptanalysis and emergence of cryptographically relevant quantum computers. It is consistent with the [US government advisories](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF) and the actions of [Google](https://blog.google/security/keeping-https-connections-safe-in-chrome), [Microsoft](https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge) and [OpenSSH](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8).

### Details

We propose introducing an output type that commits to the root of a Merkle tree of scripts (like P2MR), with two different leaf versions available. Signatures in the first leaf version (PQC leaves) are either SHRINCS, a hybrid SHRINCS+P-521, or a hybrid SHRINCS+P-521+secp256k1. Signatures in the second leaf version (ECC leaves) are P-521 or P-521+secp256k1. ECC leaves may be disabled in a later soft fork if/when funds secured solely by P-521 are at imminent risk of being stolen, and this expectation is enshrined with a [Tripwire](https://gnusha.org/pi/bitcoindev/td8wPWxRVg0rQIdP41uibTvWuIoCvGYpvfX022TaDurf-qu1TMm1TmWogw-JTs4C7Mt-97cvJCBW66z4g-Vc2fsSoo-Qxfm8Lcnd384Uink=@wuille.net/) to disable that leaf version. Therefore wallets must provide a SHRINCS spending path to prevent funds from becoming unspendable if/when this soft fork is deployed or the Tripwire is tripped.

![new_output_design|601x500](upload://tvNBUXD3uQcIXQ3hcVE9NjyEOQR.png)

*(Edited)*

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

### Edits

2026-12-08: add a hybrid secp256k1 option to both leaf versions.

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

RobinLinus | 2026-12-08 01:05:55 UTC | #8

Before rushing into a consensus change, let's demand a zero-knowledge proof from Anthropic demonstrating that they've actually broken secp256k1 (see [this paper](https://eprint.iacr.org/2024/267)).

If they can't provide one, perhaps we should be more concerned about what's driving the rush in the first place.

More generally, we should set a strong precedent here: claims of cryptographic emergencies that are not accompanied by independently verifiable evidence should be treated as potential attacks on Bitcoin's social layer.

-------------------------

benthecarman | 2026-12-08 01:20:51 UTC | #9

Is there a reason to not do something like secp512k1? I understand it's not a standard curve but there does not seem much will in the community to activate a NIST curve even if the seeds are known. Using something closer to what bitcoin relies on today would make the transition much easier imo.

Also the trip wire seems "overcooked" for this? Disabling ECC for just this doesn't really change much for how much bitcoin can be stolen and regardless, wallets should be using both key forms so they can react. This only really seems to benefit multi party protocols where if ECC breaks you don't have to trust your counter party to steal with the hidden leaf that has vulnerable keys.

I would rather see something like secp512k1 and no trip wire unless there are strong arguments against.

Overall I do like the design and using leaf versions for this.

-------------------------

roasbeef | 2026-12-08 01:30:41 UTC | #10

[quote="benthecarman, post:9, topic:3338"]
Is there a reason to not do something like secp512k1? I understand it’s not a standard curve but there does not seem much will in the community to activate a NIST curve even if the seeds are known. Using something closer to what bitcoin relies on today would make the transition much easier imo.
[/quote]

One reason not to is that w/ P-521 Bitcoin would align with the broader internet. There're already smart cards, HSMs, etc -- that can sign/verify P-521. There're also many many RFC like [RFC 9380](https://www.rfc-editor.org/info/rfc9380/) we'd be able to draw from. For example, you'd be able to sign transactions with your Yubikey....kinda cool. 

As mentioned above in my reply, certain aspects of P-521 can make cryptographic protocol design slightly more awkward. They certainly don't appear to be insurmountable however. 

Either way, [I have a candidate here (just calling it Finney-512 now, as it isn't by Certicom/SECG)](https://github.com/Roasbeef/finneycurves/blob/41a059df945280752bc9578a394bfcdfa5e3d534/docs/wiki/curves/secp512k1-candidate.md).

From my PoV, the fact that the entire ecosystem would be able to use existing HSMs for the classical portion is a _yuge_ win. If we did a custom 512-bit curve we'd lose out on that. Making the transition far more difficult for exchanges, custodians, etc, etc.

-------------------------

cmd | 2026-12-08 01:50:40 UTC | #11

This design seems over-engineered. There's so many assumptions and opinions being made here.

There's no proof secp256k1 has been compromised. Why exclude it? Why replace it with a completely different type of curve? One that may have the same undisclosed vulnerabilities of P-256?

Why is the simple spending path forced into this complex hybrid construction? Most outputs don't hold enough funds worth attacking, even if secp256k1 is compromised. This design assumes ECC will disintegrate into nothing, therefore we need an elaborate tripwire scheme to switch atomically. Where does this assumption come from?

Also, who is going to pay to break a NUMS key when it doesn't hold any money to begin with?

It would be nice to fix taproot, so I am definitely for P2MR. Having SHRINCS as a signature type would also be nice. I don't think we need tripwires or a hybrid construction of signature schemes. If someone really wants this, they can write it as a spending script.

-------------------------

Specter1 | 2026-12-08 02:16:15 UTC | #12

Thanks for the design post. I'd like to ask about excluding secp256k1 from the new leaf versions, at least for the hybrid case.

1\. if a hybrid leaf requires both signatures, it is unforgeable as long as either scheme holds (as discussed in the earlier thread on combiners). A classical weakening of 256-bit curves is the motivation for P-521, but it only hurts a standalone ECC leaf. A SHRINCS + secp256k1 leaf would not be weaker for that reason.

2. Code risk: libsecp256k1 is already in consensus, heavily audited, and supported by existing hardware. P-521 verification would be new consensus code, new libraries and new firmware, on top of SHRINCS itself
3. User choice: some users will not lock coins under a purely new scheme and want the long-tested one alongside it. Disallowing that makes migration harder, not easier.

Questions: what is the rationale for disallowing secp256k1 in hybrid leaves? Is there a failure mode where SHRINCS + P-521 is meaningfully safer (for example a joint failure of SHRINCS and 256-bit curves)? Would the authors consider a third leaf type, SHRINCS + secp256k1, next to the existing two? The tripwire semantics would not change, since the hybrid leaf is not the one that gets disabled.

More generally, even for the standalone ECC leaf, I'd like to understand the case for P-521 over secp256k1 with the same tripwire. If it is insurance against a classical attack on 256-bit curves, how likely do the authors consider that scenario, and is it worth new consensus code, new hardware support and the loss of key aggregation?

Concretely, one option that keeps the number of leaf versions unchanged: (1) P-521 alone for cheap spending, (2) SHRINCS alone, (3) SHRINCS + secp256k1 as the hybrid, so users who want it can pair the long-tested scheme with the forward-looking one.

Thank you

-------------------------

Jane | 2026-12-08 02:03:09 UTC | #13

Suppose secp256k1 is vulnerable to attack: then simply provide an opt-in upgrade path for users to migrate to a PQ solution. If they want their coins secured they will upgrade, if not then they choose to be willfully at risk of losing their sats.

It's really that simple, all this convoluted nonsense stinks of malicious intent otherwise.

-------------------------

Chris_Stewart_5 | 2026-12-08 03:25:59 UTC | #14

## Tapscript

My understanding of why we aren't preserving the taproot tweaking structure in [BIP341](https://github.com/bitcoin/bips/blob/0eb2775bd8fffe05fabc61a6a263db0f9f503a1a/bip-0341.mediawiki#constructing-and-spending-taproot-outputs). SHRINCS seems to support [tweaking](https://github.com/SHRINCS/shrincs-bip/blob/f6ec72bce4835a4b881a759c464c34c1aeb6d7a8/SHRINCS.md#tweakable-hash-functions). My first thought was we can just keep the tapscript tree structure and just switch out the parts using ECC in place of the tweaking that SHRINCS supports. However SHRINCS keys are [48 bytes in size](https://github.com/SHRINCS/shrincs-bip/blob/f6ec72bce4835a4b881a759c464c34c1aeb6d7a8/SHRINCS.md#shrincs-keys) .

> The design of Segwit forbids non-segwit outputs from having witness data and witness programs are limited to 40 bytes.

If so, is it possible to just hash the SHRINCS key to get us back to the segwit format?

## Key path

If I understand the design correctly, there seems to be a key path similar to tapscript's with a SHRINCS key rather than a secp256k1 key. It may be wise to force this to be a stateless key to KISS. If users care about signature size and fee efficiency let them do it in the internal merkle tree.

Also, thanks for putting this together!

-------------------------

weikengchen | 2026-12-08 03:42:46 UTC | #15

I feel that for multiple devices holding the same key, the best approach to avoid nonce reuse for FXMSS seems to be simply creating a P2MR with multiple PQC leaves where each device uses one exact PQC leaf and does not allow more than one device to share a leaf. 

I think this is covered by the current design, but it can be a recommended way of using it.

-------------------------

rijndael | 2026-12-08 03:47:01 UTC | #16

how much independent cryptanalysis has SHRINCS seen so far? the SPHINCS family has had a decade+ of scrutiny, and along the way people found attacks that called into question the claimed security of some earlier parameter sets. SHRINCS is built from well-understood *parts*, but there’s some novelty in how they fit together.

on the HSM point, is there a shipping HSM that can sign for the stateless path today? SHRINCS uses a parameter set outside the ones in FIPS 205. if the API lets you pick a parameter set from an enum, what do you pass it? i buy that vendors can reuse a lot of their implementation, but “allowing post-quantum HSMs to sign Bitcoin transactions” reads to me like that works today.

i get the appeal of the smaller signatures. the part i’m trying to get a feel for is whether we understand this particular construction well enough yet to make it *the thing* for PQC in bitcoin.

I'm also a +1 on "this should support secp256k1". I would like to be able to add a post-quantum hedge without needing to also buy into a new curve. Also "switching ecc curves means that we can support yubi-keys" sounds like we're trying to smuggle functionality into a must-pass appropriations bill. If we want to move to a different curve for ECC to get broader hardware compatibility, I think we should have that discussion (and frankly I'm for it!). But I really think this proposal should be as close as possible to "we are adding an opt-in way to check PQC signatures and **nothing else**" to get to rapid and wide-spread consensus

Thank you all for putting this proposal together!

-------------------------

weikengchen | 2026-12-08 03:50:38 UTC | #17

I am pro P-521 because I have a good feeling that it is time to promote a newer curve because:

(1) I think it is very possible that secp256k1 security is impacted, but needing to wait for the paper...

(2) P-521 might be a curve that can be used for more than 100 years...

-------------------------

Polyomino | 2026-12-08 04:04:59 UTC | #18

> SHRINCS is hash-based: it is designed so that its security rests only on SHA256, which Bitcoin already depends on in fundamental ways

Why is this desirable? Would it be better to segregate the blast radius of a SHA256 break from a signature break?
In this case if SHA256 breaks both the UTXO set and the chain are compromised whereas if their security comes from different assumptions, then one can be used as the basis to carry forward, be it PoW change or a signature algo update.

-------------------------

roasbeef | 2026-12-08 06:04:29 UTC | #19

[quote="Chris_Stewart_5, post:14, topic:3338"]
If so, is it possible to just hash the SHRINCS key to get us back to the segwit format?
[/quote]
[quote="Chris_Stewart_5, post:14, topic:3338"]
If I understand the design correctly, there seems to be a key path similar to tapscript’s with a SHRINCS key rather than a secp256k1 key.
[/quote]

So in this case P2MR is basically Taproot, but without the exposed public key on chain. If you hash the key then force a reveal of that, the overhead is the same as if you just had a single-spend key in a leaf "high" up in the tree. Your key path is just another leaf in the tapscript tree that you craft now. You can still only reveal that and no other leafs.

-------------------------

calle | 2026-12-08 09:25:50 UTC | #20

on disabling secp256k1:

[quote="AntoineP, post:1, topic:3338"]
The secp256k1 spending path could then need to be disabled shortly after its introduction, creating confusion, increasing the risk of errors, and complicating the ECC disabling process.

[/quote]

NACK. this is too close to confiscation. old outputs won't be confiscated / frozen, so I presume the idea here is to prevent from new outputs to use secp256k1 which I think is not the protocol's decision to make but the user's.

I suggest that this proposal should tone down its position on disabling anything. the idea of disabling anything would be more pallatable as a hypothetical to inform the design, but not as a plan.

right now, everything is still a rumor. that doesn't mean, we shouldn't upgrade to a bigger curve or add PQ sigs.

-------------------------

sjors | 2026-12-08 09:19:59 UTC | #21

[quote="jamesob, post:6, topic:3338"]
I would recommend adding secp256k1 as an option, otherwise I think many will be (rightfully) wary of migrating.
[/quote]

I tend to agree. It would make it much easier to migrate e.g. existing MuSig2 integrations over. As long as they can sign script paths, they'll work. It's likely also easier to implement SHRINCS + secp256k1 than to implement this new curve. 

Additionally, it would let us still have a secp256k1-specific tripwire, which is a useful signal for anyone still on that curve.

Going even further, it might be better to add the larger EC curve later. A question to ask is whether, if there's a serious problem with secp256k1, doubling the key size buys people a lot.

The proposal did make me realize that a taproot construction is impossible with curves larger than 40 bytes. That itself might be an argument for abandoning it in favor of a P2MR construction, as this proposal does.

-------------------------

cykros | 2026-12-08 10:24:52 UTC | #22

Possible. Might be. Feeling good.

These are not words that evoke confidence when constructing the rationale to make changes.

Especially when nothing has even come close to suggesting that a hashed secp256k1 key that hasn't been reused is in any way threatened by any of the yet unsubstantiated claims put out by at best dubious sources.

I'm not even opposed to making it a distinct spending option if people really want, but implenting P2MR and SHRINCS as separate upgrades that can be used modularly together seems the careful path forward. Throwing P-521 as another spending path, if there's demand for it, would definitely make me bristle a lot less.

-------------------------

cykros | 2026-12-08 10:39:31 UTC | #23

It doesn't seem to make sense to suggest that anyone who wants to use the most well tested, not proven to be broken signature scheme, has no ability to use SHRINCS. Rather than avoiding harm by confusion, the choice to leave secp256k1 out seems likely to avoid adoption of this address type. Especially because in addition to being two relatively more experimental signing methods, this also comes with larger transaction sizes.

Having insurance against some possible quantum risk in the future is great, but if it leaves out existing functionality it's less like having a fire extinguisher behind glass and more like moving into the bomb shelter on a sunny day.

-------------------------

joostjager | 2026-12-08 10:43:37 UTC | #24

>I would recommend adding secp256k1 as an option, otherwise I think many will be (rightfully) wary of migrating.

This thread alone suggests there's a group of users who will only migrate if they can keep secp256k1 alongside SHRINCS. Wouldn't leaving that path out mean more coins stay unprotected, working against the goal of taking as many coins as possible out of the steal-or-freeze question?

-------------------------

darioAnongba | 2026-12-08 11:07:53 UTC | #25

Thank you all for putting this design together!

Personally, I share the concerns raised by @calle, @jamesob, and others. Right now, the proposal reads like one giant "what if" statement built on rumors and unverified assumptions:

* The Tripwire assumes ECC as a whole could soon be invalidated, justifying an embedded consensus mechanism to disable ECC leaves.
* Adopting P-521 implicitly assumes that 256-bit curves in general have dropped below 128-bit security, and that simply bumping the key size to 521 bits keeps us safe.

Trying to hedge against multiple unconfirmed threat models at once makes the design feel over-engineered.

To me, the simpler and more practical path is: keep `secp256k1` (BIP-340 Schnorr) as the ECC leaf inside the new P2MR output, alongside a SHRINCS backup leaf. Because P2MR removes Taproot's exposed key-path, `secp256k1` public keys stay hidden behind a hash until spend, existing wallets and signing infrastructure keep working without friction, and users can actually opt in and upgrade while staying on the curve they trust. So basically, drop P-521 and the Tripwire entirely and make the proposal `secp256k1` + SHRINCS.

Also, a bit out of context but relevant, dropping `secp256k1` entirely overlooks something outside pure technicality, `secp256k1` carries real value for a huge part of the Bitcoin community. Satoshi chose it specifically, the reason why he did is lost but dropping it will understandably make many users uncomfortable.

-------------------------

oren-z0 | 2026-12-08 11:16:13 UTC | #26

Will the new proposal allow to do a 2-of-2 multisig with secp256k1?

This will take more space & time to sign, but will cover all cases until we know more about what was really cracked.

-------------------------

Specter1 | 2026-12-08 12:11:47 UTC | #27

Reading the thread, most of the disagreement seems to be about how much people trust secp256k1 today, not about the tech. Nobody has shown a break. But if a real classical attack ever shows up, there won't be much time to react, and most coins will still be on secp256k1 because that's where they already are, it's the cheapest to spend, and people trust it.

So I don't think it has to be either/or:

* P-521 as the default cheap spending leaf in wallets. Even under a classical attack on 256-bit curves it keeps a large margin, so the default stays safe in the bad case.
* secp256k1 as an opt-in leaf, not a default, for people who don't want to change and accept the risk. That's their call, not the protocol's, which also answers calle's confiscation concern. I'd leave its disabling out of consensus (or make it an explicit opt-in flag) and have wallets always include a PQC leaf in the same tree.
* SHRINCS + P-521 as the hybrid for savings, as in the design. Both signatures must verify, so a bug or a break on either side alone isn't enough to steal funds, which matters while both are brand-new code in Bitcoin. A SHRINCS + secp256k1 hybrid could be offered as an option for those who'd rather the second signature come from the curve with 15 years of real-world testing.

If more leaf versions is the blocker, a curve-selection byte in the ECC and hybrid leaves could keep it manageable.

-------------------------

donaldevine | 2026-12-08 12:08:28 UTC | #28

I support the overall direction - it deals with the current worries (which I think are a bit overblown, to be honest), but it also looks like something that will hold up long term.

I agree with skipping lattice-based schemes - they are still fairly new - and locking in parameters for them on a rushed timeline feels like taking on a new risk to solve an old one. Hash-based signatures are bigger, but they're well understood.

I also think going with P-521 over secp256k1 is the right call. If secp256k1 really is getting weaker, the worst thing you could do is ship a secp256k1 path and then have to turn it off soon after activation. That would be a real headache for users and wallet devs alike.

-------------------------

cykros | 2026-12-08 12:28:04 UTC | #29

Well put.

I'd like to see the P2MR element also have room for additional spending conditions as well, for drop in upgrades. P-521 could be one of these, or, perhaps, if we come up with a more efficient hashed based signature scheme, it'd be a lot more elegant to simply add it to P2MR as is, rather than require another complex scheme.

Choosing defaults to guide users is the role of the software itself; the protocol level change should leave room for flexibility. We should seek to keep these decisions separate: what Core chooses to do with this (to protect from confusion and footguns, among other things) need not limit what Bitcoin makes possible.

-------------------------

MattCorallo | 2026-12-08 13:16:57 UTC | #30

> on disabling secp256k1:
> this is too close to confiscation.

I'm somewhat confused by this post. Antoine's point is that, if we were to add a solo secp256k1 spending path there is a material risk that it would end up being Tripwire-disabled in the near future (its also, of course, possible that it won't, but based on public information we cannot discount the possibility). I think Antoine would agree with you that such a quick disabling (or theft of all such outputs, if you prefer) would sufficiently risk confiscation that we should *not* offer such an output.

This says nothing, of course, on the possibility of a SHRINCS+secp256k1 hybrid leaf type.

-------------------------

joostjager | 2026-12-08 13:39:05 UTC | #31

Each of the three schemes seems to hedge against something different: SHRINCS against quantum computers, secp256k1 against bugs in new code and anything specific to a new curve, and P-521 against a classical weakening of 256-bit curves. That may argue for composability, letting people combine them as they see fit, including all three as the ultimate hedge.

-------------------------

shridlock | 2026-12-08 14:40:10 UTC | #32

i counted on my node how often a key signs after it is already public. it bears on #22 and #25, a secp256k1 key that stays behind a hash until it is spent. it says nothing on the hybrid leaf

blocks 933,846 to 978,911, 26 jan to 5 dec 2026, P2PKH and P2WPKH spends, nested ones too, a key counted once per transaction. 91% of keys signed one transaction. but in 68.5% of signings the key had already been shown by an earlier transaction. the real number can only be higher, i can't see what was shown before the window

a lot of that is bots. the 10 busiest keys make 18% of signings, and all 61,925 of their transactions in 60 random blocks had an OP_RETURN output. the 100 busiest signed over 100,000 transactions each and make 31.5%. without them it is 54%

by value it is more. in the same 60 blocks 92% of the BTC spent from these address types was signed by a key already public. that too is a few big spenders, 10 keys moved half of the BTC in the sample. for spends under 10 BTC it is 69%, about the same as by count

coins that sit are different. at block 978,760 about 27 to 30% of the BTC on P2PKH and P2WPKH addresses sits behind a key already shown by a spend, counting the whole chain

so on these addresses the hash still hides the key for most coins that sit, but most of what moves goes through keys already shown. to me that is why a secp256k1 leaf behind a hash would not be enough if secp256k1 gets weaker

-------------------------

Nuh | 2026-12-08 14:45:20 UTC | #33

How is this better than P2MR with OP_CAT enabled in its leaves? We won't have infinite opportunities for upgrading bitcoin script, if we have any at all. So if not P2MR + GSR, why not P2MR + OP_CAT? What do we gain from OP_CHECKSHRINCS that we can't build ourselves with GSR or at least build in metaprotocols with trustless bridges using using OP_CAT?

-------------------------

weikengchen | 2026-12-08 15:15:49 UTC | #34

From the post so far, I think the question is whether to add secp256k1 as an option. I feel that this has a lot to do with the Anthropic result---if secp256k1 would be impacted similarly (aka only 80 bits security), then maybe keeping it longer isn't worthy. But if the secret result is another galactic algorithm that seems theoretical, then maybe we would draw another conclusion. 

Note that this proposal can also be simplified into:
- P2MR, aka Taproot without the key path, pure Merkle tree
- an opcode for "OP_IS_SECP256K1_BROKEN" and "OP_IS_P521_BROKEN"

-------------------------

xstoicunicornx | 2026-12-08 15:33:55 UTC | #35

Thank you for everyone's work on this proposal!

[quote="AntoineP, post:1, topic:3338"]
**Why no secp256k1?**

Several of us previously advocated a post-quantum migration output type that retained a secp256k1 spending path, to be disabled if and when the CRQC threat materialized.

The rationale was to ease migration by allowing users to preserve their existing ECC-based workflows with a static SHRINCS key as backup. Disabling ECC-only spending paths within the new output type was considered a distant and uncertain prospect. This approach also rested on the premise of widespread adoption of the migration output type.

[/quote]

Few things I am inclined to reframe here:
- rationale for keeping secp256k1 is less about ease of migration and more about additive security with a curve we know and trust
- disabling ECC-only spending paths within the new output type **IS STILL** considered a distant and uncertain prospect
- widespread adoption is something this entire proposal requires to minimize damage in the event of PQC and not including secp256k1 will only hurt adoption

-------------------------

shinobi | 2026-12-08 15:34:43 UTC | #36

Just want to voice succinct agreement with calle on retaining secp256k1 Schnorr signatures without a kill switch. I personally wouldn't have an issue with a tripwire existing in abstract as long as it was opt-in in a way where users who wished to retain ECC/256k1 could if they chose to, but being mandatory is something that would be a deal-breaker for me in terms of using personally.

-------------------------

reardencode | 2026-12-08 15:43:40 UTC | #37

Thank you all for your work and delivering this concrete proposal. I think that as written it will not see adoption in the ecosystem and will therefore fail to deliver on its promise.

The Tripwire mechanism is particularly hard for me to swallow. It gives a well-resourced attacker (or a future soft-fork coalition) the ability to permanently disable spending paths that may remain perfectly suitable for smaller holders, imposing unnecessary costs on those users forever more. This will cause users (myself included) to hesitate to migrate to the new output type, knowing that forces outside our control can suddenly multiply the weight-cost of spending their outputs.

Additionally, using the P521 NIST curve as the transitional ECC path feels like a poor fit for bitcoin. It's slower to compute in software and cannot reuse the optimizations and intuitions that we've all developed around bitcoin's Koblitz curve. Even if it is framed as temporary, temporary cryptographic choices have an unfortunate habit of becoming permanent once the ecosystem builds around them. We should assume any curve we introduce into a new output type will still be in use decades from now.

A Koblitz curve of 512 or 384-bits would be a better fit. They preserve the GLV endomorphism and special-prime arithmetic we already have highly optimized implementations of, so the performance and implementation complexity relative to today’s secp256k1 is smaller than moving to a general-prime NIST curve. 504-bit or 376-bit Koblitz curves are also worth considering if we want field elements and scalars to fit cleanly in 64 or 48 bytes with a flags byte.

Speaking of that flags byte, if some form of future disabling is considered essential, it must be possible for participants to opt out of that disabling at the key or leaf level. A flags byte (or equivalent) that lets a user mark a key as “do not disable” would at least preserve user choice rather than making disablement mandatory.

Dropping secp256k1 entirely from the new output type is likely to slow migration substantially. This is especially problematic to me at this specific moment as we have no evidence of any actual weakening of secp256k1's security assumptions, only vagueposts. If secp256k1 was already known broken for practical bitcoin UTXO sizes it'd at least be worth considering omitting (although I'd still probably include it). Existing wallets, hardware, and custodial systems already speak it fluently; forcing everyone onto a new curve at the same time they adopt a new output type and a new hash-based signature scheme multiplies the coordination cost. Keeping an opt-in secp256k1 leaf would let users migrate incrementally while still enabling a SHRINCS backup.

Finally, it may be worth exploring whether SHRINCS and the new curve should also be added as optional opcodes or key types inside existing tapscript 0xc0. Decoupling the signing-infrastructure migration from the output-script migration could reduce the migration time for some users materially.

-------------------------

ZmnSCPxj | 2026-12-08 16:01:57 UTC | #38

[quote="Polyomino, post:18, topic:3338"]
Why is this desirable? Would it be better to segregate the blast radius of a SHA256 break from a signature break? In this case if SHA256 breaks both the UTXO set and the chain are compromised whereas if their security comes from different assumptions, then one can be used as the basis to carry forward, be it PoW change or a signature algo update.
[/quote]

The significant security dependence on SHA256 is ***NOT*** the PoW, the significant security dependency is on the Merkle tree that commits to transactions.  If SHA256 is broken, ***HISTORICAL TRANSACTIONS CANNOT BE TRUSTED***, new nodes cannot be safely spun up (because they can be fed a different history from genesis with the same hashes as the block header hash), we would need to re-hash the entire history from genesis with a different algorithm and fix the non-SHA256-hash of historical blocks as "true" by fiat --- a bunch of node operators gather and say "this is the historical data that was in my node, this is the hash of it in BLAKE3 / SHA3 / MD5" and we would write those down as part of consensus and upgrade to code that includes those hardcoded hashes of the entire history.

Proof-of-work is the least security dependency on SHA256 that Bitcoin has.  Merkle trees and txids are far worse breaks as the entire history is effectively rewriteable in a SHA256 break, meaning Bitcoin disappears completely as a technology.

-------------------------

ZmnSCPxj | 2026-12-08 16:26:59 UTC | #39

[quote="roasbeef, post:7, topic:3338"]
May be jumping ahead a bit, but have y’all started to work through some of the details here caused by the slightly awkward order size of P-521? Perhaps it’s as simple as inserting SHAKE256 (reducing as needed) where applicable to obtain arbitrary output lengths for our uses?
[/quote]

I believe this should be secure; essentially you would be doing SHAKE256 x3 and then truncating the 768-bit output to 512 bits, right?

Not sure if relevant, the Keccak authors are [proposing a new usage of the Keccak construction with Merkle-tree-like constructions](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-185.pdf) (? as I understand it. I am not a real cryptographer) on the input data, which allows for potential SIMD parallelism.  Of course, we are likely going to be hashing tiny transactions (just a few blocks of Keccak input, like, 4? 5?) so not sure how much of a benefit that would be.

-------------------------

ismaelsadeeq | 2026-12-08 17:25:59 UTC | #40

[quote="AntoineP, post:1, topic:3338"]
P-521 is the largest standardized prime-field elliptic curve. Using a standardized curve reduces migration friction, which is critical to its success. [Recent discoveries](https://www.anthropic.com/research/ecdsa-curve-origins) revealed the origins of the curve’s parameters, making it exceedingly unlikely they were chosen with intentional weaknesses.
[/quote]

We haven’t seen the concrete details of the exact `secp256k1` weakness yet, But I agree the threat should be taken seriously because I doubt this organization will put there reputation at risk by lying.

Rather than adding another elliptic curve and baking a classical-only path + tripwire into the new output type, why not kill two birds with one stone and wholeheartedly migrate to PQ? It’s sad to lose the nice properties of single elliptic curves sig, but trying to preserve standalone ECC elegance inside a PQ upgrade is what pulls in most of this convo.

P2MR with pure SHRINCS and/or a `secp256k1` + SHRINCS hybrid (e.g. using a Bird-of-Prey-2 combiner for additive security), and then using additional leaf versions for future schemes (e.g. an isogeny scheme) once they mature may be better?
![p2mr_hybrid_proposal|690x484](upload://jTlSFm5AnZtOciRaLllvMd47f1z.png)
borrowing from your image.

-------------------------

AdamISZ | 2026-12-08 17:10:17 UTC | #41

[quote="ismaelsadeeq, post:40, topic:3338"]
We haven’t seen the concrete details of the exact `secp256k1` weakness yet, But I agree the threat seriously should be taken seriously because I doubt this organization will put there reputation at risk by lying.
[/quote]

The threat model isn't, for me, mostly, connected with entities lying (though sure, that's possible). It's other things: balancing what you gain by keeping a secp256k1 which isn't broken [1] vs what you gain by using another primitive, if it is; and secondarily, as you mention we don't know what weakness is being referred to and therefore have no concept of how serious it is *in Bitcoin's context* - see e.g. harvest-now-decrypt-later, DH vs DLP etc. etc.

"Take it seriously" therefore I think should mean hedge, rather than "assume it is genuinely broken" - which argues for including it in the tree that's constructed to allow people to hedge. Unless we get new information about a concrete attack, or a proof of its existence, in which case you stop using it [2].

[1] in which we have to weigh the fact that secp256k1+sha256 has survived a trillion dollar bounty; and these are bearer assets unlike other primitives defending things which are not bearer assets of anything like that magnitude.

[2] To make explicit something in my head (others may have already covered this): if there's a secp256k1 leaf, what you don't want is current-standard usage with shared xpubs, since if there's a break the adversary gets all keys. If instead you never expose xpubs (hardened derivation or independent keys), and never reuse keys then if you ever need to stop using secp256k1, you just stop. The hash protects your future key usages.

-------------------------

conduition | 2026-12-08 17:44:49 UTC | #42

Overall i agree with the spirit of the proposal. Though it seems like others in this thread disagree largely on two points:

- Tripwire
- Adding a new elliptic curve but not secp256k1

I would like to make a few inline comments.



[quote="jamesob, post:6, topic:3338"]
I would recommend adding secp256k1 as an option, otherwise I think many will be (rightfully) wary of migrating.
[/quote]

[quote="cmd, post:11, topic:3338"]
There’s no proof secp256k1 has been compromised. Why exclude it? Why replace it with a completely different type of curve? One that may have the same undisclosed vulnerabilities of P-256?
[/quote]

[quote="rijndael, post:16, topic:3338"]
I’m also a +1 on “this should support secp256k1”. I would like to be able to add a post-quantum hedge without needing to also buy into a new curve.
[/quote]

[quote="joostjager, post:24, topic:3338"]
This thread alone suggests there’s a group of users who will only migrate if they can keep secp256k1 alongside SHRINCS. Wouldn’t leaving that path out mean more coins stay unprotected, working against the goal of taking as many coins as possible out of the steal-or-freeze question?
[/quote]

[quote="darioAnongba, post:25, topic:3338"]
Also, a bit out of context but relevant, dropping `secp256k1` entirely overlooks something outside pure technicality, `secp256k1` carries real value for a huge part of the Bitcoin community. Satoshi chose it specifically, the reason why he did is lost but dropping it will understandably make many users uncomfortable.
[/quote]

[quote="reardencode, post:37, topic:3338"]
Dropping secp256k1 entirely from the new output type is likely to slow migration substantially. This is especially problematic to me at this specific moment as we have no evidence of any actual weakening of secp256k1’s security assumptions, only vagueposts. If secp256k1 was already known broken for practical bitcoin UTXO sizes it’d at least be worth considering omitting (although I’d still probably include it). Existing wallets, hardware, and custodial systems already speak it fluently; forcing everyone onto a new curve at the same time they adopt a new output type and a new hash-based signature scheme multiplies the coordination cost. Keeping an opt-in secp256k1 leaf would let users migrate incrementally while still enabling a SHRINCS backup.
[/quote]

Redeploying secp256k1 is not a responsible way to react to a potential break in secp256k1. I'm not saying that has happened yet - we just don't have enough information today. But if it _has_ happened, (and i believe that is the incident which the @AntoineP's proposed plan is meant to prepare for), we need to start work on a migration path _now,_ so that we have something ready when the attacks are eventually made public as they surely will (if they exist). 

I empathize with the comfort and familiarity and warm fuzzies we all feel with our favorite curve and its well-vetted crypto library. But consider how you would feel if, tomorrow, anthropic publishes a $2^{64}$ work attack on 256-bit ECC. I bet you'd change your tune. If that happens we need to _already have a migration path deployed._ We can't afford to be impassive here. Feelings be damned - this plan is designed to provide a safe migration destination in case secp256k1 is broken, so by definition it can't include secp256k1.

We were **enormously lucky** that we are being given advance warning of an attack, even if that attack turns out to be a mirage. 

[quote="benthecarman, post:9, topic:3338"]
Also the trip wire seems “overcooked” for this? Disabling ECC for just this doesn’t really change much for how much bitcoin can be stolen and regardless, wallets should be using both key forms so they can react.
[/quote]

[quote="cmd, post:11, topic:3338"]
Also, who is going to pay to break a NUMS key when it doesn’t hold any money to begin with?
[/quote]

Tripwire is not meant to prevent theft - it is meant as a 'sword of damocles' which provably threatens anyone who might think they could rely solely on ECC for spending. The idea is to demonstrate conclusively that the pure ECC spending path _will_ be disabled eventually, so you better damn well have a PQ leaf available for when that happens.

Without Tripwire, any future EC disabling softfork could be labeled as confiscatory, so if you can agree that we may someday need to disable ECC in the new output type, you should also want tripwire on it to make that practically possible in future consensus debates. 

[quote="cmd, post:11, topic:3338"]
I don’t think we need tripwires or a hybrid construction of signature schemes. If someone really wants this, they can write it as a spending script.
[/quote]


See https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/ to understand why this would be a bad idea. TLDR: if hybrid scripts were possible, disabling EC would be confiscatory.

[quote="Specter1, post:12, topic:3338"]
Questions: what is the rationale for disallowing secp256k1 in hybrid leaves? Is there a failure mode where SHRINCS + P-521 is meaningfully safer (for example a joint failure of SHRINCS and 256-bit curves)? Would the authors consider a third leaf type, SHRINCS + secp256k1, next to the existing two? The tripwire semantics would not change, since the hybrid leaf is not the one that gets disabled.
[/quote]

If secp256k1 is indeed broken classically (unproven so far but claimed), then it would add no meaningful security in a hybrid construction. Deploying a secp256k1+SHRINCS hybrid _after_ a severe secp256k1 break is proven would be security theatre and would add unnecessary complexity. A larger and still well-studied curve is a more appropriate response, but again we need more information before we can decide to deploy anything.

The failure mode covered by P521 + SHRINCS would primarily be to handle state reuse or other implementation failure in SHRINCS, in a world where 256-bit curves are broken classically (as is claimed by NSA). 

[quote="Jane, post:13, topic:3338"]
Suppose secp256k1 is vulnerable to attack: then simply provide an opt-in upgrade path for users to migrate to a PQ solution. If they want their coins secured they will upgrade, if not then they choose to be willfully at risk of losing their sats.
[/quote]

[quote="ismaelsadeeq, post:40, topic:3338"]
Rather than adding another elliptic curve and baking a classical-only path + tripwire into the new output type, why not kill two birds with one stone and wholeheartedly migrate to PQ? It’s sad to lose the nice properties of single elliptic curves sig, but trying to preserve standalone ECC elegance inside a PQ upgrade is what pulls in most of this convo.
[/quote]

I would be in favor of such a design, but it sounds like many would prefer to have their favorite curve (secp256k1) even if it is proven vulnerable. P521 seems like a decent compromise to me (same basic prime-order structure, cofactor 1, transparent parameters, etc).

[quote="Chris_Stewart_5, post:14, topic:3338"]
My understanding of why we aren’t preserving the taproot tweaking structure in [BIP341](https://github.com/bitcoin/bips/blob/0eb2775bd8fffe05fabc61a6a263db0f9f503a1a/bip-0341.mediawiki#constructing-and-spending-taproot-outputs). SHRINCS seems to support [tweaking](https://github.com/SHRINCS/shrincs-bip/blob/f6ec72bce4835a4b881a759c464c34c1aeb6d7a8/SHRINCS.md#tweakable-hash-functions).
[/quote]

The kind of "tweaking" you are thinking of is called _rerandomization,_ and it is not possible with a hash-based signature scheme. Tweakable hash functions are an abstraction used for proving security - not relevant here. 

[quote="rijndael, post:16, topic:3338"]
how much independent cryptanalysis has SHRINCS seen so far? the SPHINCS family has had a decade+ of scrutiny, and along the way people found attacks that called into question the claimed security of some earlier parameter sets. SHRINCS is built from well-understood *parts*, but there’s some novelty in how they fit together.
[/quote]

If you would like to help review, the security proof is here: https://github.com/SHRINCS/Security-Analysis

I'm sure @MikKud would appreciate the additional eyes :slight_smile: we are also considering working on a formal proof in the random oracle model but haven't gotten around to that yet. If you doubt the security of the 'homebrewed' parts - the stateful FXMSS part, mostly - you can always just stick to the stateless path, which is stock SLH-DSA with a few parameters tweaked. 

[quote="rijndael, post:16, topic:3338"]
on the HSM point, is there a shipping HSM that can sign for the stateless path today? SHRINCS uses a parameter set outside the ones in FIPS 205. if the API lets you pick a parameter set from an enum, what do you pass it? i buy that vendors can reuse a lot of their implementation, but “allowing post-quantum HSMs to sign Bitcoin transactions” reads to me like that works today.
[/quote]

This is correct: HSMs and other implementations of SLH-DSA would need to support a custom parameter set to sign stateless SHRINCS. We were planning to do some research and contact hardware vendors to determine how plausible this would be, but then the NSA announcement happened :melting_face: 

[quote="Polyomino, post:18, topic:3338"]
Why is this desirable? Would it be better to segregate the blast radius of a SHA256 break from a signature break? In this case if SHA256 breaks both the UTXO set and the chain are compromised whereas if their security comes from different assumptions, then one can be used as the basis to carry forward, be it PoW change or a signature algo update.
[/quote]

At the time, the primary reasoning was that output types themselves depend on SHA256 security already. Case in point: P2TR and P2MR both use a merkle tree over SHA256 script leaf nodes. If SHA256 collision resistance - or worse, preimage-resistance - were broken, then all security for these output types is gone. We didn't want to also couple SHRINCS to some new SHA3-based output type, which was, at the time, non-existent. 

There are other reasons for choosing SHA2 as well: Better and easier hardware acceleration means we get an order of magnitude speedup for signing and verification compared to SHA3 in software. 

[quote="reardencode, post:37, topic:3338"]
The Tripwire mechanism is particularly hard for me to swallow. It gives a well-resourced attacker (or a future soft-fork coalition) the ability to permanently disable spending paths that may remain perfectly suitable for smaller holders, imposing unnecessary costs on those users forever more.
[/quote]

A future soft-fork coalition can always confiscate funds from anyone, at any time. If the rest of the network is against you, they can burn any coin. Not relevant IMO.

As for a "well-resourced attacker", it is possible to make tripwire harder to activate, by rotating the target every N blocks and requiring the adversary to break the most recent one. The [Tripwire draft i dropped on the mailing list](https://groups.google.com/g/bitcoindev/c/o0fF8tYMU8c) gives a rationale section for why i felt this is not necessary, but it could be rewritten to take this approach instead. If anyone can provably break a NUMS point with only one block of warning, I'd hope we can all agree secp256k1 is dead in the water. Ideally we'd disable secp256k1 well before that happens.

[quote="reardencode, post:37, topic:3338"]
Finally, it may be worth exploring whether SHRINCS and the new curve should also be added as optional opcodes or key types inside existing tapscript 0xc0. Decoupling the signing-infrastructure migration from the output-script migration could reduce the migration time for some users materially.
[/quote]

We thought about this approach, but decided this was a bad idea as it would muddy the waters if someday the community decides to freeze/throttle 0xC0 as well. Better to keep all novel crypto on a completely new leaf version.

-------------------------

shinobi | 2026-12-08 17:51:28 UTC | #43

[quote="AdamISZ, post:41, topic:3338"]
\[2\] To make explicit something in my head (others may have already covered this): if there’s a secp256k1 leaf, what you don’t want is current-standard usage with shared xpubs, since if there’s a break the adversary gets all keys. If instead you never expose xpubs (hardened derivation or independent keys), and never reuse keys then if you ever need to stop using secp256k1, you just stop. The hash protects your future key usages.

[/quote]

Default Electrum protocol already works by design sharing only scripthashes with the Electrum server. So unless you are doing something inherently is interactive and necessitates sharing public keys, the entire wallet backend changes required to adapt to that threat model can be seamless and entirely invisible to the user.

The only change in threat model I could see being argued for is malicious software, but that is only meaningfully a change in the case of a watch-only wallet, with any hot wallet that means private keys are accessible and you're already burned.

-------------------------

shinobi | 2026-12-08 17:50:47 UTC | #44

[quote="conduition, post:42, topic:3338"]
I empathize with the comfort and familiarity and warm fuzzies we all feel with our favorite curve and its well-vetted crypto library. But consider how you would feel if, tomorrow, anthropic publishes a $2^{64}$ 264 work attack on 256-bit ECC. I bet you’d change your tune. If that happens we need to *already have a migration path deployed.* We can’t afford to be impassive here. Feelings be damned - this plan is designed to provide a safe migration destination in case secp256k1 is broken, so by definition it can’t include secp256k1.

[/quote]

In the face of uncertainly, the conservative move is to include what could very well be perfectly fine. If it is found to be more severely broken later, the issue is addressable purely at the application layer by ceasing the use of a vulnerable ECC spendpath, and migrating to wallets constructed at the application layer to no longer include such script paths. 

Nothing about the functionality forces users to include such an exposure vector in their own wallets, or precludes users from migrating to wallets that do not include them (with a safe escape hatch to use for such migration). 

[quote="conduition, post:42, topic:3338"]
Tripwire is not meant to prevent theft - it is meant as a ‘sword of damocles’ which provably threatens anyone who might think they could rely solely on ECC for spending. The idea is to demonstrate conclusively that the pure ECC spending path *will* be disabled eventually, so you better damn well have a PQ leaf available for when that happens.

Without Tripwire, any future EC disabling softfork could be labeled as confiscatory, so if you can agree that we may someday need to disable ECC in the new output type, you should also want tripwire on it to make that practically possible in future consensus debates.

[/quote]

This can be solved entirely at the application layer by user choice in wallet construction, and the simple virtue of even migrating to and using this new output type demonstrates some degree of awareness and understanding of the fact that new vulnerabilities to the overall security model exists. Software that facilitates that, like it has to for Bitcoin use in general, can ensure that any gaps in that understanding are filled in and users decisions are made from an informed position. 

To go even a step further, if your scripts being subjected to a tripwire (or any deactivation mechanism) is gated behind an opt-in mechanism where users have the option to not use that mechanism, and retain ECC functionality regardless of what happens, then the entire contention and confiscatory debate around the tripwire is entirely resolved. 

Users who constructed wallets with opcodes or script leaf versions that explicitly opted into tripwire, with the option existing to to use an opcode/script leaf verison that did not opt into tripwire, made a conscious and specific decision to do so. Users who did not make that choice are not affected in any way.

-------------------------

reardencode | 2026-12-08 17:52:41 UTC | #45

@conduition your post seems to treat "broken" as a binary when that has essentially never been how a cryptographic primitive breaks. Instead they break progressively which means that there simply cannot ever be a binary "is broken" point at which we "should" disable it. Instead it will remain strong enough for some purposes (small vtxos in ark, for example) but not for others (large utxos in cold storage, for example) and the ever changing morass of hardware and software and market conditions will shift what it's viable in ways we cannot foresee. Given our lack of a crystal ball, the only path forward is to provide bitcoin participants with suitable primitives for a variety of possible futures and then let them each choose their own threat model-based security configuration.

Let's actually do something productive with the activation energy provided by these vagueposters and move forward with a less controversial proposal that isn't predicated on assumptions about the future that we cannot defend.
1) p2mr
2) shrincs
3) secp256k1
4) a > 300-bit Koblitz or brainpool curve

-------------------------

AdamISZ | 2026-12-08 17:59:41 UTC | #46

[quote="conduition, post:42, topic:3338"]
Redeploying secp256k1 is not a responsible way to react to a potential break in secp256k1.
[/quote]

Disagree with this premise. It would only make sense if there was nothing unique about this curve. But there is, to repeat myself:

[quote="AdamISZ, post:41, topic:3338"]
\[1\] in which we have to weigh the fact that secp256k1+sha256 has survived a trillion dollar bounty; and these are bearer assets unlike other primitives defending things which are not bearer assets of anything like that magnitude.
[/quote]

combined with the keyword in your description **potential** - it does in fact make sense to consider redeploying secp256k1 in response to a potential break of secp256k1.

-------------------------

darioAnongba | 2026-12-08 18:06:48 UTC | #47

[quote]
this plan is designed to provide a safe migration destination in case secp256k1 is broken, so by definition it can't include secp256k1.

[/quote]

I don't think that follows. Even if secp256k1 were broken tomorrow, a P2MR output containing a secp256k1 leaf alongside a SHRINCS leaf is *still* a safe migration destination, because the SHRINCS fallback is already committed in the Merkle root. If a real break is ever published, users simply stop spending via secp256k1 and exit through SHRINCS.

IMO the proposal feels like it is mixing two different premises:

* If the premise is a long-term post-quantum upgrade, then maximizing voluntary migration into a P2MR + SHRINCS output today is what matters and dropping secp256k1 creates unnecessary friction over unverified rumors.
* If the premise is that secp256k1 is already broken (with current computers), then adding P-521 and a Tripwire still only hedges an unproved assumption (that 256-bit curves are broken, P-521 is unaffected, and quantum isn't the threat). Under that premise, skipping a new ECC curve and Tripwire altogether and going straight to pure SHRINCS would be far cleaner.

-------------------------

Razor | 2026-12-08 18:27:12 UTC | #48

This comment is referring to the P-521 vs secp256k1 issue.

It's also possible that in the next year, Anthropic breaks P-521 before secp256k1, which would render the work towards P-521 null.

[quote="AntoineP, post:1, topic:3338"]
This rationale no longer holds in a scenario where secp256k1 security is weakened through classical cryptanalysis, which this proposal aims to address. The secp256k1 spending path could then need to be disabled shortly after its introduction, creating confusion, increasing the risk of errors, and complicating the ECC disabling process.

[/quote]

[quote="conduition, post:42, topic:3338"]
If secp256k1 is indeed broken classically (unproven so far but claimed), then it would add no meaningful security in a hybrid construction. Deploying a secp256k1+SHRINCS hybrid *after* a severe secp256k1 break is proven would be security theatre and would add unnecessary complexity. A larger and still well-studied curve is a more appropriate response, but again we need more information before we can decide to deploy anything.

[/quote]

The underlying idea here is that secp256k1 is assumed to be less secure than P-521. If we believe this, this proposal makes sense. But I think that the proposal should explicitly mention this, leaving no room for ambiguity. Then, the debate will shift towards whether that premise is true or not.

-------------------------

Specter1 | 2026-12-08 18:44:47 UTC | #49

> Redeploying secp256k1 is not a responsible way to react to a potential break in secp256k1. I’m not saying that has happened yet - we just don’t have enough information today. But if it *has* happened, (and i believe that is the incident which the @AntoineP’s proposed plan is meant to prepare for), we need to start work on a migration path *now,* so that we have something ready when the attacks are eventually made public as they surely will (if they exist).

I agree the migration destination should be ready before anything is public, but I don't think that conflicts with keeping secp256k1. Any P2MR tree that includes a SHRINCS leaf is already a safe destination, even if it also has a secp256k1 leaf: if a break is published, users stop spending through secp256k1 and exit through SHRINCS, as long as they move before an attacker does, with no further soft fork. And since every such tree has a PQC leaf, disabling the secp256k1 leaf later wouldn't be confiscatory.

Until there is evidence, secp256k1 remains the most battle-tested curve we have. Wallets could keep it out of the defaults: SHRINCS + P-521 for larger amounts and P-521 for everyday spending would be the standard setup, with secp256k1 available as an advanced setting, either standalone or combined with SHRINCS for those who want a PQ hedge without adopting a new curve. Anyone using it would have to opt in deliberately, knowing the risk, so if something goes wrong it's a choice they made, not one the protocol made for them. Keeping it costs nothing if unused, while adding it back later would take another soft fork. And giving people that choice lowers the odds of a divisive debate, which matters for a soft fork that needs broad agreement.

-------------------------

zkchesterton | 2026-12-08 18:44:57 UTC | #50

I'm not sure whether this is meant to be deferred to a separate proposal, but my biggest question after reading is what the plan is regarding blockspace capacity, given both the larger hash-based signatures and the practicalities of a mass migration to the new output type.

**Steady-state throughput.** Under today's witness discount, a 1-in-2-out spend from the new output type costs roughly:

| Spend | \~vB | vs P2TR key path |
|----|----|----|
| P2TR key path | 154 | 1× |
| SHRINCS stateful (548 B) | \~290 | \~1.9× |
| SHRINCS stateless (5,777 B) | \~1,600 | \~10× |

Without usage data it's hard to know the stateful/stateless split, but the effective cost scales linearly with it: even 10% stateless spends puts the average at \~2.8×. Curious how you're thinking about this.

**Migration.** With \~170M UTXOs at \~80–134 vB each, moving everything takes roughly 3–5 months of *completely full* blocks at the current weight limit. With normal traffic competing for space, it's probably closer to 6–10 months. Considering we are all updating our priors on the rate at which attacks are able to be discovered and improved this seems a worrying amount of time to allow for SOTA to achieve in-flight attacks on migrating coins. This is my primary concern and something I have seen the least amount of discussion about.

-------------------------

ZmnSCPxj | 2026-12-08 19:02:30 UTC | #51

Gi
[quote="zkchesterton, post:50, topic:3338"]
my biggest question after reading is what the plan is regarding blockspace capacity, given both the larger hash-based signatures and the practicalities of a mass migration to the new output type.
[/quote]

Now that you have brought this up, this seems to be a bigger problem than what exact set of crypto primitives to include / not include. With-secp256k1 / without-secp256k1 seems like a bikeshed issue in comparison.

I believe the post-SegWit paradigm is that the weight factor should be proportional to the overall cost of running the node. This is the justification for the witness discount: a transaction output is more expensive as each one needs to be stored, for an unknown amount of time, in the UTXO database, whereas a witness is something that will actively allow us to remove an entry in the UTXO database.  UTXO database is much more expensive than full archival: full archival indexes 1-Mb ~ 4-Mb blocks per block hash, while UTXO database indexes <64 byte transaction outputs per txo entry.

Given this, I want to know: how CPU-heavy is a (optimized by sipa-level engineer) SHRINCS signature validation compared to `libsecp256k1`?  If SHRINCS signature validation is much lighter, we can justify giving it a bigger witness discount.  Note that other factors remain at play: network and long-term archival nodes still need the raw number of bytes.

This implies additional dev work to repeat the SegWit trick of changing the wire protocol AGAIN to hide a new witness block from non-upgraded peers.

-----------

Other than the above, I think ***THE MOST IMPORTANT PART IS THAT WE NEED TO KEEP BITCOIN UNIFIED***.  The biggest L possible here is that Antrophic is just throwing shade at ECC to justify continued investment, only for us to overreact by shattering Bitcoin into multiple little incompatible Bitcoins with different sets of cryptographic primitives because we cannot agree on how to fix a nonthingburger.

I think the biggest problem is that deletionists and inclusionists cannot ever agree, and the deletionists will win by default because less is easier to implement.

-------------------------

hoppsann | 2026-12-08 19:16:26 UTC | #52

A question about the new output type's own hash, apart from the secp256k1 debate. I'm a developer, not a cryptographer, and have used AI in an attempt not to miss the blatantly obvious.

[quote="conduition, post:42, topic:3338"]
If SHA256 collision resistance - or worse, preimage-resistance - were broken, then all security for these output types is gone. We didn't want to also couple SHRINCS to some new SHA3-based output type, which was, at the time, non-existent.

[/quote]

Now a new output type is being designed. Could its Merkle tree, every hash from leaf to root, combine two unrelated hash families at the same size, e.g. SHA-256 xor SHA3-256, or `H(SHA-256(x) || SHA3-256(x))`, as a hedge in case SHA-256 (or SHA-3) is broken?

Why the tree matters most: its root is the one piece of cryptography fixed when a coin is created. After a break, history could be re-hashed from a chosen height: painful, as #38 describes, but nodes hold the data. A sighash or signature scheme can be replaced by a fork. But for coins on an address never spent from, nodes hold only the root: with feasible SHA-256 preimages anyone could present a matching script, and no fork could tell the owner apart. If the root holds, scripts and keys stay hidden, and a fork has something to rescue with.

This is not SHA-3 inside the signature ([shrincs-bip #18](https://github.com/SHRINCS/shrincs-bip/issues/18)): SHRINCS keeps SHA-256 and its hardware speed. The tree adds a handful of hash calls per spend and no extra bytes. Core already carries SHA3-256 (for Tor addresses), and #7 floats SHAKE256 for P-521.

The same reasoning is behind the design's own curve choices: "Once relied upon, it is very hard to remove security assumptions from Bitcoin."

Using a combined hash looks nearly free and very unlikely to be worse than SHA-256 alone.

-------------------------

EthanHeilman | 2026-12-08 19:33:33 UTC | #53

[quote="zkchesterton, post:50, topic:3338"]
**Migration.** With \~170M UTXOs at \~80–134 vB each, moving everything takes roughly 3–5 months of *completely full* blocks at the current weight limit. With normal traffic competing for space, it’s probably closer to 6–10 months.

[/quote]

Thanks for this analysis. An important caveat is that not every UTXOs has meaningful amounts of Bitcoin. If we exclude these values, as many of them are likely to be small enough to not cover the high fees.

\~90% of UTXOs contain less than 0.01 BTC ([Bitcoin UTXO Values Are Heavy-Tailed
but Not Power-Law Distributed](https://arxiv.org/html/2609.35395v1), 2025)

"49.1% of all UTXOs contain less than 1000 satoshis" ([mempool research, archived 2026](https://web.archive.org/web/20260613034052/https://research.mempool.space/utxo-set-report/))

So it should have at least half as long as your estimate, since it is unlikely people are moving 1000 satoshi UTXOs and even if they do want to move them, it is unlikely an attacker will steal them in the next 6 months. 

There are also all the lost and unspendable UTXOs. Using your numbers for vBytes, it is on the order of one to two months. Unclear how that works with other traffic patterns.

-------------------------

ZmnSCPxj | 2026-12-08 20:27:59 UTC | #54

[quote="hoppsann, post:52, topic:3338"]
Now a new output type is being designed. Could its Merkle tree, every hash from leaf to root, combine two unrelated hash families at the same size, e.g. SHA-256 xor SHA3-256, or `H(SHA-256(x) || SHA3-256(x))`, as a hedge in case SHA-256 (or SHA-3) is broken?
[/quote]

See: https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/38

More important than the single-output Merkle tree going to scripts is the raw Merkle tree of the entire block going to transactions.  The output Merkle tree protects one output.  The block Merkle tree protects ALL the outputs and ALL the history.

Note that the news about the demise of SHA-2 is grossly exaggerated; near the tail end of the SHA-3 competition, NSA seemed to have reversed its judgment of how near to death SHA-2 is, but decided to go with selecting *SOME* SHA-3 winner anyway because a bunch of people got really invested in their algorithms.  It has been over a decade since and SHA-2 has remained secure, and the Keccak developers have been suggesting that the 24 rounds for the Keccak-based SHA-3 winner are ridiculously high and have presented a Keccak-based hash with 12 rounds and parallelized processing (similar to a Merkle tree on each Keccak block) to allow SIMD parallelism (though it may be less relevant in our case since we expect transactions to be in the kilobytes or less than a kilobyte, not megabytes; we can already always heavily parallelize on multiple transactions per block).

I have also seen whispers that SHA-3 surprisingly is slightly more vulnerable to post-quantum attacks due to the invertible nature of the Keccak core, compared to the collapsing construction in SHA-2.  I am not enough of a cryptographer to even understand what those words mean.

Edit: anyway... a chained SHA-2(SHA-3(x)) should be fine instead of an XOR of their outputs. The big bug-a-boo is that the Merkle tree root in the block header hash is a SHA-2 hash.  So the SegWit technique of creating another Merkle tree root and then committing to it in the coinbase will not work, because the commitment to the coinbase from the actual block header (i.e. the one that is actually signed by proof-of-work) is some number of SHA-2 operations.  I guess it depends on the exact weakness SHA-2 eventually gets, but as I understand it there is currently no hint of an inkling of a weakness in SHA-2 so far (beyond Grover, but SHA-2-256 is wide enough to make Grover still infeasible) so we would be guessing, really.

-------------------------

hoppsann | 2026-12-08 20:42:47 UTC | #55

[quote="ZmnSCPxj, post:54, topic:3338"]
a chained SHA-2(SHA-3(x)) should be fine instead of an XOR of their outputs. The big bug-a-boo is that the Merkle tree root in the block header hash is a SHA-2 hash.

[/quote]

Thanks, and agreed on both: the header's tree is the bigger dependency, and I'm not claiming SHA-2 is in trouble. This is only meant as a hedge.

What makes the output's tree different is repair. If it ever came to it, history can be re-anchored as you describe in #38, because every node holds the data. For coins on an address never spent from, only the owner holds the scripts, so nobody else can re-hash that tree afterwards, and after a preimage break nothing is left to tell the owner from a thief. It is the one hash that has to be right when the coin is created, and it is being designed right now.

On chaining: it covers preimages, which is the case above. A collision in the inner function carries straight through, though, so against collisions a chain is only as strong as its inner hash ([Giechaskiel, Cremers and Rasmussen, 2016](https://eprint.iacr.org/2016/167), section 4.2.1, for Bitcoin's own nested hashes). Side by side covers collisions as well: for XOR, [Hoch and Shamir, 2008](https://eprint.iacr.org/2008/075) show no generic attack below 2^(n/2) even when both compression functions are weak, and the known shortcut (Leurent and Wang, 2015) needs messages of about 2^55 blocks.

-------------------------

Danblitz | 2026-12-08 21:30:11 UTC | #56

[quote="ZmnSCPxj, post:51, topic:3338"]
The biggest L possible here is that Antrophic is just throwing shade at ECC to justify continued investment

[/quote]

I see many are doubting, but Is not just Antropic, Google / Apple / Microsoft are yanking ECDSA P-256 CA Certs in 3 months, Cloudflare changed their PQC timeline to 2027, I work in a big bank and we are mandated to move to PQC. I doubt is just collusion from all these big players, whatever was shown to them, was enough to make them act.

-------------------------

knotkedding | 2026-12-08 21:31:50 UTC | #57

Can we get some type of explenation on this for people who are new to cryptography and encryption?

I felt like I was reading a math problem in an alien language.

I do understand this forum is dev centric.

Thanks

-------------------------

shinobi | 2026-12-08 21:39:12 UTC | #58

[quote="knotkedding, post:57, topic:3338"]
Can we get some type of explenation on this for people who are new to cryptography and encryption?

[/quote]

Current Bitcoin keys provide 128 bits of security, which would require an infeasible amount of computation to break. The currently claimed attack that has not been disclosed is very likely something that would weaken that degree of security to something smaller, requiring less computation to crack. How much it does/could weaken that security is completely unknown.

So as a response to that the proposal aims to implement a larger curve, which if the attack weakening security is severe would still leave that larger curve as secure in practice, plus the SHRINCS scheme which is not vulnerable to such types of attack.

The core contentions so far seem to be whether to include the current curve as well as the larger one, and whether to include a feature with the ECC signatures that would render them consensus invalid/unusable if anyone was ever able to confirm a transaction proving the ability to break a NUMS point (public key) on that curve provably generated without a private key (this is so the mechanism for deactivating it would be an objectively provable one and not a subjective point debated socially).

-------------------------

tony | 2026-12-08 22:00:03 UTC | #59

I appreciate the write-up.

Will both P-521 and SHRINCS support conventional M-of-N multisig?

Can we mix and match signature schemes (including secp256k1) within a multisig and combine them with timelocks?

Are there any significant limitations compared to today's multisig capabilities?

-------------------------

conduition | 2026-12-08 23:30:13 UTC | #60

[quote="reardencode, post:45, topic:3338"]
@conduition your post seems to treat “broken” as a binary when that has essentially never been how a cryptographic primitive breaks. Instead they break progressively which means that there simply cannot ever be a binary “is broken” point at which we “should” disable it. Instead it will remain strong enough for some purposes (small vtxos in ark, for example) but not for others (large utxos in cold storage, for example) and the ever changing morass of hardware and software and market conditions will shift what it’s viable in ways we cannot foresee. Given our lack of a crystal ball, the only path forward is to provide bitcoin participants with suitable primitives for a variety of possible futures and then let them each choose their own threat model-based security configuration.
[/quote]

I'm aware of the concept of attack time/space complexity. By "broken" i was referring to the common idiom in signature schemes, where cryptographers generally consider anything that costs less than $2^{128}$ units of classical computation "work" to attack as insecure. That is NIST-I category security, the bare minimum under established standards.  

I don't think Bitcoin should be willing to settle for less than that. In cryptography you want your system to be secure against the most capable attackers conceivable, not just today but decades from now. I don't think we should predicate the security of coin ownership on economics ("my coins cost more to steal than they're worth, so i'm safe, right?"), because such claims are hard to validate, and as you say, could change rapidly if the attack (or the hardware to pull it off) becomes cheaper. 

[quote="AdamISZ, post:46, topic:3338"]
Disagree with this premise. It would only make sense if there was nothing unique about this curve. But there is, to repeat myself:

[quote="AdamISZ, post:41, topic:3338"]
\[1\] in which we have to weigh the fact that secp256k1+sha256 has survived a trillion dollar bounty; and these are bearer assets unlike other primitives defending things which are not bearer assets of anything like that magnitude.

[/quote]

combined with the keyword in your description **potential** - it does in fact make sense to consider redeploying secp256k1 in response to a potential break of secp256k1.
[/quote]

Past performance does not predict future results.

Almost every cryptosystem ever invented has been broken eventually, and many of those systems also withstood decades, sometimes centuries, of analysis with extremely high-stakes bounties, bounties worth more than mere money: Control of the lives and liberty of millions of people, of dynasties, and empires. 

If you think there is something special about secp256k1 that makes it immune to cryptanalysis... i suggest you read a history book, or else find a proof that ECDLP is classically hard.

Please don't believe that secp256k1, or any cryptosystem for that matter, is immune to cryptanalysis. Satoshi was prescient perhaps, but not omniscient.

-------------------------

Specter1 | 2026-12-08 23:35:40 UTC | #61

To make the suggestion concrete, here is the design's diagram with the secp256k1 options added in green :

![eea57158-7667-44ac-a470-ff59d4ba1e39|666x500](upload://kzdbIcew3qkGB9mnEnPUHsDfpr7.jpeg)

No new leaf versions, just more options inside the existing two. Wallets could keep P-521 and SHRINCS + P-521 as defaults and leave secp256k1 as an advanced setting.

-------------------------

reardencode | 2026-12-09 01:26:06 UTC | #62

Just to be perfectly clear: if the new output type has *mandatory* tripwire on plain elliptic curve signature script types, I personally will not migrate to it. I suspect there are many like me who don't want the choice of when we switch to 10x the spending cost for our outputs dictated by outside forces. We want options to secure our coins (and our separate wallets with different security concerns) as we see fit.

-------------------------

Specter1 | 2026-12-09 02:35:58 UTC | #63

> Past performance does not predict future results.
>
> Almost every cryptosystem ever invented has been broken eventually, and many of those systems also withstood decades, sometimes centuries, of analysis with extremely high-stakes bounties, bounties worth more than mere money: Control of the lives and liberty of millions of people, of dynasties, and empires.
>
> If you think there is something special about secp256k1 that makes it immune to cryptanalysis… i suggest you read a history book, or else find a proof that ECDLP is classically hard.
>
> Please don’t believe that secp256k1, or any cryptosystem for that matter, is immune to cryptanalysis. Satoshi was prescient perhaps, but not omniscient.

If no cryptosystem should be considered immune, that argues for combining primitives, which the hybrid leaf already does well with SHRINCS + P-521, a flaw on one side alone isn't enough to steal funds, so it makes a sound default.

I'd just keep SHRINCS + secp256k1 available next to it, as an advanced setting.Some users and businesses will want to keep the curve they already trust and that their signers and tooling support, adopting one new primitive instead of two, and without that option many would simply stay on today's output types with no PQC leaf at all. Bringing them into P2MR gives them a SHRINCS exit that doesn't require revealing their secp256k1 key, which means fewer unprotected coins for everyone if a break does come.

-------------------------

onedigitmoney | 2026-12-09 03:00:27 UTC | #64

I have some questions on the requirement that wallets provide a SHRINCS spending path so funds stay spendable if the P-521 leaves are disabled.

I ran a hazard analysis on the design using STPA (System-Theoretic Process Analysis) (*Leveson and Thomas, STPA Handbook, 2018*), a safety-engineering method that looks for losses that occur when every component works as specified but a control loop lacks feedback. Three wallet-side questions arose from this, which I can't find raised through post 59. None depends on whether the claimed break is real.

**1. What does a mnemonic restore need in order to regenerate the SHRINCS leaf?**

In the SHRINCS draft, `shrincs_keygen` takes a 48-byte seed and a two-byte `sf_structure` (shape, depth), and the public key is `pk_seed || sl_root || sf_root`. So the public key depends on the tree structure chosen at key generation. The serialized secret key carries `sf_structure`, which covers key import. It does not cover the usual wallet case, where the backup is a mnemonic.

Hypertree pruning adds a second dependency. The draft says implementations that prune "must reproduce the same pruning strategy when regenerating a key," the write-up it cites says a pruning signer derives a different public key from the same secret, and the pruning choices are not in the serialized key. On top of that, the output commits to a script tree whose layout the wallet also chose.

So a mnemonic alone does not determine an address. A wallet that regenerates with different defaults shows a zero balance, which at least is visible. The worse case is a wallet that takes public keys from a descriptor or watch-only file. It finds the coins and spends through the P-521 leaf, so the restore looks complete, while the SHRINCS key it would generate does not match the leaf. Nothing reveals that until the ECC leaves are disabled.

Is a wallet BIP planned that pins derivation from a wallet seed, default shape and depth, and pruning (or forbids pruning for seed-derived keys), and that requires a signer to check its regenerated public key against the one in the leaf?

**2. How does an owner confirm the fallback is live before it is the only path?**

An address is a hash of the tree, so nothing visible shows whether it contains a SHRINCS leaf, and only a signature shows that the leaf is one the owner's signer can use. A wallet that spends through P-521 never produces that signature. Before disabling, finding a dead leaf costs one ECC spend into a repaired wallet. Afterward there is no remedy. As drafted, the first real test of each wallet's fallback comes in the period when failure is permanent.

Two suggestions:

* A signer self-test before first showing an address from a tree: regenerate the SHRINCS key, rebuild the root from the complete leaf set, and make and verify a stateless signature off-chain.
* One small spend through the SHRINCS leaf at onboarding and after any restore. These spends would also give an on-chain measure of how much of the installed base has a proven fallback, which a later disabling decision has no way to know today.

**3. Does "static SHRINCS key as backup" mean one key across many addresses?**

The state-management guide's simplest defense against counter reuse is a unique SHRINCS key per address. SHRINCS has no xpub-style public derivation, so a watch-only wallet cannot make fresh keys on its own, which pushes toward one static key.

The post offers the P-521 hybrid as the hedge for implementation problems in stateful use. That hedge holds only while P-521 does. Once ECC leaves are disabled, every spend is SHRINCS, the stateful path is about 10.5 times smaller, the hybrid adds nothing, and a static-key wallet cannot use the fresh-address defense either.

Is the intended guidance that static fallback keys sign stateless only? Or that signers export batches of per-address SHRINCS keys to watch-only software?

*Disclosure: I used an AI model (Claude) to help run the analysis and read the drafts. Corrections welcome. I have a full analysis document I can point to, but my posts have been hidden when trying to submit this, and I suspect it may be due to links in the document. So I can post the full analysis as a follow-up if anyone is interested.*

-------------------------

AntoineP | 2026-12-09 03:41:44 UTC | #65

Thank you all for the numerous comments.

One of them that stood out was a desire for options that continue to use battle-tested secp256k1. Our goal was to design ways to move off secp256k1 as confidence in its security appears to be reducing, so it was inconsistent to include a secp256k1 option.  However, the same does not apply to hybrids involving it, and their lack was poorly motivated and an oversight.

An option that doesn't exclusively consist of cryptography novel to Bitcoin is appealing, and we've updated the proposal above to include a P-521 + secp256k1 option inside the ECC leaf. That is a far more practical way to continue using secp256k1 than only in combination with SHRINCS. SHRINCS is intended to be the long-term secure backup option, but impractical for usage at scale due to size and lack of BIP32 xpubs or other features.

The same addition is made to the PQC leaf, in the form of a SHRINCS + P-521 + secp256k1. This mirrors the options on the ECC side, but with a SHRINCS component added, so that ECC disabling means the exact same options remain apart from adding SHRINCS.

-------------------------

Jane | 2026-12-09 04:49:43 UTC | #66

How about we just let people choose instead of trying to force action on a user?

![common_sense|601x500](upload://5Y9Q4ly5xNohsj7ZMPihWIF147v.png)

Lets see how many people are going to trust a new curve when they're given the option not to. Just simply give the option of a PQ path and leave the current path alone, if users want to upgrade, then upgrade, if not, then lose your coins. Simple as that?

-------------------------

benthecarman | 2026-12-09 04:55:24 UTC | #67

[quote="conduition, post:42, topic:3338"]
Tripwire is not meant to prevent theft - it is meant as a ‘sword of damocles’ which provably threatens anyone who might think they could rely solely on ECC for spending. The idea is to demonstrate conclusively that the pure ECC spending path *will* be disabled eventually, so you better damn well have a PQ leaf available for when that happens.

Without Tripwire, any future EC disabling softfork could be labeled as confiscatory, so if you can agree that we may someday need to disable ECC in the new output type, you should also want tripwire on it to make that practically possible in future consensus debates

[/quote]

This just feels paternalistic and unneeded imo. If we aren't disabling ECC globally, why do we need to for just this script type. It is just being used a forcing function to make people add a PQ leaf. If we want to take that stance, why don't we add trip wires for OP_SHA1 and OP_RIPEMD160 too?

We should just give users/developers options and let them decide how to custody their coins.

-------------------------

ZmnSCPxj | 2026-12-09 05:27:58 UTC | #68

[quote="tony, post:59, topic:3338"]
Will both P-521 and SHRINCS support conventional M-of-N multisig?

Can we mix and match signature schemes (including secp256k1) within a multisig and combine them with timelocks?

Are there any significant limitations compared to today’s multisig capabilities?
[/quote]

By conventional do you mean `OP_CHECKMULTISIG` or similar? As I understand the proposal, all opcodes remain "the same" but the `OP_CHECK*SIG` opcodes will branch depending on the leaf script version, i.e. if you put a leaf version with `a` then the opcodes will check the public key, expecting either a SHRINCS pubkey, a SHRINCS pubkey concatted with P521 pubkey, or a SHRINCS pubkey concatted with P521 pubkey and secp256k1 pubkey, and check the signature input --- which must be concatted signatures as well, and all signatures validate.

If you mean linear Schnorr signatures and MuSig2, P-521 is "just another" ECC, just larger, so the same Schnorr and MuSig2 maths will work. However, in practice you can only use leaf `b`, which has P521 or P521 concatted with secp256k1; I believe as a hash-based signature scheme SHRINCS is simply a no-go with what cryptographers would call "multisig" i.e. actually having multiple signers contribute partial signatures that a third-party with only public information can assemble into a fully validating signature that is indistinguishable from a single signer generated one.

You can mix and match signature schemes but only to the extent of the version.  So:

* version `a`, a `OP_CHECKMULTISIG` can have different pubkeys of any combination of the below:
  * SHRINCS
  * SHRINCS + P-521
  * SHRINCS + P-521 + secp256k1
* version `b`, a `OP_CHECKMULTISIG` can have different pubkeys of any combination of the below:
  * P-521
  * P-521 + secp256k1

Note also that there is a "tripwire" for version `b`: that is, there is a point generated in a NUMS manner (basically, we will get some publicly-known string, hash it (likely with SHA-2-256), and use the hash as the X coord (or is it Y, I keep mixing them up) of a point to be used as pubkey) and if anyone can show a signature for that pubkey, consensus code will fail all version `b`s.  I believe this tripwire would be an secp256k1 point.

(WARNING: the proposal is in flux and being edited in real time, so this explanation makes sense for the proposal AT THIS TIME, and might diverge if the proposal is edited again)

The big loss here is the ability for "true multisig like your cryptographer made it" that is, the ability of multiple signers to create partial signatures that can be assembled into a full signature that is indistinguishable from a single-signer-generated one, which by my understanding is not possible in SHRINCS. You *could* use version `b` but there is a tripwire there.

-------------------------

ZmnSCPxj | 2026-12-09 05:36:12 UTC | #69

[quote="conduition, post:60, topic:3338"]
Please don’t believe that secp256k1, or any cryptosystem for that matter, is immune to cryptanalysis. Satoshi was prescient perhaps, but not omniscient.
[/quote]

By the same token, SHRINCS is not immune, either, and may have a flaw that ECC does not. My suggestion is to tripwire SHRINCS too, and disable version `a` if it triggers.

-------------------------

ZmnSCPxj | 2026-12-09 05:48:48 UTC | #70

[quote="Danblitz, post:56, topic:3338"]
I see many are doubting, but Is not just Antropic, Google / Apple / Microsoft are yanking ECDSA P-256 CA Certs in 3 months, Cloudflare changed their PQC timeline to 2027, I work in a big bank and we are mandated to move to PQC. I doubt is just collusion from all these big players, whatever was shown to them, was enough to make them act.
[/quote]

In 2006 the NSA started the SHA-3 competition because of fears of the demise of SHA-2.

Later it turned out those fears were not as well-founded as initially thought.  Two decades later, we continue to use SHA-2 with no issues.

Google, Apple, and Microsoft are composed of fallible and corruptible human beings, too, possibly including human beings, in positions of authority capable of overriding technical expertise ("we are mandated to move to PQC"), who are ***ALSO*** heavily invested in Anthropic and similar trash.

(It is precisely that positions of authority are so corruptible that Bitcoin even exists as a project)

Until the proof if publicly visible, we know nothing.

-------------------------

conduition | 2026-12-09 06:13:41 UTC | #71

[quote="ZmnSCPxj, post:70, topic:3338"]
Until the proof if publicly visible, we know nothing.
[/quote]

On that much we can certainly agree. I suppose the debate is mostly around what we should be spending our limited resources working on in the meantime. I would prefer not to deploy *any* new ECC until the attack's severity is at least proven in ZK, if not fully published. Though I suspect i may be in the minority there. 

[quote="ZmnSCPxj, post:69, topic:3338"]
By the same token, SHRINCS is not immune, either, and may have a flaw that ECC does not. My suggestion is to tripwire SHRINCS too, and disable version `a` if it triggers.
[/quote]

This is a very interesting question... SHRINCS reduces to not a single assumption, but a set of weak assumptions on truncated SHA256. Unlike Schnorr which reduces to straight ECDLP in the ROM, it's not immediately clear _how_ we'd construct a tripwire for it. I suppose the simplest and most obvious is just "invert this fixed truncated SHA256 hash", but that may not capture all the possible ways SHRINCS as a system could be attacked.

-------------------------

ZmnSCPxj | 2026-12-09 06:26:36 UTC | #72

[quote="conduition, post:71, topic:3338"]
This is a very interesting question… SHRINCS reduces to not a single assumption, but a set of weak assumptions on truncated SHA256. Unlike Schnorr which reduces to straight ECDLP in the ROM, it’s not immediately clear *how* we’d construct a tripwire for it. I suppose the simplest and most obvious is just “invert this fixed truncated SHA256 hash”, but that may not capture all the possible ways SHRINCS as a system could be attacked.
[/quote]

That seems like a strange property to have. It suggests to me that the SHRINCS valid pubkey space is sparse, with some public keys not being valid SHRINCS keys, and we otherwise have no way of knowing whether a particular string of bits of the same length as a SHRINCS pubkey is valid or not. This implies that SHRINCS is not efficient (there are invalid public keys, why are we spending bits on storing and transmitting) and that inefficiency might be an avenue to attack.  Maybe.  I am not a mathematician.  All I know is that "weak assumption" is better than "strong assumption", but having a *set* of ANDed assumptions is not better than having just one assumption (though a set of ORed assumptions is better).

-------------------------

kloaec | 2026-12-09 06:32:09 UTC | #73

This new output type should allow secp256k1 alone, otherwise it lets Taproot users like myself to choose again between inefficiency (this or Segwit v0) or a public key onchain (Taproot v1).
I don't believe anyone here has specific information that secp256k1 is "broken" or even reduced in security.
We know secp256k1 is, so far, secure and battle-tested unlike the other 2. Let me use it if i want to, without forcing me to bloat my transactions with other signatures.
I am a multisig user, so it might cost me a lot more (both in fees and UX)  to be forced so sign with multiple algo.

I also view the "tripwire" as a complete red flag, I don't understand how it even ended up there. If you want a canary, do a canary. Don't disable ECC for my 0.001 BTC outputs just because a months long, multi-million dollar (and that seems very conservative) attack broke a NUMS.

Basically, I don't like it, it's a very weird proposal that, once again, tries to decide what's best for me, when it'll just make things worse. If you want users to go forward with yet another output type, **make it strictly better than existing ones.**

What I would be up for:

* Same behavior as current Taproot, but no pubkey onchain (no tripwire, secp256k1 working as usual)
* OPTIONAL other crypto available
* no tripwire deactivating anything. Or at least opt-in if you really must, but that's paternalistic at best.

521r1 vs other large curves are also worth discussing more in-depth IMHO.
It feels rushed and will get a lot of pushback IMHO, completely unlike Core so far.

Finally, it's worth explaining the new backup, signing device, and amount of work on the software wallet side, as these will be again big UX annoyance for end users.

-------------------------

Jane | 2026-12-09 07:09:27 UTC | #74

To the people reading passively, let's also take a step back and think at large about the whole quantum scare: 

(Not saying its good or bad, I can't comment on the technicality of SHRINCS)

Do we even know how battle tested SHRINCS are? 

How are we going to deal with multiple increase in sig sizes on chain? 

Do we even know the full theoretical attack vectors it has, are these scoped?

How much implementation risk is there, is this easy or difficult?

This is only talking about the quantum side. We don't even know if the quantum side is fully dependable or reasoned out, and yet, we want to swap curves at the same time?

Think about who is attempting to make you afraid and using subtle emotional arguments thereby forcing your hand to adopt something quickly.

First principles and common sense first.

-------------------------

tobysharp | 2026-12-09 07:09:53 UTC | #75

Great work, thanks for the proposal. Just one question.

I see that, unlike secp256k1, P-521 doesn't have the GLV endomorphism property, which leads to an important efficiency optimization in validation. What are the reasons for not choosing another curve with this property? 

Thanks.

-------------------------

jeffg | 2026-12-09 07:22:34 UTC | #76

> What are the reasons for not choosing another curve with this property?

There are no larger curves with the same endomorphism. It is possible to "expand" secp256k1 to 384 or even 512 (see @roasbeef and @calle repos doing exactly this from a few days ago), but those are completely new curves (same family as secp256k1 but not the same curve). Which, fwiw, is basically the same as secp256k1 was when satoshi chose it.

To be honest, I'm disappointed with the lack of discussion about other potential curves here. the issue (if it exists) is with 256-bit curves. decaf448 is one widely deployed, non-NIST/NSA, very well tested option that gives us larger security and keeps most/all of the schnorr-based features we want (frost, muSig, etc) with much higher security. Certainly doesn't have to be that one, but my point is that there is no need to trust NIST/NSA on anything and we still have options of well-used/tested curves.

The idea of locking ourselves into shrincs (and hybrids) and adding a kill switch for ECC when we have absolutely no proof of a reduction in security seems crazy to me. I want to have options, that I can chose as more information becomes available, not a commandment from on high about what output to use.

-------------------------

joostjager | 2026-12-09 08:26:22 UTC | #77

After the update, secp256k1 only appears together with P-521, so adding SHRINCS on top of secp256k1 alone, which several people asked for, still isn't possible. It seems some people still trust secp256k1 and just want to add a SHRINCS escape hatch on top of it.

-------------------------

joostjager | 2026-12-09 08:46:41 UTC | #78

If one of the goals is to restore confidence in Bitcoin quickly, convergence might matter more than completeness. What reassures people is probably less the exact feature set and more seeing the community line up behind a plan, and every contested component delays that. So it may be reasonable to pick the smallest core with broad support, accepting that another change may be needed later.

-------------------------

AdamISZ | 2026-12-09 10:14:30 UTC | #79

[quote="conduition, post:60, topic:3338"]
Past performance does not predict future results.

Almost every cryptosystem ever invented has been broken eventually, and many of those systems also withstood decades, sometimes centuries, of analysis with extremely high-stakes bounties, bounties worth more than mere money: Control of the lives and liberty of millions of people, of dynasties, and empires.

[/quote]

Yes that is strong evidence that everything fails eventually. However it is a non-sequitur to go from "because everything fails eventually, therefore this thing which has withstood attack for X years is likely to break soon" - the opposite is the correct deduction, if anything. The comparison is not between "this thing that has withstood attack for X years but has no security proof" and "this other thing that is new, but has a security proof" - if we are comparing secp256k1 and a 512 bit curve alternative. The tradeoff is "this thing which has withstood attack for X years and has no security proof" and "this other thing that clearly theoretically is stronger but has not been tested, and has no security proof". It's not at all unreasonable to land on the latter, but notice that my point was very specifically:

[quote="AdamISZ, post:46, topic:3338"]
it does in fact make sense to consider redeploying secp256k1 in response to a potential break of secp256k1.
[/quote]

... *consider* : remember I was responding to your claim that it is illogical to *consider* redeploying secp256k1. Again, it's not illogical, I reject the premise, as per this reasoning.

(To be clear there are other reasons some people are advocating for secp256k1's inclusion, too, but I don't think this one is to be ignored either).

-------------------------

darioAnongba | 2026-12-09 11:48:44 UTC | #80

[quote="AntoineP, post:65, topic:3338"]
we’ve updated the proposal above to include a P-521 + secp256k1 option inside the ECC leaf. That is a far more practical way to continue using secp256k1 than only in combination with SHRINCS.

[/quote]

Thank you for the update. That said, the new proposal is a bit frustrating. Bringing secp256k1 back only if it is forcibly tied to P-521 is not what people were asking for.

This is me reiterating my arguments:

1. Mandatory P-521 is pure speculation. The only primary documents we actually have to scrutinize are the US government/NSA announcement and the joint statement from Anthropic and OpenAI. Both explicitly recommend moving to *post-quantum* cryptography (which is the SHRINCS path). Neither proves that 256-bit curves are uniquely broken while 521-bit NIST curves remain safe. Forcing P-521 onto everyone is IMO an attempt to calm down fear and hysteria based on an unconfirmed assumption that a bigger curve buys us safety.
2. This is paternalistic and non-neutral. Because the P-521 assumption is unproven speculation, a standalone secp256k1 leaf alongside SHRINCS is completely legitimate. If others want a P-521 leaf as an option, fine, let them have it (even if it is over-engineering IMO). What you shouldn't do is force users into a curve by refusing to allow a clean secp256k1 + SHRINCS path.
3. The Tripwire is a non-starter by design. Embedding a consensus kill-switch that can be triggered by outside forces to disable spending paths is the same paternalistic mindset. Bitcoin should not ship consensus mechanisms that hand external actors a lever over protocol rules.

We need a neutral upgrade, P2MR with a standalone secp256k1 leaf and a SHRINCS post-quantum fallback, without a Tripwire.

[quote="conduition, post:71, topic:3338"]
I would prefer not to deploy *any* new ECC until the attack’s severity is at least proven in ZK, if not fully published. Though I suspect i may be in the minority there.

[/quote]

You might be surprised that this stance is likely not the minority. I personally think it's the best one for the reasons mentioned above (keep secp256k1, so no new ECC + SHRINCS, easy and to the point of the NSA + AI labs warnings, no over-engineering, no speculation).

-------------------------

SomberNight | 2026-12-09 11:50:54 UTC | #81

HD multisig wallets are not possible when using SHRINCS. This is because there is no bip32-like unhardened derivation for SHRINCS, so cosigners cannot share "xpubs" for SHRINCS with each other, so it is not possible to derive addresses without having all the secret keys.

To somewhat side-step this limitation, we could use "k/n ECC + 1/n PQ" HD wallets. To spend from those, k cosigners need to sign using ECC (e.g. schnorr) AND any one of the cosigners need to sign with SHRINCS. This is secure against home invasions as long as the burglar cannot break ECC. So this scheme is true multisig for the ECC part but is actually singlesig for the SHRINCS part (but both parts need to sign to spend).

However this scheme is not possible with the current draft soft fork proposal: if the tripwire activates and only PQC leaves remain, every sig must contain a SHRINCS part. Even without the tripwire, the current draft precludes this scheme as it splits the Leaf versions into two separate ECC leaves vs PQC leaves world, where neither world allows for leaves that can contain a mix of ECC-only sigs and PQC sigs.

I think it would be better to allow more freely mixing ECC and PQC sigs in the same leaf version.
If we wanted a tripwire, the restriction could be that leafs that contain a non-PQC OP_CHECKSIG must also contain a PQC OP_CHECKSIG (perhaps even unexecuted).

see a bit more details here: https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/15

---

Big thanks to everyone working on this draft btw.

-------------------------

zkchesterton | 2026-12-09 11:54:30 UTC | #82

The thing that I don't get with the Tripwire's usefulness as a fork-consensor is that if difficulty in reaching consensus on a crypto switch-off (assuming that is even something we want to do) scales with how expensive it is to attack. From this perspective, the Tripwire is only useful precisely when you can least trust it to be tripped honestly and it can be most trusted to be tripped honestly precisely when it is the least useful.

-------------------------

pyth | 2026-12-09 11:56:33 UTC | #83

Hi all, thanks for working on this,
while I think it's very important some spend time digging this subject, I found the tone of the proposal and the (urging) communication around  it disproportionate, afaik it has been triggered by a wave of vagueposting from ppl/entities likely trying to "pump their stock", or possibly launching a social attack on bitcoin. This could also imo be a very bad precedent if few rumors on X are sufficient to retarget the focus of talented bitcoin contributors into changing core foundations of bitcoin.

imho we should not even think to finalize nor activate such proposal until we have more informations about if/what's really broken, in my experience there is never a good solution to a vague problem.

A few thoughts about the technical proposal itself:

# secp256k1 and how sig scheme are bound to leaves

I definitively think secp256k1 must be part of this new taproot version, and happy to see it has been added in the last edit, but imo the leaf version should not dictate which signature scheme is allowed in the leaf, I'd rather have one leaf version where each checksig opcode has a variant for each of these scheme:
 - ecdsa / secp256k1
 - schnorr / secp256k1
 - SHRINCS
 - P-521

this way one could use a custom combination instead of being restricted to an "hardcoded" one, for instance a "single sig" wallet could have 2 leaves:
 - a regular `secp256k1_schnorr(A)` leaf used as happy path as long as nothing is provably broken in this configuration (or in the cases where an attack is just not economicaly viable by a very high factor)
- an "apocalypse backup" leaf like `and(secp256k1_schnorr(A), secp256k1_ecdsa(A'), shrinks(A''), p521(A'''))` where A/A'/A''/A''' are all (hardened) derived from the same mnemonic phrase, so the UX could be very similar to a "normal" single sig

what I like about the backup is it also prevent something that seems not even considered in this proposal: the new proposed signatures schemes could be broken **before** secp256k1. imo this isn't a far fetched scenario especially if we pick a NIST curve. It also seems scaling better, we dont pay the price of heavier sigs until (or if) it's really necessary, for instance consolidating a bunch of 10_000 sats utxo will almost certainly never be at risk, so you could "safely" use the regular leave even if an attack was technically possible.

# new crypto

I'm not a cryptographer, so it's a bit hard for me to give an opinion, the only thing my gut tell me is whe should stay away of curves/scheme approved by entities that has a documented history related to introducing backdoors into crypto-primitives.

# tripwire

I can see why one could want this from a theorical POV, but I think it's a very bad idea in practice, there is no one-threshold-fit-all, and at least I expect to have a way to opt-out of the mechanism (like with a different leaf version), just let me decide whats best for me and pay the price for it

As a last point, I'd like to say it's extremely hard to build good solutions/products on bitcoin for a simple reason: ppl working on the R&D of low level/protocol primitives are very often not the ones building the final product nor talking to users. Wallet/signing devices devs often need time to digest what the R&D guys conceptualized, and hit simple problems that are really hard to solve because some details/edge cases have been overlooked during the specification phase.

So please don't rush things while nothing is provably broken: a wrong fix can have worse consequences than the initial problem.

-------------------------

SomberNight | 2026-12-09 12:06:19 UTC | #84

[quote="pyth, post:83, topic:3338"]
* ecdsa / secp256k1
* schnorr / secp256k1

[/quote]

I think it would be complete overkill to allow ECDSA in the new output type. Not even segwit v1 allows it. Why would you want it? Let's keep it "simple", and only allow schnorr for the ECC part.

-------------------------

pyth | 2026-12-09 12:16:24 UTC | #85

for the sole reason we dont even know what problem this is intended to solve, if/when when have more details about what's possibly broken I'll agree to drop the ecdsa option, but at this point we just dont know and there is practically no cost to allowing it (but hey, I'm not a cryptographer, just a guy that try to make a "wallet" with a not terrible UX)

-------------------------

SomberNight | 2026-12-09 12:18:05 UTC | #86

[quote="pyth, post:85, topic:3338"]
there is practically no cost to allowing it

[/quote]

Of course there is cost to it. Currently, in segwit v1, OP_CHECKSIG means schnorr, while in segwit v0 and legacy script, OP_CHECKSIG means ecdsa. If you want to allow both, we need new opcodes.

-------------------------

pyth | 2026-12-09 12:23:03 UTC | #87

[quote="SomberNight, post:86, topic:3338"]
If you want to allow both, we need new opcodes.

[/quote]

yes, my point is we should add new opcodes anyway, and to repeat myself, we dont really know the problem to solve, maybe it's absolutely useless, I'm trying to keep an open mind until we know if/what is broken

-------------------------

SomberNight | 2026-12-09 12:38:57 UTC | #88

(I am not a cryptographer either.) Unlike ECDSA, Schnorr has a security proof assuming the hardness of ECDLP.

see [https://github.com/bitcoin/bips/blob/0eb2775bd8fffe05fabc61a6a263db0f9f503a1a/bip-0340.mediawiki#L34](https://github.com/bitcoin/bips/blob/0eb2775bd8fffe05fabc61a6a263db0f9f503a1a/bip-0340.mediawiki?plain=1#L34)

AFAIU, Schnorr being broken implies ECDSA being broken.

-------------------------

pyth | 2026-12-09 12:42:35 UTC | #89

[quote="SomberNight, post:88, topic:3338"]
AFAIU, Schnorr being broken implies ECDSA being broken.

[/quote]

In this context I'd agree to not have ecdsa, but I'm just not sure it's interesting to discuss that at the moment, we dont even know what means "broken", it's potentially only a social attack on bitcoin

-------------------------

ZmnSCPxj | 2026-12-09 12:55:40 UTC | #90

Let me counterpropose something and see if it gets better traction.

To the point "look at my cryptosystem, all ye mighty, and despair" (i.e. all cryptosystems fail eventually), we should consider the design instead:

* Use a TLV for public keys and signatures.
  * The type indicates what cryptosystem to use. The length is the length of the pubkey / signature in that cryptosystem.
    * Unrecognized types are accepted as "pass". This allows softforking in new cryptosystems later.
  * Allow concatted pubkeys / signatures; `OP_CHECKSIG` and friends will consider this as "pass" if all pubkeys  and signature types it recognizes pass validation (and skip unrecognized cryptosystems).

This is the better hedge, because we may eventually need to move to new cryptosystems.  Include all the things!  Use lattices!!!!  Use SHRINCS!  Use SHRINCS+secp256k1!  Use secp256k1+secp512k1!  Use lattices+SHRINCS!  Use novel crypto handrolled by a random person off the Internet!

The point is to ease being able to transition Bitcoin into different new cryptosystems for public-private key cryptography.

The above is for how things are validated at the SCRIPT layer.  However, there is also the consideration that ***different cryptosystems have different amounts of processing per byte of signature***.  So I also propose adding a ***variable weighting*** scheme.

* Use a new SegWit version.  Let us call this SegWitv2.
* At the SegWit `witness` field, we have a single hash committing to the `v2_witness` field.
  * `v2_witness` is a new field that is not sent to pre-SegWitv2 peers.  Thus, to pre-SegWitv2 peers, `v2_witness` has a weight of 0, which is great because we can easily increase weights in a softfork but cannot decrease weights so easily.
  * `v2_witness` has a type associated with each witness entry.  In the SCRIPT level, the stack is now typed and opcodes also validate the type associated with any stack inputs they consume.
  * The types for `v2_witness` stack items are:
    * General: these have a fixed, low weight per byte.  These are things like preimages, Merkle tree branch hashes in the Merkle tree existence proof.  I suggest making this lower than the current 1 WU / byte.
    * Program: these have a fixed, medium weight per byte.  The SCRIPT revelation of the Merkle tree existence proof must be of this type, or else pre-SCRIPT validation fails.
      * If we all suffer a brain injury, we can also add `OP_EVAL` which insists that its input program is of the Program type.
    * Signature: these declare a claimed weight. In pre-SCRIPT validation we accept that weight as true provided it is equal to or higher than the weight of General-type.
  * The type is ignored by most OPcodes.  However, `OP_CHECKSIG` and similar:
    * Validate that the signatures have the Signature type.
    * Will calculate the total weight of each cryptosystem type in the signature TLV sequence, add them up, and compare it to the claimed weight.  If the actual weight is greater than the claimed weight, fail validation.  For `OP_CHECKSIG`, `OP_CHECKMULTISIG` and `OP_CHECKSIGADD` these directly fail, not return a failure result on the stack!

This allows us to define the weight per byte of different cryptosystems differently, as various cryptosystems may have different amounts of processing per byte of witness item.

The `wtxid` commits to the SegWit `witness` stack, and with SegWitv2, the sole entry in the SegWitv0/v1 `witness` commits to the `v2_witness` stack.

In particular I think we should really lower the weight of preimages compared to signatures, preimages have very little processing compared to signatures. They still need to be transmitted, so they cannot be order-of-magnitude lower, but I think they should still be lower (i.e. General types above).

-------------------------

pgoorha | 2026-12-09 12:55:38 UTC | #91

Are you guys considering a a legacy signature sunset with a permanent recovery path here? Seems logical to have the deadline apply to spending with the old signature alone. A holder who can independently prove control of a specific coin keeps the right to claim it later. 

1. You're giving holders somewhere safe to move by activating the new output type and giving wallets, hardware signers, and custodians time to support it. A holder should then be able to migrate, restore a backup, and spend from the new output before the clock starts. Your proposal alread addresses this first step and leaves legacy coins to a separate decision. 

2. Then just publish one rule for everyone. Specify exactly which exposed legacy outputs it covers, the block height at which their old spending path closes, and the evidence nodes will accept afterward. Adopt those terms through Bitcoin’s consensus process. Apply them equally to a 2009 mining reward and any other output meeting the same criteria. No one needs to identify “Satoshi’s addresses.” 

3. Give a nice generous window until the cutoff, whereby a holder can use the existing key to move the coins. Satoshi could do so without identifying himself or explaining the transfer. This is the opportunity available even to someone whose wallet generated independent keys and never had a master seed. 

4. Then, at the cutoff, freeze each covered output that remains. Nodes enforcing the new rule reject a spend authorized solely by the retired signature. The output stays on the ledger. Recovering its old private key after that point becomes insufficient to move it.

5. Then allow a claim at any later date under a published test. The claimant must prove knowledge of an independent secret already tied to that exact output. A possible example is a retained seed that generated its public key under a specified, vetted derivation rule. The proof must keep the secret private and bind authorization to the claimant’s chosen destination, so copying the proof cannot redirect the payment. We would need to concede that this route requires a reviewed proof system and only works for outputs with qualifying evidence. 

6. Routinely let nodes verify the claim. A valid proof releases precisely the coins it covers. Otherwise, they remain frozen. A public writing sample, a convincing biography, or signatures from several old addresses confer no special entitlement. There is no tribunal and no exception for the founder. 

For Satoshi, there are three outcomes. 1. Migrate before the deadline and retain control. 2. Return later with qualifying independent evidence and recover the particular coins it covers. 3. Do neither and the coins stay frozen. The remaining risk is theft *before* the cutoff, while the old signature still works. That is why the timing matters in both directions: holders need a fair chance to move, and delay leaves exposed keys spendable for longer.

-------------------------

show1225 | 2026-12-09 14:02:31 UTC | #92

Unfortunately and structually, we have to somewhat rely on speculation as the government did not / will not disclose the detail but we have to move.

What we can speculate from NSA's releases:

1. 256-bit curves have already lost or will likely to lose the minimum 128 bit security (but are not practically attackable anytime soon).
2. The attack is classical (not quantum)
3. ECC and RSA have not degraded to be solvable by classical computers in polynomial or quasi-polynomial time (If so, their tone should be different.)

In that case, P-521 will buy a lot more time than secp256k1, most provably until CRQC arrives.
If you really doubt the security of P-521 curve, then you can hybrid P-521 and secp256k1.
We could even use P-256 curves as a bumper.

-------------------------

roconnor | 2026-12-09 13:54:29 UTC | #93

I haven't seen any discussion on the cost of P521 verification.  I know it is a bit early in the development cycle, but do we have any idea how much the P521 verification is going to cost on a per vByte basis in comparison to secp256k1?  In turn how is this going to affect block validation time, and block propagation time?

My understanding is that, generally speaking signature verification scale cubically in the bitsize of the ECC curve while the on-chain data only varies linearly in the bitsize of the curve.  Thus P-521 is going to be around 4× more expensive to validate on a per vBtye basis and probably much worse in practice given how optimized secp256k1 is.

The obvious alternative is P-384 which is cited as acceptable in the linked US government advisory. This would be *merely* 2.25× more expensive to validate on a per vBtye basis in theory, and again probably worse in practice. (as well as allowing users to have smaller transactions)

Is this extra validation cost really going to be acceptable?  Do we need to pad these new ECC signatures to increase their weight?

-------------------------

pyth | 2026-12-09 13:56:44 UTC | #94

@AntoineP maybe you should link this related post in the OP: https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts, I've been pointed at after posting my first comment here.

So something that was not obvious to me in the OP is why the separate leaf types, so my understanding is: it's just to make the tripwire works.

I think then there could just be a 3rd leaf version that has no tripwire feature and let mix sig types

-------------------------

MattCorallo | 2026-12-09 14:02:26 UTC | #95

Regarding the desires for a "choose your own adventure" approach to cryptography migration, I have a few comments.

We want people to migrate to safety. We can't just look at the "let me make my own decisions" response but also have to look at what those decisions would be. A common refrain I've seen is "let me keep using secp256k1 bare, behind a hash, and maybe have a PQ leaf behind if because I don't think anyone will break that".

I think this view entirely misses the risk profile we're in today. Let's imagine the ECDLP attack that (apparently) exists is similar in nature to the best known non-EC DLP attack. That would imply that there's some precomputation step that you do that's expensive and then each individual key you want to calculate the private key for is "free"! A hash ain't saving you there!

The Bitcoin system only works as long as there's broad, easily-understandable confidence in the underlying assumptions the Bitcoin protocol relies on. A world where every wallet has its own nuanced assumptions that can't realistically be communicated to their users isn't a world where users are safe, nor is it a world where people can remotely trust Bitcoin (let alone self-custody!).

An explicit goal at least I have here is to get to a point where "z-addresses means my funds are SAFU". Its easy to understand for bitcoiners who want to self-custody but don't live on X and spend all their waking hours learning about bitcoin, and easy for developers to deal with (rather than us pushing a million nuanced decisions about relative security of various cryptographic assumptions to the hundreds of wallet developers out there!)

-------------------------

Specter1 | 2026-12-09 14:04:15 UTC | #96

Thanks for the update. I get the intent: secp256k1 is back via additive hybrids, and that answers a lot of the pushback.

But it looks like we're trying to satisfy every part of the community by adding a leaf for each request. We're at five combinations, and people are already asking for more. Each one adds consensus code, test vectors, wallet support and audit surface. It also splits users into smaller, more fingerprintable groups, and since only the Merkle root is visible, it's one more way for a wallet to build a tree with no usable leaf.

A smaller set could cover most of it:

* **P-521 + secp256k1** for everyday spending
* **SHRINCS + secp256k1** as the PQ fallback

Given the time pressure, defaults will ship newer, less-reviewed code. Pairing each leaf with secp256k1 means a bug in the new primitive alone can't lead to theft. If a break is announced, users are already covered: P-521 and SHRINCS hold if secp256k1 weakens, and if it's quantum, the tripwire takes out the ECC leaf and everyone already has a PQ leaf to exit through.

The cost is roughly 100 extra bytes per ECC spend and a slightly higher lock-up risk if a verifier wrongly rejects a valid signature. That seems a fair price for two leaves instead of five.

-------------------------

kanzure | 2026-12-09 15:01:55 UTC | #97

[quote="ZmnSCPxj, post:69, topic:3338"]
By the same token, SHRINCS is not immune, either, and may have a flaw that ECC does not. My suggestion is to tripwire SHRINCS too, and disable version `a` if it triggers.
[/quote]


With regards to the idea of a tripwire applying to each new signature type, I wonder what would happen if somehow there was a simultaneous attack against all signature types, triggering the tripwires. If the tripwires were all mandatory then that would seem to be a very bad situation. Small coins, had the tripwires not been implemented or mandatory, might be able to survive in a world where an adversary could muster enough compute to attack the tripwires but otherwise might be unable to attack small coins to the same extent. But if the tripwires are mandatory and somehow all triggered at once, which yes is incredibly unlikely, then that would be an overwhelmingly bad scenario we voluntarily entered into. Our systems likely need to survive in public long into the far future. This seems to indicate that tripwires are less favorable, besides the aforementioned paternalistic issues with the concept.

-------------------------

instagibbs | 2026-12-09 15:41:47 UTC | #98

CAVEAT EMPTOR: Very early numbers, but looks like 3.6x per-byte verification time, for some basic optimizations.

-------------------------

kloaec | 2026-12-09 15:43:31 UTC | #99

> An explicit goal at least I have here is to get to a point where “z-addresses means my funds are SAFU”. Its easy to understand for bitcoiners who want to self-custody but don’t live on X and spend all their waking hours learning about bitcoin, and easy for developers to deal with (rather than us pushing a million nuanced decisions about relative security of various cryptographic assumptions to the hundreds of wallet developers out there!)

Yet Bitcoin Script lets you do things such as anyone can spend. Users don't play with opcodes, devs do.

The people interacting here are the ones who will have to deal with these decisions later on, not end users.
We already have to deal every day with users who decide to use Segwit instead of Taproot because of weird past design decisions, you can be 100% sure that the ones who will have to deal with user questions will be us, on the front lines, not the protocol designers.

All we want is the ability to use a post quantum algo in our taproot trees. As simple as that.

-------------------------

