# QSAVE No burn, Quantum Migration Proposal, Quantum Secure Asset Verification & Escrow (QSAVE)

JamesT | 2026-12-12 21:27:18 UTC | #1

QSAVE is an in-place upgrade to Bitcoin Core that protects Bitcoin against quantum computers (and now potentially AI) without requiring an initial migration. It buys time for an orderly migration to post-quantum addresses and resolves the Satoshi coin problem by holding those coins in trust.

This is the first code release of QSAVE: four draft BIPs, with code. I hope it answers many of the issues raised with my original proposal released on bitcoindev, especially by adding decentralization to the recovery holdings.

**The problem**
Quantum computers may break Bitcoin's signature scheme faster than we originally thought. There are three problems to solve:

1\. The transition to post-quantum signatures.

2\. The transition time problem: notifying people of the break, and the block time to migrate them.

3\. The Satoshi coin problem: what do we do with coins that do not migrate because their owners are not available to migrate them?

**Our solution**
QSAVE proposes to solve all three with a node upgrade that introduces two-factor authentication. It provides code for a zk-STARK proof that you own the seed behind a given address, and an SLH-DSA (FIPS 205, the standardized form of SPHINCS+) post-quantum signature.

After activation, every spend of an existing output carries a second proof of ownership beside its ordinary signature. There are two kinds. An owner who registered in advance, with one record on the chain, adds an SLH-DSA-SHA2-128s signature (FIPS 205) of about 8 KB. An owner who prepared nothing, with a wallet built on a BIP 39 seed, adds a zero-knowledge proof that the wallet seed behind the address is in the spender's hands. That proof is 272 KB to 283 KB and travels as witness data in a proof transaction paired with the spend.

A spend with the ordinary signature alone is valid in one form: a transfer of the whole coin to a protective-recovery output. The owner releases it from there with either proof. Where the owner has neither, as with the early pay-to-public-key outputs, a pool of keyholders releases it on evidence of ownership after a delay, and a veto holder can pause the release. Every signature stays valid, and no spend has a deadline. Activation is by version bits with the BIP 9 state machine, with lock-in at fixed heights, and deployment fails if the threshold is missed.

QSAVE leaves Bitcoin's long-term post-quantum signature choice to other proposals, but this implementation uses SLH-DSA for the second signature, and it appears to be a leading contender for eventual adoption.

The reference code includes a verifier for SLH-DSA as standardized in FIPS 205, covering all six SHA-2 parameter sets and tested against the NIST vectors. It runs in a node on a test network and is licensed under MIT. Anyone working on a post-quantum signature for Bitcoin, in BIP 360's script leaves or elsewhere, is welcome to use it or to check their own implementation against it. QSAVE fixes one parameter set for its own second signature.

So far, review of the verifier is internal. An outside cryptographer's review is still to come

**Four draft BIPs**

