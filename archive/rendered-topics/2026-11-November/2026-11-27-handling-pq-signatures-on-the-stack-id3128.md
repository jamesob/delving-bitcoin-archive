# Handling PQ signatures on the stack

conduition | 2026-11-27 00:08:48 UTC | #1

A few weeks ago i opened this PR, which would be the first step towards optimizing core to handle large stack elements: https://github.com/bitcoin/bitcoin/pull/36721

The primary motivation for me is for PQ signatures like SHRINCS. There is no PQ signature scheme available today (except isogenies) whose signatures would fit inside the current 520 byte stack element size limit. 

This thread is meant to broaden the discussion. The general question is: 

# How do we safely handle large stack elements?

## Background

The SHRINCS working group's secondary project, in collaboration with P2MR devs, is [a BIP that adds a new tapscript version that redefines the CHECKSIG opcodes, and raises the stack element size limit to 6kb](https://github.com/SHRINCS/shrincs-bip/pull/76) to accomodate PQ signatures. This BIP contains rationale for why we feel raising the stack element size limit is the right way to go. (Warning, the BIP is currently being rewritten.)

Further to that, we also have an open github issue for discussion of the subject. https://github.com/SHRINCS/shrincs-bip/issues/3 - I would ask that readers avoid chiming in on that issue unless they would specifically like to help us draft the CHECKSIGMUX BIP linked above. Let's keep general design discussion here.

Increasing the stack element size limit presents DoS risks to bitcoin nodes. Scripts can duplicate and hash large elements, causing much worse CPU cycle consumption than is possible today with the 520 byte limit. `OP_RIPEMD160` is especially bad for this, as it lacks hardware acceleration. Other opcodes like `OP_VERIFY` and `OP_IFDUP` and `OP_EQUAL` scan stack elements byte-by-byte, which can be surprisingly slow if run repeatedly (not as bad as hashing though).

Now I'll survey the ways that I know of to handle large stack elements. I'm going to assume we are deploying a new tapscript version that supports PQ sigs, but most of the ideas apply equally well if we deployed PQ sigs using `OP_SUCCESS`.

## Lazy Option: Chunking

Keep the existing 520 byte limit in consensus, and expect any new opcode that requires consuming more than 520 bytes to pop multiple stack elements and concatenate them. 

### Benefits 
- Would require no work on the part of devs to improve implementation performance or assess changes to existing tapscript rules.
- Nothing new to reason about in terms of consensus, or code DoS surface.

### Drawbacks

This raises some unintuitive protocol-level edgecases:

- The same object could now be encoded on the stack in myriad ways, by translating bytes between leading and trailing edges of different elements prior to concatenation.
- The order of concatenation must be standardized.
- Opcodes should not determine how many elements to pop based on untrusted input.

Most edgecases are easy to handle at the protocol-level, if a bit awkward.

The main drawbacks of chunking are at user and wallet level. 

- Parsing signatures from a transaction (e.g. a pre-signed one), or pushing signatures onto a transaction witness, requires carefully replicating consensus-level chunking logic.
- More complex scripting may need extensive stack element juggling.
- Chunking incurs a small amount of size overhead due to the additional length encoding prefixes for each chunk. Negligible compared to the size of PQ signatures.

## Strict Option: Opcode blacklisting

In the new tapscript version, we can define whatever rules we want for opcodes, and this means we can define some opcodes so that they work on "large" (>520b) stack elements, while others only accept small (<=520b) elements, and fail the script otherwise. 

This begs the question: Which opcodes are blacklisted? How do we decide?

Obviously signature-checking opcodes would need to be whitelisted to work on large elements. 

Duplication opcodes like `OP_DUP` should probably reject large inputs, or at the very least have some sort of budget which prevents repeated duplication. This seems like an easy win: It removes an entire class of attack vector (DUP-and-hash, DUP-and-scan, etc). 

