# Some thoughts on Tripwire

0300dbdd1b | 2026-12-11 02:02:04 UTC | #1

I've been following the recent discussions around Tripwire and wanted to share my views on the proposal, both as a mandatory and as an opt-in mechanism.

By mandatory, I mean that using the new ECC-only functionality necessarily implies accepting its disabling semantics, not that adoption of the new output type itself is mandatory.

## Why Tripwire?

In [Design for a Bitcoin cryptography upgrade](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/1), Tripwire is described as:

> a game-theoretical mechanism to incentivize usage that makes future upgrades easy.

As sipa [explains in his original mailing list proposal](https://www.mail-archive.com/bitcoindev@googlegroups.com/msg01763.html):

> the tripwire isn't actually expected to ever trigger.

The expectation is that ECC-only leaves would eventually be disabled through a subsequent soft fork. Tripwire is intended to give credibility to that expectation and influence the behaviour of users and wallet developers beforehand.

The rationale for encoding this expectation into consensus is that, as sipa [explains](https://www.mail-archive.com/bitcoindev@googlegroups.com/msg01763.html):

> the future ecosystem isn't beholden to those

The intentions of today's protocol designers do not guarantee that the future ecosystem will agree on disabling ECC.

As jonasnick [explains](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/4):

> disabling before the tripwire triggers does not constitute confiscation.

By making disabling part of the original consensus rules of the output type, proponents argue that a subsequent disabling soft fork would be less controversial, since users would already have committed to spending conditions subject to disabling.

Tripwire establishes a stronger commitment in that regard, but the desirability of that commitment depends on the desirability of disabling itself.

There are two questions here: **whether establishing an expectation of cryptographic disabling is desirable,** and **whether Tripwire is an appropriate mechanism for doing so.**

## Wallets and PQC adoption

In [Separate leaf types for ECC and PQC scripts](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/8), sipa argues that without expected disabling:

> of course almost everyone will stick with ECC due to the efficiency and features it has

The concern is that wallet developers may implement P-521 without implementing SHRINCS recovery paths, since the former is sufficient to construct and spend outputs and is much closer to existing wallet architectures.

Kev [expresses a related concern](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/108):

> The tripwire gives wallet makers a reason to build and test that backup from day one

This is particularly relevant to users who may leave their funds untouched for years and expect their wallet to have anticipated a cryptographic transition on their behalf.

However, **the risk of losing funds following a cryptographic break already provides an incentive to adopt stronger cryptography.**

Users concerned about quantum resistance can demand PQC support from their wallet developers or move to wallets providing it. Wallet developers, in turn, have an incentive to meet that demand.

Wallet defaults, standards and tooling could also encourage the use of PQC recovery paths without making ECC functionality conditional on its eventual disabling.

Users and wallet developers do not always make optimal security decisions, but that alone **does not** establish that an additional incentive at the consensus level is necessary.

That incentive also comes at a cost.

One of the arguments for hybrid signatures in the [original proposal](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/1) is that:

> wallet implementation problems are a concern.

Yet disabling ECC-only leaves could make funds permanently unspendable precisely because of such implementation problems.

As niftynei [points out](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/16):

> The odds of user recovery are higher with a weakened or broken cryptography scheme than a completely disabled one.

Tripwire does not guarantee:

* The existence of a functional PQC spending path.

* Its recoverability from backups.

* Its equivalence to the intended security policy of the ECC spending path.

A wallet might construct an incorrect SHRINCS leaf, fail to back up the necessary information or simply fail to implement recovery correctly. Such problems may remain unnoticed until the recovery path is needed.

Without disabling, a defective PQC recovery path might still leave the user with an ECC-based recovery option, depending on the state of ECC security at that time.

This additional risk of permanent unspendability **is intentional** and is part of the incentive mechanism. Whether introducing it improves security overall depends on how effectively it changes wallet implementations and user behaviour.

There is also a concern [raised by](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/10) Jonny1000:

> some users will inevitably continue to use the ECC path when it’s too late and then lose funds.

Even when users have a functional PQC spending path, they may continue using ECC after it has become unsafe.

Disabling would prevent such users from spending through vulnerable ECC-only leaves once the disabling takes effect. Without disabling, wallets would need to stop using those paths themselves.

Another argument [raised by](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/95) MattCorallo is the desirability of having easily understood security expectations for the new output type:

> “z-addresses means my funds are SAFU”.

The concern is not only about what users understand, but also about leaving hundreds of wallet developers to make independent decisions about cryptographic assumptions.

Having a common expectation of ECC disabling could simplify some of those decisions. However, consider three outputs:

* One whose spending paths all require SHRINCS authorization.

* One containing separate ECC and PQC spending paths.

* One containing only ECC leaves.

All three could use the same address format while having substantially different security properties.

The first could remain secure against an ECC break independently of disabling. The second may depend on the secrecy or eventual invalidation of its ECC spending paths. The third would become unspendable following disabling.

As kloaec [points out](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/99):

> Users don’t play with opcodes, devs do.

Tripwire may reduce the number of decisions left to wallet developers, but meaningful security guarantees would still depend on their implementations and standards.

## Disabling ECC

Introducing stronger cryptographic primitives and disabling weaker ones **are two independent decisions.**

Bitcoin still provides `OP_SHA1` despite its known collision vulnerabilities. Breaking collision resistance is obviously not equivalent to breaking ECDLP, but the availability of a cryptographic primitive does not imply that applications should rely on it.

The security of a DSA is not necessarily binary either. The cost of an attack, the value being secured, the duration of public-key exposure and the possibility of reusable precomputation all matter.

A cryptographic breakthrough might render some applications of a DSA economically insecure while others remain sufficiently secure for their intended use.

This is also a concern raised by reardencode, who [refers to](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/37):

> spending paths that may remain perfectly suitable for smaller holders

Solving the discrete logarithm of a predetermined P-521 NUMS point would certainly constitute a significant cryptanalytic achievement. Whether every affected spending path should consequently become unavailable is a separate question.

There is also a distinction between explicitly wanting disabling semantics and accepting them because they are bundled with other desirable functionality.

Someone might migrate because they want access to stronger cryptography or P2MR, rather than because they want their spending paths to be subject to eventual disabling.

While adopting the new output type would constitute acceptance of its consensus rules, it would **not** necessarily indicate that users consider disabling desirable. Making Tripwire independently optional would make that particular choice more explicit.

An expectation of future disabling also creates an expectation that the ecosystem will coordinate that disabling at the appropriate time.

As tidwell [points out](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/3):

> Devs/Core will be expected to act as an oracle to trigger, execute, and coordinate the disabling of ECC.

Tripwire provides an objective trigger, but does not resolve disagreements over when ECC has become sufficiently insecure to warrant a preemptive disabling soft fork.

### Systemic risk

As sipa [states](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/8):

> Without it, we’re sticking with ECC forever.

Here, he is referring to the built-in expectation of ECC disabling, not necessarily Tripwire itself.

The argument, further developed in [his thread on expected ECC disabling](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/1), concerns the aggregate cryptographic assumptions on which Bitcoin depends, rather than solely the security of individual UTxOs.

The objective is to replace cryptographic assumptions over time rather than indefinitely accumulate them.

Even users who have migrated to stronger cryptography may be affected by the consequences of widespread reliance on a vulnerable DSA. Individual incentives and wallet competition do not necessarily address this systemic risk.

However, retaining support for a DSA is different from remaining dependent on its security.

Bitcoin could retain ECC functionality indefinitely while progressively reducing the amount of funds vulnerable to an ECC break.

Properly constructed hybrid signatures, for instance, remain resistant to signature forgery as long as at least one of their constituent signature schemes remains secure. Assuming there are no alternative vulnerable spending paths, breaking ECC would not be sufficient to spend the corresponding UTxOs.

Reducing Bitcoin's exposure to a cryptographic assumption does not necessarily require removing the corresponding functionality from consensus.

That being said, voluntary migration **provides no guarantee** that this exposure will eventually become negligible.

### Adoption

The effectiveness of mandatory Tripwire in reducing systemic risk also depends on adoption of the new output type.

Existing output types would remain unaffected by the proposed Tripwire. Users unwilling to accept its disabling semantics could simply continue using them.

As reardencode [states](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/37):

> This will cause users (myself included) to hesitate to migrate to the new output type

There are two potentially competing effects:

* Mandatory Tripwire may encourage PQC adoption among users of the new output type.

* Mandatory Tripwire may discourage adoption of the new output type itself.

A more permissive output type might attract users who would otherwise continue relying on existing ECC-based outputs. Conversely, widespread adoption of the new output type without corresponding PQC adoption could establish another long-term dependency on ECC.

It is unclear which approach would ultimately result in less systemic exposure.

There is also the question of economic spendability. Depending on signature sizes and fees, some UTxOs that are economical to spend through ECC may no longer be economical to spend through PQC, even when their PQC recovery paths are perfectly functional.

Coupling the introduction of stronger cryptography with a controversial deprecation mechanism could also delay reaching consensus on the upgrade itself.

## Beyond ECC

If the reasoning for Tripwire is valid, it should arguably extend beyond ECC.

Indeed, sipa already [considers generalizing the approach](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/1) to future signature schemes, suggesting that schemes introducing new computational assumptions should have:

> its own dedicated tripwire.

The distinction being made is between schemes based on conservative cryptographic assumptions and schemes introducing additional assumptions that Bitcoin may eventually need to move away from.

SHRINCS is designed to rely on SHA-256, which Bitcoin already depends on extensively. This is why it is intended to serve as an unconditional emergency spending option, while other schemes could be introduced through additional disableable leaf versions.

The rationale for expected disabling also influences which cryptographic primitives are considered worth introducing in the first place. Part of the [argument against supporting P-384](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/1) alongside P-521 is the potential cost of coordinating its eventual disabling.

Post-quantum DSAs may themselves eventually become vulnerable, and their widespread adoption could introduce similar systemic concerns.

Constructing an objective cryptographic trigger is not necessarily as straightforward for other schemes as it is for ECDLP. Different attacks may affect different parameters, keys or security properties, without necessarily generalizing to other instances of the scheme.

As kanzure [asks](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/97):

> what would happen if somehow there was a simultaneous attack against all signature types, triggering the tripwires.

The proposed unconditional emergency leaf is intended to provide a way out of multiple disabling events, assuming the output contains one and it remains secure and usable.

There is also the question of how to handle hybrids between schemes whose relative security may change over time.

As Sjors [points out](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/5):

> if we allow PQC-hybrids, it’s not always obvious which is going to break first.

This is not an argument for extending Tripwire to every DSA, let alone every cryptographic primitive. Accepting its underlying rationale would, however, have implications for how future cryptographic primitives are introduced into Bitcoin.

## Script expressiveness

Another consideration is the effect of disabling semantics on Script.

The separation between ECC and PQC leaves makes disabling easier to reason about. Simply disabling an ECC signature opcode could otherwise invalidate a spending path requiring both ECC and PQC authorization, despite an ECC break not being sufficient to satisfy it.

However, the restrictions imposed by the two leaf versions also limit which combinations of signature checks can be expressed within individual leaves.

A concrete example, discussed by [ajtowns](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/13) and [SomberNight](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/81), is a spending policy combining a k-of-n ECC threshold with a 1-of-n PQC threshold.

As ajtowns [notes](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/13):

> This would not support schemes like “k/n ECC + 1/n PQ”

This construction requires both thresholds to be satisfied. It retains the ECC multisig threshold against attackers who cannot break ECC, while providing additional protection against an external attacker capable of breaking ECC but lacking a PQC key.

It cannot be expressed directly under the proposed restrictions on ECC and PQC leaves.

As shinobi [points out](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/120), public address derivation can still be achieved by constructing separate ECC and SHRINCS spending paths:

> leaf A: (unique ECC key per address) and leaf b: (the same SHRINCS key across all addresses).

This addresses the address derivation problem, albeit with privacy trade-offs when using the SHRINCS path. It does not reproduce the conjunctive spending conditions discussed by SomberNight.

ajtowns also [suggests](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/13) retaining two leaf versions, but allowing arbitrary combinations of ECC and PQC signature checks in the unconditional leaf version. Wallets or standardness rules could discourage ECC-only spending policies in that version.

This would provide more flexibility, but would also allow users to construct ECC-only spending paths unaffected by disabling, weakening the original expectation.

There are legitimate reasons for avoiding complex disabling semantics, and the proposed restrictions may be a reasonable solution given that requirement.

Without the requirement for mandatory disabling, however, more flexible combinations of signature schemes could be considered.

## Opt-in Tripwire

Making Tripwire optional addresses the concern that users must accept disabling semantics to benefit from the newly introduced cryptographic functionality.

As shinobi [suggests](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/9):

> make that exposure entirely opt-in

This could be achieved through separate leaf versions, signature opcodes or public-key types, depending on the desired granularity.

erickcestari, for instance, [proposes](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/122):

> `OP_TRIPWIRE_<curve>`: fails the script once a valid signature for that curve’s NUMS point has appeared on chain

Combined with independent signature verification opcodes, such an approach could also address some of the restrictions on Script discussed above.

However, **making Tripwire optional weakens much of its original justification.**

Wallet developers could still implement non-tripwired P-521 without implementing SHRINCS, and Bitcoin could still develop a systemic dependency on the newly introduced curve.

Widespread voluntary adoption could reduce that dependency, particularly if wallets use Tripwire by default, but this would once again rely on application-layer decisions.

An opt-in Tripwire should therefore also be evaluated on the additional functionality it provides to individual users.

### Avoiding another migration

Avoiding a second large-scale on-chain migration is arguably one of the most compelling benefits of Tripwire.

However, [P2MR](https://bips.dev/360/) with PQC support already provides much of this functionality under certain assumptions.

Consider an output containing two leaves:

```
Leaf A: <ECC_pubkey> CHECKSIG
Leaf B: <PQC_pubkey> CHECKSIG
```

Assuming an attacker cannot reconstruct the ECC spending path and its Merkle proof, the wallet can stop revealing ECC leaves once ECC is considered unsafe and subsequently spend through the PQC leaf.

No intermediate migration transaction or consensus-enforced disabling would be necessary, assuming the PQC spending path remains secure and usable, and the hash-based commitment remains secure.

This does not cover every use case. As sipa [points out in his original proposal](https://www.mail-archive.com/bitcoindev@googlegroups.com/msg01763.html), it may impose:

> extremely onerous restrictions on public key sharing.

Public-key sharing is intentional in many wallet architectures and multiparty protocols. It is not merely a question of preventing xpub or descriptor leaks.

As MattCorallo [points out](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/95), a cryptanalytic breakthrough could involve:

> some precomputation step that you do that’s expensive

followed by inexpensive individual key recovery.

Users might not have sufficient warning to stop using ECC before exposing their keys, and even short-exposure attacks could become practical.

For users whose ECC spending paths are already known to potential attackers, or who wish to retain the ability to share them, Tripwire provides genuine additional functionality, assuming disabling occurs before exploitation.

Alternatively, users could require both ECC and PQC authorization from the outset, at the cost of larger signatures on every spend.

The benefit of Tripwire is the ability to retain inexpensive ECC-only spending while committing to the eventual invalidation of potentially exposed spending paths without consuming their UTxOs.

### Spending-path invalidation

As jesseposner [argues](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/109):

> Tripwire doesn’t force a choice, it provides one.

The ability to encode future invalidation as part of a spending policy is useful. This is an argument for making such functionality available, **but does not in itself establish why that commitment should be mandatory for users of the new ECC functionality.**

Spending-path invalidation is also **not specific** to cryptographic deprecation.

Previous proposals such as [OP_BEFOREBLOCKVERIFY](https://www.learnbitcoin.com/archive/t/2021/op-beforeblockverify-discussing-and-opcode-that-invalidates-a-spend-path-after) have explored related functionality, albeit with unresolved reorg-safety concerns. If spending-path invalidation warrants a consensus change, it may be worth investigating whether a more generic mechanism can be introduced safely.

## My opinion

I'm opposed to mandatory Tripwire, but not fundamentally opposed to an opt-in mechanism.

I believe the security of a UTxO should remain the responsibility of its owner, and that cryptographic risk management should remain at the application layer. I'd rather have stronger cryptographic primitives made available without introducing additional risks to incentivize their adoption.

While I understand the systemic concerns motivating Tripwire, I don't find the arguments for making it mandatory conclusive. Making it optional, on the other hand, removes much of its original justification, leaving primarily its utility as a spending-path invalidation mechanism.

I find that functionality useful, but would prefer a more generic mechanism if one can be implemented safely. If not, I'd rather have none.


---
<small>*Note: I obviously used AI to help with phrasing, grammar and readability. The views and conclusions expressed here are my own, and I take full responsibility for the content.*</small>

-------------------------

Specter1 | 2026-12-11 02:49:54 UTC | #2

On the unspendability risk: I think it actually argues for the tripwire. SHRINCS will likely need more maintenance and verification than secp256k1 for a while: state management, backups, newer code. That's extra work many wallets won't do unless they have a reason to. Without the tripwire, many would treat their SHRINCS integration as 'just in case' code that's rarely exercised, and that's where bugs hide. If the SHRINCS leaf can become the only way out, wallets have every reason to test it, audit it and verify backups.

On UTXO security being the owner responsibility that works for advanced users, but most people never change defaults. The safe option should be the default, and riskier choices should be explicit and opt-in, not the other way around

Without the tripwire, nothing pushes people toward SHRINCS, so over time more and more funds end up on ECC only. If ECC breaks one day, we're stuck choosing between letting those coins be stolen or freezing them, the same dilemma we face today with legacy outputs, just bigger.

-------------------------

0300dbdd1b | 2026-12-11 12:58:25 UTC | #3

I agree that rarely exercised recovery code is a concern especially with a new signature scheme like SHRINCS. Tripwire gives wallet developers an additional incentive to maintain and test that code but it doesn't necessarily mean it'll be exercised more often. The question is whether introducing an additional risk of fund loss is the right way to incentivize those practices.

I also fully agree that wallets should be secure by default and riskier spending policies should require an explicit opt-in. Isn't that essentially what we already do with custom descriptors ? Wallets can default to PQC or hybrid spending policies and let users explicitly opt into alternatives. I don't think this requires mandatory disabling at the consensus level though.

Regarding systemic risk, I understand the concern about accumulating more funds vulnerable to an ECC break and ending up in the same situation we're in today. But I wouldnt say that nothing pushes people towards SHRINCS without Tripwire. The risk of an ECC break is itself an incentive to adopt it.

Mandatory Tripwire might encourage PQC adoption but it might also discourage migration to the new output type altogether. If users who don't want Tripwire just stick to existing ECC-based outputs instead I'm not sure we've reduced systemic exposure at all.

-------------------------

Specter1 | 2026-12-11 13:30:29 UTC | #4

Fair point, nothing pushes was too strong. The risk of a break is an incentive, but not enough on its own. SHRINCS is heavy, and if the protocol allows ECC with no plan to ever disable it, most people will assume devs think it's safe. They'll stay on ECC until the danger is obvious, and by then it's usually too late.

About the risk of losing funds, the tripwire only cuts ECC once ECC is already broken. By then the ECC leaf isn't much of a way out. If breaking keys is cheap, the attacker can just RBF every exit attempt, paying the fees with stolen coins, on lots of keys at once. So the ECC leaf turns into a trap more than an escape.

Descriptors make a safe default possible, sure, but not likely. Look at Taproot almost every big wallet supports it, very few use it by default. People and wallets go for whatever is simplest and cheapest. And if the protocol never expects ECC to be disabled, why would a wallet bother making PQ the default?

I also don't think many people would stay on legacy outputs because of the tripwire, mostly advanced users who can handle their own risk. And legacy is way riskier anyway secp256k1 alone, keys often exposed, no PQ fallback. The tripwire own risk stays small if wallets actually implement and test SHRINCS properly, and that's the whole point of it.

The way I see it, if someone honest finds the break, like a lab, they prove it and ECC gets cut. If a thief finds it, there will be victims, but a lot fewer. Almost every P2MR coin will have a SHRINCS way out because of the tripwire, keys that were never revealed can't be attacked, and once ECC is cut, exposed keys are useless to the attacker.

-------------------------

sjors | 2026-12-12 19:20:53 UTC | #5

Cross posting my most recent thinking on tripwires:

https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/20

Adding to that: I think the tripwire makes sense for a slow migration with a potentially long, and highly uncertain, time horizon.

A tripwire lets you fully use the nice things(tm) secp256k1 offers, until a few years before *quantum computers* make it unsafe. Or until a few years before regular incremental classic-cryptography changes make it unsafe.

It can't really deal with sudden surprises. And it appears we may have received such a surprise.

But let me still explain the original idea - as it was *before* people started talking about P-521. In other words: as of last week.

The plan was not to wait for a benevolent quantum-computer operator to trigger it. Instead, it's a social contract: "by using the new address type, I agree to having the spend path removed at some point in the future, by some TBD mechanism". You cannot then later complain: "hey, my wallet doesn't have SHRINCS, don't freeze my EC paths!"

Why do you want such a social contract in the first place? Because it encourages people to start migrating to post-quantum addresses early, instead of in a stampede closer to the actual problem. And it encourages wallet developers to build these things early on.

A typical descriptor would then be:  `p2mr({tripwire(pk(A)),shrinc(B)})` (leafs comma separated). When times are good, you spend with A, after the tripwire you spend with B, no rush to migrate.

A long time ago, last week, it would have been just `tr2(A, {shrinc(B)}}` (where the key-path tripwire is implied, I'm making this notation up as I go). That design didn't have room for *optional* tripwires. Then I learned that for any `tr2(A)` the public key [can't be bigger than 40 bytes](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/21). So the whole taproot design doesn't scale to bigger curves. That's why I shifted my position to be more in favor of `p2mr()`.

The `p2mr()` also seems a bit more flexible, e.g. it opens the door to *optional* tripwires.

Other variants seems fine, e.g. a hybrid: `p2mr({pk(A) AND shrinc(B)})` (one leaf that demands both).

Heck, you can even allow the unsafe `p2mr({pk(A),shrinc(B)` - this will get stolen when the quantum computer sees your descriptor. But this should be recommended against, and the opposite social contract holds: don't come lobbying for a freeze - it's up to you migrate in time.

-------------------------

cykros | 2026-12-12 20:28:32 UTC | #6

Having tripwire opt-out does seem acceptable to me. The option not to use it is what I'd hunker down on; which potion the bit is in by default is far less of a concern.

And yes it does seem like something most users of the address type are likely to use.

I do wonder though what this default even means at the protocol level. It seems more a wallet design choice in the first place. The protocol seems more likely to check a bit for 0 or 1, as the length of the transaction will require that it be there in the first place to keep with the serialization scheme.

It's interesting to see how this protocol vs wallet design aspect has been coming up around this and I think it itself may be a bigger gain we get out of these arguments than whatever additional address type we end up with. Core should be free to design how they like, and the protocol should be abstracted away from those considerations so that we get the freedom to explore different ways of doing Bitcoin, and get the benefit of market forces to find what works best.

Core still gets to be a reference by setting defaults, but needn't dictate all choices when flexibility can be maintained. Casual users can thus avoid needing to be perpetually online, but adventurous ones can be at liberty to explore the frontiers in ways that everyone can enjoy the benefits of their experience.

-------------------------

shafemtol | 2026-12-12 23:27:37 UTC | #7

Here is an opt-out mechanism I think I could get behind. There are three leaf variants (whether by different script versions or special opcodes):

1. Script contains at least one PQC verification. Always valid.
2. Script contains only ECC verification, no PQC. Only valid *before* a Tripwire trigger.
3. Script explicitly opts out of PQC despite Tripwire activation, containing only ECC verification. Only valid *after* a Tripwire trigger.

The point of separating the opt-out leaf from a regular one is twofold: To ensure application designers make an active choice about what cryptography to use after ECC alone is generally considered too weak, and to ensure the user is making an informed choice before trying to broadcast a vulnerable transaction to a network with potential ECC attackers: If the pre-Tripwire leaf spend is rejected by the network, then depending on the available alternate leaf variants, the user may choose to perform an opt-out leaf variant spend through e.g. a miner they trust, or choose a PQC leaf if they consider the risk of an ECC attack as too big.

-------------------------

