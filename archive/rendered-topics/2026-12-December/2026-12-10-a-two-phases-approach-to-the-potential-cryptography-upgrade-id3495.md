# A two phases approach to the potential cryptography upgrade

pyth | 2026-12-11 06:56:55 UTC | #1

I wrote this post in reaction to the "Design for a cryptography upgrade" by @AntoineP & al. ([Design for a Bitcoin cryptography upgrade](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338)) and the public discussion following it. It's not really another proposal but rather a dump of my high level vision atm, a vision that could/will likely evolve with responses.

# What triggered the proposal

afaict it has been triggered by rumors, vagueposting on X and opaque announcement from NSA and american big tech companies, targeting nothing and everything: ECC in general, maybe specific curves, nothing detailed. There are no public proofs of  anything broken, not even leads, all this based on **rumors & opaques announcements**.

Authors seems not have any privileged informations, there is no way to be sure. The fact that there are absolutely no details out there can also means secp256k1 is just fine.

# The problem to solve

There is no publicly known specified real world problem, only speculation that "something" may be "broken". In order to solve a problem on "something" we first need to know what is affected, and broken can mean very different things:

* ECDLP solvable instantly
* ECDLP solvable at a cost of billions $ and months of compute per keys
* a flaw specific to secp256k1, ECDSA, Schnorr or just to ECC in general
* signatures forgeable w/o recovering the secret key
* etc...

Each of these imply a different response: different urgency, different crypto, and very different economics for an attacker, it's almost impossible to design a good solution to a problem not clearly stated.

# The newly proposed crypto primitives

SHRINCS seems still to be at a very experimental stage, first introduced \~1 year ago, originated at & main security analysis by Blockstream.
The primitives seems well studied but composition and parameters are new.

It also brings big changes for wallets & signing devices ecosystems: stateless vs stateful, no xpub, so wallets not holding the key can't derive addresses on their own compared to how it's the usage now iiuc, all these are **not** small changes for ppl building/maintaining wallets & signing devices.

The proposed ECC curve seems to have no consensus at all, several commenters proposed different alternatives and many ppl pointed out it may not be very good to use a NIST curve, given the track record of  NIST ...

Where there seems to be some consensus is on adding 2 new crypto primitives: one hash based and one ECC on a bigger curve.

# Tripwire

By authors owns words it's not a protection mechanism: realistically an attacker will not trigger it if it prevents it from harvesting, it's more of a "sword of Damocles", a way to force users to always have a SHRINCS path, so that ECC leaves can be disabled without it being called confiscation.

I think this is just not acceptable, or at least having it being opt-in/out: tripping the wire costs **one** DLP while stealing cost **one DLP per UTXO** whatever the value of the utxo is, and moreover having a mechanism for an external actor being able to disable **my** leaves is just nonsensical to me.

# The timeline

Authors initially committed to provide draft proposals by January 2027, then one of them recently mentioned a possible activation in **February**.

Just the idea of deploying a bitcoin softfork on such short timeline is not serious: it's likely under the merge time of a basic PR in core, without even talking about getting the new crypto implemented/tested/finalized/reviewed and integrated into wallets/coordinators and signing devices.

Just as a reminder, this proposal is about a construction very similar to the current taproot taptree, there are still very few projects using it in production, even **5 years after taproot activation**.

# My "proposal"

## Context

I'm really **not** convinced by the urgency of the threat, but given the "we dont know", that some very serious bitcoin ppl have deep concerns, and the impact a "broken" secp256k1 could have, I think it's worth being **ready** to act.

I think it's a very bad idea to commit to a solution until we have any clue about the problem, the "problem" is expected to be on the crypto side, so imho we should commit as little as possible on the crypto part of the solution in a first time, on the other hand we could start to work on **how** we will be able to deploy the new crypto, and let users start moving their coins.

rushing into deploying new crypto primitives is a very high risk, it could potentially cause more harm than the problem it intends to solve. I'm not a cryptographer, but you dont need to be one to understand this, especially in the bitcoin context.

Also, a wave of vagueposting being able to push talented bitcoin contributors into rushing a soft fork deployment in \~2 months
seems deeply concerning to me, imo this kind of social attack could be more dangerous than any problem about "broken" crypto.

So my feeling is, **if we were to need** to deploy something with a short deadline, it should be done in 2 phases: **securing**, then **rescue**.

## Securing phase

Goal: let users move their coins to a new output type that **can** use stronger crypto in the future, while continuing to use current crypto **without any disabling feature** and being protected from long range attacks.

Rough idea: a soft fork introducing a P2MR-style output (no key path, so no key exposed at rest) with a single leaf version where:

* all current tapscript opcodes stay as is
* 2 new pubkeys types are added for the new signatures schemes:
  * 1 hash based signature
  * 1 ECC signature on a "bigger" curve

For the new pubkeys types, it seems the right way is not an OP_SUCCESS (it would make the whole script succeed) but something like the "unknown public key type" of BIP-0342.

In this phase we define the new pubkey types, their key generation, encoding & size, and lift the 520 bytes stack elements limit for these signatures. Only the verification of the new sig types is left for the rescue phase.

This way, one could use any curretn taptree constructions, plus rescue leaves combining secp256k1 sig and one or both "new" crypto, w/o enforcing the verification of the new crypto yet, like for a single sig:

* `schnorr_256k1(A)` as happy path
* `and(schnorr_k1(A'), hash_sig(A''), ecc_sig(A'''))` as rescue leaf, with A/A'/A''/A''' derived (hardened) from the same mnemonic phrase

The main point is that signatures types could be freely mixed in a single leaf rather than being bound to a hardcoded combination per leaf version.

