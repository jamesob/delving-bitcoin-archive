# Reducing the stateless SHRINCS signature size: constructions, trade-offs, and open research

Faycal | 2026-12-11 15:39:37 UTC | #1

Bitcoin rarely changes its cryptography. When it does, the choice must be judged not only by the security it provides, but also by the cost of using it. Every additional byte of witness data competes for scarce block space, and every signature adds to the computational work of validating the chain.

The [proposal for a cryptography upgrade](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338) responds to recent concerns about the security of 256-bit elliptic curves and the longer-term threat of quantum computing with deliberately conservative cryptographic choices. That conservatism is understandable, but it raises a question worth contemplating: which costs are inherent to the security guarantees being sought, and which are consequences of the particular constructions chosen to provide them? The most desirable improvements would be Pareto ones: fewer bytes, without compromising security or increasing computational costs.

The proposal, briefly described, introduces an output type that commits to a tree of scripts, supporting post-quantum and elliptic-curve spending conditions, including hybrid signature combinations and the possibility of disabling elliptic-curve spending later.

At its core is SHRINCS, a hash-based signature scheme whose cryptographic security relies on SHA-256. It offers two paths: a stateful one, with signatures as small as 548 bytes, for signers that can reliably maintain state, and a stateless fallback with signatures of 5,777 bytes.

The stateless path follows the SLH-DSA algorithms specified in FIPS 205, using a nonstandard parameter set with a lifetime budget of 2^40 signatures. This choice allows the specification to draw on existing implementations and security analysis, although it acknowledges that known variants could yield signatures approximately 15% smaller. The economic implications are not negligible: one estimate in the proposal's discussion puts the cost of a stateless spend at roughly ten times that of today's key-path spend.

The stateless path therefore presents a particularly interesting optimization problem. How much of its 5,777-byte signature can be eliminated, and at what price?

