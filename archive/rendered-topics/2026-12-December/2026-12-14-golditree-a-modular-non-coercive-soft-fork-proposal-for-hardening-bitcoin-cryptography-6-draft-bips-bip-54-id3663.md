# Golditree: A modular, non-coercive soft-fork proposal for hardening Bitcoin cryptography (6 Draft BIPs + BIP-54)

dr-orlovsky | 2026-12-14 11:23:49 UTC | #1

I would like to introduce **Golditree** — a modular, non-coercive soft-fork
proposal and companion wallet standards suite aimed at hardening Bitcoin's
cryptography, cleaning up Taproot's unused complexity and validation quirks,
and activating long-overdue consensus fixes in a single minimal deployment.

This email presents the overall architecture and submits six new Draft BIPs
(five authored at LNP/BP Labs, with BIP-P2ST co-authored with Giacomo Zucco)
for public mailing-list discussion per BIP-3 prior to opening pull requests
against `bitcoin/bips`.

An interactive-free, static technical overview of the proposal — with visual
diagrams, byte-level witness layouts, QR comparisons, and deployment timelines —
is also live at:

  https://golditree.org/


## 1. Motivation, Assumptions, and Goals

Recent community discussions around elliptic-curve security Margins and future
post-quantum readiness have surfaced two opposing failure modes: either rushing
large, immature ~5+ KB post-quantum witnesses and coercive UTXO sunset/freeze
schedules onto mainnet prematurely, or copying Taproot's script-path machinery
verbatim (as in BIP-360 P2MR) together with its unused fields and size-check
bypasses.

Golditree rests on four explicit cryptographic and economic assumptions:
  1. Cryptographically relevant quantum computers capable of breaking ECC will
     not materialize in the immediate near term (2027), giving hash-based
     schemes time to mature rather than forcing emergency protocol compromises.
  2. Raising elliptic-curve discrete-logarithm security to a ~448-bit field
     (~2^223 group operations) pushes classical attack cost well above
     Bitcoin's market capitalization while hash-based signatures finalize.
  3. Mike Hamburg's Decaf construction over Curve448 (RFC 9496) maps a
     cofactor-4 curve onto an exact prime-order group with no new hardness
     assumptions beyond Curve448 ECDLP.
  4. Key-prefixed Schnorr signatures over Bitcoin's native tagged SHA-256
     preserve SUF-CMA unforgeability, non-malleability, linearity, and exact
     prime-order batch verification.

From these assumptions, Golditree pursues five design goals:

  * Harden classical Bitcoin ECC security & hide keys at rest:
    Unspent SegWit v2 `P2ST` outputs commit only to a 32-byte tagged SHA-256
    script-tree Merkle root (`STHash`), exposing zero elliptic-curve coordinates
    on-chain prior to spend. At spend time, `Decaf448` raises classical ECDLP
    security from ~128 bits (`secp256k1`) to ~223 bits.

  * No controversial NSA / NIST curves:
    Golditree rejects NIST `P-384` and `P-521` (with unexplained seed constants)
    as well as raw `Ed448` (RFC 8032 cofactor-4 torsion edge cases, 57-byte
    non-bijective encodings, bit-clamping, and `SHAKE256`), adopting instead
    the rigid, open Goldilocks prime (`p = 2^448 - 2^224 - 1`) via prime-order
    `Decaf448` (RFC 9496) over tagged `SHA-256`.

  * Give hash-based signatures time to evolve to ~2 KB practicality:
    Moving funds into `P2ST` protects resting UTXOs behind 256-bit SHA-256
    immediately without multi-kilobyte witness bloat today, while reserving
    clean `OP_SUCCESSx` upgrade slots so compact ~2 KB "grinded-hash" signature
    opcodes (Stage 2 "Hashgrind": stateless `SLINKS` and stateful `SPRINGS` with
    stateless recovery fallback) can activate ~6 months later under the exact
    same `P2ST` addresses — with no SegWit v3 or address migration.

  * Be liberal — zero coercion, tripwires, or "protective" confiscation:
    There are no UTXO freeze heights, burn deadlines, fee penalties, quantum
    tripwires, or `MUST_SIGNAL` activation pressure. Legacy (`1...`/`3...`),
    SegWit v0 (`bc1q...`), and Taproot (`bc1p...`) UTXOs remain valid and
    spendable indefinitely; users opt into `P2ST` and `Decaf448` voluntarily.

  * Formal verification, laconicity, and algorithmic simplicity:
    Golditree removes Taproot's unused `0x50` annex and leaf version byte,
    eliminates Taproot's `OP_SUCCESSx` 520-byte witness-element size bypass,
    unconditionally restores pre-Taproot size bounds before script decoding,
    halves worst-case Merkle depth to 64 levels, and specifies all consensus
    rules in ~100 lines of normative Donald Knuth pseudocode suitable for
    independent review and formal verification.


