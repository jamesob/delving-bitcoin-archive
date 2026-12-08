# After the joint statement: what wallets should tell everyday users about quantum exposure right now

Anzus_GemWallet | 2026-12-05 01:42:08 UTC | #1

Disclosure: I work in support at Gem Wallet (support side, not a developer).

Since the joint statement on post-quantum signature prioritization went up this week, the question has moved from forums into support inboxes: "is my bitcoin safe?" and "should I move it?" I'd like to get the user-facing message right, and I'd rather check it here than improvise.

What I think we can honestly say today:

- The statement says its signers aren't aware of any concrete attacks, and that proposals (a post-quantum signature scheme, its integration into Script and at least one new output type) should be drafted by the end of January 2027 and then reviewed in public. So there is no post-quantum output type to move to yet.
- Anyone selling a "quantum-safe" wallet, token or migration service right now is selling something that doesn't exist on Bitcoin. We expect scams built on exactly this news.
- Exposure depends on the output, not the wallet brand. An unspent P2WPKH output keeps its public key behind a hash until it's spent, while a reused address that has already been spent from, and any P2TR output, have the key on-chain (the draft in "Standardizing an exposure classification for existing outputs" calls these EXPOSED_AT_REST).

Where I'm unsure and would value input:

1. Should wallets already suggest moving funds from reused, spent-from addresses to a fresh address, or does that mostly cause panic and fees for little benefit right now?
2. Is it reasonable for wallets to show an exposure label per address or output, using something like that draft classification, or is that premature before a migration path exists?
3. For single-address wallets, which is our case (by default Gem uses one native SegWit address per wallet, with change returning to it, so its key is on-chain after the first spend), what would you want to see first: address rotation, a clear warning, or nothing until the new output type is settled?

Happy to bring the answers back to our team

-------------------------

shridlock | 2026-12-05 04:32:39 UTC | #2

some numbers from my node for this, block 978,760

by the two cases you name. 5.36M BTC sit on 8.9M hash addresses that were already spent from, so the key or the script is on chain, and 0.21M BTC sit in Taproot outputs. of the first part 62 addresses hold 2.24M and 624 hold 3.55M. the other 8.9M addresses hold 1.81M BTC together. that is where the everyday users are

and it is not an old habit. of the BTC in P2WPKH outputs made in the last year about half sits on addresses that were already spent from, 1.66M of 3.35M. so the hash doesn't hide the key for half of the fresh native segwit money

for question 3 i'd take rotation first. as you say, after the first spend the key of the one address is on chain, and the whole balance stays behind it. with change to a fresh address the rest of the balance is behind a hidden key again, and it costs the user nothing. without it a label reads exposed for every user after his first spend and he can't fix it inside the wallet

question 1 hangs on the same thing. moving to a fresh address helps a holder until he spends from it. in a one address wallet the next spend puts the rest behind an open key again

how i counted. utxo snapshot from my own node. an address counts as spent from if any input ever spent from it, public dataset up to 24 oct and my node after that. 0.77M BTC sit on addresses that held nothing on 24 oct. i only know nobody spent from them since 22 jan, so i count them as not spent from. the real total is between 5.36M and 6.13M

-------------------------

Anzus_GemWallet | 2026-12-05 12:09:55 UTC | #3

Thanks, this is really useful, and the methodology note helps a lot. The half-of-last-year's-P2WPKH figure is the one that surprised me most.

Your point on question 3 lands. Moving funds to a fresh address only helps until the next spend if change keeps going back to the same address, so rotation has to come before any label or "move your funds" advice. For context, Gem does have a change-address option, but it's off by default. Your numbers make a clear case for revisiting that default, and I'll take this thread to the team.

One follow-up for anyone building this: is rotating change enough as a first step, with the receive address staying stable for users who share it, or do you see a single reused receive address as the bigger problem?

-------------------------

liamjackson | 2026-12-05 17:58:05 UTC | #4

Fresh change by default is the right first step because it is invisible and prevents the whole balance from staying behind a spent key. But a stable receive address is still a real exposure once it has been spent from: later payments to it land on an already-exposed key, and in a single-address wallet that can recreate the same problem. I’d pair default change rotation with a receive-time warning and a one-tap fresh address when the displayed address has been spent from, rather than leaving receive addresses permanently stable. That keeps sharing convenient without silently accepting reuse.

-------------------------

conduition | 2026-12-05 23:28:48 UTC | #5

