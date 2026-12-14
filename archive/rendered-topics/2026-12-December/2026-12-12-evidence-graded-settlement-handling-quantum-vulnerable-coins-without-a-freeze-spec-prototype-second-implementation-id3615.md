# Evidence-graded settlement: handling quantum-vulnerable coins without a freeze (spec, prototype, second implementation)

jonathanbulkeley | 2026-12-13 05:19:48 UTC | #1

Update, 13 December: revision 8.5 changes one rule. E3 challenges now pay into a re-escrow instead of settling at once. Details in the reply below; the repo is tagged `v8.5-draft`.

The current post-quantum work is rightly about adding signatures. This post is about the other half of the problem: what consensus does with coins whose elliptic-curve keys become breakable and whose owners never move them. The proposals on the table for that are freezes, either scheduled (BIP-361) or triggered by a canary (BitMEX Research). This is a design that does not freeze anything, with a byte-level specification and running code. Its cost is stated plainly: a coin nobody defends settles, after a challenge window, to whoever can sign for it, which may be an attacker.

**The idea in four sentences.** After an on-chain trigger, every spend that relies on an elliptic-curve signature is classed by the evidence it carries. A spend backed by evidence anchored on-chain before the trigger (a pre-signed rescue) settles immediately. Any other such spend goes into an escrow output that settles to the spender after a window W, unless someone presents pre-trigger evidence for the same coin during the window, or a post-trigger commitment with a lower declared bound. Priority goes by what consensus can check, not by confirmation order. Nodes check all of this from the transaction, the UTXO set and block headers; there is no registry, no stored claims and no judgement of ownership, and coins nobody can claim settle to whoever spends them.

**Why it is a soft fork.** The evidence travels in a separate post-quantum "carrier" input, so legacy inputs keep their witnesses and scriptSigs exactly as today. The cost is that after the trigger every elliptic-curve spend needs a post-quantum input alongside it, which a sponsor can supply. An earlier layout that put evidence in the legacy witness would have split the chain; an unmodified Bitcoin Core v32.1 node rejects it. Every vector is checked against a model of today's script rules, and the main transaction types were also run on an unmodified Bitcoin Core v32.1 node on regtest, which accepted them all.

**What exists.**

* A settlement specification and a byte-level specification (ES8, revision 8.4.4, frozen).
* A Python prototype on real serialized transactions (P2WPKH, P2WSH, Taproot key path, legacy P2PKH): 187 tests, every rule mutation caught, BIP143/BIP341/Core sighash vectors reproduced.
* 26 replayable scenarios with 59 attempts, including two attacks found during review and now closed: a forged carrier prevout that turned an owner's destination into fee, and an ambiguity over where escrow-shaped outputs may be created.
* A second implementation in Go written from the specification alone. It agrees with the prototype on every vector, and on every outcome and fee across about 56,000 mutated transactions.

**What does not exist.** An implementation in Core, Taproot script-path coverage, the PACT (recovery-key) class, relay policy, and review by people. Both implementations, the specification and the documents were written with AI assistance, as the repository states. That is why review is the ask.

**Dependency.** The carrier needs the post-quantum output type to provide one unsigned witness slot after the signature (ES8 §14). That is a small request to make of BIP-360 or whichever output type is chosen, and it is better made now than after the format is fixed.

**Where review would help most:**

1. Is the carrier layout invisible to unmodified nodes in every case, beyond the kinds tested?
2. Can anyone alter, replay or reattribute committed evidence in a way the commitment leaf does not bind?
3. Does output matching leave any allocation a presenter can choose to their advantage?
4. Are the trigger and depth rules safe under reorgs deeper than the vectors model?

Repository, with a ten-minute reproduction guide (`REVIEWER.md`): https://github.com/jonathanbulkeley/pq-settlement

Jonathan Bulkeley, Mycelia Signal

-------------------------

Danblitz | 2026-12-12 22:54:33 UTC | #2

So Satoshi coins go to hackers? Why should the siphon billions out the btc market, what did they contributed to btc?

-------------------------

