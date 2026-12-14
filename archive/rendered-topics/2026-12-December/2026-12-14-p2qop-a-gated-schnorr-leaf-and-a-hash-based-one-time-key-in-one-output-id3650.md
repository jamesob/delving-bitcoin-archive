# P2QOP: a gated Schnorr leaf and a hash-based one-time key in one output

Connoravila1 | 2026-12-14 04:28:52 UTC | #1

Much of the disagreement in [Antoine's thread](https://delvingbitcoin.org/t/3338) and [the Tripwire thread](https://delvingbitcoin.org/t/3485) comes down to one question: can a secp256k1 leaf sit in a new output type without becoming something we later have to switch off? The argument against is that public keys leak, through xpubs, cosigners, watch-only wallets and reuse, and an unspent leaf whose key has leaked is a coin anyone with a working attack can take. We think that part can be fixed, and QOP is the design built around the fix.

QOP (Quantum Occluded Pair) adds one output type, P2QOP, on witness version 3 as a placeholder. Its 32-byte program commits to two keys:

* **E**, an ordinary secp256k1 Schnorr key for everyday spends. Its public key is recovered from the signature, following [starius's proposal](https://delvingbitcoin.org/t/2603), so the witness carries only the signature. Its leaf also commits to a 16-byte secret, the gate, derived from W's seed. Spending through E takes both, so a leaked public key can't spend a coin at rest: after a break the attacker still needs the gate, a 2^128 search, 2^64 with Grover. An E spend shows the gate, so a wallet retires an address once it has spent through E.
* **W**, hash-based one-time keys, WOTS+C at 128 bits, which don't depend on any curve. A default address holds four in a small tree: three for ordinary spends and a certificate key described below.

Neither key is on chain until it's used, and a spend through one shows only a hash of the other.

For a holder, that means moving coins once, whenever they like, and spending through E as they do today. If secp256k1 breaks, wallets stop using E and spend through W. Coins at an address that has never spent through E don't have to move first, nothing is switched off, and there's no deadline in consensus. Anyone who'd rather not wait can spend through W from the start.

| Spend | vB |
|----|----|
| Taproot key path, for comparison | 57.50 |
| E | 66.00 |
| W, default address | 126.25 |
| Each further coin at the same address, through E or W | 41.75 |
| Dated key, once per address, for a wallet restored after a break | 375.25 |

The QOP figures were measured on regtest with our Bitcoin Core branch.

**Switching E off.** QOP has no Tripwire or switch-off rule. A coin at rest behind the gate can't be spent through E with a leaked public key alone. An E spend waiting for a block, and coins paid to an address that has already spent through E, are exposed like any visible key, and wallets retire such addresses. Every default address also holds W, and a coin that arrives after its ordinary W keys are used leaves through a dated key, so a later soft fork disabling E would leave every coin spendable through W.

The nearest alternative, a hardened P2MR tree with a Schnorr leaf beside a hash-based one, is open once its key has leaked and the hash-based leaf is spent, since that spend shows the sibling hash the Schnorr leaf's control block needs. Closing that takes a secret salt node, which by our count makes a Schnorr spend 82.75 vB against E's 66.

**State.** W signs statefully: the signing device keeps a note of which one-time keys it has used, as SHRINCS's stateful path does. The backup is stateless: the seed is all a holder keeps, and losing the device and its note loses nothing. A restored wallet never signs with its old one-time keys. It moves each address's coins once, through E before a break (66 vB), or through a dated key after one.

Each address's certificate key vouches for era keys, and each era key for a calendar of day keys. A wallet signs with a day key only during its day, and a consensus rule lets the key spend only coins created at least 100 blocks before that day began, which bounds what a second signature could take and gives dated spends coinbase-style maturity against reorgs. It restricts only what the owner's own day key can spend, and marks no coin. A restored wallet signs only at days after its restore, so as long as it has the date right to within a day, nothing the lost device signed and nothing a server hides can make a key sign twice. 

The date is the one thing a restore takes from its sources: it reads it from the newest block it can find and checks it against its clock, or takes it from its host if it has no clock. The spend is 375.25 vB once per address, then back to 126.25. The first one at an address builds about 134 million hashes of key tree, and we haven't yet timed that on a hardware wallet; that's next. SHRINCS's stateless signature is 5,777 bytes in the draft and 2,761 for the smallest reported this month, and a SHRINCS wallet that has lost its state pays that on every spend from then on. A small exhaustive model of the restore rules is in the repository: with the date right, and devices restored together given different numbers, it finds no key that signs twice, and removing any one rule gives the counterexample that rule is there for.

**Several coins at one address.** A one-time key can't sign once per input, so QOP adds hash type 0x04, which signs one message for the whole transaction; each later input from the same program carries the single byte 0x04. It works for E too. In mainnet blocks 979,098 to 979,997, 21.5% of inputs spent the same scriptPubKey as an earlier input in their transaction. On that traffic an all-P2QOP chain spending through E would use about 3.4% more block space than an all-Taproot one, against 8.7% without followers.

**Signing devices.** Consensus fixes W's randomness and the wallet uses the smallest valid counter, so a W signature is fully determined by the key and the message, and a host can check it. Firmware has no free bits in it to leak a seed through, the problem I raised for SHRINCS's randomizer [in Antoine's thread](https://delvingbitcoin.org/t/3338/206). E is ordinary Schnorr and still needs the usual anti-exfil protocol.

**Scripts.** Post-quantum multisig and Lightning use one opcode, OP_CHECKSIGQOP. It has its own draft so it can be reviewed, or activated, separately, though we propose activating it with the output type. A 2-of-3 spend is 225 vB, and a channel commitment spending its 2-of-2 is 244.25 vB.

**What it costs.**

* 8.5 vB per everyday spend over Taproot, about 3.4% more block space on current traffic.
* No xpubs, for E either: every address commits to a W key and gate that can't be derived from public data. Watch-only wallets and multisig coordinators work from address roots the device exports, which a host checks by having a second device export the same batch.
* W keeps state, and a key that signs two messages can be forged in about 2^29 hashes. One signing device holds the seed at a time; devices restored together take different device numbers. A software wallet that could be rolled back from a file or snapshot checks its own node before every W signature, which catches a rollback unless a signature it released is no longer visible. E keeps no state.
* After a break, a restore needs the date to within a day (the alternatives are the lost device's record, trusting the chain to show every past signature, or stateless signatures at 2.7–5.8 KB per spend).
* An E spend waiting for a block is exposed during a fast break, as any elliptic curve spend is.
* E can't join batch verification. Core doesn't batch today; against a batching node an E input costs 1.26 to 1.78 times a batched signature.
* W's fee bumps rely on pay-to-anchor outputs and TRUC relay.
* The consensus change is a new output type with three leaf versions, a hash type, the dated form with its horizon rule, and an opcode.

**Credits.** Some of this was published first by others. Ethan Heilman [suggested](https://delvingbitcoin.org/t/1811/23) pairing a signature with a secret preimage per leaf, the idea behind the gate. conduition described a Schnorr leaf beside a hash-based leaf in one P2MR address in March, and found the fix to starius's key-recovery leaf that E uses. Javier Mateos's WOTS-Tree paper has trees of one-time keys with 128-bit nodes. Espresso Systems' PQSB sized a one-time signature to the confirmation window. billymcbip's [OP_CC](https://delvingbitcoin.org/t/2177) had later inputs from one scriptPubKey rely on the first input's signature a year ago, the same idea as our followers, and the address-reuse objection raised there applies to them; the spec's rationale gives our answer. Anthony Towns argued that elliptic curve keys in P2MR should be hardened. W is WOTS+C as Mikhail Kudinov and Jonas Nick analysed it for Bitcoin. The handbook's credits page lists the rest.

**What's there.** Three draft BIPs (consensus, the opcode, and wallets and PSBT), a Python reference, a Rust verifier written separately from the spec text, a Bitcoin Core branch of two commits on v32.1 with functional tests, test vectors, the security arguments, the restore model and the script behind every number.

Repository: https://github.com/AvilaLabs/qop
Bitcoin Core: https://github.com/AvilaLabs/bitcoin/tree/qop
Handbook: https://qop.avilalabs.org

Thank you,

Connor

-------------------------

Razor | 2026-12-14 09:37:34 UTC | #2

[quote="Connoravila1, post:1, topic:3650"]
**Several coins at one address.** A one-time key can’t sign once per input, so QOP adds hash type 0x04, which signs one message for the whole transaction; each later input from the same program carries the single byte 0x04. It works for E too. In mainnet blocks 979,098 to 979,997, 21.5% of inputs spent the same scriptPubKey as an earlier input in their transaction. On that traffic an all-P2QOP chain spending through E would use about 3.4% more block space than an all-Taproot one, against 8.7% without followers.
[/quote]

What if someone makes a transaction to a QOP address that was spent in a previous block? The WOTS+C key was already used to sign.

-------------------------

Connoravila1 | 2026-12-14 12:23:11 UTC | #3

The key that signed never signs again. A default address actually holds four W keys in a small tree, three ordinary ones plus a certificate key, and each W spend uses the next unused position. So a coin that shows up after a W spend just goes out through position 1, then 2.

There are also two routes that don't use a W key at all. Before a break, the late coin can go out through E. A W spend only reveals E's leaf hash, not P or the gate, so E is still unexposed and it costs 66 vB. After a break, once the ordinary positions are used up, it goes out through a day key under the certificate key, chosen by date.

The one cost is that after the first W spend the tree's 16-byte nodes are public, so a coin that sits there afterwards is held at about 2^128 classically and 2^64 with Grover, with no deadline. That's the same level as a SHRINCS key that has already signed, so wallets should move those coins along promptly rather than leaving them there.

Section 8 of the spec has the details, under "Small trees by default" and "Dated keys."

-------------------------