To answer this question, we evaluated a range of changes against the draft in five studies, all reproducible from the [following public repository](https://github.com/FF-GardenFn/shrincs-plus-research). Two hold up at the draft's own costs: a rearrangement of the stateless layers that is smaller and lower on every measured cost, and a way for several inputs signed with the same key to share part of their signatures. Part 1 presents them, together with a question about future upgrades; Part 2 describes the challenge work that led to these studies.

## Part 1. Two changes, measured according to the draft's own costs

For the comparison to be meaningful, the two studies behind these changes work within the specification's own budget and computational model: 2^40 signatures per key, 16-byte hash values, and costs measured in SHA-256 compressions. Each study first reproduces the specification's published figures before evaluating the proposed changes.<sup>1</sup>

The accompanying reports, reproduction scripts and test signatures are available in the [`proposal/`](https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal) directory of the research repository.

### 1.1. Mixed layers: 646 bytes smaller and lower across all measured costs.<sup>2</sup>

| | Bytes | Verify, average / maximum | Sign, average | Key generation |
|---|---:|---:|---:|---:|
| Draft | 5,777 | 1,577.6 / 2,792 | 1,707,229 | 292,351 |
| Mixed layers | 5,131 | 1,571 / 1,571 | 1,632,585 | 267,263 |

<sup>2</sup> The costs measured are average and maximum verification, mean and 99th-percentile signing, and key generation, counted in SHA-256 compressions; the design is lower than the draft on all five. Definitions and the full table: [section 1 of the repository's proposal page](https://github.com/FF-GardenFn/shrincs-plus-research/blob/6779a1825a6e96f4cb35b2540c5318064405ee48/proposal/README.md#1-mixed-layers).

The construction uses the fixed-sum one-time signature that the draft already employs on its stateful path: radix 32 in the three lower layers, radix 16 in the two upper ones, with nine FORS trees of height 14 and an 11-bit message filter.

The FORS reuse term comes out slightly above the draft's (130.34 against 130.24 bits). On the measured size and cost dimensions, this is a Pareto improvement. Whether it remains one when security is included is an open question: the construction departs from the FIPS 205 algorithm, and its complete security analysis remains outstanding.

### 1.2. A shared top certificate for inputs signed with one key.

If two stateless signatures under the same key agree on the top nine bits of the tree number, the top one-time signature and its nine siblings (704 bytes) are byte-identical.

A signer can arrange this by testing randomizers before signing: 512 trials on average per additional input, costing about 0.2% of one signature's work. Twenty inputs under one static backup key save 13,293 bytes, net of framing. Each signature remains an ordinary stateless signature; realizing the saving on-chain requires a grouped witness format.

The signing rule determines the security implications. The ordered group must be fixed before prefix selection, its capacity charged against the key's lifetime signing budget before the prefix becomes observable, and the signatures released atomically, subject to a group-size cap.

Under the study's security model, this rule preserves the reuse term. Without it, the term can fall below 128 bits: to 123.9 with groups of 20 if a host may add inputs after seeing the prefix.

The repository contains nine full-size test signatures produced by an independent implementation.<sup>3</sup>

### 1.3. A question about future upgrades.

The current signature encoding dedicates its entire indicator-byte space to the existing signature forms. Would it be worthwhile to define an explicit algorithm-versioning mechanism, an upgradeable leaf version, or a key type before deployment, so that future signature improvements can be introduced without unnecessarily repeating the migration process?

A complete response to this question is twofold: it must account for the philosophical, economic and ontological nature of Bitcoin, as well as its engineering constraints. The two are inseparable, because the mechanisms through which Bitcoin evolves must remain consistent with the properties that define it. This post focuses on the engineering side; the broader question will be treated in a topic of its own.

On the engineering side, the concern is that without an appropriate extension mechanism, introducing a subsequent signature scheme could require a new output type or additional consensus changes.

<sup>1</sup> Currently, both studies' security figures are those of a classical accounting. Neither study addresses a quantum attacker yet.

<sup>3</sup> These test signatures are accepted by the draft's reference code (revisions ab78e53 to b9464f9), and its signer reproduces them byte for byte.Footnote edited on December 11, 2026.


## Part 2. SHRINCS+ size challenge

I recently took part in the public SHRINCS+ signature-size challenge ([Layr-Labs/shrincs.golf](https://github.com/Layr-Labs/shrincs.golf)). The challenge uses the same lifetime budget of 2^40 signatures and requires a classical forgery bound of Q/2^127, with correctness, security and resource bounds proved in Lean 4 for the submitted RISC-V programs.

As of December 8, verified entries have reached 2,803 bytes. However, the challenge measures computational work in 64-byte blocks of an idealized oracle and permits a larger signing budget. Its signature sizes are therefore not directly comparable with those of the SHRINCS draft.

The challenge nevertheless provides a useful environment for investigating alternative constructions, encodings and authentication structures, some of which may inform the development of the actual proposal.

### 2.1. Combinatorial encoding through ranking

The principal idea is to interpret the WOTS+C layer digest as a single integer encoding both the layer label and the rank of a fixed-sum digit tuple, rather than restricting the encoding to a rectangular subset of the digit space.

The decoder uses exact combinatorial counting: it splits the digit sequence into two halves and reconstructs the corresponding fixed-sum tuple without enumerating every admissible combination. This allows more efficient use of the available encoding space.

Four entries incorporating this construction were accepted by the challenge's verifier, with signature sizes ranging from 2,852 to 2,844 bytes. Subsequent leading entries adopted and credited the decoder.

### 2.2. Independence from the few-time signature construction

An important property of the ranking decoder is that it is not tied to a particular few-time signature construction. In the challenge, for example, it has been used throughout with a forest of linked rounds in place of FORS.

The SHRINCS specification considers two smaller variants, SPHINCS+C and PORS+FP, but does not consider a forest of this kind. This raises the question of whether some of the constructions explored during the challenge remain advantageous under the draft's own computational constraints.

When we evaluated forest-based designs using the draft's signing and verification cost model, the ranked one-time signature was selected in each of the best configurations found, yielding projected signature sizes of approximately 3,300 to 3,600 bytes.

These figures establish a direction worth investigating, not a security result: the security of these constructions in the draft's setting remains unproven.

### 2.3. Further constructions and negative results

The repository also contains:

- A subtree-search technique developed during the challenge and first published in this repository. A search over unused subtrees makes two half-roots agree on a residue, allowing the signature to omit information that the verifier can reconstruct. A 2,831-byte construction was certified through our own local build, and a 2,822-byte construction is specified with partial proofs.
- Three structural approaches ruled out under their stated security and resource constraints, accompanied by reproduction scripts.
- A conditional lower bound for the design family investigated, together with the assumptions under which that bound holds.
- Earlier constructions, incomplete proofs, parameter studies and known issues.

The entries currently leading the challenge are the work of other participants. The material published here is research material and has not undergone an independent security audit.

### Closing remarks

Unfortunately, due to a health condition affecting my hands, I cannot continue this work for now.

I have made the research material publicly available, including both the approaches that worked and those that did not. My aim is for others to build upon the former without having to repeat the latter.

Anyone wishing to examine, correct, reuse or extend this work is welcome to do so, including the current participants in the challenge.

-------------------------

Faycal | 2026-12-10 19:41:37 UTC | #2

December 10, 2026 

Update: 3 results since the initial post.

**1. The shared-certificate test signatures pass the draft's reference code.** All nine are accepted by shrincs-bip at four revisions (ab78e53, the one the studies used, through b9464f9), every altered copy is rejected, and its signer reproduces the nine byte for byte. [Details](https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/shared-certificate/reference-check)

**2. Mixed layers now has a working implementation.** Every signature is 5,131 bytes; verification costs 1,571 compressions on every valid signature (message plus context of at most 53 bytes); stateless key generation 267,263; the mean signing work of 20 signatures is within one standard error of the model's 1,632,585. With the draft's parameters, the same code produces the draft's signatures byte for byte. Two choices would need a sentence in a specification: the mixed key's seed material is derived from the caller's seed under its own label, so one seed never gives two suites shared one-time keys; and stateless signing can fail, with probability about 2^-140 over a key's lifetime. The test vectors include negative cases, one rejected only by the fixed-sum check, so a port that drops a check fails its tests. [Code and vectors](https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/mixed-layers/impl)

**3. Bytes against signing work.** The [benchmark thread](https://delvingbitcoin.org/t/empirical-block-space-latency-benchmarks-for-post-quantum-signatures-under-bip-360-depth-1-p2mr-reproducible-offline-rust-cli/3446) made the point that a witness already pays for its own verification. Here is the stateless signature's size under three rules for verification, at each multiple of the draft's signing work, keeping the draft's reuse margin:

| Signing work | Draft's verification limits | A block of these payments checks no slower than P2TR | Each input's witness pays its verification |
|---|---:|---:|---:|
| 1x | 5,131 | 5,099 | 4,925 |
| 2x | 4,809 | 4,809 | 4,539 |
| 4x | 4,505 | 4,505 | 4,265 |

The middle column keeps a full block no slower to check than today's. The right column trades node time for bytes: without SHA-NI, a full block of its 1x design takes 2.8 times as long to check as a block of P2TR payments. Signing work binds throughout, through its 99th percentile. Allowing twice the draft's signing work means up to about 3.9 s per stateless signature instead of 1.9 s on a Pi Zero 2 W, and 15 s instead of 7.7 s on an RP2350, scaled from [kdmukai's measurements](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/119). [Tables and scripts](https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/background/signing-frontier)

This is  still classical accounting, not yet  security proof. Issues and pull requests are welcome.

-------------------------

moonsettler | 2026-12-11 12:16:59 UTC | #3

I'm going to put it in here too: The stateless fallback block space cost should be cut in half the very least! 2^20 signature budget is enough for a thousand lifetimes for the vast majority of bitcoin users. It's not a super bad idea to keep a 2^40 option open, in case anyone needs it. People like to scream "Don't cook your own crypto!" But Bitcoin has very specific needs and resource constraints, schemes developed for the world wide web, don't necessarily make sense to adopt straight up. I think optimized structures for the 20 and 40 bits sig budgets make total sense.

Additionally decoupling the stateful and stateless components of SHRINCS will also help marginally reduce the size. The Script tree is a perfectly fine substitute to the stateful part given a simple WOTS+C primitive in script.

-------------------------

Faycal | 2026-12-11 15:21:12 UTC | #4

Thanks, that is measurable, so I ran it: the same searches as in the post, with the signature budget as a parameter, the draft's cost model, the same accounting of the reuse term, and every design held to "no worse than today's draft on every cost".


| Signatures per key | The draft's construction, re-tuned | Mixed layers |
|---|---|---|
| 2^20 | 4,001 B | 3,607 B |
| 2^25 | 4,401 B | 3,911 B |
| 2^30 | 5,057 B | 4,313 B |
| 2^35 | 5,345 B | 4,745 B |
| 2^40 | 5,777 B | 5,131 B |

So a 2^20 budget is worth a lot: 31% off with the draft's own algorithms, 38% with the mixed design, and 41% (3,397 B) if signing may cost twice as much. It does not reach half (2,888 B) in the families we search: even if verification only has to fit what the witness pays for and signing may take eight times as long (about 11 s on a Pi Zero 2 W), the smallest we find is 3,029 B, and at 2,888 B the reuse term tops out at about 120.7 bits. Other few-time schemes or shorter hash nodes are outside that search.

One thing to weigh with a small budget: it is a hard limit. A 2^20 key that signs 2^21 times is already below its target on this term (about 125 to 128 bits), and at 2^25 it is at 95 to 113. Every use of the key counts, including signatures that were never broadcast and those made from a restored backup, so the signer has to be sure of its count, which is a weaker form of the state the stateless path exists to avoid.

On decoupling the stateful and stateless parts I have no numbers yet.

Tables, parameters and scripts: \[signature budget\]( https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/background/signature-budget )

-------------------------

moonsettler | 2026-12-11 16:45:16 UTC | #5

[quote="Faycal, post:4, topic:3454"]
So a 2^20 budget is worth a lot: 31%
[/quote]

Hmm. I would have thought it would be closer to 50%. 40 something...

On keeping track of the number of signatures: In practice for the typical user this is a complete non-issue. The vast majority of bitcoin users won't sign a 100 times in their lives. And we are talking about a general context, where EC only spend with no address reuse is permitted and likely will be the widespread behavior unless new information emerges.

Some applications/protocols may feel the need to keep track of it, but I would suggest to opt for a 40 bit budget instead if you sign a lot and sign automated for the same address/keys.

What is the best case **without** the stateful super structure for 2^20 (~3.5K?) compared to 2^40 mixed with the current proposal (5,777)?

-------------------------

Faycal | 2026-12-11 23:26:22 UTC | #6

Regarding the "40 something" , it is present once signing may cost more. 

At 2^20 the mixed design is 38% smaller at the draft's signing cost (3,607 B), 41% at twice (3,397 B), 44% at four times (3,221 B) and
47% at eight times (3,077 B). The 31% was the draft's own construction re-tuned.

On your question: those figures already are the stateless construction on its own. In the draft's reference code the stateful part costs the stateless path one tag byte in the signature and
16 bytes in the public key (its root), nothing more. So a decoupled 2^20 key is about 3.4 to 3.6 KB, against 5,131 B for the mixed design at 2^40 and 5,777 B for the draft. Your \~3.5K is
right.

Your point that most people will never sign a hundred times argues for going below 2^20, so I ran that too (same search and costs, the draft's reuse margin):

| Signatures per key | Draft's signing cost | Twice the signing cost |
|----|----|----|
| 2^20 | 3,607 B | 3,397 B |
| 2^16 | 3,285 B | 3,125 B |
| 2^14 | 3,125 B | 3,029 B |
| 2^12 | 3,013 B | 2,901 B |
| 2^11 | 2,981 B | 2,885 B |

Half of today's size (2,888 B) is reached at about two thousand signatures per key, with twice the signing work; at the draft's signing cost it stops at 48%.

On counting I agree for a person, and the numbers support you: a small-budget key degrades slowly. The 2^11 design that signs 2^16 times is still at about 117 bits on this term. Offering a
small budget next to 2^40 would mean more than one parameter set in consensus: the same verification code with different constants.


Concerning your decoupling idea: if one stateless key is reused across all of a wallet's addresses, the budget counts the wallet's whole life. What number would you be comfortable 
with for a personal wallet: 2^12, 2^16, 2^20?


Tables and script:

https://github.com/FF-GardenFn/shrincs-plus-research/tree/main/proposal/background/signature-budget/small-budgets

-------------------------

moonsettler | 2026-12-12 00:41:34 UTC | #7

[quote="Faycal, post:6, topic:3454"]
Concerning your decoupling idea: if one stateless key is reused across all of a wallet’s addresses, the budget counts the wallet’s whole life. What number would you be comfortable with for a personal wallet: 2^12, 2^16, 2^20?
[/quote]

I think 2^20 is still absolute overkill for the average user as a budget, but can't discount that an absurd number would be reassuring psychologically (and also makes counting signatures in typical usage like cold storage a non-issue).

On the other hand it feels kinda like just doing the same thing the authors did with the 40 bits. Ideally the wallet developers would pick parameters based on the intended UX and users would pick a wallet based on their expectations of it. While I'm personally hesitant to go below 2^20, maybe someone else would.

[quote="Faycal, post:6, topic:3454"]
The 2^11 design that signs 2^16 times is still at about 117 bits on this term.
[/quote]
Makes me feel even worse about the 40 bits budget choice. Gonna have to think some more about this.

-------------------------

conduition | 2026-12-13 16:14:06 UTC | #8

i will say that the SHRINCS working group was once heavily invested in the potential of rejigging the stateless path to ditch SLH-DSA and pursue smaller signatures, using novel FTS schemes like BGS-CC, BPORS+FP, or more recently, constructions inspired by submissions to the https://shrincspl.us/ competition. Jonas even managed to convince me of dropping SLH-DSA a month or two ago, and we started research for how to do it: https://github.com/SHRINCS/shrincs-bip/issues/74. 

But then we realized that none of the novel FTS constructions that admit these smaller signatures have robust security proofs. We were not interested in submitting a proposal for a scheme without a thorough, human-readable QROM security proof. Producing one would delay the proposal by at least 6 months, and would delay implementation even more so (because implementors could not pull in existing SLH-DSA code). 

I am still personally hoping to pursue a SHRINCS+ at some point, and potentially combine it with SNARK-based aggregation. However I expect this will be a multi-year endeavor and not something we can or should vibe code our way through and push out the door in a hurry.

-------------------------

