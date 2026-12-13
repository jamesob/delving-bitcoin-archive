# Separate leaf types for ECC and PQC scripts

sipa | 2026-12-06 22:28:52 UTC | #1

<div data-theme-toc="true">

### Introduction

This post is about two seemingly unrelated design questions around post-quantum upgrades:
1. **Hybridization.** Whether to use pure PQC signatures, *hybrid* ECC+PQC signatures (needing both signatures to be valid), or leave the choice up to the user/wallet.
2. **ECC disabling.** The exact semantics of how ECC disabling works in post-quantum outputs (triggered by Tripwire, or a separate ECC-disabling softfork) once the time is right should work.

I think these are overlooked details, but they may matter, and they interact enough that it is worth discussing them together. Together, I believe they suggest a different design for selecting between PQC and ECC signatures than has been proposed so far; see Conclusion if you just want to see the result.

### Motivation

Consider the following strawman proposal:
* A new output type (P2MR or P2TRv2, doesn't matter) is added, whose script tree and leaf version (0xc0) is identical to P2TR today. Its only difference is the introduction of a new opcode `OP_CHECKSHRINCS`(*) that mimics `OP_CHECKSIG`, but takes as input a SHRINCS public key and a SHRINCS signature instead of ECC keys/signatures.
* Narrow ECC disabling (limited to the new output type), if it comes to pass (through tripwire, miner lockdown, or a separate softfork), would then make all uses of ECC `OP_CHECKSIG` illegal; only `OP_CHECKSHRINCS`-based spending would be allowed anymore.

Now imagine that someone who is perhaps extra paranoid constructs a "manual hybrid" script of the form `<ECC_pubkey> OP_CHECKSIGVERIFY <SHRINCS_pubkey> OP_CHECKSHRINCS`, which implements an "and" policy between ECC and PQC. Sadly, this does not work as intended. Under the semantics above, just executing the `OP_CHECKSIGVERIFY` instantly fails the script after ECC disabling, possibly burning the funds, despite the intent of really being secured by both. It's a user error, but possibly a scenario that will be very undertested.

The outcome here is that such "manual hybridization" just isn't possible with these semantics at all; scripts rely on ECC, on PQC, or on neither, but never on both.

This particular case can be dealt with. If the ECC disabling semantics were instead "run script normally until the end, and then if at least one ECC signature was verified, but no SHRINCS signature was also verified, fail". That would capture this example, but still behave undesirably in more complicated cases. A 2-of-3 policy, where one party is ECC only and the other two manually hybridize should post-ECC-disabling reject the ECC-only signer, but these disabling semantics would still allow it.

There are probably increasingly complex variations of these disabling semantics possible, which cover increasingly complex policies. For example, it would be possible to count the number of signature checks in both types, and require the number of SHRINCS checks to be at least as high as the ECC ones. However, I believe this likely still misses cases, and more importantly is the wrong direction to take. It is adding complexity to consensus rules for the sole purpose of preventing users to shoot themselves in the foot. That is an important goal, but the approach is effectively trying to impose an equivalence between the pre-ECC-disabling and post-ECC-disabling behavior of a script by trying to infer the intent. I don't think that should be the consensus rules' task.

(*) The same applies to a variant where no new signature checking opcode is added, but instead a prefix byte is added to each public key to indicate whether it is BIP340 or SHRINCS.

### Separate script leaf versions

There is a simpler approach that sidesteps this policy-equivalence guessing game: create separate script leaf version for the ECC world and PQC world. The former don't get any PQC signatures at all, and are the only ones affected by ECC disabling. The latter are all PQC, and possibly hybrid (more about that below), but offers no ECC-only functionality.

This doesn't aim for any kind of policy-equivalence, but requires users to write their policies for both worlds separately, making the semantics intuitive and unambiguous. I don't think it's possible to achieve more than that. It comes at the cost of potentially more leaves in the script tree, but also removes PQC keys from the ECC-world scripts, which is a net win (to the extent that using separate leaves for the two wasn't already the optimal approach).

It does leave the question of what the semantics of the PQC leaf version(s) are. We could have:
1. **No hybrids.** A variant of Tapscript where all public keys and signatures are SHRINCS.
2. **Mandatory hybrids.** A variant of Tapscript where all public keys and signatures are hybrid ECC+SHRINCS (think: both pubkeys and signatures are a concatenation of ECC and SHRINCS pubkeys and signatures, though we can do slightly better, see below). Signature checking opcodes just treat the concatenations as a single unit and verify both at once.
3. **Optional hybrids.** A variant of Tapscript where all public keys are *either* a SHRINCS key or a ECC+SHRINCS hybrid key, allowing the user to choose. This could depend on a prefix byte, or be based on the key length.

The last option brings back part of the functionality possible with separate opcodes, in a somewhat restricted, but more intuitive way.