1\. [Quantum Secure Asset Verification & Endowment](https://github.com/QSAVE/bitcoin-qsave/blob/78962ca87716df0a60a6b02f960213566e400132/doc/qsave/bips/bip-qsave-conditional-spending.mediawiki): the consensus rule for every spent input, the witness carrier, activation, and the table of 25 coin types.

2\. [Protective-Recovery Outputs and Claim Release](https://github.com/QSAVE/bitcoin-qsave/blob/78962ca87716df0a60a6b02f960213566e400132/doc/qsave/bips/bip-qsave-protective-recovery.mediawiki): the recovery output, the transfer into it, release by the owner and release by the keyholders.

3\. [QSAVE Seed-Derivation Automatic Second Factor](https://github.com/QSAVE/bitcoin-qsave/blob/78962ca87716df0a60a6b02f960213566e400132/doc/qsave/bips/bip-qsave-seed-derivation-factor.mediawiki): the zero-knowledge proof that a seed generated an address, including its parameters and security argument.

4\. [Quantum Watermarks and Automatic-Factor Registry](https://github.com/QSAVE/bitcoin-qsave/blob/78962ca87716df0a60a6b02f960213566e400132/doc/qsave/bips/bip-qsave-watermarks.mediawiki): the registration records and the registry of second-factor types. An application-layer draft.

**The code and its known issues**
The [code](https://github.com/QSAVE/bitcoin-qsave) is on the branch \`qsave\`. It is a Bitcoin Core branch. It runs on regtest, and it refuses to load a QSAVE profile on mainnet, testnet3, testnet4 and the default signet. A command-line test wallet performs every action of the fork. The last full run of the functional list ran 358 tests: 339 passed, 19 were skipped, and none failed. 214 unit test suites pass.

The measured costs, as medians on an 18-core desktop: 70 ms to make the SLH-DSA signature and 0.06 ms to check it; 32 to 34 seconds to make a seed proof for P2WPKH, P2PKH and P2SH-P2WPKH, and 69 seconds for a Taproot key path; about 16 ms to check a seed proof, 19 for Taproot. The cost table allows eight seed proofs per block, or four for Taproot, and a block holds about 404 payments with a registered key.

Against a classical forger the seed proof's security level is at least 100 bits, proven without relying on conjectures, with SHA-256 modeled as a random oracle. Against a forger with a quantum computer, the generic figure is about 2^50 to 2^51 coherent evaluations, and searching for a seed that matches a 160-bit address hash needs about 2^80 tries. A measurement of more queries, toward 200 bits against a classical forger, is to follow.

AI models have reviewed the code in three rounds: four models on 9 December, two on the published commit on 10 and 11 December, and two on its cryptography and on the drafts against the code on 11 and 12 December. Will Reid independently reviewed the published commit on 11 and 12 December, and checked each of his findings against the code before publication. The reviewers read the code and ran tests against it. None found a way to send a coin anywhere but recovery with the classical key alone, except for the pay-to-anchor output, which spends with no second proof by design so that fee bumping works. [AUDITS.md](https://github.com/QSAVE/bitcoin-qsave/blob/78962ca87716df0a60a6b02f960213566e400132/doc/qsave/AUDITS.md) summarises every review and what became of each finding. An audit by an outside security firm is still to come.

The reviews found defects, and they are open in the published code. [KNOWN_ISSUES.md](https://github.com/QSAVE/bitcoin-qsave/blob/78962ca87716df0a60a6b02f960213566e400132/KNOWN_ISSUES.md) lists them, and security reports go to support@qkey.co. Two matter most:

\- A coin can enter recovery in a form that no release can name. A Taproot script-path spend with a leaf above 100,000 bytes does it, and so does an output of witness version 2 to 16, which anyone can move with no key.

\- The fee limit of a transfer to recovery grows with the transaction's weight, which the mover chooses. Under the test settings a holder of the classical key can turn up to 100,000 satoshis of one coin into miner fee.

The first of these touches other work here. The published code places witness versions 2 to 16 under the rule, and a later soft fork that defines one of them would need that changed first. The fix is to leave those versions exactly as Bitcoin has them today. It is decided and still to build, as is the fix for the fee limit.

**What is covered**
The code covers 25 coin types. The owner spends the six main ones directly today (P2PKH, P2WPKH, P2SH-P2WPKH, Taproot key path, and plain multisignature in P2SH and P2WSH with a registered key for each signer) and four more partly. The rest go via recovery: the owner sends the coin there and claims it. A rule that gives every script a direct spend exists as a prototype with faults still to fix, and it is held back from this release. I expect it to be ready in the next few days.

Lightning channels stop running under the rule with today's Lightning software, because a commitment transaction signed in the old way carries no second proof. Every channel coin keeps a valid route out: partners close first, register their funding keys, or sign in advance a transfer of the channel to recovery. Keeping channels open requires changes to the Lightning protocol, and I have a proposal drafted for Lightning developers that I will send out shortly.

**What I am asking for**
Review the rule and the drafts. I most want other eyes on the keyholders' power to release a coin on evidence, the paired proof transaction and how it relays and is mined, the soundness argument of the seed proof, and the treatment of Lightning. What have I missed?

**What is still to decide**

* The activation bit, threshold and heights, and the height at which advance registration ends. They will be set after hardware wallet makers, exchanges and Lightning developers have answered in writing how long they need.
* The keyholders' numbers, thresholds, delays and fee limits, and the standard of evidence they apply.
* The keyholders' signature parameter set.
* The block cost of a Taproot seed proof, which is charged at twice the others today.
* The record format, which will change before any public network, to hide the wallet's account and address numbers.

The source code is open source, copyright © 2026 QKey Co., and licensed under the MIT License. QKey has a patent application that covers the system, published as US 2026-0330454 A1. The patent license is free for an implementation of the complete system, and its terms are in the file [PATENTS](https://github.com/QSAVE/bitcoin-qsave/blob/78962ca87716df0a60a6b02f960213566e400132/PATENTS) in the repository.

Please comment and report issues

James Tagg

-------------------------

Danblitz | 2026-12-12 21:36:34 UTC | #2

[quote="JamesT, post:1, topic:3607"]
Against a classical forger the seed proof’s security level is at least 100 bits, proven without relying on conjectures, with SHA-256 modeled as a random oracle. Against a forger with a quantum computer, the generic figure is about 2^50 to 2^51 coherent evaluations, and searching for a seed that matches a 160-bit address hash needs about 2^80 tries. A measurement of more queries, toward 200 bits against a classical forger, is to follow.

[/quote]

I don't get it, isn't this weak?

Doesn't the idea of a second factor verification sounds good?

-------------------------

JamesT | 2026-12-13 00:28:08 UTC | #3

No because it cannot be broken by a quantum computer. It’s only susceptible to Grover’s. This is quite hard and could easily be increased.

-------------------------