## 2. Technical Approach and Two-Stage Roadmap

Named after the **Goldi**locks prime field and Pay-to-Script-**Tree**, the
proposal is structured across decoupled specification layers and a two-step
soft-fork trajectory:

  * Pay-to-Script-Tree (`P2ST` = `P2MR` - Annex - Leaf Version + Pre-Taproot
    limits):
    Native SegWit v2 outputs take the form `OP_2 OP_PUSHBYTES_32 <STHash>`
    (`0x52 0x20 <32-byte>`). Spending pops `script` (`<= 10,000` bytes) and
    `merkle_path` (`<= 2,048` bytes, `0..64` sibling hashes of 32 bytes; 0 bytes
    for a single-leaf wallet) from the witness stack and checks `<= 520` bytes
    on every remaining witness stack item *before* script decoding begins.
    Removing the `0x50` annex resolves trailing-witness collisions with schemes
    like `SHRINCS`; removing the leaf version saves a witness byte per spend
    while retaining `OP_SUCCESSx` for script upgrades. `BIP-141` transaction
    weight, block weight, and the 4:1 witness discount remain completely
    unchanged.

  * `LeafScript` and 448-bit `Decaf448` Schnorr (`0xE8`–`0xEA`):
    `LeafScript` adapts `BIP-342` Tapscript to `P2ST`, keeping `BIP-340`
    `secp256k1` opcodes (`OP_CHECKSIG*`) intact so existing hardware signers
    can use hash-hidden `P2ST` trees or dual-curve (`secp256k1` + `Decaf448`)
    vaults immediately. It redefines `OP_SUCCESS232..234` (`0xE8`, `0xE9`,
    `0xEA`) as `OP_CHECK448SIG`, `OP_CHECK448SIGVERIFY`, and `OP_CHECK448SIGADD`
    — chosen outside disabled Satoshi opcodes (`0x7E`–`0x99`), covenant proposals
    (`0xBB`–`0xBD`, `0xCB`–`0xCE`), and Elements/Liquid opcodes (`<= 0xE4`),
    leaving 20 contiguous slots (`0xEB`–`0xFE`) for Stage 2 hash-based opcodes.
    `Decaf448` uses canonical 56-byte prime-order public keys (a 1-to-1
    bijection with secret scalars requiring zero even-Y parity negation, so
    MuSig2, FROST, PTLCs, and adaptor signatures carry over directly) and
    112-byte `(R, s)` signatures verified with 4-block counter-mode tagged
    SHA-256 (`"decaf448/schnorr/challenge"`). `LeafScript` reuses `BIP-341`
    `SigMsg` sub-hash caching (`key_version = 0x00` vs `0x01`) and enforces the
    per-input sigops budget `B = 50 + w_len` (`50` per non-empty `secp256k1`
    check, `100` per non-empty `Decaf448` check).

  * Atomic Consensus Cleanup (`BIP-54`):
    To amortize soft-fork coordination cost and retire `BIP-30` duplicate-TXID
    checks well ahead of block `1,983,702` (unblocking stateless Utreexo nodes),
    Golditree atomically activates Antoine Poinsot and Matt Corallo's `BIP-54`
    (difficulty-boundary timestamp constraints fixing timewarp and Murch-Zawy,
    `2,500` legacy/P2SH input sigops cap, `64`-byte witness-stripped transaction
    ban, and coinbase `nLockTime = height - 1` / `nSequence != 0xFFFFFFFF`).

  * Pure Height-Based `BIP-8` MASF Deployment (`lockinontimeout = false`):
    Golditree uses unmodified height-based `BIP-8` aligned to exact `2,016`-block
    retarget boundaries on `nVersion` bit `3` (`0x00000008`, compatible with
    `BIP-320` ASICBoost bits `13`–`28`) with mandatory `getblocktemplate` rule
    `"!golditree"`. Miners signal across `13` retarget periods (`26,208` blocks,
    ~6 months) with a `1,916 / 2,016` (`>= 95%`) lock-in threshold. Setting
    `minimum_activation_height = startheight + 52,416` (`timeoutheight + 26,208`)
    guarantees at least `26,208` blocks (~6 months, and up to ~11.5 months) in
    `LOCKED_IN` at a single deterministic activation height. If `95%` is not
    reached within the 13 periods, deployment transitions cleanly to `FAILED`
    with no `MUST_SIGNAL` phase and zero chain-split risk.

  * Stage 2 — Hashgrind (~6 months later):
    Once `SLINKS` (stateless ~2 KB `SPHINCS+` compressed via signer-side hash
    grinding) and `SPRINGS` (stateful `SHRINCS` for compact routine spends with
    stateless `SLINKS` recovery fallback) complete peer review and formalization,
    a follow-on soft fork slots them into `LeafScript` via `0xEB`–`0xFE` under
    existing `P2ST` addresses (fitting 520-byte witness stack chunks without
    re-opening unbounded item sizes).


