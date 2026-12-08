# PQOP: Preserving Historical Bitcoin Ownership Through Confidential Pre-Quantum Commitments

besiktaspokemon | 2026-12-07 06:08:06 UTC | #1

Motivation

Bitcoin's transition to post-quantum cryptography presents a difficult dilemma: how can we prevent quantum-enabled theft without permanently depriving legitimate holders of access to their coins?

Consider Satoshi Nakamoto. If Satoshi is still alive and retains control of his original private keys, requiring him to move his Bitcoin or publicly sign a message would effectively force him to reveal his continued existence.

However, if he remains silent until elliptic curve cryptography is compromised, the network may no longer be able to distinguish him from an attacker who subsequently derives the same private keys.

I propose a framework called Pre-Quantum Ownership Preservation Protocol (PQOP) to address this problem.

The objective is to allow historical Bitcoin holders to establish cryptographic evidence of control today, without anyone knowing that they have done so, and preserve their ability to recover their coins following a future post-quantum migration.

The mechanism would apply equally to all eligible Bitcoin holders, not exclusively to Satoshi.

1\. Core principle

Possession of a legacy private key after it becomes computationally recoverable should not be equivalent to demonstrating control of that key before it became vulnerable.

The protocol separates three events:

\- Establishing historical control.

\- Disclosing evidence of historical control.

\- Exercising future spending rights.

These events may occur decades apart.

2\. Confidential pre-quantum registration

While legacy elliptic curve cryptography is still considered sufficiently secure, holders generate confidential ownership proofs offline.

For each protected UTXO, the holder:

1\. Identifies the original outpoint and spending conditions.

2\. Generates a cryptographically secure random 256-bit salt.

3\. Generates a post-quantum recovery key pair or recovery policy.

4\. Constructs a standardized, domain-separated ownership message.

5\. Signs the message using the original legacy private key.

6\. Creates a cryptographic commitment containing the message and actual signature.

An illustrative construction:

M = Encode(

    protocol_version,

    genesis_block_hash,

    protected_outpoint,

    original_script,

    output_amount,

    pq_recovery_policy,

    random_salt

)

S = LegacySign(legacy_private_key, H(M))

C = H(Encode("PQOP/v1/commitment", M, S))

The historical signature, protected outpoint, salt, and recovery credentials remain confidential.

Crucially, the commitment must contain the actual ownership proof. Timestamping an unsigned message would not establish that its creator controlled the corresponding private key at the time.

3\. Establishing historical existence without disclosure

The commitment is anchored to Bitcoin's blockchain through an aggregation mechanism such as "OpenTimestamps" (https://opentimestamps.org/).

Private ownership proof

          |

          v

Cryptographic commitment

          |

          v

Aggregated Merkle tree

          |

          v

Bitcoin blockchain anchor

Only an opaque commitment needs to leave the holder's offline environment.

By aggregating commitments with unrelated timestamp requests, an observer cannot readily determine:

\- Which Bitcoin UTXOs have been registered.

\- Who generated the ownership proof.

\- Whether any Satoshi-era keys were involved.

\- Whether Satoshi has participated at all.

No transaction spending the original UTXO is required. No historical signature is publicly disclosed.

No registration authority needs to know which coins are being protected.

Network metadata privacy would still require appropriate precautions.

The holder retains the completed timestamp proof, original ownership proof, salt, and recovery credentials.

4\. Registration cutoff

The protocol introduces a historical registration cutoff defined by Bitcoin block height:

H_cutoff = final eligible registration height

A commitment qualifies only if its completed blockchain anchor belongs to the recognized chain at or before this height.

An initial registration campaign could last approximately 180 days, although this is an illustrative coordination period rather than a security guarantee.

Registration should begin as early as possible, potentially before a consensus decision regarding legacy signature retirement.

Three important conditions:

\- Pending timestamp requests do not qualify.

\- Registration must precede the accepted historical cutoff.

\- Recovery itself has no predetermined expiration date.

The cutoff cannot guarantee that no attacker secretly compromised a key before that height. Its selection therefore requires conservative security assumptions and public technical review.

5\. Virtual Quantum-Safe Vault