This phase could be deployed as soon as there is consensus and minimal wallet support. rescue leaves are not expected to be used but still protected by 256k1 signatures in the meantime.

One thing to be accounted for: users commit to the new pubkeys **now**, so key generation of the new schemes must be specified in this phase.

This phase alone provide little protection (it only "disable" the internal key) but offer a migration path early.

## Rescue phase

It's a second softfork, deployed **only if there are real threats** and **as soon as the implementation/support/integration is ready**:

* enforece the verification of the new pubkey types
* users with rescue leaves can spend with the "new" crypto **when they judge it necessary**

-------------------------

Sosthene | 2026-12-10 20:37:10 UTC | #2

Agree with the general ideas, I'm just trying to reword it:

* we should aim at minimum disruption of the existing ecosystem, ideally if nothing happens (which is still the most likely) everything should continue as before. 
* we have so little information and things are moving so fast, we should aim at maximum flexibility and hedging our bets ("what if" it's SHRINCS that breaks and the tripwire triggers?). Commiting too hard now we will almost certainly regret later imo.

Honestly SHRINCS would such a huge setback for wallets and self-custody, I see them more as an insurance against the worst case scenario than a long-term solution we want to settle on.

-------------------------

kloaec | 2026-12-11 05:24:26 UTC | #3

ACK, this should be spell checked though.

-------------------------

shinobi | 2026-12-11 05:43:14 UTC | #4

I agree with the general shape this is going for, but I disagree with decoupling the commitment to new signature schemes with actually implementing the verification logic for the new schemes. I can see an argument for delaying the implementing of a larger ECC curve, but I do not agree that argument holds for SHRINCS. The entire purpose of responding to this situation is to have a fully comprehensive solution hedging against a security break.

Lack of secp256k1, tripwire, etc. are all complicating factors to that goal that I think are paternalistic. I think that staging things like this and not fully implementing signature verification for *at least* SHRINCS is paternalistic in the opposite direction that I think removing secp256k1 and having a mandatory tripwire is.

Delaying implementation of a larger curve could be done as a matter of prioritizing development time towards the most conservative signature scheme with maximal protection over what is intended to be a stop-gap, but I think arguing to delay a full implementation of SHRINCS is just frankly kind of ridiculous.

-------------------------

kloaec | 2026-12-11 05:53:39 UTC | #5

I see it more as a way to respond to the URGENCY problem that some hardliners seems to have, of requiring a fork in the next few months. Reducing the scope helps move faster.

But I guess it's easy to argue the opposite, that Shrincs could somewhat be implemented quickly. Testing, integration to signing devices etc may take a lot of time though, and we would have to either rush it or make the fork a slow(er) process.

I personally don't believe in the urgency, but it may be a good way to gather more people for support if they feel offering a safe address type is a priority over being able to spend from it.

-------------------------

pyth | 2026-12-11 06:34:56 UTC | #6

[quote="shinobi, post:4, topic:3495"]
but I think arguing to delay a full implementation of SHRINCS is just frankly kind of ridiculous.

[/quote]

Why ridiculous? do you think SHRINCS is ready to deploy today? is there solid support in wallets? in signing devices? what if during wallet integration we figure out the UX is so terrible that nobody will use it? what if we find another way to have hash based signatures way smaller? what if we discover SHRINCS is more "broken" than secp256k1? 

so my point is **if we have to go fast**, going in 2 phases seems more measured, and let several things happen in parallel:
  - cryptographers/ protocol devs can finalize new crypto implem
  - wallet devs can start integrating
  - users can secure their coins

but in the context where **nothing is broken yet and we have time**, yes we could have maybe some crypto primitives in the first phase, but if the idea is to activate a soft fork under **few months** imo it's not serious to include the crypto primitives

-------------------------

shinobi | 2026-12-11 07:07:51 UTC | #7

No, I don't think SHRINCS is deployable today, obviously not. But I don't think its that far from being in that position if there if a concerted focus/effort to do so. We can't generate addresses including SHRINCS escape hatches without a SHRINCS implementation, so...its just a hashed ECC address. Those already exist. People will still have to move from an instantiated P2MR address that only has ECC spending paths to one with a SHRINCS path. We can do that now by just using any hashed ECC address type. 

It just makes no logical sense from the perspective of providing a short term protective method that already exists now, without doing anything to help get people to a place that is ACTUALLY robustly safe by including a SHRINCS spending path. I see no reason to split things up and do them in stages like that. It adds nothing real of value that I see.

-------------------------

pyth | 2026-12-11 08:10:23 UTC | #8

[quote="shinobi, post:7, topic:3495"]
But I don’t think its that far from being in that position if there if a concerted focus/effort to do so.
[/quote]

Maybe, but I believe that rushing what remains to do could have catastrophic consequences, the only advantage of a 2 phase approach is to go faster with measured risks. If what you say is we put merge in phase 1 and activate it **when it's ready**, without deadline, I'm ok whith that, but I do not believe it can really be ready  under few months.

One thing that is likely not visible to almost, but that we experience all the time at the application layer is  that we have to spend an incredible amount of energy for workaround very small stuffs that could have been catch if the integration have been done in parallel of the specification, and sometimes we have just no way to workaround and it end up the final product have a terrible UX or is less secure, this can be largely avoided if consumers (devs at application level) have time to implem & tests before we freeze the specs, but this takes a lot of time, and you just cannot throw more devs to go faster.

-------------------------

Sosthene | 2026-12-11 09:18:35 UTC | #9

No that's perfect, very obviously not written by Claude which is the real flex nowadays.

-------------------------

