# Multisig Session Protocol: draft spec for remote multisig setup and signing needs review

onedigitmoney | 2026-11-21 17:23:33 UTC | #1

BIP-129 defines the multisig setup file, but no protocol defines how remote cosigners exchange it or PSBTs. That's usually email, chat, or a vendor's server. In that scenario the coordinator becomes the only source of the other cosigners' keys: the substitution problem BitBox described in 2020.

I've written a protocol for that exchange as a specification, so wallets can implement it without my tool (Keylay, a browser app, MIT; see https://keylay.org). The draft, explainer, test vectors with a checker, and my own defects report are here: https://github.com/KeylayBTC/msp

Cosigners share a short code out of band and use it to authenticate ephemeral X25519 keys over a relay treated as hostile. Before anything else is sent, each side reveals a nonce it committed to in its hello and the two people compare a 12-character string over both keys and both nonces, by voice or over a verified messenger; a mismatch aborts with nothing disclosed. For setup, each participant then sends its key to the other, assembles the descriptor itself by a byte-exact function, and sends the hash; any mismatch aborts, and before funding each reads the first address off its signing device and the two compare it. No one distributes a descriptor, so there is no coordinator to compromise. Signers refuse PSBTs that don't spend from a wallet both parties hold, sign SIGHASH_ALL only, and approve destinations, amounts, and fee on the device.

Limits: two clients at a time in v0.1, so setup makes two-key wallets (signing works for any wallet both parties hold, so a 2-of-3 made elsewhere is signed by two of its cosigners); everyone online; no external cryptographic review; no post-quantum protection. Keylay does not yet conform; §14 lists every difference. An external design review of the previous draft was received and closed on November 18; this is the revision that came out of it.

Two constructions I'd like reviewed (issues #1 and #3; my current answers are in `spec/review-questions.md`):

1. **The SAS commitment (§5.3, §6.8).** The October draft hashed the session keys with nothing committed, so an attacker on the path holding the code could search for a collision at about 2^30 work per side. The current draft commits to a fresh nonce in the hello (`cm = H(pk ‖ r)`, under the code MAC), reveals the nonces in a dedicated first message once both hellos are held, and hashes keys and nonces into the string; the descriptor hash is deliberately *out* of it, because anything the attacker can influence after the reveals reopens the search. I believe the bound is about 2^-59 per session with no offline work, by the commit-then-open structure of Vaudenay / Laur–Pasini / Bluetooth numeric comparison. Is the two-party argument sound in this schedule, and what must a group profile add so it holds for n parties, given that each participant has to know the expected set before it reveals?

2. **The join is not a PAKE (§5.3).** It authenticates with an HMAC under a PBKDF2-stretched code, so `channel_id` and every hello MAC are offline oracles on the code. For a generated 10-character code (about 49.5 bits) the margin is large. For typed codes it isn't, and the fixed salt lets one search cover every logged session. Proposed fix: hash only a short public rendezvous segment into `channel_id`, and use a separate secret segment solely as the CPace password. Does that eliminate offline guessing, and does the rendezvous segment leak anything?

One more I'd take pushback on: symmetric assembly costs n(n−1) key messages and a normative assembly function (§6.6a). I haven't seen it done for BSMS-style setup. Is there a reason?

Related: Blind Relay (@scarlin90) covers relay confidentiality without key agreement or descriptor binding. @Turon's transport invariants are why message identity here is deterministic; I'm replying on his thread.

-------------------------

benjaminevans | 2026-12-04 12:28:13 UTC | #2

On the n-party question: the two-party argument leans on each side committing before seeing the other's open, so nothing the relay controls can influence the string after the reveals. That seems to break once the relay can show different participants different hello sets — a partition/equivocation attack where it runs separate two-party sessions. A group profile probably needs the final SAS to bind a transcript or Merkle root of all hello commitments, not just keys and revealed nonces, plus a rule that a party refuses to open until it holds commitments from every expected participant. Otherwise the per-session bound may not compose.

-------------------------

scarlin90 | 2026-12-07 10:14:48 UTC | #3

Thanks for referencing the Blind Relay draft, @onedigitmoney.

The extension from blind PSBT coordination to descriptor setup is very natural. We are already running this exact architectural model in production for Signing Room, coordinating both single-stage and multi-stage, round-based flows (including interactive MuSig2 nonce exchange across arbitrary n-of-m quorums) over an ephemeral blind relay.

Applying this to multisig wallet setup via a "Descriptor Room" reuses \~85% of that same engine to exchange key origins, derivation paths, and extended public keys, producing a canonical output descriptor deterministically for all participants.

The state machine required for multi-party descriptor exchange is actually a simplification of the interactive MuSig2 round coordination we already support. I am working on an open reference implementation for this Descriptor Room extension on top of the blind relay protocol, supporting arbitrary n-of-m quorums across SegWit and Taproot descriptors.

I'll share the draft specification and reference implementation details here in the coming weeks.

-------------------------

