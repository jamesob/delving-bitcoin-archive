# Shorter combined secp256k1+p-521 signatures

adiabat | 2026-12-10 16:52:05 UTC | #1

(Disclaimer: This is not a proposal for a soft fork or anything like that, just an observation / optimization I thought was interesting)

In the last few days people have suggested using P-521 as a replacement for or in addition to secp256k1 for signatures in Bitcoin.  The goal is that if one curve is broken, as long as the other still works the hybridized signature is secure.  I don't think anyone's gotten to the bits & bytes specifics yet, but there are some obvious ways to do this, as well as some more fun ways.

The straightforward way to combine the signatures is just to concatenate them and verify them sequentially.  For Schnorr signatures using the same encoding as taproot, this would be 64B for the secp256k1 signature, and 132B for P-521, thus 186B total.

To write out how this would work:

## Concatenated
$$
P_2 = x_2G_2; R_2 = k_2G_2; P_5 = x_5G_5; R_5 = x_5G_5
\\
s_2 = k_2 + h(P_2, R_2, m)x_2
\\
s_5 = k_5 + h(P_5, R_5, m)x_5
$$

Here $G_2$ is the generator point of secp256k1, $G_5$ is the generator point of P-521, and all the other terms have subscripts 2 and 5 to distinguish which curve they belong to.  Concatenation is written as comma separated lists. 

The combined signature would be $(s_2, R_2, s_5, R_5)$, which can be verified the normal way in 2 separate parts, by reconstructing the signing equation and multiplying both sides by the different Gs:

$$
s_2G_2 \stackrel{?}{=} R_2 + h(P_2, R_2, m)P_2
\\
s_5G_5 \stackrel{?}{=} R_5 + h(P_5, R_5, m)P_5
$$

If we look at these 2 equations, they're mostly separate, with only $m$ shared between them since they're signing the same message.  $h()$ also looks the same, as we can use the same hash function.  I'm actually not sure if you need to use a 521-bit hash output for the P-521 side, but if you do, you can either truncate that for the secp256k1 side, or use the over-sized coefficient on the secp256k1 side at some loss of speed (since you're ~twice as many point additions)

## Send (s, e) instead of (s, R)

The $h(P_5, R_5, m)$ term is sometimes called $e$.  We can save some bytes on the P-521 side by sending $e$ instead of $R$ in the signature.  Verification changes a bit:

Knowing $(P, m)$ and receiving signature $(s, e)$, compute the potential R from e, then check if it fits into e properly.
$$
R_{maybe} =  sG - eP
\\
e\stackrel{?}{=} h(R_{maybe}, P, m)
$$

If it's safe for e to be 32 bytes instead of 66 bytes in the P-521 case, this would cut signature sizes down from 132B to 98B, and a combined signature from 186B to 162B.  This is not a new idea and I think some Schnorr signature implementations do this, but we'd have to check if it works out here.

## Shared e hybrid signatures

I'm pretty sure you can add random stuff into $e$ and it's fine, because it's a hash function.  If you squint, this is already happening in BIP340, which uses a tagged hash function, which turns $e$ from
$$
e = h(R, P, m)
$$
into
$$
e = h(tag, tag, R, P, m)
$$

The tags are fine, because it's a hash function so you could put whatever you want in there.  We don't even think of the tags as "in" the input, we think of it as a different hash function, so we'd usually write it as $h_{tag}(R, P, m)$.

What if we were sending $(s, e)$ signatures, and the signatures from the 2 different curves shared the same $e$?

Define 
$$ 
e_2 = h(R_2, P_2, m)
\\
e_5 = h(R_5, P_5, m)
\\
e_{combo} = h(e_2, e_5)
$$

Now when we sign, written out explicitly it would be:
$$
s_2 = k_2 + h(h(P_2, R_2, m), e_5)x_2
\\
s_5 = k_5 + h(e_2, h(P_5, R_5, m))x_5
$$
those hash output coefficients are the same, so another way to write it is
$$
s_2 = k_2 + e_{combo}x_2
\\
s_5 = k_5 + e_{combo}x_5
$$
The hybrid signature is then $(s_2, s_5, e_{combo})$.
Verification would be:
$$
R_{2maybe} =  s_2G_2 - e_{combo}P_2
\\
R_{5maybe} =  s_5G_5 - e_{combo}P_5
\\
e_{2maybe} = h(R_{2maybe}, P_2, m)
\\
e_{5maybe} = h(R_{5maybe}, P_5, m)
\\
e_{combo} \stackrel{?}{=} h(e_{2maybe}, e_{5maybe})
$$