jonathanbulkeley | 2026-12-13 05:29:51 UTC | #3

Yes. If nobody defends them, Satoshi's coins can end up with whoever can sign for them after the trigger, and that may be an attacker. The writeup says so plainly, because it is the real cost of not freezing.

The reason is that the protocol cannot tell those coins apart from anyone else's. An owner who has not moved yet and an attacker present the same thing: a valid signature and no other evidence. A freeze cannot pick out Satoshi; it takes every exposed coin whose owner did not act in time, including owners who are alive and come back late. That turns a possible theft into a certain loss. It also puts the protocol in the business of deciding who deserves a coin. Bitcoin has never judged what a spender contributed, only whether the spend is valid, and once a rule can make coins unspendable, it is available for the next decision too.

Owners who prepare are protected: a coin moved to a post-quantum output, or backed by evidence anchored before the trigger, cannot be taken. Coins nobody claims settle only after a challenge window. Those coins are also already counted in the 21 million and in the market cap people quote. If the community wants to shape what happens to them without freezing them, the writeup lists options it could add on top, such as sending part of every unchallenged spend to a long-term fee pool for miners, or rate-limiting sweeps. James Tagg's QSAVE, posted here this week, answers the same question differently: coins whose owners can prove nothing go into recovery, and a pool of keyholders releases them on evidence of ownership. That keeps them from attackers, at the price of someone deciding who owns them, which is the step this design avoids.

-------------------------

Danblitz | 2026-12-13 08:57:28 UTC | #4

[quote="jonathanbulkeley, post:3, topic:3615"]
Bitcoin has never judged what a spender contributed, only whether the spend is valid, and once a rule can make coins unspendable, it is available for the next decision too.

[/quote]

This situation is unprecedented we should not think thought the lenses of the past, the way I see it is this, let's say Satoshi doesn't do nothing in x years. 

* We freeze the coins and he loses the coins
* Someone cracks his keys and he loses the coins

* In both cases he loses the coins, the second option is so much worse for btc, confidence, market, community. Now there are a bunch of stolen coins going so we even lose fungibility as no one will want to buy those coins and fund some corporation or government.

-------------------------

jonathanbulkeley | 2026-12-13 09:20:57 UTC | #5

That's a fair point for an owner who is truly gone. If Satoshi never returns, he may lose the coins either way. The difficulty is that a rule cannot single him out. A freeze applies to every coin that has not moved, and some of those owners are alive, maybe asleep or simply late. For them it is not loss against loss. A freeze makes the loss certain, while this type of design leaves them able to spend.

On confidence and the market, Satoshi's coins have always been an overhang. In the early years, the worry was that Satoshi would wake up and flood the market. That became a story about a benevolent founder who would never sell, but the coins were spendable the whole time, and the market has lived with that possibility for over a decade. Whether that has weighed on the price, nobody can know. A break changes who might move them, not whether they can move.

On who ends up with the value, that can be addressed without freezing. A share of each unchallenged spend can go to a long-term pool for miners, and PWLR goes further for P2PK coins: a finder gets at most a quarter and the rest is released slowly to miners. If the community wants that, it can be added on top of this rule. Freezing is the step I think it can avoid.

-------------------------

zipadoodlez | 2026-12-13 09:25:48 UTC | #6

Concept NACK.

Right now a valid signature is the whole test of who can spend a coin. This design lets consensus delay a valid signature on outputs that already exist and override it with other "evidence." That changes the spending conditions people locked their coins under, after the fact, and turns the protocol into a judge of ownership claims. Whether a given spend is theft is for the legal system where it happened, not for consensus rules. I think that precedent is more dangerous than the problem it's meant to solve, and I'd object to a freeze for the same reason.

-------------------------

jonathanbulkeley | 2026-12-13 10:19:11 UTC | #7

Thanks, the first part is right. This proposal does change the spending conditions of existing outputs after the trigger. A valid signature is delayed and can be challenged. Reasonable people can argue that nothing should change, and I'd rather that view be stated than hidden.


