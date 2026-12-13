# Draft BIP: SegWit v3 512-bit Curve Upgrade — "The Big Beautiful Curve" (Finney-512)

shocknet_justin | 2026-12-12 03:31:03 UTC | #1

Hi all,

I've drafted a minimal, curve-upgrade-only BIP — nicknamed "The Big Beautiful Curve" — to start a concrete negotiation around raising Bitcoin's classical elliptic-curve bit security without dragging post-quantum signatures, new script languages, or MAST into the same fork.

Draft:  [ https://github.com/shocknet-justin/bips/blob/75ce6a215577019034d72c324125c4cd6c59f977/bip-big-beautiful-curve.md](https://github.com/shocknet-justin/bips/blob/a7bc59d17182d2b4fb450a7a813823ad0e5b434a/bip-big-beautiful-curve.md)
Code:   https://github.com/shocknet-justin/bips/tree/bip-big-beautiful-curve/bip-big-beautiful-curve
Curve:  https://github.com/Roasbeef/finneycurves/blob/41a059df945280752bc9578a394bfcdfa5e3d534/docs/wiki/curves/secp512k1-candidate.md

## Motivation

Recent rumors (summarized by John D. Cook \[1\]) point to an unpublished classical DLP attack cutting N-bit curves from N/2 to N/3 bits (\~85 bits for secp256k1). No public algorithm exists, and this draft does not assume one does.

Still, if Bitcoin ever wants a hedge against classical bit-security erosion, it shouldn't be held hostage by a multi-year debate over post-quantum schemes. One concern, one small diff, argued on its own merits. Quantum resistance belongs in a separate BIP.

## What the draft specifies

* Curve: Finney-512 (y^2 = x^3 + 7 over p = 2^512 - 314258493, cofactor 1, GLV endomorphism, embedding degree n - 1), the 512-bit candidate from Olaoluwa Osuntokun's (@roasbeef ) finneycurves repo. Under N/3 scaling, 512 bits keeps \~170 bits of security; 384 bits lands at 128 with zero margin. Note: Finney-512 is an unfinalized candidate with no outside cryptographic review yet. Under hypothetical N/4 scaling, 512 bits would retain 128 bits of security while 384 bits would fall to 96. This is a design margin, not a prediction about future cryptanalysis.
* Output: One native SegWit v3 32-byte script-hash output (bc1r..., 62 chars), leaving v2 untouched for BIP 360. A single-key spend is `<64-byte pubkey> OP_CHECKSIG` (197 witness bytes, 361 WU).
* Scripting: Reuses BIP 342 Tapscript (CLTV, CSV, OP_CHECKSIGADD, MINIMALIF, OP_SUCCESSx) with 64-byte keys and 128-byte Schnorr sigs. 32-, 33-, and 65-byte keys fail execution so nobody accidentally pastes a secp256k1 key into an anyone-can-spend trap.
* Hashes: Reuses BIP 341's SHA-256 SigMsg unchanged (reference.py matches all 7 BIP 341 wallet test vectors). SHA-512 is confined to Schnorr nonces/challenges. Tags use `Finney512/`.
* **Cost:** On an AMD Ryzen 9 7945HX (Linux x86_64), unoptimized pure-Go Finney-512 verify + pubkey parse takes 157.2 µs vs 26.9 µs for C/asm libsecp256k1 (5.8× in these implementations). The BIP 342 initial budget allowance remains +50, with a charge of 190 per non-empty signature check (\~21,050 checks/block maximum, \~3.31 s single-threaded at the measured Go verification rate). Ordinary scripts contribute ≥194 witness bytes per distinct key+signature pair.

## Where to attack this

1. Minimalism & scope: The curve parameters themselves are a placeholder pending outside review — the point of this draft is the smallest possible consensus diff to wire a 512-bit curve into Bitcoin once locked. What here can still be cut without breaking timelocks, HTLCs, and Lightning?
2. Independence vs BIP 360: This uses SegWit v3 so a classical curve upgrade isn't coupled to a quantum-motivated proposal (BIP 360 / v2). If you think it belongs as a key type inside BIP 360 instead, make the case.
3. Consensus footguns: Anything broken in the BIP 342 Tapscript reuse, the BIP 341 SigMsg reuse, rejecting 32/33/65-byte keys, or the 190 sigop budget?

Tear it apart.

Justin

\[1\] https://www.johndcook.com/blog/2026/12/05/dlp-attack/

**Edit (v0.4.0):** Corrected the signature validation budget to retain BIP 342's +50 initial allowance, clarified benchmark assumptions, and expanded the rationale around curve size, Lightning and BIP 360.

-------------------------

deuteragenie | 2026-12-11 19:16:27 UTC | #2

This message https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/154 has a starting list of tests/criteria against which any potential new curve could be tested. https://safecurves.cr.yp.to/ has a number of criteria that also should be considered.

-------------------------

shocknet_justin | 2026-12-12 16:01:13 UTC | #3

![image|685x500](upload://eIgzj5qjJ2gpFW7nsr61MG3nrED.jpeg)

-------------------------