Some opcodes (hashing, scanning, etc) may still be expensive when run on large elements, but notice that there is no longer any way for a script to duplicate a large element. It is impossible to run these opcodes on the same element more than once, unless the transaction explicitly pushes the element in the witness again (expensive bandwidth for the attacker). So i would reason that we could probably leave these opcodes as-is, provided that duplication (or mutation) is tightly guarded.

We need to be careful about opcodes which don't discard the inputs, but whose runtime cost can still be linear in the byte-size of their inputs. E.g. `OP_ROLL`, or `OP_TOALTSTACK`, due to `memcpy` calls. These can be easily mitigated by representing stack elements as pointers (shameless plug for [my PR](https://github.com/bitcoin/bitcoin/pull/36721)). 

### Benefits

- Clean implementation profile, on the protocol and wallet side.
- Resource limits are enforced by consensus.

### Drawbacks

- Removes features, by disabling DUP for large elements. It's not clear if duplicating signatures is useful, but it could potentially hinder some forms of simple covenants if it is not possible to both hash and check a signature in the same script. 
  - Whatever utility there may be in duplicating large non-signature data is unexplored territory. 
- Requires careful reasoning about the remaining non-blacklisted opcodes to ensure no other DoS surface exists.


## Thorough Option: Optimized Implementations

Enumerate all the opcodes whose runtime cost depends on input size. Profile and sort them by most-vs-least expensive per byte, and start chipping away at the worst offenders with in-code optimizations. 

For instance:

- deploy a hash-cache to handle expensive hash opcodes.
- represent stack elements with pointers reduce the cost of duplication.
- cache an element's truthiness to handle `OP_VERIFY`
- etc etc.

### Benefits

- Exact same utility profile as today.
- Improves today's TX/block validation performance as a side-effect.
- Non-consensus. Not coupled to any BIP. Work can be started today.

### Drawbacks

- Increases node implementation burden.
- Requires careful reasoning about opcodes to survey DoS surface.


## Adventurous Option: GSR

GSR's varops budget ([BIP-440](https://github.com/bitcoin/bips/blob/9f3d3bc6a60db16efbdc71ac8f7ea30217fc0c39/bip-0440.mediawiki)) would nullify this problem, by introducing a proper accounting system for compute and memory costs. If a transaction fails to pay for its compute cost, the script will fail without wasting additional cycles. 

### Benefits

- Resource limits are enforced by consensus.
- Doesn't restrict scripting features (if coupled with [BIP-441](https://github.com/bitcoin/bips/blob/9f3d3bc6a60db16efbdc71ac8f7ea30217fc0c39/bip-0441.mediawiki), it expands them)

### Drawbacks

- Complex protocol implementation
- Slew of additional vetting and testing needed

## Isolationist Option: Sig stack

Introduce a new stack specifically for signatures, and have CHECKSIG opcodes pop from that stack and only that stack. Keep signatures completely separate from the regular main/alt stacks. No opcodes can act on signatures except those which explicitly pull from the sigstack. 

### Benefits

- Conceptually clean.
- Demonstrably nullifies interpreter DoS risks of large stack elements, outside the CHECKSIG opcodes and any others that touch the sigstack.

### Drawbacks

- Removes features: we can't work with signatures in script at all.
- Departure from traditional bitcoin script semantics


## Middle option: Mix & Match

We could combine implementation-level fixes with new consensus rules. For instance: implement a pointer representation of the stack so that opcodes like and `OP_DUP` and `OP_ROLL` become constant cost, but blacklist other opcodes like hashing or scanning.

-------------------------

ajtowns | 2026-11-27 04:35:39 UTC | #2

