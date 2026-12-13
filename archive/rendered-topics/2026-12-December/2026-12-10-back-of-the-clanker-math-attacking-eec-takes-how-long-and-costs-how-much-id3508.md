# Back of the Clanker Math: Attacking EEC takes how long and costs how much?

028559d218 | 2026-12-10 20:40:57 UTC | #1

I am new to Delving Bitcoin and I am not on Twitter... however in light of recent events I wanted to post some analysis I did, in hopes that in some way it could be useful. I originally posted this to Stacker News but considering how small a community Stacker is... I thought I would repost here.

Thank you for your time.

https://stacker.news/items/1629075/r/028559d218

---

After using frontier models (before being \*blocked\* by those same frontier models) and after switching to locally-hosted/Chinese/open-weight ones...

I "hope" to have \*some\* cost-estimates for the reality of attacking Bitcoin's ECC. Last week Claude was a little reticent but still extremely helpful, and I didn't get 'downgraded' to Opus at all until the very end (he got \*pretty\* clammy when it came to anything math-related). So thanks Claude!

But \*this\* week Claude has almost entirely STFU and won't speak at all when it comes to ECC/Bitcoin Risk Assessment Research or \*cost\* assessments (while evaluating the risk) of attacking Bitcoin. Also researching cryptography, building, constructing, or operating ASICs... even just the basic research is completely off limits. Last week he was helpful if clammy now he has STFU.

If you can't have an LLM help 'Red Team' things that are important to you and valuable to Humanity - then what good is it for? I might as well be talking to stuffed animals and 'pretend' that things in Bitcoin are fine (if they're not).

Combining some of the work from last week, before Claude got Clammy, with several open-weight models (GLM DeepSeek and Others) I \*think\* I have some idea of the cost and time required to attack Bitcoin's ECC assuming 85-bit security and a full list of \*assumptions\* (see the very bottom of the page).

With some assumptions considering that public-information about 'new' ECC is very hard to come by...

\- My general takeaway is that while there is a medium to long-term risk to Bitcoin and its users... people don't need to freak out because the costs and time required to attack Bitcoin are \*extremely\* high \*assuming 85-bits of entropy\*, multiple years required to construct a fleet of specialty-ASICs, and the enormous challenge of 'brute forcing' private keys from public keys with the power-requirements of one or more nuclear reactors. There is very little path to profitability doing so, even with modern manufacturing and 'stuck,' large Bitcoin addresses that cannot migrate all the while the 'risk' of a protocol change hangs over the head of an attacker.

Having said that, I hope we get better information soon, because 'security by obscurity' doesn't work and the Chinese open-weights are catching up to the American frontier.

\*Executive Summary by Clanker:\*

\> **At 85 bits the attack is not profitable on the six stuck addresses at any plausible sale price.** With the likely 5 nm chip (3.3 nJ per group operation) and a pre-built 1 GW plant \[\~ nuclear reactor\], one key costs about 4.3 years of compute, about seven years end-to-end and USD 5.5–6 billion. To break even at USD 50,000/BTC a single key needs 110,000–120,000 BTC; at USD 100,000, 55,000–60,000; at USD 150,000, 37,000–40,000. The largest \[assumed\] stuck key is 31,000 BTC, so it is below all three. The six candidates \[all 6 'stuck keys'\] total 86,277 BTC — USD 4.31 billion at USD 50,000, USD 8.63 billion at USD 100,000 — but six keys are six searches: all six cost roughly USD 16.5 billion or more at the likely chip, so the 'pool' loses at both prices.

\> At USD 50,000 the number of addresses that could give an economic advantage is zero; at USD 100,000 it is also zero for a full six-key sale, and the low-band \[ie cheapest/fastest\] three-key batch is only marginal because batching finds one key, not all three. A 31k sale is only one to two days of spot volume; slippage and exchange freezes can erase the thin margin.

