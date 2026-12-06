# Missing a migration deadline should not cost you your Bitcoin

Vincent | 2026-12-05 17:46:42 UTC | #1

Bitcoin holders speak different languages. Some will hear about a migration deadline too late. Some will never hear about it at all. A missed deadline tells us nothing about whether someone still has their wallet seed. Bitcoin should preserve a way for that person to move their coins.

I had AI test one case. If someone else could sign for the same coin, could a Bitcoin validator still enforce the destination the holder chose?

I compared stock Bitcoin Core 32.1 validation with a modified rule on a private test chain. I used a Taproot output created before the test cutoff. Both validators received the same two candidate blocks in separate trials from the same starting point. Both blocks contained the exact same signed payment. One block also carried a proof linking the wallet seed to that coin and that payment.

Stock Core accepted both blocks. The modified validator accepted only the block with the matching proof. When it rejected the other block, the coin stayed unspent. The ordinary Taproot signature was still required.

Then I tested the part that mattered most to me. I changed the destination and supplied a fresh valid signature. The modified validator rejected that payment with the original proof. Signing again was not enough to redirect the money.

I used a public test seed. Anyone with that seed could make a fresh proof for a different payment. What the test showed was that the validator enforced the payment specified by the proof. It did not establish who owned the seed or whether the proof system would withstand a quantum attacker.

[Test results and four-line log](https://www.zlar.com/blog/missing-a-migration-deadline-should-not-cost-you-your-bitcoin)

I chose the output in advance. That leaves a question for protocol design. How could Bitcoin determine which existing outputs should require this proof without freezing out holders whose wallets can’t produce it?

-------------------------

Vincent | 2026-12-06 00:44:49 UTC | #2

I had AI run a separate local test with two signers and one Taproot coin. I gave the second signer the coin’s signing key, the wallet’s watch-only descriptor and a copy of the proof for the first payment. It signed a payment to a different address. Stock Bitcoin Core accepted it. The modified node rejected it both without a proof and with the first payment’s proof.

Then I gave the second signer the test seed. It made a fresh proof for that same signed payment. This time the modified node accepted it.

If all I have is the imported private key my wallet told me to keep, I can still sign the payment. My rule would lock me out.

-------------------------

shridlock | 2026-12-06 04:05:47 UTC | #3

the last line of your second post is where [my P2PK thread](https://delvingbitcoin.org/t/2009-a-5-year-exit-for-the-early-p2pk-coins-instead-of-a-freeze-and-p2pk-spend-stats-2018-2026/3199) starts. when the key is on chain and there is no seed behind it, there is no secret left, and no proof can tell the owner from a thief. the 2009 coins are all like that, they are older than seeds. so the rule can't ask them for a proof, and you don't want a freeze. what is left is time. they leave through a line under a cap

-------------------------

Vincent | 2026-12-06 05:04:21 UTC | #4

You’re right. If an early wallet only ever gave its owner a private key, requiring our seed proof would freeze that person’s coins. Your queue gives those coins a way to move even when Bitcoin can’t tell the owner’s signature from someone else’s.

Our test applies when the wallet did give its owner a seed. My colleague restored his wallet from its 12 words on our private test chain. He used the seed to prove which payment he wanted to make. Someone with only the spending key could still sign, but couldn’t change who got paid. That’s what gave the holder the final say in our test.

-------------------------

