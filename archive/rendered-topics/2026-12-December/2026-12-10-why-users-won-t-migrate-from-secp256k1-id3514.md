# Why users won’t migrate from secp256k1

seed-cat | 2026-12-10 21:38:24 UTC | #1

**It's pointless without coordination.**  At what percent of supply can we say user migration is successful?  Even if 50% of supply migrates in time, this leaves Bitcoin half-broken anyway.  The “tripwire” proposal is a clunky attempt at coordination that only makes sense in a world where 100% of the bitcoin supply is already in P2MR outputs.

**secp521r1 / SHRINCS are unproven.**  Without evidence of a practical attack, why would a user migrate from secp256k1 that has protected coins for decades to a completely new signature scheme?  Especially for a user whose public key is unrevealed behind a hashed output.

**There's not enough time.**  By the time Bitcoin Core is done with all the bike-shedding and arm-twisting mining pools to get their soft-fork in, it’s likely the scare has already turned out to be a nothing-burger or the attack has been replicated by other labs / intelligence agencies.

**If secp256k1 is practically broken the only reasonable migration plan is something like:**
1. Soft-fork to only allow spends with the preimage that created the public key (e.g. ideas described here: https://conduition.io/bitcoin/dropkick/).
2. To cover >90% of supply this should include as many public key derivations as possible (brain wallets, early Electrum, BIP-32, etc).
3. Early outputs generated with Bitcoin Core (e.g. Satoshi’s coins) will be unrecoverable using this method.
4. After enough supply has migrated, the these coins can be “unfrozen” at which point they are likely going to be spent in a fee-bidding war that mostly benefits miners.

-------------------------

cykros | 2026-12-11 01:41:58 UTC | #2

I agree with your assessment on the first part.

I don't agree on freezing.

People should be given options to migrate beforehand, which is being worked on.

Those who choose not to migrate should be at risk for coins being lost to attacks. 

It is entirely likely that when a quantum adversary arises, some utxo's will be economical to attack, and others will not be. Those with 50, or perhaps hundreds, of BTC may well be at risk, while those with <1 would be theoretically at risk but not practically in danger.

This is no different than how any other monetary media has worked throughout history -- if your money is left behind an insecure lock someone else gets it.

It's true that in the absolute worst case scenario, this means an attacker could show up and crack  all 22,000 of what we presume to be Satoshi's keys and dump them all on the market. Once. This is entirely unlikely, but I won't say it is impossible.

However, it is also possible that Satoshi could decide he didn't like the direction we went in. Heck, he could show up and decide he's a big blocker, and that the best way to support his vision would be to sell all of his BTC and put the proceeds into BCH. Also, once.

Saylor, likewise, could realize that he's got a great way to make more money with his company, and decide it's time to sell all of the Bitcoin at once, dumping a similar amount on the market.

I think you get the point: sometimes there's a large amount of bitcoin that could move at once, and while this does mean there'd be some market volatility, it's not a prolonged issue -- it's a one time dislocation that the market forces will work with to create a new equilibrium. This is inherent in having a fixed supply currency -- the only way to truly undo the impact of large sales moving the market would be to allow for a supply expansion to offset it, which is precisely the rational for the fiat system. In lieu of that, decentralization of holdings is nice and all, but in lieu of central planning there is no way to enforce it. I suspect that natural forces will see coins spread out more on the whole, but if they don't it is not a matter of Bitcoin being broken.

The idea that we can save peoples' coins if they leave them less secure than is necessary is a nice fantasy, but it can't be done in a way that preserves the absolute ownership that has thus far characterized Bitcoin. Bitcoin requires radical responsibility. That is a feature, not a bug.

-------------------------