## 3. Proposed and Involved BIPs (Commit Snapshot vs. Live Tracking PR)

Following BIP-3 recommendations — splitting a multi-part upgrade into focused,
modular specifications, referring to unnumbered drafts by working name only, and
conducting preliminary revision in a public fork PR prior to submitting to
`bitcoin/bips` — we provide two distinct reference targets with different
purposes:

  1. Immutable Commit Snapshot (`70632ea8f9050396e3f058d5c12528e4a9be995c`):
     Provides a permanent, content-addressed baseline of the exact draft texts
     submitted with this mailing-list post for archival BIP-discussion purposes:
     https://github.com/BP-WG/bips/tree/70632ea8f9050396e3f058d5c12528e4a9be995c

  2. Live Tracking Pull Request (`BP-WG/bips#1`):
     Tracks ongoing editorial improvements, review comments, clarifications, and
     test-vector updates triggered by mailing-list feedback on the `golditree`
     branch prior to opening formal PR(s) against `bitcoin/bips`:
     https://github.com/BP-WG/bips/pull/1

The seven specifications involved in Golditree are differentiated by their
consensus vs. non-consensus layer and functional role as follows:

A. New Consensus-Layer Primitive & Script Specifications (3 Draft BIPs)
   Form the modular vertical stack for SegWit v2 outputs; authored separately so
   each state machine can be audited and formally verified in isolation:

   * `BIP-P2ST` — "Pay-to-script tree (P2ST) outputs: consensus layer"
     (`bip-p2st.md`)
     
     Defines SegWit v2 `OP_2 <32-byte STHash>` outputs, pre-decode
     10,000-byte / 520-byte witness bounds, annex and leaf-version removal, and
     64-level lexicographic `ScriptLeaf` / `ScriptBranch` Merkle verification.
     - Commit snapshot: https://github.com/BP-WG/bips/blob/70632ea8f9050396e3f058d5c12528e4a9be995c/bip-p2st.md
     - Tracking branch: https://github.com/BP-WG/bips/blob/f0a434df688dda169b894e5f37ddb7bd65920ae7/bip-p2st.md

   * `BIP-LeafScript` — "LeafScript: P2ST script validation rules"
     (`bip-leafscript.md`)

     Adapts `BIP-342` Tapscript to `P2ST`, defines `LeafSigMsg`
     (`key_version` `0x00`/`0x01`), sets the `50`/`100` per-input sigops budget,
     and assigns `0xE8`–`0xEA` to `OP_CHECK448SIG`, `OP_CHECK448SIGVERIFY`, and
     `OP_CHECK448SIGADD`.
     - Commit snapshot: https://github.com/BP-WG/bips/blob/70632ea8f9050396e3f058d5c12528e4a9be995c/bip-leafscript.md
     - Tracking branch: https://github.com/BP-WG/bips/blob/f0a434df688dda169b894e5f37ddb7bd65920ae7/bip-leafscript.md

   * `BIP-Schnorr448SF` — "Schnorr Signatures for Decaf448: consensus layer"
     (`bip-schnorr448sf.md`)

     Isolates strictly the byte-exact consensus verification (`Verify`)
     and prime-order batch verification (`BatchVerify`) rules for canonical
     56-byte `Decaf448` public keys and 112-byte Schnorr signatures over
     counter-mode tagged SHA-256, keeping signing heuristics out of consensus.
     - Commit snapshot: https://github.com/BP-WG/bips/blob/70632ea8f9050396e3f058d5c12528e4a9be995c/bip-schnorr448sf.md
     - Tracking branch: https://github.com/BP-WG/bips/blob/f0a434df688dda169b894e5f37ddb7bd65920ae7/bip-schnorr448sf.md

