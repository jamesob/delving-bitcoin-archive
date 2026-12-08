# Contested Recovery: Protecting Vulnerable Bitcoin Without Freezing It

Foxhound | 2026-12-08 11:01:53 UTC | #1

Bitcoin doesn't have to pick between freezing vulnerable coins and handing them to whoever cracks them first. Under Contested Recovery, anyone can still spend an exposed coin, but the spend waits two years in public. If a second, conflicting signature for the same coin turns up in that time, more than one party holds the key, the coin is burned and the challenger gets a bounty that grows with time.

Owners whose keys are still safe keep everything. Thieves who crack a key end up in a race that usually does not give rise to profit.

*This is a mechanism-design sketch, written so it can be picked apart.*

## The core idea: prove compromise, not ownership

Once a key is cracked, the network can't tell the real owner from a thief, because both can produce valid signatures. What it *can* see is two conflicting signatures for the same coin. That shows at least two parties hold the key, or that the one holder chose to destroy the coin. In either case, nobody can safely be paid.

So instead of guessing who owns a coin, the protocol waits to see whether ownership is ever disputed:

* **Undisputed for two years:** the spend goes through as normal.
* **Disputed:** the coin is burned, and part of its value goes to the challenger as a bounty.

Five rules:

1. **Cutoff.** A fixed date marks every coin in a '*vulnerable address*' as *tainted*. Nothing changes before that date, so owners who move their coins to 'safe addresses' in time are never affected.
2. **Claim.** After the cutoff, a tainted coin can still be spent. The spend is recorded publicly as a *claim*, but the coins stay locked for two years.
3. **Counter.** While the coins are locked, anyone who signs a spend of the same coin to a different destination counters the claim. That signature proves they hold the key too. The first valid counter ends the claim.
4. **Burn and bounty.** A countered coin is burned, apart from a bounty for the challenger. The bounty rises in a straight line from 0% at the claim to 100% at the end of the two years. It is paid on the date the claim would have been released.
5. **Release.** If nobody counters within two years, the claim goes through in full.

## The first cracker loses

Under these rules, being the first to crack a wallet is in the worst position to be in. A first cracker faces four problems:

* **They pay the highest price.** Cracking only gets cheaper as hardware and algorithms improve. Whoever goes first pays the frontier cost, and every rival who follows pays less.
* **Their capital is locked the longest.** They pay up front and can't be paid for at least two years. A rival who cracks the same key later waits only until the same release date, so their money is tied up for less time.
* **A live owner can counter it for free.** If the owner still has the key, they can counter at any moment at no cost, and the thief gets nothing.
* **Cost is below payout.** A party is unlikley to crack a wallet unless the coins inside are worth more than the cost to crack. In which case other parties are guarenteed a profitable counter as some point prior to the bounty reaching 100%.

## Counter bounties settle at the cost of cracking

Counters are worth making, but they only ever pay a little more than it costs to crack the key. The rising bounty sets up a price-discovery mechanism:

1. The bounty on a claim climbs every day.
2. As soon as it covers what a rival would pay to crack the key, someone has a profitable reason to crack and counter.
3. Anyone who already holds the key, the original claimant included, knows that point is coming. They have to counter at or before it, or a rival takes the bounty.

So every countered coin pays out roughly the cost of cracking it at that moment, and no more. The rest of the coin is burned. Nobody earns a windfall, the most anyone gets is a normal return on the cracking work.

## Owners recover in full until their key falls

Anyone holding tainted coins gets 100% back as long as their key hasn't been compromised. They claim, nobody else can sign, and two years later the coins are theirs. Even after a key becomes crackable, the owner has an economic advantage that nobody else has, their key costs them nothing.

That advantage gives them the possibility to salvage value. Countered claims and bounty payouts are public, so the market cost of cracking each wallet type is visible as it falls. An owner whose own claim is approaching the point where countering pays can counter it themselves first. They keep the bounty earned up to then.

-------------------------