Rather than transferring dormant Bitcoin into a shared custodial wallet, I propose a Virtual Quantum-Safe Vault (VQSV) implemented through consensus-enforced spending restrictions.

The original UTXOs remain unchanged in the UTXO set.

No common vault address, administrative private key, or recovery committee is required.

After activation, ordinary legacy authorization alone is no longer sufficient to spend a protected output.

A soft-fork-oriented validity model would be:

Before activation:

Valid = LegacyAuthorization

After activation:

Valid = LegacyAuthorization

        AND HistoricalOwnershipProof

        AND PostQuantumAuthorization

The exact consensus mechanism for carrying and validating the additional proof requires specification.

This approach is intended to preserve existing UTXO identities, value conservation, and non-custodial enforcement.

Property| Proposed behavior

Original UTXOs| Preserved

Administrative custody| None

New Bitcoin issuance| None

Recovery deadline| None under the proposed rules

Legacy-only spending| Restricted

Recovery authorization| Cryptographic

Redistribution of inactive coins| Not permitted by PQOP

The virtual vault is a logical consensus state rather than a conventional wallet.

6\. Future recovery

Suppose Satoshi wishes to recover his Bitcoin in 2045, after practical quantum attacks against secp256k1 have become possible.

He constructs a transaction spending the protected UTXOs into approved post-quantum outputs.

A recovery proof must establish that:

1\. The protected UTXO exists and remains unspent.

2\. The original ownership signature satisfies its historical spending authorization requirements.

3\. The signature and recovery policy were included in the original commitment.

4\. The commitment was anchored before the registration cutoff.

5\. The claimant satisfies the committed post-quantum recovery policy.

6\. The recovery authorization binds the exact transaction being executed.

7\. Existing value-conservation and applicable consensus requirements remain satisfied.

A suitably analyzed post-quantum-secure zero-knowledge proof system could verify these conditions without unnecessarily exposing the underlying historical evidence.

The recovery transaction must not allow a miner or mempool observer to copy a proof and redirect the funds.

Successful recovery consumes the original UTXO normally, preventing duplicate claims.

7\. Why post-cutoff key recovery is insufficient

Assume a future attacker derives every legacy private key associated with a particular dormant holder.

The attacker can generate valid ECDSA signatures but cannot ordinarily establish that newly generated ownership evidence existed before the historical cutoff.

Furthermore, the attacker cannot substitute their own post-quantum recovery key into an existing commitment without invalidating it.

Capability| Prepared historical holder| Post-cutoff attacker

Produce legacy signatures| Yes| Yes

Possess valid pre-cutoff evidence| Yes| No

Control committed PQ credentials| Yes| No

Recover protected Bitcoin| Yes| No

This assumes that the commitment scheme, timestamp verification, recognized blockchain history, and recovery credentials remain secure.

The protocol does not distinguish personal identity or legal ownership. It establishes continuity of historical cryptographic control.

8\. Optional threshold historical ownership proofs

For holders controlling multiple historical keys, an optional threshold mechanism could establish historical control over a collection of independently secured outputs.

For example:

Selected historical keys: 30

Required historical proofs: 20

Recovery policy: Common PQ policy

This could provide additional evidence of historical control across a collection of keys.

However, demonstrating control of 20 keys must never grant spending authority over other outputs merely because blockchain analysis attributes them to the same person.

Satoshi-era mining attribution is not sufficiently definitive to serve as a consensus ownership rule.

Every recovered UTXO must independently satisfy its applicable authorization requirements.

Threshold verification is therefore supplementary, not a replacement for UTXO-specific authorization.

9\. Relationship to existing proposals

The cryptographic foundation of PQOP overlaps substantially with Dan Robinson's "Provable Address-Control Timestamps (PACTs)" ( https://www.paradigm.xyz/writing/pacts-protecting-your-bitcoin-from-a-quantum-sunset ).

The broader migration framework is also closely related to:

\- "BIP-360: Pay-to-Merkle-Root" ( https://github.com/bitcoin/bips/blob/8a959f1c18583398b56f5e727c26ce2d2619020e/bip-0360.mediawiki )

\- "BIP-361: Post Quantum Migration and Legacy Signature Sunset" ( https://github.com/bitcoin/bips/blob/8a959f1c18583398b56f5e727c26ce2d2619020e/bip-0361.mediawiki )

\- "A Bitcoin Quantum Roadmap: Combining BIP-361 and PACTs to Preserve Ownership Rights" ( https://delvingbitcoin.org/t/a-bitcoin-quantum-roadmap-combining-bip-361-and-pacts-to-preserve-ownership-rights/3122 )

\- "Post Quantum Recovery Framework" ( https://delvingbitcoin.org/t/post-quantum-recovery-framework/3099 )

\- "Ownership-continuity attestations for post-quantum migration" ( https://delvingbitcoin.org/t/ownership-continuity-attestations-for-post-quantum-migration-hash-based-no-consensus-changes/3173 )

Using the terminology of the Post Quantum Recovery Framework discussion, PQOP belongs to the category of prepared recovery mechanisms.

Rather than claiming novelty for timestamped ownership commitments, I would like to explore their integration into a concrete consensus recovery architecture, particularly through:

\- Explicitly committing to future post-quantum recovery policies.

\- UTXO-specific historical authorization.

\- A non-custodial virtual vault architecture.

\- Transaction-bound recovery authorization.

\- Optional threshold historical control proofs.

\- Independent registration and recovery timelines.

PQOP could complement other recovery mechanisms based on additional secrets, such as BIP-32 seed knowledge.

Its primary motivation is protecting holders of exposed legacy outputs, particularly early P2PK outputs for which an additional historical secret cannot necessarily be assumed.

10\. Consensus deployment

A potential deployment sequence would be:

1\. Standardize confidential ownership commitment formats.

2\. Release independently verifiable offline registration tools.

3\. Encourage permissionless timestamp registration.

4\. Introduce appropriate post-quantum output types.

5\. Establish a conservative historical registration cutoff.

6\. Activate legacy spending restrictions together with compatible recovery conditions.

7\. Permit indefinite recovery through qualifying historical evidence.

The distinction between freezing and recovery activation is important.

If legacy spending is permanently disabled before a recovery exception is introduced, subsequently permitting recovery could expand the previously valid transaction set and require a hard fork.

A soft-fork-oriented design should therefore introduce the necessary recovery conditions alongside the corresponding spending restrictions, while preserving existing legacy validation requirements.

11\. Limitations and unresolved questions

PQOP does not eliminate every difficulty associated with post-quantum migration.

Unregistered holders: Someone who fails to register before the cutoff may be unable to recover their coins through this mechanism.

Pre-cutoff compromise: If an attacker secretly obtains a private key before the cutoff and creates a valid registration, historical timestamping alone cannot distinguish the attacker from the original holder.

Conflicting registrations: Multiple valid commitments for the same UTXO may require additional consideration. An earliest-registration rule would introduce its own security, privacy, and operational trade-offs.

Lost recovery credentials: Losing the historical evidence or necessary recovery keys may permanently prevent recovery.

Cryptographic longevity: Long-term recovery requires careful algorithm selection, security assumptions, and potentially an upgrade mechanism for recovery credentials.

Consensus verification: Proof encoding, historical chain membership verification, pruned-node compatibility, verification costs, and denial-of-service limits must be specified.

Unregistered Bitcoin should not automatically become available for redistribution. Other independently secure recovery mechanisms could coexist with PQOP.

12\. Questions for discussion

I would particularly appreciate feedback on the following technical questions:

1\. Can historical P2PK recovery conditions be introduced through a practical soft-fork-compatible proof-carrier mechanism?

2\. Would explicitly committing to a post-quantum recovery policy provide sufficient benefits over simpler PACT constructions to justify the additional complexity?

3\. What is the most efficient way for full and pruned nodes to verify historical timestamp inclusion?

4\. Would a post-quantum-secure STARK-based verifier be practical within Bitcoin's consensus resource constraints, or would another proof architecture be preferable?

5\. How should conflicting pre-cutoff registrations be handled without undermining registration privacy?

6\. Could recovery credential rotation be supported without reintroducing dependence on compromised legacy cryptography?

7\. How early should a standardized registration mechanism be introduced, independently of any decision to sunset legacy signatures?

Conclusion

The objective is to preserve historical Bitcoin ownership without relying on contemporary possession of a potentially compromised private key.

Satoshi should not receive special privileges, but neither should he be required to reveal his existence today simply to preserve the possibility of recovering his Bitcoin in the future.

If historical control can be established confidentially before a cryptographic transition, Bitcoin could preserve that evidence as a future spending authorization condition without introducing custodial discretion.

I would welcome technical criticism, related research, and alternative implementation approaches.

Full research article: https://ordinals.com/inscription/1de6c43af056bbdcf90f99ca09db4074ec752c905fa5222fe8c6062d0d0995fbi0

-------------------------

fairsayan | 2026-12-07 08:50:57 UTC | #2

What I’d like to help move forward is the part a wallet could test before Bitcoin adopts any recovery rules: can a holder prepare a private, timestamped proof that binds a specific UTXO to a post-quantum recovery key, without moving the coins?

You already reference the ownership-continuity work behind [quantum-shield](https://github.com/yourmememachine/quantum-shield?utm_source=chatgpt.com). Would it be useful to work through one example together? Say two outputs were paid to the same Bitcoin key, but the holder registered only one. A second implementation should be able to verify which output was registered and reject the proof if either the output or the recovery key is changed.

Is there a repository or issue where you’d like to develop a test case like that? I’d be glad to help scope it and connect the people working on it with a wallet developer or an independent reviewer.

-------------------------

besiktaspokemon | 2026-12-07 09:14:19 UTC | #3

Absolutely, I'd be happy to work through this together.

I think the registration and independent verification layer is the right starting point, particularly because it can be implemented and tested without any consensus changes or movement of funds.

Your two-output example is a great first test case. The proof should bind the exact outpoint, historical ownership signature, and post-quantum recovery key to a single timestamped commitment, ensuring that modifying either the outpoint or the recovery key invalidates the proof.

I'd also like to ensure that the registration process itself reveals neither the registered UTXO nor the fact that its holder has registered it.

I can set up a dedicated open-source repository for PQOP with a canonical specification, reference implementation, and reproducible test vectors so that independent implementations can verify the same results.

I'd really appreciate your collaboration and the opportunity to involve a wallet developer or independent reviewer.

-------------------------

hellostranger | 2026-12-07 10:24:22 UTC | #4

Thanks for writing this up. It is close to something I posted yesterday and I think the two fit together potentially.

PQOP covers the holder who comes back later and proves they controlled the coin before the cutoff. My topic covers a different person acting: an heir or delegate, after a delay the owner can cancel: https://delvingbitcoin.org/t/post-quantum-succession-for-outputs-that-cannot-migrate-heirs-delegates-and-the-bip-361-cutoff/3261

Both start with a commitment made before the cutoff that binds post-quantum keys and a policy to one outpoint. Three thoughts from working on the succession side:

1. The "PQ recovery policy" in your M could carry roles. If the committed policy can say "owner key, or heir key after N blocks unless the owner cancels", one commitment format would serve both cases. It would be worth agreeing that format early, before two incompatible ones get registered.
2. On your question 5 (conflicting registrations): I used "first valid enrolment wins, buried a set depth before the cutoff". With confidential commitments, the earliest completed anchor is the natural tie-break. But a holder who registered twice (for example after rotating a PQ key) needs a rule that does not let an attacker pre-register to block them.
3. On fairsayan's test case: I'd add one where the holder is gone and the heir acts. The proof has to fail if the heir's key, the delay or the destination changes.

One thing reviewers will raise: US20260330454A1 (James Tagg, priority June 2025) claims pre-cutoff timestamped commitments to PQ keys and policy, checked by upgraded nodes. I cite it in my draft. It is probably worth naming in PQOP's related work too.

If you set up the repo with spec and test vectors, I'm happy to help contribute the role and delay cases.

Louise, Stranger

-------------------------

cryptoquick | 2026-12-08 08:07:55 UTC | #5

I haven't read this yet but the husband, looking over my shoulder, pointed out that PQOP almost reads like the word POOP, which is not a great name, sadly... Pre-Quantum Commitments are also taken (PQC, widely known more as Post-Quantum Cryptography). Maybe just pick a single 2-3 syllable word for this, like, idk... Geneva commitments, a reference to how King James took out all the annotations. I think that's a reference Satoshi would have liked.

-------------------------