B. Existing Consensus-Layer Specification Included Unchanged (1 Complete BIP)

   * `BIP-54` — "Consensus Cleanup"
     (`bip-0054.md`)

     Existing consensus-cleanup specification activated atomically
     without modification alongside the `P2ST` stack (not a new BIP submission).
     - Upstream spec: https://github.com/bitcoin/bips/blob/c1adae92e056679a24d0849d46a9909e5f3cbf93/bip-0054.md

C. New Consensus-Layer Activation / Deployment Specification (1 Draft BIP)

   * `BIP-Golditree` — "Golditree: bundled soft-fork activation for hardening
     Bitcoin security"
     (`bip-golditree.md`)

     Binds `BIP-54`, `BIP-P2ST`, `BIP-LeafScript`, and
     `BIP-Schnorr448SF` into a single atomic `BIP-8` height-based MASF
     deployment (`name = "golditree"`, `"!golditree"`, `bit = 3`, `95%`
     threshold over 13 periods, `lockinontimeout = false`, deterministic
     `minimum_activation_height = startheight + 52,416`) and documents all
     cross-specification boundary invariants.
     - Commit snapshot: https://github.com/BP-WG/bips/blob/70632ea8f9050396e3f058d5c12528e4a9be995c/bip-golditree.md
     - Tracking branch: https://github.com/BP-WG/bips/blob/f0a434df688dda169b894e5f37ddb7bd65920ae7/bip-golditree.md