\> **Chip efficiency changes the count.** At 1.0 nJ one key costs USD 3.7–4.4 billion; the 31k key is still below cost at USD 50,000 and USD 100,000, and only clears near USD 150,000 — so the count is one at USD 150,000 and zero below. At 10 nJ one key costs USD 10–12 billion and needs 200,000+ BTC at USD 50,000; nothing in the \[6 stuck address target\] pool qualifies. **Build time and migration risk are the second filter.** A 2.5–2.7-year build plus 4.3 years of compute gives a seven-year programme; during it the six owners can wake, exchanges can move, and the 100,000 BTC block last spent in 2022 is not stuck \[that's our assessment\], so the target can disappear before the key is found. At 80 bits the build still takes about 2.5 years but compute falls to three to seven weeks; a right-sized \~40 MW, [\~USD](/~USD) 0.1–0.3 billion fleet can then make most or all six addresses profitable even at USD 50,000 — this is the stress case, not the base. At 90 bits compute is 56–138 years at 1 GW; no address count makes it a campaign. \[Note how sensitive \~85 bits is which of course is the underlying issue.\]

\> **The Satoshi inflation risk is quantitatively tiny.** A Satoshi-era key is 50 BTC; one key every 18–24 months is 25–33 BTC a year, 0.015–0.02% of the 164,000 BTC annual issuance, and one 50 BTC key equals about 2 hours 40 minutes of mining at 450 BTC a day. Cracking all \~22,000 Satoshi-era keys would take about 290 years \[!\] at 1 GW with batching — about 95,000 years without — and 60 GW reaches five to twelve years at USD 200 billion+, far above the coins' value. The attack's inflation is a rounding error against daily mining; the real risk is a visible theft or panic, not supply.

\> **Bottom line:** at 85 bits zero addresses pay at USD 50,000 or USD 100,000, and at most one (31k) pays at USD 150,000 \[per bitcoin\] with a 1.0 nJ chip \[that's really fast/efficient\]; at 80 bits the count can jump to several if the fleet is right-sized, but the build and migration window is only about 2.5 years; at 90 bits it is not a campaign. Satoshi's 50 BTC outputs are not an inflation threat — they are a rounding error against the inflation the network already accepts.

\*See below charts...\*

![image|690x436](upload://p4E16nNaH2mEjtGyCIPNt4gYltw.png)

\*In the above diagram: the y-axis is the assumed bits of entropy \*remaining\* after Claude-math, the figure in nJ is the efficiency of the not-yet-constructed-ASICS and the curves and distributions represent HOW LONG TO FIRST KEY TOTAL if brute-forcing the Private Key from a Public Key consuming 1 GW available \[a nuclear reactor\] with non-stop operation.\*

\*Note that 3.3 nJ is considered the most-likely-chip-efficiency - although not the fastest nor the slowest. 1 GW is roughly the size of a nuclear reactor or the world's largest data-centers.\*

According to several Clankers I consulted (Claude, GLM, Deepseek) when prompted in detail with the latest publicly-available information, the best estimate for \*time-to-first-key\* is 4.3 years including chip design, construction, and computation. None of the 6 'stuck' addresses profiled are profitable... and even groups of addresses sold \*all at once\* don't turn profitable with the chips of today... and only after a decade-plus computation period.

![image|690x422](upload://xBchTCEY33fgG2fiB3d7Ex9nAmO.png)

Taking data from the "Bitcoin Rich List" (the 300 highest-value addresses) this chart estimates \*STUCK\* Bitcoin assuming that:

\- P2PK is vulnerable to attack AND

\- Exchange addresses are \*not\* vulnerable (because they can migrate to a new address type OR a new address where the public key is hidden) AND

\- Any address that has \*SPENT\* in the last 6 years probably \*isn't lost to time\* and therefore CAN migrate if necessary.

THEREFORE there are only a \*handful\* of Bitcoin addresses \[\~ 6\] in existence that are even \*remotely\* profitable to an ASIC-driven-EEC-attack conducted by a nation-state as noted in the executive summary (see the bottom of this analysis).

Note that the very small Satoshi addresses in the bottom right corner (gray in color) - represent a 50 BTC reward for \*one\* address broken. They are hopelessly unprofitable for an attacker in economic terms... and would only represent a 'trophy' or 'market-manipulation' effort to short or use derivatives from large-scale market movements.

Here are more figures from the Clanker-Collaborated-Human-Supervised research document we 'the team' devised. Note the cost and time estimates are \*significant.\*

Before he STFU Claude generally agreed with these figures - at least as a rough starting estimate.

![image|690x434](upload://pLzE1UOimKRpaRKd4HTgTiLqgUr.jpeg)

The chart below shows the same, but assuming the three largest vulnerable (and presumed stuck) addresses are targeted by a fleet of secp256k1-cracking ASICs... what would the required chip efficiency NEED TO BE for the ASIC fleet and at \*what\* Bitcoin price do you need just to \*break even\* assuming you crack a private key and sell the Bitcoin without moving the price?

![image|690x437](upload://7kWwUZlS6iVN76MzY1kZrMZ2YZo.png)

For example at 2 nJ the largest vulnerable address (31k Bitcoin) would only be profitable at \~150k USD Bitcoin. And the moment the Bitcoin is 'hacked' and moved (presumably to be sold) the price would decline quickly... so what would be the point? That assumes that the protocol doesn't change or the address doesn't wake up first. Or others don't discover the 'attack' and sell their Bitcoin OR the attackers themselves don't have competition from other reverse-miners.

Since there are very few addresses of this size and level of vulnerability (see above) and although 31k Bitcoin is a lot...

The amount of Bitcoin mined this year alone is 164,250. Is that supply 'inflation' really enough to kill Bitcoin?

Below is more Back-of-the-Clanker math (specifically DeepSeek): even with very efficient chips (faster and more energy-efficient than the team's estimates) just ONE private key is a multi-billion dollar endeavor (\~ 4.1 Billions Dollars) after multiple years for chip design, construction, and operation just to attack a network that could change, with addresses that could migrate, with any possibility of 'profitability' likely questionable from competition with other 'reverse-miners.'

![image|690x445](upload://uwWOnE7OFtcpeiJGEGuTDWtBXkL.png)

Note the \~86k Bitcoin 'stuck' constitutes only 6 addresses: these would be the target for any attacker and our analysis should begin there.

Below see the full assumption-list (quite long) that our Clanker-Team operated under. If we can't fully establish the risks that Bitcoin faces - \*adequately and transparently\* - then why should we change anything? Based on this analysis, that I haven't seen anywhere else, Bitcoin's changes should be careful and considerate. Rushing is the \*wrong\* approach especially facing risks or costs that we can't fully understand or clearly quantify. This analysis was designed to shed light on both.

\*See the full Clanker-Assumptions-List Below...\*

\---------------------

# [Baseline at a glance](#baseline-at-a-glance)

**•  Work.** 2^85 point additions for one key, mean; median 0.939× the mean. Not 2^85 key guesses.

**•  Base fleet.** 1 GW, 45 GH/s at 150 W, 3.3 nJ per group operation, 5 nm, USD 300 per chip, 6.67M chips, 90% availability.

**•  Base cost and time.** USD 5.5–6B and about 7 years end-to-end at 1 GW: 2.5–3 years of compute-train build plus 4.3 years of median compute. Generation is assumed available; it is not built or costed.

**•  Attackable set.** Six P2PKH addresses, 86,277 BTC, largest 31,000 BTC; a snapshot of possibly-lost keys, not proof of loss.

**•  Prices.** USD 50,000 / 100,000 / 150,000 per BTC; USD 50,000 is the base snapshot, not a forecast.

**•  Headline result.** At 85 bits, no stuck address pays at USD 50k or USD 100k in the central model; at USD 150k at most the 31k key pays, and only at the efficient end (about 1.0–1.3 nJ); at the likely 3.3 nJ it does not. At 80 bits the attack is a stress case, not the base.

# [1. Threat and attack model](#1-threat-and-attack-model)

**•  Planning hypothesis, not a verified break.** The 2^85 figure is a rumor: two AI labs are reported to have found weaknesses in unnamed widely used cryptography, with no public paper or code. If the \~2^170 precomputation of the Bernstein–Lange result is still required, the attack is impossible. The document does not assume secp256k1 is broken.

**•  Single-target, offline ECDLP.** The attacker has the public key, no signing oracle, no side channel, no protocol flaw, no insider and no quantum computer. One key is attacked at a time unless a parallel case is stated.

**•  Unit of work.** 2^85 point additions, not key guesses. One point addition is about 10–16 field multiplications. If the 2^85 figure instead counts field multiplications, the work is up to \~10× less; the base model uses point additions, which is the harder reading.

**•  No cross-key discount.** Six addresses mean six searches. Batching any one of L keys costs about 1.13√L W in total for that one key; all L independent searches cost L W. Only shared precomputation amortises, and that is not assumed.

**•  Static capability.** No algorithmic improvement, Moore’s-law gain, quantum advance, yield learning or learning-by-doing during a campaign. One campaign, not a sequence of attempts.

**•  Attacker type.** A state or well-funded consortium able to procure 5 nm silicon, firm power and a site. No legal, export-control, financing or traceability constraint is included in the base cost; detection and interdiction are discussed separately, not priced.

# [2. Target set](#2-target-set)

**•  Snapshot.** Top 300 BitInfoCharts addresses, 9 December 2026, about 4.33M BTC. Balances and prices move; this is a dated screen.

**•  Excluded: custodians and governments.** Labeled exchanges, custodians and government wallets can migrate or freeze; their keys are not presumed lost. They are out of the attackable set.

**•  Excluded: any spend in six years.** An address with an outgoing spend in the last six years can still migrate. P2PKH and P2WPKH expose the public key only when spent; P2TR exposes it by design; P2PK exposes it at creation. A never-spent P2PKH/P2WPKH output is hash-hidden and not passively attackable; a never-spent P2PK output is not.

**•  The six candidates.** 31,000; 20,008; 15,746; 7,941; 6,507; 5,075 BTC; total 86,277 BTC. This is an upper bound of “possibly lost,” not proof; incoming dust or spam does not change exposure. A strict no-incoming-or-outgoing six-year screen leaves zero.

**•  The six-year rule is an assumption.** It is a proxy for “the owner may still hold the key,” not a fact. The 100,000 BTC ten-address block last spent in November 2022 falls outside it; a shorter window would include it and is less conservative.

**•  Static target set during the campaign.** The model does not credit migration while the attack is running. The \~2.5-year migration clock is a policy/response assumption; if holders move, the target set shrinks and the economics weaken.

# [3. Fleet, chip and energy](#3-fleet-chip-and-energy)

**•  Base chip.** 45 GH/s at 150 W, 3.3 nJ per group operation, 5 nm, about 300 mm², USD 300 all-in. 1 GW gives 6.67M chips and 3.0×10^17 ops/s at 90% availability.

**•  No public ECC ASIC.** The chip points are extrapolations from a 0.53 nJ per field-add FPGA anchor, 10–16 field adds per point add, and a 5–10× ASIC improvement. The hero 1.0 nJ, published-fast 1.3 nJ and slow 10 nJ cases are scenarios, not observed parts.

**•  4 GW means four trains.** Four times the chips, power and cooling at the same nJ/op. It is not the same chips overclocked; overclocking raises nJ/op and makes the cost and energy worse. 10 GW is an illustrative scaling point.

**•  No supply constraint.** Chips are available at USD 300 with no foundry allocation, export-control, packaging or used-market constraint, and no learning curve. NRE is USD 50–150M; the model uses USD 0.1B.

**•  Generation is assumed, not built.** Firm 24/7 power at USD 50–70/MWh; power/cooling infrastructure at USD 1.5/W. The model does not build a 1, 4 or 10 GW power station, does not pay for grid interconnection, transmission upgrades, demand charges, water, land or fuel hedging. If generation is greenfield, add years and capital; the conclusions worsen.

**•  Energy.** About 35 TWh per key at 1 GW, constant per key if nJ/op is constant. A 4 GW single-key campaign still uses \~35 TWh; four keys use \~140 TWh. 1 GW is about 5% of current US data-center power; 4 GW about 20%; 12 GW about 60%.

# [4. Build and time](#4-build-and-time)

**•  Base is a built compute train, not a built power station.** 1 GW: 2.5–3 years of design/site plus 4.3 years of median compute ≈ 7 years. 4 GW: 3.5 years plus 1.1 years ≈ 4.6 years. 10 GW: 5 years plus 0.4 years ≈ 5.4 years. Generation is outside all three.

**•  Pre-built is a separate case.** If the entire compute train already exists, only compute and electricity remain: 1 GW 4.3 years, 4 GW 1.1 years, capex sunk. If only the power station exists, the chips, datacenter and cooling still have to be built; that is the base case, not the pre-built case.

**•  Build inputs.** 5 nm design 18–36 months (9–18 compressed), fab 12–16 weeks, packaging 1–3 months, site and power 2–4 years overlapping design. No greenfield delay, grid-queue delay or permitting surprise beyond those ranges.

**•  Time statistics.** The mean is 2^85; median 0.939× mean; 5th percentile 0.2556× mean; 95th percentile 1.833× mean. The \~7-year median is the typical attacker, not the defender’s case. The defender’s \~2.5-year case uses the 5th percentile plus a 2-year build; it is not the median.

**•  Financial convention.** USD 2026, no inflation, no discounting, no NPV, no cost of capital, no financing cost and no schedule overrun. All costs are one-time programme costs, not annualised.

# [5. Cost and profitability](#5-cost-and-profitability)

**•  Cost components.** Chips USD 2B/GW; power/cooling USD 1.5B/GW; NRE USD 0.1B; electricity USD 1.7–2.4B per key at 35 TWh and USD 50–70/MWh. Excluded: land, transmission, water, security, operations labour, insurance, taxes, decommissioning, financing, secrecy and legal costs.

**•  Linear capex.** Costs scale linearly with GW; no economies or diseconomies of scale. 1 GW [\~USD](/~USD) 5.5–6B; 4 GW [\~USD](/~USD) 16B; 10 GW [\~USD](/~USD) 37B. Cost per key rises with GW; 4 GW is \~2.8× the 1 GW cost for one key.

**•  Cost bands.** Low/mining-style USD 2–3.5B; central USD 6–10.3B; high/datacenter USD 16B. Guillemet’s USD 1.5B is electricity-only, not a total. The base uses the central likely-chip point, not the low band.

**•  One-shot sale.** One attack, one sale, at the pre-attack BTC price. No slippage, exchange freeze, traceability discount, market impact or derivatives in the theft case; the strategic/short case is separate and not quantified.

**•  Price scenarios.** USD 50k / 100k / 150k per BTC. USD 50k is the 9 December snapshot ([\~USD](/~USD) 49,661), not a forecast. One attack happens before the market reprices; no second attack.

**•  Profit test.** Gross BTC value must exceed attack cost; no discounting, partial recovery or option value. At 85 bits, no stuck address pays at USD 50k or USD 100k in the central model; at USD 150k at most the 31k key pays, and only near 1.0–1.3 nJ; at the likely 3.3 nJ it does not. This is a model result, not a fact; low-band exceptions are noted separately.

**•  Satoshi inflation.** A Satoshi-era key is 50 BTC. At the base 1 GW likely cadence (one key per \~4.3 years) it is about 12 BTC/year; the faster 18–24 month case is 25–33 BTC/year, 0.015–0.02% of the 164,000 BTC annual issuance, or about 2 hours 40 minutes of mining per 50 BTC. It is not a supply event.

**•  Strategic value is excluded from the monetary test.** Intelligence, a credible proof of break, coercion, short-side profits and market panic are discussed qualitatively; they are not added to the theft profitability calculation.

# [6. Defence, migration and scope](#6-defence-migration-and-scope)

**•  Migration clock.** About 2.5 years, not the 7-year attack median. The model does not reduce the target set for migration during the attack; the clock is a warning about how fast the opportunity closes, not an input that makes the attack cheaper.

**•  Countermeasures.** Exchanges, custodians and governments can freeze or migrate; that is not modelled as a cost to the attacker. Detection and interdiction are discussed but not priced; the base assumes the programme can be kept quiet long enough to finish.

**•  No quantum, no RSA.** This is classical ECC only. RSA is unaffected; 384-bit curves retain about 128-bit security; 90 bits is too much for a campaign; 80 bits is the stress case, not the planning case.

**•  What this is not.** Not a prediction, not proof of a break, not legal or financial advice. Fleet, energy and cost figures are parametric estimates, not published quotes; the rich-list screen is a dated snapshot, not proof that the six keys are lost.

-------------------------