Two points where I see it differently. First, consensus here doesn't judge ownership or theft, and I agree theft is for the courts. The only evidence it accepts is made with the same key, a rescue pre-signed with it or a commitment by its holder, and priority goes to the evidence provably made before the key could be broken. That is a test of timing, not of ownership. Second, a break changes what a valid signature means: today it shows the spender holds the key; afterwards it shows only that someone does. Doing nothing is also a choice about those coins.


There is some precedent for tightening the signature test on existing outputs when the check itself became unreliable. BIP66 made strict DER a consensus rule after the OpenSSL inconsistency, and some previously valid signatures became invalid. Owners lost nothing because they could still sign in the new form. This proposal aims for the same property, a delay rather than a loss. In its canary form, it stays dormant unless a break is demonstrated.

-------------------------

Danblitz | 2026-12-13 11:51:24 UTC | #8

[quote="jonathanbulkeley, post:5, topic:3615"]
The difficulty is that a rule cannot single him out. A freeze applies to every coin that has not moved

[/quote]

Can't it apply only to p2pk coins? Address reuse coins should be ok, since there's a big change those will be moved. I'm ok with coins going to miners, but not hackers, out of ethical grounds, it seems quite unfair to me, btc as an idea was against corporations and governments, nsa, and now they get to exploit it.

[quote="zipadoodlez, post:6, topic:3615"]
precedent

[/quote]


Precedent effects are overstated all the time by those who approve of the status quo, eth had the same situation, with eth classic, a precedent was made, nothing bad happened, it didn't led to a repeat of coin freeze.

-------------------------

jonathanbulkeley | 2026-12-13 16:13:07 UTC | #9

I don't feel good about hackers getting coins either, but there are realities we are dealing with today. Hackers get coins every day through breaches and will continue to do so. We cannot predict what the outcome for non-migrated coins will be, or whether there will even be non-migrated coins. All we can do is put together a framework that deals with the possibilities in the best way possible. I'm a believer in getting the overhang behind us one way or another, even though it may mean some float goes to people I would rather never got their hands on a coin.

If we limit it to P2PK, that does narrow the problem, and sending the value to miners rather than to whoever breaks the keys is a position I can respect. Doug Ellsley's PWLR, which covers P2PK outputs, is close to that. The gist of his proposal: most of each redeemed coin goes to a reserve released to miners, though the finder still gets up to a quarter, and redemption is capped per block, so the P2PK coins would take decades to redeem (about 46 years at his starting cap). If that is the direction you favor, PWLR is probably the place to push it, and this proposal could sit alongside it for the other output types.

On precedent we may have to differ; I'd only note that the DAO fork split the chain, which is the outcome a Bitcoin soft fork has to avoid.

-------------------------

Danblitz | 2026-12-13 19:30:15 UTC | #10

[quote="jonathanbulkeley, post:9, topic:3615"]
We cannot predict

[/quote]

But we can predict, is a mathematical certitude that ecc is done for, then for sure those coins will be hacked, there's nothing to predict here. The owners will lose the coins anyway, how is that confiscation? Doug Ellsley’s PWLR sounds good to me, anything so the coins won't go to the hackers, which is to me the 100% outcome, will you be convinced in one or two years when all corporations move from ecc and antropic releases a paper on how to break ecc. 

Don't conflate a user getting hacked, with bitcoin underlying security getting hacked. Stuff like goldcard is a stain on btc reputation, we should avoid this kind of security issues as much as possible, don't fall for normalization, as in two wrongs don't make it right.

-------------------------

jonathanbulkeley | 2026-12-14 05:09:01 UTC | #11

[quote="Danblitz, post:10, topic:3615"]
Doug Ellsley’s PWLR sounds good to me

[/quote]

Yes, a break in Bitcoin's own cryptography is different from individual users being hacked, and I agree we should do all we can to avoid it. We still differ on owners who are alive but late, though. I'm glad PWLR looks like common ground; Doug's draft is here: https://github.com/dlite-hub/bips/blob/ab9fcf95b33c38c5008719c69905a7c72442f074/bip-pwlr.md

-------------------------