D. New Non-Consensus Application / Wallet-Layer Specifications (2 Draft BIPs)
   Decoupled from consensus so full-node validation stays minimal and wallets,
   hardware signers, and higher-level protocols can adopt or iterate freely:

   * `BIP-Schnorr448Util` — "Schnorr Signatures for Decaf448: keys and signing"
     (`bip-schnorr448util.md`)

     Standardizes unbiased 56-byte secret scalar generation (no bit
     clamping), bijective 56-byte public key derivation without parity negation,
     hedged deterministic nonce expansion (`"decaf448/schnorr/aux"` and
     `"decaf448/schnorr/nonce"`), fault-resistant self-verification, memory
     zeroization, and multiparty signing guidelines.
     - Commit snapshot: https://github.com/BP-WG/bips/blob/70632ea8f9050396e3f058d5c12528e4a9be995c/bip-schnorr448util.md
     - Tracking branch: https://github.com/BP-WG/bips/blob/f0a434df688dda169b894e5f37ddb7bd65920ae7/bip-schnorr448util.md

   * `BIP-P2STAddr` — "Baid64 address format for P2ST and v2+ outputs"
     (`bip-p2staddr.md`)

     Replaces `BIP-350` Bech32m for SegWit v2–v16 outputs with compact,
     native RFC-3986 URIs (`bc:`, `bc+test:`, `bc+signet:`, `bc+regtest:`) using
     unpadded URI- and POSIX-shell-safe Base64 (`A-Z`, `a-z`, `0-9`, `_`, `~`),
     mandatory `8-7-7-7-7-7-7` hyphen chunking for visual anti-poisoning
     verification (59 chars canonical URI vs. 70 chars `bitcoin:bc1z...`), and a
     32-bit HRI-keyed SHA-256 checksum, matching uppercase Bech32m QR sizes at
     EC-M/EC-Q while shrinking `BIP-321` payment QRs from V6 to V5.
     - Commit snapshot: https://github.com/BP-WG/bips/blob/70632ea8f9050396e3f058d5c12528e4a9be995c/bip-p2staddr.md
     - Tracking branch: https://github.com/BP-WG/bips/blob/f0a434df688dda169b894e5f37ddb7bd65920ae7/bip-p2staddr.md


## 4. Website, Reference Implementations, and Feedback Requested

To make the specifications easy to inspect alongside byte diagrams and rationale,
we have published https://golditree.org/ (pure semantic HTML/CSS, zero
JavaScript, zero cookies, zero trackers, CC-BY-4.0):

  * Overview, goals, assumptions & readiness:  https://golditree.org/
  * P2ST vs. P2TR/P2MR & BIP-54 architecture:  https://golditree.org/architecture.html
  * P2ST structure, Baid64 vs. Bech32m & QRs:  https://golditree.org/p2st.html
  * Decaf448 & LeafScript policy explorer:     https://golditree.org/cryptography.html
  * Two-stage BIP-8 roadmap & technical FAQ:   https://golditree.org/roadmap.html
  * Complete BIP directory & SHA-256 domains:  https://golditree.org/standards.html

Reference code and test vectors are available today at:
  * Schnorr448 & conformance suite (Zig, C, Rust, Swift, Kotlin, Python, JS):
    https://github.com/BP-WG/schnorr448
  * RFC 9496 `decaf448` group implementation:
    https://github.com/cyphernet-labs/decaf448.zig
  * `Baid64` encoding reference library:
    https://github.com/UBIDECO/rust-baid64

Multi-client node implementations, a dedicated Golditree testnet and Testnet4
trial, Electrum/desktop/mobile wallet support, and hardware-signer firmware are
actively underway (stewarded by LNP/BP Labs, Institute of Distributed and
Cognitive Systems, Switzerland, with sponsorship from Pandora Prime Inc.).

We welcome review and critique on the mailing list (as well as line-level review
in https://github.com/BP-WG/bips/pull/1), particularly on:
  1. The modular 6-BIP split between `P2ST`, `LeafScript`, `Schnorr448SF`,
     `Golditree` activation, and the two non-consensus wallet standards;
  2. `BIP-P2ST` pre-decode size bounds (`10,000` B / `520` B) and the 64-level
     (`2,048` B) Merkle path limit;
  3. `BIP-LeafScript` opcode range (`0xE8`–`0xEA`) and the `100`-unit sigops
     budget weight for `Decaf448` checks across diverse hardware;
  4. `BIP-Schnorr448SF` / `BIP-Schnorr448Util` domain-separation tags, counter
     expansion, and test vectors;
  5. `BIP-P2STAddr` (`Baid64` `bc:` URI chunking and checksum) ergonomics; and
  6. `BIP-Golditree` deployment parameters (bundling `BIP-54`, bit `3`, `95%`
     threshold, `lockinontimeout = false`, and the deterministic 26-period
     activation offset).

-------------------------