If 32B hashes are OK, this would take the hybrid signature down to 130B. (32B $e_{combo}$ + 32B $s_2$ +  66B $s_5$)

I don't have a proof that this is safe, but it sure *looks* safe to me, because for the purposes of verifying a single signature, you can just think of that extra hash in $e$ as an opaque tag.  In one case the tag is a postfix instead of a prefix, but it shouldn't matter where you put the tag.

If anyone has one of those newfangled "LLMs" I keep reading about in the newspaper, maybe they can use that to make some kind of "lean" proof that this construction is just as safe.  Or maybe I should get with the times and try to figure out how to set up my own lean machine :) 

## Downsides:

Sending (s, e) instead of (s, R) means some batch verification techniques no longer work.

This is kind of novel so people might want to stay away.  (But then, we're in pretty novel territory anyway, defining BIP340.521 Schnorr signatures.)

The space savings aren't really that impressive, shaving off a few dozen bytes, especially since we're also talking about ~5KB SHRINCS signatures.

Maybe some other things, feel free to add some!

## TLDR: 

You can probably get P-521 & secp256k1 combined signature sizes down to around the same size as 2 secp256k1 signatures.

| Signature type   | Total Size |
|------------------|------------|
| (s2, R2, s5, R5) | 186B       |
| (s2, e2, s5, e5) | 162B       |
| (s2, s5, e)      | 130B       |

Anyway I thought this was interesting!  I doubt this will be part of a future signature scheme in Bitcoin, but who knows, it's good to get ideas out there.  Also if you see any problems with it please post them here.

Oh, also -- to the extent that this is a novel technique (maybe someone else already thought of this?  I didn't look too hard), I renounce any claims to patent it - have fun & use it for whatever.  This is just something I thought up and decided to write down.

-------------------------

adiabat | 2026-12-10 18:40:23 UTC | #2

# Optimizing the wrong thing
## Shorter combined Schnorr & SHRINCS signatures

## EDIT: This doesn't work, detailed at the end

Let's say we have a stateful SHRINCS signature combined with a P-521 signature.  Say SHRINCS is 324B, and P-521 is 132B.  (I think stateful SHRINCS is more than 324B now, but that's the headline [here](https://delvingbitcoin.org/t/shrincs-324-byte-stateful-post-quantum-signatures-with-static-backups/2158), and it makes these numbers look better, so I'll go with it.

The obvious target for optimization is the 324B, not the 132B.  But that's already very optimized, while the 132B part just came up in the last few days, so nobody's tried yet!

I think you can get the incremental cost of the P-521 signature down to a single scalar, or 66B, using a similar technique as above.


For a P-521 variant of BIP340 style signatures, we have: 
$$
s = k + h(R, P, m)x
$$
Where $x$ is the private key, $k$ is the private nonce, $R=kG$, $P=xG$, $m$ is the message being signed, and $h()$ is a hash function.

Then after receiving signature $(s, R)$, verify by checking:
$$
sG \stackrel{?}{=} R + h(R, P, m)P
$$
as described in the above post,  there's another way where you instead receive $(s, e)$, and check:
$$
R_{maybe} =  sG - eP
\\
e\stackrel{?}{=} h(R_{maybe}, P, m)
$$

SHRINCS is complex, but we can think of it as 
$$
sig_{SHRINCS} = LotsOfHashes(m)
$$
Which should at the very least have the same properties as 
$$
sig_{SHRINCS} = h(m)
$$

Obviously much more complex, but it should at least have the hashyness we've all come to know and love: You can't find 2 colliding SHRINCS signatures $sig1 =sig2$ for different messages $m1 \neq m2$.  And you can't preimage a SHRINCS signature, so computing $sig$ given only $m$ is infeasible.

If we treat the SHRINCS signing function as a hash function, we can replace the $e$ in the P-521 schnorr equation with the SHRINCS signature.  In order to do so, we first sign with SHRINCS

$$
sig_{SHRINCS} = LotsOfHashes(R, P, m)
$$
by appending the EC points $R$ and $P$ to the end of the sighash that SHRINCS would normally sign.

We then modify the P-521 equation to be

$$
s = k + h(sig_{SHRINCS})x
$$
and verification, given $(s, m, P, sig_{SHRINCS})$ to be

$$
R_{maybe} =  sG - h(sig_{SHRINCS})P
\\
h(sig_{SHRINCS}) \stackrel{?}{=} h(R_{maybe}, P, m)
$$

This lets the SHRINCS signature take the place of the $e$ term in the P-521 Schnorr signature, reducing the incremental cost of the P-521 signature to 66 bytes.

This seems weirder than sharing the $e$ between two different elliptic curve signatures!  I don't know if SHRINCS signatures satisfy the pre-image & collision resistance properties needed here.  But if they do, this could be a fun way to cut down the size of the combined signatures.

Minimum sizes could look like this:

| Signature type   | Total Size |
|------------------|------------|
| SHRINCS | 324B       |
| P-521 (s, R) | 132B       |
| SHRINCS, P-521      | 456B       |
| SHRINCS/P-521 combo      | 390B       |

If any SHRINCS folks want to chime in & say if this would or wouldn't work, please do! Thanks

## EDIT:
I realized that this doesn't work, because the whole idea is to have either signature work if the other is completely broken.  If SHRINCS were broken, we would need to assume that it's pre-image-able, which would break the security of the P-521 signature.

-------------------------

sipa | 2026-12-10 18:39:54 UTC | #3

On your first idea, I am relatively sure that is fine, including the fact that a 256-bit $e$ hash suffices. We're considering it for a proposed P-521 based signature scheme, but it has the downside of having an even higher per-byte signature validation cost, and removing the option for batch-validatability that could reduce it.

The second scheme is, I believe, a reinvention of [Birds-of-Prey 2](https://delvingbitcoin.org/t/bird-of-prey-2-non-malleable-schnorr-pq-signatures/2514), which also notes the signature size gain.

-------------------------

adiabat | 2026-12-10 18:46:54 UTC | #4

Yup, thanks I see that it's pretty much the same as Birds-of-Prey 2.  It also seems like the assumption ("this also relies on $𝜎_{pqc}$ being an informational-theoretical commitment to 𝑒") is really strong, and makes it not as attractive as a hybrid scheme.

-------------------------

AdamISZ | 2026-12-11 11:56:59 UTC | #5

[quote="adiabat, post:1, topic:3493"]
If anyone has one of those newfangled “LLMs” I keep reading about in the newspaper, maybe they can use that to make some kind of “lean” proof that this construction is just as safe. Or maybe I should get with the times and try to figure out how to set up my own lean machine :slight_smile:
[/quote]

Isn't this just bog-standard AND of sigma protocols? We can surely handle-turn for the soundness and ZK-ness in the ROM for this as a ZkPoK of both private keys.

I think the standard rewinding argument for soundness will give you both private keys, i.e. that part will work as intended.

I'm not sure why you proposed 

\[
e_2 = h(R_2, P_2, m)
\\
e_5 = h(R_5, P_5, m)
\\
e_{combo} = h(e_2, e_5)
\]

rather than just $e = h(R_2, R_5, P_2, P_5, m)$ but I don't think it affects the arguments in the ROM. Maybe for some practical reason?

(There's maybe a question about whether this modelling should assume existence of a weak quantum computer that breaks the smaller curve but not the larger, in which case you have to throw quantum stuff in the proof, but, not sure if that is in scope, or matters).)

Aside for anyone who never thought about it: The nice thing about doing ANDs and ORs (for ring signatures, say) of sigma-protocols is that they don't have to care about the individual statements' groups size (or even type) being different. This could (in theory, don't know about practice!) really matter in the old chestnut case of "leaking the government secret" per the original ring-sig idea; all the government officials could be using completely different types of public keys and it could still work.

-------------------------

adiabat | 2026-12-11 21:59:11 UTC | #6

[quote="AdamISZ, post:5, topic:3493"]
Maybe for some practical reason?
[/quote]

No, no real reason.  I think it just looks cleaner / nicer.  It seems completely equivalent to put all the R points in directly, but maybe the code would be easier to reason with as two separate hashes, as there would then be a nice line between "stuff I care about" and "one other random thing that doesn't matter" for each of the different signature algorithms.

-------------------------

dghelm | 2026-12-12 01:10:53 UTC | #7

Taking up the invitation at the end of the post: I had some LLM agents build a Lean 4 model of this, and the results might be useful to anyone looking further: https://github.com/dghelm/dual-curve-schnorr

Its summary, with the idealizations suggested by the agent, which it calls "usual" (hashes as random oracles, abstract groups rather than the real curve arithmetic, classical attackers only):

* **It holds up.** Forging a combined signature means solving discrete log on whichever curve still stands. That holds whether the other curve's key is leaked, chosen by the attacker, or the other curve is fully broken. The fully broken case needs one extra assumption: logs on one curve don't help with the other. That seems natural, but it's an assumption.
* **The 32-byte `e` is fine**, including on the P-521 side.
* **Nested vs. flat hash (re AdamISZ):** they aren't quite equivalent. The nested `h(e_2, e_5)` lets an attacker who knows the secp256k1 key grind for a collision on its 256-bit inner hash and reuse the P-521 half of an existing signature in a new one. That costs \~2^256 / (number of signatures seen), so it's nowhere near practical. The flat hash avoids it, is a bit cheaper to compute, and with the flat hash the P-521 side is as strong as plain P-521 Schnorr.
* **Caveat:** agents wrote it and I'm just steering blind w.r.t. the actual math & cryptography. The proofs are machine-checked, but the definitions are where mistakes would hide, but it may be a reasonable base for trying other encodings or questions.

-------------------------

gmaxwell | 2026-12-12 04:56:13 UTC | #8

I think you should at least consider truncated e even if you SEND r,s for batchability -- truncated e could be used as a storage optimization.. but only helps if it's actually truncated. Though depending on the hash choice it's naturally truncated (e.g. if sha256 is your hash).  If that was too cryptic: consensus only knows about r,s, but if e is 256 bits you can store e,s instead and decompress it to r,s later.

re: the scheme in this proposal, it's just the same as the MULTIPLE joined ring signatures in CT https://nt4tn.net/papers/borromean_draft_0.01_34241bb.pdf  but happens to use different curves for the linked rings, which I think had been observed as a possiblity before in some of the joinmarket work (in that case about different generators).

Might have come up before in CISA discussions too?

In terms of combining with k1 though: preserving k1 use is a paranoid just in case, maybe best if its unmodified in terms of making people feel safe.  Also it's just a minor efficiency gain, if the disclosed results show k1 has meaningful security remaining it might be more interesting in a follow on optimization. If disclosed results show it to be pretty busted, .. this engineering will be a waste of time.

On the other hand if disclosed results happen to give increased relative confidence in 521r it might be good to invest in cross input aggregation --- 521r with efficient CISA is asymptotically smaller than k1 without it-- CISA was attractive with k1 but it's 2x attractive with 521r.  And the kind of hot wallets that would benefit from the size reduction are exactly the users that could migrate to a follow on spec. I think it's just hard to reason about the engineering/political investment without knowing what the new attacks look like when fully developed.

**IMPORTANT NOTICE**: By responding to my message you hereby grant a nonexclusive, irrevocable (except as below), royalty-free, fully paid-up, worldwide patent license to make, have made, use, sell, offer for sale, and import implementations of Bitcoin (defined as any open and public system stemming from the Bitcoin genesis block) under any patent claims that you or your employer(s) have the authority to license and that are necessarily infringed by implementing any technique you have proposed on this forum, the Bitcoin development list, or in the Bitcoin Core repository. You may, at your option, terminate this license for any party that brings or threatens claims over any implementation of Bitcoin. You further certify that if you have actual knowledge of any patent encumbrance relevant to your proposals, you will disclose it, and agree that concealment of such an encumbrance as part of these standard-setting discussions constitutes serious misconduct.  If you do not wish to accept these terms you do not need to respond to this post.

-------------------------

AdamISZ | 2026-12-12 10:58:39 UTC | #9

I don't understand why Lean is helpful here?

Doing a special-soundness and zero-knowledgeness proof of an AND of 2 sigma protocols is something you can find in textbooks. For example 'the crypto book' by Boneh and Shoup ([here](https://crypto.stanford.edu/~dabo/cryptobook/BonehShoup_0_6.pdf)). I just looked it up, it's section 19.7.

Lean (I've never used it so I anticipate being wrong!) is more for helping with long-chain mathematical reasoning, right?

(Btw, I am not, of course, saying that LLMs can't do an excellent job and indeed much better than human job of constructing a cryptographic security reduction, in the general case (was definitely false 12 months ago; is almost surely true, now); I was just a bit bewildered that we are talking about Lean, specifically, for such a simple construction?)

-------------------------

maaku | 2026-12-12 14:51:06 UTC | #10

Lean makes proof review simple. Yes this is a rather simple proof, but formalizing it in Lean means you just have to review the statement itself, make sure that it says what you're trying to say, and trust the proof checker to do its job.

To OP, yup it works, and it formalizes in Lean. I did this back on Dec 6th and got Mythos to prove it in Lean 4, along with some further improvements. s is 521 bits, which annoyingly wastes a byte for that extra bit, and is an opportunity for signature malleability if you're not careful. To avoid foot-guns, take a bit from the hash, for a slight reduction to 2^127.5 work for a collision. I have both Rust and C implementations proven correct, proven identical to each other, faster than public implementations by 15%. Note: you can also save a byte on the pub keys by forcing y to be positive and dropping a bit off x. Also with proofs in Lean. On the 7th I extended it to MuSig2 and FROST under algebraic and one-more-DL assumptions. I'm working on cleaning up this repo and will get it to GitHub soon.

-------------------------

