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