Hybridization also has a weak downside, in that people who feel the ECC signatures will save their from implementation issues with their SHRINCS signature may choose to test or design less carefully. I think this is a second-order effect that doesn't weigh up against the first-order benefit of actually getting additional ECC protection in general, and not a reason not to do it.

### Why hybridize?

To answer this design question, I think we need to investigate what the value of hybridization is. If hybridization isn't useful at all, the simplest option is not supporting it whatsoever, and just have pure-ECC and pure-SHRINCS leaf types.

Traditionally, its goal is strengthening cryptographic assumptions. It constructs a compound signature scheme that remains secure as long as one of the two underlying schemes remains secure. This isn't a concern with SHRINCS I believe, as (like all hash-based schemes) its security can be proven just on the underlying hash function remaining secure. If that weren't the case (say, for a lattice-based PQC leaf version), I would argue for mandatory hybridization.

Another concern is implementation risk. SHRINCS is new, and wallets can mess up. Without the 17-year experience wallet developers have had with ECC-based schemes, it's not unthinkable that something is done incorrectly, inside the cryptographic code, or in the application layer above it. This is especially concerning if stateful signing is considered, as it offers far more ways of making mistakes.

An annoying aspect is that there is probably a negative correlation between those likely to make implementation mistakes, and those choosing to hybridize to protect against those, if the choice is optimal. Still, I believe making hybrids mandatory is too far, in a world that increasingly looks like it may need to move off ECC.

Thus, my view is that they should be optional. The result is a scheme with two leaf types:
* 1. **ECC-world.** All opcodes are ECC-only.
* 2. **PQC-world.** All opcodes decide based on the public key (e.g. through a prefix byte in the key) whether they are SHRINCS, or a SHRINCS+ECC hybrid.

The ECC-world leaf type would be encumbered by a tripwire, and subject to future disabling. Thus, every output is expected to carry at least one PQC-world leaf type, as anything else risks being burned through disabling.

### Future signature schemes

If need be, this can be generalized to future signature schemes being added, in a rather clean way.

Any time a new signature type is added with very weak assumptions (like SHRINCS today is), it can be added as an option to the PQC-world leaf type, which remains unencumbered by tripwire / disabling. It can also be added there hybridized with other schemes.

However, when a signature type is added that brings in new computation assumptions, that should go into a separate leaf type specific to that scheme, with its own dedicated tripwire.

So together this boils down to an output type where the leaves are:
* An **unconditional** leaf type, for emergency purposes, which is unemcumbered, and requires everything to have *at least* a very high confidence signature. Everyone is expected to have at least one such branch in each output.
* One or more **disableable** leaf types, one exclusively for each signature scheme, subject to that scheme not yet being broken.

In a limited way this gives us cryptographic agility within the new output type, by gating every scheme that might need disabling in the future behind a latch that can be locked if its assumptions break. Through an expectation that everyone have an unconditional emergency leaf in each output, coins aren't lost when that happens.

### Hybridization style

There are a number of different ways of constructing hybrid schemes. The easiest one is just concatenating the public keys, and concatenating the signatures, and checking both.

