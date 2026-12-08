# Post-quantum succession for outputs that cannot migrate: heirs, delegates and the BIP-361 cutoff

hellostranger | 2026-12-08 13:24:28 UTC | #1

First post here. I'm an independent researcher working on post-quantum key custody, and this is a gap I hit while reading BIP-361. Feedback on the mechanism, and especially on the open questions, is very welcome

```
BIP: ?
Layer: Consensus (soft fork)
Title: Post-quantum succession for enrolled outputs
Authors: Louise Bishop (Stranger)
Status: Draft
Type: Specification
Assigned: ?
License: BSD-3-Clause
```

## Abstract

BIP-361 proposes to stop ECDSA and Schnorr spends after a fixed height and says a rescue path may follow. It does not specify one. This draft specifies one narrow rescue path. Before the cutoff, an owner enrols an output with a record of post-quantum keys by role (owner, heir, delegate), a delay per role, one destination and a fee ceiling. After the cutoff, the output can still be spent, but only by a transaction the owner signed in advance, only to the enrolled destination, and only after a role has announced it on chain under its post-quantum keys and the delay has passed without the owner cancelling.

The legacy key alone moves nothing after the cutoff.

This draft does not depend on a freeze happening. If BIP-361 or another cutoff activates, enrolled outputs keep a path for heirs and delegates after it, and the legacy key alone moves nothing. If no freeze activates, legacy keys and BIP-128 plans keep working as they do today, and this draft is simply not needed for those outputs. Either way, the right move for a holder who can still act is to migrate to a post-quantum output once one exists.

## Motivation

A holder who can sign today already has options that need no fork. StarkWare's QSB (April 2026), Fireblocks' PQB (1 December 2026) and Espresso's PQSB (4 December 2026) each lock coins behind hash-based checks in today's Script, and each has spent on mainnet. BIP-360 adds an output type with no exposed key. A holder who can move should move.

This draft is for the cases those tools do not reach:

1. **Heirs.** The owner dies or loses capacity before migrating. The heir holds no legacy key, or holds a pre-signed recovery plan (BIP-128) whose ECDSA signatures stop being valid at the BIP-361 cutoff.
2. **Delegates and custodians.** Someone other than the owner is meant to complete a move under limits the owner set. BIP-361 has no rule for this.
3. **Coins that do not move in time.** Cold storage, timelocked outputs, and holders who learn late. After the cutoff these are frozen with no way back unless a rescue rule exists.

For exposed keys, a rescue rule that accepts a legacy signature after a break pays the thief. A rule that accepts a commitment made before the break does not. That idea is not new (see Prior work). What this draft adds is roles, delay and owner cancellation as consensus rules, so that authority to recover survives the owner.

## Specification

A soft fork can only add conditions. Every spend below still satisfies the output's original script as old nodes see it.

### Authority record

One record per outpoint, with one canonical hash. It contains: the outpoint and its original spending condition; post-quantum public keys grouped by role, with a signing threshold per role; a delay in blocks per role; one destination script of a post-quantum output type; a fee ceiling.

A role label proves possession of that role's keys and nothing else. There is no on-chain test of death or incapacity.

### Enrolment

A transaction commits the record hash for an outpoint and proves control of that outpoint under its original condition. It must confirm at least D blocks before the cutoff height C. The first valid enrolment in chain order wins and is final. For outputs whose public key has never been revealed, the enrolment can use the key-hidden commitment of Ilie, Knottenbelt and Stewart (2020) so that enrolling does not expose the key.

### Pre-signed spend

The owner signs, with the legacy key, a transaction with exactly one input (the enrolled outpoint) and exactly one output (the enrolled destination), with a fee at or under the ceiling. The owner gives it to the heir or delegate. It is not broadcast.

### Announcement

To start a recovery, a role publishes an announcement transaction. It carries the opened record, post-quantum signatures meeting that role's threshold, and the txid and wtxid of the pre-signed spend. It does not spend the enrolled output. The role's delay starts at the block in which the announcement confirms.

### Cancellation

At any block before the spend becomes valid, the owner role's post-quantum threshold may cancel a named announcement. Cancellation is final for that announcement. The role may announce again under a new identifier, and the delay starts again.

### Finalisation

After height C, a spend of an enrolled outpoint is valid only if all of these hold:

* it satisfies the original script;
* an announcement naming its txid and wtxid is in the active chain, is not cancelled, and its role delay has elapsed;
* it has one input and one output, the output pays the enrolled destination, and the fee is at or under the ceiling.

The pre-signed bytes are never changed, so the legacy signature stays valid for old nodes. Upgraded nodes add the lookup.

### State and reorganisations

Enrolments, announcements and cancellations are derived from the active chain only. A reorganisation rolls them back with the blocks that held them.

## Rationale

* **Why a separate announcement.** A post-quantum proof cannot be attached to a transaction the owner has already signed. A P2WPKH witness has exactly two items, a Taproot annex is covered by the signature, and a scriptSig push changes the txid. Putting the proof in its own transaction leaves the signed spend untouched.
* **Why a delay and a cancel.** An heir's key can be stolen or used early. The delay gives a living owner time to see the announcement and cancel it.
* **Why one destination and a fee ceiling.** A pre-signed transaction that can pay anywhere, or burn the value in fees, is a liability if it leaks.
* **Why enrolment is final.** If a legacy key could replace a record, a quantum attacker could too.

