# [Discussion] A pre-announced, opt-in chain split as the endgame for quantum-vulnerable legacy outputs

burmese | 2026-12-06 11:48:02 UTC | #1


```
Hi all,

I am not a protocol developer. [Optional: one line on your background, e.g. "I work in corporate finance/treasury."] I am writing from an economic-coordination perspective and would appreciate feedback on whether the framing below is worth formalizing.

Context

- The Dec 3 statement makes post-quantum (PQ) signatures a top priority, with BIP drafts targeted for the end of January 2027. BIP-360 (P2MR) is a draft and does not itself add PQ signatures.
- Opt-in migration for active coins seems broadly accepted. The unresolved question is the endgame for outputs that never migrate: roughly 1.7M BTC in P2PK outputs, plus several million BTC whose public keys are already exposed through address reuse or Taproot key paths.
- On a single chain, every option sacrifices a core property. A sunset/freeze (e.g. BIP-361) overrides owners' spending rights with no exit. Doing nothing (or rate-limiting, e.g. Hourglass) accepts that a future attacker may claim and sell those coins, which undermines scarcity and security.
- Matt Corallo has suggested the question may ultimately be settled by a fork in which one chain disables these coins and the other does not. This post asks whether that outcome should be planned in advance rather than left to arrive under time pressure.

Proposal: make the endgame a choice of chains, not a rule imposed on one chain

1. Phase 1 - soft fork, as currently planned: deploy a PQ output type and PQ signature scheme(s), fully opt-in. No change to existing outputs.
2. Phase 2 - pre-announced migration window: publish, together with the Phase 1 BIPs, a fixed flag height (e.g. N years after Phase 1 activation) and the rules that will apply after it. Custodians, exchanges, ETF issuers and individual holders get a planning horizon instead of an open-ended "someday".
3. Phase 3 - planned split at the flag height: a client is made available whose rules no longer accept legacy ECDSA/Schnorr spends from that height (the "PQ chain"). Nodes that do not upgrade continue the existing chain under unchanged rules. No output is altered on the legacy chain. Holders who migrated before the flag height hold spendable coins on both chains.
4. Strong two-way replay protection is mandatory, with clear guidance for exchanges and custodians on chain identification.
5. Emergency clause: if a practical break of secp256k1 is publicly demonstrated before the flag height, the same process can move the flag height forward, in the spirit of Satoshi's 2010 suggestion to "transition to a new hash function after a certain block number".

Why this may be preferable

- Property rights: no one's coins are taken. Owners who disagree keep the legacy chain exactly as it is. This removes the main objection to a sunset.
- Scarcity and security: the PQ chain does not carry an open-ended supply overhang from vulnerable outputs.
- Governance consistency: Bitcoin's final decision mechanism is users choosing which rules to run. A planned, opt-in exit uses that mechanism deliberately instead of risking a contested split later.
- Less disruption than 2017: by the flag height most active coins should already sit in PQ outputs, so the split mainly separates dormant outputs rather than dividing the active user base.
- Credibility today: a fixed, published endgame reduces uncertainty for long-horizon holders and custodians now, even if the flag height is years away.

Known costs and open questions

- Division of network effect and hashrate; security of the minority chain.
- Coordination of economic nodes, exchanges and ETF custodians on chain identification.
- Outputs that cannot move before the flag height (long timelocks, some vault, multisig or Lightning constructions): do they need a grace mechanism?
- Should the PQ chain offer a recovery path for HD-wallet owners (e.g. a ZK proof of seed possession, as discussed for BIP-361 Phase C)?
- Should the flag height be specified in the January package, or in a companion BIP?

I would especially value pushback from those who think a planned split is worse than a single-chain sunset.

References
- BIP-360: https://bips.dev/360/
- "A Post Quantum Migration Proposal" (bitcoindev): https://groups.google.com/g/bitcoindev/c/uEaf4bj07rE
- "A Third Option for Legacy Coins in a Post-Quantum Bitcoin": https://groups.google.com/g/bitcoin-dev-moderation/c/nedIwLRiFgI
- Satoshi, "Re: Hash() function not secure" (2010): https://satoshi.nakamotoinstitute.org/posts/bitcointalk/216/

Thanks,
burmese
```

-------------------------

fjahr | 2026-12-06 12:56:52 UTC | #2

[quote="burmese, post:1, topic:3265"]
`[Optional: one line on your background, e.g. "I work in corporate finance/treasury."]`

[/quote]

Could you at least have the decency to decide if you want to add a line on your background or not? There is already enough AI spam this weekend!

-------------------------

