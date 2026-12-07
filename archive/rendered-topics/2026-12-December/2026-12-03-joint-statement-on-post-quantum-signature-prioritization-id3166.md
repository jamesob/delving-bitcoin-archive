# Joint statement on post-quantum signature prioritization

sipa | 2026-12-03 21:33:16 UTC | #1

We are making the availability of post-quantum signatures in Bitcoin our top priority.

Work on this has been going on for some time: there are draft BIPs for post-quantum signatures, and upgrade paths have been discussed extensively, giving us a solid foundation from which to advance quickly.

Recent events, including the discoveries referred to by the US government on December 2nd, raise the priority of this work and accelerate its timeline. We are not aware of any concrete attacks, and have no non-public information, but feel the time to act is now.

We intend to draft a set of proposals by the end of January 2027 for transacting safely on Bitcoin without relying solely on elliptic curve cryptography. They will include a post-quantum signature scheme, its integration into Bitcoin Script, and at least one new output type. These proposed changes will be reviewed in public and their adoption will depend on Bitcoin’s users like any other proposal.

We sign as individuals and do not speak for any organizations or projects.

[Antoine Poinsot](https://twitter.com/darosior/status/2128599016791261399) (@AntoineP)\
Cory Fields (@theuni)\
Greg Sanders (@instagibbs)\
Jonas Nick (@jonasnick)\
[Matt Corallo](https://twitter.com/TheBlueMatt/status/2128598941738709310) (@MattCorallo)\
[Michael Ford](https://twitter.com/fanquake/status/2128599899331563738) (@fanquake)\
[Murch](https://twitter.com/murchandamus/status/2128599459823259731) (@Murch)\
Pieter Wuille (@sipa)\
Tim Ruffing (@real-or-random)

-------------------------

0xJackYe | 2026-12-03 23:58:16 UTC | #2

We also need to regard the speed of decrypting by AI and the speed of Bitcoin Network escalation, which one will be faster?

-------------------------

liamjackson | 2026-12-05 01:23:30 UTC | #3

AI isn't really the decryption risk being discussed here; the relevant threat is a quantum computer breaking elliptic-curve signatures. Comparing their speeds is therefore not straightforward: quantum progress is uncertain, while Bitcoin consensus changes usually take years of proposal, review and adoption. That mismatch is exactly why drafting post-quantum proposals early makes sense, even without a known concrete attack. It buys time for public review rather than assuming the network can react overnight.

-------------------------

furihresicherheit | 2026-12-05 23:22:33 UTC | #4

Bruce Schneier, Filippo Valsorda and others hint at P-256 ECC being "broken" - possibly by a classical n^1/3 approach. If that's the case the relevant threat is not an ECC-breaking quantum computer leaving the realms of fiction. PQC also addresses it but becomes much more urgent.

-------------------------

menkaur | 2026-12-05 23:35:14 UTC | #5

I would love to take part in this. Do I just do my own thing and post about it, or is there some sort of coordination?

-------------------------

fairsayan | 2026-12-06 22:39:38 UTC | #6

Thanks for making this a priority. I run a small tech business and would be glad to help connect developers with independent reviewers and potential funders. I can put some time into scoping a specific piece of work with the people already working on it, then help find the right reviewers or funding if needed. Is there one piece of work where that kind of help would make a difference? If there’s already a thread or issue for it, I’d appreciate a pointer.

-------------------------

GianIac | 2026-12-06 22:44:37 UTC | #7

Given the recent developments and reports suggesting that P-256 may already have been broken, shouldn't we also consider the possibility that secp256k1 is already vulnerable?

If an entity already possesses a practical attack against ECDLP, a conventional post-quantum migration timeline might be insufficient.

Is there an emergency mitigation strategy for this scenario?

-------------------------

fairsayan | 2026-12-07 08:53:49 UTC | #8

Your question made me wonder how a holder could prove prior control if someone else could already derive the same private key. There’s a new Delving thread on [confidential pre-quantum commitments (PQOP)](https://delvingbitcoin.org/t/pqop-preserving-historical-bitcoin-ownership-through-confidential-pre-quantum-commitments/3306?utm_source=chatgpt.com) that looks at exactly that part of the problem.

The idea is to let holders commit in advance to a post-quantum recovery key for specific coins, without moving them. If Bitcoin later adopted a recovery rule that recognized those commitments, someone who obtained the old private key afterwards couldn’t use it alone to redirect the coins. That still leaves the emergency trigger and the fate of unregistered coins open, but it seems like one piece we could prepare ahead of time.

-------------------------