My view, fwiw:

 * :-1: Chunking -- dumb; the tapscript limits are upgradable precisely so that new consensus changes don't have to work around arbitrary restrictions.
 * :person_gesturing_no:Opcode blacklisting -- defeats the purpose: if we're trying to have big signature data on the regular stack to be able to manipulate it in interesting ways, then this approach would blacklist some of those interesting ways
 * :smiling_face_with_horns: Optimized implementations -- this seems the opposite of "thorough" to me: you have to guess at how things might be used and work out clever optimisations that cover those use cases, and if you forget some things you've opened up a potential vulnerability that real spends/users might already rely on that you can't close. Worse, optimising is good on its own merits, and full of fun puzzles, so this approach can be dangerously seductive.
 *  :1st_place_medal: GSR's varops budget -- this seems obviously the right approach to me if you want scripts to be able to do remotely clever things with non-trivial amounts of data
 *  :1st_place_medal: Isolated sig stack -- this seems the simplest approach if you're willing to throw away the idea of scripts doing clever things with signature data (or defer it until GSR/similar is implemented on some separate track). It has the additional potential benefit that an isolated stack could get a greater discount (as [discussed here](https://delvingbitcoin.org/t/segwit-commitment-to-post-quantum-witness-data/2702)).

(Someone should tell the admins not to let me use emojis)

-------------------------

conduition | 2026-11-27 15:22:42 UTC | #3

[quote="ajtowns, post:2, topic:3128"]
* :person_gesturing_no:Opcode blacklisting – defeats the purpose: if we’re trying to have big signature data on the regular stack to be able to manipulate it in interesting ways, then this approach would blacklist some of those interesting ways
[/quote]

I mean, you can still do interesting things, e.g. OP_SIZE on SHRINCS sigs would let you restrict signatures to stateful or stateless paths. Just not duplication.

