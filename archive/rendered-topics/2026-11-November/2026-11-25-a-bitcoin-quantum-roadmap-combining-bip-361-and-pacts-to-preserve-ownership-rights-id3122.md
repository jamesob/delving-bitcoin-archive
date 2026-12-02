# A Bitcoin Quantum Roadmap: Combining BIP-361 and PACTs to Preserve Ownership Rights

SecondOrder | 2026-11-25 11:32:28 UTC | #1

Hi all. 

I've been following BIP-361 and Dan Robinson's PACT proposal and thinking about how the two could be combined to balance quantum security with preserving legitimate ownership rights.

Proposed quantum roadmap (I'll keep it brief):

1. Introduce quantum-resistant addresses and signatures.
2. Introduce anonymous PACTs.
3. After a generous migration window, freeze vulnerable legacy spending.
4. Keep anonymous PACT registration open beyond the legacy spending freeze, subject to a minimum maturation period (e.g. 365 days from registration) before recovery is permitted.
5. A quantum canary (automatic tripwire) or proactive consensus upgrade permanently closes new PACT registration.
6. Allow indefinite recovery through valid, matured PACTs.
7. Suspend recovery through PACTs that remain immature at the point of registration closure, allowing a subsequent consensus upgrade to establish a final historical eligibility cutoff based on the available evidence.

This aims to:
1. Preserve anonymity by allowing holders to secure ownership without moving their BTC - particularly Satoshi, whose continued existence need not be revealed.
2. Decouple quantum protection from the debate over abandoned BTC and future mining subsidies.
3. Minimise the risk of quantum theft, thereby protecting the integrity of the network.

There are competing interests across the Bitcoin community, but this feels like a reasonable compromise that addresses many of them.

Thoughts and comments?

-------------------------

statoshi | 2026-11-30 17:29:17 UTC | #2

My general view is that it's a decent start, but insufficient.

1. I'm generally skeptical of any scheme that requires bitcoin holders to take action prior to a migration in order to claim ownership of funds after a deprecation of ECDSA. Not because I think it's a bad proposal, but because I expect very few users will actually take advantage of the functionality.

2. I believe it will be desirable to have as many post-ECDSA deprecation funds recovery options available as we can stomach supporting so that as few users as possible end up in a situation where their funds are permanently frozen.

-------------------------

SecondOrder | 2026-12-02 09:22:33 UTC | #3

Thanks for the response!

2) Couldn't agree more. I kept the roadmap brief to try and focus in on introducing two deadlines, but absolutely those that have never exposed their public key should be able to recover the wallet indefinitely (etc).

1) With respect to point 1 - the intention is two fold
A) buy as much time by separating a spending freeze from an ownership registration deadline, and B) give holders of exposed legacy outputs the opportunity to preserve their ownership rights without revealing which coins they control or even if they exist.
So yes, although many holders may not take advantage of this, at least the community will have done everything reasonably possible to preserve their ownership rights.

-------------------------