A recent [paper](https://eprint.iacr.org/2025/1844.pdf) suggested that there exist better options. One issue is **malleability**: when one of the two constituent schemes in a hybrid breaks, then the result is necessarily malleable: an attacker can find the private key, and create a new signature on the same message, while leaving the unbroken one intact.

One scheme, birds-of-prey 2, is particularly applicable to us. It works for ECC signatures, guarantees full non-malleability as long as either constituent scheme is not broken, and saves 32 bytes on top of concatenation. However, it's not a black-box construction, meaning that it requires customizing the BIP340/ECC part of the signature to take the PQC part into account. I don't believe its mild benefits (post-quantum non-malleability) are worth the complexity here.

However, there is a much simpler **"sequential combiner"** scheme, that does remain black-box, and gives malleability protection in one of the two directions:
1. First sign with the ECC scheme the message `msg`.
2. Then sign with the PQC scheme the message `msg || ECC_sig`.
3. Concatenate them.

This remains unforgeable and non-malleable as long as the PQC is not broken, and just unforgeable as long as the ECC is not broken.

### Conclusion

I propose that a future PQC update to Bitcoin uses a new output type, whose script leaves are:
1. **ECC world.** A leaf version restricted to pure ECC signatures, which is subject to tripwire and disabling if ECC is broken.
2. **PQC world.** A leaf version which on a per-key basis, through a prefix byte or otherwise in the pubkey, selects between:
   * pure SHRINCS signatures
   * sequentually-combined SHRINCS+ECC signatures

Where everyone is expected to have at least one PQC world leaf for emergency purposes.

### Acknowledgments

Thanks to @EthanHeilman for the helpful comments.

-------------------------

conduition | 2026-12-07 00:30:12 UTC | #2

I like it, the rationale is sound and convincing. Sequential combiners seem fine as an additional exension in the PQC world leaf version. If we support the addition of new sig schemes on the PQC world leaf version, this leaves open the door for novel conservative sig schemes like a hypothetical "SHRINCS+" with modern hash-based algorithms, or [NAEST](https://delvingbitcoin.org/t/introducing-naest-watch-only-wallets-and-stealth-addresses-for-post-quantum-bitcoin/3139), etc.

I will of course gesture to the elephant in the room, and note that deploying an ECC scheme in the new output type may be risky depending on the severity of the unpublished attacks, and the fertility of new research directions they unlock.

The current "official guidance" says 384 and 512 bit curves are OK _for now,_ so we could for instance deploy P521 or something of similar size. This guidance could well change suddenly, and certainly will change if CRQCs enter the chat. But in the interest of keeping our options open until the AI labs' attacks are made public, it may be wise to at least _prepare_ a new larger elliptic curve signature scheme to accompany a PQC scheme, so that we _can_ deploy it if we want to, once the dust settles.

Before anyone else suggests it: RSA is supposedly not affected by the new attacks, so in theory we could deploy RSA instead of ECC, to fill the role of a "conservative" classical sig algo with moderately compact sigs. But signing and notably keygen for RSA is incredibly slow, and it lacks rerandomizability so we don't even have the option to do xpubs with it. I would say it's probably not worth it.

-------------------------

tidwell | 2026-12-07 02:37:27 UTC | #3

[quote="sipa, post:1, topic:3288"]
1. **ECC world.** A leaf version restricted to pure ECC signatures, which is subject to tripwire and disabling if ECC is broken.

[/quote]

Allow me to try to convince you that this is a bad idea.

We should assume that the tripwire won't be tripped and that a subjective decision will be required. Devs/Core will be expected to act as an oracle to trigger, execute, and coordinate the disabling of ECC. Core already gets enough "crap" as it is; this idea will add unfair criticism and external pressure.

My concern is this will only make people upset by Core not acting fast enough, being too hasty, or being too conservative. Either way, people will paint Core as an authoritative regime, and the propaganda will be thick and unpleasant. This shouldn't be ignored; we've seen many talented people get discouraged by the mob. Since there is foresight to plan for this, it's much better to put this responsibility on the community up front, if possible, with the right tooling and flexibility. I'm by no means saying that putting the onus on wallet developers and services is fair, but it's much better to have that be the schelling point where these UX and security practices get normalized. I think it's possible to thread the needle on "(1) disabling if ECC is broken," but it's not worth the potential issues involved.

Given that constraint, I'm guessing a straight P2MR proposal may provide the flexibility I would consider superior, with the accepted tradeoff being to punt the "UX and security practices" to the user and the service/app/wallet developers.

Regardless of P2MR or your proposed: (1), (2). I'd argue whatever is decided should not need a potential subjective step or second softfork.

-------------------------

jonasnick | 2026-12-07 06:33:29 UTC | #4

@tidwell
Are you suggesting that (for new output types) ECC script leaves should not be disabled even if they turn out to be insecure? This puts regular users at risk, such as those who have shared their ECC *public* key with watch-only wallets, multisig co-signers, or other third parties.

The tripwire exists so that there is an expectation the script leaf can be disabled at any time such that disabling before the tripwire triggers does not constitute confiscation.

-------------------------

sjors | 2026-12-07 10:48:17 UTC | #5

[quote="sipa, post:1, topic:3288"]
This isn’t a concern with SHRINCS I believe, as (like all hash-based schemes) its security can be proven just on the underlying hash function remaining secure. If that weren’t the case (say, for a lattice-based PQC leaf version), I would argue for mandatory hybridization.
[/quote]

If the idea is to start with hash-based signatures and then gradually add new schemes in future soft-forks, then by this logic we should design with future mandatory hybridization in mind.

[quote="sipa, post:1, topic:3288"]
* 1. **ECC-world.** All opcodes are ECC-only.
* 2. **PQC-world.** All opcodes decide based on the public key (e.g. through a prefix byte in the key) whether they are SHRINCS, or a SHRINCS+ECC hybrid.
[/quote]

I suppose future post-quantum public key types could disallow the non-hybrid variant?

[quote="sipa, post:1, topic:3288"]
However, when a signature type is added that brings in new computation assumptions, that should go into a separate leaf type specific to that scheme, with its own dedicated tripwire.
[/quote]

A tripwire to disable the new scheme? Including its EC-hybridized form?

What about a hybrid consisting of two post-quantum schemes (maybe with an EC cherry)?

Regarding the "sequential combiner" scheme:

[quote="sipa, post:1, topic:3288"]
This remains unforgeable and non-malleable as long as the PQC is not broken, and just unforgeable as long as the ECC is not broken.
[/quote]

For hash based signatures I think this assumption is fine, but if we add more fancy cryptography, it's conceivable the PQC scheme breaks _before_ the ECC one. And if we allow PQC-hybrids, it's not always obvious which is going to break first.

-------------------------

gducharme | 2026-12-07 11:59:13 UTC | #6

I particularly like the separation of leaf types and the ability to isolate and disable individual cryptographic schemes.

However, I wonder whether we should generalize hybridization beyond the ECC/PQC distinction, including within the unconditional emergency leaf.

If we consider cryptographic security to be non-terminal, rather than assuming that any particular mathematical construction represents a permanent solution, there seem to be two orthogonal dimensions of diversification worth considering:

* Mathematical diversity: schemes relying on different hardness assumptions.

* Adversarial diversity: schemes originating from independent research ecosystems with competing strategic interests.

The latter addresses the possibility that an actor may possess a private cryptanalytic advantage against a scheme it publicly promotes. No assumption of an existing compromised standard is necessary for this to be a relevant threat model.

Would it make sense for the PQC leaf architecture to accommodate composite signatures across multiple independent PQC families, rather than specifically ECC + PQC?

An additional consideration is that the security of an output is ultimately bounded by its weakest available spending path. A composite authorization policy could lose much of its benefit if its emergency fallback relies on a single compromised primitive.

I appreciate the block-space and implementation costs associated with this approach. However, separating the initial deployment from the architectural capacity to accommodate such constructions later might allow us to preserve simplicity without limiting future options.

I've outlined the broader rationale here:

[Beyond Post-Quantum: Permanent Cryptographic Agility and Adversarial Diversity in Bitcoin](https://geoffreyducharme.substack.com/p/beyond-post-quantum-permanent-cryptographic)

My concern is less about which particular schemes we adopt today than whether the architecture we introduce now can accommodate successive generations of cryptographic assumptions without requiring us to fundamentally redesign it each time.

-------------------------

tidwell | 2026-12-07 17:28:24 UTC | #7

[quote="jonasnick, post:4, topic:3288, full:true"]
@tidwell Are you suggesting that (for new output types) ECC script leaves should not be disabled even if they turn out to be insecure?

[/quote]

Yes. Although a simple "yes" sounds bad.

[quote="jonasnick, post:4, topic:3288"]
The tripwire exists so that there is an expectation the script leaf can be disabled at any time such that disabling before the tripwire triggers does not constitute confiscation.

[/quote]

Fair. But expectations can be set with other schemes/ideas as well that may not involve the situation I'm raising.

As far as I see it, there's 3 ways to disable ECC with this approach:

1. Tripwire, a proof. (the cleanest approach, but it's unlikely imo).
2. Miner activation based on some combination of proof, rumors, news, hearsay. Then a BIP9 activation?
3. Core having substantial proof outside of a tripwire and pushing for an emergency and working with miners to expedite something something faster than a BIP9 activation?

@sipa @jonasnick, is this accurate of the available routes? I'd like to establish that before responding further. My concern is the subjectivity/judgment required for options 2 and 3.

-------------------------

sipa | 2026-12-07 18:25:32 UTC | #8

@tidwell 

This is an inevitable trade-off we make when deciding to continue the use of ECC in the face of rising concerns about its security. Either:
1. It's up to individual users/wallets what scheme to use.
2. There is an expected disabling of ECC, encouraging everyone to have an emergency PQC path.

I believe the primary goal of our efforts here should be to take as many coins and users out of the equation of the "freeze or steal" debate as possible, even if it can't be everyone. (1) does not accomplish this: of course almost everyone will stick with ECC due to the efficiency and features it has, leaving us all with the same systemic threats as before.

However, (2) does accomplish that: by establishing that any use of the new output type is expected to come with an emergency branch based on higher-confidence cryptography, the ECC branches can be disabled without perception of confiscation. Note this is all about ECC disabling just within the new output type, not existing old output types.

That inevitably comes with a trade-off that something or someone is given the ability to trigger that disabling. While unfortunate, there is no way around that. Indeed, the possibilities are:
1. Tripwire, using an on-chain ECDLP proof. This gives trigger power to any cooperative CRQC.
2. Miner lockdown, using hashrate signalling. This gives trigger power to the majority hashrate.
3. The Bitcoin ecosystem enacting a new consensus rule that disables outright. This gives trigger power to the "economic majority" (the term is inaccurate, but that's what it's been called before).

Indeed, Tripwire is unlikely to trigger. But to be clear, that is the point. It is not intended as a security mechanism. It is there to codify the expectation of ECC disabling in the consensus rules, so it is clear to everyone that not having a SHRINCS branch in there is risking burning your own coins. Hopefully that makes options (2) and/or (3) less controversial.

As for perception issues around (2) and (3) you highlight, that's certainly a concern, but I think it is inevitable. I want to make it clear that to me, this is probably the most crucial part of any PQC upgrade design. Without it, we're sticking with ECC forever. With expected disabling, it's a temporary assumption (for those that migrate).

I think questions around the technical details, like P2MR or something else, separate leaves or using opcodes, even the existence of Tripwire or not, are all implementation details in this regard. The crucial point is that ECC disabling needs to be a built-in expectation, from day one.

-------------------------

shinobi | 2026-12-07 18:57:52 UTC | #9

This entire contention could be sidestepped by implementing new ECC opcodes that simply alias the exact behavior of the existing ones. The aliased duplicates could be encumbered by a Tripwire, or disabled in a future softfork, leaving the original ECC opcodes untouched. This could push the entire decision of subjection to Tripwire to the application layer, make that exposure entirely opt-in, and resolve any disagreements over this issue. 

Users/applications that wish to have ECC continue functioning regardless of the eventual outcome with security can do so (and I think its foolish given both the lack of any details as to the computational cost of the currently claimed security break, or the economic realities of any future quantum computer, to discount a reality where ECC does break but is perfectly crypto-economically secure below some value threshold), and those who wish to have the security of a global killswitch can use the aliased opcodes. 

Simply by virtue of having to make a choice at all is in my opinion a *very* strong guarantee that regardless of what choice a user makes, it will be an informed one where they are equipped to structure their wallet and their behavior in sharing public key data to keep their funds safe.

-------------------------

Jonny1000 | 2026-12-07 23:24:31 UTC | #10

[quote="sipa, post:1, topic:3288"]
The ECC-world leaf type would be encumbered by a tripwire, and subject to future disabling. Thus, every output is expected to carry at least one PQC-world leaf type, as anything else risks being burned through disabling.

[/quote]

This is not perfect. But I agree with this. I think this is the least bad option compared to all the other options.

There are essentially two reasonable choices here:

1. **Never disable the ECC leaf**
   Upgraded users and new wallets should be encouraged to always have a PQ path ready for when ECC breaks. Therefore wallets and users should stop using the ECC path before it becomes too vulnerable and avoid having their coins stolen this way. The downside is that some users will inevitably continue to use the ECC path when it's too late and then lose funds.

2. **The ECC leaf should be disabled at an appropriate point**
   This freeze should be considered as far less controversial than a general vulnerable coin freeze softfork for old output types, because this only applies to users who upgraded to be “quantum safe”. These users should therefore hopefully always have a PQ path ready. And it was made clear at the time this upgrade was done that the plan was always to disable ECC here, if the risk of a break becomes elevated or a tripwire goes off. The downside is that some users may fail to have a PQ path when the ECC path is disabled and this would result in the destruction of coins. There may be data and estimates around, about the number of coins that may be destroyed.

Perhaps option 2 is better. Because option 1 is more novel. It seems likley that some users will continue to broadcast vulnerable transactions, despite having an PQ path, because they didn't know what to do.

-------------------------

Razor | 2026-12-07 23:50:19 UTC | #11

[quote="sipa, post:1, topic:3288"]
Still, I believe making hybrids mandatory is too far, in a world that increasingly looks like it may need to move off ECC.

[/quote]

If we use something like SHRINCS, I agree that a hybrid should not be mandatory.

However, if you use a signature scheme based on a different assumption, such as ML-DSA, you could introduce mandatory hybrid option and and a PQ-only option alongside the ECC-only option by using three worlds:

1. ECC-only with a tripwire
2. Hybrid (ECC + ML-DSA) - mandatory
3. PQ-only with a tripwire

This has one important advantage: users cannot rely solely on PQ cryptography.

Consider the opposite scenario, where ML-DSA is broken by a classical attack before ECC is broken. In a two-world case, users who chose to use PQ-only scripts would then be at risk of having their coins stolen. In a three-world case, however, a tripwire could disable the PQ-only path, requiring users to switch to one of the two remaining paths, both of which rely on ECC.

-------------------------

cryptoquick | 2026-12-08 03:06:15 UTC | #12

Some concerns.

You haven't walked back P2TRv2 yet, and it isn't a serious proposal for three reasons:

1. It requires two soft forks to protect things, not just one.
2. The second soft fork must have uncanny timing or else CRQCs just start sweeping Taproot outputs before the activation date.
3. It saddles everyone with a vestigial extra 32 bytes key from the on-chain commitment that must be revealed when spent, and there's no path to getting rid of that without a third fork, which .

As for P-521, that's a NIST curve, also known as secp521r1, so that's a no-go. Not what Satoshi would have wanted.

I recommended K-521 for QuBit. That was never specified by the SECG, but we can infer the parameters from K-256 and P-521, just using a higher bit order Koblitz point.

You also don't know if they'll even have Schnorr signatures, just a naive ECDSA?

Not including K-256 (aka secp256k1) in the proposal is an unfortunate oversight.

About the Tripwire, there's no monetary incentive to trip that, so it just expects CRQCs to trip it out of the goodness of their hearts. The Canary approach used by QuBit involves the community to fund the canary however they might wish, including a wallet tip. It accumulates but also rotates every 2016 blk DA. Additionally, having it as a separate soft fork, also suffers from the uncanny timing problem, and prevent it from being used to activate changes, such as Canary Activation, as proposed in my QuBit draft.

Also, Pieter, you have previously said you want to freeze Satoshi's coins. And the point about freezing is only about P-521, lol, which is not something anyone is using right now. So when you say no freezing P-521, that's... A hilarious choice of words people aren't reading closely.

Also, some suggestions, in a similar vein to the petty ones you gave for P2MR:
Lizard people love to talk about hybridization. Hybrid cryptography also is often used to refer to hybrid symmetric+asymmetric constructions, such as EtM+AEAD. To help with that, there is RFC 9794, and the term you're looking for is multi-algorithm.

Oh, and as an olive branch, I would be open to changing P2MR to use SegWit v3, if you would like to use SegWit v2. If there are other changes, we can discuss them in another thread on Delving, or in a GH PR.

-------------------------

ajtowns | 2026-12-08 10:09:58 UTC | #13

[quote="sipa, post:1, topic:3288"]
* 2. **PQC-world.** All opcodes decide based on the public key (e.g. through a prefix byte in the key) whether they are SHRINCS, or a SHRINCS+ECC hybrid.
[/quote]

This would not support schemes like "k/n ECC + 1/n PQ" which would remain secure against both an external attacker that breaks ECC (they can't solve 1/n PQ), and against a sub-k group of signers who don't gain access to an ECC break even after though such a thing is available.

Ref: https://x.com/phyrooo/status/2129880042876375105

You could support that behaviour with a similar design, something like:
 * leaf version E: no post-quantum opcodes, subject to global tripwire disablement
 * leaf version Q: "CHECKSIG" opcodes that support both ECC and PQ, and can be used arbitrarily. ECC operations are still validated after tripwire fires, but should be assumed to not provide much security. scripts that do not require a PQ checksig are allowed by consensus, though could perhaps be disabled via standardness, and should not be supported by a wallet (ie, scripts without OP_CHECKSIG_PQ should be automatically converted to leaf version E, eg).

-------------------------

AdamISZ | 2026-12-08 11:08:46 UTC | #14

[quote="sipa, post:8, topic:3288"]
I believe the primary goal of our efforts here should be to take as many coins and users out of the equation of the “freeze or steal” debate as possible, even if it can’t be everyone.
[/quote]

I understand why you say that, but I don't believe that should be our primary goal. Our primary goal should be to preserve the ability of users to hold, and use, bitcoin without the risk of external actors taking it, against their will; that includes disabling it. The goal of getting coins into not-immediately-stealable outputs by incentivizing moving them is for sure a good goal, but to whatever extent it clashes with the former, it has to be sacrificed, in that case.

[quote="sipa, post:8, topic:3288"]
As for perception issues around (2) and (3) you highlight, that’s certainly a concern, but I think it is inevitable. I want to make it clear that to me, this is probably the most crucial part of any PQC upgrade design. Without it, we’re sticking with ECC forever. With expected disabling, it’s a temporary assumption (for those that migrate).

I think questions around the technical details, like P2MR or something else, separate leaves or using opcodes, even the existence of Tripwire or not, are all implementation details in this regard. The crucial point is that ECC disabling needs to be a built-in expectation, from day one.
[/quote]

> Without it, we’re sticking with ECC forever.

I disagree. And in particular, it makes me think that, paradoxically, tripwire-*only* might be the best choice, even though I'm in the (huge) camp of people that want to point out that an adversary won't trigger it. The problem is *discretion* (as @tidwell argued above I think) and a tripwire, weak as it is, does not have that issue. You said "This gives trigger power to any cooperative CRQC." but I think that's just semantics. The philosophy of bitcoin has always been "replace trust with cryptographic verification" and this aligns with that philosophy; it's mathematical/computational fact, it's objective.

 Yes I know nobody wants the disabling to require an attack already to be possible, but it does have that advantage. I am going to weakly call back to my 192 bit canary suggestion from earlier, even though I conceded at the time that it isn't worth it, I might change my mind!

Also, in a way, it's a funny thing to say: if we were *literally* sticking with ECC forever it could only be because it's impossible to break :)

-------------------------

SomberNight | 2026-12-08 13:03:06 UTC | #15

// comment was in a moderation queue for too long and aj ninja'd me in the meantime:

[quote="ajtowns, post:13, topic:3288"]
This would not support schemes like “k/n ECC + 1/n PQ” which would remain secure against both an external attacker that breaks ECC (they can’t solve 1/n PQ), and against a sub-k group of signers who don’t gain access to an ECC break even after though such a thing is available.

[/quote]

TL;DR: I too want "k/n ECC + 1/n PQ" schemes, because I do not know how to do HD multisig with SHRINCS. Though even if that was possible, that would be much more expensive as SHRINCS sigs are large.

---

One problem I see with SHRINCS is, AFAIU,

* it is not possible to do bip32-like un-hardened derivation with it.
* Hardened derivation OTOH should be possible at least.

(Please correct me if I am wrong on either point, all of the following relies on this understanding.)

No un-hardened derivation means no HD watch-only wallets.

---

If you consider a singlesig (single cosigner) wallet, cold signing is possible:

* user has an offline PC and an online PC
* offline PC has secret seed, it derives the addresses
* user pre-generates and exports (e.g. 1000) addresses, and imports them on the online PC
* So the online PC watches addresses, and this export-import might have to be redone occasionally, when the online wallet runs out of addresses.
* PSBTs can be prepared on the online watchonly wallet, signed with the offline wallet, and broadcast online, as usual

All reasonable so far.

---

Except, how would you do HD multisig? (SCRIPT-based, as in OP_CHECKMULTISIG/OP_CHECKSIGADD)

I am most interested in the (simpler) multisig use case where there are NOT multiple parties involved, but only a single person, who wants to geographically split their secret keys and never have a sufficient signing quorom available in any single physical location. (So e.g. Shamir schemes do not work)  That is, how do you do self-custody that is resistant to home invasions?

Assuming a new OP_SHRINCS opcode, and assuming EC-based opcodes will never get disabled and can be used in the same spending path as OP_SHRINCS, I have a toy construction:

* say we want a 2of3 scheme
* generate 3 seeds on different PCs, calculate a bip32 (EC) xpub for each, like in olden times
* somehow combine the 3 xpubs, into a single HD SHRINCS root secret, e.g. `shrincs_hd_secret = sha256("new_pq_ms_scheme" || sorted(xpub1,xpub2,xpub3))`
* so the public\*\*\* output script descriptor to watch the wallet becomes:
  `sortedmulti_singleshrincs(2,xpub1,xpub2,xpub3)`
  * `[***]`: notice how this descriptor contains EC pubkeys but also the (single) root *secret* key for SHRINCS
* The output scripts generated from this descriptor could use something like BIP360, and have two leaves in the script tree for spending. The first leaf could just be a 2of3 OP_CHECKSIGADD (schnorr) with the three child pubkeys. This leaf could have a PQ-tripwire. The second leaf could be also a 2of3 OP_CHECKSIGADD (schnorr) with the three child pubkeys *and* combined with a "singlesig" OP_SHRINCS for the child shrincs "pubkey".
* this public\*\*\* output script descriptor could be put on an online PC for a watch-only wallet, or the watch-only wallet could use imported addresses (as in the singlesig cold signing I described earlier)
* the paper backups at each (3) physical location would contain this public\*\*\* output script descriptor, and 1 of the 3 secret seeds

Properties:

* if any of the 3 physical locations is compromised, the OP_SHRINCS check can be passed,
* but to pass the schnorr spending criteria, at least two locations need to be compromised
* this gives protection against local gangster home invasions
* if the NSA breaks down your door and they get any one of your backups, they would only need to *also* break schnorr/EC, and maybe they can do that. but maybe my threat model does not care.

IMO this scheme would be useful if ECC has 80+ bits of security. i.e. if only nation states have large-enough classical computers or CRQCs to break ECC, but it cannot be done on widely available commercial hardware.

---

Sipa's ECC-world/PQC-world proposal however is not compatible with my geographically distributed toy scheme unfortunately :frowning:

Hence my question is, if we want to forbid ECC OP_CHECKSIG (at any point, even after a tripwire), how to do HD multisig?

[quote="sipa, post:1, topic:3288"]
This particular case can be dealt with. If the ECC disabling semantics were instead “run script normally until the end, and then if at least one ECC signature was verified, but no SHRINCS signature was also verified, fail”.

[/quote]

I note that my toy scheme would work with those consensus restrictions.

-------------------------

niftynei | 2026-12-08 17:03:49 UTC | #16

[quote="sipa, post:1, topic:3288"]
Where everyone is expected to have at least one PQC world leaf for emergency purposes.

[/quote]

this is difficult to enforce succinctly with a merkle root address type. 

I'd argue that including the ECC-only tripwire is unnecessary. If the PQC scheme is found to be broken before the ECC scheme, will we have a tripwire provided for the PQC side of things? Why include the ECC tripwire then? If someone chose to use this address type and isn't using the hybrid PQC-ECC scheme, I think it's fine if they experience a sudden loss (note that this is unlikely, due to hashing inherent in P2MR, it is more likely they get sniped in the mempool.)

It would be worse, imo, for someone to discover that they:

1) Migrated to the new address type, using a faulty implementation of the new scheme, which did not include any PQC leaves
2) The tripwire got tripped
3) Discovers much later that their funds are effectively burned

The odds of user recovery are higher with a weakened or broken cryptography scheme than a completely disabled one.

(fwiw, updating the ECC curve to a higher bit-count one makes another point I wanted to make (why include the ECC-only pathway at all) much more difficult, since it's not an apples-to-apples comparison of using P2PKH. it seems very reasonable for transactoors to want to use a higher security bit ECC, while avoiding using PQC.  But is that really a choice we should allow people to make, if they're taking the pains to transfer their funds to a 'safer' address type at all? What class of user is switching to a 'higher-security' address type, and only opting into the ECC version of that? One on a budget?)

-------------------------

AdamISZ | 2026-12-08 17:22:29 UTC | #17

[quote="niftynei, post:16, topic:3288"]
If the PQC scheme is found to be broken before the ECC scheme, will we have a tripwire provided for the PQC side of things? Why include the ECC tripwire then?
[/quote]

It's a good point to raise. My immediate reaction was "but random self-reducibility" and my clanker agreed with me :) Basic idea is if you trip a wire or kill a canary for a group like a prime order ECC group, you've demonstrated an ability which is guaranteed(? i think) to generalize. Not so simple with breaking a cryptographic hash's assumption. I think saying more about what's happening on that side (hash) is above my pay grade, I only know that it's more complicated.

-------------------------

kloaec | 2026-12-09 11:42:20 UTC | #18

I don't believe we should disable ECC, tripwire or not. Even within just this new output type.

I'm happy with just new signature algorithm opcodes, so I can do what the first post is showing, without its constraints. The OP started the design with requirement of a tripwire, which IMHO should not even exist, so the design makes no sense to me.

Watch-only -> don't trust random watchers?

Co-signers -> same.

Maybe before discussing the design, it would be worth discussing this primitive of the need for a tripwire at all.

-------------------------

seduless | 2026-12-09 21:58:08 UTC | #19

re: "sequential combiner" scheme

[quote="sipa, post:1, topic:3288"]
2. Then sign with the PQC scheme the message `msg || ECC_sig`.

[/quote]

Do we want to preserve the SHRINCS same-message retry [safety](https://github.com/SHRINCS/shrincs-bip/blob/f6ec72bce4835a4b881a759c464c34c1aeb6d7a8/SHRINCS.md?plain=1#L1105)?

On the stateful path, randomized ECC signatures make each retry of the same transaction a different message for SHRINCS. A retry is then a second message signed by the same one-time key, which SHRINCS's same-message retry safety no longer covers.

-------------------------

cykros | 2026-12-10 00:17:22 UTC | #20

Can't get behind the requirement for PQC.

Not sure what's so hard about letting people make their own decisions.

It'll be hard enough for most people to do so given how overly careful the wallet providers are -- we don't have any wallets that even fully implement miniscript aside from bitcoin-cli with rawtx's.

The idea that anyone's sitting here going "man, I really hope that the protocol development doesn't let me do things that might hurt myself" is delusional.

Meanwhile Satoshi let us lock coins through 2140 because he was making a system to be used by users who did with it what they saw fit.

Honestly it's getting exhausting having to come back and say this stuff. I just wonder if y'all are going to URSF when someone does this in a manner that doesn't show utter disdain for the users of the network.

-------------------------

salvatoshi | 2026-12-10 10:45:43 UTC | #21

I struggle to understand what is the advantage of new Script versions, over just adding the new features to the CHECKSIG* opcodes. On the contrary, more diverging Script versions seem a recipe for more technical debt, implementation bugs, and delays in adoption. For incremental features, keeping the new Script a strict superset of the old Script seems to me a better option.

You can't save people who don't migrate, and people who migrate will use whatever the commonly used wallets will offer as the default migration path. So simply _having_ the new features seems to me practically as good as it can get.

Whether a publickey should sign with secp256k1, P-521, SHRINCS, and even whether this key should be disabled by a tripwire is IMHO better expressed by the key itself. Each key that is longer than 32-bytes could have a 1-byte (or varint) prefix that identifies the key, and whether it uses a tripwire. For example:

- <32 bytes x-only key>: secp256k1 x-only key, no tripwire (unchanged)
- 0x00 + <32 bytes x-only key>: secp256k1 x-only key, with ECC tripwire
- 0x01 + <P-521 key>: P-521 key, no tripwire
- 0x02 + <P-521 key>: P-521 key with P-521 tripwire
- etc

Versioned keys with unassigned versions remain successful to allow new versions to be added later.

(On P2TR, these new keys should probably remain discouraged by standardness rules)

This would allow keeping Scripts in P2MR essentially the same (or a strict superset) as in P2TR. Some technical details as per [this discussion](https://delvingbitcoin.org/t/handling-pq-signatures-on-the-stack) (and whether a separate 0xC2 leaf version is still better because of them) remain to be taken into consideration, but it seems to me that this addresses the failure scenarios in the initial post, while avoiding the ECC/PQC world partitioning, leaving all the features opt-in, and allowing flexibility to wallet developers – which seems to be a widely voiced request from many people.

Documenting in the BIP that "ECC-tripwire AND PQC" is wrong while "ECC-no-tripwire AND PQC" is OK seems enough to prevent wallets from making such mistakes.

-------------------------