[quote="ajtowns, post:2, topic:3128"]
* :1st_place_medal: Isolated sig stack – this seems the simplest approach if you’re willing to throw away the idea of scripts doing clever things with signature data (or defer it until GSR/similar is implemented on some separate track). It has the additional potential benefit that an isolated stack could get a greater discount (as [discussed here](https://delvingbitcoin.org/t/segwit-commitment-to-post-quantum-witness-data/2702)).
[/quote]

I had assumed that new witness discounts would probably not be deployed alongside SHRINCS, but if you're considering that, then we should probably do something a little more thorough. One possible idea here, similar to @sipa's witness styles idea

https://delvingbitcoin.org/t/segwit-commitment-to-post-quantum-witness-data/2702/17

-------------------------

Julian | 2026-11-27 15:53:15 UTC | #4

My biased suggestion would be to minimize the drawbacks of the adventurous option and try to solve this at the root cause. Script has arbitrary fixed limits and no real accounting for compute.

If GSR is viewed as too ambitious, I would make PQ sigs depend only on BIP 440: introduce 0xC2, increase the stack limits, and maybe fix the number type (unsigned big integers), since that can't be soft-forked in cleanly later. This would leave restored opcodes etc. open, but significantly reduce the consensus surface compared to full GSR.

-------------------------

EthanHeilman | 2026-11-27 23:07:01 UTC | #5

Optimized Implementations seems like a win regardless of increasing the stack size and sometime we should probably be doing.

With regard to opcode blacklisting. If we limit `OP_DUP` <= 520 b you can get equivalent functionality  by requiring that the witness contain the stack element twice and then using `OP_EQUAL` but now the spender pays for the increased size.

Limiting the stack size that an opcode than operate on is already part of the Bitcoin, pushes are limited as are many of the math opcodes. Limiting `OP_DUP` in this way might be a decent. compromise.

[BIP-347](https://github.com/bitcoin/bips/blob/9f3d3bc6a60db16efbdc71ac8f7ea30217fc0c39/bip-0347.mediawiki) `OP_CAT` makes this compromise as well, by limiting OP_CAT to failing if it would push a stack element larger than 520 b.

-------------------------

conduition | 2026-11-28 00:02:36 UTC | #6

[quote="EthanHeilman, post:5, topic:3128"]
With regard to opcode blacklisting. If we limit `OP_DUP` <= 520 b you can get equivalent functionality by requiring that the witness contain the stack element twice and then using `OP_EQUAL` but now the spender pays for the increased size.
[/quote]

Unfortunately `OP_EQUAL` pops its two input elements, so you could use it to check that two large elements are equal, but then the elements are gone and you can't do anything with them.

-------------------------

sipa | 2026-12-01 23:26:48 UTC | #7

I think we should distinguish here whether we're designing something for a shorter term "risk mitigation" phase, or a longer term "actual PQC migration" phase (see https://delvingbitcoin.org/t/pqc-output-type-discussion/2749/2).

In my view, for the shorter term, we want to minimize changes: in consensus, in wallets, in workflows. The goal shouldn't be to design something with the maximum extensibility or features. The goal should be giving users and wallet developers an option to start adding a PQC branch in their outputs. For that, I don't think the restrictiveness of opcode blacklisting is relevant. For realistic spending policies you don't need duplication, hashing, or equality checking of signatures. So for that phase, my view is:
* :person_gesturing_no: Chunking – this is silly.
* :+1: Opcode blacklisting –  simple to analyze, small change, does everything we need. Doesn't deserve a medal as the long-term ideal, but I don't think we should care about that in this phase.
* :neutral_face: Optimized implementations –  I think these are independently useful if they improve the worst case. Relying on them as a precondition for a consensus change may makes sense if it would introduce one easily-identifiable and analyzable new worst case. But I don't think that's the case here; all sorts of things just become proportionally slower.
* :rainbow: GSR’s varops budget – This is conceptually the right approach when dealing with increasing variance in resource costs of opcodes, but I don't think it should be in scope for this stage. We need a focused change that adds the ability for PQC branches, not rethink the functionality and costs of Script in general.
* :unicorn: Isolated sig stack – I really like this as a way of structuring things better and increasing witness discount in the future. It doesn't need to come with functionality restriction if varops opcodes exist that copy from sig stack to normal stack. But I also think it should be out of scope for this phase; without future witness discount (which also seems off the table for this phase) I don't think there is a compelling case for.

For a longer-term migration output type / script type, I think we want things like varops and isolated signatures that are further discounted (even if that further discount is only added post Q-day, as yet a new script leaf version or so).

---

#### Regarding opcode blacklisting

> This begs the question: Which opcodes are blacklisted? How do we decide?

Anything that adds a value over 520 bytes onto the stack (except through `OP_PUSHDATA2` because there it is paid for using witness bytes), I think, including `OP_DUP`. For `OP_ROLL`, `OP_TOALTSTACK`, `OP_FROMALTSTACK` adding a simple `std::move` should suffice to avoid copying in the Bitcoin Core interpreter implementation.

There may be a case for restricting opcodes that are $\mathcal{O}(n)$ in their *input* too (e.g. hashing opcodes, `IFDUP`, ...), but I don't think that's very important as the computation cost is already paid for by witness bytes.

> These can be easily mitigated by representing stack elements as pointers (shameless plug for [my PR](https://github.com/bitcoin/bitcoin/pull/36721)).

I think that's only useful for dealing with `OP_DUP`. The stack already consists of `std::vector`s which store their data in a separately-allocated pointed-to block. Moving vectors is $\mathcal{O}(1)$.

-------------------------

instagibbs | 2026-12-04 14:23:19 UTC | #8

I largely agree with @sipa on this topic. In the short term we are stuck with the Bitcoin Script we have, which means we need to be very careful to not allow blowups, and that means more or less whitelisting/blacklisting.

One caveat is that `IFDUP` means that the large read can be repeated many times, causing verification blowup outside the size of the witness bytes (outside of doing more optimization-driven-development).

Sticking with emoji driven development:

I propose :handshake:  a couple simple rules that all opcodes in this new environment must abide by :man_police_officer:  :

1. Elements over 520 bytes :pig_face:  only come from the witness.
2. Any opcode that reads the contents of one removes it from the stack. :writing_hand:

|  | Opcode | Operand over 520 bytes |
|----|----|----|
| ❌ | `DUP` `2DUP` `3DUP` `OVER` `2OVER` `TUCK` `PICK` | fail if any element it would copy is over 520 bytes |
|  |  |  |
| ❌ | `IFDUP` | fail, whether the operand is true or false |
| ✅ | everything else | unchanged |

-------------------------

roasbeef | 2026-12-05 03:48:31 UTC | #9

I agree w/ others than chunking certainly isn't the way to go, as it pushes a burden on wallets/signers that should be handled by validating node implementations.

Optimizations at the implementation level (eg: stack element reference counting and other variations) are worth while as they may serve to partially mitigate the increased validation costs that accompany larger signatures and/or future op codes that permit more expressive stack manipulation (cat and friends).

[quote="conduition, post:1, topic:3128"]
Introduce a new stack specifically for signatures, and have CHECKSIG opcodes pop from that stack and only that stack. 
[/quote]


The isolated stack option seems worthwhile, granted that op codes are added to allow normal Script to interact with this new stack (albeit with restrictions). As otherwise we'd preemptively prevent future schemes that may want to dynamically assemble or interact with a signature on the stack (though that may not exactly be feasible if current signature candidates are based on massive merkle hyper trees (slh-dsa) or lattices). 

---

With all that said, given that if we're adding a new tapscript/output type entirely, we're free to redefine the semantics of stack elements as pertains to signatures and new op codes. 

IIUC @instagibbs's idea would be compatible with the `OP_SIZE` (forcing the XMSS path in SHRINCS) trick that @conduition mentioned (as `OP_SIZE` only reads the length of the stack item and not the item itself).

-------------------------

conduition | 2026-12-05 14:59:16 UTC | #10

I think you've all convinced me, esp given the newfound urgency. I've made an issue to update CHECKSIGMUX: https://github.com/SHRINCS/shrincs-bip/issues/110

-------------------------

conduition | 2026-12-05 23:56:56 UTC | #11

We have moved the CHECKSIGMUX BIP to a new repo to keep it separate from SHRINCS: https://github.com/pqc-workgroup/CHECKSIGMUX

-------------------------

EthanHeilman | 2026-12-06 20:11:19 UTC | #12

[quote="instagibbs, post:8, topic:3128"]
`DUP` `2DUP` `3DUP` `OVER` `2OVER` `TUCK` `PICK` fail if any element it would copy is over 520 bytes

[/quote]

Altering `DUP` in this way makes equality comparisons for elements > 520 impossible, but maybe there is a way to solve this with a new opcode:

`INPLACE_EQUALS` compares two elements on the stack, pushes if they are equal, does not pop them. If we increased `PUSH` to allow elements >520 bytes. This would allow you to compare the stack element X to the value Y without needing a `DUP` using the following script:

`Initial stack: [Y]`

`PUSH X          // Stack: [Y, X]`

`INPLACE_EQUALS  // Stack: [Y, X, True]`

Since you had to push Y on the stack, you pay vbytes proportional to Y. This solves the problem with `DUP` creating stack large elements without a proportional vbyte cost.

A similar approach would be `DUP_COST Y` that duplicates the current stack element if and only if the stack element has the byte length less than or equal to Y. This also makes the vbytes cost proportional to the `DUP` since Y must live in the spend script.

-------------------------

ajtowns | 2026-12-06 22:35:03 UTC | #13

[quote="instagibbs, post:8, topic:3128"]
I propose :handshake: a couple simple rules that all opcodes in this new environment must abide by :man_police_officer: :

1. Elements over 520 bytes :pig_face: only come from the witness.
2. Any opcode that reads the contents of one removes it from the stack. :writing_hand:
[/quote]

This disallows constructions like `DUP SHA256 <h> EQUALVERIFY NEW_CHECKSIG`, which I think just means that signature schemes have to be converted from "large-pubkey and large-signature" to "hash-of-pubkey and (large-pubkey + large-signature)" with `NEW_CHECKSIG` doing the pubkey-matches-hash as well as signature-is-from-pubkey logic intrinsically.

In this model, I'm not sure that there's much benefit to supporting `big-witness-value SHA256` at all -- you can't do any other operations on the data you hashed, so it's only serving as proof of preimage publication, where that preimage might have some use outside of bitcoin consensus logic (ie inscriptions or perhaps as an input for client-side validation of some sort).

Having OP_SIZE, OP_CHECKSIGNEW (for the sig, not the pubkey/msg) and stack moves being the only opcodes that accept large witness items would be fairly easy to reason about I think, though obviously not very flexible for programming.

[quote="EthanHeilman, post:12, topic:3128"]
`INPLACE_EQUALS` compares two elements on the stack, pushes if they are equal, does not pop them.
[/quote]

`INPLACE_EQUALS VERIFY INPLACE_EQUALS VERIFY INPLACE_EQUALS VERIFY ...` would have the same performance concerns as `IFDUP VERIFY IFDUP VERIFY ...` ([ref](https://github.com/bitcoin/bitcoin/pull/36721#pullrequestreview-5894657586)) as far as I can see? If large witness items are restricted to signatures, this would only add the ability to test whether two signatures on the same input are the same, which doesn't seem very valuable; likewise if the pubkey input to `NEW_CHECKSIG` is a hash of the "real" pubkey, it can still be dup'ed and compared as normal.

[quote="ajtowns, post:2, topic:3128"]
* :person_gesturing_no:Opcode blacklisting – defeats the purpose: if we’re trying to have big signature data on the regular stack to be able to manipulate it in interesting ways, then this approach would blacklist some of those interesting ways
[/quote]

If we're trying to keep changes simple so they can be done fast and safely, then giving up on "to be able to manipulate it in interesting ways" is the right choice, in my opinion.

(In the "choose-any-two" model, both "fast and safe, but not very interesting" and "interesting and safe, but not very fast" seem good choices to me. Trying to do "fast and interesting" generally doesn't seem to have been very productive however in both the "this one small opcode enables covenants", "adding CAT is just a couple of lines of code").

-------------------------

instagibbs | 2026-12-07 17:33:51 UTC | #14

1. What's the bull case for supporting SWAP/ROT/ROLL/TOALTSTACK if we're going completely minimalist? They kind of violated my two rules already, but in practice don't end in much damage and can be optimized with a simple implementation detail.
2. Does `OP_DROP` makes sense, even in a minimalist regime?

-------------------------

roasbeef | 2026-12-08 01:34:53 UTC | #15

[quote="instagibbs, post:14, topic:3128"]
1. What’s the bull case for supporting SWAP/ROT/ROLL/TOALTSTACK if we’re going completely minimalist?
[/quote]

LayerTree uses `TOALTSTACK` pretty extensively https://github.com/search?q=repo%3Alightninglabs%2Flayertree+toaltstack&type=code ;) . 

Same w/ `OP_DROP`. We should be careful to not overly nerf Bitcoin Script just to enable larger signatures. 

---

Elsewhere in the p2p network, BIP 431 will need an update as it states:
> 5\. A TRUC transaction that has an unconfirmed TRUC ancestor cannot have a sigop-adjusted virtual size larger than 1000 vB. <sup>\[[13](https://github.com/bitcoin/bips/blob/0eb2775bd8fffe05fabc61a6a263db0f9f503a1a/bip-0431.mediawiki#cite_note-13)\]</sup>

What's our path for such an update? Does this mean we also need to roll out a version 4 transaction? If that's on the table, perhaps it expands our design space here w.r.t larger sigs.

-------------------------

ajtowns | 2026-12-08 11:03:13 UTC | #16

[quote="instagibbs, post:14, topic:3128"]
1. What’s the bull case for supporting SWAP/ROT/ROLL/TOALTSTACK if we’re going completely minimalist? They kind of violated my two rules already, but in practice don’t end in much damage and can be optimized with a simple implementation detail.
[/quote]

"CHECKSIGADD" is equivalent to "ROT SWAP CHECKSIG ADD" which suggests ROT/SWAP are liable to be useful. For example if you have a weighted multisig you could implement:

```
    <P1> CHECKSIG DUP DUP ADD ADD  # x3
    SWAP <P2> CHECKSIG DUP DUP ADD ADD ADD # x3
    SWAP <P3> CHECKSIG DUP ADD  ADD # x2
    SWAP <P4> CHECKSIG DUP ADD ADD # x2
    SWAP <P5> CHECKSIG ADD # x1
    4 GREATERTHANOREQUAL
```

for (P1 and P2), ((P1 or P2) and (P3 or P4 or P5), or (P3 and P4). You could replace "SWAP" with a "TOALT / FROMALT" that don't touch the signature items here though.

In the "only-use-once" world, I guess `OP_DROP` could make sense to provide a way to artificially increase the size of your transaction (and hence its weight for sigop budget purposes) by padding with witness bytes. In that case having non-zero bytes in the large dropped witness value could be perhaps considered a standardness violation. Don't see a point otherwise, in an only-use-once world.

-------------------------

instagibbs | 2026-12-08 13:44:40 UTC | #17

[quote="roasbeef, post:15, topic:3128"]
What’s our path for such an update? Does this mean we also need to roll out a version 4 transaction? If that’s on the table, perhaps it expands our design space here w.r.t larger sigs.

[/quote]

Going to have to rethink how much we care about incremental feerate pinning in this regime of larger signatures... in another thread

-------------------------

moonsettler | 2026-12-11 09:00:36 UTC | #18

Tossing this in, as directionally, I think this is the best possible way. GSR as a base is fine too.
https://jeremyrubin.github.io/regscript/guide/text/scoped-authorization-delegation.html

-------------------------

ismaelsadeeq | 2026-12-11 17:42:18 UTC | #19

[quote="moonsettler, post:18, topic:3128, full:true"]
Tossing this in, as directionally, I think this is the best possible way. GSR as a base is fine too.

https://jeremyrubin.github.io/regscript/guide/text/scoped-authorization-delegation.html
[/quote]

This seems orthogonal to handling large stack elements  on the stack discussion here, even with the delegation idea, the source input still has to verify its own PQ signature leaf, which is what this thread is trying to solve.

-------------------------

ismaelsadeeq | 2026-12-11 17:52:34 UTC | #20



I think between limiting all non relevant opcodes to not operate on > 520 bytes and an isolated sig stack, an isolated sig stack is easier to reason about. instead of deciding which opcodes to block on `> 520 B`, only `CHECKSIG` can access it, then we decide what can access based on use case.

If the goal is strictly the quickest short-term mitigation with no new interpreter DoS surface, chunking avoids changing stack rules. Otherwise, an isolated sig stack looks like the better middle ground if its implementation complexity is reasonable.

-------------------------

moonsettler | 2026-12-11 19:14:54 UTC | #21

[quote="ismaelsadeeq, post:19, topic:3128"]
This seems orthogonal to handling large stack elements on the stack discussion here
[/quote]

I meant reading the witness in the new script as a byte stream and processing it specifically. I kinda ignored the whole delegation part at this point. Sorry for not being more clear! So it's really more about how this script handles the witness and the operation costs.

Maybe should have used this link:
https://jeremyrubin.github.io/regscript/playground.html?example=hybrid-fips

[quote="ismaelsadeeq, post:20, topic:3128"]
If the goal is strictly the quickest short-term mitigation with no new interpreter DoS surface, chunking avoids changing stack rules. Otherwise, an isolated sig stack looks like the better middle ground if its implementation complexity is reasonable.
[/quote]
I really hope some long term, forward looking solution will win out.

-------------------------