## Limits

* An exposed-key output is protected only if it was enrolled honestly before any break. An enrolment made by an attacker after a secret break looks the same on chain. Block order cannot show who signed.
* Without a pre-signed spend, an heir or delegate cannot finalise. The owner must sign it while able.
* P2PK and other long-exposed outputs whose owners are gone cannot enrol. This draft does nothing for them.
* The post-quantum keys in the record, including the owner's cancel key, use whatever signature scheme Bitcoin adopts. A hash-based scheme looks most likely. Nothing here depends on lattice assumptions or on ML-DSA in particular.

## Open questions

1. **BIP-361 and ECDSA inside Script.** QSB, PQB and PQSB outputs still execute ECDSA signature checks inside their scripts, with the security coming from hash puzzles. If BIP-361 Phase B invalidates every ECDSA check, these outputs may freeze along with ordinary ones. I have not found this addressed in BIP-361 or in the three papers. The same question applies here, since finalisation needs a legacy signature to remain valid for enrolled outputs after C.
2. **Txid stability** for non-SegWit inputs, where signature malleability can change the txid named in the announcement.
3. **Who pays** for the announcement when the heir holds no other coins. A sponsor output is the obvious route.
4. **Validation cost** of enrolment spam, and the size of the state nodes must keep.
5. **Values for C and D**, and whether C should simply be BIP-361's Phase B height.
6. **Multisig outputs**: enrolment under the output's own signing threshold seems right, but needs review.

## Prior work

* Stewart, Ilie, Zamyatin, Werner, Torshizi, Knottenbelt, *Committing to quantum resistance* (2018), and Ilie, Knottenbelt, Stewart, *Committing to quantum resistance, better* (2020): commit-delay-reveal migration, and the key-hidden commitment used above.
* Tim Ruffing's 2018 commit-and-reveal proposal on bitcoin-dev.
* Tadge Dryja, *Lifeboat*: pre-break commitments as a rescue route.
* Conduition, *DropKick* (August 2026): certification for multi-key and arbitrary-script outputs. The closest published design.
* Oren Z., BIP-128, *Timelock-Recovery Storage Format*: pre-signed alert and recovery transactions, heirs, delay, owner cancel, fixed destinations. This draft carries that plan across the BIP-361 cutoff.
* BIP-360 (Beast, Heilman, Foxen Duke) and BIP-361 (Lopp et al.).
* The no-fork line: Avihu Levy, *Quantum Safe Bitcoin (QSB)*, StarkWare; Oren Yomtov, *Post-Quantum Bitcoin (PQB)*, Fireblocks; Fisch, Bünz and gets, *Practical Quantum Safe Bitcoin: Hash-Based One-Time Signatures for Bitcoin Scripts*, Espresso.
* The joint statement on post-quantum signature prioritisation from Bitcoin Core contributors (bitcoindev, December 2026) puts hash-based signatures first and takes no position on freezing. This draft is compatible with that direction: its keys can be hash-based, and it works whether or not a freeze follows.

## Related discussion on Delving

* jsalser, "Post-quantum migrations via commit-then-reveal" (topic 2467): a soft fork where the owner anchors a hash of an unbroadcast migration transaction from a quantum-resistant address, waits about 100 blocks, then reveals. It is an alternative to sunsetting. This draft covers what comes after a sunset, if one happens: a party other than the owner completing a spend the owner signed in advance, with a delay per role and an owner cancel.
* Teneti, "Ownership-continuity attestations for post-quantum migration" (topic 3173): off-chain attestations binding a legacy script to a hash-based key, anchored by hash, with no consensus change. The succession there is the owner's own next key. Here it is heirs and delegates, enforced by consensus.
* laudzakusuma, "676-Byte Knowledge-Asymmetry UTXO Rescue" (topic 3116): a compact rescue witness for frozen outputs, proving knowledge of BIP-32 derivation data. It answers who can prove ownership after a freeze. This draft answers who else may act for the owner, and under what delay.
* duncan0k, BIP-362 draft, "Output Public Key Exposure Classification" (topic 2866): the exposure levels this draft means when it says exposed.
* ahmet-kurt, "PQLN" (topic 2893): post-quantum security for Lightning's off-chain surfaces. Different layer; this draft covers on-chain outputs only.
* "Post Quantum Recovery Framework" (topic 3099, 20 November 2026): recovery for outputs with nothing arranged in advance, which this draft does not cover.

## Patent disclosure

The author has filed UK patent application GB2629080.9 (5 December 2026) covering the announcement, delay and cancellation steps described here. *The author grants a free, irrevocable licence under that application, and any patent that issues from it, to implement this proposal in Bitcoin consensus and wallet software.*

Readers should also be aware of a third-party published application, US20260330454A1 (Tagg, priority 5 June 2025), which concerns pre-compromise commitments of post-quantum keys checked by nodes. I make no statement on its scope or validity.

## Copyright

This document is licensed under the 3-clause BSD license.

-------------------------

hellostranger | 2026-12-08 13:30:02 UTC | #2

Updated the draft: a freeze is now optional rather than assumed, and the post-quantum keys (including the owner's cancel key) are left to whatever scheme Bitcoin adopts, most likely hash-based, in line with the Core contributors' joint statement. No change to the mechanism.

-------------------------