At this point nobody has any verifiable information because the AI labs and government agencies have decreed it is not in our (their) interest that we know.

All we know for sure is that powerful people are _claiming_ to have a way to weaken ECC, probably by attacking the ECDLP itself (judging by the fact that their announcements target multiple curves, both signatures and encryption). We don't know by how much they have weakened ECC. We don't know what resources are required. We don't know if the attack is theoretical (like the recent Anthropic lattice result which turned out to be a nothing burger) or practically applicable. We don't know if their discoveries require a quantum computer or not. It's possible they are all lying to manipulate the market, but unfortunately given the circumstances and the lack of verifiable information we have to take action assuming the worst case, which would be a classical attack that degrades ECC security significantly.

Since NSA recommended P384 as a temporary migration stepstone, i personally believe it is unlikely that ECC has been trivially broken. More likely they found a more efficient attack that would decrease 256-bit curves' security below 128 bits. Without knowing how much security we have left, we can't say how urgent migration is. 

The best recommendation i have for avg users is to keep your coins on hashed addresses (P2WPKH, P2WSH, P2PKH, or P2SH) in a BIP32 wallet (most wallets do exactly this already). Don't reuse addresses, and don't share or publish your xpubs. If you operate a wallet, make sure your wallet software doesn't send xpubs to any backend servers (addresses are fine). Avoid Taproot if possible. 

As to your specific points, 

1: I strongly recommend it. 

2 and 3. This is mostly up to your team as it depends on your wallet's UX and code architecture. If it were me i would start by ensuring change goes to fresh addresses, and ensure the wallet never shows the same address twice in the receive screen. If a user reuses an address, show a warning to the user about how reusing addresses could be a security risk, and offer some easy one-click way to move those coins to fresh addresses with a low fee.

-------------------------

Anzus_GemWallet | 2026-12-06 09:19:14 UTC | #6

Thanks both, this is exactly the kind of input I was hoping for.

@conduition, your user advice is a good summary of what support should be telling people this week: hashed addresses, no reuse, no sharing xpubs, avoid Taproot for now. And thanks for the clear answer on question 1.

Putting your two replies together with @shridlock's, the order I'll take back to the team is:

1. Change to a fresh address by default.
2. Never show the same receive address twice, with a warning if the one being shown has already been spent from (@liamjackson's point).
3. A one-click, low-fee way to move coins from a reused address to a fresh one.

I can't promise timelines from the support side, but this thread will be the reference when we raise it.

-------------------------

hellostranger | 2026-12-07 10:27:40 UTC | #7

The order you landed on looks right to me. One input on question 2 (exposure labels), from running a classifier against the exposure-classification draft, now BIP-362 (bitcoin/bips PR 2294).

I wrote it from the BIP text alone, then ran the author's 145 reference vectors: 142 match, 0 mismatch, 3 not comparable. The classification is mechanical and well specified, so a per-output label is feasible today. Three things matter for what a wallet tells a user:

1. Show it per key, not only per output. In a single-address wallet like Gem's default, every output shares one key. Once one spend reveals it, they are all exposed together, and the user's question is really "is my key public?"
2. "Not exposed" is a statement about confirmed chain data only. It does not see keys revealed in the mempool, in stale blocks, on fork chains, or off chain. shridlock's "is my key public" topic counts over 100,000 addresses whose key was shown only on Bitcoin Cash and other forks, so a pre-2017 coin can read "not exposed" on Bitcoin and still be public. conduition's point about xpubs sent to backends is the same problem. A label should say what it did not count.
3. UNDETERMINED maps to MIGRATE in the current draft, so a wallet should present it as "treat as exposed", not as unknown.

With those caveats, a label alongside "fresh address" and "move" actions seems more useful than silence. It also gives support staff one consistent answer.

-------------------------

Anzus_GemWallet | 2026-12-07 14:03:13 UTC | #8

Thanks, this is very practical. "Per key, not per output" is the important one for us. With a single address the honest answer is about the key, and showing per-output labels would make it look like some coins are safer than others when they aren't.

Also noted on saying what a label didn't check, and treating undetermined as exposed. I'll add your three points to what I've passed to the team, together with the order from earlier in the thread.

-------------------------

hellostranger | 2026-12-08 11:06:36 UTC | #9

No worries. If shridlock takes the label format I suggested on his thread, Gem could read his list and BIP-362 levels from one file and show the same words his page does. I'll post there once it's settled.

-------------------------

