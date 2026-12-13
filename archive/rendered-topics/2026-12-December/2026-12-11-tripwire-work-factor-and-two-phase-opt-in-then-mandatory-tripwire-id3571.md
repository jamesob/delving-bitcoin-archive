# Tripwire work factor and two-phase opt-in-then-mandatory tripwire

nothingmuch | 2026-12-12 01:45:56 UTC | #1


## Current proposal: $n=1$

The current [tripwire proposal](https://groups.google.com/g/bitcoindev/c/o0fF8tYMU8c) requires the discrete log of the NUMS point $H$ whose $x$ coordinate commits to the standard generator $G$ to be published.

This has been criticized for being confiscatory in nature, and for the tacit assumption that a single NUMS point being broken implies it is cheap to attack an arbitrary number of keys. This appears to be largely a concern over premature triggering of the tripwire.

## Conservative tripwire: $n \gg 1$

A more conservative condition might require demonstrating that significantly more than one key can be broken.

Assuming $n=1$ is too few, a strawman value of $n$ that should be uncontroversial is $n \approx 2.1e15$, or roughly one NUMS point per sat in circulation.

This would imply that the triggering entity could have attempted to steal the entire supply if the entire supply was maximally fragmented into single sat UTXOs.

A more reasonable value of $n$ might be the market cap divided by some target cost, or perhaps something proportional to the UTXO set size, or the number of largest UTXOs required to control some significant share of the currency, such as the number of unspent P2PK coinbase outputs.

Disclosure: I think the right value is $n=1$, as currently proposed.  The main purpose of this post is to argue that if $n=1$ is controversial because it is too small, and $n=2.1e15$ is trivially too high, there should exist some least worst value for $n$.

## Proving $n$ discrete logs succinctly

Suppose NUMS points are defined by $H_i = \operatorname{lift\_x}(\operatorname{SHA256}(i))$.

A naive proof of size $O(n)$ would just list these in order, analogous to the current proposal. For the strawman value of $n = 2.1e15$, which hopefully would convince anyone that ECC security is truly dead and gone, that would unfortunately imply a 120 PiB proof for P-521. Therefore, for larger values of $n$ to be tolerable, it would be nice if these proofs could be compressed.

A batch Schnorr-type proof involving random linear combinations could do this with size $O(1)$, but unfortunately this only proves knowledge of the DL of the random linear combination, and so such a proof would only be equivalent to the $n=1$ case. A random NUMS point would still provide stronger evidence of an online DL capability, the rationale given in the current proposal for not doing that is the simplicity of the specification with respect to one fixed point.

Since zero knowledge is not a requirement, a strawman scheme might consist of a Merkle tree with the ordered discrete logs of the NUMS points at the leaves, opened at random locations. The soundness of such constructions has been studied in the NiPoPow and FlyClient papers, and with increasing complexity various techniques employed in STARK proofs.

## Two-phase tripwire

Under the assumption that $n \gg 1$ is acceptable for a mandatory tripwire mechanism, some users may desire opt-in tripwire with $n=1$, or perhaps based on a weaker curve. https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485 argument does not justify this earlier phase mechanism, but incentives might be more aligned to also bolster the assurances provided by such an opt-in mechanism by also posting a bounty, in line with https://delvingbitcoin.org/t/qcap-a-bitcoin-native-quantum-canary-alert/2498.

-------------------------

AdamISZ | 2026-12-12 11:35:31 UTC | #2

Fun thoughts about how you'd compactify the multiple-points case. Indeed something hash based, sampling etc.

But yeah to the extent the mechanism makes sense at all, it probably has to be $n=1$. It's unlikely to get triggered, there is mostly a negative rather than positive incentive to do it, in particular if computational (and therefore energetic, financial) cost is taken into account. It doesn't feel practically sensible to say "I'd participate in a tripwired output type, but I really want to see 10 impossible things before breakfast (NUMS breaks), not 1, so nah, not for me".

-------------------------

