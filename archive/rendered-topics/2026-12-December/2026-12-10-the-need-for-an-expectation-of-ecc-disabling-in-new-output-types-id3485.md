# The need for an expectation of ECC disabling in new output types

sipa | 2026-12-10 13:35:50 UTC | #1

In our [Design for a cryptography upgrade to Bitcoin](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338), many comments question the presence of [Tripwire](https://groups.google.com/g/bitcoindev/c/aWYtPLVPZ3U/m/htpzI5r3AgAJ), or the inability to bypass it. I'd like to elaborate on why I feel it is important to have it.

I believe the fundamental point of contention here is whether to have an output type in which all non-hybridized uses of P-521 elliptic curve cryptography come with a **built-in expectation of being disabled if and when P-521 breaks**. That is, there is an explicitly stated intent that non-hybridized P-521 will be removed in a later, *separate* softfork if and when P-521 catastrophically breaks.

Tripwire is just there to codify that expectation. It isn't a security mechanism in itself, as no adversary is going to trip it. **Its goal isn't even to be triggered**, but to remove any doubt that P-521 *will* be disabled in case of a complete break, even if it comes too late to protect anyone's coins. Users therefore need to prepare by keeping a backup PQC branch around. With that in place, a later softfork disabling P-521 is not confiscatory, as the disabling was always expected. Ultimately, it is there to align incentives.

The underlying principle, that a new output type should come with a built-in expectation of disabling broken cryptography, is important for enabling **rotation of Bitcoin's cryptographic assumptions**. I'm not talking about the cryptographic assumptions needed to protect any individual UTXO, but about their aggregate, which protects the currency as a whole. That aggregate includes every assumption relied on by significant numbers of users and amounts of value. Bitcoin cannot maintain its value or usefulness without confidence in its cryptography, even cryptography used for only some of the coins.

For Bitcoin today, those assumptions consist of secp256k1 plus a number of hash functions. The security of the hash functions is considered rock solid, but that of secp256k1 is being questioned. That questioning is itself an existential threat to Bitcoin, and unfortunately the only solution is a painful migration to a more conservative assumption. This is not just a matter of providing an alternative option, as that merely adds a new assumption to the mix. **Threats to the security of secp256k1 impact the value of everyone's coins**, even coins that have moved away from it, as long as significant numbers of other users and amounts of value remain on it. This is the steal-or-freeze question, which I won't go into here. Suffice it to say that there is still a large difference between a threat to only ancient coins and one that affects many active users.

Given how cumbersome and drawn-out such a migration is likely to be, it would be highly **desirable to only need to do it once**. Unfortunately, I don't believe any cryptography exists today that is practical at scale (small, fast, supporting xpubs, multisignatures, …) while also inspiring high confidence in its long-term security. Hash-based signature schemes like SHRINCS do well on cryptographic assumptions (as it relies only on SHA256 security) but lack practicality. Larger elliptic curves do well on practicality, but if secp256k1 actually does break, they cannot be assumed to last forever either. That would set us up for another painful migration.

However, if we migrate to a larger curve *plus* a backup SHRINCS-based path, with the understanding that the larger-curve cryptography can be deactivated if it turns out to be broken, we get the **best of both worlds**. We get the practicality of ECC up until the day it breaks (if ever), and then an instant *conversion* to SHRINCS' security, instead of another painful migration, or another existential threat if the migration comes too late. When migrating away from secp256k1, we may be fortunate enough to have a relatively long period of degrading confidence. When migrating away from P-521, we may not be so lucky if its threat comes in the form of a CRQC, for example.

I do want to be realistic here. A migration away from secp256k1 is an extremely ambitious goal, with no great chance of succeeding unscathed. But if we do succeed, I sure as hell hope we won't need to go through the same thing again should secp256k1 and P-521 both break. By including an expectation that P-521 can be disabled, **no new long-term cryptographic assumption is added**: the only long-term cryptographic assumption is SHA256, on which SHRINCS is based.

I don't think this is useful if it is opt-in. I'm sure many of the people reading this are perfectly capable of moving their own coins in time if threats rise. But if P-521 disabling is opt-in, I guarantee that many wallets and entities won't opt into it at scale, just as many reuse addresses today. That alone destroys the prospect of avoiding a long-term systemic reliance on P-521's security. **It is an easy win for the future, and I think we should take that opportunity to prepare for tomorrow's problems in the migration we are discussing today.**

-------------------------

salvatoshi | 2026-12-10 14:02:51 UTC | #2

Thanks for explaining the case for this design choice, and for all the work you (and everyone!) is putting into this difficult situation.

[quote="sipa, post:1, topic:3485"]
But if P-521 disabling is opt-in, I guarantee that many wallets and entities won’t opt into it at scale, just as many reuse addresses today.
[/quote]

This is the only point where I disagree, and probably that's enough to reach opposite conclusions.

People reuse addresses because it's more convenient than not reusing addresses.
Instead, for people who do migrate because they are worried about the risks, choosing the tripwire version vs the non-tripwire option (whether with a leaf version, or with individual [key versions](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/21)) is identical in costs and convenience.

Since it seems easier to reach consensus without the mandatory tripwire, my suggestion is to keep it opt-in, and rather focus on the necessary explaining, advocacy, BIPs, software toolings, and so on that will help wallet developers adopt it as the default choice.

-------------------------

sipa | 2026-12-10 14:27:09 UTC | #3

[quote="salvatoshi, post:2, topic:3485"]
Instead, for people who do migrate because they are worried about the risks, choosing the tripwire version vs the non-tripwire option (whether with a leaf version, or with individual [key versions](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288/21)) is identical in costs and convenience.
[/quote]

It is fair to say that there is no difference for users. But I'm concerned here about wallet developers. The non-tripwired version is usable without implementing SHRINCS branches at all, and I expect many not to do so, because they feel they still have enough time. And they very well may be right, but they also might not be. If that happens at scale, I think it puts everyone in a dangerous position.

-------------------------

fjahr | 2026-12-10 14:42:37 UTC | #4

Crossposting this here from the other thread since I didn't see this one yet when I posted it but this seems to be the better place for. I don't respond to your post directly because this was written before I read yours but I would like to hear your thoughts on it @sipa .

The intention of the tripwire is to enforce inclusion of the PQC leaf. I think looking at the coldcard issue actually serves as an interesting point of reference here. Much like the inclusion of the PQC leaf could be saving users from fund loss, using sufficient entropy for your seed saves users from losing their funds today already. There are obviously ways that wallet developers can mess up, potentially catastrophically and that was the case for coldcard with the entropy bug. The way we fight this in the case of entropy is to insist on using only open source wallets and to audit the code of that software to actually do the right thing. I think it is acceptable to handle this the same way for the inclusion of the PQC leaf. Users should use open source software for their wallets where it can be verified that they include the PQC leaf. If you don’t do this you may have a bad time anyway, no need to enforce that thought consensus.

The easy counter to this is of course that, “well it didn’t work in the case of coldcard, right?” to which I would say that is correct but for entropy we just don’t have any other way to deal with it and now that this happened and with the help of AI there is a much better chance of this actually working as intended. Plus leaving out the PQC leaf does not mean funds can be stolen right away as was the case with coldcard.

-------------------------

shinobi | 2026-12-10 14:45:00 UTC | #5


[quote="sipa, post:1, topic:3485"]
The underlying principle, that a new output type should come with a built-in expectation of disabling broken cryptography, is important for enabling **rotation of Bitcoin’s cryptographic assumptions**.

[/quote]

I completely reject this premise.

This is a burden for users and application developers, not consensus rules. I can right this moment secure a coin locked behind nothing but the preimage "penispenispenis". I literally did this yesterday: https://x.com/brian_trollz/status/2130537268532457904?s=20

You can similarly timelock Bitcoin until, from Bitcoin's point of view, effectively the end of time. I also did this yesterday: https://x.com/brian_trollz/status/2130820165579559033?s=20

Bitcoin has ***never*** treated the consensus layer as a safety layer or harm prevention mechanism to prevent users from constructing insecure scripts. Relay policy has been use, application architecture has been used, never consensus. 

There is abstractly no difference whatsoever between a script path that contains a weakened ECC key, and a hashlock that checks for the preimage "penispenispenis." Both are insecure, both script paths upon reveal give a resourced attacker (in the hashlock's case almost no resources) the ability to grind and produce a valid spend. 

This entire line of argumentation from my perspective is crossing a MASSIVE line that I view as unacceptable to cross. Users are capable of constructing wallet policies from ALL of the primitives available in script. There is nothing that prevents users from migrating to new wallet policies not including vulnerable spend paths if a path in their existing wallet policy becomes vulnerable.

-------------------------

kloaec | 2026-12-10 14:50:55 UTC | #6

[quote="sipa, post:1, topic:3485"]
Bitcoin cannot maintain its value or usefulness without confidence in its cryptography, even cryptography used for only some of the coins.

[/quote]

I find this incredibly painful to read, especially in such a post, from a prominent Bitcoin developer.

This is the slippery slope some of us have been foreseeing from the tripwire bit. It will never be enough, as you write here: even **some coins still on secp256k1 is too many.** 
Let's entertain the idea of how much is enough though.  And what is your plan for the non-migrated coins, if they are such a threat to the rest of the network? I know you wrote that you won't go into that here, but it is really the whole point of this tripwire, as the quote states. Protecting the network from the bad secp256k1 utxos.

At what level do consider the tripwire successful, if any? 50% migrated is not enough i assume. 80%? 90%?
If unsuccessful, are you supporting freezing coins?

Tripwire is just moving the Overton window to push the narrative that some valid UTXOs are harmful to your coins value.
I will refrain from engaging more as it seems I cannot be convinced it's a good idea, but i would still like to know what are your views on a "successful" tripwire, if even possible.

-------------------------

shinobi | 2026-12-10 15:03:01 UTC | #7

[quote="sipa, post:3, topic:3485"]
It is fair to say that there is no difference for users. But I’m concerned here about wallet developers. The non-tripwired version is usable without implementing SHRINCS branches at all, and I expect many not to do so, because they feel they still have enough time. And they very well may be right, but they also might not be. If that happens at scale, I think it puts everyone in a dangerous position.

[/quote]

As I brought up in the main proposal thread last night, I have not yet seen discussed at all in the context of this proposal, but I believe the idea of a freeze + asymmetric-knowledge based recovery proof scoped solely to this new output type is a very different conversation given that no existing legacy outputs exist that we have no knowledge of their generation mechanism. This gives us the opportunity to set expectations about key generation mechanisms to ensure support for such a recovery mechanism. 

For the record, I am not quite sure I would support such a mechanism, but I do believe the situational context is different enough scoped solely to the new output type that it warrants conversation.

-------------------------

darioAnongba | 2026-12-10 15:11:39 UTC | #8

Thanks so much for being a legend.

[quote="sipa, post:1, topic:3485"]
**Threats to the security of secp256k1 impact the value of everyone’s coins**, even coins that have moved away from it, as long as significant numbers of other users and amounts of value remain on it

[/quote]

This is unprecedented. Even if true that a large theft of unmigrated coins would be a real economic shitstorm, you are implying here that consensus rules should be shaped around protecting the market value and external confidence in Bitcoin. Never before have we designed consensus rules to restrict or disable valid spending paths just to prevent other users choices from negatively impacting coin value.

Normally, confidence is built externally because Bitcoin's consensus layer stays neutral and rock solid based on objective facts. This flips the causality in the opposite direction, where we make consensus changes to defend market value and perception. I can't say I agree with that approach.

-------------------------

sipa | 2026-12-10 15:15:08 UTC | #9

[quote="fjahr, post:4, topic:3485"]
The way we fight this in the case of entropy is to insist on using only open source wallets
[/quote]

Most users don't use open source wallets already. I don't think your insistence is going to affect anyone.

[quote="shinobi, post:5, topic:3485"]
can right this moment secure a coin locked behind nothing but the preimage “penispenispenis”. I literally did this yesterday: https://x.com/brian_trollz/status/2130537268532457904?s=20
[/quote]

I think you're treating the proposal as a paternalistic attempt to prevent people from doing dumb things. It is not. There is no way to prevent that, and it is not the purpose at all. You are entirely free to construct whatever dumb script you want, and I'll vigorously argue for your right to do so.

The matter is not what things people *can* do, but what they will. Adoption *at scale* of actions that put significant amounts of money at risk threaten the entire ecosystem, and are very much a consideration in designing consensus rules.

As an example, I have long argued against the inclusion of pairing-based cryptography in Bitcoin, on the sole basis that there would be people who are not comfortable with its security assumptions, and Bitcoin shouldn't let significant amounts of funds move into that. Even if those adopting pairing accept the risks, it happening at scale might not be an acceptable risk to the rest of the ecosystem. [Today](https://blog.ethereum.org/2026/12/06/bn254-security-warning), I am happy I took that position.

I don't see how this is different. I am arguing against changes that increase future systemic risks to the ecosystem. Perhaps it feels more on-the-nose by being such an explicitly encoded exception, I don't know.

> And what is your plan for the non-migrated coins, if they are such a threat to the rest of the network? 

I have no plan for that, because I don't think it's an action "Bitcoin" as we know it today can take. If it comes to a point where tensions are so high that this is considered a real option, I expect there to be deliberate chain splits, and it's not unlikely that a fork that disables secp256k1 may end up being the more valuable in the short term. But by doing so I also think it gave up its primary value proposition that distinguishes it from literally every other currency (cryptocurrency, fiat, ...) on earth, and I woudn't call it Bitcoin or interesting anymore.

My goal is to get as many coins out of the steal-or-freeze debate as possible.

> Protecting the network from the bad secp256k1 utxos.

Perhaps this is a misunderstanding, but nothing in this thread or the others about our proposal have anything to do with secp256k1. The discussion here is about a Tripwire, and expected disabling, **of P-521**. The idea is that if someone can show an ECDLP break of P-521, spending through P-521 should be disabled, and it will be possible to do so because everyone has a SHRINCS backup path. We don't have the ability to do this for existing secp256k1 outputs, but we can choose to have it for P-521.

> a freeze + asymmetric-knowledge based recovery proof scoped solely to this new output type is a very different conversation given that no existing legacy outputs exist that we have no knowledge of their generation mechanism

To me, all these recovery-based scenarios are idle speculation about what we can do in a post-apocalyptic scenario. They're not realistic migration options.

-------------------------

shinobi | 2026-12-10 15:20:42 UTC | #10

Well, then at this point Pieter I have zero intent to support or use this proposal.

-------------------------

kloaec | 2026-12-10 15:31:07 UTC | #11

[quote="sipa, post:9, topic:3485"]
Perhaps this is a misunderstanding, but nothing in this thread or the others about our proposal have anything to do with secp256k1

[/quote]

Because it isn't allowed as a standalone at all there. But assuming it becomes available as it seems demand is really pushing that way (at least from my perception, maybe biased), I assume Tripwire will also be available for 256k1.
I should have been more clear that it's not about a specific curve, my bad.

It's the idea itself that I am worried about. Mandatory Tripwire seems to exist only because of the belief that most coins and users will move to this new output type, to a point that residual unmigrated coins are irrelevant to the value of the system.
I disagree that this will ever happen, and I am in support of an optional tripwire to protect users own coins instead (not their value).
EDIT: i'm still interested in the % of migrated coins for you to see mandatory Tripwire as effective.

-------------------------

Danblitz | 2026-12-10 15:45:59 UTC | #12

[quote="kloaec, post:6, topic:3485"]
And what is your plan for the non-migrated coins, if they are such a threat to the rest of the network? I

[/quote]

How are they not a threat, if I want to buy a coin, I don't want to buy a coin of a poor guy that has his coin key cracked. I lose all the confidence in btc, that my money will found some communist government, without trust btc and security is nothing, just internet points.

-------------------------

sipa | 2026-12-10 15:42:24 UTC | #13

[quote="kloaec, post:11, topic:3485"]
I assume Tripwire will also be available for 256k1.
[/quote]

The goal is migrating off secp256k1. 

[quote="kloaec, post:11, topic:3485"]
Tripwire seems to exist only because of the belief that most coins and users will move to this new output type, to a point that residual unmigrated coins are irrelevant to the value of the system.
[/quote]

It is contingent on that yes.

[quote="kloaec, post:11, topic:3485"]
I disagree that this will ever happen
[/quote]

It is very ambitious. But that doesn't change there cannot be a benefit for the case where it does succeed.

> EDIT: i’m still interested in the % of migrated coins for you to see mandatory Tripwire as effective.

Percentage of what? Users need to adopt the new output type to reduce systemic threats of a secp256k1 break. More is better, and I cannot put a number on that.

The expected EC disabling is unrelated to that. It's about protecting against a hypothetical future where both secp256k1 and P-521 break.

-------------------------

jamesob | 2026-12-10 15:53:23 UTC | #14

[quote="sipa, post:1, topic:3485"]
The underlying principle, that a new output type should come with a built-in expectation of disabling **broken** cryptography

[/quote]

What is "broken?"

This is one of the foundational disagreements of your proposal with many current users of Bitcoin, and debatably the design of the protocol itself. This proposal asserts a binary definition of "broken." If the tripwire is tripped, the ECC scheme is "broken."

Set aside that that a "break," depending on its particulars, could leave secp256k1 a viable option for very many users - and indeed, given the characteristics of the alternatives (large witness sizes, reduced scriptability, etc.), maybe the *only* option.

Is secp256k1 "broken" if some actor can spend $50M on compute over months or years to capture the tripwire? What if my UTXO outputs hold <$10,000 in value? You'd be throwing the baby out with the bathwater.

-------------------------

Danblitz | 2026-12-10 15:57:00 UTC | #15

[quote="jamesob, post:14, topic:3485"]
What is “broken?”

[/quote]

Is broken enough for Apple, Microsoft and Apple to yank all ECC-256 certificates and speed to POQ, I know people here believe in conspirations but corporations don't do this kind of thing unless the risk is real, they don't spend money on big upgrades if they don't have to.

-------------------------

shinobi | 2026-12-10 16:02:59 UTC | #16

[quote="Danblitz, post:15, topic:3485"]
Is broken enough for Apple, Microsoft and Apple to yank all ECC-256 certificates and speed to POQ, I know people here believe in conspirations but corporations don’t do this kind of thing unless the risk is real, they don’t spend money on big upgrades if they don’t have to.

[/quote]

The economics of attacking an entire certificate authority chain, the benefits and costs, are completely different than attacking individual UTXOs whose only return is their economic value. 

Also, the organizational and logistical cost of certificate rotation are \~*nothing* compared to the costs we are going to have to deal with organizationally and logistically. 

Those comparisons are not 1:1 at all.

-------------------------

Specter1 | 2026-12-10 16:03:25 UTC | #17

The tripwire is on P-521, not secp256k1. P-521 has around 260 bits of security, so if someone breaks even one key for $50M, that's not a small weakening, the curve is basically gone. And it would only get cheaper after that.

I get the idea of a value threshold for small UTXOs, but I don't see how you pick the number. Nobody knows the real attack cost, it keeps dropping, and the threshold would be in BTC, not dollars. Also if most of the cost is setup and not per key, people could just split their coins under the threshold and we're back to the same risk.

-------------------------

shinobi | 2026-12-10 16:06:15 UTC | #18

[quote="Specter1, post:17, topic:3485"]
I get the idea of a value threshold for small UTXOs, but I don’t see how you pick the number. Nobody knows the real attack cost, it keeps dropping, and the threshold would be in BTC, not dollars. Also if most of the cost is setup and not per key, people could just split their coins under the threshold and we’re back to the same risk.

[/quote]

This is literally the entire reason for wanting secp256k1 as an option in P2MR, rather than being content with simply using existing output types. Any economic cost to breaking a key is not guaranteed (in fact almost certainly likely to NOT be) to be a static unmoving cost. Having the optionality to use secp256k1 but still retain a SHRINCS spending path is a way to have protection in such a dynamic environment that is fundamentally not possible with pre-existing output types.

-------------------------

Nuh | 2026-12-10 16:08:27 UTC | #19

[quote="sipa, post:1, topic:3485"]
Given how cumbersome and drawn-out such a migration is likely to be, it would be highly **desirable to only need to do it once**.
[/quote]
Isn't this the argument for P2MR + GSR?

[quote="sipa, post:1, topic:3485"]
Hash-based signature schemes like SHRINCS do well on cryptographic assumptions (as it relies only on SHA256 security) but lack practicality.
[/quote]
ECC did too but here we are. And implementations can have bugs. Why are we assuming that we can ossify Bitcoin safely without fixing Script for future developers to implement better things without new forks?

If the argument is "covenants are politically unacceptable", I wonder hypothetically; what will we do if SHRINCS turned out to enable covenants through a wild trick? do we just give up?

What happens if someone finds a formal proof of the security of SQISign? won't we want to be able to support that without another soft fork?

-------------------------

sipa | 2026-12-10 16:11:41 UTC | #20

[quote="jamesob, post:14, topic:3485"]
This is one of the foundational disagreements of your proposal with many current users of Bitcoin, and debatably the design of the protocol itself. This proposal asserts a binary definition of “broken.” If the tripwire is tripped, the ECC scheme is “broken.”
[/quote]

This is a fair point. Breaks come in a very wide range. Theoretical cryptographers may consider a galactic algorithm a break. More applied one may consider anything below n/2 bits a break. And for us it really just a question about costs. They're not all equal, and the responses to them very much matter.

I think it's worth distinguishing the tripwire itself here from the possibility of disabling P-521 through a separate consensus change.

The latter is subject to all sorts of social considerations and trade-offs. But for Tripwire itself we're clearly not talking about a hypothetical break, but about a scenario where some actually spent the effort and money on computing a DL, whatever the cost. To me, the point where someone can do that is pretty much the absolute upper bound at which confidence in the scheme would be completely gone. They've literally demonstrated that theft is feasible.

Even the economics don't work out for small-value UTXOs, I can't imagine confidence in the system to remain after a point where someone demonstrably shows they could steal.

-------------------------

Specter1 | 2026-12-10 16:19:53 UTC | #21

> This is literally the entire reason for wanting secp256k1 as an option in P2MR, rather than being content with simply using existing output types. Any economic cost to breaking a key is not guaranteed (in fact almost certainly likely to NOT be) to be a static unmoving cost. Having the optionality to use secp256k1 but still retain a SHRINCS spending path is a way to have protection in such a dynamic environment that is fundamentally not possible with pre-existing output types.

I think the core disagreement is about perspective: many of us here think as advanced users who can manage our own risk, while the proposal is designed for the large majority who can't or won't, and for the risk the whole system takes if we leave it as a choice.

If an attack comes, you need to move fast, and most people won't be ready. As an advanced setting in some wallets, maybe it's acceptable. But as a default, I don't think so, many wallets wouldn't even implement the SHRINCS path if they don't have to. A SHRINCS + secp256k1 hybrid would give that protection to everyone without them having to move. And for cheap everyday spends, P-521 + secp256k1 still holds if secp256k1 weakens, so people get time to move calmly instead of everyone rushing at once.

-------------------------

shinobi | 2026-12-10 16:20:26 UTC | #22


[quote="Specter1, post:21, topic:3485"]
The problem is that if an attack comes, you need to move fast, and most people won’t be ready.

[/quote]

What are you talking about?

Nothing is revealed until spending time, at which point you simple spend with the SHRINCS path instead of ECC. That is *the entire design purpose* of P2MR in the first place.

-------------------------

sipa | 2026-12-10 16:22:57 UTC | #23

You're assuming a fairy tale world where people don't reuse addresses and don't share xpubs with untrusted parties. I'm sure you are capable of doing so, but that is not the reality for most of the world, and it is irresponsible to design ignoring that reality.

-------------------------

Specter1 | 2026-12-10 16:24:18 UTC | #24

[quote="shinobi, post:22, topic:3485"]
Nothing is revealed until spending time

[/quote]

Sure, but how do you know other users won't spend through the ECC leaf and leak their key? Most people will keep using the cheaper path with whatever wallet they have, and with a fast attack or a reused key, that's all it takes

-------------------------

ChiefOfTheStack | 2026-12-10 16:25:14 UTC | #25

Shouldn't that be the responsibility of wallets and not the protocol?  I understand you don't trust some wallet devs, but that shouldn't be on the protocol layer.

-------------------------

Nuh | 2026-12-10 16:25:42 UTC | #26

Enable GSR and let people program whatever they want including delegating for miners (or someone else) to disable branches of their programs for security reasons.

Or enable OP_CAT so that people bridge their coins to a metaprotocol that actually has programability.

-------------------------

jamesob | 2026-12-10 16:31:51 UTC | #27

[quote="sipa, post:20, topic:3485"]
Even the economics don’t work out for small-value UTXOs, I can’t imagine confidence in the system to remain after a point where someone demonstrably shows they could steal.

[/quote]

Respectfully, latent in this statement is that we are now designing protocol chiefly to manage confidence rather than provide users with valuable options, flexibility, and programmability.

This feels like a significant departure from how Bitcoin has been developed up until this point.

-------------------------

ChiefOfTheStack | 2026-12-10 16:41:25 UTC | #28

I think the main issue with keeping secp256k1 by itself is if an xpub is leaked, and secp256k1 is significantly broken, an attacker can spend using that path even if the user only ever used P-521.  Is there a solution for that problem?

-------------------------

fjahr | 2026-12-10 16:43:02 UTC | #29

[quote="sipa, post:9, topic:3485"]
Most users don’t use open source wallets already. I don’t think your insistence is going to affect anyone.

[/quote]

This misses the point of my comment. I did not say we need to move people there. Tripwire can't keep users safe that download fake wallets without and open source components and even basic audits. Custodians have a fiduciary duty so they should include the PQC path to not end up in jail. Who are you targeting with tripwire if not users of self-custody?

-------------------------

AntoineP | 2026-12-10 16:46:10 UTC | #30

[quote="jamesob, post:27, topic:3485"]
This feels like a significant departure from how Bitcoin has been developed up until this point.
[/quote]

That seems completely made up. Bitcoin development has always been about carefully designing to maintain long term trust in the system and avoid negative externalities as much as possible.

-------------------------

sipa | 2026-12-10 16:47:41 UTC | #31

[quote="fjahr, post:29, topic:3485"]
Who are you targeting with tripwire if not users of self-custody?
[/quote]

I am primarily worried about closed-source self-custodial multi-coin wallets, and minor exchanges and service providers in less-regulated places.

-------------------------

Specter1 | 2026-12-10 16:52:19 UTC | #32

> Shouldn’t that be the responsibility of wallets and not the protocol? I understand you don’t trust some wallet devs, but that shouldn’t be on the protocol layer.

The protocol also sends a signal. Bitcoin already allows risky things, like dumb scripts or address reuse, but those mostly put the user's own coins at risk, not the system. A secp256k1 only path in a new output type built specifically for the PQ migration is different: wallets and users will read it as "the devs say it's safe", wallets will go for the easiest and cheapest option, and if most coins end up there an individual choice made at scale because it looks endorsed, becomes a systemic risk.

-------------------------

shinobi | 2026-12-10 16:54:57 UTC | #33

[quote="sipa, post:23, topic:3485, full:true"]
You’re assuming a fairy tale world where people don’t reuse addresses and don’t share xpubs with untrusted parties. I’m sure you are capable of doing so, but that is not the reality for most of the world, and it is irresponsible to design ignoring that reality.

[/quote]

I live in reality, where we have the Electrum protocol, a mechanism for address based balance queries that don't reveal xpubs. We've had it for over a decade.

-------------------------

shinobi | 2026-12-10 16:57:44 UTC | #34

[quote="Specter1, post:24, topic:3485"]
Sure, but how do you know other users won’t spend through the ECC leaf and leak their key? Most people will keep using the cheaper path with whatever wallet they have, and with a fast attack or a reused key, that’s all it takes

[/quote]

How do you know I won't secure more coins with the preimage "penispenispenis"? https://x.com/brian_trollz/status/2130537268532457904?s=20

-------------------------

Ozi | 2026-12-10 17:01:19 UTC | #36

That doesn’t affect the value of other people’s coins

-------------------------

Specter1 | 2026-12-10 17:12:21 UTC | #37

[quote="shinobi, post:34, topic:3485"]
How do you know I won’t secure more coins with the preimage “penispenispenis”? https://x.com/brian_trollz/status/2130537268532457904?s=20

[/quote]

Like Pieter told you, your own risky choice is your business. But as I said above, if the protocol leaves a risky path open, most people will take it as safe. This isn't about protecting people individually, it's about not letting a risk that should stay individual turn into a global one. In your case it's a risk you chose on purpose. In the other case, regular users will be led into the risky path without knowing it, and at scale that affects everyone's coins.

Regular users trust the protocol itself, otherwise they wouldn't buy bitcoin. Leaving secp256k1 open in a new output type built for this migration would mislead them about the risk.

-------------------------

Nuh | 2026-12-10 17:12:37 UTC | #38

What is the point of Script then? it leaves the anyone can spend open, let's remove Script entirely and only leave spending conditions pre-approved by the people who know better.

If all we are allowed to do is shuffle the signing keys and the multisig configuraitons and reluctantly some lock time, then we don't need Script for that.

-------------------------

shinobi | 2026-12-10 17:12:59 UTC | #39

So we're freezing old output types then? Cause those don't go away. I can still just secure my coins there, and A BUNCH OF PEOPLE DEFINITIVELY WILL based on this proposal. So what now?

Your entire line of argumentation is "To get people to not be vulnerable any more", this proposal COMPLETELY FAILS. So now what? We start moving on to freezing other output types?

-------------------------

Nuh | 2026-12-10 17:14:39 UTC | #40

I propose accrediting users and age verification too.

-------------------------

sipa | 2026-12-10 17:14:41 UTC | #41

Why does this proposal fail that?

-------------------------

shinobi | 2026-12-10 17:16:26 UTC | #42

All of the feedback for this proposal so far has substantially negative due to the mandatory nature of tripwire, and the lack of secp256k1. From what I see publicly, and know talking to everyone giving this feedback, none of us will move to this new output type if it doesn't offer those functionalities. 

That from my vantage seems like a widely held view at this point. The nature of this entire proposal is actively undermining its stated goal of getting people to migrate to it for protection against a shifting security model.

-------------------------

Ozi | 2026-12-10 17:20:59 UTC | #43

I think you underestimate how much you’re in the economic minority here @shinobi

-------------------------

Nuh | 2026-12-10 17:30:57 UTC | #44

Game theory 2.0. The economic majority has been decidedly all about doing absolutely nothing. Leadership can change that, but leadership should invest their credit and the last potential soft fork to enable safe ossification, not duct tape over an unproven rumors with a solution that is not actually guaranteed to stand the test of time. If it was possible to design a future proof solution, why wasn't it designed 10 years ago?

-------------------------

Specter1 | 2026-12-10 17:40:58 UTC | #45

I think the useful question is: if we pick one side and it goes wrong, which mistake could damage Bitcoin for good, maybe completely?

If the authors' design ships and the threat turns out to be overblown, we paid for extra complexity, higher fees, new code and some community friction. That's annoying, but it's recoverable. If everything turns out to be safe people can even go back to today secp256k1 addresses, since those never go away, or we can add a secp256k1 leaf later with another soft fork.

If the permissive version ships (standalone secp256k1, opt-in tripwire) and the attack turns out to be real and gets cheaper, a lot of wallets will have picked the cheap secp256k1 path, keys will leak, coins get stolen, and we end up in the steal-or-freeze fight. That's not recoverable.

The authors design has its own risks lower adoption among critics though I think that's a small share, since no proposal will ever satisfy 100% of people, more new code, maybe more bugs. But when one failure costs time, and the other is a systemic risk to Bitcoin itself, I'd rather pick the option whose worst case is the least bad.

-------------------------

jesseposner | 2026-12-10 17:41:47 UTC | #46

[quote="shinobi, post:42, topic:3485"]
That from my vantage seems like a widely held view at this point.

[/quote]

Assuming it is indeed a widely held view, I think the more important question is: *should* it be a widely held view? Oftentimes "public" and "widely held" views lack nuance and depth.

I think it's better to focus on the merits of the argument regardless of its perceived popularity. Public opinion is fickle and can change.

[quote="Nuh, post:44, topic:3485"]
Leadership can change that, but leadership should invest their credit and the last potential soft fork to enable safe ossification, not duct tape over an unproven rumors with a solution that is not actually guaranteed to stand the test of time.

[/quote]

It's going to be easier to find rough technical consensus, if we stick to steelmanning over strawmanning.

-------------------------

Nuh | 2026-12-10 17:47:31 UTC | #47

[quote="Specter1, post:45, topic:3485"]
If the permissive version ships (standalone secp256k1, opt-in tripwire)
[/quote]
It already exists. Unless you sunset them and confiscate the utxos that refuse to migrate.

If you want people to move, you have to make it so that they can do everything they can already do, and then more.

Anything else makes no sense whatsoever unless you combine it with confiscation.

-------------------------

Nuh | 2026-12-10 17:51:21 UTC | #48

[quote="jesseposner, post:46, topic:3485"]
I think it’s better to focus on the merits of the argument regardless of its perceived popularity. Public opinion is fickle and can change.
[/quote]

What is the merit of not shipping P2MR + OP_CAT or GSR? do we get to discuss that regardless of perceived popularity?

The reason people responding to this proposal is because they assume that the proposers have significant influence and their design may succeed by default.

If I am right, then it should be fair to ask whether that influence should be spent to push this proposal or actually fix Script in the generic way.

If I am wrong and they don't have that influence, then we are going to default to doing absolutely nothing. Unfortunately.

-------------------------

ArmchairCryptologist | 2026-12-10 19:20:33 UTC | #49

[quote="sipa, post:1, topic:3485"]
With that in place, a later softfork disabling P-521 is not confiscatory, as the disabling was always expected.

...

But if P-521 disabling is opt-in, I guarantee that many wallets and entities won’t opt into it at scale, just as many reuse addresses today.

[/quote]

Even though my knee-jerk reaction was that having Tripwire as opt-in would be fine, I think this part of the argument is the best reason for why it shouldn't be. Regardless of whether classical attacks on ECC turn out to be practical in the near future - and judging by the sudden rush to phase out P-256 from CA certificates, I'd wager it will be, though not necessarily economical for stealing Bitcoin - it seems increasingly likely that CRQCs will eventually threaten even P-521 and force a switch to a Bitcoin that exclusively uses PQ signatures.

We really do not want yet another debate about confiscatory changes and steal-or-freeze when and if that time comes, and the more UTXOs opt out of Tripwire and/or neglect to include a valid PQ spend, the worse this debate would be. Even if Tripwire is not intended to be activated, just having it should ensure that we can confidently reason about how an ECC break will affect the system as a whole, since it means that all funds stored with P2MR remain safe as long as ECC spends are disabled. If on the other hand a significant fraction of P2MR UTXOs opt out, we would more or less be back to square one, and as you point out, a lot of wallets might be inclined to leave it off by default "just in case".

-------------------------

Jonny1000 | 2026-12-10 19:48:16 UTC | #50

[quote="sipa, post:1, topic:3485"]
But if we do succeed, I sure as hell hope we won’t need to go through the same thing again should secp256k1 and P-521 both break.

[/quote]

Personally I do not feel that strongly on the tripwire, I would be happy with or without it.

Part of the reason is that this potential secp256k1 crisis is really bad. I understand the desire to avoid another crisis with P-521, but the second crisis would be many orders of magnitide less severe than the first one. Maybe in terms of the number of coins, over 1,000x smaller. (Because this time we would have a hash based option from the start and people upgrading to P2MR want to be as safe as possible, which is why they are using it).

Therefore, not sure its worth having such strong views on it, as its not that important compared to the issue we are facing now.

-------------------------

ChiefOfTheStack | 2026-12-10 20:36:02 UTC | #52

So I don't see what this issue is having optionality, it will help get consensus, give power users what they want, and make it more flexible in case all of this panic is irrational. Lets all be honest here, most users store their bitcoin with a custodian, and custodians should have their cold storage set up on the SHRINCS+P-521+secp256k1 and skip the ECC leaf all together.  Will all of them, no, and we should call them out for it.

Closed source wallets are going to be a problem, we know that. Most people get their coins lost by simple phishing attacks and insecure seed phrase storage. I don't think that is a justification to push something through that does not have broad consensus.

-------------------------

Specter1 | 2026-12-10 21:00:32 UTC | #54

[quote="ChiefOfTheStack, post:52, topic:3485, full:true"]
So I don’t see what this issue is having optionality, it will help get consensus, give power users what they want, and make it more flexible in case all of this panic is irrational. Lets all be honest here, most users store their bitcoin with a custodian, and custodians should have their cold storage set up on the SHRINCS+P-521+secp256k1 and skip the ECC leaf all together. Will all of them, no, and we should call them out for it.

Closed source wallets are going to be a problem, we know that. Most people get their coins lost by simple phishing attacks and insecure seed phrase storage. I don’t think that is a justification to push something through that does not have broad consensus.

[/quote]

Agreed on cold storage. But the issue is everyday spending: the triple hybrid is heavy, so people will use the cheapest leaf. If that’s secp256k1 alone, that’s where keys leak at scale. P-521 + secp256k1 gives a cheap path that keeps secp256k1’s without depending on it alone, since an attacker would need to break both. And if they ever weaken, the tripwire cuts that leaf off while coins stay safe behind the PQ leaf.

-------------------------

rajwinder | 2026-12-10 21:54:49 UTC | #55

There's a third possibility: battle-hardened secp256k1 remains fine but the new schemes turn out to have weaknesses or are compromised by design. We shouldn't discard what Satoshi chose and has withstood the test of time.

-------------------------

Specter1 | 2026-12-10 23:59:07 UTC | #56

To be clear about what the tripwire does and doesn't do:

It doesn't stop a silent attacker, someone who breaks the curve and steals without ever producing a signature for the NUMS point. In P2MR, what limits the damage is that keys stay hidden until spent, and that every tree has a SHRINCS leaf.

With a SHRINCS leaf, a break doesn't mean a rush: people just stop using the ECC leaf, and coins stay safe where they are. Without one, the only way out is the leaf the attacker can break.

The tripwire is what makes that SHRINCS leaf universal. Consensus can't enforce it, but if ECC leaves are expected to be cut, no serious wallet will skip it. Without that expectation, many wallets won't bother, and on the day of a break their users rush to move coins in congested blocks while the attacker keeps stealing.

Once the break is proven, ECC leaves are cut for everyone, including users who don't follow the news or run old wallets. Without the tripwire, we'd end up having the freeze-or-not debate again, in the middle of a crisis, with an unknown amount of coins at stake, since users would have assumed ECC leaves were safe.

It also matters for confidence. Without it, the market's message is: "it's possible now, and nobody knows what happens next." With it: "we planned for this, P2MR coins are safe." Same break, very different reaction.

Advanced users will move in time either way. So the choice is: if ECC breaks, do we want a few early victims while everyone else stays safe, or a large share of P2MR coins whose only way out is the leaf the attacker can break? Making a few users happy today isn't worth a systemic risk tomorrow.

-------------------------

Specter1 | 2026-12-11 03:48:47 UTC | #57

Not perfect, but it might give a simpler picture of how I see it.

![93cd5e82-2a1b-4f30-87e5-837bb5735b67|690x431](upload://hAdDRMuWhMBTyJXO4qR4tYWzCFH.jpeg)

The left side relies on one risk: wallets neglecting SHRINCS because it costs them time and money. The leaf is nearly free on-chain, but not for wallets: they can't generate addresses from an xpub anymore, and they have to build and test SHRINCS signing and backups that almost nobody uses. The cost is theirs, the benefit is shared, so many will pick what's simpler and cheaper.

It's a prediction, but Taproot fits it: supported by nearly every major wallet, still under 10% of spent inputs after five years, because nothing required it. Without the tripwire, SHRINCS would be in the same position: never necessary for a wallet to work, and for users, every year without an attack makes cheap ECC feel safer.

And even if wallets adopted SHRINCS on their own, the tripwire means Bitcoin never depends on P-521 for good: if it breaks, we cut those leaves and coins fall back on SHRINCS, which only relies on SHA-256

SHRINCS is insurance ; useless until the day it's needed. Every year without an attack makes people more confident in ECC, while the actual risk doesn't go down. The tripwire is what makes wallets take that insurance before it's too late.

In the end, either the protocol sets the incentive, or we put the whole burden on wallets. Whether they're companies or volunteer projects, they compete on simplicity, speed and fees, not on protection against a threat nobody can see yet. Even without any bad intent, SHRINCS would naturally slip down their priority list.

Until an attack happens, SHRINCS will stay in the background: higher fees, more complexity, newer code. We don't want the ecosystem to start growing only after an attack. We want it to start now, so that in a few years, wallets and tools are mature, users know how to use them, and everything is ready when it's needed.

-------------------------

alexfkqxl10590 | 2026-12-11 08:52:58 UTC | #58

I've been following the debate over whether the tripwire should be optional for several days now, and I fully support your approach.

As a coin holder, I want to be sure that if ECC is ever broken, my coins stay mine and attackers can't take them. An escape hatch that keeps ECC spending possible defeats that purpose: it leaves an open door at exactly the moment it matters most.

I understand that many people are uneasy with this, and that it's hard to accept that ECC may one day be broken. But we should plan for it now, while we have time to do it calmly, rather than after the fact.

-------------------------

btchodler | 2026-12-11 10:24:04 UTC | #59

Personally I am in favor of a tripwire and I'm not sure I'm going to use an ECC leaf without one. I have my watch-only sparrowwallet connected to my node, and the xpubs just sit in an open file. 

Malware and hackers exploiting 0days used to target private keys, now I have to worry about 'decrypt later' attacks against my pubkeys.

Nothing in this industry treats pubkeys as private material. And that's why I agree that tripwire is a wise decision. But it needs better communication, the tripwire is mostly for show and a softfork is expected to disable the ECC leaf before it gets triggered. You're supposed to have a PQ leaf so it's not confiscatory!

Then comes the consensus part. I think dragging this discussion on for months is potentially very damaging. Compromises need to be made.

I understand that the fear is that wallets might opt for the lazy option and not provide a PQ leaf if there is no tripwire.

But if the no-tripwire solution comes in form of a different output type, then these service providers will be easily identifiable. They can be nudged to implement a PQ option with tripwire, which should be doable since there will be enough high quality opensource code.

And blockexplorers can give a warning for these outputs similar to how mempoolspace tells you how you could have saved x% of fees with a different output type. Exchanges can also give a small warning when withdrawing to such outputs.

So I think it's doable with a strong awareness campaign. The no-tripwire output should also allow a secp256k1-only leaf (and obviously shrincs and P-521; we cannot gimp the output type) because that's what these people seem to want the most.

-------------------------

Specter1 | 2026-12-11 18:05:39 UTC | #61

A simplified picture for those who aren't sure how the tripwire works and worry it means freezing coins or losing funds. This is my own diagram , not something from the authors.

![983987bf-d660-4101-9bd5-6622f4cb21a0|690x388](upload://mCC49BMXC7S1QdKzLqglhQieXzm.jpeg)

-------------------------

Danblitz | 2026-12-11 20:06:17 UTC | #62

Just a question, wouldn't be easier to ban somehow address reuse of the ecc leaf? isn't the same a sha-256 of the public key? I wouldn't even use it otherwise, to me is more secure an address that I don't reuse.

-------------------------

moonsettler | 2026-12-11 20:09:00 UTC | #63

[quote="Specter1, post:45, topic:3485"]
If the permissive version ships (standalone secp256k1, opt-in tripwire) and the attack turns out to be real and gets cheaper, a lot of wallets will have picked the cheap secp256k1 path, keys will leak, coins get stolen, and we end up in the steal-or-freeze fight. That’s not recoverable.
[/quote]

People can lock their coins to weak brain wallets today as well. Lots of people did. Lots of coins were "stolen". Did we make a fuss about it?

-------------------------

Specter1 | 2026-12-11 20:31:06 UTC | #64

[quote="moonsettler, post:63, topic:3485"]
People can lock their coins to weak brain wallets today as well. Lots of people did. Lots of coins were “stolen”. Did we make a fuss about it?

[/quote]

Brain wallets were never the default in mainstream wallets, you had to go out of your way to use one, and wallets had no reason to promote them. It was a personal choice, so the risk stayed individual. A standalone secp256k1 leaf is the opposite cheaper and simpler, so wallets have every reason to make it the default, and users have every reason to go along with it.

Here it's different. Either the protocol sets a safe default, or we count on wallets to do it, and their priorities are simplicity and low fees, not a threat nobody can see yet. Which one would you rather rely on? And if the protocol allows a standalone secp256k1 path for something as sensitive as signatures, people will just assume it's fine.

Leaving it to wallets works for advanced users a small share who follow this closely and will probably move their coins in time. That won't be the case for most people. Someone buying bitcoin doesn't have the time or the interest to study the protocol end to end. They trust the people building it to have made the safe choice the same way you trust your car's brakes without checking how they were designed.

-------------------------

moonsettler | 2026-12-12 02:55:56 UTC | #65

[quote="Specter1, post:64, topic:3485"]
Here it’s different.
[/quote]

Not really. Doing non-standard things and getting rekt. Same thing. A separate BIP can detail the standard construction of the script tree. Wallets adhering to that can use standard libraries. There is no moral hazard in the non-coercive approach.

-------------------------

gmaxwell | 2026-12-12 06:20:10 UTC | #66

I strenuously dispute the claim that wallet have a priority of low fees.  Wallets have systematically caused users to pay unnecessarily high fees because it's the user that pays not the author and the alternative of lower fees risks higher support overhead. Essentially every wallet available (including Bitcoin core) systematically overpays by default.

I expect wallets to largely 'over-secure' to the extent that it's possible with the new features: no wallet author will get tarred or sued for wasting user's money on an 8kb signature to secure $1-- but they will if their choices cause some cracker to take the coins.  To be clear I don't consider this a problem for the protocol to solve, beyond providing enough flexibility that they aren't forced to over-secure.

The concept of making something that can't be used insecurely might be worth discussing if it were possible. But it is not, not even close. Just look at the last few months: Coldcards with seeds that were secretly folgers crystals, Ledger wallet's BIP340 that used folgers crystals for the nonce even though BIP340 specifies a safe randomless nonce function, multiple HWW with cellular modem implants, Electrum transferring the users funds to attackers on fee-bump (and most reachable electrum servers being malicious), and so on.  These sorts of errors dwarf the kind of improvements that you can hope for by dictating script construction.

These kinds of issues are invisible, which makes them more important to engineer out-- and effort was put into things to do so (e.g. BIP340 specifying the signing algorithm).  By contrast the exact best shape of scripts being discussed here is more subjective and much more visible. If a wallet uses a bad script shape it will be visible and can be addressed in the market. At the edge cases users will sometimes make bad choices and suffer losses-- and this is inherent in a system that prioritizes self-sovereignty.  We start from the base premise that Bitcoin is used by informed consenting adults.  It might not always be strictly true, but its part of the premise and the whole thing is a bit pointless if it's not broadly true. If that isn't appealing for you you may prefer to use a custodian or USD with paypal-- which have numerous "*protections"* against using your money the "*wrong"* way.  :smiley:

There a big difference between avoiding footguns and straightjacketing the user so they can't do anything you didn't approve of in advance-- making the best thing easy, making it possible to qualify correctness, measure that you are getting what you thought you got, etc...  Proposals that confine usage in consensus rules are more like the latter.

Being permissive in protocol rules makes it *easier* to provide good options to the user (including ones that might involve choices you might consider "insecure" because the values being secured are insubstantial compared to the potential TX fees-- bitcoin's security is partially economic-- based on a ratio of attack cost to payoff--, and tradeoffs due to cryptoanalytic advances may make more of it economic in the future). It's also aligned with the ethos which is that no one but you gets to decide how you use your bitcoin.

**IMPORTANT NOTICE**: By responding to my message you hereby grant a nonexclusive, irrevocable (except as below), royalty-free, fully paid-up, worldwide patent license to make, have made, use, sell, offer for sale, and import implementations of Bitcoin (defined as any open and public system stemming from the Bitcoin genesis block) under any patent claims that you or your employer(s) have the authority to license and that are necessarily infringed by implementing any technique you have proposed on this forum, the Bitcoin development list, or in the Bitcoin Core repository. You may, at your option, terminate this license for any party that brings or threatens claims over any implementation of Bitcoin. You further certify that if you have actual knowledge of any patent encumbrance relevant to your proposals, you will disclose it, and agree that concealment of such an encumbrance as part of these standard-setting discussions constitutes serious misconduct.  If you do not wish to accept these terms you do not need to respond to this post.

-------------------------

kloaec | 2026-12-12 06:46:54 UTC | #67

[quote="gmaxwell, post:66, topic:3485"]
I strenuously dispute the claim that wallet have a priority of low fees. Wallets have systematically caused users to pay unnecessarily high fees because it’s the user that pays not the author and the alternative of lower fees risks higher support overhead. Essentially every wallet available (including Bitcoin core) systematically overpays by default.

[/quote]

Correct, Liana wallet is an example of that. We did not implement fractional fee rates, our, and our users' priority is safety.

[quote="gmaxwell, post:66, topic:3485"]
I expect wallets to largely ‘over-secure’ to the extent that it’s possible with the new features

[/quote]

THANK YOU. This is what every wallet dev is asking at the moment, let us come up with the scripts, don't force things on us.

Anyways, back to the OP about ECC disabling.

It seems clear to me that the tripwire won't be tripped, and the disabling will be a political soft fork again, likely contentious (because of the need to agree on the definition of "broken"). Therefore, Tripwire fails at its goal of selling z-addresses as safe against ECC or QC breaks. It will likely disable things too late if ever, while users will believe being safe BECAUSE they were sold on the idea of z-address=safe. As @gmaxwell also pointed out, Script isn't where the average Joe loses their coins, wallet devs make sure to enforce sensible designs for regular users, often hiding advanced, footgun-friendly features.

If I am correct in my interpretation of Tripwire to offer a "safe" Bitcoin experience, and assuming users who are concerned with imminent threat WANT to be using quantum-safe and ECC-broken-safe addresses, then give them that. An address type that enforces the use of PQC on all paths, so even if the descriptor is public, they aren't at risk. That should be the "z-address".
For everyone else, offering a P2MR with whatever Script the wallet devs feel confident using seems to be the way forward.
To be clear, this means 2 new address types. The "100% safe, now" type, and the "may have PQR leaves, may not" type. No confusion for the users.
Yes, spending will be more expensive, but that is the cost of safety against theoretical ECC breaks.

I also understand the idea of not having "most coins" behind the "z-address" is what concerns its proponents, but that is irrelevant and coercive IMHO, and won't get rough consensus. I believe price should be irrelevant to the technical discussion. I believe the "systemic risk" mentioned is addressed by offering a pure PQR address type.

I'm not suggesting to go this way, I am personally in favor of just adding an op_shrincs, but I want to make steps to address what i understand as the concerns of the Tripwire proponents.

-------------------------

xstoicunicornx | 2026-12-12 07:18:55 UTC | #68

[quote="alexfkqxl10590, post:58, topic:3485"]
As a coin holder, I want to be sure that if ECC is ever broken, my coins stay mine and attackers can’t take them. An escape hatch that keeps ECC spending possible defeats that purpose: it leaves an open door at exactly the moment it matters most.

[/quote]

this does not require employing mandatory tripwire though

-------------------------

kloaec | 2026-12-12 07:32:17 UTC | #69

[quote="xstoicunicornx, post:68, topic:3485"]
this does not require employing mandatory tripwire though

[/quote]

I will add: Tripwire doesn't guarantee protection either. It may never activate, despite people getting coins stolen. :man_shrugging:

-------------------------

Specter1 | 2026-12-12 14:05:04 UTC | #70

Fair enough on fees, I take that back. And yes, wallets would rather over-secure than get blamed for a theft. But I don't think that means anyone will sign with 8kb every day. Wallets will keep using the cheapest ECC path. If they over secure, it'll be by adding a backup leaf, and then the tripwire costs them nothing. It only matters for the ones that wouldn't bother.

I agree that avoiding footguns is about making the best option the easy one. The thing is, a standalone secp256k1 path would be the easiest of all: already in every wallet, and the cheapest. If the protocol allows it, wallets and users will read that as "this is fine". That's the opposite of making the best option easy.

I'm not saying Bitcoin can be made impossible to misuse. Anyone who wants to take more risk should be free to. I just think the default should be safe for the average user, because the same choice made by millions of people stops being an individual risk. Even more so if the curve everyone defaults to is the one that ends up weak.

Without the tripwire, wallets have little reason to take care of their SHRINCS path. Sure, with or without it, most spends will go through ECC and SHRINCS will rarely be used. The difference is that with the tripwire, a broken or missing SHRINCS leaf means locked funds once ECC is switched off, so wallets have to get it right. Without it, nothing forces them to, and a broken or missing leaf goes unnoticed until the day it's needed.

About visibility, correct me if I'm wrong, but I don't think a bad script shape shows up on-chain. You only see the Merkle root until someone spends, and even then the other branches are just hashes. Closed-source wallets and custodians are hard to check as well. Sure, people should pick reliable wallets, but most just don't look.

For small outputs, P-521 isn't that heavy. By your own numbers it's about 2x a secp256k1 spend (3x hybrid), while stateless SHRINCS is 20-29x bigger than that. Small amounts stay worth spending without needing a secp256k1-only path. But P-521 being cheap doesn't mean wallets will adopt it.Taproot is cheaper than P2WPKH, yet years later most outputs are still P2WPKH and only around 8% of spends use Taproot. Most users don't pick, their wallet does. Some wallets don't even let you choose the address type when you create one.

And "no one but you decides" is already a bit relative today. Plenty of wallets hide risky features behind advanced settings so regular users don't stumble on them. That's a default too. I'm just arguing for the same thing one level down: a safe default, with the riskier options still there for whoever goes looking. Even with the tripwire, as Luke Childs pointed out, you can build an ECC-only path that never gets disabled, by using a publicly known key for the SHRINCS half of a hybrid leaf, at the cost of about 550 extra bytes.

In the end, leaving it to wallets is still a protocol decision. The question is whether we leave this to wallets and users, or let the protocol set the incentives. Advanced users will be fine either way, they'll check what their wallet does and move if needed. The people at risk are the ones who don't follow any of this and just trust their wallet's defaults. Wallets pick defaults that suit them, which is fair. If every wallet is careful, it doesn't matter. But if some aren't, we find out on the worst possible day.

-------------------------

Specter1 | 2026-12-12 14:37:24 UTC | #71

The tripwire was never supposed to be guaranteed to trip. My guess is that whoever breaks ECC first will be a research lab or an academic team rather than an attacker, since that's where the compute and the models are. If they publish, the tripwire does its job and nobody has to argue about what "broken" means. If it's an attacker, then yes, we need a soft fork, but the SHRINCS way out is already there in any wallet that did things right, tested and audited, so people who don't follow any of this don't have to panic.

Without the tripwire, everyone is exposed until some soft fork that nobody can schedule. With it, if secp256k1 goes first, people on P-521 still have time to move calmly.

You also said wallets will over-secure anyway. If so, the tripwire costs you nothing, you'd add a SHRINCS leaf regardless. It only changes things for wallets that wouldn't.

About your idea of a pure PQC address type: every spend would cost anywhere from about 4x (stateful SHRINCS) to over 20x (stateless) an ECC spend, so outside of cold storage almost nobody will use it. That's fine, SHRINCS isn't meant for everyday spends. It's there for the day ECC fully breaks, and on that day the cost won't be a choice anymore.

But if a pure PQC type sits next to a cheaper secp256k1-only P2MR, most people will end up on the cheaper one, so the systemic risk is still there. Millions of coins stolen at once would hurt everyone, including the people who picked the safe option.To me that's a trust problem, not a BTC price one. One person risk is supposed to stay their own in Bitcoin, and a weak default used by millions breaks that.

In the end, someone has to make this call, either the protocol or the wallets. I'd rather it be the protocol.

-------------------------

Danblitz | 2026-12-12 15:28:23 UTC | #72

[quote="Specter1, post:71, topic:3485"]
About your idea of a pure PQC address type: every spend would cost anywhere from about 4x (stateful SHRINCS) to over 20x (stateless) an ECC spend, so outside of cold storage almost nobody will use it. That’s fine, SHRINCS isn’t meant for everyday spends. It’s there for the day ECC fully breaks, and on that day the cost won’t be a choice anymore.

[/quote]

can't we increase the block size? with this, double it or so? it will be a hard fork but is a once migration.

-------------------------

KaixuanZ | 2026-12-13 01:35:14 UTC | #73

Is it possible to force implementing both ECC256/P-521 and SHRINCS? So that the tripwire is still optional (but recommended by default) and also the wallet developers have to implement the SHRINCS branches

-------------------------

RaoulMartyn | 2026-12-13 04:03:20 UTC | #74

Hey folks.

Without having read every message in this thread, one can already tell that there seems to be an important disagreement between what we could call two camps: the one that advocates for mandatory trip-wire, and the one that advocates for it to be opt-in.

Without delving into the details/arguments of each camp, let's just ask ourselves: how could we move forward with a proposal that both camps would accept? Otherwise we may never be able to reach consensus.

Two things have popped in my mind on how to get there (beware, these options means each camp needs to compromise):

* Make trip-wire opt-out instead of opt-in. The default is still the "safe" way but there's a way to use the new constructs without using the trip-wire. I predict that this option won't be liked by the camp that prefers trip-wire to be mandatory, because they will say that this approach is kinda essentially the same as the opt-in one.
* Make trip-wire mandatory for BTC amounts higher than some threshold. The best argument I've found for why this approach is not desirable is because the threshold would need to be denominated in BTC, which means that if the market value of BTC changes dramatically, this number might become too high or too low. However, if having this approach makes the PQ-safe soft-fork achieve consensus earlier, I think it's better than nothing? Future soft-forks could be proposed to modify this threshold. And if you were to ask me what amount would I choose, I'd say 1 BTC. It's kind of easy to assume that wallets higher than this amount would be the most interested ones in being safe, even if they sacrifice on high fees. However, for amounts lower than 1 BTC, it starts to be debatable whether the UTXOs are worth protecting, because the attacks to them might not even be worth it (from the attacker's perspective).

Feel free to propose other schemes which might get both camps to agree.

-------------------------

pinheadmz | 2026-12-13 16:13:27 UTC | #75

@sipa taproot requires at minimum a bip340 (public) key to create a valid output, whether or not you ever intend to spend with that key. If there were a way to create a new output type that guarantees a SHRINCS key in the same way, would there still be a need for tripwire (assuming that output also permitted some EC)?

-------------------------

sipa | 2026-12-13 16:52:21 UTC | #76

I'd say there are two purposes of a tripwire:
* Ability for people to get some secp521r1-break-protection for their own outputs, by signalling a branch can be disabled without loss of funds. Opt-in tripwire suffices here.
* Incentivizing having a SHRINCS path, and making it clear that disabling is expected, such that it is possible to remove the dependency on the secp521r1 assumption from the ecosystem without confiscation. The alternative, if there is substantial secp521r1 usage and a sudden unexpected break on it, might be a disastrous split in the ecosystem where those coins get burned in the dominant surviving fork, undermining Bitcoin's value proposition. Opt-in tripwire might suffice here if it is adopted widely, but I would prefer the tripwire covering all secp521r1 usage if that is acceptable.

As far as I know, there is no way to force the existence of a SHRINCS branch. Even fancy ZKP techniques do not prevent the creation of a branch and then throwing away the key. A P2TR output also does not do that for secp256k1; outputs are not required to have a (usable) inner public key, as a NUMS point can be used. And forcing the existence or usability of the branch isn't the goal; the point is making sure secp521r1 disabling isn't considered confiscation.

-------------------------

conduition | 2026-12-13 17:09:57 UTC | #77

Hey @sipa, thank you for making this and trying to assuage the moral panic. As you know, I have been highly supportive of the need for a Tripwire for a while now, and my stance on that has not changed. My stance is that if a cryptographic assumption is proven breakable, with _any_ amount of real-world resources in our universe, it ought to be phased out, because a scheme which is not secure for one person can easily become insecure for many people. Tripwire codifies that need for agility into consensus, so that everyone is running code which holds one-another to account for this shared expectation. 

I would like to expand on your reasoning a little, and emphasize the underlying motivation you cite:

[quote="sipa, post:1, topic:3485"]
Tripwire is just there to codify that expectation. It isn’t a security mechanism in itself, as no adversary is going to trip it. **Its goal isn’t even to be triggered**, but to remove any doubt that P-521 *will* be disabled in case of a complete break, even if it comes too late to protect anyone’s coins. Users therefore need to prepare by keeping a backup PQC branch around. With that in place, a later softfork disabling P-521 is not confiscatory, as the disabling was always expected. Ultimately, it is there to align incentives.
[/quote]

Envision a world where we deploy ECC on P2MR with no tripwire, as in @jamesob's [Hashcover proposal](https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559/). 

Let's discard the world where NSA, google, anthropic et al are all lying about having an attack, because besides being unrealistic it isn't a future we need to prepare for. Assume the NSA's warning had merit, and there does in fact exist a practical, classical attack on ECC. Or perhaps assume that someone finds a new quantum algorithm that brings ECC within range of real world quantum computers. 

However it happens, imagine that an attack is published and ECC security is demonstrably weakened. The Bitcoin community would ideally disable ECC on P2MR to save coin holders who have exposed their ECC public keys. But doing so would ignite fierce consensus debate, because it would confiscate coins: According to the consensus rules we _all agreed to deploy,_ using ECC on P2MR with no fallback leaf was acceptable, so people will do it, and would be completely in-the-right to do so. There was no codified contract enforcing that a PQ backup leaf was necessary. Worse: We wouldn't even be able to measure how many coins would be confiscated by such a change, making evidence-based debate impossible. 

The result will be a vulnerable primitive stays enabled, and large numbers of users - who ostensibly and perhaps internally believed they had moved their coins to a more secure address format - are robbed openly. Public perception will be that Bitcoin was hacked, and devs took no action - because they couldn't.

As i see it, Tripwire is a solution to this problem, not because it forces anyone to do anything, not because it disables ECC in time to save anyone's coins, but because **it completely negates future consensus debate** for what I hope would be a universally agreeable change (disabling provably broken cryptography). 

My response to those (@shinobi) who say "But it gives a well-resourced actor power to affect the functionality of my coins!":

In cryptography we try to design systems that are secure against even the most well resourced attackers on the planet. Tripwire is a way of demonstrating that this level of security no longer holds for ECC, and thus that we should collectively discard it, because it is irrational to rely on a cryptosystem that is secure for only _some_ people and not others. Security should be the upper limit of whatever humans are capable of breaking, scaled up by many orders of magnitude. 

The [draft of Tripwire](https://groups.google.com/g/bitcoindev/c/o0fF8tYMU8c) that i shared to the ML uses a fixed NUMS point, and so is subject to long-exposure attack, but I think it'd be equally viable to rotate the NUMS point every N blocks, thus making a tripwire proof a proof of a short-exposure attack, which is more expensive to produce and thus all the more convincing than a proof of a long-exposure attack. I don't think that's necessary, but wanted to point it out as I've heard a lot of misunderstandings voiced about what tripwire does and doesn't prove. 

--------------

I do worry that the current debate about tripwire, P521 vs secp, and the doubt regarding NSA's announcement, puts us all in a chaotic position of needing to debate which primitives we trust.

If node runners can't agree on what "security" means (in a technical sense), then I don't see how the network can function or survive. We're already seeing people bootstrapping and advertising vibe-coded forks of core. I expect there will be another fork war if debate persists in this fashion.

Perhaps it would be better to allay this outcome by deploying the bare minimum of what everyone seems to agree is reasonably secure: P2MR + SHRINCS, but without any ECC support, AKA "P2QR". If NSA's announcement turns out to be smoke, it'd be trivial to re-deploy new ECC later if we want. It does mean that migration to P2MR would be painful and expensive, but at least it would give us a path through the controversy.

-------------------------

harding | 2026-12-13 21:02:32 UTC | #78

[quote="sipa, post:76, topic:3485"]
the point is making sure secp521r1 disabling isn’t considered confiscation.

[/quote]

Would it be sufficient to require the ECC-using merkle leaves commit to a ~~taptweak~~ tagged hash of "I accept that this script may be rendered inoperable at any time, possibly without warning, and it is solely my responsibility to ensure that I have a working alternative non-ECC script."  (Or something to that effect.)  That's a Ricardian contract to accepting the risk, making the disablement not be confiscation.

I think putting legalese in consensus is silly, but I'm also unconvinced that the Tripwire as designed is logically sound: anyone who believes an ECC break is a risk will provide a non-ECC alternative spend path, Tripwire or not; conversely, anyone who doesn't believe an ECC break is a risk has no reason to worry about the Tripwire; therefore the Tripwire does not bias behavior.  I also think that putting a warning about disablement in consensus has no significant value over just putting a warning in the BIP (people who pay no heed to the BIP are also unlikely to pay heed to required strings), but it's essentially costless and seems to me that it accomplishes the stated goal.

-------------------------

Specter1 | 2026-12-13 17:49:11 UTC | #79

```
P2MR + SHRINCS, but without any ECC support, AKA “P2QR”. If NSA’s announcement turns out to be smoke, it’d be trivial to re-deploy new ECC later if we want. It does mean that migration to P2MR would be painful and expensive, but at least it would give us a path through the controversy.
```

Two things I'm wondering about.

Without any ECC leaf, every spend on P2MR goes through SHRINCS, which is far heavier: roughly 650 txs per block with the stateless path. If blocks fill up, fees won't scale linearly so I'd guess a lot of people, especially small holders, just stay on the old formats. Even those who move to SHRINCS out of fear at first will probably drift back to the old formats to save on fees once nothing happens for a while, the Thanksgiving turkey problem. And those are the coins that stay exposed.

Also, how would we decide to add ECC back later? From now on, nothing is really certain anymore.In six months we might learn the issue isn't as serious as we thought, and everyone agrees secp256k1 looks safe again, and then a real, concrete advance a year later. There's no date where the risk fully goes away, and no proof that could settle it. Without a clear criterion, we'd just follow whatever news comes out.

That's partly why I still like hybrids you're not betting everything on one curve, and you still get a secure option without filling up blocks.

-------------------------

sipa | 2026-12-13 18:02:33 UTC | #80

[quote="harding, post:78, topic:3485"]
Would it be sufficient to require the ECC-using merkle leaves commit to a taptweak of
[/quote]

Required, or optional? If it's required, I don't really see how it's different from our current proposal, apart from making the text explicit. If it's optional (i.e., you can choose to opt in or opt out of being subject to the disabling) that can just be flag bit somewhere, as it doesn't really need a legalese consent.

[quote="harding, post:78, topic:3485"]
therefore the Tripwire does not bias behavior.
[/quote]

This is a good point and at least partially true. But I'm not entirely convinced, as I think there is a weak tragedy of the commons here.

Someone may hold the view that a sudden, unexpected, and complete break of the cryptography actively used by Bitcoin is a low likelihood but non-negligible probability, and that if this happens, Bitcoin's value proposition is likely to be severely undermined. They would like to prevent this, or reduce the probability of this happening, but they cannot do so alone as they can only control their own coins. They may agree to a pact to take the effort to safeguard their coins against this event, but only if everyone else does the same. If others do not participate, they may prefer to just accept the risk this event does not occur, and not even bother with the effort needed to make their coins safer from such an event if it is a lot of work to do so.

I see a consensus rule that couples all secp521r1 usage to an expectation to have a SHRINCS path, as a tripwire is, as the way that agreement is made. If there is no consensus for it, so be it, and we collectively accept the potential for higher damage in case of such a cryptographic break.

-------------------------

sipa | 2026-12-13 18:17:40 UTC | #81

Oh, I think I understand now, @harding. You mean keep the expected-disabling, remove the tripwire, and instead require the Ricarding contract.

I guess that's consistent, but hard to defend I think. It would need extra mandatory on-chain bytes (a hash of the text? the text itself), and likely be added directly by wallet software etc. without user knowledge.

-------------------------

sipa | 2026-12-13 18:20:42 UTC | #82

[quote="conduition, post:77, topic:3485"]
Perhaps it would be better to allay this outcome by deploying the bare minimum of what everyone seems to agree is reasonably secure: P2MR + SHRINCS, but without any ECC support, AKA “P2QR”.
[/quote]

I agree with almost everything in your post here, but not with this. My goal (see [here](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/29)) in the short term is working towards getting people off secp256k1. Giving a SHRINCS option doesn't achieve that at all in my opinion, because SHRINCS is not practical for actual usage (due to size and lack of features).

-------------------------

Phlebas | 2026-12-13 18:56:47 UTC | #83

[quote="sipa, post:82, topic:3485"]
I agree with almost everything in your post here, but not with this. My goal (see [here](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/29)) in the short term is working towards getting people off secp256k1. Giving a SHRINCS option doesn’t achieve that at all in my opinion, because SHRINCS is not practical for actual usage (due to size and lack of features).

[/quote]

I know you stated it somewhere in the middle of your opening post with slightly different wording. But this makes it crystal clear.

-------------------------

shinobi | 2026-12-13 19:01:39 UTC | #84

[quote="conduition, post:77, topic:3485"]
My response to those (@shinobi) who say “But it gives a well-resourced actor power to affect the functionality of my coins!”:

In cryptography we try to design systems that are secure against even the most well resourced attackers on the planet. Tripwire is a way of demonstrating that this level of security no longer holds for ECC, and thus that we should collectively discard it, because it is irrational to rely on a cryptosystem that is secure for only *some* people and not others. Security should be the upper limit of whatever humans are capable of breaking, scaled up by many orders of magnitude.

[/quote]

This completely ignores 1) the fact that unlike conventional systems where the value of breaking a key has many derivative forms of value, i.e. a certificate root and all it's child certificates, Bitcoin has really the single value return on an attack, the value of the bitcoin stolen itself, 2) the very real and ***massive*** trade-offs the deprecating ECC (regardless of curve size) globally. Spark is just fundamentally not possible to do with SHRINCS, it has in the last year or so become a literal *backbone* of transactional use of Bitcoin that is not purely custodial. That success is almost entirely because of the failure of direct use of the Lightning Network itself by consumers as a transactional tool, the UX is just not there. Ark is also not possible at any realistic or useful scale, vUTXO leaves are just a 2-of-2, but because of the lack of template covenants n-of-n multisigs were used to emulate such covenants. It is absolutely not practical to have multisigs of the required size to have an Ark composed out of SHRINCS. 

This isn't just a simple "this is broken, we need to move to the next thing" situation. 

**Our entire scaling stack when it comes to normal retail level transactions that are not purely custodial are entirely dependent currently on functionality present in ECC signature schemes and not present in hash-based schemes.** 

Frankly, presenting this conversation at purely a discussion of abstract or academic security parameters, and not the *massive existential trade-off* that it is in terms of our entire scalable stack for actually using Bitcoin, is bordering on the line of intentionally manipulating the framing and reception of the whole discussion.

-------------------------

harding | 2026-12-13 19:04:18 UTC | #85

[quote="sipa, post:81, topic:3485, full:true"]
Oh, I think I understand now, @harding. You mean keep the expected-disabling, remove the tripwire, and instead require the Ricarding contract.

[/quote]

That is what I meant.

> I guess that’s consistent, but hard to defend I think. It would need extra mandatory on-chain bytes (a hash of the text? the text itself), and likely be added directly by wallet software etc. without user knowledge.

I just meant a BIP341 tagged hash (sorry, I said TapTweak before).  It wouldn't appear onchain, the hash midstate could be precomputed to eliminate overhead, users wouldn't see it, and even many developers wouldn't see it (especially with vibe coding)---but the Tripwire is also invisible to users and the same types of developers.  If what we need in the future is to be able to say "you were warned disablement could happen", then either the Tripwire or the contract seem to work equally as well (or poorly) to me, and adding the contract to consensus may receive fewer objections than Tripwire in the present.

[quote="sipa, post:80, topic:3485"]
\[Someone\] may agree to a pact to take the effort to safeguard their coins against this event, but only if everyone else does the same. If others do not participate, they may prefer to just accept the risk this event does not occur, and not even bother with the effort needed to make their coins safer from such an event if it is a lot of work to do so.

[/quote]

I like that framing, and I appreciate the time you've taken to repeatedly expand upon your thinking.  For the record, I'm fine with the Tripwire.  My only interest in posting was to suggest a potential compromise solution.

-------------------------

KaixuanZ | 2026-12-13 19:49:34 UTC | #86

I think sipa’s proposal already provides a reasonable transition path.

It allows ECC paths to remain available during the transition, with eventual ECC disabling applying only to the new output type, not legacy ECC outputs. Given the cost of mounting a practical quantum attack, smaller transactions may also remain reasonably safe using legacy ECC addresses for quite some time.

Regarding the scaling concerns you raised, I’m certainly not an expert and would welcome your suggestions. However, I don’t see a fundamental conflict between sipa’s proposal and the issues you’re discussing. It seems to give protocols like Spark and Ark time to develop PQC alternatives before ECC paths are eventually disabled.

Am I missing something?

-------------------------

shinobi | 2026-12-13 19:58:33 UTC | #87

There is no "just figure out PQC alternatives." SHRINCS fundamentally is incapable of supporting those protocols. We would need entirely new signature schemes to even be able to *start* trying to bring those protocols back.

Under this roadmap, a switch just flips one day, and we lose all of our materially adopted second layer scaling solutions except Lightning itself, which has already demonstrated it is a horrible fit for a direct end-user facing tool (and will itself be enormously more expensive and cumbersone under SHRINCS).

-------------------------

Specter1 | 2026-12-13 20:23:20 UTC | #88

[quote="KaixuanZ, post:86, topic:3485"]
Given the cost of mounting a practical quantum attack, smaller transactions may also remain reasonably safe using legacy ECC addresses for quite some time.

[/quote]

if precomputation is possible, as Tim explained, the expensive part is done once, and each key after that is cheap to attack. So small amounts aren't really protected by being small. And who decides what counts as small? It's arbitrary,

[quote="shinobi, post:87, topic:3485"]
Under this roadmap, a switch just flips one day, and we lose all of our materially adopted second layer scaling solutions except Lightning itself, which has already demonstrated it is a horrible fit for a direct end-user facing tool (and will itself be enormously more expensive and cumbersone under SHRINCS).

[/quote]

If the tripwire ever fires, it's because P-521 is no longer secure. Why would anyone keep using those L2s, even great ones like the ones you mention, on top of broken curve? No serious protocol would allow that, and no wallet would take the risk of letting its users keep funds in something vulnerable. With or without the tripwire, people would move to SHRINCS after a break anyway. The tripwire just makes the cutoff automatic, so you don't have to be glued to the news to protect your coins.

-------------------------

shinobi | 2026-12-13 20:54:18 UTC | #89

[quote="Specter1, post:88, topic:3485"]
If the tripwire ever fires, it’s because P-521 is no longer secure.

[/quote]

No, it does not. This is the entire assumed and taken for granted premise that all of you keep coming to the table with, and it is not true. It means that the curve has broken, it does not say through what means, it does not say what the cost to break it was, it gives zero specifics of anything.

As has been pointed out numerous times in all of these threads in the last week, the security of a UTXO is not a binary true or false situation. It is a balance between the cost to break a key securing a UTXO, and the value that UTXO is securing. If the value returned by expending that cost does not exceed the cost, no economically rational actor will incur that cost. 

This entire conversation continues circling back to a reductionist and over-simplified characterization of security, and that is just not the reality in the real world. This is not a "oh we will just port these L2s", or "it's 100% not safe in all situations if the tripwire triggers!", it is not possible with the existing proposed signature schemes, it is not binary in the reality of how a crypto-economic system functions in the real world. 

At this point, I am just utterly flabberghasted at how willing some people seem to be to make these decisions on behalf of users, lecturing like a stern parent, when *that decision **literally** removes from these users the option to have any affordable or scalable way to even use Bitcoin in the scenario you are painting*.

-------------------------

Specter1 | 2026-12-13 21:38:39 UTC | #90

[quote="shinobi, post:89, topic:3485"]
No, it does not. This is the entire assumed and taken for granted premise that all of you keep coming to the table with, and it is not true. It means that the curve has broken, it does not say through what means, it does not say what the cost to break it was, it gives zero specifics of anything.

[/quote]

Fair, a trip doesn't tell you how it was done or what it cost. But that's exactly the problem: when it fires, nobody has a full paper explaining the attack. Understanding it could take months or years, and we can't sit back and calmly work out whether it's dangerous in the meantime. A public break is a clear enough signal.

I agree security isn't binary, it's cost vs value. But if precomputation works, the first key is the expensive one and the rest get a lot cheaper, so small UTXOs are at risk too. And any amount we'd call "safe enough" is arbitrary, nobody's going to agree on it. And no one wants to hear there's some threshold below which their coins aren't safe, especially when things can move this fast.

Even as an opt-in, I think it's worth having. It doesn't take any freedom away: you can still use ECC, you just keep a SHRINCS path next to it. What you're asking for is complete freedom and that's where I disagree. Freedom matters, but not at the expense of security. Security is the foundation, without it Bitcoin just disappears.

-------------------------

shinobi | 2026-12-13 22:14:58 UTC | #91

[quote="Specter1, post:90, topic:3485"]
And any amount we’d call “safe enough” is arbitrary, nobody’s going to agree on it. And no one wants to hear there’s some threshold below which their coins aren’t safe, especially when things can move this fast.

[/quote]

That is the basis of arguing for secp256k1/ECC *inside of P2MR* to be able to have optionality. Having the new safe output type puts the user in full control over when or to whom any ECC public keys are revealed, and having access to SHRINCS means that *any output can spend using SHRINCS too* in the event that the environment changes and a user judges the safety of using ECC inadequate at spending time.

-------------------------

fjahr | 2026-12-13 22:46:37 UTC | #92

[quote="conduition, post:77, topic:3485"]
But doing so would ignite fierce consensus debate, because it would confiscate coins: According to the consensus rules we *all agreed to deploy,* using ECC on P2MR with no fallback leaf was acceptable, so people will do it, and would be completely in-the-right to do so. There was no codified contract enforcing that a PQ backup leaf was necessary.

[/quote]

I am assuming that the BIP would prescribe that the PQC leaf needs to be included in the construction of the P2MR output with the clear warning of possible ECC disabling/loss of funds. Isn't that a codified contract? If you don't follow the BIP you are going to have a bad time even if it works out for you for some time, see the current ledger issue. Anyone asking to get their funds back from those hacks will likely get the same reaction as the reaction to the Mt. Gox recovery BIP earlier this year. The users who have funds in vulnerable outputs would get a heads-up and still move their funds if the deactivation happens through a soft fork. A big debate really could only happen after the fork is activated and users discover they actually can't move their funds because of an issue in the wallet. That could be the non-inclusion of a PQC leaf or a wrong implementation of the PQC leaf or something else. But I don't think it would be different from any of these "wallet made an error and now the funds are gone" cases we have unfortunately been seeing a lot lately.

Responding to the above fit into this message but the bigger point actually I wanted to make before I started to catch up on this thread is that I don't believe Tripwire would make an actual difference in the development practice at the wallet implementation level and if that is the case then by default we should rather avoid the additional complexity in the consensus rules and save ourselves the dangers that come with that.

What do I mean by no difference in practice? The premise is that in a non-tripwire world there will be wallet developers in the future that see a big fat rule/warning in the PQ BIP that tells them they MUST include the PQC leaf or otherwise they seriously risk loss (theft) of funds and to that they just shrug and don't implement this when they implement this new output type in their wallet software. Keep in mind that we are talking about at least 6 months in the future and these yolo-devs will certainly use AI for their development. In 6 months Claude Sonnet will have the capabilities of \~Fable 5.2 at probably the same price, so even if they are dirt cheap they should have today's (public) top-notch frontier AI capabilities. So these yolo-devs for some reason will tell their agent to implement the PQ BIP WITHOUT the PQC leaf included. Claude would obviously use BDK or similar by default but in this case it couldn't do that and would need to either write a custom implementation or make its own insecure BDK fork. On top of that I am 90% sure Claude will even refuse to do that for them! It will probably just shut down and close their account for trying to evade the spec and build insecure software. So these devs will need to find some abliterated open-weights model that builds this for them. What would be their motivation to do this if they are not outright malicious?

So these same yolo-devs would not do this if there is instead a note in the BIP that tells them they MUST include the PQC leaf or otherwise they seriously risk loss of funds because there is a consensus rule (Tripwire) that may deactivate the ECC leaves when at the same time the champion for this consensus rule says:

[quote="sipa, post:1, topic:3485"]
Its goal isn't even to be triggered

[/quote]

I just don't see the people that I described above being impressed by this instead. Why would they be more scared of "the funds may be stolen, or frozen by a trigger we don't expect to fire" than "the funds may be stolen and possibly confiscated by a future soft fork"? I think we can communicate the possibility of deactivation clearly enough that nobody can accidentally miss it and if tripwire isn't actually triggered we will have to do a new soft fork to deactivate the ECC path either way.

Note: This is particularly in response to the PQC-leaf inclusion motivation argument for tripwire, there are others like protection of multiparty protocol ECC leaf usage (EDIT: sipa mentioned it in this thread now as well) that I have seen now that I need to think more about. But this may move me to favor inclusion of opt-in tripwire.

-------------------------

Specter1 | 2026-12-13 22:40:12 UTC | #93

[quote="shinobi, post:91, topic:3485"]
That is the basis of arguing for secp256k1/ECC *inside of P2MR* to be able to have optionality. Having the new safe output type puts the user in full control over when or to whom any ECC public keys are revealed, and having access to SHRINCS means that *any output can spend using SHRINCS too* in the event that the environment changes and a user judges the safety of using ECC inadequate at spending time.

[/quote]

https://delvingbitcoin.org/t/what-survives-an-elliptic-curve-break-ownership-recovery-and-migration-of-existing-coins/3637

That works if your ECC pubkey never leaks. But it's an OR: anyone who gets the ECC pubkey can spend through the ECC leaf, and the SHRINCS leaf doesn't stop them. So the escape only works with perfect key hygiene, and the data says most people don't have it.

@Faycal numbers show it pretty well. Around 7.19M BTC (35.7% of supply) already has its pubkey out there. 87% of the value on reused addresses arrived after the key was already public, people just keep sending to them. P2WSH, where a lot of multisig lives, is at 44.1%. And that's without counting leaked xpubs.

P2MR won't fix those habits. People will think their secp256k1 leaf is safe because there's a SHRINCS path next to it, but that's only true if their hygiene is good and they're following the news closely enough to move in time if secp256k1 breaks. For most users, that's not going to happen, and their secp256k1 leaf in P2MR would be no safer than an old address.A hybrid doesn't have that problem, since an attacker would need to break both curves. You and a few others can handle it, but you're a small minority, and the protocol has to account for everyone else.

-------------------------

conicalflask | 2026-12-13 23:30:15 UTC | #94

[quote="Specter1, post:93, topic:3485"]
but that’s only true if their hygiene is good and they’re following the news closely enough to move in time if secp256k1 breaks.

[/quote]

It's true if their hygiene is good, **or** they're following the news closely enough to move in time.

It's certainly true that people have bad hygiene as far as public keys go, but how much of that is because our ecosystem at large has widely denied (and somehow, a portion continues to deny) the security benefits of withholding your public key? The protocol implies that it's no big deal to expose your public key via p2pk, p2ms and p2tr. No BIP has ever suggested that you should worry about public key exposure.

Bitcoin's use of asymmetric cryptography is different to just about everything else using asymmetric cryptography. We have the almost unique benefit of being able to rely **only** on ephemeral public keys revealed **only** at spend time, with a time-bounded attack window. Not only have we not told people to take advantage of that, we've told them *not* to in our actions.

How many wallets and exchanges might have implemented protections against sending to addresses with exposed public keys, had we simply indicated that doing so was worthwhile (for reasons other than privacy, which people all to happily dismiss)?

-------------------------

Specter1 | 2026-12-13 23:42:31 UTC | #95

[quote="conicalflask, post:94, topic:3485"]
It’s certainly true that people have bad hygiene as far as public keys go, but how much of that is because our ecosystem at large has widely denied (and somehow, a portion continues to deny) the security benefits of withholding your public key? The protocol implies that it’s no big deal to expose your public key via p2pk, p2ms and p2tr. No BIP has ever suggested that you should worry about public key exposure.

[/quote]

Users are free, and back then reuse was seen more as a privacy concern than a theft risk. But educating millions of users to use their wallets correctly isn't possible, especially in the time window we have. The Tripwire is there to avoid relying on that. It coordinates everyone at the same time, so each individual risk doesn't turn into a systemic risk for everyone. Most people don't even realize the risks they're taking, for themselves or for Bitcoin as a whole.

-------------------------

conicalflask | 2026-12-14 01:59:22 UTC | #96

Will we have a tripwire for whatever PQ scheme we end up settling on for general use? Unless and until we have a scheme with a **proven** minimum security which we find acceptable, it will always be possible for our signature scheme to be broken.

Maybe we *do* want to have a tripwire for any such schemes (I'm neutral, leaning unnecessary, but without strong feelings for new schemes, at least). But teaching people to use their wallets correctly, admitting that doing so includes not unnecessarily exposing public keys, and building an ecosystem which self-enforces that as much as possible is another (not mutually exclusive) way to attain protection.

-------------------------

show1225 | 2026-12-14 05:00:40 UTC | #97

\>secure against even the most well resourced attackers on the planet
This is what we signed up for and this is how pubkeys should work.
No superpower can rob my coin.

"Choose your own security level (of pubkeys)" has not been in our rulebook ever before.
Holders consider how they secure their private keys. That's it. 
Security level of pubkeys should not be a users' topic. It should be guaranteed globally. 
If each user has to care about security level of pubkeys, it is a fundamentally different product from our current Bitcoin.

-------------------------

