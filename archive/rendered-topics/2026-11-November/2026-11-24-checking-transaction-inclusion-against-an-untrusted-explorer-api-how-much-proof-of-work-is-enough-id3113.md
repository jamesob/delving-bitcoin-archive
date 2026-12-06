# Checking transaction inclusion against an untrusted explorer API: how much proof of work is enough?

devdavidejesus | 2026-11-24 02:04:40 UTC | #1

Disclosure: I maintain btc-toolkit, a small stdlib-only Python CLI. This question comes from designing its `verify` command. I'm looking for design feedback, not users.

**Setup.** The tool has no node and no header chain. It queries an Esplora/Mempool API for four things: transaction status, the raw transaction, the Merkle proof, and the block header. It trusts none of them. It checks that:

1. The raw transaction hashes to the claimed txid (a transaction whose non-witness serialization is exactly 64 bytes is rejected).
2. The Merkle branch folds to a root (any node pair that could also be parsed as a 64-byte transaction is rejected, addressing CVE-2017-12842).
3. The 80-byte header commits to that root and hashes to the claimed block hash.
4. The header hash is below the target encoded by its `bits`, and that target is within the network's PoW limit.

What remains is the cost of forging a single header that meets its own target. The verdict ignores everything the API claims about height or timestamp, since a forger can choose those. Today, a mainnet header with difficulty ≥ 50 T is reported as "verified." That represents roughly 2^77.5 hashes, or about 38% of the expected work for a block at recent difficulty (~133 T in October 2026). Anything below that is reported as "consistent, weak work," rather than "verified."

The docs spell out what this does not prove: the block's height or that it belongs to the most-work chain.

**Questions**

1. **Fixed threshold.** A constant ages in both directions. As difficulty rises, it represents a smaller fraction of a real block's work; meanwhile, it labels genuine older blocks as weak. Is there a better anchor that still relies on nothing the API claims? One option would be a hardcoded (height, minimum difficulty) table updated with each release, at the cost of trusting the release.
2. **Descendant headers.** Fetching the next k headers and checking that each commits to the previous header's hash multiplies the forger's cost by roughly k, at little bandwidth cost. Is cumulative work over a short linked suffix the right metric? Is there a principled choice of k for verifying a payment claimed to be confirmed? The API could still serve a privately mined chain, so this raises the cost of forgery but proves nothing about consensus.
3. **Anything missing?** Are there other cases this verifier should reject, beyond the 64-byte ambiguity? The "Pragmatic definition of consensus for light clients" thread argues that SPV clients should halt on anomalies such as difficulty drops and time lags. With only a single header, there's little to compare against. Would checking the timestamp against the verifier's own clock be worthwhile, or would it be more misleading than useful without the previous 11 headers?

Code for reference: `btc_toolkit/verify.py`

https://github.com/devdavidejesus/btc-toolkit

Thanks for any pointers, including "this is already solved, see X".

-------------------------

liamjackson | 2026-12-02 21:34:56 UTC | #2

Cumulative work over a linked suffix is the better metric, but don’t choose k by header count alone. Set a work budget (for example, a fixed 2^80-hash floor, optionally scaled by a hardcoded difficulty table) and fetch enough descendants to exceed it; that adapts without trusting claimed height. Report it as a forgery-cost statement, not consensus. A far-future timestamp rejection against the local clock is a cheap sanity check, but a lone header cannot support MTP or retarget checks, so avoid presenting it as chain validation.

-------------------------

devdavidejesus | 2026-12-06 03:46:21 UTC | #3

```
Already in place:
- The `verify` verdict ignores the height and timestamp the API claims.
- "Strong" is documented as a forgery cost (about 2^77.5 hashes for one header at ≥ 50 T), not consensus validation.

Planned improvements:
- Replace the single-header threshold with a work budget: walk descendant headers linked to the inclusion block, each meeting its own target, until cumulative work reaches the budget (a 2^80 floor is the inclusion block plus one or two descendants at recent difficulty). The walk is capped; if the cap or the tip comes first, the verdict stays "weak" and reports the work found.
- Phrase the verdict as "forging this takes about 2^N hashes of expected work".
- Reject headers timestamped more than two hours ahead of the local clock, as a sanity check only.

Open question: fixed 2^80 floor, or scaled from a difficulty table hardcoded at release time?
```

-------------------------

