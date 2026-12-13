# Hybrid Post Quantum Lightning Channels

roasbeef | 2026-12-12 04:25:07 UTC | #1

Hi y'all,

<div data-theme-toc="true"> </div>

This is another follow up to my earlier high level post on [what Post Quantum
Lightning would look
like](https://delvingbitcoin.org/t/post-quantum-lightning-layer-by-layer/2479). 

In this post, we'll zoom in a bit on the design space we may inherit when it
comes to the channel construction itself.

As a starting point, I've based these designs on
[t-bast's](https://github.com/lightning/bolts/pull/1330) draft design for zero
fee v3 taproot channels, and Rusty's design for a [simplified commitment update
protocol](https://github.com/lightning/bolts/pull/867).

Other developers have started to prototype designs this area:
  * [George has a
    prototype](https://github.com/lightningnetwork/lnd/pull/11742) (unrelated
    to this proposal) implemented in lnd, that uses SHRINCS only for the
    funding+self outputs, and leaves the HTLCs untouched.

  * [Evan opened+closed a SHRINCS based channel on SHRINCSnet](https://github.com/ZeusLN/py-pqln). Has some
    limitations re fixed fees, doesn't use musig2 amongst other diffs.

Generally the designs here assume:
  * Some form of P2MR Output.
  * A SHRINCS future op code available within P2MR.
  * That a stand alone EC signature op code remains available in P2MR
    (secp256k1/P-521).
  * Possibility of a opt-in (or mandatory) Tripwire-like construct (key
    assumption to allow us to keep costs low while we enjoy ECC for a bit
    longer).


In this post, I'll keep it high-ish level so we can focus on discussion of the
some of the design space tradeoffs therein. Those curious re the concrete
details can check out my [`pq-lightning-channels`
repo](https://github.com/Roasbeef/pq-lightning-channels/tree/main). The repo
includes:

  * [A sample spec for the simplified commitment turn based protocol complete
    with a TLA+
    model](https://github.com/Roasbeef/pq-lightning-channels/blob/d9718170c5c7455b31378908f848cf3a47b1a56d/docs/spec/turn-protocol.md).

  * [A spec of the concrete channel design, including all scripts and
    weight/vSize costs](https://github.com/Roasbeef/pq-lightning-channels/blob/d9718170c5c7455b31378908f848cf3a47b1a56d/docs/spec/channel.md).

  * [Machine checked Lean specifications of some of the key security properties
    of the channel design](https://github.com/Roasbeef/pq-lightning-channels/blob/d9718170c5c7455b31378908f848cf3a47b1a56d/docs/formal/lean/README.md).

  * [A Go implementation of the new modified channel state machine](https://github.com/Roasbeef/pq-lightning-channels/tree/main/chanfsm).

  * [A series of open design
    questions](https://github.com/Roasbeef/pq-lightning-channels/blob/d9718170c5c7455b31378908f848cf3a47b1a56d/docs/wiki/open-questions.md).

  * [Design notes organized into a wiki format for easy
    navigation](https://github.com/Roasbeef/pq-lightning-channels/blob/d9718170c5c7455b31378908f848cf3a47b1a56d/docs/wiki/overview.md).


# Hybrid All The Way

To hybrid, or not to hybrid? In this design, we hybrid all the time, at every
possible phase. In fact, in most contexts, we're actually ready to publish up
to _two_ different spends for a given output.

Those two spends (from the PoV of the funding transaction for simplicity)
are:

  1. A musig2 P-521/secp256k1 signature, just like Taproot channels today.

     * This is the happy path! In a world where the system isn't _forced_ to
      consider ECC signatures secure, we can still enjoy compact sigs for a bit
      longer. In this case a P-521 schnorr signature would be ~132 bytes.
      Factoring a 66-byte x-only key for each party, that's 198 bytes total.

  1. A 2-of-2 hybrid P-521/secp256k1 musig2 + SHRINCS signature.


     * The "double bag" hybrid signature. For routine commitment updates, and
      cooperative close, this would use the stateful option. SHRINCS as
      specified gives key generators some freedom w.r.t how the fXMSS part of
      the tree is generated, which lets us tune the cost a bit for our upper
      bound in the number of state updates.

     * As we'll see below, in cases where data loss may have occurred, we'll
      fall back to the stateless variant.


The current draft of the design leaves out a _pure_ SHRINCS path. Earlier
versions had them in but, I couldn't really convince myself that they were more
worth while than the hybrid path.  Does anyone have a strong argument to leave
them in (resulting in 3 spend paths)?

One tradeoff of having musig2 in both classes of spending leaves is that this
means you actually need to run _two_ parallel musig2 sessions, as assuming the
final P2MR BIP copies BIP 342, the tapscript leaf hash is a part of the
sighash. As a result, you need fresh nonces for both spending paths.

If we target ~4 million total signatures for the stateful part of the tree,
then stateful signatures end up being around 800 bytes w/o any special tree
structure. This might not be enough for very heavily utilized channels in the
backbone of the network. I can think of a few ways to offset that:

 * Splice at this interval, can he held off chain.

 * Generate N SHRINCS pubkeys, putting each of them in a new hybrid leaf. Once
   you run out of stateful sigs on one, you can rotate to the other.


Re the second option, it may end up being cheaper to just increase the size of
the fXMSS tree, as each level adds only 16 bytes.

With this assumption in place, it's easy to estimate the total on-chain cost at
the transaction level for various sweeps/spends:

| Transaction | Inputs, outputs | ECC leaves | Hybrid leaves, stateful | Hybrid leaves, stateless |
|---|---|---:|---:|---:|
| Funding | 2 wallet inputs, funding output and change | 297 | 598 | 3,212 |
| Cooperative close | funding input, 2 outputs | 197 | 650 | 3,112 |
| Commitment (no HTLCs) | funding input, `to_local`, `to_remote`, anchor | 210 | 663 | 3,125 |
| Fee-paying child | anchor and 1 wallet input, 1 output | 195 | 346 | 1,653 |
| `to_local` sweep after the delay | 1 input, 1 output | 163 | 313 | 1,621 |
| `to_remote` sweep | 1 input, 1 output | 154 | 304 | 1,612 |

We can also estimate the total cost in vBytes over the lifetime for a channel:

| Path | ECC leaves | Hybrid leaves, stateful | Hybrid leaves, stateless |
|---|---:|---:|---:|
| Open, then cooperative close | 494 | 1,248 | 6,324 |
| Open, then force close | 1,019 | 2,224 | 11,223 |
| Force close alone (commitment, child, both sweeps) | 722 | 1,626 | 8,011 |


# Funding Output Scripts

The funding output script would have the following structure:

```mermaid
flowchart TD
    R["Funding output<br/>Merkle root"]
    E["ECC leaf<br/>P_agg CHECKSIG"]
    H["Hybrid leaf<br/>P_agg CHECKSIGVERIFY<br/>pq_funding_1 CHECKSIGVERIFY<br/>pq_funding_2 CHECKSIG"]
    R --> E
    R --> H
    E -.- EW(["witness: one MuSig2 signature"])
    H -.- HW(["witness: one MuSig2 signature<br/>and two SHRINCS signatures"])
```

Although we have two distinct leaves, _three_ spend paths are possible (hybrid
stateful, hybrid stateless, and pure ECC):

 Spend | Signatures | Script | Proof | Witness total | vB |
|---|---:|---:|---:|---:|---:|
| ECC leaf (MuSig2) | 132 | 68 | 33 | 237 | 60 |
| Hybrid leaf, stateful | 1,838 | 168 | 33 | 2,049 | 513 |
| Hybrid leaf, stateless | 11,686 | 168 | 33 | 11,897 | 2,975 |

This is a simplified version that assumes we won't end up needing N SHRINCS
keys to rotate into once the counter gets close to expiring. At funding time,
you'd sign and exchange signatures for both versions. Optimistically you only
ever need to publish the musig2 signatures, just like Taproot channels today.

# Commitment Transaction & Format

The commitment output looks pretty similar to how it is today with Taproot
channels. We can simplify the script too a bit, as IMO we don't really need to
bother with Script code golf given everything may end up being so large anyway.

The `to_local`+`to_remote` outputs both have an ECC and a hybrid half, just
like the funding output.

## `to_local`

For each spending type for the to local output, we have the normal CSV to-self
delay, and then also a revocation path.

```mermaid
flowchart TD
    R["to_local<br/>Merkle root"]
    EH["ECC half"]
    HH["Hybrid half"]
    R --> EH
    R --> HH
    EH --> ED["Delay, ECC<br/>local_delayedpubkey CHECKSIGVERIFY<br/>to_self_delay CSV"]
    EH --> ER["Revocation, ECC<br/>revocation_pubkey CHECKSIG"]
    HH --> HD["Delay, hybrid<br/>local_delayedpubkey CHECKSIGVERIFY<br/>pq_delayed_key CHECKSIGVERIFY<br/>to_self_delay CSV"]
    HH --> HR["Revocation, hybrid<br/>revocation_pubkey CHECKSIGVERIFY<br/>SHA256 secret_hash EQUALVERIFY<br/>remote pq_revocation_key CHECKSIG"]
    classDef rev fill:#fde2e2,stroke:#b42318,color:#111
    class ER,HR rev
```

For the ECC side, we can continue to use the various tweak tricks as we use
today. 

However, for the Hybrid side, we can't rely on additive structures any longer,
so instead we'd likely go back to using a SHA-2 pre-image like earlier designs
did. We can still re-use shachain here however, just without the fancy key
derivation at the very end.

## `to_remote`

To remote is simple as there's no CSV delay (unless we want to introduce it on
this layer as proposed the past).

```mermaid
flowchart TD
    R["to_remote<br/>Merkle root"]
    E["Payment, ECC<br/>remotepubkey CHECKSIG"]
    H["Payment, hybrid<br/>remotepubkey CHECKSIGVERIFY<br/>pq_payment_key CHECKSIG"]
    R --> E
    R --> H
```

## Spending Costs

Here's a table of the various spending costs assuming stateful SHRINCS
signatures:
| Spend | Signatures | Script | Proof | Witness total | vB |
|---|---:|---:|---:|---:|---:|
| `to_local`, after the delay (ECC) | 132 | 72 | 65 | 273 | 69 |
| `to_local`, after the delay (hybrid) | 680 | 122 | 65 | 874 | 219 |
| `to_local`, revocation by the remote (ECC) | 132 | 68 | 65 | 269 | 68 |
| `to_local`, revocation by the remote (hybrid) | 680 | 153 | 65 | 938 | 235 |
| `to_remote` (ECC) | 132 | 68 | 33 | 237 | 60 |
| `to_remote` (hybrid) | 680 | 118 | 33 | 838 | 210 |

In the off chance that either party is _forced_ to use the stateless portion
instead, then costs are materially increased:
| Spend | Signatures | Script | Proof | Witness total | vB |
|---|---:|---:|---:|---:|---:|
| `to_local`, after the delay (hybrid, stateless) | 5,909 | 122 | 65 | 6,103 | 1,526 |
| `to_local`, revocation by the remote (hybrid, stateless) | 5,909 | 153 | 65 | 6,167 | 1,542 |
| `to_remote` (hybrid, stateless) | 5,909 | 118 | 33 | 6,067 | 1,517 |

## Anchor Outputs & TRUC

We also assuming that zero fee TRUC transactions will still be a thing. As a
result, all commitment transactions and second level HTLC transactions are zero
fee. Commitment transactions would rely on the existing P2A anchor, and HTLC
transactions rely on an additional input and/or CPFP to get confirmed in the
chain.

BIP 431 will likely need to be updated as it currently limits the size of
unconfirmed TRUC ancestors:

> 5. A TRUC transaction that has an unconfirmed TRUC ancestor cannot have a
>    sigop-adjusted virtual size larger than 1000 vB. [13]

Given that most transactions will be much larger, this likely changes the
economic feasibility and incentives related to pinning, so maybe we just worry
about that class of attack a bit less?

FWIW, as written, only the stateless spend would rise above the 1000 vB limit
AFAICT.

# Closing Channels

For closing channels, we can re-use simplified close (RBF based close) in its
current form the most part. The happy case is that we just use the ECC musig2
leaf of the funding output. However, we'd still exchange SHRINCS sigs and keep
them off chain as a hedge.

For the stateful signatures, if a key can support `N` signatures, then we could
reserve up to `R` leaves at the very end to allow RBF negotiation. In practice
maybe this only needs a few hundred/thousand leaves at the end, out of the
millions of possibe leaves.

# HTLC Transactions + Scripts

All the HTLC scripts again inherit the dual leaf structure. One notable change
is that we no longer use a layer of RIPEMD-160 on chain for the HTLCs. Instead
we just use plain SHA-256 to retain SHA-256 as the root assumption in protocols
built on top of Bitcoin. 

## Offered HTLC Outputs


```mermaid
flowchart TD
    R["Offered HTLC output<br/>Merkle root"]
    EH["ECC half"]
    HH["Hybrid half"]
    R --> EH
    R --> HH
    EH --> EB["branch"]
    EH --> ER["Revocation, ECC<br/>revocation_pubkey CHECKSIG"]
    EB --> ET["Timeout, ECC<br/>local_htlcpubkey CHECKSIGVERIFY<br/>remote_htlcpubkey CHECKSIG<br/>spent by the HTLC-timeout tx"]
    EB --> ES["Success, ECC<br/>remote_htlcpubkey CHECKSIGVERIFY<br/>SIZE 32 EQUALVERIFY<br/>SHA256 payment_hash EQUAL<br/>spent by the remote directly"]
    HH --> HB["branch"]
    HH --> HR["Revocation, hybrid<br/>revocation_pubkey CHECKSIGVERIFY<br/>SHA256 secret_hash EQUALVERIFY<br/>remote pq_revocation_key CHECKSIG"]
    HB --> HT["Timeout, hybrid<br/>local_htlcpubkey CHECKSIGVERIFY<br/>local pq_htlc_key CHECKSIGVERIFY<br/>remote_htlcpubkey CHECKSIGVERIFY<br/>remote pq_htlc_key CHECKSIG<br/>spent by the HTLC-timeout tx"]
    HB --> HS["Success, hybrid<br/>remote_htlcpubkey CHECKSIGVERIFY<br/>remote pq_payment_key CHECKSIGVERIFY<br/>SIZE 32 EQUALVERIFY<br/>SHA256 payment_hash EQUAL<br/>spent by the remote directly"]
    classDef rev fill:#fde2e2,stroke:#b42318,color:#111
    class ER,HR rev
```

## Received HTLC Outputs

```mermaid
flowchart TD
    R["Received HTLC output<br/>Merkle root"]
    EH["ECC half"]
    HH["Hybrid half"]
    R --> EH
    R --> HH
    EH --> EB["branch"]
    EH --> ER["Revocation, ECC<br/>revocation_pubkey CHECKSIG"]
    EB --> ES["Success, ECC<br/>SIZE 32 EQUALVERIFY<br/>SHA256 payment_hash EQUALVERIFY<br/>local_htlcpubkey CHECKSIGVERIFY<br/>remote_htlcpubkey CHECKSIG<br/>spent by the HTLC-success tx"]
    EB --> ET["Timeout, ECC<br/>remote_htlcpubkey CHECKSIGVERIFY<br/>cltv_expiry CLTV<br/>spent by the remote directly"]
    HH --> HB["branch"]
    HH --> HR["Revocation, hybrid<br/>revocation_pubkey CHECKSIGVERIFY<br/>SHA256 secret_hash EQUALVERIFY<br/>remote pq_revocation_key CHECKSIG"]
    HB --> HS["Success, hybrid<br/>SIZE 32 EQUALVERIFY<br/>SHA256 payment_hash EQUALVERIFY<br/>local_htlcpubkey CHECKSIGVERIFY<br/>local pq_htlc_key CHECKSIGVERIFY<br/>remote_htlcpubkey CHECKSIGVERIFY<br/>remote pq_htlc_key CHECKSIG<br/>spent by the HTLC-success tx"]
    HB --> HT["Timeout, hybrid<br/>remote_htlcpubkey CHECKSIGVERIFY<br/>remote pq_payment_key CHECKSIGVERIFY<br/>cltv_expiry CLTV<br/>spent by the remote directly"]
    classDef rev fill:#fde2e2,stroke:#b42318,color:#111
    class ER,HR rev
```

## Second Level HTLC Outputs

Second level outputs inherit the same mechanical form as everything else. This
says version 3, but we may end up needing a version 4 transaction assuming TRUC
_does_ in fact need to be updated.

```mermaid
flowchart TD
    T["HTLC-timeout or HTLC-success tx<br/>version 3, zero fee, one input, one output"]
    T --> R["Second-level output<br/>Merkle root"]
    EH["ECC half"]
    HH["Hybrid half"]
    R --> EH
    R --> HH
    EH --> ED["Delay, ECC<br/>local_delayedpubkey CHECKSIGVERIFY<br/>to_self_delay CSV"]
    EH --> ER["Revocation, ECC<br/>revocation_pubkey CHECKSIG"]
    HH --> HD["Delay, hybrid<br/>local_delayedpubkey CHECKSIGVERIFY<br/>pq_delayed_key CHECKSIGVERIFY<br/>to_self_delay CSV"]
    HH --> HR["Revocation, hybrid<br/>revocation_pubkey CHECKSIGVERIFY<br/>SHA256 secret_hash EQUALVERIFY<br/>remote pq_revocation_key CHECKSIG"]
    classDef rev fill:#fde2e2,stroke:#b42318,color:#111
    class ER,HR rev
```

| Spend | Signatures | Script | Proof | Witness total | vB |
|---|---:|---:|---:|---:|---:|
| Offered, timeout via HTLC-timeout tx (ECC) | 264 | 136 | 97 | 502 | 126 |
| Offered, timeout via HTLC-timeout tx (hybrid) | 1,474 | 236 | 97 | 1,818 | 455 |
| Offered, success by remote (ECC) | 132 | 107 | 97 | 373 | 94 |
| Offered, success by remote (hybrid) | 680 | 157 | 97 | 974 | 244 |
| Received, success via HTLC-success tx (ECC) | 264 | 175 | 97 | 574 | 144 |
| Received, success via HTLC-success tx (hybrid) | 1,474 | 275 | 97 | 1,892 | 473 |
| Received, timeout by remote (ECC) | 132 | 73 | 97 | 306 | 77 |
| Received, timeout by remote (hybrid) | 680 | 123 | 97 | 907 | 227 |
| Second-level output, after the delay (ECC) | 132 | 72 | 65 | 273 | 69 |
| Second-level output, after the delay (hybrid) | 680 | 122 | 65 | 874 | 219 |

# Revocations


As mentioned all revocation scripts adopt an ECC and a hybrid option. All the
SHRINCS revocation paths utilize the plain ShA-256 preimage instead of the
tweak trick that we use today elsewhere.

| Spend | Signatures | Script | Proof | Witness total | vB |
|---|---:|---:|---:|---:|---:|
| `to_local` (ECC) | 132 | 68 | 65 | 269 | 68 |
| `to_local` (hybrid) | 680 | 153 | 65 | 938 | 235 |
| HTLC output (ECC) | 132 | 68 | 65 | 269 | 68 |
| HTLC output (hybrid) | 680 | 153 | 65 | 938 | 235 |
| Second-level output (ECC) | 132 | 68 | 65 | 269 | 68 |
| Second-level output (hybrid) | 680 | 153 | 65 | 938 | 235 |


# Simplified Commitment

As mentioned above, we assume simplified commitment. One motivating factor is
that as we're using the stateful SHRINCS signatures primarily, **both sides
need to agree on what the next state is to avoid leaf re-use**. The existing
protocol is a full duplex protocol where 2+ versions of the commitment
transaction can exist at any given time. If we pasted stateful SHRINCS naively
onto this protocol, then a node could accidentally sign two different
commitments at the same state number (normal operation or after re
transmission). Remember that if we sign two messages with the same leaf, then a
peer could forge out signature (though w/ hybrid we still have the ECC
seatbelt).

With simplified commit, each state number ends up signing just one commitment
per side, sot he state number itself is actually the leaf index. This then
matches up with the commitment number that we encode into the
sequence/locktime.

When we go to broadcast, we don't use the normal leaf range we used for
signing. Instead, similar to the coop close idea, we can reserve `K` leaves
from the upper part of the tree. You only ever go to force close once anyway,
but if you're unsure you have the ECC seat belt, and/or can use the stateless
part.

## [Taking Turns](https://github.com/Roasbeef/pq-lightning-channels/blob/d9718170c5c7455b31378908f848cf3a47b1a56d/docs/wiki/concepts/turn-taking.md)

Only one side can send updates at any given time. When its your turn, you can
send all your updates, then a single commit sig. The other party then verifies
all the updates, writes to disk, then replies with a revoke, then a sig just as
normal. The initiator then sends its revoke, thus concluding the turn.

After each turn both parties move from SHRINCS leaf `n` to `n+1` in tandem.

We can do a tie breaker to decide which node has a turn first based on the
bytes of its node ID.

If a node wants to have a turn while the other party has the baton but is idle,
then can send `update_noop`. The holder of the baton then sends `yield`, which
then gives the baton to the receiving party.

When we reconnect, we assume that all unsigned updates are forgotten. We then
carry a special flag in `chan_reest` so the nodes can agree on whos turn ti
was.

As we're going zero fee, there's no need for any `update_fee` message which
ends up simplifying things a bit.

Here's a diagram that includes a full transcript of a round:
```mermaid
sequenceDiagram
    participant A as A (holds the turn)
    participant B as B

    Note over A,B: Both current commitments at height n. A is HoldIdle, B is WaitIdle.

    A->>B: update_add_htlc / update_fulfill_htlc / update_fail_htlc
    Note left of A: Building
    Note right of B: Following

    Note left of A: persist, then sign B's commitment n+1<br/>with leaf n+1 of pq_funding_key
    A->>B: commitment_signed (height n+1, ECC-leaf and hybrid-leaf signatures)
    Note left of A: Signed

    Note right of B: verify every signature, persist,<br/>then sign A's commitment n+1 with leaf n+1
    B->>A: revoke_and_ack (revokes B's commitment n)
    B->>A: commitment_signed (height n+1, ECC-leaf and hybrid-leaf signatures)
    Note right of B: Answered

    Note left of A: verify every signature, persist
    A->>B: revoke_and_ack (revokes A's commitment n)
    Note left of A: WaitIdle
    Note right of B: HoldIdle

    Note over A,B: Both at height n+1. The turn has passed to B.

    opt A wants the turn back while B is idle
        A->>B: update_noop
        B->>A: yield
        Note over A,B: A is HoldIdle, B is WaitIdle
    end
```

# Stateless Sigs for Dataloss

Statelss SHRINCS signatures can still be used in the event that a node has no
idea what state it was. This can be the case when it loses data and needs to
reconnect to another node. The penalty in terms of bytes on chain for this is
rather heavy, so this should be 100% a last resort.

In theory a remote node can prove a lower bound on the current state number, as
it can send over your stateful signature, with you able to identify the leaf
number based on the signature itself (which is just a type of merkle proof).

# Formal Modeling

Similar to the `pq-sphinx` repo, I dabbled in formal modeling throughout the
drafting of this design to allow myself and my machine helpers to more
thoroughly think through the various design options.


For example using dependent types, [we can model](https://github.com/Roasbeef/pq-lightning-channels/blob/3e03778c0d8ede9abe03650e5e32983a7668e0d4/docs/formal/lean/PqChannels/Leaf/Counter.lean#L70-L78) the leaf/nonce uniqueness
requirements in the new stateful sig model:

```
structure Sig (D : Type) (leaf : Nat) where
  digest : D

structure Signer (D : Type) where
  next : Nat
  disk : Nat
  log : List ((n : Nat) × Sig D n)
  /-- The counter is above every leaf issued. -/
  fresh : ∀ e ∈ log, e.1 < next
  /-- The disk counter is not below the memory counter. -/
  reserved : next ≤ disk
  /-- No two entries of the log use the same leaf. -/
  once : log.Pairwise (fun a b => a.1 ≠ b.1)
```

This states that a fresh counter is one that has never been used, and that all
the counters on disk are below a fresh counter, and that a counter is never
used more than once.


Signing would then require a proof that the signature wouldn't result in leaf
re-use.

```
def sign (s : Signer D) (d : D) (h : s.next < s.disk) : Signer D where
  next := s.next + 1
  disk := s.disk
  log := ⟨s.next, ⟨d⟩⟩ :: s.log
  ...

theorem no_leaf_reuse {r : Raw D} (h : Reach true r) : NoReuse r.log

theorem sign_first_reuses (d₁ d₂ : D) (hne : d₁ ≠ d₂) :
    ∃ r : Raw D, Reach false r ∧ ¬ NoReuse r.log

theorem ledger_no_leaf_reuse {l : Ledger} {g : List (Nat × Digest)}
    (h : ReachLog l g) : NoReuse g
```

# Open Questions


Some lingering option questions still in my mind after chewing on this design
for a bit:

  1. Is there a strong argument for a pure SHRINCS leaf? It _is_ smaller after
     all compared to hybrid.

  2. Is lowering the max accepted HTLCs to 70-80 fine, or do we just chunk all
     the signatures across many messages?

  3. Is splicing a better option for extending the amount of stateful leaves
     for signing?

  4. Should we try to use musig2 for the second level transactions? 

    * With a turn based protocol, you can exchange all the nonces up front. But
      you need to re-exchange the nonces for each HTLC as long as they live.
      You also need 4 nonces per party.

  5. During coop close, if one party is forced to use a stateless sig, should
     the cost be split at all? Or is it just fine to re-use as we have the ECC
     seatbelt.

  6. How will towers work in this world?

-------------------------

Bamskki | 2026-12-13 02:47:00 UTC | #2

(post deleted by author)

-------------------------

