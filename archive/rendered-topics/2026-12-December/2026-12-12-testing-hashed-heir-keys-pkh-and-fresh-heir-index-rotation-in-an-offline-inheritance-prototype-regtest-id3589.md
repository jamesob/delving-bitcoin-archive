# Testing hashed heir keys (pkh()) and fresh heir-index rotation in an offline inheritance prototype (regtest)

btcguardianshq | 2026-12-12 13:10:31 UTC | #1

Hi everyone - new here with a few ideas, I'm building an unaudited, offline-first Bitcoin inheritance prototype (BTCGuardiansHQ, regtest/Signet only) designed to run on Tails, building alongside prior art like Liana's decaying-timelock descriptors and referencing draft BIP-362's public-key exposure framing (\`duncan0k\`).

One practical detail I've been testing is keeping the heir's raw public key off chain during routine owner refreshes:

\- Policy: \`wsh(or_d(pk(OWNER),and_v(v:pkh(HEIR),older(N))))\`

\- On each owner refresh, both owner and heir keys rotate to a fresh derivation index (\`/0/I\` -> \`/0/I+1\`).

\- In an isolated Bitcoin Core \`v32.1.0\` regtest run (25 checks), Core's miniscript compiler derives the identical addresses, the owner refresh transaction reveals \`HASH160(HEIR)\` rather than the raw 33-byte heir pubkey, early heir spends fail (\`non-BIP68-final\`), and an old heir key cannot spend a refreshed vault (\`OP_EQUALVERIFY\`).

\*\*Honest limits:\*\* This is not "quantum-proof" and has no post-quantum signatures. The owner's raw key is still revealed on refresh, the heir's raw key is revealed when the heir spends, and watch-only xpubs/descriptors still need to stay private due to BIP-32 non-hardened derivation (a caveat kindly flagged in a Bitcoin Stack Exchange review). Strictly an unaudited prototype for regtest/Signet testing.

I'd welcome critique on any script, derivation, or exposure edge cases I may have missed:

https://github.com/Ashworth78/btcguardianshq/pull/34

-------------------------

