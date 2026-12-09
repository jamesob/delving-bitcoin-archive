# PQC output type discussion

sipa | 2026-07-27 21:25:57 UTC | #1

This topic of PQC transaction output types in Bitcoin has been discussed in many different places, but often in somewhat unrelated threads. So I'm creating this thread in the hope to have those discussions in one place.

Before starting, I want to give an overview of what output types I have seen discussed so far, their variations, and their properties. I hope to keep this objective, and will go into my own opinion below. Feel free to suggest corrections or omissions, as I haven't followed this debate very actively until recently, and the list below is mostly informed by my own interests and the discussions I participated in.

### Output types

  * **P2MR** "Pay to Merkle Root" ([BIP-360](https://github.com/bitcoin/bips/blob/8c369ac8e60629ac6c032ffe21bb5ec5b35213d7/bip-0360.mediawiki)): The txout stores the Merkle root of a tree of leaf scripts. Spending reveals the Merkle path, the leaf script, and the inputs to satisfy it. I assume the addition of opcodes or leaf script versions that introduce PQC functionality (not included in BIP-360). This loses some spending efficiency compared to P2TR (see below), but does not reveal EC points on chain before spending.
  * **P2TRv2** "Pay to Taproot v2" (unclear origin): The exact same semantics as [BIP-341](https://github.com/bitcoin/bips/blob/9783d61f1b9c81231581fee026c8e8cb9499d265/bip-0341.mediawiki) P2TR, but with PQC opcodes/leaf types added, and with an expectation that a future consensus change will disable ECC keypath/opcodes *just within the output type itself*. Leaves an EC point exposed on chain for every output, but is most similar to today's usage.
  * **P2TRH** "Pay to Taproot Hash" (proposed [here](https://delvingbitcoin.org/t/public-key-recovery-for-ec-leaves-in-p2mr-bip-360/2603/17)): Like P2TRv2, but the scriptPubKey contains a hash of the tweaked point *Q*. Key path spending uses public key recovery (see below), giving it the same weight profile as P2TRv2, without EC point on chain. Needs a new [BIP-340](https://github.com/bitcoin/bips/blob/9783d61f1b9c81231581fee026c8e8cb9499d265/bip-0340.mediawiki) variant, and breaks batch validation.
  * **P2QR** "Pay to Quantum Resistant" (unclear origin): Identical to P2MR, but all ECC opcodes are disabled from the start. This makes it unconditionally quantum-resistant, but loses the efficiency of ECC even before Q-day.

#### Variations

  * **Public Key Recovery** (PKR) (proposed [here](https://delvingbitcoin.org/t/public-key-recovery-for-ec-leaves-in-p2mr-bip-360/2603)): a special leaf version is added whose "script" is just an EC public key hash. Spending needs just a signature, and verification is done through EC public key recovery to match against the hash. This reduces the spending size by ~32 bytes by not publishing the public key explicitly at spend time, at the cost of needing a [BIP-340](https://github.com/bitcoin/bips/blob/9783d61f1b9c81231581fee026c8e8cb9499d265/bip-0340.mediawiki) variant, and breaking batch validation. This could also be done through a separate opcode instead.
  * **New witness style** (proposed [here](https://delvingbitcoin.org/t/public-key-recovery-for-ec-leaves-in-p2mr-bip-360/2603/23), discussed more [here](https://delvingbitcoin.org/t/segwit-commitment-to-post-quantum-witness-data/2702)): this allows a new output type (or a new opcode) to access an additional witness extension to the transaction format, which can have arbitrary discount/costing rules for new witness data. This comes at the cost of needing to deploy a transaction serialization change and P2P protocol extension.
  * **Tripwire** (proposed on [ML](https://groups.google.com/g/bitcoindev/c/aWYtPLVPZ3U/m/htpzI5r3AgAJ)): a proof for ECDLP breaking can be published on-chain, and this automatically disables ECC opcodes/keyspaths *just within the output type itself*. This makes it unambiguously clear that EC disabling is expected.
  * **Miner lockdown** (proposed on [ML](https://groups.google.com/g/bitcoindev/c/aWYtPLVPZ3U/m/htpzI5r3AgAJ)): a softfork signalling mechanism (e.g. [BIP-9](https://github.com/bitcoin/bips/blob/8c369ac8e60629ac6c032ffe21bb5ec5b35213d7/bip-0009.mediawiki)) is used, not for a separate softfork, but to let a hashrate majority trigger disabling of ECC opcodes/keypaths *just within the output type itself*. This avoids the need for ecosystem action for EC disabling, at the cost of giving miners more power.
  * **Hybrid PQC opcodes** (one scheme discussed [here](https://delvingbitcoin.org/t/bird-of-prey-2-non-malleable-schnorr-pq-signatures/2514)): instead of offering pure PQC opcodes/paths, have them accept hybrid ECC+PQC signatures. This provides security if a PQC scheme were broken (possibility [classically](https://eprint.iacr.org/2022/975)) or used incorrectly (especially with efficient hash-based schemes being stateful), as long as ECC is not broken. The downside is (even) larger signatures and higher verification costs.
  * **Separate PQC leaf version** (proposed on [ML](https://groups.google.com/g/bitcoindev/c/aWYtPLVPZ3U/m/C-YAZUZaAgAJ)): restrict PQC opcodes to a separate leaf version which has no ECC opcodes. Depending on tripwire/lockdown/disabling semantics, this may avoid surprises when mixing both, at the cost of preventing the usage of (user-defined) hybrid schemes in script.

### Properties

(based on [this post](https://delvingbitcoin.org/t/public-key-recovery-for-ec-leaves-in-p2mr-bip-360/2603/22)</small> and [this post](https://delvingbitcoin.org/t/public-key-recovery-for-ec-leaves-in-p2mr-bip-360/2603/23))

|Property | P2TRv2 | P2TRH | P2MR | P2MR+PKR | P2QR|
|--- | --- | --- | --- | --- | ---|
|**Security**<sup>1</sup> |  |  |  |  | |
|&nbsp;&nbsp;&nbsp;After deposit | 🟥 | 🟨 | 🟨 | 🟨 | 🟩|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;+ PQC spend | 🟥 | 🟧 | 🟨 | 🟨 | 🟩|
|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;+ ECC spend | 🟥 | 🟧 | 🟧 | 🟧 | ⬜️|
|**Efficiency**<sup>2</sup> (1 ECC + 1 PQC) |  |  |  |  | |
|&nbsp;&nbsp;&nbsp;ECC sig spend bytes | 64 | 64 | 128 | 96 | ∞|
|&nbsp;&nbsp;&nbsp;PQC overhead bytes | 32 | 32 | 32 | 32 | 0|
|**Miscellaneous** |  |  |  |  | |
|&nbsp;&nbsp;&nbsp;Unmodified BIP-340 | :white_check_mark: | :cross_mark: | :white_check_mark: | :cross_mark: | ⬜️|

Where:
* 🟥: only secure if ECC was disabled, or no CRQC exists.
* 🟧: also secure under the combination of (a) there is no address reuse, (b) there is no pubkey sharing<sup>3</sup>, (c) no short-range CRQC exists, and (d) there is no collusion between long-range CRQCs and a hashrate majority
* 🟨: also secure under the combinaton of (a) no reuse and (b) no pubkey sharing, without the need for (c) or (d).
* 🟩: CRQC is no threat
* ⬜️: not applicable

---
* <sup>1</sup>: P2MR can be used in a PQC-only mode, which has equivalent security to P2QR.
* <sup>2</sup>: The bytes under "Efficiency" correspond to WU when used with the existing segwit witness. With new witness styles, they can be given arbitrary WU.
* <sup>3</sup>: P2MR can be used in a way that remains secure under a limited form of descriptor sharing before ECC spend, if all ECC opcodes are inside PKH constructions, and no actual EC points are shared. It is not compatible with xpub sharing, MuSig, adapter signatures, or FROST.

-------------------------

sipa | 2026-07-27 21:23:00 UTC | #2

Next I'll give my own (current) view. It is an opinion, and I would like to convince others of its merits, but is by no means a NACK of alternative options.

I believe the best solution is a combination of P2TRv2 and P2MR, covering distinct use cases.

* **To make "emergency" PQC available to as many users as possible**: a P2TRv2 output type, with Tripwire and Miner Lockdown, and with a hash-based PQC signature opcode.
  * The primary design goal is maximizing ease/incentives for adoption: every user/coin that adopts it, is one that is no longer subject to the steal-or-freeze dilemma. I consider that dilemma an severe threat to Bitcoin (a more urgent one than CRQCs themselves even), because both options involve giving up a fundamental value proposition Bitcoin has. Still, all coins that move to PQC-enabled outputs beforehand are taken out of the equation, and that long tail is something near-future development can have an impact on. Thus, I believe maximizing those ought to be our #1 priority. To that end:
    * P2TRv2 preserves the same fee profile as P2TR, avoiding "not migrating because it costs more", and does not lose the P2TR incentives that brings. This also minimizes negative impacts on Bitcoin prior to Q-day.
    * For developers/infrastructure, it is maximally close to today's world, avoids the complexity of adding a new witness style or a new ECC signature scheme.
    * It is compatible with most/all workflows I'm familiar with, including xpub/descriptor sharing (it would mean a static/short list of PQC keys in the descriptor, which isn't great for privacy, but much better than users not being able to adopt PQC at all).
  * I'm ambivalent about making the PQC opcode hybrid. Stateful signature schemes are scary, and only permitting them to be used in conjunctions with ECC would give me more confidence about not losing security due to incorrect usage. It however also adds complexity for adoption, and as mostly an emergency mechanism, users may opt for the safer stateless signature schemes anyway.
  * No P2MR or P2TRH. These add additional complexity, cost, or both, to users that may stifle adoption, and I believe the additional security to be had from the ability to not expose EC points on chain before ECC spending requires careful and uncommon workflows from users anyway (no key reuse, no xpub/descriptor sharing, very different hardware wallet designs, ...). Those who are willing to adopt those clearly do not need "ease of adoption", can thus use P2MR (see below) instead.
  * The primary goal is having something available that can be adopted quickly. The actual automatic ECC-disabling mechanisms (especially Miner Lockdown) that may be more bikeshed-prone could be introduced later when/if CRQC threats are closer.

* **To prepare for longer-term full migration**, a P2MR-based output type, with Tripwire and Miner Lockdown as well, plus a new [witness style](https://delvingbitcoin.org/t/segwit-commitment-to-post-quantum-witness-data/2702) to give its ECC usage the same fee structure as P2TR. It comes with hash-based PQC opcodes as well, and post EC disabling, newly discounted versions of those can be added.
  * The primary design goal is putting the pieces in place for a longer-term migration plan, even if the actual cryptographic schemes to make that realistic don't exist yet, are too slow/large, or have too low long-term confidence in their security. To that end:
    * No more P2TR variants, to avoid the overhead/complexity of a privileged ECC-only path which is useless in a post-ECC world.
    * Starts by adding infrastructure for new witness styles, even though that adds complexity, because a full migration post-CRQC will need those anyway. This likely complicates rollout and adoption, but that is fine; this is mostly intended for usage after Q-day.
  * Urgency is not as important here, and this can be deployed on a longer timescale than the P2TRv2 output type above. The use of a new witness style may need a lengthy upgrade anyway, because it needs a transaction serialization / P2P change to rely new witness data.
  * This can also functions as a fallback option for users to send theirs coins to post-CRQC if somehow ECC disabling does not happen in time, or users who want to safeguard their coins for that eventuality. I think the benefits of that option are limited, but recognize there is demand for it.
  * Depending on which PQC scheme is added here, and CRQC sentiment at the time, hybridization may be more important here, as there is less downside to its complexity and size, and this is intended for longer-term migration.
  * Use of PKR is possible here, but given that PKR verification is (slightly) slower than normal ECC verification, I don't think it's unreasonable to just use normal BIP-340 for ECC instead, and use a costing/discount model that compensates for it.

---

#### Regarding "relying on EC disabling"

[quote="conduition, post:32, topic:2603"]
I have more to say on P2TRv2, but for now I will hold my tongue and issue a request to proponents of P2TRv2: solve the EC-disabling timing problem, then let’s circle back and reassess.
[/quote]

Let's zoom out for a bit. *All* continued use of ECC in the face of rising CRQC probability relies on some entities making the call as to when ECC is to be considered vulnerable, and none of them have perfect visibility into whether a CRQC might exist. The differences between the various schemes are just in which entities those are:
1. Any scheme implicitly allows the **future Bitcoin ecosystem** to make that call, through an ECC-disabling consensus change.
2. With Tripwire, any **cooperative CRQC** can make that call.
3. With Miner Lockdown, the **hashrate majority** can make that call.
4. With P2MR and P2TRH, the **owners of the coins** can make that call too, under certain conditions.

The EC-disabling timing problem, as you call it, is the P2TRv2-specific lack of (4), I believe? That is undeniably a difference, but I think it is easy to overstate its importance, as in practice many if not most users of other other output types will equally rely on (1)-(3). Many casual users are likely not paying close enough attention, and will defer to others regardless. Any user that shared public keys/xpubs/descriptors to untrusted parties or reused addresses, gave up their ability to make that call, possibly in ways beyond their control (how can they stop being paid to the same address twice?), or even unknowingly.

So seen in perspective, P2TRv2 is effectively offering users the ability to opt out of making that call themselves. Given that many likely weren't going to exercise that anyway, and it comes with reduced cost, simplicity, and/or impact on the ecosystem, possibly increasing adoption before Q-day, I think that is a win. And once P2MR is available too, (4) remains an option for those actually willing and able to take advantage of it.

I'm not disagreeing that this results in a tenuous position of needing to rely on timely ECC-disabling, but I don't think it is unique to P2TRv2. It is the price we pay for wanting to continue to use ECC for as long as possible. 

[quote="conduition, post:32, topic:2603"]
Otherwise P2TRv2 is DOA, because it would be built on hope and not cryptography. Until then, I doubt further debate will be fruitful.
[/quote]

I don't think things are that black & white.

If you want a "cryptographic" level of confidence, the only option is P2QR (or even disabling ECC entirely). Anything else, e.g. P2MR, involves some hope that one of (1)-(4) above can act in time before a CRQC emerges. We don't do just P2QR, because of a (very reasonable) trade-off between adoption and security: P2QR would only be adopted by a tiny minority, so we accept (1)-(4) in addition to purely cryptographic assumptons, in exchange for (likely) far more coins being able to move to PQC outputs in the first place. Those who do not want to rely on (1)-(4) have the option of using P2MR in a PQC-only fashion.

Going from P2MR to P2TRv2 is a (IMO small) further step in the same direction: it accepts just (1)-(3) is enough, in exchange for getting an output type that is possibly more easily adopted, cheaper, with less impact on Bitcoin before Q-day. Those who do not want to rely on (1)-(3) alone and want (4) have the option of using P2MR still if both are available.

You can argue that that step is a step too far, and that this trade-off is not worth it. I would disagree with that, but it is a defensible position. Dismissing it as "not cryptography" is not a constructive stance, however.

#### Regarding "Timing Q-day accurately"

A common theme I see being brought up in predicting Q-day is that we shouldn't expect a nice progressing of milestones being broken along the way, [quipped](https://scottaaronson.blog/?p=9665#comment-2029013) by Scott Aaronson as:

> asking “so when are you going to factor 35 with Shor’s algorithm?” becomes sort of like asking the Manhattan Project physicists in 1943, “so when are you going to produce at least a *small* nuclear explosion?”

I accept that view, and the conclusion that one shouldn't wait to deploy PQC until there are measurable milestones. That is, we should be working now towards providing PQC output types in Bitcoin. But that is what we're doing, I think, and this discussion is part of that.

But I also think it's good to not take this too far; I expect there will still be milestones, they will likely just happen at a compressed pace, shortly before CRQCs become feasible. The fact that we shouldn't wait to *deploy PQCs* isn't the same as saying we shouldn't wait to *disable ECC*. Even a few weeks notice may be enough with Miner Lockdown. If it's something that's clearly close to CRQC-levels, I can see that happening without much drama (note, again, I'm just talking about ECC disabling within the PQC output type(s), not general freezing).

This is an optimistic scenario. I obviously cannot promise that this is how things will go. If CRQCs happen entirely unexpectedly, and come into non-cooperative/malicious hands, we inevitably have a problem. However, I think there is little we can do today (besides providing a PQC output type) that improves the outcome in that situation: there will be chaos, forks with emergency general freezes, and various techniques implemented for recovery of old coins. Since it's likely an undermining of Bitcoin's value proposition anyway ("altcoin bootstrapped with Bitcoin's UTXO set"), I see little reason why recovery techniques couldn't be hardforked in even.

On the other hand, preparing for outcomes where ECC disabling can be timed correctly is something we can do today, so that is where I think our focus should lie.

-------------------------

jeanpablojp | 2026-07-29 13:39:19 UTC | #3

A small data contribution to the table: I [implemented BIP-360 P2MR in Bitcoin Core on regtest](https://delvingbitcoin.org/t/bip-360-p2mr-implemented-in-bitcoin-core-on-regtest-vector-results-measurements-spec-feedback/2751) and measured spends end to end, so some of the Efficiency estimates can be grounded in actual transaction numbers.

Measured with identical transactions where only the input side differs (one input, one P2TR output, `SIGHASH_DEFAULT`, a `<key> OP_CHECKSIG` leaf):

|spend | control block | weight | vsize|
|--- | --- | --- | ---|
|P2MR, 2-leaf tree | 33 B | 513 | 129|
|P2MR, 4-leaf tree | 65 B | 545 | 137|
|P2TR script path, 2-leaf tree | 65 B | 545 | 137|

The P2MR witness comes out 32 bytes lighter than the equivalent P2TR script path spend at every depth (except m = 7, where the control blocks fall on opposite sides of a compact size boundary and it is 34), so P2MR effectively gets one extra tree level for the price of a P2TR script path. These are script paths on both sides: a P2TR key path spend at 64 witness bytes stays far cheaper, consistent with the 64 vs 128 comparison in the table.

One omission that may be worth a line in the comparison, since adoption complexity comes up repeatedly: implementation cost. The consensus delta for P2MR as specified is ~96 lines on top of Core's existing taproot machinery, because witness v2 reuses tapscript execution, the BIP-342 sighash and the Merkle walk unchanged; only the commitment check differs. Of the types listed, P2MR (and P2QR, which shares its structure) is the only one that is nearly free to implement given taproot; P2TRH and PKR need a BIP-340 variant, and the new witness styles need serialization and P2P changes.

Happy to measure other configurations on regtest if concrete numbers would be useful here.

-------------------------

AdamISZ | 2026-07-30 13:11:35 UTC | #4

[quote="sipa, post:2, topic:2749"]
A common theme I see being brought up in predicting Q-day is that we shouldn’t expect a nice progressing of milestones being broken along the way, [quipped](https://scottaaronson.blog/?p=9665#comment-2029013) by Scott Aaronson as:

> asking “so when are you going to factor 35 with Shor’s algorithm?” becomes sort of like asking the Manhattan Project physicists in 1943, “so when are you going to produce at least a *small* nuclear explosion?”

I accept that view, and the conclusion that one shouldn’t wait to deploy PQC until there are measurable milestones. That is, we should be working now towards providing PQC output types in Bitcoin. But that is what we’re doing, I think, and this discussion is part of that.
[/quote]

Largely off topic, but, I don't accept that view.

It's completely the wrong analogy for me. Bombs are the activation of something, not the stabilisation of that thing. QCs require control, not release; they are not bombs. So if you're going to compare with nuclear you have to argue it's more like fission reactors (that were created within a span of years) than fusion reactors (which were promised every decade since the 80s but still don't exist (economically), nearly 100 years after we knew they were possible in theory...).

-------------------------

conduition | 2026-08-09 19:34:40 UTC | #5

Hey @sipa and thank you for aggregating all this important information. I think your OP summary and analysis is correct, modulo small discrepancies in byte sizes (e.g. for pushdata length prefixing). 

Seeing @fjahr's impressive CISA proposal has forced me to reevaluate my opinions on PQ output type candidates. CISA provides a natural vessel for P2TRv2 which is asymptotically (as the number of <s>outputs</s> inputs grows) so efficient as to only require 1 byte witnesses for full-agg EC spends. This is exactly the kind of incentive we want in a PQ output type: Better efficiency than even P2TR, so much better that even users who don't care about PQ-security will migrate to it. The problem of course is that, like P2TRv2, CISA's output type requires we post bare EC pubkeys on-chain in the SPK and so it has the same PQ-security profile as P2TRv2.

P2MR can also be deployed with CISA, but we cannot use public-key recovery (except for with one input, according to @starius), and we must instead publish the EC public key for each aggregated signature. This would lower P2MR's asymptotic per-input EC spend cost from 96 bytes (with PKR), but only to 64 bytes (with CISA), almost at par with P2TR today. 

This trick works for P2TRH as well, with asymptotic EC witness weight reduced to 32 bytes per input (just one pubkey per full-agg output).

Of course, in all cases, these EC efficiency gains evaporate on Q-Day.

[quote="sipa, post:2, topic:2749"]
I believe the best solution is a combination of P2TRv2 and P2MR, covering distinct use cases.
[/quote]

If CISA didn't exist, i think deploying both P2TRv2 and P2MR in tandem as you suggest would be reasonable. 

However, if CISA is deployed concurrently, then P2TRv2+CISA will be so overwhelmingly efficient compared to P2MR (with or without CISA), that I expect most users will gravitate towards P2TRv2, and the economic security of P2MR coins will still ultimately hinge on P2TRv2's key-spend path being safely disabled in time.

That's not necessarily a bad thing - more users on addresses with PQ keys is a win. But this makes the stakes higher: **With CISA, disabling ECC and switching to PQC is now even more expensive than it would've been without CISA.** More users will be affected by such a change. We can expect even more fierce debate over when and how to activate the EC disable fork, and harsher consequences for timing it wrong. 

Possibly the risk is worth it, in return for the migration incentive. I'm not sure, haven't made up my mind yet. But regardless, we'll still want P2MR (possibly deployed without any ECC?) for maximum efficiency after Q-day. So it's just a question of whether we want P2TRv2+CISA as an (extremely enticing) intermediate stage in that migration path.

----

The far more interesting research avenue IMO is to try to bring P2MR's PQ efficiency up to speed with that of CISA, to the point that P2MR outcompetes legacy EC output types.

To that end, I have recently started exploring the idea of [PQ-SNARK signature aggregation](https://delvingbitcoin.org/t/post-quantum-signatures-and-scaling-bitcoin-with-starks/1584) of hash-based signatures, which is [the design that the Ethereum Foundation is pursuing](https://pq.ethereum.org/#roadmap). Recent advancements such as [Flock](https://blog.succinct.xyz/introducing-flock/) ([paper](https://eprint.iacr.org/2026/1329)) have brought this within practical reach, without introducing slow arithmetic hash functions like Poseidon as a dependency. 

For the uninitiated, this would allow us to aggregate thousands of hash-based signatures across a whole block into one succinct (few hundred KB) proof which would suffice to convince any validator that they verified a signature for every message/pubkey pair in a given block. The actual signatures never need to be saved, even by archival nodes.

My biggest concern with this approach is the complexity of circuit design. We don't want a repeat of [the Zcash inflation bug](https://x.com/zodl_co/status/2062022829990658305). But if this risk can be mitigated through formal verification or other modern cryptographic tooling, then maybe SNARK aggregation could be the silver bullet to incentivize migration to PQ. 

With a mostly constant-size block-wide proof of sig-validity, individual signatures would need to be weighed not by size, but by proving cost, which can be reduced to a few hundred hash compressions (or less with stateful signatures). Flock can prove validation of hundreds of such signatures per second, especially when parallelized. 

It would require some very careful re-engineering of Bitcoin's traditional size-based fee accounting systems, but if done correctly we could massively increase the network's throughput while also incentivizing migration to natively PQ-secure wallets, with no EC cruft carried over. 

I'm not sure how viable this strategy will be yet, but i want to mention it for consideration. The game board is very large, and we have many more and better options than I used to believe.

-------------------------

sipa | 2026-08-17 22:28:41 UTC | #6

[quote="conduition, post:5, topic:2749"]
Seeing @fjahr’s impressive CISA proposal has forced me to reevaluate my opinions on PQ output type candidates. CISA provides a natural vessel for P2TRv2 which is asymptotically (as the number of ~~outputs~~ inputs grows) so efficient as to only require 1 byte witnesses for full-agg EC spends. This is exactly the kind of incentive we want in a PQ output type: Better efficiency than even P2TR, so much better that even users who don’t care about PQ-security will migrate to it. The problem of course is that, like P2TRv2, CISA’s output type requires we post bare EC pubkeys on-chain in the SPK and so it has the same PQ-security profile as P2TRv2.
[/quote]

Interesting change of stance!

I love signature aggregation, primarily because of its privacy-incentive mechanism (it was the original motivation for [MuSig(1)](https://eprint.iacr.org/2018/068), and the broken [scheme](https://bitcointalk.org/index.php?topic=1377298.0) that preceded it), but I'm not convinced that it matters that much in this context. 

There are two hurdles to overcome when getting users to adopt new output types:
1. Software/infrastructure needs to be available. This is the hard one: you need to convince developers of open source wallets, hardware wallets, proprietary wallet software, and centralized custodians to implement it. Especially the last one seems to take a long time even for small changes like [*sending*](https://whentaproot.org/) to new address formats, and even longer for changing receiving/managing. As I see it, the latter is mostly through:
   * Companies out of business / projects being abandoned, and their users migrating to others, especially newer ones built in more feature-rich software stacks.
   * Companies seeing a business advantage directly, e.g. because there is a high-fee environment and they pay transaction fees as a business cost. It's possible that for some, PQC itself is sufficient here (maybe if thou-shall-use-PQC regulations would appear in some legislatures), but not the long tail.
   * Users demanding it at scale.
2. Users must want to adopt it. Software/infrastructure *forcing* users to migrate is somewhat possible but rare and frowned upon, and more commonly it's presented as an option ("legacy wallet" / "segwit wallet") retaining compatibility.

In my view, (1) is unlikely to be influenced significantly by feerate gains (IIRC CISA has a max WU reduction of ~28%, and only for extreme many-inputs few-outputs transactions), unless we re-enter a high-feerate environment that persists for a long time (months at least, business/project decisions tend to move slowly), unlike today where feerates are pretty much their historic lowest ever (in BTC terms, at least). On the other hand, (2) may be influenced more by feerate, but I don't think that's really the bottleneck. Rather, I think the converse effect is more relevant: users may *not* want to adopt things that *increase* cost. This is why I argued against (pure) P2MR before.

On the other hand, (1) is likely influenced significantly by implementation complexity, and CISA does add to that. Of course, I expect the actual aggregation to be optional, allowing adoption of P2TRv2 without it, but then the benefits and incentives of feerate reduction through aggregation also disappear. I even have a mild concern about entities taking a stance of "we'll do a big rewrite one day and switch from P2TR to P2TRv2+PQC+CISA, but stick with P2TR for now", causing them (and the ecosystem with it) to miss out on PQC adoption until that time.

I'm happy to hear more thoughts here, but (and I hate to say that) my initial reaction is actually that adding CISA to the mix may be a net negative for the goal of getting the long tail to adopt PQC, due to more complexity in getting the output type spec'ed and softforked in, and (probably) little change in incentives for adoption.

[quote="conduition, post:5, topic:2749"]
However, if CISA is deployed concurrently, then P2TRv2+CISA will be so overwhelmingly efficient compared to P2MR (with or without CISA), that I expect most users will gravitate towards P2TRv2
[/quote]

Unless we enter a high-feerate environment again (which I think we need in the long term, but I'm not very hopeful), I don't think CISA will change much here. If P2TRv2 and P2MR are both available, I expect some of the more sophisticated (users+software stacks) to choose P2MR, but P2TRv2 can act as default catering to the long tail ("just stick a PQC script path in there, and bump the witness version").

[quote="conduition, post:5, topic:2749"]
the economic security of P2MR coins will still ultimately hinge on P2TRv2’s key-spend path being safely disabled in time.
[/quote]

I agree.

[quote="conduition, post:5, topic:2749"]
That’s not necessarily a bad thing - more users on addresses with PQ keys is a win. But this makes the stakes higher: **With CISA, disabling ECC and switching to PQC is now even more expensive than it would’ve been without CISA.** More users will be affected by such a change. We can expect even more fierce debate over when and how to activate the EC disable fork, and harsher consequences for timing it wrong.
[/quote]

It depends on what the PQC, or even ECC, usage in P2MR is like. Have you seen the [discussion](https://delvingbitcoin.org/t/segwit-commitment-to-post-quantum-witness-data/2702/3) on new witness styles? In a post-CRQC world, we likely need to move away further from witness-serialized-size as resource limiting metric, and give more relative weight to computation, because in particular hash-based schemes have a much larger size per CPU than ECC, so size stops being a good proxy.

We may want to use a scheme like the one discussed in that thread in P2MR, even for the ECC part. This would complicate matters for deployment and adoption (needs P2P changes to relay additional witnesses), but if/when it is clear CRQC are coming, we'll want that complexity adopted as much as possible *before* Q-day anyway. I wouldn't do this for the intermediary-step P2TRv2 output type, but if the differentiation becomes that P2MR is more for the longer term, it does make sense to have it there from the beginning even if that delays P2MR somewhat.

With that, it becomes possible to assign arbitrary cost functions (as long as they're 32 WU per transaction or per input, depending on design) to new output types / spending mechanisms. For example, P2MR with a key-like script at depth 1 could be given the same cost as P2TR today. Or, it may even be reasonable to assign it a cost that's similar to CISA, without actually needing aggregation of the signatures. This can be justified too, due to batch validation at the transaction level actually having similar performance for validation as half-aggregation (full aggregation is still better).

---

> The actual signatures never need to be saved, even by archival nodes.

They still need to be relayed, however, to reach miners who can then aggregate them into blocks. I am [very skeptical](https://groups.google.com/g/bitcoindev/c/wKizvPUfO7w/m/CvmuBnDRCwAJ) about the idea of having aggregation be done incrementally by third-party relay nodes, as the bundling of transactions removes the ability to reason about them individually. I worry this will quickly incentivize direct submission to miners instead, entrenching existing mining pools.

It's a really cool development, but I do worry about it effectively hiding the real cost of bandwidth within the consensus layer that still exists. One possible future outcome, if we lose sight of that cost, is that the real consensus network is just mining pools + a few fast relays between them, and the rest of the network with weaker network connectivity lagging behind after just receiving the aggregate proofs. That's sufficient for auditing after the fact, but removes them real participation in the form of feerate estimation / mempool / replacement reasoning, ...

Now, all of this at the level of individual transactions is fine. If it were the case that an aggregate proof can be constructed that has a size comparable to say a dozen individual signatures, it would allow for effectively PQ CISA, where network users are (possibly very strongly) incentivized to self-aggregate prior to submission to the network already. I would be much more comfortable with such an evolution, but I suspect the numbers won't really work out for that.

[quote="conduition, post:5, topic:2749"]
But if this risk can be mitigated through formal verification or other modern cryptographic tooling, then maybe SNARK aggregation could be the silver bullet to incentivize migration to PQ.
[/quote]

I would caution about thinking of anything as a silver bullet; most if not all things come with significant trade-offs. I may also just have seen a few too many such claims :)

[quote="conduition, post:5, topic:2749"]
With a mostly constant-size block-wide proof of sig-validity, individual signatures would need to be weighed not by size, but by proving cost, which can be reduced to a few hundred hash compressions (or less with stateful signatures). Flock can prove validation of hundreds of such signatures per second, especially when parallelized.

It would require some very careful re-engineering of Bitcoin’s traditional size-based fee accounting systems, but if done correctly we could massively increase the network’s throughput while also incentivizing migration to natively PQ-secure wallets, with no EC cruft carried over.
[/quote]

I think this is the case regardless of block-wide aggregation or not: a PQC world will need resource metric limits that take weigh CPU more and bandwidth less (but still some). The constants/metrics involved will of course depend greatly on the technology used (what type of PQC, aggregation or not, ...), but we have options even without aggregation.

[quote="conduition, post:5, topic:2749"]
I’m not sure how viable this strategy will be yet, but i want to mention it for consideration. The game board is very large, and we have many more and better options than I used to believe.
[/quote]

Indeed!

-------------------------

conduition | 2026-08-19 17:25:20 UTC | #7

[quote="sipa, post:6, topic:2749"]
On the other hand, (2) may be influenced more by feerate, but I don’t think that’s really the bottleneck. Rather, I think the converse effect is more relevant: users may *not* want to adopt things that *increase* cost. This is why I argued against (pure) P2MR before.
[/quote]

Interesting, so your take is essentially that the fee efficiency of an output type only matters beyond the point where it becomes _less_ efficient than what currently exists? 

[quote="sipa, post:6, topic:2749"]
I’m happy to hear more thoughts here, but (and I hate to say that) my initial reaction is actually that adding CISA to the mix may be a net negative for the goal of getting the long tail to adopt PQC, due to more complexity in getting the output type spec’ed and softforked in, and (probably) little change in incentives for adoption.
[/quote]


That's fair, but CISA isn't so complex to implement locally, e.g. for single-signer wallets. I think @AdamISZ has even pointed out there are ways to simplify the execution of the aggregation protocol for the common special case where all cosigners are the same entity. And even if devs don't want to invest the time up-front in doing even the most rudimentary (half) aggregation, they could still very easily deploy the CISA output type using non-aggregated BIP340 signatures for spending. Adding half or full aggregation later is as simple as a software update without any user-action needed (e.g. v3.2.1 changelog: "We made your transactions 26% cheaper!"). So even if devs don't use CISA's advantages right away, the CISA output type is still a desirable target for devs and users, more so with PQC in the mix.

[quote="sipa, post:6, topic:2749"]
It depends on what the PQC, or even ECC, usage in P2MR is like. Have you seen the [discussion](https://delvingbitcoin.org/t/segwit-commitment-to-post-quantum-witness-data/2702/3) on new witness styles? In a post-CRQC world, we likely need to move away further from witness-serialized-size as resource limiting metric, and give more relative weight to computation, because in particular hash-based schemes have a much larger size per CPU than ECC, so size stops being a good proxy.
[/quote]

I've seen the thread but I'm still forming an opinion. Currently i gravitate away from the idea, even for P2MR. On one hand, verification cost is critical for performance and hash-based sigs do offer the advantage of blazing fast hardware-accelerated verification and lost cost-per-byte compared to Schnorr... but witness sizes do still matter.

Verification costs are a one-time cost per-node, but storage costs for archival nodes are eternal. A block size increase of the magnitude needed to make even the smallest (XMSS) hash-based sigs fee-competitive with ECC would be an 8 fold increase (4mb -> 32mb per block) _at least,_ larger (more like 64x) if we consider stateless signatures. *Someone* has to store all that witness data.

This amplifies the absolute cost for archival node storage massively. We'd move from a world where bitcoin's chain grows by a few hundred gigabytes per year, to a world where chain growth is measured in *terabytes* per year, quickly pricing out amateur archival node runners like myself.

Think of it this way: If verification of signatures suddenly became 8x slower, most node runners and users - except maybe those who run raspi nodes - wouldn't notice that much. IBD would get slower, but that's a one-time cost. We could even mitigate by exploiting [multithreaded verification](https://conduition.io/code/fast-slh-dsa-verification/#Results) which I believe core currently doesn't do.

OTOH if signatures and blocks suddenly became 8x larger, that'd be a big problem for the network even if the fee market also became 8x cheaper. IBD and block propagation would also slow down, esp for users with low network bandwidth, and many node runners would need to start pruning witnesses once they run out of HDD space.

Therefore, my stance is currently that to increase the block size, we must also allow retroactive aggregation of signatures (or blocks) via SNARKs to curtail chain growth, and while I think that road is worth researching, it is not in the cards in the near future IMO.

With SHRINCS we have not coupled our proposal to a blocksize increase - at least, not initially. If that's what the community wants, SHRINCS can be reparameterized accordingly to reduce cost-per-byte, but for our initial draft (coming soon!) we're not assuming such a controversial change will be necessary. Adding a new sig algo, especially a semi-stateful one, is controversial enough as it is! :sweat_smile: 

[quote="sipa, post:6, topic:2749"]
It’s a really cool development, but I do worry about it effectively hiding the real cost of bandwidth within the consensus layer that still exists. One possible future outcome, if we lose sight of that cost, is that the real consensus network is just mining pools + a few fast relays between them, and the rest of the network with weaker network connectivity lagging behind after just receiving the aggregate proofs. That’s sufficient for auditing after the fact, but removes them real participation in the form of feerate estimation / mempool / replacement reasoning, …

Now, all of this at the level of individual transactions is fine. If it were the case that an aggregate proof can be constructed that has a size comparable to say a dozen individual signatures, it would allow for effectively PQ CISA, where network users are (possibly very strongly) incentivized to self-aggregate prior to submission to the network already. I would be much more comfortable with such an evolution, but I suspect the numbers won’t really work out for that.
[/quote]

I agree the bandwidth cost must be accounted for somehow even in the best case scenario where signatures can be aggregated block-wide with zero cost by miners. I'm not sure how that'd look, still trying to determine if the current SNARK technology would even work for our use-case. Maybe there would be a fixed "min fee per byte" policy requirement for nodes to relay transactions, even though the size of the signature doesn't really count towards blockspace in that scenario, so that minimum might be very small depending on the size of signatures.

Re: TX-level aggregation, i agree. I am hopeful a more "fancy" PQ signature algo will support CISA-style aggregation someday. Currently the best I know of is [Falcon + LaBRADOR](https://eprint.iacr.org/2024/311), based on lattices, with aggregated sizes of about 80-100 kilobytes. But in the near-term it seems like SNARKs will remain far too large to be practical within bitcoin transactions.

-------------------------

sipa | 2026-08-20 18:18:02 UTC | #8

[quote="conduition, post:7, topic:2749"]
Interesting, so your take is essentially that the fee efficiency of an output type only matters beyond the point where it becomes *less* efficient than what currently exists?
[/quote]

In the long term, I believe/hope that fee effects matter. There will likely be times of mempool congestion with feerate spikes, and future businesses and projects will make decisions that are conscious of fee impact.

But for P2TRv2, which IMO ought to prioritize adoption by the long tail, and ideally soon to give a long window for that adoption. For that long tail, I expect the bottleneck to be software/wallet/custodian support by existing providers, and with high probability in the relatively short term, I don't think fee arguments will affect them much.

---

[quote="conduition, post:7, topic:2749"]
[quote="sipa, post:6, topic:2749"]
I’m happy to hear more thoughts here, but (and I hate to say that) my initial reaction is actually that adding CISA to the mix may be a net negative for the goal of getting the long tail to adopt PQC, due to more complexity in getting the output type spec’ed and softforked in, and (probably) little change in incentives for adoption.
[/quote]
That’s fair, but CISA isn’t so complex to implement locally, e.g. for single-signer wallets. I think @AdamISZ has even pointed out there are ways to simplify the execution of the aggregation protocol for the common special case where all cosigners are the same entity. And even if devs don’t want to invest the time up-front in doing even the most rudimentary (half) aggregation, they could still very easily deploy the CISA output type using non-aggregated BIP340 signatures for spending.
[/quote]

Your point here is about easy of implementation by developers. I agree in principle, except for a minor concern about "we'll look into this later" if the change seems complex, which I commented on earlier:

[quote="sipa, post:6, topic:2749"]
On the other hand, (1) is likely influenced significantly by implementation complexity, and CISA does add to that. Of course, I expect the actual aggregation to be optional, allowing adoption of P2TRv2 without it, but then the benefits and incentives of feerate reduction through aggregation also disappear. I even have a mild concern about entities taking a stance of “we’ll do a big rewrite one day and switch from P2TR to P2TRv2+PQC+CISA, but stick with P2TR for now”, causing them (and the ecosystem with it) to miss out on PQC adoption until that time.
[/quote]

The part you're responding to above is about *timing consensus changes*, not wallet implementation however. In short, I think adding CISA to the P2TRv2 bundle will increase the time it takes for P2TRv2 to become available, and that will likely reduce adoption before Q-day by the long tail more than fee incentives will increase it. I'm sympathetic to the fact that CISA inherently needs a new output type, which makes it a natural fit for combining, but I still think it distracts from P2TRv2's goal. If it's not bundled with P2TRv2, it will need yet another output type, be bundled with P2MR, or not done at all.

---

[quote="conduition, post:7, topic:2749"]
I’ve seen the thread but I’m still forming an opinion. Currently i gravitate away from the idea, even for P2MR. On one hand, verification cost is critical for performance and hash-based sigs do offer the advantage of blazing fast hardware-accelerated verification and lost cost-per-byte compared to Schnorr… but witness sizes do still matter.
[/quote]

Post-Q-day, if hash-based PQC is adopted, I think the need for a different witness costing rule (and thus larger (pre-aggregated) serialized block sizes) is almost an inevitability, regardless of whether block-wide aggregation is involved. The actual formula will of course be greatly influenced by the details, ideally accounting for all facets of resource impact (bandwidth, storage, validation, relay). Historically, serialized size and CPU validation costs were roughly proportional, justifying a largely size-based formula. But with cryptography that has a different CPU/size ratio, it seems inappropriate to only account for size. That doesn't need to mean that PQC sigs need to be competitive with ECC ones, but some capacity (in bytes) increase seems warranted if it doesn't come with a proportional CPU increase:

[quote="ajtowns, post:6, topic:2702"]
It might be that the decision matrix is for the next decade should be something like:

* ideal block size if Q-day doesn’t happen is 3.23MB – that maximises decentralisation
* ideal block size if Q-day does happen is 12.76MB – that trades off some losses in decentralisation, versus avoiding a significant decrease in transaction capacity

If that’s the case, then it might make sense to provide \~10MB of capacity in a “pqdata” area, but require as consensus that the pqdata area is only used for post-quantum signatures. That way if Q-day doesn’t happen, people don’t use the pqdata area and blocks stay closers to 3.23MB target (because a post-quantum signature uses a higher percentage of 10MB than an ECC signature does of 4MB), but if Q-day does happen, the additional capacity is already available.
[/quote]

IMO, we *will* need a new witness extension if Q-day happens, and it seems reasonable to aim to have the technology ready for that before Q-day. A way of doing that in a structured way that improves some of segwit's pain points is described in the [witness styles](https://delvingbitcoin.org/t/segwit-commitment-to-post-quantum-witness-data/2702/3) thread (but that's just one option), and it seems reasonable (but not necessary) to combine that with the later-stage P2MR construction, as it can give a fee structure even for ECC that matches the incentive structure of P2TR, or even exceeding it by matching (half-agg) CISA.

[quote="conduition, post:7, topic:2749"]
Verification costs are a one-time cost per-node, but storage costs for archival nodes are eternal. A block size increase of the magnitude needed to make even the smallest (XMSS) hash-based sigs fee-competitive with ECC would be an 8 fold increase (4mb → 32mb per block) *at least,* larger (more like 64x) if we consider stateless signatures. *Someone* has to store all that witness data.

This amplifies the absolute cost for archival node storage massively. We’d move from a world where bitcoin’s chain grows by a few hundred gigabytes per year, to a world where chain growth is measured in *terabytes* per year, quickly pricing out amateur archival node runners like myself.
[/quote]

Sure, *someone* has to store the full block data, but not *everyone*. Nodes and their operators themselves don't need full data (pruning doesn't reduce security or functionality), and if pressure on non-pruned nodes by IBD'ing new nodes grows too big, block storage could be sharded. Using [FEC](https://en.wikipedia.org/wiki/Error_correction_code) techniques it is possible to for example let every node store 20% of every block, in such a way that any combination of 5 nodes together can let you reconstruct everything.

Of all the potential ways additional block data impacts network properties, I consider archive node storage size the least concerning. It's simply never even been close to a problem, and disks have been growing faster than the chain has for a long time already, and furthermore technological solutions exist that can push it further away even. 

[quote="conduition, post:7, topic:2749"]
We could even mitigate by exploiting [multithreaded verification](https://conduition.io/code/fast-slh-dsa-verification/#Results) which I believe core currently doesn’t do.
[/quote]

Yes, [it does](https://github.com/bitcoin/bitcoin/pull/2060), since 2013 (inside blocks, not for individually relayed transactions).

[quote="conduition, post:7, topic:2749"]
IBD and block propagation would also slow down, esp for users with low network bandwidth, and many node runners would need to start pruning witnesses once they run out of HDD space.
[/quote]

IBD is for most users not bandwidth constrained (but we're getting closer in the upcoming 32.0 release thanks to a number of performance improvements), and I don't think pruning is an issue.

Bandwidth and CPU cost for validation at the tip however is much more concerning to me, as it's what allows the network to stay in sync, both between miners, and between nodes. But I also don't think we need to stick to limits set 9 years ago with the adoption of segwit.

[quote="conduition, post:7, topic:2749"]
Therefore, my stance is currently that to increase the block size, we must also allow retroactive aggregation of signatures (or blocks) via SNARKs to curtail chain growth, and while I think that road is worth researching, it is not in the cards in the near future IMO.
[/quote]

Aggregation, even at the block level, won't remove the need for bandwidth for transaction relay prior to block building. It removes one facet of the impact of increased sizes (the ability for weak nodes to keep up with auditing the chain). The ability for nodes to participate in providing the market for block space (i.e., the mempool), which is also an important facet of decentralization (allows for permissionless entry into the mining market, without centralized block-building services), isn't really affected by aggregation. Improving one may justify an increase in the resource limit on pre-aggregated block data, but I don't think it's reasonable to disregard that limit entirely and only look at aggregated size.

My stance is that resource limits in blocks should, for the time being, be set in terms of the CPU usage and pre-aggregated bandwidth imposed on validation nodes. Some increases in bandwidth are warranted, both because network and processing capacities have increased the past decade, and because with hash-based signatures, the CPU cost of validation doesn't have the same per-byte cost anymore. Aggregation is something that can be explored independently, and when it's ready, maybe that's a justification for future resource costing.

[quote="conduition, post:7, topic:2749"]
With SHRINCS we have not coupled our proposal to a blocksize increase - at least, not initially.
[/quote]

I agree, it shouldn't. I think in general the "near-term P2TRv2" idea shouldn't include any such thing in general.

[quote="conduition, post:7, topic:2749"]
If that’s what the community wants, SHRINCS can be reparameterized accordingly to reduce cost-per-byte
[/quote]

I don't really see what that has to do with the signature scheme. To give a different weight to block data (below 1 WU/byte) you need a new witness extension, which is a combination of P2P-level and consensus-level changes, reaching beyond script or signature logic.

[quote="conduition, post:7, topic:2749"]
Adding a new sig algo, especially a semi-stateful one, is controversial enough as it is! :sweat_smile:
[/quote]

Yes...

[quote="conduition, post:7, topic:2749"]
Maybe there would be a fixed “min fee per byte” policy requirement for nodes to relay transactions, even though the size of the signature doesn’t really count towards blockspace in that scenario, so that minimum might be very small depending on the size of signatures.
[/quote]

Policy won't suffice here. The reason for having resource limits is to prevent miners from creating blocks that have a too large impact, on the network and on each other.

-------------------------

conduition | 2026-08-22 05:53:21 UTC | #9

[quote="sipa, post:8, topic:2749"]
In short, I think adding CISA to the P2TRv2 bundle will increase the time it takes for P2TRv2 to become available, and that will likely reduce adoption before Q-day by the long tail more than fee incentives will increase it.
[/quote]

I see what you mean... If we bundle CISA+P2TRv2 then P2TRv2 can't deploy until CISA consensus validation rules are ready. Perhaps you're right. I don't know enough about CISA's development progress to gauge how big a lift it would be to bundle. @fjahr would be a better source.

However I do think you underestimate the mass appeal of an output type with PQC support which is *also the cheapest output type available.* Heck, people seem to like P2MR quite a bit even though until very recently it was twice as expensive as P2TR.

[quote="sipa, post:8, topic:2749"]
Post-Q-day, if hash-based PQC is adopted, I think the need for a different witness costing rule (and thus larger (pre-aggregated) serialized block sizes) is almost an inevitability, regardless of whether block-wide aggregation is involved.
[/quote]

[quote="sipa, post:8, topic:2749"]
IMO, we *will* need a new witness extension if Q-day happens, and it seems reasonable to aim to have the technology ready for that before Q-day.
[/quote]

If hash-based sigs become the default, then I agree we'll need to do *something* drastic, and maybe that'll be SNARK aggregation, or maybe it'll be an extension block. Recently i've also started thinking maybe we could do both: SNARK aggregation happening _after_ blocks are mined, to assuage the long-term storage impact and make IBD faster.

My hope is that it won't come to that, and someone will discover a highly efficient PQ signature scheme based on isogenies or lattices or something in 5-10 years' time, and this can be backstopped by hash-based signatures for safety. But i do appreciate that we should prepare first for the worst-case, and work with what we have without assuming something better will magically appear.

[quote="sipa, post:8, topic:2749"]
if pressure on non-pruned nodes by IBD’ing new nodes grows too big, block storage could be sharded. Using [FEC](https://en.wikipedia.org/wiki/Error_correction_code) techniques it is possible to for example let every node store 20% of every block, in such a way that any combination of 5 nodes together can let you reconstruct everything.
[/quote]

Neat idea. how would one do this in a robust way without some central directory?

[quote="sipa, post:8, topic:2749"]
Yes, it does, since 2013 (inside blocks, not for individually relayed transactions).
[/quote]

aha, i stand corrected!

[quote="sipa, post:8, topic:2749"]
Bandwidth and CPU cost for validation at the tip however is much more concerning to me, as it’s what allows the network to stay in sync, both between miners, and between nodes.
[/quote]

I'm somewhat undereducated here. Could you tell me, what are the key metrics you care most about in this vein? Block propagation speed? Transaction relay speed?

Do you know of any research on the effects of larger signatures on these metrics? 

[quote="sipa, post:8, topic:2749"]
The ability for nodes to participate in providing the market for block space (i.e., the mempool), which is also an important facet of decentralization (allows for permissionless entry into the mining market, without centralized block-building services), isn’t really affected by aggregation. Improving one may justify an increase in the resource limit on pre-aggregated block data, but I don’t think it’s reasonable to disregard that limit entirely and only look at aggregated size.
[/quote]

Agreed. Block-wide aggregation wouldn't affect the efficiency of mempool transaction relay, so any costing adjustments that consider aggregation also have to keep TX relay in mind too. We can't just fork in super huge signatures even if they have near zero verification cost. But we can try to strike a balance between performance and size. Thankfully hash-based sigs are *extremely* configurable. 

[quote="sipa, post:8, topic:2749"]
[quote="conduition, post:7, topic:2749"]
If that’s what the community wants, SHRINCS can be reparameterized accordingly to reduce cost-per-byte

[/quote]

I don’t really see what that has to do with the signature scheme. To give a different weight to block data (below 1 WU/byte) you need a new witness extension, which is a combination of P2P-level and consensus-level changes, reaching beyond script or signature logic.
[/quote]

I'm saying that if compute cost is a more important metric, and a witness extension with a new steeper discount is acceptable, then SHRINCS can be parameterized to target a low computational cost per byte to match the discount offered in the the witness extension.

For example, currently SHRINCS parameters are designed such that verification cost per byte is about $\frac{1}{16}$ of BIP340 schnorr ($\frac{1}{4} \times$ schnorr in the rare case where SHA256 hardware acceleration is not available). Therefore we could justify putting 16x more signature bytes into a block and still incur roughly same CPU cost during signature validation.

However, we could go steeper, to as low as $\frac{1}{64}$ th of the cost per byte of Schnorr, without gaining too much in size. For example, SLH-DSA with parameter set `h=40 d=4 a=13 k=12 w=4` would give us 7696 byte sigs (about the same size as standard SLH-DSA-SHA2-128s) but which only cost about 1000 SHA256 compressions to verify. If you use hardware acceleration, that's about 64x cheaper per byte to verify than Schnorr, so a 64x block size increase would be feasible (modulo bandwidth and storage considerations). Stateful signatures can be made even cheaper.

We've been basing our decisions mostly around Schnorr as a yardstick for verifier performance, but if one is comfortable throwing the Schnorr yardstick out the window, we could do even wackier things, like budget for a specific number of SHA256 compressions per block and parameterize for that instead.

-------------------------

ajtowns | 2026-08-23 04:11:30 UTC | #10

[quote="conduition, post:9, topic:2749"]
[quote="sipa, post:8, topic:2749"]
if pressure on non-pruned nodes by IBD’ing new nodes grows too big, block storage could be sharded. Using [FEC](https://en.wikipedia.org/wiki/Error_correction_code) techniques it is possible to for example let every node store 20% of every block, in such a way that any combination of 5 nodes together can let you reconstruct everything.
[/quote]

Neat idea. how would one do this in a robust way without some central directory?
[/quote]

See this thread:

https://delvingbitcoin.org/t/fountain-codes-a-way-to-reduce-blockchain-storage-costs/2624

The 246/10 approach [described there](https://delvingbitcoin.org/t/fountain-codes-a-way-to-reduce-blockchain-storage-costs/2624/10) has you divide nodes into 246 groups, each storing 10% of total blockchain data, and you need to connect to (at least) 10 peers from distinct groups, not absolutely any combination of 10 peers.

-------------------------

fjahr | 2026-08-23 22:55:02 UTC | #11

[quote="conduition, post:9, topic:2749"]
I don't know enough about CISA's development progress to gauge how big a lift it would be to bundle. @fjahr would be a better source.

[/quote]

Happy to chime in, but maybe I am also the worst source since I am biased pro CISA :wink:

The two aggregation scheme BIPs (458, 459) as well as the CISA BIP 460 have had a few eyes on them. More would be better, of course, but as far as I am concerned they are complete with reference implementations and pretty extensive test vectors. There are pull requests to secp256k1 for BIP458 and BIP459. Review of the secp256k1 implementations is probably the biggest lift looking at how long Silent Payments took. I consider this the primary blocker in terms of implementation. The Bitcoin Core code is IMO comparatively simple and there should be enough review power if consensus is formed around the change.

[quote="conduition, post:7, topic:2749"]
And even if devs don't want to invest the time up-front in doing even the most rudimentary (half) aggregation, they could still very easily deploy the CISA output type using non-aggregated BIP340 signatures for spending.

[/quote]

I have been thinking about PQ P2TRv2 + CISA since @conduition started raising this as an idea on the ML. This discussion now even prompted me to make a revision of the BIP. This new version of BIP 460 that makes opted-out inputs plain BIP 341 key path spends, details in this BIP pull comments: https://github.com/bitcoin/bips/pull/2212#issuecomment-5387112895 (will update the PR after some initial feedback). What this should do is take wallet adoption out of the equation since there is no need for them to adopt any new signing logic. From their perspective P2TRv2 should initially be equivalent with or without CISA since a CISA-enabled witness v2 is a strict superset of P2TRv2's ECC key path. Wallet support for aggregation can be added at any time without pressure.

[quote="sipa, post:8, topic:2749"]
In short, I think adding CISA to the P2TRv2 bundle will increase the time it
takes for P2TRv2 to become available, and that will likely reduce adoption
before Q-day by the long tail more than fee incentives will increase it.

[/quote]

I don't think it has to. I think this is not an unreasonable take given how long Silent Payments has taken to make it into secp256k1 but I am much more optimistic.

I think there are primarily three dimensions that could introduce delays in user adoption: forming community consensus, technical implementation and review, and wallet adoption.

As mentioned above with the latest change using plain BIP341 key path spends as the opt-out in CISA, I think the wallet part can be taken out of the equation. The existence of CISA should not prevent any wallet from adopting P2TRv2 unless I am overlooking something here. I agree that the low fee market may mean that the savings are not compelling enough for everyone but at the very least Payjoin and Coinjoin users and by extension anyone that cares about their on-chain privacy are a developer and user group in the long tail that would be very excited and quick to adopt anyway based on the conversations I have had.

In terms of technical implementation and review I think CISA is currently far ahead of whatever the PQ part of P2TRv2 would look like. Sure, using hash-based signatures mostly takes care of security assumptions but the proposed schemes are all developed very recently and it feels like the whole field is still evolving. The first serious attempt at a library for such a scheme was published less than 2 weeks ago: https://delvingbitcoin.org/t/libshrincs-a-c-implementation-with-a-machine-checked-security-proof/2795 . This also goes for the design details of the necessary companion pieces:  tripwire, miner lockdown etc. And while certainly some of the most capable people in this space are focusing on this, compared to CISA I think there are still a lot more unknowns and discussions to be had (take this with a huge grain of salt obviously since I know a lot about one but not the other). The most interesting question here IMO is if the review work needed to get CISA across the line draws resources away from the PQ part which then delays that side. I think this is the case to a certain degree since we want the most experienced researchers and developers to review both ideally. But in the range of realistic timelines I don't think this should make a meaningful difference. On secp256k1 for example, where resources have been very scarce for a while, a group of new people are contributing and reviewing and afaik none of them are working on hash-based PQ stuff in parallel (I did not try to verify this). Part of the work on these hash-based and PQ in general seems to be new contributors that have joined the space recently and have experience in this particular area. The low-ish overlap between these two parts appears to be a strength here. But this is still new territory since we never had a soft fork that implemented two consensus changes that are so different. And I certainly didn't think I would argue there is enough review power for any big project in Bitcoin but in this case I am optimistic that if we have community consensus we can get both done without delay.

Last, community consensus. It's impossible to predict what will happen but I can see this going both ways: Either adding CISA gets more people on board quicker, particularly CRQC skeptics, or CRQC believers will argue against it as a waste of time since it wastes resources on ECC stuff. I think that offering benefits for the case that CRQCs are delayed or never happen should help to form community consensus much faster but I have been speaking with people interested in CISA much more frequently than people working on PQ stuff. And thinking a bit more in scenarios: It is highly likely that (in public perception at least) CRQC development with either slow down or speed up in the coming 1-2 years compared to current expectations. If there is a speed-up happening it is relatively easy to drop the CISA part from the soft fork that is in development. But if CISA is not part of the proposal but CRQC development slows down, there may be no appetite for it at all in the community and development/deployment/adoption could stall (wherever we are at that point). CISA can be an insurance to keep driving adoption in this scenario when CRQCs may be closer than they appear. The fact that CISA "distracts from P2TRv2’s goal" may not be a negative for reaching the goal regardless.

@sipa Curious where you see the bottlenecks that would lead to a delay of P2TRv2 if CISA is bundled with it.

-------------------------

sipa | 2026-08-24 17:56:36 UTC | #12

@conduition 

[quote="conduition, post:9, topic:2749"]
However I do think you underestimate the mass appeal of an output type with PQC support which is *also the cheapest output type available.*
[/quote]

I wish you were right, that was the whole idea behind Taproot! But we're five years in, have seen multiple periods of mempool congestion in that time (some taking months), and not even all providers support *sending* to it, let alone use it as default for new addresses. Adoption is mostly within systems built around newer features or technology stacks, and stupid hype stuff. Not the large-scale migration we'd want to see for PQC security, neither in terms of BTC nor in terms of users.

Realistically, I don't think we should expect CISA to have a bigger impact than that, I think. That's not to say it won't influence behavior at all, but as I said, I think it's more a long term thing that will affect future software projects/companies when people inevitably migrate anyway, not existing wallets.

To back this up with actual numbers, here are graphs with logscale vsize savings for P2WPH inputs -> P2TR key path spends, and then from P2TR key path spends to CISA. Full-agg CISA can improve over P2TR more than P2TR did over P2WPH, but only *for sufficiently complex transactions*. That's the point of course: incentivizing those, but adopting workflows that allow such transactions is an even bigger task than adding PQC as it will typically involve adding interactivity (for CoinJoin/PayJoin like constructions):

![consolidation|631x500, 50%](upload://nG42fFoq5HxffLg6HyiF6z0mnc8.png)
![coinjoin|631x500, 50%](upload://wEg5FYsEZJjqNXIAi9VQj4vTake.png)

[quote="conduition, post:9, topic:2749"]
Heck, people seem to like P2MR quite a bit even though until very recently it was twice as expensive as P2TR.
[/quote]

That sounds more like an argument that people like P2MR for other reasons than its economics. I don't see how you'd conclude from this that feerates are relevant to them?


[quote="conduition, post:9, topic:2749"]
If hash-based sigs become the default, then I agree we’ll need to do *something* drastic, and maybe that’ll be SNARK aggregation, or maybe it’ll be an extension block.
[/quote]

Just to make sure we're talking about the same thing. An extension block, as discussed years ago as a scalability proposal, is something very different and much more invasive than what we're talking about here. It's a completely new block area, with its own transactions and separate UTXO set, and mechanisms to move coins in both directions between the two areas. It's completely incompatible with existing wallet designs; you need transfers between the two blocks to pay to an old address. It can be done as a soft-fork, but it's probably the most invasive thing you can imagine that still qualifies.

I am just talking about a new witness in transaction serialization, like Segwit did, and the design discussed [here](https://delvingbitcoin.org/t/segwit-commitment-to-post-quantum-witness-data/2702) is somewhat less invasive than that even (no need for new wtxids or P2P changes beyond the transaction serialization). I don't want to minimize the impact either, it's still a big change, much bigger than just adopting a new output type or introducing a new signature opcode, but it is something the ecosystem has done before.

And I think we'll want this even if the long-term migration plan ends up using something else than hash-based. Because it's very unlikely it'll have the same size/verification characteristics as ECC, even if it's not as extreme as hash-based. And if we're going to need it anyway, I'd rather have the infrastructure in place beforehand.

[quote="conduition, post:9, topic:2749"]
Neat idea. how would one do this in a robust way without some central directory?
[/quote]

See the thread AJ linked to for a concrete idea, but I'd like to give an intuitive description.

Split your block up into 10-byte chunks. Then extend each of those chunks (implicitly, we won't actually compute/store these) to 256 bytes, by adding 246 error-correction bytes, in such a way that you can recover the whole chunk if you have any 10 bytes of it (and know which positions those bytes are from).

Every node now picks one (or a few) random numbers in range [0,255], and just stores those position bytes of every chunk. So for every number they pick, they store 1/10th of each block. For reconstruction, it suffices to pick peers which together have 10 distinct numbers. So it is indeed not quite the case you can have *any* 10 peers (or 5 or whatever, depending on the constants chosen), they need to be peers that chose distinct numbers. It's possible to switch to more complex codes which offer a larger range of numbers (making the probability of collisions in them lower), in exchange for more reconstruction complexity.

[quote="conduition, post:9, topic:2749"]
Could you tell me, what are the key metrics you care most about in this vein? Block propagation speed? Transaction relay speed?
[/quote]

The big one is block propagation speed: practically, minimizing the time between a miner finding a block, getting it across the network, up to the point where *other miners* can start hashing on top of a successor block. So this includes:
* time to relay transactions (if those weren't already relayed before)
* time to relay the block (which can use [compact blocks](https://github.com/bitcoin/bips/blob/7fe0b034ec967b52a5a28276419117326df93263/bip-0152.mediawiki) or [FIBRE](https://bitcoinfibre.org/))
* time to validate it along each hop (compact blocks typically allow relay before full validation, but it still needs reconstruction/PoW checking)
* time to validate it by the miner (which cannot be skipped; only for transactions not yet validated beforehand)
* time to build a new block template on top from mempool (in miner's nodes)
* time for that block template to make it to hashers (internal to miner setup, protocol changes have little impact here).

It's really only the first one that is directly impacted by block/transaction size, and it is hard to measure its real-life worst-case impact, because in practice most blocks are primarily filled with transactions that were relayed and validated ahead of time. That said, KIT has a [page](https://www.dsn.kastel.kit.edu/bitcoin/) with block and transaction relay statistics going back many years, which shows the impact of adoption of certain technologies and transaction composition changes.

[quote="conduition, post:9, topic:2749"]
I’m saying that if compute cost is a more important metric, and a witness extension with a new steeper discount is acceptable, then SHRINCS can be parameterized to target a low computational cost per byte to match the discount offered in the the witness extension.
[/quote]

Ah, of course!

I think aiming for roughly the same signature verificiation as BIP-340 seems like a reasonable rule of thumb. It does sound like a potential for bikeshedding, though.

---

@fjahr 
[quote="fjahr, post:11, topic:2749"]
This discussion now even prompted me to make a revision of the BIP. This new version of BIP 460 that makes opted-out inputs plain BIP 341 key path spends, details in this BIP pull comments
[/quote]

Cool. I think that's helpful.

[quote="fjahr, post:11, topic:2749"]
The existence of CISA should not prevent any wallet from adopting P2TRv2 unless I am overlooking something here.
[/quote]

I have one concern here, but it is admittedly a weak one that's probably addressable with education/communication. If a custodial company CEO hears "a simple change that just adds quantum protection", they may agree to put resources on implementing it quickly. If they hear "a new output type with several features like key aggregation and PQC", they may decide "We'll implement that whenever we need to rewrite that part of our stack anyway".

[quote="fjahr, post:11, topic:2749"]
but at the very least Payjoin and Coinjoin users and by extension anyone that cares about their on-chain privacy are a developer and user group in the long tail that would be very excited and quick to adopt anyway based on the conversations I have had.
[/quote]

Yeah, they would be the obvious parties who would want CISA. But I also expect them to be relatively quick adopters of a PQC output type without CISA? Just by virtue of being users/developers willing to be at the forefront of development. Under "long tail", I mostly think of many custodial and multi-currency software solutions; they tend to put more effort into supporting more altcoins/tokens than keeping up with (from their perspective, relatively) stable Bitcoin that won't gain them more customers.

[quote="fjahr, post:11, topic:2749"]
In terms of technical implementation and review I think CISA is currently far ahead of whatever the PQ part of P2TRv2 would look like. Sure, using hash-based signatures mostly takes care of security assumptions but the proposed schemes are all developed very recently and it feels like the whole field is still evolving. The first serious attempt at a library for such a scheme was published less than 2 weeks ago: https://delvingbitcoin.org/t/libshrincs-a-c-implementation-with-a-machine-checked-security-proof/2795 . This also goes for the design details of the necessary companion pieces: tripwire, miner lockdown etc.
[/quote]

I think that's fair. CISA adds a fair bit of complexity, but it may well be further ahead than some other aspects we'd also need.

[quote="fjahr, post:11, topic:2749"]
Last, community consensus.
[/quote]

This is where my concern lies mostly.

I feel like P2TRv2 and CISA kind of pull in opposite directions in terms of messaging. The output's goal is preparing for CRQCs, but then it also adds an optimization that stops working when that actually happens.

Maybe I'm wrong, and there is a good synergy between those parts of the community who would favor it, and I'm happy to support the idea if there is momentum. Still, my belief is that the large class of users we'd want to adopt PQC with a P2TRv2 output type will at scale not really adopt CISA anyway, so that doesn't help them. And in the other direction, if CRQC-skeptical CISA-fans exist, they may be annoyed at being required to add PQC support to get CISA?

-------------------------

ajtowns | 2026-08-25 15:06:32 UTC | #13

[quote="sipa, post:12, topic:2749"]
Taproot! But we’re five years in, have seen multiple periods of mempool congestion in that time (some taking months), and not even all providers support *sending* to it, let alone use it as default for new addresses. Adoption is mostly within systems built around newer features or technology stacks, and stupid hype stuff. Not the large-scale migration we’d want to see for PQC security, neither in terms of BTC nor in terms of users.
[/quote]

I don't think five years is the right figure there: rather I think there's largely four types of common payment paths:
 * single sig: taproot is very slightly more expensive than p2wpkh due to the larger output (ignoring the prisoner's dilemma aspect that mildly encourages taproot adoption)
 * n-of-n multisig: wasn't more efficient until musig became available which was either late 2024 for libsecp, earlier this year with 31.0 for core, and added to the spec for lightning in May 2026 but still only usable for private channels
 * k-of-n multisig: we've got FROSTsnap signing devices, but as I understand it we  don't have a spec/standard for FROST yet
 * complicated alternative scripts (hash-path or timelock path for HTLCs, eg): afaik in practice we don't have any complicated enough scripts in common use (ie, not "new features/tech stacks/stupid hype stuff") that they would be significantly cheaper with taproot

So I'd say the timeframe for fee-driven adoption of taproot has only been at most 6 months (for n-of-n; still waiting for k-of-n), and that's been in a time of record low fee levels. So I don't think you can draw any meaningful conclusions: prior to this year, getting cheaper fees was an open research problem; during this year, getting discounted fees probably doesn't justify the engineering time.

[quote="sipa, post:12, topic:2749"]
Realistically, I don’t think we should expect CISA to have a bigger impact than that, I think.
[/quote]

I think for exchanges it could be significant -- maybe reducing tx fees by 30% for larger consolidation txs; perhaps 60% if you got to switch from CHECKMULTISIG to FROST key path sigs at the same time. Still only meaningful if fee rates rise, though.

[quote="sipa, post:12, topic:2749"]
It’s possible to switch to more complex codes which offer a larger range of numbers (making the probability of collisions in them lower), in exchange for more reconstruction complexity.
[/quote]

I think you want a relatively high chance of collisions because the set of nodes you collide with is also your anonymity set as a node (because changing your number after you've picked it is only possible if you store 100% of the blockchain, which defeats the purposes).

[quote="sipa, post:12, topic:2749"]
[quote="conduition, post:9, topic:2749"]
I’m saying that if compute cost is a more important metric, and a witness extension with a new steeper discount is acceptable, then SHRINCS can be parameterized to target a low computational cost per byte to match the discount offered in the the witness extension.

[/quote]

Ah, of course!

I think aiming for roughly the same signature verificiation as BIP-340 seems like a reasonable rule of thumb. It does sound like a potential for bikeshedding, though.
[/quote]

8MB blocks with w=64 seems almost appealing (pq sigs ending up 2.77x as expensive as a schnorr sig, while being 5.5x the size of a schnorr sig, if I'm not totally off base with the maths); would probably require new p2p messages for chunking blocks or something though. Perhaps also a limit on an individual tx to not having more than... 100kB of pq sig data?

-------------------------

sipa | 2026-08-26 02:22:33 UTC | #14

[quote="ajtowns, post:13, topic:2749"]
So I’d say the timeframe for fee-driven adoption of taproot has only been at most 6 months (for n-of-n; still waiting for k-of-n), and that’s been in a time of record low fee levels.
[/quote]

I was mostly talking about single-sig; the situation is indeed more complicated for (efficient) multisig.

I think it's unlikely that the prisoner's dilemma played much of a role here. Senders were/are (almost completely) willing to send to P2WSH already, with a similar per-output cost as P2TR. With that, the choice to give our a P2TR address just reduces spending costs. A more plausible explanation is that receivers didn't want a different output type for change and for receiving, and that P2TR for both combined didn't seem sufficiently beneficial (or just that the potential fee gains were not interesting enough to them in general).

[quote="ajtowns, post:13, topic:2749"]
I think you want a relatively high chance of collisions because the set of nodes you collide with is also your anonymity set as a node (because changing your number after you’ve picked it is only possible if you store 100% of the blockchain, which defeats the purposes).
[/quote]

Ah, fair point.

[quote="ajtowns, post:13, topic:2749"]
would probably require new p2p messages for chunking blocks or something though. Perhaps also a limit on an individual tx to not having more than… 100kB of pq sig data?
[/quote]

I'd argue for a general tx weight limit (which would implicitly limit serialized size up to style=1). Some limit is necessary for verifiable chunking of blocks (send some range of transactions within a block, plus Merkle path for the transaction before and Merkle path for the transaction after) to be guaranteed to be possible. But a tx weight limit might not be a bad thing in general (from a block template optimization perspective).

-------------------------

AdamISZ | 2026-08-25 20:18:38 UTC | #15

I tend to agree with Pieter that it's somehow slightly 'off' to merge CISA into this. CISA, I agree, does not have nearly as big of a selling point in practice as some people want to believe.

It would be better to have it available as a "here's an output type that will be cheaper for your ordinary wallet when it matters, which is to say, when you have to consolidate a bunch of utxos" and, without overselling it, talk about 25% cheaper as a typical figure.

When taproot was about to release I was telling people "it'll take years for this to get adoption and it'll only really get *any* adoption when we get MuSig/PTLC in Lightning". My reasoning was: people are slow to switch and reluctant to switch unless they see a reason, which is either, cheaper fees or "there's a big chunk of the ecosystem using it". That was the case with segwit - it was very non-trivially cheaper so the ecosystem moved and then you got a snowball effect. If we'd actually got PTLC and so on in LN in a reasonable timeframe, it could have pulled a lot of the ecosystem with it. But as of now, it's only the tinkerer or functionally heavier wallets like Sparrow or the heavier ones like Liana that have it. The LN/PTLC angle didn't turn out to be straightforward.

The best CISA can hope for is that a 20-25% discount for consolidation matters, I think. The whole coinjoin/batching etc. etc. angle is going to remain niche unless something big changes. Big operators with a lot of backend stuff going on will perhaps care, though. And it would be nice if they didn't have to overlay another technical decision on top of it (quantum stuff).

-------------------------

fjahr | 2026-08-27 10:10:53 UTC | #16

[quote="sipa, post:12, topic:2749"]
I wish you were right, that was the whole idea behind Taproot! But we're five years in, have seen multiple periods of mempool congestion in that time (some taking months), and not even all providers support sending to it, let alone use it as default for new addresses.

[/quote]

One reason to be much more optimistic this time around is that in the end these are simply software changes and I think one major reason for slow adoption of Taproot in provider support is that there are many understaffed projects that had the will but not the manpower to make these changes safely. AI has made making such changes a lot faster, cheaper and (arguably) safer, especially when there is a spec that you can point the bots to. Generally I am not that concerned with the technical hurdles hindering adoption of wallets etc. because of this. Apathy of users to move coins and general disbelief in CRCQs happening are where I see the bigger issues.

[quote="sipa, post:12, topic:2749"]
Full-agg CISA can improve over P2TR more than P2TR did over P2WPH, but only for sufficiently complex transactions. That's the point of course: incentivizing those, but adopting workflows that allow such transactions is an even bigger task than adding PQC as it will typically involve adding interactivity (for CoinJoin/PayJoin like constructions)

[/quote]

We currently don't think that implementing fullagg in Payjoin requires additional communication rounds but we will confirm it with a PoC soon (work/research in progress between me, Payjoin Foundation, and others).

[quote="sipa, post:12, topic:2749"]
I have one concern here, but it is admittedly a weak one that's probably addressable with education/communication. If a custodial company CEO hears "a simple change that just adds quantum protection", they may agree to put resources on implementing it quickly. If they hear "a new output type with several features like key aggregation and PQC", they may decide "We'll implement that whenever we need to rewrite that part of our stack anyway".

[/quote]

As the concepts stand today (if I understand the PQC side correctly), P2TRv2 + PQC + CISA could be implemented and used without CISA (only use plain BIP341 opted-out) or without PQC (not implementing the required paths). So if there are just multiple options, I don't see how the decision would block anyone. If this was a concern to do everything at once I would expect that they first add it without CISA and then add CISA when they have additional resources for it.

[quote="sipa, post:12, topic:2749"]
Yeah, they would be the obvious parties who would want CISA. But I also expect them to be relatively quick adopters of a PQC output type without CISA? Just by virtue of being users/developers willing to be at the forefront of development. Under "long tail", I mostly think of many custodial and multi-currency software solutions; they tend to put more effort into supporting more altcoins/tokens than keeping up with (from their perspective, relatively) stable Bitcoin that won't gain them more customers.

[/quote]

I think that's mostly fair, though some have not adopted P2TR yet and many only did so recently so not all are on the bleeding edge. My AI comment above also means that I am not that concerned about custodial solutions. They can just move the funds for the users and they are a single point of contact that should be relatively easy to reach. I think reaching all self-custodial users and motivating them to move their funds is the harder part, even when their favorite wallet already has released an upgrade that supports the new output type.

[quote="sipa, post:12, topic:2749"]
I feel like P2TRv2 and CISA kind of pull in opposite directions in terms of messaging. The output's goal is preparing for CRQCs, but then it also adds an optimization that stops working when that actually happens.

[/quote]

[quote="AdamISZ, post:15, topic:2749"]
I tend to agree with Pieter that it's somehow slightly 'off' to merge CISA into this.

[/quote]

Generally I would never advocate for bundling unrelated, even contradicting changes that could never even be used on-chain at the same time. But in this unprecedented situation that the potential danger from CRQCs put us in, it is the only situation I can imagine where it makes sense IMO. Based on the conversations I have had so far I think only few people believe that CRQCs in the short/mid term are a 100% certainty and that basically everyone wishes (for Bitcoin's sake at least) that they never materialize because no matter what happens the transition will be extremely painful and we will lose many nice properties in the process. It is a pill we have to swallow, a preventative medication. I also think that there will be doubters of the existence of CRQCs until the last minute and, as written before, I see a high chance that we will see some leveling off of the Quantum progress before it happens. This is why I think bundling would help PQC adoption in many possible scenarios. It makes the pill not as bitter and gives the doubters a reason to still be interested in the change.

The messaging for the people that believe that CRQCs are a serious threat IMO doesn't matter that much because they will take what they need to be secure. They don't need to be convinced. But for those that don't see it as a danger (yet) the messaging matters much more and it may be better for them to hear "efficiency upgrade with PQC included just in case CRQCs do happen".

Another, weaker, angle how this is a natural match: As CRQCs appear to get closer and migration takes action demand for block space will rise necessarily. People will be interested in consolidating coins and going through coinjoins with coins they may be forced to move before transactions generally become a lot more expensive on-chain when PQC is the only option.

[quote="AdamISZ, post:15, topic:2749"]
It would be better to have it available as a "here's an output type that will be cheaper for your ordinary wallet when it matters, which is to say, when you have to consolidate a bunch of utxos"

[/quote]

Having a P2TRv2 with PQC and another P2TRv3 with CISA seems to be worse for adoption in my mind. Wallet implementers, custodial operators and non-custodial users would constantly need to make a decision between having quantum safety and cheaper fees/higher privacy (assuming payjoin/coinjoin has adopted CISA at this point). I think it would likely hurt adoption of both concepts more than a combined output type would. UI challenges and marketing/messaging still remain tough even with AI.

[quote="AdamISZ, post:15, topic:2749"]
without overselling it, talk about 25% cheaper as a typical figure.

[/quote]

I hope I am not overselling it? I am always trying to be careful to give correct numbers while simply being optimistic about the outlook of CISA adoption if it were to be deployed. Without being optimistic on that front it wouldn't really make sense for me to argue for it and work on it.

[quote="AdamISZ, post:15, topic:2749"]
When taproot was about to release I was telling people "it'll take years for this to get adoption and it'll only really get any adoption when we get MuSig/PTLC in Lightning".

[/quote]

I don't think that this situation is still comparable because those are mostly off-chain concepts and network-effects are at play whereas CISA is validated on-chain (we can't do a CISA softfork without the finalized and implemented DahLIAS spec) and current Payjoin/Coinjoin implementations only need to implement it for themselves and don't need to coordinate on it (only some more advanced concepts will do that). We will have demo implementations soon, for Payjoin certainly this year. In the case of MuSig in particular there was the indirection of the switch to MuSig2 which caused things to be delayed even further so BIP327 was merged into the BIPs repo \~1.5 years after Taproot activated and the MuSig2 module was merged into libsecp256k1 almost 3 years after Taproot activated. So it seems to me we are currently years ahead of that schedule for CISA in a hypothetical P2TRv2.

[quote="AdamISZ, post:15, topic:2749"]
The best CISA can hope for is that a 20-25% discount for consolidation matters, I think. The whole coinjoin/batching etc. etc. angle is going to remain niche unless something big changes. Big operators with a lot of backend stuff going on will perhaps care, though. And it would be nice if they didn't have to overlay another technical decision on top of it (quantum stuff).

[/quote]

Some people, myself included, do believe that CISA can help move Coinjoin/Payjoin out of the niche but I don't think this is the right place for this discussion. CISA inclusion would need to achieve community consensus and I think as long as the underlying information is correct (like savings numbers) it's fine that people have hope for the changes to have as big of an impact as possible. Without optimism I don't think we can get any softfork done.

But I don't understand what you mean by "overlay another technical decision", (taken mostly from my response to one of sipa's points above) as the concepts stand today (if I understand the PQC side correctly), P2TRv2 + PQC + CISA could be implemented and used without CISA (only use plain BIP341 opted-out) or without PQC (not implementing the required paths). If this was a concern I would expect that they first add it without CISA and then add CISA when they have additional resources for it. The other way around would also be possible, just adding CISA and ignoring PQC, with the separate output types for each concept you are actually forcing them to make a decision for either one, the change becomes more complicated and stretches into UI/UX, marketing etc. where decisions are less straight forward than simply making the code work.

-------------------------

fjahr | 2026-08-27 21:45:21 UTC | #17

Sorry by the way, I didn't want to hijack this thread on PQC output types (the overview is very helpful btw, thank you @sipa ) and turn it into a CISA discussion. I should have probably put my last responses in a new topic already. Happy to fork off into a new topic if the CISA thread continues.

-------------------------

ariard | 2026-09-07 02:58:37 UTC | #18

Reading this thread, here my 2 sats.

In my view, the high-level problem underscored by Pieter is on the pains minimization path forward for the Bitcoin ecosystem in the ocurrence of a CRQC happening in the wild.

The occurrence of a CRQC is a probability that each one in the community might evaluate differently in function of one's her or his level of scientifically knowledge and level of information about the advances in the field of quantum computer, though if you have sufficient knowledge and information, and you understand there is no null chance practical quantum computer might happen over the next decades and the severity impact might be disastrous, one might believe, at least speaking for myself, that is worthy to take preemptive defensive  actions, while conserving  bitcoin properties.

This disclaimer said first, I do see the P2TRv2 with an ulterior disablement of ECC spends within the output type itself as a reasonable path forward. The fact it's happening with the clear design goal of a potential future disablement means that users have voluntary opted-in by sending their funds to the new P2TRv2 (or delegated in a \*knowledgeable fashion\* to a centralized custodian to do this choice, if they use one it's a matter between their custodians and themselves).

This avoids any kind of generic freezing debate. Whatever the view one can have on the more political aspect of damaging the censorship resistance property of bitcoin, by some kind of large freezing, designing a new dedicated output type with self-containing freezing effect avoid any uncertain future liability due to the retroactive effect the technical change would have for users that would never had consent to this change, CQRC or not.

That an adversarial CQRC user goes to steal users funds by leveraging its capabilities, it's might be very adversarial for the chain finality, as it has been observed on the mailing list. However, from the viewpoint of a protocol designer or bitcoin full node maintainer, it's more a "force majeure" event, with all its exoneration of legal responsibility.

Apart of those social considerations, I think we can make a P2TRv2 proposal far better on few many technical dimensions:

(A) We can introduce many leaves types where for the first one the ECC spend path would be disable when the disable flag event is reached and for the second one the ECC spend path is not disabled by the the flag event. Indeed, we might have some "activation residual malleability" for the inclusion of the flag event, especially if we go for a miner lockdown. 

Some advanced users, that are concerned about classical break of any PQ scheme, as noted by Pieter, might wish to hybrid secure their coins under classical and post-quantum assumptions, and decide when they wish to move their coins to PQ safe only.

(B) We can introduce different class of flag events for the spend by using some space bit flags in the leaves versioning itself to say if the user commits to the effect of Tripwire or the effect of Miner lockdown or whatever another "flag event". This adds more spending flexibility policy for the users who do not wish to rely on a Miner Lockdown a locking effect.

About the idea bundling P2TRv2 with CISA, I would rather suggest a no. In my view, with P2TRv2, we are aiming to address a critical security risk to bitcoin, in the occurence of a CRQC happening in the wild. Nothing of the same significance with CISA, which is a performance and privacy improvement, as far as I'm aware off.

From a cold viewpoint, we should all keep in mind that some top industry hardware wallets are not  able to generate correctly  entropy, and all the post-quantum changes for an eventual P2TRv2 are going to be a novel stack of complexity for them already...

**tl;dr**: i'm +1 with a flexible no-special witness no CISA version of P2TR2 and a latter P2MR based output with a new witness structure and consensus accounting optimization of the whole. let's try to avoid to rock the consensus boat the less we can.

-------------------------

conduition | 2026-09-08 23:31:43 UTC | #19

[quote="sipa, post:12, topic:2749"]
Realistically, I don’t think we should expect CISA to have a bigger impact than that, I think.
[/quote]

I'm not saying it will. Quantum-resistance is the greater selling point, which is why i think P2MR is still the best option on the table. 

Rather, I'm pointing out that if your goal is to maximize migration for the "long-tail" of retail wallets who don't care about PQ, then it seems like P2TRv2+CISA is the best choice for you: it gives devs a reason to migrate without committing them to any up-front work supporting CISA. Supporting PQC will be far more challenging by comparison.

Without CISA, we might as well do P2MR. Then at least we can correctly claim we have deployed a quantum secure output type, and shame wallets who don't migrate.

With P2TRv2 (minus CISA), we kinda have to forgive wallets that don't migrate, because they may have a legitimate concern that users' funds could be stolen if the EC path isn't disabled in time. _With_ CISA, users can at least plead _"this new address format is cheaper AND has a quantum migration path, you should support it or i'm going elsewhere."_

[quote="sipa, post:12, topic:2749"]
Just to make sure we’re talking about the same thing. An extension block, as discussed years ago as a scalability proposal, is something very different and much more invasive than what we’re talking about here. It’s a completely new block area, with its own transactions and separate UTXO set, and mechanisms to move coins in both directions between the two areas. It’s completely incompatible with existing wallet designs; you need transfers between the two blocks to pay to an old address. It can be done as a soft-fork, but it’s probably the most invasive thing you can imagine that still qualifies.
[/quote]

Ah sorry, I think we were talking about the same thing, but I was using the wrong lingo. 

[quote="sipa, post:12, topic:2749"]
This is where my concern lies mostly.

I feel like P2TRv2 and CISA kind of pull in opposite directions in terms of messaging. The output’s goal is preparing for CRQCs, but then it also adds an optimization that stops working when that actually happens.
[/quote]

I see it exactly the other way around: this is the biggest advantage of bundling CISA. 

By bundling PQC with an ECC optimization, we can simultaneously please the quantum bears and the quantum bulls in one self-consistent package.

Here's how I'd frame it: _"We present a new output type that's even more efficient than before. Also if CRQCs appear, we have PQC now, but if QC turns out to be a larp, then we can keep using this very efficient address format and nothing much will change."_ 


[quote="sipa, post:14, topic:2749"]
[quote="ajtowns, post:13, topic:2749"]
would probably require new p2p messages for chunking blocks or something though. Perhaps also a limit on an individual tx to not having more than… 100kB of pq sig data?

[/quote]

I’d argue for a general tx weight limit (which would implicitly limit serialized size up to style=1). Some limit is necessary for verifiable chunking of blocks (send some range of transactions within a block, plus Merkle path for the transaction before and Merkle path for the transaction after) to be guaranteed to be possible. But a tx weight limit might not be a bad thing in general (from a block template optimization perspective).
[/quote]

FWIW this would implicitly cap the number of inputs in a transaction, depending on signature size, and would mean some large multisignature scripts would be completely unspendable. 

E.g. with 5kb signatures (as proposed in SHRINCS' current stateless parameter set), a 100kb TX size cap would mean less than 20 inputs per transaction.

Measuring in weight units seems more reasonable if you assume the PQ signatures have a discount. But still something to watch out for. 



[quote="AdamISZ, post:15, topic:2749"]
I tend to agree with Pieter that it’s somehow slightly ‘off’ to merge CISA into this. CISA, I agree, does not have nearly as big of a selling point in practice as some people want to believe.
[/quote]

Can you elaborate? Why is it "off"?




[quote="ariard, post:18, topic:2749"]
About the idea bundling P2TRv2 with CISA, I would rather suggest a no. In my view, with P2TRv2, we are aiming to address a critical security risk to bitcoin, in the occurence of a CRQC happening in the wild. Nothing of the same significance with CISA, which is a performance and privacy improvement, as far as I’m aware off.
[/quote]

Are you saying that improving security _and_ privacy _and_ performance simultaneously isn't a worthy goal? Killing three birds with one stone seems like a win to me. P2TR did exactly the same thing back in the day: it improved efficiency, privacy, and performance, all in one elegant upgrade package. Should we note strive for the same here?

Also note that P2TRv2 by itself does not address the critical security risk (ECDLP being broken). The critical security risks are only addressed _after_ EC is disabled. Until then, everyone is still vulnerable. At best P2TRv2 (with or without CISA) gives users an option to migrate to a wallet that _might someday_ be quantum-secure, without any hard guarantees.


[quote="ariard, post:18, topic:2749"]
From a cold viewpoint, we should all keep in mind that some top industry hardware wallets are not able to generate correctly entropy, and all the post-quantum changes for an eventual P2TRv2 are going to be a novel stack of complexity for them already…
[/quote]

As mentioned earlier, @fjahr has updated CISA to be drop-in compatible with legacy wallets. All a wallet has to do to support CISA key-spending (opt-out path) now is to bump their witness version. This is exactly the same level of integration difficulty as stock P2TRv2 (without CISA), so i don't think wallet-side complexity is a valid argument anymore. 

The complexity added by CISA is then mainly on the consensus validation side, which compared to PQ signature validation is minor IMO. @fjahr can correct me here, but the implementation work seems on par with batch verification.

If you'll indulge me in a moment of historical reflection... 

In the taproot upgrade, a significant amount of additional cryptographic design and implementation complexity was devoted to removing just _a single byte_ from every key and signature (x-only arithmetic), so i am rather confused that a vastly more significant space saving opportunity is now somehow seen as too complicated to be worth it, especially when it helps incentivize migration that - according to @sipa - _needs to happen_ for Bitcoin's future to remain interesting (i disagree but i just want to point out the contradiction here).

-------------------------

conduition | 2026-09-08 23:31:05 UTC | #20

Realized something else today. We've been talking about P2TRv2 as if it will be an easy upgrade that even lazy wallet devs can manage, or at least that it's easier than supporting P2MR. I'm not so sure that's the case.

Whatever output type we deploy will need to come with new wallet standards for how to derive PQ keys securely - [relevant discussion here](https://groups.google.com/g/bitcoindev/c/5tLKm8RsrZ0/m/WE-R3z85AAAJ). Even if the wallet developer can handle the tiny amount of work to support P2TRv2, they'd also need to completely change how key derivation for P2TRv2 works for Bitcoin, shifting away from BIP32 and towards some entirely new multi-algorithm HD wallet standard that nobody has even defined yet. Wallets will also need to implement the PQ key generation algorithms, and probably test that against static test vectors.

So I should correct what I said earlier: Simply "bumping the witness version" is insufficient even for P2TRv2, with or without CISA. A lot more work is needed for any wallet that actually cares about PQ security.

-------------------------

ariard | 2026-09-11 01:01:28 UTC | #21

Hello Conduition,

I fully agree with you that improving security and privacy and performance are worthy goals, though we're living in the mere world of engineering where there is never a free lunch. Where I can be skeptical, it's on the wallet and node complexity changes required to support CISA in itself.

More after that, there is a confusion to clarify first. Thanks to point that P2TRv2 does not address the critical security risk. A cursory read of the conversation made me first thinking that P2TRv2 \*would\* include support for a post-quantum scheme, be it sphincs, falcon or whatever, and that we we mere discussing the overall approach. So yes with this information in mind, a \*naked\* P2TRv2 sounds less interesting.

Now, even if we go to assume a \*naked\* P2TRv2, it does sounds to me technically possible to introduce discount for a future post-quantum scheme by introducing a novel witness scheme at the same time. E.g a BIP141 extension structure where the novel witness weight unit would be discounted from the 4 MB limit (I would have to verify the code paths in \`CheckBlock()\` thought at first we might be able to do so).

That's a concurrent approach of CISA if the end goal is to incentive migration as much as we can, as in my view you're making the point to justify that we bundle P2TRv2 + CISA. Now, about CISA while I'm supportive of the idea, the part where it's unclear and where I'm a bit skeptical is on the half-aggregastion and full aggregation flow.

The BIPs say nothing about how it would be done in practice, if it would be done by the wallets only, with not special support from network full-node, or that for half-aggregation we would have magic mempool logic to enable this. This approach has been done naively in the past on some cryptocurrencies e.g Mimblewimble and it was the [source of subtle privacy deanonymization attacks](https://medium.com/dragonfly-research/breaking-mimblewimble-privacy-model-84bcd67bfe52) (remember discussing this one with Gleb Naumenko, and if we could have the same risk for bitcoin tx-relay network). If it's wallet only for how the concrete aggregation protocol would play off, yes that's another conversation.

More generally, in my position there is a bit off of soft-fork pessismism. If we go to take changes that are argued for fixing security issues, post quantum ones are far to be the only ones (e.g BIP 54) and realistically for post quantum changes we might need multiple soft fork changes spread on multiple years, to make the Bitcoin network as robust as we can.

Even if I see your point in the fact that CISA might incentivize the migration, the change in itself is for pure privacy and performance reason, and in my subjective scale of value, I'm not ranking it as importantly than soft-fork changes justified for network security. Beyond, we should still strive for a high review standard for any consensus change and have a lot of people partaking to the design and review / testing process of any change. Can we say we have more skilled eyes that have partaked in BIP 54 design and implementation process than we had for Taproot / Schnorr.

In my impression of someone who have seen the two I'm not sure, and in pure terms of social dynamics one we should keep the technical surface as much reduced as we can for post-quantum change. Somehow, it's one the first consensus change in modern Bitcoin history, where the constraints are coming from a timeline which is "exogeneous" to us, than purely "endogenous" to the Bitcoin community.

All my humble viewpoint only.

-------------------------

sipa | 2026-09-11 18:38:13 UTC | #22

[quote="conduition, post:19, topic:2749"]
Rather, I’m pointing out that if your goal is to maximize migration for the “long-tail” of retail wallets who don’t care about PQ, then it seems like P2TRv2+CISA is the best choice for you: it gives devs a reason to migrate without committing them to any up-front work supporting CISA. Supporting PQC will be far more challenging by comparison.
[/quote]

I don't believe there is a significant synergy here. I think wallet providers/services who are keeping up with technological advances will adopt PQC output types without or without CISA. Those who don't, which will tend to be those with users who don't care either, are the ones we have to convince. Unless we see very significant fee rate increases, I think they're mostly immune to fee arguments, and won't be swayed by CISA. (Perceived) complexity of adoption may hurt, however, though that is admittedly a weak point.

My main view is simply that CISA won't help adoption, and is thus not worth the additional complexity of consensus changes. I don't think it significantly worsens things, and I'm not against it, but I think it's unnecessary and a distraction.

[quote="conduition, post:19, topic:2749"]
Without CISA, we might as well do P2MR. ... a quantum secure output type ...
[/quote]

Neither P2TRv2 nor P2MR are a "quantum secure output type" in an absolute sense. As I [pointed out before](https://delvingbitcoin.org/t/pqc-output-type-discussion/2749/2), *all* continued use of ECC has risks, and relies on an assumption that some entity will make a correct call about when to disable it. The only distinction between the two is that with P2TRv2, that does not include the owner(s) themselves. Given the arduous restrictions (no hardware wallets as we know them, no xpub/description sharing, ...), I believe this isn't a practical possibility for many if not most users to exercise that ability even with P2MR. Furthermore, I believe that the more interesting CRQC survival scenarios inevitably rely on large-scale migration and coordinated disabling in time anyway.

I understand the psychological appeal of wanting an output type that's categorically not subject to ECC, or at least gives users that option, and lack thereof may cause some to panic. Having a separate, and possibly later-dated, separate P2QR or P2MR output type (with new witness styles etc) can fill that need. But for the long tail, my belief is that we ought to make something that is as smooth as possible to adopt, both in terms of technology (for developers/companies to provide) and not costing more (so users don't refuse).

[quote="conduition, post:19, topic:2749"]
Then at least we can correctly claim we have deployed a quantum secure output type, and shame wallets who don’t migrate.
[/quote]

I really very strongly disagree with this line of thinking. **Our goal as protocol designers is not to be able to claim we did enough by providing people a good option. Our goal is trying to design something people will actually use correctly.**

I believe that it is a practical impossibility for many software and users to adopt workflows in which P2MR provides quantum-resistance, due to ingrained use of public key sharing. Claiming that it does provide that is at best ignoring reality to make your job easier, and at worst actively misleading people by providing a false sense of security. Shaming them won't change that reality.

[quote="conduition, post:19, topic:2749"]
With P2TRv2 (minus CISA), we kinda have to forgive wallets that don’t migrate, because they may have a legitimate concern that users’ funds could be stolen if the EC path isn’t disabled in time. *With* CISA, users can at least plead *“this new address format is cheaper AND has a quantum migration path, you should support it or i’m going elsewhere.”*
[/quote]

If they have that concern (whether justified or not), they shouldn't use P2TRv2 at all, with or without CISA. In fact, if one has that concern they could be even more strongly against combining with CISA, as they shouldn't want the extra incentive it may provide to others to adopt an output type that they perceive as risky.

I won't deny that such users/developers likely exist, but I think for that the better option is providing a separate P2MR or P2QR type at a later stage. Not giving up on the P2TRv2 advantages that may sway much less sophisticated wallets/users to adopt.

[quote="conduition, post:19, topic:2749"]
Ah sorry, I think we were talking about the same thing, but I was using the wrong lingo.
[/quote]

:+1: 

[quote="conduition, post:19, topic:2749"]
I see it exactly the other way around: this is the biggest advantage of bundling CISA.

By bundling PQC with an ECC optimization, we can simultaneously please the quantum bears and the quantum bulls in one self-consistent package.
[/quote]

Yeah, that's fair. Though it has a disadvantage too: people may choose to adopt it in an "unprepared" way (without PQC path) because the output type has advantages beyond quantum protection. I don't think that's very likely unless we see a significant and persistent feerate spike, but it would be a pretty bad outcome, as it could lead to arguing against an ECC-disabling softfork, against deploying Miner Lockdown, or for disabling Tripwire.

[quote="conduition, post:19, topic:2749"]
FWIW this would implicitly cap the number of inputs in a transaction, depending on signature size, and would mean some large multisignature scripts would be completely unspendable.
[/quote]

The discussion you're responding to here was in context of a new witness type which introduces a new discount. So the weight limit would be on the newly discounted cost.

[quote="conduition, post:19, topic:2749"]
The complexity added by CISA is then mainly on the consensus validation side, which compared to PQ signature validation is minor IMO. @fjahr can correct me here, but the implementation work seems on par with batch verification.
[/quote]

The implementation is probably the easiest aspect of a consensus change. It is an aspect though, and I agree that CISA probably compares relatively favorably to any PQC addition.

[quote="conduition, post:19, topic:2749"]
In the taproot upgrade, a significant amount of additional cryptographic design and implementation complexity was devoted to removing just *a single byte* from every key and signature (x-only arithmetic), so i am rather confused that a vastly more significant space saving opportunity is now somehow seen as too complicated to be worth it, especially when it helps incentivize migration that - according to @sipa - *needs to happen* for Bitcoin’s future to remain interesting (i disagree but i just want to point out the contradiction here).
[/quote]

I understand the apparent contradiction, but I don't think the situation is comparable. That byte was in the *transaction output*, paid by the sender, not by the wallet adopting the change. We needed to avoid a situation where **non-Taproot** wallets would refuse to send to P2TR because it's more expensive than all other existing address-enabled output types at the time. P2TR needed a new address type ([BIP350](https://github.com/bitcoin/bips/blob/620871a7a442e276a058b487cd8743775fb499a4/bip-0350.mediawiki)) to be accepted by *senders* before real P2TR adoption could even begin. Getting rid of the extra byte made it as expensive to send to as P2WSH, which was already widely supported.

This is also in line with my argument against (just) P2MR: we shouldn't give a reason for people to refuse upgrading because it makes things more expensive than they already are. I truly believe there is an asymmetry here: making things more expensive can have a stronger discouraging effect than making things cheaper has an encouraging effect. This is because there are multiple ecosystem entities involved in upgrades that all need to be convinced. It suffices for one to care about fees to refuse, while adoption requires convincing all of them.

Taproot was also not time sensitive in its adoption. I won't deny that I would certainly have wished for faster adoption than we see today, but for getting Bitcoin quantum-ready I think we hope for a faster rollout.

That said, in retrospect I agree the complexity of saving that one byte was probably not worth it.

[quote="conduition, post:20, topic:2749"]
Even if the wallet developer can handle the tiny amount of work to support P2TRv2, they’d also need to completely change how key derivation for P2TRv2 works for Bitcoin, shifting away from BIP32 and towards some entirely new multi-algorithm HD wallet standard that nobody has even defined yet.
[/quote]

I imagine completely static per-wallet PQC keys, with no key derivation. Wallet descriptors move to store xpubs + static stateless PQC pubkeys or pubkey hashes (one per wallet/user/device), which is compatible with all of today's use cases I can imagine. For very simple non-sharing non-HWW single-party wallets, an equivalent for hardened derivation is possible, which would be compatible (but still icky) with stateful signing. Longer term it may be possible to move to sharing complete sets of future PQC pubkeys, but I don't think that's for everything, and probably not realistic in the short term.

The privacy implications here are pretty bad after ECC disabling, but I think it's the best we can reasonably see adopted at scale. And the goal is just avoiding disaster. Long-term, we'll need PQC that's compatible with homomorphic derivation, or *so* much time that the ecosystem moves on to entirely different approaches.

[quote="conduition, post:20, topic:2749"]
So I should correct what I said earlier: Simply “bumping the witness version” is insufficient even for P2TRv2, with or without CISA. A lot more work is needed for any wallet that actually cares about PQ security.
[/quote]

Absolutely. Any change requires extensive design and testing, even if it's minor. But CISA does add more to it, a little bit without actual aggregation, and possibly quite a lot with aggregation (because signing is no longer per-txin thing, which may need significant redesigns).

-------------------------

sjors | 2026-09-11 15:23:50 UTC | #23

[quote="sipa, post:2, topic:2749"]
* No P2MR or P2TRH. \[...\] Those who are willing to adopt those clearly do not need “ease of adoption”, can thus use P2MR (see below) instead.

[/quote]

Is the first "P2MR" a typo? Or did you mean not in the same deployment, i.e. "not yet"? (I assume so, based on the rest of your post)

I like the idea of a two-staged approach, with the first stage being as simple and uncontroversial as possible. But...

[quote="sipa, post:2, topic:2749"]
* The primary goal is having something available that can be adopted quickly. The actual automatic ECC-disabling mechanisms (especially Miner Lockdown) that may be more bikeshed-prone could be introduced later when/if CRQC threats are closer.

[/quote]

I think there should be at least one in the initial deployment, to set a clear expectation.

A tripwire is probably the best choice. Although it can be bikeshed, it can't be gamed. Only a serious problem with classic cryptography (or an implementation bug) can trigger it prematurely. I like mine :slight_smile:: https://github.com/Sjors/bitcoin/pull/121

Finally I'd like to suggest we consider replay protection, from the start.

Any activation earlier than the tripwire, or some other deterministic mechanism, is going to be controversial. And it seems inevitable that some group people will emphatically want to freeze existing coins (<v2), while another group emphatically not, and others ambivalent. If such a fork is unavoidable, adding a (simple) replay-protection mechanism seems reasonable.

The reason to do it from the start, is because hitch-hiking with a new SegWit version offers the largest possible design space. Second shameless plug, see e.g.  https://delvingbitcoin.org/t/universal-opt-in-replay-protection/2792/11?u=sjors .

Sorry for the wish list :slight_smile:

-------------------------

sjors | 2026-09-11 16:49:14 UTC | #24

[quote="sipa, post:8, topic:2749"]
In short, I think adding CISA to the P2TRv2 bundle will increase the time it takes for P2TRv2 to become available, and that will likely reduce adoption before Q-day by the long tail more than fee incentives will increase it.

[/quote]

I thought I had a big wish list :slight_smile:

Is it possible to design a v2 SegWit such that CISA can soft-forked into it later, rather than needing yet another version bump? From a user-experience point of view, once their wallet adopts CISA, it can gradually migrate coins over to it, in a way that's not noticeable / distracting. And of course the anonymity set doesn't need to splinter again.

*Update*: we could allocate 1 bit of the public key to mark it anyone-can-spend, with the later CISA fork ~~using that as the opt-in~~ all wallets set it by default (regardless of support). This "just" means extending the existing x-only grinding mess by one more bit. *Or,* we could *add* a byte, get rid of x-only keys, and use the remaining 7 bits as flags. Neither helps with the anonymity set ~~, and moving forward such a flag would likely reveal wallet capability.~~

-------------------------

sipa | 2026-09-11 16:58:55 UTC | #25

[quote="sjors, post:23, topic:2749"]
Is the first “P2MR” a typo? Or did you mean not in the same deployment, i.e. “not yet”? (I assume so, based on the rest of your post)
[/quote]

It's about why the first output type (the P2TRv2 one) does not use P2MR or P2TRH. The later output type can use P2MR or P2QR.

[quote="sjors, post:23, topic:2749"]
I think there should be at least one in the initial deployment, to set a clear expectation.

A tripwire is probably the best choice.
[/quote]

I agree.

[quote="sjors, post:24, topic:2749"]
Is it possible to design a v2 SegWit such that CISA can soft-forked into it later, rather than needing yet another version bump?
[/quote]

No. If it needs to cover key path spends (which is the most interesting application), it needs a separate output type.

[quote="sjors, post:24, topic:2749"]
*Update*: we could allocate 1 bit of the public key to mark it anyone-can-spend,
[/quote]

That makes it, for all intents and purposes, a separate output type. Just one that shares the same witness version.

-------------------------

sjors | 2026-09-11 17:46:32 UTC | #26

[quote="sipa, post:25, topic:2749"]
That makes it, for all intents and purposes, a separate output type. Just one that shares the same witness version.
[/quote]

Indeed. It boils down to a way to add segwit subversions. Either at the expense of making every output 1 byte larger, or extra complexity due to having to grind an extra bit. Neither is hugely appealing.

-------------------------

conduition | 2026-09-14 04:49:01 UTC | #27

[quote="ariard, post:21, topic:2749"]
More after that, there is a confusion to clarify first. Thanks to point that P2TRv2 does not address the critical security risk. A cursory read of the conversation made me first thinking that P2TRv2 \*would\* include support for a post-quantum scheme, be it sphincs, falcon or whatever, and that we we mere discussing the overall approach. So yes with this information in mind, a \*naked\* P2TRv2 sounds less interesting.
[/quote]

Sorry for the confusion there. i wasn't suggesting naked P2TRv2 - I think that's a bad idea, because it'd be unsafe to use due to the risk of later confiscation via tripwire. I was pointing out that P2TRv2 is not actually quantum-secure unless key-spending is disabled punctually later. 

[quote="ariard, post:21, topic:2749"]
The BIPs say nothing about how it would be done in practice, if it would be done by the wallets only, with not special support from network full-node, or that for half-aggregation we would have magic mempool logic to enable this.
[/quote]

@fjahr can correct me here, but I believe half and full agg should be done by signers, either interactively (full agg) or non-interactively (half agg). I don't believe relay nodes are expected to do any half-aggregation themselves. They would see unaggregated half-agg signatures as invalid when checking a transaction. Though it'd be very easy to write TX broadcast middleware that aggregates half-agg signatures, if they can be identified.

[quote="sipa, post:22, topic:2749"]
[quote="conduition, post:19, topic:2749"]
Then at least we can correctly claim we have deployed a quantum secure output type, and shame wallets who don’t migrate.
[/quote]
I really very strongly disagree with this line of thinking. **Our goal as protocol designers is not to be able to claim we did enough by providing people a good option. Our goal is trying to design something people will actually use correctly.**
[/quote]

Agreed, but let me add: Our goal is to design something people will use correctly **_AND_ which effectively secures their coins.** P2TRv2 is easy to use "correctly" but even with correct usage your coins are not necessarily safe. With P2MR, perfectly "correct" usage is harder, but has meaningful impact on security.

[quote="sipa, post:22, topic:2749"]
I believe that it is a practical impossibility for many software and users to adopt workflows in which P2MR provides quantum-resistance, due to ingrained use of public key sharing. Claiming that it does provide that is at best ignoring reality to make your job easier, and at worst actively misleading people by providing a false sense of security. Shaming them won’t change that reality.
[/quote]

I think you're overselling how hard this is? 

if i just use a regular single-signer phone or desktop wallet, all my wallet has to do is (1) not reuse addresses and (2) not transmit my xpubs off-site. With all the light node tech out there now, and AI to speed up implementation, it's never been easier to manage, and it'll keep getting easier.

But OK, maybe for some low-effort wallets, or complex use-cases like hardware wallets and multisig, that stuff will be more in difficult. In truth, we have no evidence one way or the other to predict what wallets will or won't do with their EC pubkeys in P2MR (unless you have a crystal ball?). A lot depends on the new HD wallet standards that nobody has fully spec'd out yet. It's unknowable.

What we _can_ say for sure is that however "leaky" P2MR is or isn't when put into practice, P2TRv2 will be at least as leaky and almost certainly worse, because 100% of P2TRv2 EC keys are exposed from the get-go.

With CISA in play, i feel like we can accept that insecurity as a trade-off in exchange for the better classical performance, and as a hedge against CRQCs maybe never appearing.

Without CISA though, the efficiency gap between P2MR and P2TR is tiny: smaller than the gap between P2WPKH and P2TR (see next paragraph). This is why I don't buy your argument that P2MR's inefficiency compared to P2TRv2 (without CISA) would be a dissuading factor for any meaningful number of users, and it's why my preference shifts firmly back to P2MR in this case.



[quote="sipa, post:22, topic:2749"]
This is also in line with my argument against (just) P2MR: we shouldn’t give a reason for people to refuse upgrading because it makes things more expensive than they already are. I truly believe there is an asymmetry here: making things more expensive can have a stronger discouraging effect than making things cheaper has an encouraging effect. This is because there are multiple ecosystem entities involved in upgrades that all need to be convinced. It suffices for one to care about fees to refuse, while adoption requires convincing all of them.
[/quote]



P2MR is more expensive than P2TR yes, but most people don't use P2TR, and those who do are typically early adopters who will more readily adopt a PQ output type (and/or CISA) if it were deployed anyway. Most users in the "long tail" that you're concerned about, _and_ PQ-cautious users like myself, use P2WPKH. 

P2MR can be *cheaper than P2WPKH*. With @fjahr's CISA or @starius' EC recovery implemented on top of P2MR, then P2MR is actually *more efficient than P2WPKH* which is what most retail wallets are using today. The double-whammy of P2MR+CISA specifically is almost as efficient as P2TR for many-input transactions. P2WPKH users actually stand to _reduce_ fees by adopting P2MR with classical optimizations, and they get plausible quantum security to boot.

So the class of users you're concerned about in this argument seems tiny. You're talking about users who (1) hold funds on P2TR, and (2) run wallets that aren't well maintained, and (3) are steadfast opposed to paying a few percent more per TX even in exchange for quantum security. I would guess the pie slice that your argument optimizes for is smaller than a rounding error, and motivating that tiny minority of users doesn't meaningfully move the dial on maximizing migration for the whole network.

[quote="sipa, post:22, topic:2749"]
I imagine completely static per-wallet PQC keys, with no key derivation. Wallet descriptors move to store xpubs + static stateless PQC pubkeys or pubkey hashes (one per wallet/user/device), which is compatible with all of today’s use cases I can imagine. For very simple non-sharing non-HWW single-party wallets, an equivalent for hardened derivation is possible, which would be compatible (but still icky) with stateful signing. Longer term it may be possible to move to sharing complete sets of future PQC pubkeys, but I don’t think that’s for everything, and probably not realistic in the short term.
The privacy implications here are pretty bad after ECC disabling, but I think it’s the best we can reasonably see adopted at scale. And the goal is just avoiding disaster. Long-term, we’ll need PQC that’s compatible with homomorphic derivation, or so much time that the ecosystem moves on to entirely different approaches.
[/quote]

"No key derivation"? You mean ephemeral, randomly generated PQ keys? That would make wallets unrecoverable from seed phrases. No, we'd need to derive the PQ key from _something_ deterministically linked to the user's seed phrase. 

Most obvious would be to derive the static key from the seed phrase directly (no intermediate BIP32 step) using something like HKDF or HMAC. 

But then, if you can derive one key that way, why not derive many? It's not hard to do. Boom, we're already defining a new multi-algo multi-key wallet standard. 

There's no way to save effort here that doesn't compromise security. So we might as well do the work once, correctly, so we don't have to do it again later. It doesn't have to be complicated.


[quote="sipa, post:25, topic:2749"]
[quote="sjors, post:24, topic:2749"]
Is it possible to design a v2 SegWit such that CISA can soft-forked into it later, rather than needing yet another version bump?

[/quote]

No. If it needs to cover key path spends (which is the most interesting application), it needs a separate output type.
[/quote]

Actually it is possible to deploy P2TRv2 with a time-based upgrade hook that transmutes P2TRv2 outputs into anyone-can-spend after a specific deadline block height $T$ (e.g. 10 years after initial flag day). We then have to commit to deploying a 2nd soft fork that enforces new rules for P2TRv2 at block height $T$ to avert the mass chaos. 

If CISA is ready by height $T$, we could deploy CISA as a soft fork. If CISA isn't ready in time, we can kick the can down the road by extending the existing rules for another X years.

Same idea can also be applied to [enable patchable SNARK systems](https://delvingbitcoin.org/t/block-wide-signature-aggregation-via-snarks/2875#p-8475-choice-5-soft-fork-upgrade-hooks-6), patchable signature schemes, or a number of other forwards-compatibility and engineering agility tricks.

To those against CISA today: would you at least consider putting in an upgrade hook like this so we can activate it on P2TRv2 in a few years if QCs don't work out?

-------------------------

AdamISZ | 2026-09-14 12:25:45 UTC | #28

[quote="conduition, post:19, topic:2749"]
Can you elaborate? Why is it “off”?
[/quote]

Because they're two radically different proposals with radically different motivations, that's all I meant.

I guess (but am not sure) that this relates to @fjahr 's : 

[quote="fjahr, post:16, topic:2749"]
But I don’t understand what you mean by “overlay another technical decision”, (taken mostly from my response to one of sipa’s points above) as the concepts stand today (if I understand the PQC side correctly), P2TRv2 + PQC + CISA could be implemented and used without CISA (only use plain BIP341 opted-out) or without PQC (not implementing the required paths).
[/quote]

I see this as (very vaguely) analogous to old discussions about cryptographic blinding on blockchains: as written down in a theoretical paper, combining X and Y together may not affect security property Z, and you can even prove it. But the real world is not like that *sometimes* : sometimes the way you put the pieces together has unexpected side effects. Homomorphic commitments to amounts is balance preserving, mathematically, but that doesn't mean you don't introduce risk factors.

Some people would want a CISA soft fork, but not the PQC one (or want a *different* PQC one). They might be orthogonal elements of a proposal on paper, but might not be in practice. This line of thinking is not exclusive to CISA of course.

[quote="fjahr, post:16, topic:2749"]
The other way around would also be possible, just adding CISA and ignoring PQC, with the separate output types for each concept you are actually forcing them to make a decision for either one, the change becomes more complicated
[/quote]

Indeed, it would/will be more complicated to do separate changes instead of combined ones. I don't think that should affect choices about proposals though.

.....


Sorry for answering late, I thought we'd stopped talking about CISA, and anyway the conversation has moved on ... quite a lot :laughing:

-------------------------

fjahr | 2026-09-15 13:40:42 UTC | #29

[quote="ariard, post:21, topic:2749"]
The BIPs say nothing about how it would be done in practice, if it would be done by the wallets only, with not special support from network full-node, or that for half-aggregation we would have magic mempool logic to enable this.

[/quote]

It is correct that the BIP specifies how signers produce their signatures and how those get combined, but it does not make rules about who runs the combining step. I don't think it could even do that if we tried, it is outside of consensus and a P2P protocol/application that does this could not be prevented by the BIP. But I don't see why anyone would build it, because there is basically nothing to gain. Half-agg is explicitly opt-in, each signer commits to the aggregation mode already in its signature message, so a node could only ever aggregate signatures whose creators already chose to aggregate. Those signers can combine their signatures themselves, it is a cheap operation that any of them should be able to run before broadcasting and they already have done some integration work for making the signatures anyway. A node would just be doing the same work a little later but it also wouldn't have the data to do it without a P2P extension or something similar: the s-values of the individual signatures never appear in the actual transaction, a member witness only carries the nonce share. To do anything, nodes would have to receive the full signatures through this new P2P protocol and the mempool would need to accept and hold transactions that are not valid yet. That is a significant change for no conceivable benefit. The situation in Mimblewimble was different, there aggregation across transactions ("cut-through" if I remember correctly) during relay was part of the protocol explicitly. Here aggregation is within one transaction and happens before broadcast.

[quote="conduition, post:27, topic:2749"]
@fjahr can correct me here, but I believe half and full agg should be done by signers, either interactively (full agg) or non-interactively (half agg). I don't believe relay nodes are expected to do any half-aggregation themselves.

[/quote]

That's correct. Broadcast middleware that aggregates would need the full signatures handed to it out of band, e.g. in PSBT fields, since they are not in the transaction as explained above. At that point it is simply the aggregating party as described in the BIP, not really something that makes sense as a network service.

I did spend some time initially thinking about if allowing for any kind of aggregation by third parties but I couldn't find any significant upsides that would result from this and could justify the additional complexity. And I think this decision works well with what is being discussed here: The best case for a third-party aggregation would be if the BIP341 signatures were not actually protected as an opt-out but could be aggregated despite the signer/wallet not even being aware of CISA. This is prevented with the explicit opt-out rules for these signatures which works well with a potential second reason that motivated adoption of the output type, like the PQC stuff discussed here.

-------------------------

sipa | 2026-09-17 15:02:44 UTC | #30

[quote="conduition, post:27, topic:2749"]
P2TRv2 is easy to use “correctly” but even with correct usage your coins are not necessarily safe. With P2MR, perfectly “correct” usage is harder, but has meaningful impact on security.
[/quote]

Yes, in a vacuous sense, because it is so hard that it'll be impossible to get most users to do it. You cannot expect people to stop reusing addresses, because it doesn't fall within the purview of software that protocol designers and developers control. Address reuse is something humans do, and remains possible as long as addresses exist as shareable strings. Getting rid of that requires migrating to different approaches, like payment protocols. [I tried](https://gist.github.com/sipa/1237788) 15 years ago, in what motivated the [BIP70 payment protocol](https://bitcoinops.org/en/topics/bip70-payment-protocol/) to be developed. It never took off, and was abandoned. Addresses, and their ability to be reused, is so ingrained in how Bitcoin (on-chain) payments work that in my opinion the only realistic way to avoid it is having everything and everyone move to a different layer (like Lightning's BOLT11 invoices / BOLT12 payment codes) where the need for compatibility does not exist. I don't think this is feasible in the timelines people are thinking of for CRQC, and probably needs decades.

Yes, it's possible. But most users won't, and not recognizing that is not responsible design.

(This ignores that just using "correctly" is not enough; the user also has to actually still switch to the PQC path in time, which most users are not particularly well placed for either)

[quote="conduition, post:27, topic:2749"]
if i just use a regular single-signer phone or desktop wallet, all my wallet has to do is (1) not reuse addresses and (2) not transmit my xpubs off-site. With all the light node tech out there now, and AI to speed up implementation, it’s never been easier to manage, and it’ll keep getting easier.
[/quote]

This isn't a software problem; it requires workflow/social changes and reimagining how people use Bitcoin.

[quote="conduition, post:27, topic:2749"]
But OK, maybe for some low-effort wallets, or complex use-cases like hardware wallets and multisig, that stuff will be more in difficult.
[/quote]

They're certainly more complex, but they are very important use cases, used by large amounts of users. And in particular for hardware wallets, by users who are likely not keen to touch their coins.

[quote="conduition, post:27, topic:2749"]
With CISA in play, i feel like we can accept that insecurity as a trade-off in exchange for the better classical performance, and as a hedge against CRQCs maybe never appearing.
[/quote]

I really don't understand this. What is your goal? If you view P2TRv2 as insufficiently secure, why would you want *anyone* to use it, and worse, incentivize it with CISA? If you're okay with the security of P2TRv2+CISA, then none of the worsened security arguments ought to apply, with or without CISA.

[quote="conduition, post:27, topic:2749"]
So the class of users you’re concerned about in this argument seems tiny. You’re talking about users who (1) hold funds on P2TR, and (2) run wallets that aren’t well maintained, and (3) are steadfast opposed to paying a few percent more per TX even in exchange for quantum security. I would guess the pie slice that your argument optimizes for is smaller than a rounding error, and motivating that tiny minority of users doesn’t meaningfully move the dial on maximizing migration for the whole network.
[/quote]

(1) would be users who use P2TR or would be migrating there anyway the next few years, which I expect to be a substantial portion. In terms of users (but maybe not in terms of BTC), I think most are on software/providers (2) that aren't particularly up to date (think exchanges, multi-coin wallets, ...). And (3), don't you think that many users would hesitate if they see a "migrate to PQC wallet? everything will become a bit more expensive once you do"?

My goal isn't motivating, I wish we could but I don't think we can. I want to remove friction that may stand in the way of adoption. Fee increases may be one of them. Another big push, post P2TR, to yet something else, may also be one of them.

[quote="conduition, post:27, topic:2749"]
“No key derivation”? You mean ephemeral, randomly generated PQ keys? That would make wallets unrecoverable from seed phrases. No, we’d need to derive the PQ key from *something* deterministically linked to the user’s seed phrase.

Most obvious would be to derive the static key from the seed phrase directly (no intermediate BIP32 step) using something like HKDF or HMAC.
[/quote]

Sorry, I meant no *per-address* derivation. The actual PQC key would obviously be derived from a hardware-generated or provided seed still.

[quote="conduition, post:27, topic:2749"]
But then, if you can derive one key that way, why not derive many? It’s not hard to do. Boom, we’re already defining a new multi-algo multi-key wallet standard.
[/quote]

Because it requires workflow changes, not just software changes. Large amounts of keys cannot be reliably written on a piece of paper or a metal backup. They may not fit in a QR code. They may not fit on a tiny hardware screen for manual comparison. A push towards "bag of preshared keys" may work in some settings, but there will be many where it just won't. You need to deal with those too.

[quote="conduition, post:27, topic:2749"]
It doesn’t have to be complicated.
[/quote]

Changing how humans do things is the hardest thing.

[quote="conduition, post:27, topic:2749"]
To those against CISA today: would you at least consider putting in an upgrade hook like this so we can activate it on P2TRv2 in a few years if QCs don’t work out?
[/quote]

I don't consider that acceptable. You're proposing an output type that, barring a future consensus change, automatically becomes insecure.

I'm aware that is not practically different from the appearance of a malicious CRQC prior to a tripwire triggering, but there it is an inevitability we're already facing. Adding a guaranteed time-based one just in order to be able to get a neat upgrade hook seems like entirely the wrong trade-off to me.

-------------------------

AntoineP | 2026-09-16 21:36:06 UTC | #32

I understand the appeal of killing two birds with one stone if we are introducing a new output type, but i agree with Pieter that P2TRv2 and CISA pull in opposite directions. Not only in terms of features, but also in terms of expectations. I don't think CRQC-skeptic CISA enthusiasts would accept an expectation that their EC spending path becomes unspendable before CRQCs materialize. If so, this would at best lead to them not adopting it, and at worst would undermine the expectation of an EC disabling.

On the other hand, it may be that the lack of CISA support hinders migration to P2TRv2.  The alternative of the P2TRv2 and CISA soft forks advancing in parallel also presents the possibility that CISA becomes available or gains traction before P2TRv2. It is admittedly more of a stretch, but this scenario could result in misaligned incentives unless P2TRv2 also supports CISA.

However, i am skeptical this scenario would result in a systemic risk, because P2TRv2 targets wallets / service providers different from those likely to adopt CISA. And those wallets / users likely to first adopt latest technologies like CISA are not the primary targets of the P2TRv2 strategy: they are paying attention to developments and are able to move more swiftly if/when CRQC risk increases.

They would however keep using distinguishable output types until then, which may be forever. So an argument for bundling the two would be to avoid this footprint. If Bitcoin users desire CISA, and there is a push to get the vast majority of utxos to use P2TRv2 on the basis of CRQC risk mitigation, it's would be quite the missed opportunity that they be separate output types. That's a lot of if's though.

Regarding the fee savings, i too don't expect the [~5% off](https://delvingbitcoin.org/t/pqc-output-type-discussion/2749/12?u=antoinep) for the [vast majority of users](https://mainnet.observer/charts/inputs-per-transaction/) to have much of an impact on the wallet developers' decision to migrate to a new output type. Of course i agree savings become non-trivial where interactivity is minimised and input count maximised, as in the [example](https://delvingbitcoin.org/t/pqc-output-type-discussion/2749/13?u=antoinep) of an exchange. I don't think this makes much of a difference for P2TRv2: exchanges would migrate to it with or without CISA, because it's already no more expensive and because it would keep them safe if/when CRQC risks materialize.

Regarding the plan, i (unsurprisingly, we've discussed this at length) largely agree with [Pieter's](https://delvingbitcoin.org/t/pqc-output-type-discussion/2749/2?u=antoinep).

I believe Tripwire without miner lockdown is a non-binding constraint and as such does not really provide "teeth" to EC disabling, outside of a psychological effect which may help bootstrap the collective reliance on EC eventually being disabled (which is, in my view, the real "teeth").

I think the major challenge with EC disabling is to prevent it from happening too soon. A premature disabling would undermine the individual (lack of dis)incentives to migrate, and thereby the PQ migration. Miner Lockdown, while it gives the collective of miners the ability to (i believe irrationally) trigger it prematurely, may help in reassuring those stakeholders who might otherwise push for an early disabling out of fear of an unexpected CRQC breakthrough.

I think risk mitigation (P2TRv2 + Tripwire) and full migration (P2MR + eventual EC disabling + Witness style) should be provided in separate deployments. Most of the complexity is concentrated in the latter, which is also the least pressing. It can also be argued that the full migration path should only be made available once we have a higher degree of certainty that CRQCs will become a reality, while the risk mitigation should be provided regardless. We may also learn things from the deployment of P2TRv2, and a couple more years of development in PQ land, that could be applied to the later deployment of P2MR.

The values in the table look correct to me, but i don't understand the inclusion of the orange threat model (:orange_square:). Under these assumptions, why would you ever use the PQ spending path? That would make even today's P2WSH "secure". I don't think that makes sense.

-------------------------

ArmchairCryptologist | 2026-09-17 09:58:01 UTC | #33

[quote="sipa, post:30, topic:2749"]
You cannot expect people to stop reusing addresses, because it doesn’t fall within the purview of software that protocol designers and developers control. Address reuse is something humans do, and remains possible as long as addresses exist as shareable strings.

[/quote]

While you obviously cannot strictly control address reuse in general, there are major use cases where address reuse is perfectly controllable and manageable. Crucially, address reuse is not a problem for properly managed long-term holding addresses, simply because address reuse *per se* does not cause funds to have an exposed public key, only address reuse of an address that has previously been spent from does.

[quote="sipa, post:30, topic:2749"]
I really don’t understand this. What is your goal? If you view P2TRv2 as insufficiently secure, why would you want *anyone* to use it, and worse, incentivize it with CISA?

[/quote]

I think the point here is that P2TR and P2TRv2 are both clearly a regression from a PQ perspective compared to P2WPKH and other address types with hashed keys, until/unless ECC spending is disabled. As such, moving such funds to P2MR rather than P2TRv2 would certainly *feel* less risky to someone who is informed about the potential threat of a CRQC. Whether it would matter in practice to keep those funds safe if significant parts of the coin supply end up getting stolen is a different discussion, of course.

As a bit of an aside, since it's come up I can also briefly elaborate on why P2TR "failed" from my perspective:

* For the "taking payments" use case, it largely comes down to wallets and (especially) exchanges being excruciatingly slow to add support for sending to new address types. While I would love the \~20% savings on consolidation transactions, I *still* see people needing to use legacy P2SH-segwit to make payments, even NINE YEARS after bech32 was introduced. Adding yet another address option to the mix would simply confuse end users who aren't generally crypto-savvy.
* For the "holding funds" use case, P2TR is more expensive for both one-input/two-output and two-input/two-output transactions, loses the inherent PQ resistance of P2WPKH, and has a much smaller anonymity set. It therefore seems like a strict downgrade unless you specifically need tapscript.

-------------------------

fjahr | 2026-09-17 14:50:00 UTC | #34

[quote="AntoineP, post:32, topic:2749"]
I don't think CRQC-skeptic CISA enthusiasts would accept an expectation that their EC spending path becomes unspendable before CRQCs materialize. If so, this would at best lead to them not adopting it, and at worst would undermine the expectation of an EC disabling.

[/quote]

I don't think this is specific to CISA users though. Adoption of P2TRv2 generally hinges on people trusting that the disabling triggers will work as intended, not too early and not too late, and that is the same for every user. If the disabling triggers worked perfectly (only happens magically in the exact moment the first CRQC comes into existence), adopting P2TRv2 should be an absolute no-brainer compared to the other output types discussed here. If people believe they are too risky, P2TRv2 likely won't reach consensus in the first place, with or without CISA. You mention further down that getting the disabling timing/incentives right is the hard part of P2TRv2 as well.

-------------------------

sipa | 2026-09-17 16:08:57 UTC | #35

[quote="AntoineP, post:32, topic:2749"]
The values in the table look correct to me, but i don’t understand the inclusion of the orange threat model (:orange_square:). Under these assumptions, why would you ever use the PQ spending path? That would make even today’s P2WSH “secure”. I don’t think that makes sense.
[/quote]

I personally agree, and think we should treat :red_square: and :orange_square: identical, because their difference only matters under a tenuous condition (no address reuse/pubkey sharing), and then depends on an unknowable hypothetical (CRQCs being slow). But since these conditions are both things have brought up regularly in discussions, I felt it appropriate for completeness to treat them as distinct security assumptions.
[quote="ArmchairCryptologist, post:33, topic:2749"]
While you obviously cannot strictly control address reuse in general, there are major use cases where address reuse is perfectly controllable and manageable. Crucially, address reuse is not a problem for properly managed long-term holding addresses, simply because address reuse *per se* does not cause funds to have an exposed public key, only address reuse of an address that has previously been spent from does.
[/quote]

That's fair. But I also don't think these are the target audience for P2TRv2. If they're properly managed they can migrate in time to a later P2MR output type too.

[quote="ArmchairCryptologist, post:33, topic:2749"]
I think the point here is that P2TR and P2TRv2 are both clearly a regression from a PQ perspective compared to P2WPKH and other address types with hashed keys, until/unless ECC spending is disabled. As such, moving such funds to P2MR rather than P2TRv2 would certainly *feel* less risky to someone who is informed about the potential threat of a CRQC. Whether it would matter in practice to keep those funds safe if significant parts of the coin supply end up getting stolen is a different discussion, of course.
[/quote]

Yes, of course, and I recognize the psychological appeal of an output type that doesn't have conditions attached (which is part of the reason for favoring also adding a later-stage P2MR output type in addition to the long-tail P2TRv2 one).

But my comment here was more meta. Namely, why is it that (to @conduition) whether or not P2TRv2 has acceptable security have anything to do with its price of usage? Why is CISA relevant in this context?

These things should be debated separately. Either the security of P2TRv2 is acceptable to the ecosystem, or not. And maybe adding CISA to it (or to P2MR) is a good idea, or not. But I do not see why they interact. If CISA truly does make P2TRv2 more appealing (which I'm skeptical of), that shouldn't be a reason to let it compromise on your sense of security about it.

[quote="ArmchairCryptologist, post:33, topic:2749"]
As a bit of an aside, since it’s come up I can also briefly elaborate on why P2TR “failed” from my perspective:
[/quote]

Yeah, these are reasonable points.

-------------------------

conduition | 2026-09-18 07:46:46 UTC | #36

[quote="sipa, post:30, topic:2749"]
Yes, in a vacuous sense, because it is so hard that it’ll be impossible to get most users to do it. You cannot expect people to stop reusing addresses, because it doesn’t fall within the purview of software that protocol designers and developers control. Address reuse is something humans do, and remains possible as long as addresses exist as shareable strings. Getting rid of that requires migrating to different approaches, like payment protocols.

...

Yes, it’s possible. But most users won’t, and not recognizing that is not responsible design.
[/quote]

I don't think it's possible to accurately predict what portion of users will or won't have exposed pubkeys on Q-day. You think "most users" will be exposed anyway; I think (with education and smart wallet design) the fraction exposed would be quite small. Neither of us can really prove our arguments on this axis of the debate. All we can say for sure is that P2MR would protect some unknown fraction of coins from long-exposure attacks.

The question is, is that juice worth the squeeze? You think no, because you estimate the protected fraction will be low. I think yes, because I think the protected fraction will be high. Without evidence I'm not sure how we can resolve this question.

[quote="sipa, post:30, topic:2749"]
This isn’t a software problem; it requires workflow/social changes and reimagining how people use Bitcoin.
[/quote]

First, workflow/social changes will be needed either way. If Q-day happens, it'd be a complete paradigm shift in the world of cryptography. Drop-in replacements for existing workflows do not yet exist, so we can't afford to shy away from changing workflows.

Second, this is a software problem. There are ways to do almost everything we'd need to, they'd just require some (reasonable) compromises. 

Examples:

- Wallets don't give out xpubs freely anymore, they only offer addresses. 
- Wallets warn users about coins sitting on addresses whose EC keys are exposed.
- QR codes can be animated to store more data. Cashu uses this technique today to transfer many kilobytes of proof data across a visual channel. Or a static QR code can encode a URI to load E2EE data blobs from an untrusted server.
- Short-term multisigs can use musig/FROST as they do today, as long as the keys are retired before Q-day.
- Long-term multisigs between untrusted parties can use hashed keys in script. E.g. `OP_DUP OP_SHA256 <H(pk_1)> OP_EQUALVERIFY OP_CHECKSIGVERIFY ... OP_DUP OP_SHA256 <H(pk_n)> OP_EQUALVERIFY OP_CHECKSIG`


If one _really needs_ full EC functionality and is OK with accepting some short-term risk, they can expose their EC pubkeys to do whatever it is they need to do, as long as they move the coins to a fresh secure address before Q-day. But honestly in some cases like silent payments, it may be better to just abandon the feature due to [the unavoidable risks involved](https://conduition.io/cryptography/hndl-silent-payments/).

And if devs or users screw any of this up, it's still not the end of the world, because the EC disabling fork may happen in time to save everyone. 

[quote="sipa, post:30, topic:2749"]
They’re certainly more complex, but they are very important use cases, used by large amounts of users. And in particular for hardware wallets, by users who are likely not keen to touch their coins.
[/quote]

i think PQ hardware wallet security under P2MR is completely doable. A bit harder than today yes, and with a slightly different thread model: If you are using a hardware wallet to spend via EC, you have to assume either (1) the host device is not controlled by a quantum adversary, or (2) the EC disable fork happens before the host device has a chance to collude with a quantum adversary. Still, completely surmountable, and better than P2TRv2.

[quote="sipa, post:30, topic:2749"]
I really don’t understand this. What is your goal? If you view P2TRv2 as insufficiently secure, why would you want anyone to use it, and worse, incentivize it with CISA? If you’re okay with the security of P2TRv2+CISA, then none of the worsened security arguments ought to apply, with or without CISA.
[/quote]

My goal is for Bitcoin and its users to survive Q-day with as little technical and economic damage as possible.

I believe CISA's efficiency would significantly help move the needle on migration to a PQC-enabled address type, while also making the address type easier to argue in consensus by pleasing PQ bulls & bears simultaneously. I figured you guys would actually be all over CISA as it effectively provides a pre-written vehicle for P2TRv2 - just add PQC and a tripwire. Clearly i was wrong :joy:

I don't necessarily view P2TRv2 as "insufficiently secure" as an absolute. I believe that the benefits of P2TRv2 compared to P2MR (drop-in compat, 8vb efficiency gain) are negligible compared to the existential risk of all the P2TRv2 coins being exposed on Q-day. CISA changed that calculus for me, by offering _way_ better classical efficiency, blowing P2MR out of the water, which gives a new political factor that neither P2TRv2 or P2MR has: **it can please PQ-skeptics**, which is the class of user i am most worried about, second only to offline users who will need rescue protocols to reclaim their coins.

I'm by no means happy with encouraging migration to a PQ-unsafe address format. My stance is still that P2MR is the only truly post-quantum address format. P2MR would be needed too, to cover users with higher risk profiles like big institutions or HNWIs. But life is full of little compromises, and I figured this would be the perfect compromise in the interim to please all parties, as a first step on a larger migration path. Perhaps I was wrong.

[quote="sipa, post:30, topic:2749"]
(1) would be users who use P2TR or would be migrating there anyway the next few years, which I expect to be a substantial portion. In terms of users (but maybe not in terms of BTC), I think most are on software/providers (2) that aren’t particularly up to date (think exchanges, multi-coin wallets, …). And (3), don’t you think that many users would hesitate if they see a “migrate to PQC wallet? everything will become a bit more expensive once you do”?
[/quote]

Based on P2TR usage rates over time (in terms of either UTXO count, or BTC volume), it doesn't seem like (1) is very large. I don't know of a way to accurately predict what fraction of users are "migrating there anyway" so i can't speak to that.  

Re (2): Yes I agree that most users are using outdated software, but my point is that the venn diagram overlap between "slow-moving outdated software" and "P2TR enabled software" is slim, and that slim minority is who P2TRv2 optimizes for. Even if the "P2TR" and "outdated walet" sets of UTXOs are independently large, their intersection isn't.

I do believe that a fraction of users will refuse a migration, but not because of fees. Procrastinators are probably either (a) offline or don't update their software, and so never see any pop-up at all, or (b) quantum-skeptics who would refuse to migrate to P2TRv2 just as well as to P2MR, or (c) lazy/indifferent: The efficiency gap between P2MR and P2TRv2 is tiny compared to the absolute cost (tens of thousands of sats in some cases), privacy impact, and most of all _inconvenience_ of moving one's **entire UTXO stack** to a new fresh wallet. Of all the factors weighing on a user's mind, an 8vb/input fee to spend _after_ migration seems small potatoes. 

Sidenote: the same argument applies to CISA as well: The savings from CISA may not easily outpace the economic or practical cost of migration. But CISA's savings compared to P2TRv2 or P2MR are are *much* larger even in absolute terms, and would recoup the up-front migration cost much quicker than plain P2TRv2 could.

[quote="sipa, post:30, topic:2749"]
Sorry, I meant no per-address derivation. The actual PQC key would obviously be derived from a hardware-generated or provided seed still.
[/quote]

:+1:


[quote="sipa, post:30, topic:2749"]
Because it requires workflow changes, not just software changes. Large amounts of keys cannot be reliably written on a piece of paper or a metal backup. They may not fit in a QR code. They may not fit on a tiny hardware screen for manual comparison. A push towards “bag of preshared keys” may work in some settings, but there will be many where it just won’t. You need to deal with those too.
[/quote]


Have you had a chance to read [my proposal for hash-based xpubs here](https://groups.google.com/g/bitcoindev/c/5tLKm8RsrZ0/m/WE-R3z85AAAJ)? 

I think we may be picturing the same thing here in slightly different ways.

[quote="sipa, post:30, topic:2749"]
I don’t consider that acceptable. You’re proposing an output type that, barring a future consensus change, automatically becomes insecure.

I’m aware that is not practically different from the appearance of a malicious CRQC prior to a tripwire triggering, but there it is an inevitability we’re already facing. Adding a guaranteed time-based one just in order to be able to get a neat upgrade hook seems like entirely the wrong trade-off to me.
[/quote]

An upgrade hook's deadline is *significantly* different from the Q-day tripwire situation. Q-day is unpredictable and requires proactive migration before it. An upgrade hook's deadline is fixed, certain, can be deferred at will, and requires no migration (provided the upgrade is completed or deferred in time).

[quote="AntoineP, post:32, topic:2749"]
I don’t think CRQC-skeptic CISA enthusiasts would accept an expectation that their EC spending path becomes unspendable before CRQCs materialize.
[/quote]

@fjahr is on the money here. I can and have used this argument against P2TRv2. If a user is skeptical of QC, why would she use P2TRv2 at all? Or P2MR? Both are strictly worse than existing formats, in a purely classical context. With CISA, at least some of these users have reason to migrate, and maybe some will even be foresighted enough to actually use a PQC leaf script.

The only way to incentivize PQ skeptics to use PQC is to make PQC more scalable than ECC, which is why i opened [this thread](https://delvingbitcoin.org/t/block-wide-signature-aggregation-via-snarks/2875).

[quote="AntoineP, post:32, topic:2749"]
However, i am skeptical this scenario would result in a systemic risk, because P2TRv2 targets wallets / service providers different from those likely to adopt CISA. And those wallets / users likely to first adopt latest technologies like CISA are not the primary targets of the P2TRv2 strategy: they are paying attention to developments and are able to move more swiftly if/when CRQC risk increases.
[/quote]

Are you picturing CISA being deployed without PQC support? If P2TRv2 has PQC support via a new opcode or tapleaf version, CISA would inherit the same. 

Or are you imagining CISA without an EC-disable expectation/tripwire? i think that is unlikely. Why would it be acceptable to deploy P2TRv2 with a tripwire, but not CISA? It seems a bit odd to me, to assume that because output type X is more "fancy" than output type Y, its users should have better adaptive security or agility and therefore don't require this critical safety belt that output type Y has, and then bake that perspective into consensus.

[quote="AntoineP, post:32, topic:2749"]
I think risk mitigation (P2TRv2 + Tripwire) and full migration (P2MR + eventual EC disabling + Witness style) should be provided in separate deployments. Most of the complexity is concentrated in the latter, which is also the least pressing. It can also be argued that the full migration path should only be made available once we have a higher degree of certainty that CRQCs will become a reality, while the risk mitigation should be provided regardless. We may also learn things from the deployment of P2TRv2, and a couple more years of development in PQ land, that could be applied to the later deployment of P2MR.
[/quote]

I think we all seem to agree on a rough shape for the migration plan (yay!): first step should be simple and designed for mitigating risk and not necessarily for long-term usability; Second step should be scalable and thorough and usable, possibly using more complex cryptography developed in the intervening period. We just disagree on the specifics of what should go into each stage of the migration. 

I'm still partial to P2MR (and/or CISA) + tripwire with a rudimentary hash-based PQC spending path as the first stage. Second stage should be a new discount (aka "witness styles") and/or SNARKs, or sufficiently advanced and efficient native PQC.

-------------------------

sipa | 2026-09-21 22:19:01 UTC | #37

[quote="conduition, post:36, topic:2749"]
I think (with education and smart wallet design) the fraction exposed would be quite small.
[/quote]

It's a complicated argument to bring through education, and wallet design only has a small ability to influence behavior: never showing the same address twice (which has been a best practice since 2009...). Beyond that, it could prompt the user "only hand this address out to one party and tell them not to use it more than once!". But most users don't read, and even if they do it may backfire: people might refuse to upgrade "because those new addresses can't be used more than once", if the more nuanced point (that other/existing addresses are also subject to it) isn't made across. 

Address reuse is entrenched, you need people to change behavior, and to do so, you need to provide a better workflow than the existing one (or make the existing one hard/impossible). You won't, and without it I think it is very naive to think that documentation and education will make a dent here. You can even barely affect design decisions wallet and infrastructure authors make.

As for the bigger point of exposed fraction, address reuse is just one aspect. Any design that relies on sharing public keys or xpubs (with unhardened derivation) will need to change too. For some of those (but possibly a minority), that will be harder than changing address reuse practices even.

And of course, this distinction between P2MR and P2TRv2 only matters in cases where users are actually capable of independently deciding when to stop using ECC spend paths at the right time. If they don't, there is no difference. You may say that their wallets can make that decision for them, but that's not particularly far from requiring ecosystem agreement (users might leave wallets that decide before "everyone else" does so), at which point ecosystem-scale disabling (lockdown, separate consensus change, or even tripwire if CRQC is cooperative) may also remove the distinction between them. And all of that is conditional on the whole system not imploding over CRQC FUD before then still.

I think the distinction between the two (ignoring the possibility of a combination) is largely psychological. Perhaps that is on itself a good reason if it would affect adoption, I don't know.

[quote="conduition, post:36, topic:2749"]
Without evidence I’m not sure how we can resolve this question.
[/quote]

I believe my experience can be helpful here. But yes, ultimately we may need to agree to disagree.

[quote="conduition, post:36, topic:2749"]
Drop-in replacements for existing workflows do not yet exist, so we can’t afford to shy away from changing workflows.
[/quote]

I disagree. It's essential to minimize the need to change workflows, because that will hinder adoption even more than the technical changes themselves. That doesn't mean we shouldn't work on new more PQC-compatible ones, but you can't rely on changes happening prior to Q-day.

There may be situations where significant changes are inevitable, but for almost all use cases I can think of, they're pretty small, as I pointed out earlier:

[quote="sipa, post:22, topic:2749"]
I imagine completely static per-wallet PQC keys, with no key derivation. Wallet descriptors move to store xpubs + static stateless PQC pubkeys or pubkey hashes (one per wallet/user/device), which is compatible with all of today’s use cases I can imagine.
[/quote]

Key reuse, sharing xpubs, compact descriptors, ... all remain fine (descriptors would store xpubs for ECC + static PQC keys). Software changes are needed, but users don't need to change anything about their ways of interacting with it and with each other. It relies on timely ECC disabling, but as you know, I believe in practice most things do anyway.

[quote="conduition, post:36, topic:2749"]
* Wallets don’t give out xpubs freely anymore, they only offer addresses.
[/quote]

How will you register a hardware wallet? Coordinate a multisig wallet? Those are the reasons for exposing xpubs. You need alternatives for these, and those require workflow changes. The user needs to do things differently; it's not simply a software change.

[quote="conduition, post:36, topic:2749"]
And if devs or users screw any of this up, it’s still not the end of the world, because the EC disabling fork may happen in time to save everyone.
[/quote]

Users and devs *will* screw this up, for all the reasons above and more. I think we're much better off not wasting time trying to get everyone to change their ways, only to end up still relying on ECC disabling anyway.

This is perhaps the biggest vision difference between P2MR and P2TRv2 proponents. To me, we cannot rely on the ecosystem making the workflow changes needed for a security difference between the two to appear. We're better off designing things that are to the extent possible drop-in replacements instead, for everyone, including P2TR users and prospective ones, to avoid resistance in upgrading.

[quote="conduition, post:36, topic:2749"]
(1) the host device is not controlled by a quantum adversary,
[/quote]

~~I'm not sure about how valuable that is as a security model. If an adversarial CRQC exists, and an attacker that breaks into your software wallet, why wouldn't they conspire and split the gains? And if no adversarial CRQC exists, none of this matters, and if you don't worry about an attacker breaking into your software wallet, why are you using a hardware wallet / signing device?~~

~~Of course, this may not be economical if the CRQC running costs are high per key. But this applies equally to setups without hardware wallet.~~

EDIT: scratch that. If you assume a lower bound on BTC amount exposed on a key exists below which CRQCs are not economical, and your hardware wallet controls less than that, it is not inconsistent to assume the software wallet attack won't collude with the CRQC, as the HWW is still interesting to protect against classical attackers.

[quote="conduition, post:36, topic:2749"]
I figured you guys would actually be all over CISA as it effectively provides a pre-written vehicle for P2TRv2 - just add PQC and a tripwire. Clearly i was wrong :joy:
[/quote]

Yeah, I understand. My perspective is really that we need to minimize change, as we can't rely on economic incentives to matter in the short-to-medium term. They might, if persistent and significant mempool congestion reappears, but I don't think that's likely enough to rely on in the timeframe we need it.

[quote="conduition, post:36, topic:2749"]
I believe that the benefits of P2TRv2 compared to P2MR (drop-in compat, 8vb efficiency gain) are negligible compared to the existential risk of all the P2TRv2 coins being exposed on Q-day.
[/quote]

But is it negligible compared to *the difference* in existential risk from exposure between P2TRv2 and P2MR? To me these are nearly identical, so any reduction in friction in adoption is a gain.

[quote="conduition, post:36, topic:2749"]
easier to argue in consensus by pleasing PQ bulls & bears simultaneously
[/quote]
[quote="conduition, post:36, topic:2749"]
which gives a new political factor that neither P2TRv2 or P2MR has: **it can please PQ-skeptics**, which is the class of user i am most worried about
[/quote]

I think the mixed messaging makes it worse in this respect. Is it an attempt at making PQC secure, then why is it adding an optimization that increases reliance on ECC? Is it an efficiency improvement that sneaks in a PQC upgrade, then aren't you worried about people using it without PQC path, undermining the planned ECC disabling plan?

Also, and perhaps I haven't highlighted this enough before: I consider the focus on reducing byte size an artifact of the weight formula established by SegWit. This made sense in the past (i.e., with Taproot) as introducing new witnesses with new discounts would be a difficult upgrade (far harder than an initial P2MR or P2TRv2, probably even with CISA included). But in the longer term, I think a post-CRQC world will demand it anyway, and if we embrace that, most of the advantages of CISA (at least halfagg) can be had with just a better formula that accounts for batch validation costs. This makes it also less appealing to me to stack it in with P2TRv2.

[quote="conduition, post:36, topic:2749"]
My stance is still that P2MR is the only truly post-quantum address format.
[/quote]

I really wish you would stop saying that. It's unambiguously stronger in this regard, but it comes with so many conditions that's very misleading to think of it as "truly quantum-resistant": it needs users capable of deciding when CRQCs might exist, curated workflows that avoid exposing public keys, lack of address reuse, and even Bitcoin as a whole surviving for it all to make a difference.

[quote="conduition, post:36, topic:2749"]
Re (2): Yes I agree that most users are using outdated software, but my point is that the venn diagram overlap between “slow-moving outdated software” and “P2TR enabled software” is slim, and that slim minority is who P2TRv2 optimizes for. Even if the “P2TR” and “outdated walet” sets of UTXOs are independently large, their intersection isn’t.
[/quote]

You're right, and it's wrong for me to focus on the long tail of slow-moving software for this part of my argument. They matter of course, and I think the existing availability of tooling/libraries around P2TR probably makes P2TRv2 probably very slightly easier to adopt for them than P2MR. However, my "increasing fees may turn away users" argument does not apply to those who are are on pre-P2TR output types still.

That said, the new output type(s) we are designing here is/are for *everyone*. Having (just) P2MR as PQC upgrade path is asking the ecosystem that adopted P2TR as a softfork, its users and prospective users, to choose between P2TR's advantages and PQC. I think that's a controversial choice.

[quote="conduition, post:36, topic:2749"]
Have you had a chance to read [my proposal for hash-based xpubs here](https://groups.google.com/g/bitcoindev/c/5tLKm8RsrZ0/m/WE-R3z85AAAJ)?

I think we may be picturing the same thing here in slightly different ways.
[/quote]

I hadn't, but it looks similar in broad lines. I'm imagining having the PQC pubkey be added at the [output descriptor](https://github.com/bitcoin/bips/blob/9cf75150d27c4e735ddde933a92d00bf083a18d4/bip-0380.mediawiki) level rather than the xpub, as it's composable (e.g. MuSig in the internal key across xpubs, and a recovery path with multisig over the PQC pubkeys), but for single-party cases it looks equivalent. So you'd have `trv2(XPUB/.../*,[shrincs(PQCKEY)])` instead of `tr(XPUB/.../*)` now.

-------------------------

conduition | 2026-09-30 17:56:05 UTC | #38

[quote="sipa, post:37, topic:2749"]
It’s a complicated argument to bring through education, and wallet design only has a small ability to influence behavior: never showing the same address twice (which has been a best practice since 2009…). Beyond that, it could prompt the user “only hand this address out to one party and tell them not to use it more than once!”. But most users don’t read, and even if they do it may backfire: people might refuse to upgrade “because those new addresses can’t be used more than once”, if the more nuanced point (that other/existing addresses are also subject to it) isn’t made across.
[/quote]

That is fair, perhaps I should have less optimism in this than I do. However, even with today's usage, we still have roughly 2/3 of the coin supply protected by a hash ([source](https://bitcoin-risq-list.projecteleven.com/metrics)). This historical precedent is why i think that, even without any effort to change wallet or user behavior, the fraction of P2MR coins that'd be covered by a hash on Q-day will still be significant and meaningful. If education makes an additional impact, even better.

Do you believe that people will reuse P2MR addresses more frequently than they reuse legacy addresses today?

[quote="sipa, post:37, topic:2749"]
As for the bigger point of exposed fraction, address reuse is just one aspect. Any design that relies on sharing public keys or xpubs (with unhardened derivation) will need to change too. For some of those (but possibly a minority), that will be harder than changing address reuse practices even.
[/quote]

I will point out that pubkeys exposed off-chain are significantly higher-hanging fruit for a CRQC. The attackers would have to collude with the holders of these pubkeys (e.g. wallets API providers, multisig participants, etc), of which only a fraction will be reachable, of which only a fraction will still _have_ the pubkeys by Q-day, and only a fraction of those will be _willing_ to defraud their peers/customers. 

For a CRQC, the first prio will be keys exposed on-chain because of the comparative ease of target collection. Having fewer and harder targets even makes building a CRQC to attack Bitcoin less attractive to potential investors. 

This is why i feel having an output type design that reduces on-chain key exposure in the lead-up to Q-day is a very critical step, even if it's not perfect.

I agree with you that the challenges in preventing address reuse or off-chain EC pubkey exposure makes P2MR less attractive than it would otherwise be, with all else being equal, compared to P2TRv2. Yet, i still think that there is value in at least _having some ability_ to keep coins secure entirely independent of the EC disable fork's timing, and that value is measured on a completely different scale than the benefits of P2TRv2.

[quote="sipa, post:37, topic:2749"]
And of course, this distinction between P2MR and P2TRv2 only matters in cases where users are actually capable of independently deciding when to stop using ECC spend paths at the right time. If they don’t, there is no difference. You may say that their wallets can make that decision for them, but that’s not particularly far from requiring ecosystem agreement (users might leave wallets that decide before “everyone else” does so), at which point ecosystem-scale disabling (lockdown, separate consensus change, or even tripwire if CRQC is cooperative) may also remove the distinction between them.
[/quote]

That's a reasonable perspective. if the entire ecosystem of users and wallets are able to independently, organically recognize "hey, it's too risky for me to use EC anymore", then we might as well use that joint willpower to activate tripwire/miner lockdown. 

However, this assumes that the transacting users subject to this argument are online and transacting **at Q-day time,** and therefore that they _need_ to make that decision at all.

Typically the majority of bitcoins lay dormant, often for years at a time. So really the question a P2MR user must answer is not "Is today Q-day?" (which is the consensus-level question that tripwire and miner-lockdown must address, continuously and repeatedly); The question a P2MR user (or their wallet) must answer _prior to transacting_ is "Has Q-day happened since I was last online?" That is a much easier question to answer: Tripwire, miner lockdown, and independent wallet providers can all make a significant impact protecting uninformed users in this capacity. 

Reliably answering the latter (retrospective) question is not necessarily equivalent to reliably answering the former (reactive) question.

Of course, my argument here applies to mainly cold-wallet users, not to active transacting users like Lightning nodes, exchanges, bridges, and other hot wallet use cases. For them, they absolutely need to be able to identify quickly when Q-day has happened.

[quote="sipa, post:37, topic:2749"]
How will you register a hardware wallet? Coordinate a multisig wallet? Those are the reasons for exposing xpubs.
[/quote]

Sharing a large batch of addresses with the host computer suffices for a hardware wallet.  

Long-term high-security multisig wallets can use scripts that hide EC public keys behind hashes. If addresses within a multi-address multisig wallet must be unlinkable, batches of such addresses can be constructed by sharing PK hashes up-front at setup time. If the multisig is short-lived (i.e. if it will likely be emptied before Q-day), then sharing EC keys between participants is totally fine and you can even reuse today's code. 

One may worry that in such a protocol, bandwidth and storage requirements for HWWs and multisigs scale linearly with the number of addresses. But the linear scaling rate is still totally manageable: to store a million addresses from a HWW (far more than anyone ever uses), a host computer only needs to store about 33 megabytes of hashes. In a 3-party multisig with 1 million addresses, each party would need to store 66 megabytes of hashes. 

These changes would be slightly less performant than today's options, but totally doable with no meaningful change in user-level workflows.

[quote="sipa, post:37, topic:2749"]
Users and devs *will* screw this up, for all the reasons above and more. I think we’re much better off not wasting time trying to get everyone to change their ways, only to end up still relying on ECC disabling anyway.

This is perhaps the biggest vision difference between P2MR and P2TRv2 proponents. To me, we cannot rely on the ecosystem making the workflow changes needed for a security difference between the two to appear. We’re better off designing things that are to the extent possible drop-in replacements instead, for everyone, including P2TR users and prospective ones, to avoid resistance in upgrading.
[/quote]

You have a good point there, and it rewinds us back to the key question we keep returning to: "what good will P2MR actually do, relative to P2TRv2?" Not what "can" it do, but what "will" it do.

Ultimately i think that's an unanswerable hypothetical. We've both made clear our opinions on this question, but as mentioned earlier, there is no hard way to prove either take is correct. Maybe neither of them are. Maybe _nobody_ will migrate to either, so there is no difference at all.

What I _can_ say for certain though, and I hope we can agree on this, is that having P2MR as an option for users reduces the harm in all potential outcomes, even in scenarios where barely anyone uses it properly. I.e. The fraction of people effectively protected by P2MR is non-zero. Even if you were to assume the worst-case scenario - every EC key used in P2MR is instantly uploaded to a public database as soon as its address receives a coin - the purely psychological benefit of offering a PQ output type that _can_ be used securely (in theory) is meaningful, WRT to encouraging PQC adoption.

I don't think pushing workflow changes is super important to this question. That's not the problem that we need to solve today at this early stage. The problem is designing a system that _enables workflows to be secure in the future._ In this capacity, P2MR does everything P2TRv2 does, and some extra on top. Even if those workflow changes are challenging, unlikely to be used, etc, none of them are outright dangerous, so having them around as an option benefits everyone.

[quote="sipa, post:37, topic:2749"]
I think the mixed messaging makes it worse in this respect. Is it an attempt at making PQC secure, then why is it adding an optimization that increases reliance on ECC? Is it an efficiency improvement that sneaks in a PQC upgrade, then aren’t you worried about people using it without PQC path, undermining the planned ECC disabling plan?
[/quote]

To answer your question directly, my answer would be "because we don't even know yet whether Q-day is really going to happen, so it makes sense to hedge our bets." If Q-day never happens, we'd be glad to have CISA. If it does happen, we'll be _very_ glad we have PQC.

[quote="sipa, post:37, topic:2749"]
Also, and perhaps I haven’t highlighted this enough before: I consider the focus on reducing byte size an artifact of the weight formula established by SegWit. This made sense in the past (i.e., with Taproot) as introducing new witnesses with new discounts would be a difficult upgrade (far harder than an initial P2MR or P2TRv2, probably even with CISA included). But in the longer term, I think a post-CRQC world will demand it anyway, and if we embrace that, most of the advantages of CISA (at least halfagg) can be had with just a better formula that accounts for batch validation costs. This makes it also less appealing to me to stack it in with P2TRv2.
[/quote]

That's fair, and i'm on board with updating the weight system if we end up needing to. Heck, i'm on board with far more invasive changes like SNARKs, with the aim of keeping blocks physically smaller as well. But if we are trying to work within the bounds of what we have today for a short-term upgrade, CISA offers the clearest path to an address type that is cheaper to use than taproot, without the complexities and controversies of new discounts applied to EC signatures. Plus it's already written, and has other clear benefits to the network beyond fee cost (e.g. verifier performance).

Could you clarify what you mean when you say we could get CISA-like advantages after Q-day? Is there some (non-SNARK) batch verification mechanism of hash-based or other PQ signatures that you are referencing? i know of no such technology.

[quote="sipa, post:37, topic:2749"]
I really wish you would stop saying that. It’s unambiguously stronger in this regard, but it comes with so many conditions that’s very misleading to think of it as “truly quantum-resistant”: it needs users capable of deciding when CRQCs might exist, curated workflows that avoid exposing public keys, lack of address reuse, and even Bitcoin as a whole surviving for it all to make a difference.
[/quote]

I suppose it's mainly a question of definitions, but my view is that the output type and spending mechanism are distinct components. You can use a PQ-safe output type (P2MR) with a PQ-vulnerable spending mechanism (ECC). Or you can use a PQ-vulnerable output type (P2TRv2) with a PQ-safe spending mechanism (e.g. SHRINCS). If either is vulnerable, the construction as a whole is vulnerable.

I think of these as separate concepts but I recognize your point that some lay users may not understand the subtleties at play, and may just think of an address as being either PQ safe or not. So going forward i'll try to qualify that statement more, regarding the additional need for PQC, or workflow changes. E.g. "P2MR is the only address format which, in concert with PQC and EC risk management, allows us to construct fully PQ-secure wallets." 

[quote="sipa, post:37, topic:2749"]
I believe my experience can be helpful here. But yes, ultimately we may need to agree to disagree.
[/quote]

I'll be the first to admit you're vastly more experienced than I am in this domain, and so your predictions are far more likely to be right than mine, but really i think the possibility that we're both totally wrong is huge. We're both facing this superproblem and I don't think either of us alone can adequately model the vast array of interacting complexities at play just inside our little brains.

The way to cover every scenario (i.e. to agree to disagree) is to deploy both output types simultaneously, which you've suggested previously, and let users decide what is more important to them: covering their EC keys with hashes, vs efficiency. 

If I am right in my belief that devs/users value definitive security over efficiency/convenience, then coins will flow to P2MR. If i'm wrong, and coins distribute more evenly among P2TRv2/P2MR, then oh well, at least we're no worse off in terms of security than if we had deployed only P2TRv2. 

To me it seems like your argument thankfully doesn't preclude deploying P2MR in tandem? P2TRv2 is still as secure and efficient and convenient as it would be if P2MR were not deployed at all. P2MR doesn't necessarily need to be deployed along with scaling tech (e.g. witness styles, SNARKs, FancySig), as those could easily be added later with new leaf versions, or by making use of the anyone-can-spend depth-zero leaf.

This seems like the only remaining half-decent compromise i know of, given that the other middle-grounds (CISA and P2TRH) seem unacceptable to you guys. What do you think?

-------------------------

AntoineP | 2026-10-01 10:19:15 UTC | #39

[quote="fjahr, post:34, topic:2749"]
I don’t think this is specific to CISA users though. Adoption of P2TRv2 generally hinges on people trusting that the disabling triggers will work as intended [...] If people believe they are too risky, P2TRv2 likely won’t reach consensus in the first place, with or without CISA.
[/quote]

I strongly disagree with that. The credibility of EC disabling is self-reinforcing: the more people rely on it, the higher the guarantee it will happen. But there are design choices we can make that would impact its credibility, and disrupt this dynamic. One such design choice would be to encourage using the migration output type for a reason different from getting access to a PQ signing algorithm, because it would likely result in wallets or services being deployed that use the new feature but do not bother including a PQ spending path.

As you said yourselves:

[quote="fjahr, post:16, topic:2749"]
P2TRv2 + PQC + CISA could be implemented and used without CISA (only use plain BIP341 opted-out) or without PQC (not implementing the required paths).
[/quote]
[quote="conduition, post:36, topic:2749"]
@fjahr is on the money here. [...] With CISA, at least some of these users have reason to migrate, and maybe some will even be foresighted enough to actually use a PQC leaf script.
[/quote]

This would substantially increase the probability of making EC disabling in P2TRv2 confiscatory, and therefore controversial, which could ultimately discredit the migration.

Of course, Miner Lockdown[^1] improves the situation here. But the disabling remains nonetheless a future soft fork, that future users need to accept, and i believe we should not risk anything that could credibly compromise it.

[quote="conduition, post:36, topic:2749"]
I can and have used this argument against P2TRv2. If a user is skeptical of QC, why would she use P2TRv2 at all? Or P2MR? Both are strictly worse than existing formats, in a purely classical context.
[/quote]

P2TRv2 addresses the long tail of Bitcoin users who don't even know what output type they are currently using. The way i see it, and i've seen advocated, the persons to be convinced would be developers of "mainstream" wallets.

They would start defaulting to P2TRv2 addresses, because it does not lose their users any functionality but hedges against a possible future in which CRQCs become a reality. Users would seamlessly start using P2TRv2 addresses (maybe only for change at first --see below), progressively migrating over the next decade (hopefully sooner for most of them).

It would be seamless because the emergency static PQ key can be derived directly from their existing mnemonics, and because there would be no additional gotchas compared to their current usage (such as syncing chain state through another mean than sharing their xpub with the wallet provider, or some EC pubkey-based functionality becoming unavailable).

I also think the biggest sources of friction here would actually be more mundane than what's been discussed so far in this thread, such as a new address type throwing off users[^2] or bech32m being [incompatible](https://whentaproot.org/) with some services they currently use.

[quote="sipa, post:37, topic:2749"]
[quote="conduition, post:36, topic:2749"]
Without evidence I’m not sure how we can resolve this question.

[/quote]

I believe my experience can be helpful here. But yes, ultimately we may need to agree to disagree.
[/quote]

I disagree to disagree!

@conduition i believe this is an important one, which goes to the heart of our disagreement. It is true that the fraction of coins P2MR would ultimately protect is unknown to all of us. I believe it is wrong to conclude that we just can't resolve the question.

Your position hinges on an extraordinary preemptive change of behaviour from Bitcoin users, at scale. I don't think it's correct to hold the opposite view to the same standard of evidence. On the contrary, it should be the default position unless we have strong reason to believe such a change will materialize.

But of course, *a* change needs to materialize for Bitcoin to survive a credible enough CRQC threat, and we only have a limited set of options available to us. So the broader question really is whether the set of conditions necessary for a P2MR-based migration to succeed is more reasonable than the set of conditions necessary for a P2TRv2-based migration to succeed[^3].

Both options require the vast majority of users eventually migrating to it, so we can drop that from the equation. In the event that the vast majority of Bitcoin users migrated to P2TRv2 and the CRQC threat materialized, it's almost inconceivable that EC disabling would not go through: virtually all economic actors who form the consensus rules of the system directly would depend on it. By contrast, it seems extremely unlikely that the vast majority of users would have never reused an address, never shared their xpub to other parties, or an online server to sync their wallet state, or used any other feature which otherwise assumes public keys are public.

It's pretty clear to me an EC disabling in the migration output type will be necessary if we want to have any realistic chance at mitigating CRQC risks, but you may point out that such a disabling needs not be tied to P2TRv2 specifically. As we've discussed before, P2MR+EC disabling is also a possibility. It's then tempting to see it as "the best of both worlds", but i think that would be wrong.

I think P2MR+EC is inferior to P2TR+EC because it incentivizes[^4] using the migration output type for purposes different from getting access to a PQ signature scheme (as per my argument at the beginning of this post), as well as preemptively breaks from the Taproot incentive structure (which i see as a major achievement in the past decade of protocol development). Additionally, it is also 10% to 15% more expensive to use.

Both issues could be addressed with witness types, as outlined in the second step of Pieter's suggested plan. But that would be a much larger change, which i expect to also be more controversial. This better fits a later step, only happening if/after the CRQC threat becomes more credible, than a first, simple, non-controversial step meant to be available as soon as possible. But more importantly, there are just unnecessary, nice-to-not-have downsides, since an EC disabling would be necessary anyways.

I think there is also an argument for preferring P2MR+EC disabling. Since there is no objectively defined threshold for the number of users that need to be migrated, an increasingly credible CRQC threat could lead large P2TRv2 holders to push for early EC disabling. That could compromise the migration by turning P2TRv2 into P2QR too soon[^3]. The psychological effect of hashing keys onchain before spending time may help avoid this situation. However, i don't think this argument trumps the other ones above, and i still favour P2TRv2 as the first step of the migration.


[^1]: Unlike, in my opinion, vanilla Tripwire which necessarily disables EC too late, and therefore can have at most a psychological effect. (Which may be sufficient, but is categorically different from the effect of a miner-coordinated disablement that is actually reachable in non-failure scenarios.)
[^2]: Note Exodus [reverted](https://www.exodus.com/support/en/articles/10408929-how-do-i-enable-multiple-addresses) their [change to stop reusing addresses](https://youtu.be/rJb6DfG_TSU?t=38) by default, because it confused their users (presumably coming from Eth cryptoland).
[^3]: I'm assuming we've ruled out an immediate full migration (P2QR like) as an alternative, on the basis that not enough users would preemptively migrate to a far more burdensome output type to salvage the system.
[^4]: For all but [depth 0 scripts](https://github.com/bitcoin/bips/pull/2198), which i admittedly expect would have been the most common source of misuse.

-------------------------

conduition | 2026-10-02 17:01:25 UTC | #40

[quote="AntoineP, post:39, topic:2749"]
The credibility of EC disabling is self-reinforcing: the more people rely on it, the higher the guarantee it will happen. But there are design choices we can make that would impact its credibility, and disrupt this dynamic. One such design choice would be to encourage using the migration output type for a reason different from getting access to a PQ signing algorithm, because it would likely result in wallets or services being deployed that use the new feature but do not bother including a PQ spending path.
[/quote]

Yes, you're right: If people choose to misuse a new output type by not adding a PQ-safe spending condition, their money could well be confiscated by EC disabling. 

The same could happen with P2MR, or with P2TRv2. There will always be a practical incentive for wallets to switch to a new output type without adding PQC: appearances, marketing, etc. They can say "Look at us, we're quantum secure!" without actually putting in the work to add PQC up front. Adding PQC is always disincentivized because it is complex, slow, and has worse features than ECC. 

When EC is finally disabled, some coins will always be confiscated because it's impossible to force everyone to use PQC, and inevitably some class of "PQ-clueless" users will probably fail to use the new output type properly. Doesn't matter what output type we use. It's a question of degree: How many coins confiscated? from how many users? 

You do have a point that CISA makes this problem worse by adding a new incentive and thus muddying the waters with controversy. I don't know by how much though, because anyone worried about their own coins being confiscated in this scenario can simply move to a PQC wallet - they don't need to debate against EC disabling. And I think if we commit in advance to EC disabling (via tripwire), there should be no question that it will happen, so the only controversy will be around timing, and whether to give the "PQ-clueless" subclass of CISA users more time to migrate to wallets that actually support PQC. Do you see this being a realistic outcome? 

Also keep in mind the other side of the coin: Consider users who don't care about quantum and so won't migrate at all otherwise. Their coins would eventually be stolen by a CRQC anyway if one appears. CISA incentivizes these users to migrate, and so helps offset this problem. What you really want to ask is, which is greater: the number of users who would use CISA without PQC, or the number of users who would not migrate to PQC at all without CISA? Personally i think the latter is larger, but again this seems like one of those unanswerable hypotheticals and i'm not sure it's worth debating.

[quote="AntoineP, post:39, topic:2749"]
P2TRv2 addresses the long tail of Bitcoin users who don’t even know what output type they are currently using. The way i see it, and i’ve seen advocated, the persons to be convinced would be developers of “mainstream” wallets.

They would start defaulting to P2TRv2 addresses, because it does not lose their users any functionality but hedges against a possible future in which CRQCs become a reality. Users would seamlessly start using P2TRv2 addresses (maybe only for change at first --see below), progressively migrating over the next decade (hopefully sooner for most of them).

It would be seamless because the emergency static PQ key can be derived directly from their existing mnemonics, and because there would be no additional gotchas compared to their current usage (such as syncing chain state through another mean than sharing their xpub with the wallet provider, or some EC pubkey-based functionality becoming unavailable).
[/quote]

If users don't even know what output type they are on, that's all the more reason to argue for P2MR because to the lay user it's basically the same as any other output type: it holds their bitcoin securely.

Influencing wallet developers to migrate their users is an admirable goal, but I don't feel we should sacrifice the security of everyone else to pander to the lazy wallet developer subset. 

I see your point that the additional safety requirements of hiding EC pubkeys with P2MR could add UX friction and so discourage devs from migrating. But as mentioned earlier in this post, if you extrapolate wallet behavior without changing anything from today's UX patterns, we'd still have roughly 2/3 on-chain hash protection coverage. So i don't see how migration to P2MR would be any less seamless than P2TRv2 in practice. Lazy devs will flout the safety requirements but that's OK. Some wallets may actually make the effort to keep their users coins fully PQ-safe at-rest by cycling addresses, not publishing xpubs, etc, and the number of protected coins only goes up from there. 

That additional layer of protection would have immense value to a lot of people, even if not everyone is perfectly covered.

[quote="AntoineP, post:39, topic:2749"]
I also think the biggest sources of friction here would actually be more mundane than what’s been discussed so far in this thread, such as a new address type throwing off users[2] or bech32m being incompatible with some services they currently use.
[/quote]

I'll add there's also the risk that wallets may fix the witness version according to the encoding scheme, and so send to P2TRv1 by mistake. This would cause funds to be misplaced (but not burned). P2MR is worse off here, because [funds mis-sent in this way would be burned](https://github.com/bitcoin/bips/pull/1670/changes/BASE..36fc00732a5d2f08e5b3879116418124f87da002#r2700501001). 


[quote="AntoineP, post:39, topic:2749"]
Your position hinges on an extraordinary preemptive change of behaviour from Bitcoin users, at scale. I don’t think it’s correct to hold the opposite view to the same standard of evidence. On the contrary, it should be the default position unless we have strong reason to believe such a change will materialize.
[/quote]

FWIW I wouldn't say it "hinges" on that aspect. P2MR is still more secure than P2TRv2 even if almost everyone misuses it. Granted, if people use it properly that'd be best and so we ought to encourage proper usage. My position is that some protection is better than none.

Besides that, as i mentioned in my previous reply, i have evidence for my belief that the fraction of coins protected (even with negligent usage) will be meaningful:

[quote="conduition, post:38, topic:2749"]
even with today’s usage, we still have roughly 2/3 of the coin supply protected by a hash ([source](https://bitcoin-risq-list.projecteleven.com/metrics)). This historical precedent is why i think that, even without any effort to change wallet or user behavior, the fraction of P2MR coins that’d be covered by a hash on Q-day will still be significant and meaningful. If education makes an additional impact, even better.
[/quote]

I will grant that perhaps the 2/3 coins which are hashed could have had their EC pubkeys exposed off-chain, and the same could happen again with P2MR, but as I mentioned in my prior reply, these are much harder targets than keys exposed on-chain, to the extent that a real-world CRQC may never have the time or capability to target them. This is security through obscurity, but still better than 0% protection.



[quote="AntoineP, post:39, topic:2749"]
Both options require the vast majority of users eventually migrating to it, so we can drop that from the equation. In the event that the vast majority of Bitcoin users migrated to P2TRv2 and the CRQC threat materialized, it’s almost inconceivable that EC disabling would not go through: virtually all economic actors who form the consensus rules of the system directly would depend on it. By contrast, it seems extremely unlikely that the vast majority of users would have never reused an address, never shared their xpub to other parties, or an online server to sync their wallet state, or used any other feature which otherwise assumes public keys are public.
[/quote]

What is your take on the timing problem? 

I don't think anyone here is arguing that EC disabling is unnecessary. My point is that P2MR makes the EC disabling timing problem less sensitive/urgent, by giving users a self-driven method to survive the chaotic interim period after Q-day, before EC disabling.

This is the scenario that I lose sleep over with P2TRv2.

- We deploy P2TRv2+PQC.
- Most users migrate.
- CRQC suddenly appears, starts cracking and sweeping wallets.
- Miners and core devs rush to activate EC disable but it takes days/weeks.
- By the time we do, big stacks (e.g. coinbase, binance, US gov, etc) have already been swept.
- In the interim period, nobody can react to protect their coins (except perhaps by sending to legacy hashed addresses like P2WPKH).

What would you do if you had your life savings in a highly liquid asset that is now open to theft without warning, and no idea when or if it'd be made safe? You'd sell it as fast as you could. Everyone else would think the same: We'd end up with a massive bank run. The big money players like Coinbase would be the biggest targets, and the most likely victims in the scenario above. They'd push for a hard fork to rewind the chain. I don't think anyone wants this outcome.

Reconsider the above scenario with P2MR instead of (or in addition to) P2TRv2. In this scenario, everyone has a new option: to wait it out. Even users who weren't using P2MR properly or at all still have the option (if they're online) of moving coins to a new fresh address to protect themselves while they wait for EC disabling to take effect. Big bag holders (or at least a majority of them) would probably be using P2MR properly[^1] and so are less likely to be victimized to the point of pursuing a rewinding hard fork. 

Maybe some less knowledgeable users who reused addresses would be vulnerable, but isn't this better than the scenario where _everyone_ is vulnerable?

Can you really say that users' material safety is less important than the abstract incentive here? If Q-day happens, and nobody's coins (including yours) are safe, would you still be glad that we prioritized an incentivize above security today?

Would EC disabling *really* be meaningfully less likely to activate in the P2MR-flavored scenario? Who do you believe would argue against it? 

If your concern is that "everyone would be protected by P2MR so nobody would care enough to activate EC disable", then isn't that a scenario where P2MR usage has successfully protected the network, and thus a good thing?



[quote="AntoineP, post:39, topic:2749"]
I think P2MR+EC is inferior to P2TR+EC because it incentivizes<sup>[\[4\]](#footnote-8695-4)</sup> using the migration output type for purposes different from getting access to a PQ signature scheme (as per my argument at the beginning of this post)
[/quote]

Could you clarify, what does P2MR incentivize beyond PQC access? The argument at the beginning of your post was about CISA.

[^1]: Big bag holders have the technical understanding to use P2MR properly, and could even afford P2MR with pure PQC spending paths. They are also well-incentivized to do so, because quantum theft could destroy their business and the wealth of their customers/investors.

-------------------------

Zaenus | 2026-12-04 14:56:50 UTC | #43

[quote="sipa, post:12, topic:2749"]
I think aiming for roughly the same signature verificiation as BIP-340 seems like a reasonable rule of thumb.

[/quote]

I measured where the current candidates stand against that, on one machine (i7-13650HX, one pinned performance core, idle). Schnorr is libsecp256k1 v0.8.0. ML-DSA and SLH-DSA are OpenSSL 3.5. Times include parsing the raw public key, as a node would do per input.

| Scheme | x BIP-340 per verification | CPU per byte (pk+sig) vs Schnorr |
|----|---:|---:|
| ML-DSA-44 / 65 / 87 | 3.6 / 5.5 / 8.5 | 0.09 – 0.11 |
| SLH-DSA-SHA2-128s / 128f | 9.7 / 28.4 | 0.12 / 0.16 |
| SLH-DSA-SHAKE (all sets) | 25 – 107 | 0.17 – 0.38 |

So per signature, none of the NIST schemes meets the rule of thumb. Per byte, all of them are cheaper than Schnorr.

For the hash-based schemes I also timed a single SHA-256 compression on the same core, to convert compression counts into Schnorr-equivalents. One BIP-340 verification is worth:

* about 599 compressions with SHA-NI
* about 197 with SHA-NI disabled (OpenSSL's assembly)
* 127 in the SHRINCS spec's figure (libsecp256k1's C SHA-256)

Applied to SHRINCS's published counts:

* Stateful, worst case (509): 0.85x Schnorr with SHA-NI, 2.6x without, 4.0x on the 127 yardstick.
* Stateless, worst case (2,792): 4.7x / 14.2x / 22x.

Per byte, this agrees with @conduition's estimate above: about 1/19 of Schnorr with SHA-NI versus his \~1/16, and about 1/6 in software versus \~1/4.

So stateful SHRINCS meets the per-signature rule of thumb on hardware with SHA extensions, and stateless doesn't on any yardstick. Which yardstick to use depends on the slowest hardware we expect validators to run.

One more data point: OpenSSL's SLH-DSA runs about 2.65x slower than its compression count predicts, on both 128s and 128f. The overhead is per hash call, so the OpenSSL numbers above are upper bounds for SLH-DSA.

Caveats: this is one machine, single verifications only, and a byte-for-byte comparison rather than weight accounting.

Code, raw data and method are in my repo on GitHub: `Zaenus/btc-safe`, file `docs/research/verification-cost.md` (the harness is in `tools/bench_verify/`).

-------------------------

conduition | 2026-12-05 15:18:00 UTC | #44

@sipa @AntoineP Given the new NSA announcement that ECC security may have been weakened to an unknown degree, can we now find common ground and agree that P2MR is the right option here? Clearly it'd be irresponsible to deploy a weakened cryptosystem as the primary spending path for any new output type. It may be up for debate now whether ECC should be usable at all in the new output type.

-------------------------

mansonz | 2026-12-06 22:49:47 UTC | #46

[quote="Zaenus, post:43, topic:2749"]
Caveats: this is one machine, single verifications only, and a byte-for-byte comparison rather than weight accounting.
[/quote]

I've been working on the weight side of this, so I ran the same schemes, plus Falcon-512, through a tool I wrote, [pqweight](https://github.com/zachmanson/pqweight) (commit [`e81efbb`](https://github.com/zachmanson/pqweight/commit/e81efbbe80ce6d67a1cd25ebe9a3b82d04228e81)).

The table below shows how many times heavier a simple payment gets when it's signed with each PQ scheme, compared with the same payment as a P2TR key-path spend today. By simple I mean one input and two outputs (the payment plus change). The P2TR payment weighs 616 WU, so a block holding nothing but copies of it would fit about 6,493 of them. For the PQ version of the payment I used the cheapest P2MR spend BIP 360 allows, which is a leaf at depth 1, since a leaf at depth 0 is anyone-can-spend in P2MR.

| Signature scheme | Current weight | 1:6 discount | pqdata area | Payments per block (pqdata area) |
|---|---:|---:|---:|---:|
| ML-DSA-44 | 7.02x | 5.72x | 3.09x | 2,100 |
| ML-DSA-65 | 9.51x | 7.72x | 4.13x | 1,572 |
| ML-DSA-87 | 12.69x | 10.18x | 5.17x | 1,256 |
| Falcon-512 | 3.50x | 3.14x | 2.42x | 2,686 |
| SLH-DSA-128s | 13.76x | 9.51x | 1.01x | 1,272 * |
| SLH-DSA-128f | 28.75x | 19.50x | 1.01x | 585 * |
| SHRINCS stateful (UXMSS, 1st signature) | 1.93x | 1.63x | 1.03x | 6,279 |
| SHRINCS stateless | 10.42x | 7.29x | 1.03x | 1,730 * |

The 1:6 discount is ajtowns' example from [2702/4](https://delvingbitcoin.org/t/segwit-commitment-to-post-quantum-witness-data/2702/4), where PQ signature bytes count as 2/3 WU instead of 1 WU. I'll note that this isn't related to the 1/6 CPU number in your post. The pqdata area is ajtowns' other example from [2702/6](https://delvingbitcoin.org/t/segwit-commitment-to-post-quantum-witness-data/2702/6), with about 10 MB per block (I used exactly 10,000,000 bytes) that only PQ signatures can use and that doesn't count toward the 4M WU limit. I'm just using these as reference points.

The last column is how many of each payment would fit in a block that held them and nothing else. With pqdata, each block is limited by both the 10 MB for the signatures and the 4M WU for the rest of the transaction. The rows marked with a * are the ones where the 10 MB runs out first.

For the pqdata column I only counted the weight left in the 4M WU part, since nobody has said yet how the 10 MB area itself would be priced. I also left out the hash of the pqdata that each input would still need to keep in the normal witness (32 bytes in sipa's version), so the 1:6 and pqdata numbers are a bit low.

The SHRINCS stateful row is for the first signature, which is the smallest one at 548 bytes, and each signature after that gets about 16 bytes bigger. All of these are also for one input, so with two inputs it gets worse since each input has its own key and signature (ML-DSA-44 goes from 7.02x to 9.77x under today's weight).

With the pqdata area I only moved the signatures, so the public key still counts as normal witness data, which is why ML-DSA-44 is still about 3x as heavy as P2TR, since its key is 1,312 bytes. The hash-based schemes have 32 or 48 byte keys, so they come out to be about the same as P2TR. sipa suggested something different in [2702/1](https://delvingbitcoin.org/t/segwit-commitment-to-post-quantum-witness-data/2702/1), which is moving the whole witness of a spend from the new output type to the pqdata area, so the key would move too. In that design, the weight comes out the same for every scheme, and what a spend actually costs depends on how the pqdata area is priced. If PQ signatures end up getting some kind of discount, I think it's worth figuring out early whether keys get it too, since that decides how much a discount actually helps ML-DSA and Falcon.

With SLH-DSA, the keys are only 32 bytes, so with the pqdata area it weighs about the same as the P2TR payment, but each signature is 7,856 bytes (or 17,088 for 128f). Thus, a 10 MB pqdata area only fits 1,272 of these payments per block, compared to 6,493 P2TR payments, meaning that for SLH-DSA the size of the pqdata area limits the throughput more than the weight does.

If you want to check the numbers yourself, the code is at the commit above and `cargo run -p pqweight-cli -- table` prints all of them. I'll also note that this assumes that PQ signatures can be bigger than tapscript's 520-byte limit.

-------------------------

conduition | 2026-12-06 23:57:38 UTC | #47

Guys, i appreciate your enthusiasm but this thread is about output types, not signature scheme benchmarking. Please find the appropriate threads to share your findings or start a new one if you can't.

-------------------------

shridlock | 2026-12-07 03:43:56 UTC | #48

[quote="conduition, post:38, topic:2749"]
even with today's usage, we still have roughly 2/3 of the coin supply protected by a hash
[/quote]

my node gets close to that. at block 978,760, 4 dec, 12.84M of 20.12M BTC (64%) sit on hash addresses that were never spent from. here are the hash address types split by the age of the output

| age of output | BTC on hash addresses | on an address already spent from | share |
|---|---:|---:|---:|
| under 1 year | 6.34M | 2.97M | 47% |
| 1 to 3 years | 5.14M | 1.03M | 20% |
| over 3 years | 6.73M | 1.36M | 20% |

three quarters of those 12.84M have not moved for more than a year. of the coins that moved in the last year 47% sit on an address that was already spent from

most of the gap between the rows is size. in outputs under 1 BTC the share is 20% under a year and 14% at 1 to 3 years. by the balance of the address it is 17% of the value under 1,000 BTC, 49% at 1,000 and up, 72% at 10,000 and up. 624 addresses of 1,000 BTC or more hold 3.55M of the 5.36M on spent from addresses, and 62 of them hold 2.24M. 22 of those 62, with 1.23M, are exchange and broker wallets by my own labels, the rest i can't name

by output count it is wider. 41% of the hash type outputs under 1 BTC sit on spent from addresses

the flow points the same way. two weeks, blocks 976,881 to 978,896, P2WPKH only. of 10.7M new outputs 42% are change to an address spent in the same tx and 20% go to an address that had spent before. the 20% is a floor, i only see spends inside three weeks. 1,998 addresses with more than 50 spends each make 86% of the txs with that change. the other kind is spread wide, 351,604 addresses with 1 to 5 spends got coins again after they had spent

of the single key addresses spent from in 45,404 blocks, 23 jan to 5 dec (p2pkh, p2wpkh, p2tr, p2pk), 90% were spent from once in that window and made 24% of the inputs. 0.01% of them made 41%

on the footnote in post 40. at the snapshot 72% of the value on addresses of 10,000 BTC and more sat on addresses already spent from. in the 343 blocks since then a net 296,000 BTC left those 62 addresses, 13% of what they held. 248,598 of it is the largest one. its owner, Binance, said on 5 dec that it would move its cold wallets to addresses whose keys were never on chain, and on 6 dec in blocks 979,022 to 979,037 that address was emptied into six P2WPKH addresses that had never been spent from. so one big holder did move, by its own announcement, and most of the others have not yet

how i counted. utxo snapshot from my own node. an address counts as spent from if any input ever spent from it, public dataset up to 24 oct and my node after that

-------------------------

hellostranger | 2026-12-07 12:40:36 UTC | #49

One point from the wallet side, on whether P2MR is the right call.

@sipa and @conduition you both name off-chain sharing of public keys and xpubs as a major source of exposure, and conduition lists wallet mitigations: don't share xpubs freely, warn on exposed coins, use hashed keys in multisig. Whichever output type is chosen that only works if wallets agree on what "exposed" means per key, not per output. BIP 362 (bitcoin/bips#2294) gives the on-chain half of that. 

I ran an independent classifier against its reference vectors (142 of 145 match, 3 not comparable). Zeeshan Ali Khan's proposal on bitcoindev (19 Oct) covers the off-chain half: wallet-kept disclosure records, with a subtree treated as lost once its xpub leaves the trust boundary.

For P2MR in particular, that matters because its advantage over P2TRv2 lasts only as long as the key is never released. shridlock's node data above suggests most coins still have that property today, and Binance moving its cold wallets to unspent hash-type addresses shows holders will act on a per-key signal when they get one.

@conduition, on your point that a P2MR user mainly needs to know whether Q-day has happened since they were last online: that holds for active users, but not for heirs, dormant holders or anyone with pre-signed timelocked plans. Their pre-signed spends are ECDSA or Schnorr today. If ECC is unusable in the new type, each of those plans has to be rebuilt with a PQ path while the owner is still around to sign it. I've written up one approach for that case here: https://delvingbitcoin.org/t/post-quantum-succession-for-outputs-that-cannot-migrate-heirs-delegates-and-the-bip-361-cutoff/3261

I'm happy to help wherever I can. I'm working on wallet tooling and on boundaries for local AI agents.

-------------------------

AntoineP | 2026-12-08 17:19:30 UTC | #50

Hey @conduition. TL;DR: yes. Longer form below.

The idea of a risk mitigation output type (whether P2TRv2 or P2MR) combining a less convenient but conservatively secure spending path with a secp256k1 path that may later be disabled is particularly compelling when such disabling is a distant and uncertain prospect.

That's because the whole point of a migration strategy should be to upgrade *Bitcoin's* security assumptions. Providing an option to users to move their coins to safety is an important mean to that end, but mistaking it for the end itself misses the forest for the trees: it leaves the broader issue of confidence in the system unaddressed.

However, by design, and i would argue it's the entire value proposition of Bitcoin, users do not have to take periodic action to maintain the security of their coins. And many take advantage of that property today. Therefore just disabling EC for existing outputs would ruin the very confidence in the system you are trying to salvage, and any migration requiring action from existing coin holders can be expected to take considerable time and must begin well before the threat materializes.

So, to mitigate the risks of the emergence of a CRQC, P2TRv2/P2MR with a narrow EC disabling was appropriate (read: the least bad option). People would opt in to the eventual disabling semantics, the threat was still uncertain, and presumably distant (and if it wasn't we were cooked anyways).

However, in light of a possible classical weakening of secp256k1, a scenario we must now account for, it would be reckless to base the transition on 256-bit elliptic curves (whether through P2TRv2 or P2MR). Rushing a narrowly scoped EC disabling would create chaos without achieving its intended purpose: in some of the scenarios we must prepare for, there would be no realistic prospect of widespread adoption of the new output type before disabling became necessary. It would also send an extremely confusing message to users.

Therefore, in light of recent claims, i think a migration output type needs to:
1. Cover full migration against a possible short-term breakthrough;
2. Still permit a transition to a fully conservative yet inconvenient cryptosystem.

That is what we proposed in https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338.

-------------------------

Danblitz | 2026-12-08 21:24:41 UTC | #51

[quote="AntoineP, post:50, topic:2749"]
I would argue it’s the entire value proposition of Bitcoin, users do not have to take periodic action to maintain the security of their coins. And many take advantage of that property today.

[/quote]

While I agree, I would not say is the entire value proposition, is one of value proposition that is more emergent than fundamental, but they will lose their coins anyway if they don't migrate. 

I think this PQC migration, done right, should be a once in the lifetime and we go back to the value proposition, we knew the quantum migration was coming.

-------------------------

gepittman | 2026-12-09 00:21:21 UTC | #52

Building on #48 and #49, and keeping to output types per conduition's note:

**What shridlock's numbers imply.** If \~64% of supply sits on never-spent hash-type outputs, most coins are already safe from long-exposure attacks today, and P2MR's edge over P2TRv2 is mainly about keeping that property after migration. The other side is capacity once a tripwire fires: with depth-2 script-path spends, inputs per 4M-WU block drop from \~17,000 (Schnorr) to roughly 230–1,000 depending on the PQ scheme. So getting coins into a PQ-capable output *before* any trigger matters more than per-spend cost afterward, which may favor whichever type wallets can adopt by default fastest. (Assumptions and a script are in the repo below; happy to take the size details elsewhere.)

**On heirs and timelocked plans (**#49). Agreed, this is where "ECC disabled in the new output type" bites hardest. One wallet-side answer: make the default template a Schnorr leaf for everyday spends plus a dormant hash-based PQ leaf from the same seed, and give every timelocked or inheritance branch a PQ twin at setup time. SLH-DSA is stateless, so a pre-signed PQ fallback can be created alongside the Schnorr one while the owner can still sign. That works under either P2MR or P2TRv2, so a shared descriptor and derivation standard seems worth agreeing on whichever type ships first.

**Tripwire claim form.** If the trigger lives in the output type, I'd argue the claim should be a successful BIP-340 check against the NUMS key, bound to the input's sighash, rather than an OP_RETURN revealing the discrete log, so a canary bounty can't be front-run. Draft rule (Spec A) and a prototype with test vectors: https://github.com/gepittman/btc-quantum-defense

Open question: does anyone see a credible answer to miner withholding of the claim beyond Riard's chainwork-bonus idea?

Disclosure: I wrote the draft with AI assistance (Claude) and reviewed and revised it myself; corrections welcome.

-------------------------

