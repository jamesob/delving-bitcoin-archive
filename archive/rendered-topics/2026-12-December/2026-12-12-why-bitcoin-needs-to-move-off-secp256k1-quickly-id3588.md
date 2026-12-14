# Why Bitcoin needs to move off secp256k1 quickly

real-or-random | 2026-12-12 12:33:21 UTC | #1

As a cryptographer who has worked in and around Bitcoin for over a decade, I am seriously concerned about the recently discovered attack on elliptic curves. This post explains why. (In cryptography, an "attack" is any method for breaking a scheme, such as computing a private key from a public key, whether or not it is feasible to carry out. Discovering a new attack thus does not by itself mean that anyone can break keys today.)

**TL;DR:** Two AI labs appear to have found a real weakness in elliptic-curve cryptography, the kind of cryptography Bitcoin's signatures (ECDSA and Schnorr) are built on. We really don't know how bad it is, but we can assume that it needs no quantum computer. My main point is that a very bad attack is well within the realm of possibility, and that a decision which assumes the attack is mild ignores an outcome that would be catastrophic. The attack could be worse than popular estimates suggest, it could get worse soon, and the cost of breaking keys need not scale with the number of keys. That's why moving off secp256k1 quickly has to be Bitcoin's top priority.

I also address five claims that keep coming up: that this is NSA FUD; that it is about quantum computers and therefore still far away; that breaking a key costs a fixed amount *per key*, so that only large addresses are at risk; that coins are safe if their public keys are hidden behind hashes; and that secp256k1 is safe because no official statement names it.

## What happened

- **October:** An unreleased Anthropic model finds a way to attack elliptic-curve cryptography; OpenAI finds similar results shortly after. Both labs inform the US government.[^nyt]
- **Dec 2:** The NSA advises operators of national security systems to "immediately accelerate" the move to post-quantum cryptography, citing discoveries by AI companies that "impact the security of some cryptographic systems currently in use."[^2] Its accompanying advisory asks operators to flag every elliptic curve except the two largest NIST curves (P-384 and P-521).[^3] The same day, the labs brief a few dozen people from tech companies and government agencies, and eight companies, including Google, Apple, Microsoft, Amazon and Cloudflare, publicly back a fast migration.[^4]
- **Dec 3:** Google announces that Chrome will stop trusting certificate authorities that use the 256-bit curve P-256 as of March 15, 2027.[^5] Cloudflare moves its "fully post-quantum" deadline forward by two years, to 2027.[^cloudflare]
- **Dec 4:** Microsoft sets the same date for Edge.[^edge]
- **Dec 5:** Anthropic and OpenAI confirm publicly that they found weaknesses in some of the cryptography that protects the internet.[^8]
- **Dec 7 and 9:** The New York Times reports that the weakness is in elliptic-curve cryptography, and that the labs estimate an attack would cost "hundreds of millions to billions of dollars."[^nyt]

## Is there really a weakness?

We can't be certain, and we are unlikely to become certain before we have to decide. What matters for the decision is whether it is **plausible** that the attack is real, and it is. The NSA is not the only source of the claim: Anthropic and OpenAI, competitors who found their results independently, confirmed the weaknesses in a joint statement, and Google and Cloudflare took steps that are costly for them. All of them could be mistaken or misled. But it is entirely plausible that they are not, and a conservative decision has to assume the plausible bad case.

The leaked details point to elliptic curves of the size Bitcoin uses: the NYT's sources say it's an attack on elliptic curves, and Bruce Schneier says he heard from a reliable source that P-256 is broken.[^10] The official NSA advisory, which is addressed to operators of national security systems, asks them to flag all elliptic curves except P-384 and P-521, including the 256-bit curves P-256 and Curve25519.[^11] The advisory would not mention secp256k1 either way, because secp256k1 is not used in these systems. These leaks are probably not independent, because only a few dozen people attended the briefing. Still, they are consistent with each other, and none of them contradicts a serious weakness in 256-bit curves.[^12]

## Why don't they just prove it?

I'd like to see a proof too. The labs could demonstrate the attack without revealing how it works, for example by computing the private key of a public key that was generated so that nobody knows its private key. They could even do this on a curve smaller than the ones in use, as long as the best previously known attack on it is still far too expensive. They haven't, and I can only guess why. Given that the labs agreed to restrict further work on the attack at the NSA's request, the answer would probably involve the words "national security" and not much else.[^nyt] Whether you like this, or agree with national security as a concept, is unlikely to change their thinking.

What matters for Bitcoin is that we can't make them prove it. If we wait for a proof, then they decide when Bitcoin migrates, not us. The missing proof is weak evidence that the attack isn't real, but it doesn't make a serious attack implausible.

## Is the new attack about quantum computers?

No. Until about a week ago, my biggest concern about the security of Bitcoin's signatures was quantum computers, a medium-term concern. But according to the NYT's sources, the new attack runs on classical (i.e., non-quantum) computers,[^14] which makes it a short-term concern. This is also consistent with the official advice: a quantum attack would break P-384 and 2048-bit RSA with not much more effort than 256-bit curves, yet the NSA advisory still allows both. And the labs' cost estimate is in dollars, which points to hardware that exists today. Whether an attacker can break keys then depends on whether it can pay for the computation, not on whether a sufficiently large quantum computer exists. Estimates of when such a quantum computer will exist are therefore irrelevant to this attack.

Post-quantum cryptography protects against both quantum computers and the new attack. That is also why it makes sense that the NSA responds to a classical attack with a call for post-quantum cryptography: it has recommended this move for years and has now made it more urgent.[^15]

## How bad is it?

We do not know. The official statements say the threat is not "immediate and widespread".[^16] Read literally, this excludes only a threat that is both immediate and widespread: a threat that is immediate but not yet widespread is consistent with it. The statements also do not say how quickly this might change.

What we can determine is which scenarios are consistent with the public information, and that range is wide. An attack on 256-bit curves costing anywhere from roughly 2⁷⁰ to 2¹⁰⁰ operations per key would fit the statement that the threat is not "immediate and widespread." The NYT's cost estimate does not narrow this range much, because it does not say what the cost covers. The cost could also grow with the size of the curve in many different ways, so the range for larger curves is wider still. The popular "cube root" figure, which would reduce the security of 256-bit curves from 128 bits to about 85 bits, is one point in this range, and as I explain below, it is speculation.

At the bad end of this range, the following potential scenario would also be consistent with the public information:

- The attack costs hundreds of millions to billions of dollars *once*, after which individual keys can be broken cheaply.
- It applies to all 256-bit elliptic curves over prime fields, including secp256k1.
- Others find the attack independently, as Anthropic and OpenAI did within weeks of each other.
- It improves further, as the labs consider possible, and the improved versions also weaken larger curves.[^nyt]
- We see breaks of real keys as early as 2027.

Nothing published rules this scenario out. The NYT's report of the cost estimate does not say whether the cost is per key. A threat that is not "immediate and widespread" is consistent with an attack that nobody has carried out yet. And the NSA continuing to allow P-384 and P-521 is advice for the transition period, not a statement about their long-term security.

I'm not claiming that this scenario is the most likely one. I'm claiming that it is plausible, and that nobody outside the briefings is in a position to rule it out. The following sections explain the parts of this scenario: what the cost figures mean, why others may find this attack and why attacks of this kind tend to improve, why the popular "cube root" figure is a guess, why the cost need not be per key, and why secp256k1 is likely affected.

## What do numbers like "85 bits" or "millions of dollars per key" mean?

Less than they appear to. A count such as "2⁸⁵ operations" determines the cost only together with three further facts: what one operation is, how much memory the attack needs, and what hardware runs it. Bitcoin mining shows how much the hardware matters: ASICs compute SHA-256 hashes many orders of magnitude more cheaply than general-purpose computers. The Bitcoin network computes about 10²¹ (roughly 2⁷⁰) double-SHA-256 hashes per second, so it would compute 2⁸⁵ hashes in about nine hours. These are hashes, not elliptic-curve operations: an elliptic-curve operation costs more, and mining hardware cannot compute it, so an attacker would need chips built for the purpose.

Public estimates for the *same* hypothetical 2⁸⁵ attack illustrate this. One gave a lower bound of $12 million per key;[^18] another estimated up to $860 billion in rented GPU time;[^19] a third described a scenario in which "all computing power on earth is harnessed uninterrupted for two years, roughly."[^20] The first two alone span a factor of more than 10⁴.

The only figure from people who know the attack is concerning. According to the NYT, Anthropic's researchers estimated that it "would cost hundreds of millions to billions of dollars to crack" elliptic-curve cryptography. The report does not say whether this is a cost per key or a one-time cost, which curve it refers to, or how the estimate was made. In either case, it is within the budget of a nation-state. For comparison, all Bitcoin miners together earn about as much in a few weeks.[^21]

## Could it get worse?

Yes. Attacks only get better, and there are good reasons to expect this to be particularly true in this case.

Until now, the best known method for recovering a private key from a public key on a well-chosen curve has been a search (Pollard's rho method) that treats the curve as a black box. Such a method only adds points and checks whether two points are equal. It does not use any underlying mathematical details of the curve or its points. It can be proven that every black-box method needs at least about the square root of the number of possible keys in curve operations, even counting any one-time precomputation.[^22] For secp256k1, this is about 2¹²⁸ operations, which is where "128-bit security" comes from.

If the reported cost of hundreds of millions to billions of dollars refers to 256-bit curves, no black-box method can achieve it.[^23] Whatever the labs found must therefore look inside the black box and exploit the mathematical structure of elliptic curves. It would be the first substantial mathematical progress against these curves in decades[^24], not merely more computing power or a faster implementation of a known attack.

First versions of mathematical attacks are rarely the last. When attacks that exploit mathematical structure were found for other problems, they were often improved substantially, sometimes within weeks.[^25] The NYT reports that the labs believed the attack could be refined, and that they halted their work on it and agreed to restrict further work at the NSA's request.[^nyt] The version presented in the briefing is therefore unlikely to be the best possible one, and nothing prevents others from finding the attack independently. Depending on how the attack works, its ideas could also reduce the resources that a quantum computer needs to break elliptic curves, which has the potential to bring "Q-Day" closer.[^27]

## Is it just a cube-root attack?

Maybe, but that's a guess, and it may be too optimistic. Discussion quickly settled on a plausible hypothesis: the attack needs about the cube root of the number of possible keys in operations instead of the square root, which reduces 128-bit security to about 85 bits, while larger curves such as P-384 remain secure. The hypothesis comes from Alfred Menezes, who himself calls it speculation.[^28] It goes back to a 2015 paper by Koblitz and Menezes, written after the NSA had dropped P-256 from its recommendations. Bernstein and Lange had already found a cube-root attack, but it needs an infeasibly large one-time precomputation, so Koblitz and Menezes asked whether the NSA might know a similar attack that needs far less. It is informed speculation, not a leak, but it picks one possibility out of a huge space of possibilities consistent with what is public.

The main argument for this hypothesis is that it matches the NSA's continued approval of P-384 and P-521. This agreement is not evidence, because the hypothesis was derived from the NSA's behavior in the first place. Moreover, the NSA allowing P-384 during the transition does not mean that P-384 retains its full security: the same advisory still allows 2048-bit RSA for legacy systems, which provides only about 112-bit security.

The NYT's figure indicates, at best, what the attack costs on 256-bit curves. It says nothing about how the cost grows for larger curves, and a cube-root attack is only one of many cost models consistent with it. As explained above, attacks that exploit mathematical structure have historically scaled differently from black-box attacks, often in the attacker's favor.

Confident claims that the attack cannot be stronger come without justification. Nobody outside the briefings has the information to make such a claim.

## Doesn't every key have to be attacked separately?

Not necessarily. Many estimates assume, explicitly or implicitly, that every key has to be attacked from scratch. One widely shared estimate concluded on this basis that if you have "below 10M usd in an address you should be fine." Nothing that has been made public justifies this assumption.

The best known attacks on discrete logarithms in finite fields, which exploit mathematical structure, consist of a large one-time computation ("precomputation") that depends only on the group, followed by a much cheaper computation for each key. This is like building a machine that opens one type of lock: building the machine is expensive, but opening each lock of that type is cheap. In Bitcoin, all keys are locks of the same type, because they all use the same curve. For elliptic curves, this pattern is already known even for black-box attacks: Bernstein and Lange showed that each P-256 key can be broken with only about 2⁸⁶ operations, comparable to the reported cost of the new attack. This is no threat only because it first requires a one-time computation of about 2¹⁷⁰ operations, far beyond anyone's reach. For black-box attacks, this cannot be avoided: it can be proven that the less work an attack needs per key, the more it needs for the one-time computation.[^29]

An attack that is expensive once but cheap per key becomes a real threat when the one-time computation is affordable, and this has happened to widely used cryptography before. In 2015, the researchers behind the Logjam attack showed that most of the cost of breaking the Diffie-Hellman key exchange then common in TLS, the protocol that secures HTTPS connections, was a one-time computation for each set of parameters. After this computation, individual connections could be broken quickly, and a nation-state could afford the computation for the most widely used parameters.[^30] If the new attack works similarly, the question isn't whether *your* address is worth $10 million. It's whether *all* coins with exposed public keys together are worth the one-time cost. At a cost of hundreds of millions to billions of dollars, they are.

## Are coins guaranteed to be safe if their public keys are hidden behind hashes?

No. Hashing offers little protection in the first place: addresses get reused, and public keys are routinely shared with wallet software and services. Bitcoin has never treated public keys as secrets. But even where hashing does hide a public key, it fails if breaking a single key is also fast, as it was for the Logjam attack described in the previous section, where TLS connections could be broken while they were being set up: spending a coin reveals its public key, and an attacker could take the coin before the spending transaction confirms.

## Is secp256k1 even affected?

We don't know for certain, but it is likely. Nobody has named secp256k1, which is unsurprising: it is rarely used outside cryptocurrencies, so government advisories targeted at national security systems have no reason to mention it. However, secp256k1 belongs to the class of curves under suspicion: 256-bit curves over prime fields, such as P-256 and Curve25519. The available hints indicate that the attack applies to both of these curves, which have little in common beyond the size of their underlying field. If so, it would be surprising if it spared secp256k1. The "k" in its name stands for "Koblitz curve": secp256k1 has a special structure that P-256 and Curve25519 lack. This structure enables faster implementations, but it also slightly speeds up the best known attack. If anything, it gives a new attack more to work with.[^31]

## Why act before we know how bad it is?

Because waiting for certainty means betting that the attack is on the mild end, and that's a bad bet.

Compare the two possible mistakes. If we start migrating away from secp256k1 now and the attack turns out to be mild, we have upgraded Bitcoin's cryptography earlier than strictly necessary, and I'm aware that this has real costs: design, review and implementation have to happen faster than usual, and the new signatures are larger. If we do not migrate and the attack turns out to be bad enough that coins get stolen at a significant scale, confidence in Bitcoin as a whole erodes for everyone, including those whose coins are safe. The latter outcome is catastrophic: chaos follows, with changes to the consensus rules made in extreme haste and users scrambling to protect their coins. Its cost falls on all users, including those who did not want to wait.

We cannot count on learning more in time. The details are deliberately kept secret, and further research on the attack is restricted. It is possible that some details leak or that an attack is discovered in public (we couldn't be sure whether it's the same one). But it's also quite possible that the first public evidence of a bad attack will be its use against real keys. At that point, an orderly migration is no longer possible.

This is ordinary risk management: when a plausible outcome is catastrophic, you want to protect against it. You don't wait until you can put a probability on it.

Organizations that know more than the public have reached the same conclusion. Chrome set a firm date after which it stops trusting certificate authorities with P-256 keys, which issued roughly a quarter of the certificates currently valid in Chrome. Microsoft set the same date for Edge a day later.[^edge] The CTO of the UK's National Cyber Security Centre, which learned of the discovery from its US partner through classified channels, confirmed that the discovery is new and valid.[^ncsc] Cloudflare moved its deadline forward by two years.[^cloudflare]

## What this means for Bitcoin

Migrations in Bitcoin tend to take long. A soft-fork proposal is only the very first step: it has to be debated, refined, specified and implemented, it needs consensus in the community, and it has to activate. Then wallets have to support it, and users have to actually move their coins. Most of these steps cannot be shortened substantially once an attack has become feasible.

That's why I think moving off secp256k1 quickly has to be Bitcoin's top priority right now.

*This post was written with the help of Claude Opus 5.5. I take full responsibility for its content.*

[^2]: NSA press release, Dec 2, 2026, <https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/>.

[^3]: NSA, "Immediate Actions to Push Toward Post-Quantum," <https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF>. The inventory step asks operators to flag "elliptic curves other than P-384 or P-521 for ECDH or ECDSA, EdDSA, \[...\] pairing-based cryptography." For roots of trust it names RSA-3072 or P-384, and it still allows RSA-2048 for legacy systems.

[^4]: "Joint statement from Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle on transition to post-quantum cryptography," Dec 2, 2026, <https://openai.com/index/joint-statement-post-quantum-cryptography/>.

[^5]: Chrome Security Team, Dec 3, 2026, <https://blog.google/security/keeping-https-connections-safe-in-chrome/>. The "roughly a quarter" is from the Chrome Root Program's accompanying notice to CAs: as of Dec 2, 2026, about 330 subordinate CA certificates and 3 roots with P-256 keys, run by 8 CA owners, covering roughly 25% of the unexpired TLS certificates trusted by Chrome. As reported, e.g., by Hive Security, <https://hivesecurity.gitlab.io/blog/p256-ca-distrust-chrome-deadline>.

[^8]: Joint statement from Anthropic and OpenAI, Dec 5, 2026, <https://www.anthropic.com/news/joint-statement-cryptography>. The statement also says the weaknesses are unrelated to Anthropic's Nov 30 papers on lattice cryptography, which had caused much of the earlier confusion.

[^24]: Steven D. Galbraith and Pierrick Gaudry, "Recent progress on the elliptic curve discrete logarithm problem," Designs, Codes and Cryptography 78 (2016), <https://doi.org/10.1007/s10623-015-0146-7>. For curves over prime fields such as secp256k1, generic methods have remained the best known attacks; see also Corrigan-Gibbs and Kogan, <https://eprint.iacr.org/2017/1113>, Section 1.3.

[^10]: Bruce Schneier, "NSA Urging Rapid Transition to Post-Quantum Cryptography," Dec 3, 2026 (see the updates at the end), <https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html>.

[^11]: Filippo Valsorda, "What to Make of the NSA Advisory," Dec 2, 2026, <https://words.filippo.io/nsa-advisory/>. The advisory excludes every curve except P-384 and P-521, and names EdDSA, whose most widely used instance is Ed25519. Pairing-based cryptography, also listed, mostly uses curves with groups of roughly 256 bits.

[^12]: Two statements appear to point the other way. A source quoted in the NYT's Dec 7 article said the attack appeared to affect only "a weaker version of E.C.C."; the Times wrote that it could not determine how severe the weakness is. This does not change the conclusion, because "a weaker version" is vague enough to mean "256-bit curves as opposed to 384-bit ones." Rob Joyce, who directed the NSA's Cybersecurity Directorate until March 2024, wrote on LinkedIn: "There is no break of RSA. Elliptic curve crypt is still solid. Use modern key lengths. Avoid already deprecated crypt." The NSA has not treated P-256 as a modern choice since 2015, when it moved its guidance for national security systems from P-256 to P-384, so this is in fact consistent with 256-bit curves being weakened. Joyce also called the advisories "a strategic call to arms" and "not a tactical emergency." Reported by Derek B. Johnson, "NIST mulls more 'aggressive' timeline on PQC migration as Google phases out older forms of encryption," CyberScoop, Dec 4, 2026, <https://cyberscoop.com/nist-post-quantum-encryption-standards-deprecation-timeline/>.

[^14]: That the attack needs no quantum computer comes from the NYT's sources and is consistent with the NSA advisory's silence on any quantum progress. The labs have not confirmed it explicitly. On a quantum computer, Shor's algorithm needs only modestly more qubits and gates for P-384 than for P-256, and breaking 2048-bit RSA takes resources comparable to breaking 256-bit curves. A quantum advance would therefore not single out 256-bit curves. This argument excludes a reduction in the quantum resources needed for Shor's algorithm, not every conceivable attack that combines classical and quantum computation.

[^15]: The NSA first announced its plan to move to post-quantum cryptography in August 2015 (see Neal Koblitz and Alfred Menezes, "A Riddle Wrapped in an Enigma," <https://eprint.iacr.org/2015/1018>) and set a transition timeline for national security systems in 2022: NSA, "Announcing the Commercial National Security Algorithm Suite 2.0," Sep 7, 2022, <https://media.defense.gov/2022/Sep/07/2003071834/-1/-1/0/CSA_CNSA_2.0_ALGORITHMS_.PDF>.

[^16]: Joint statement from ONCD, NSA and CISA, Dec 2, 2026, <https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662453/joint-statement-from-oncd-nsa-and-cisa-on-recent-advances-in-cryptographic-and/>.

[^18]: Benedikt Bünz on X, Dec 4, 2026, <https://x.com/benediktbuenz/status/2128919207337214433>; the "below 10M usd" remark quoted later is in his follow-up in the same thread. He calls the cube-root attack a rumor, describes $12M as a "massive lower bound" that only counts variable cost, and still concludes that everything should be upgraded. His estimate equates one curve operation with one Bitcoin hash; with a more realistic ratio (see the cost-estimate note) it lands in the same range as the NYT figure.

[^19]: Charles Guillemet on X, Dec 5, 2026, <https://x.com/P3b7_/status/2129152247799947571>, giving $860B in rented GPU time or $1.5–15B in electricity with purpose-built chips.

[^20]: Nadim Kobeissi on *The Chopping Block*, Dec 9, 2026: remark at 11:43–12:56, <https://www.youtube.com/watch?v=yaBglH-3wW4&t=703s>, where he briefly mentions precomputation but dismisses it as infeasible. For comparison, with purpose-built hardware the same operation count would cost roughly $10⁸–10⁹ (see the cost-estimate note).

[^21]: Cost estimate (my own back-of-the-envelope). Bitcoin's hash rate is about 2⁷⁹ double-SHA256 hashes per block (the network computed about 1.06 × 10²¹ hashes per second in late November 2026, <https://www.crowdfundinsider.com/?p=324245>), i.e., about 2⁹⁵ per year, at a total miner revenue on the order of $10¹⁰ per year (about $1.7 × 10¹⁰ in 2025, <https://www.theblock.co/post/383997/2026-bitcoin-mining-outlook>). A curve point addition costs perhaps 2⁴–2⁶ times as much as a hash on purpose-built hardware. Then 2⁸⁵ curve operations correspond to about 2⁸⁹–2⁹¹ hashes, a few weeks of Bitcoin mining, or roughly $10⁸–10⁹. Treat this as an order of magnitude at best; it ignores memory, which could dominate for some attacks.

[^22]: Victor Shoup, "Lower Bounds for Discrete Logarithms and Related Problems," EUROCRYPT 1997, <https://www.shoup.net/papers/dlbounds1.pdf>. Shoup's "generic" algorithms are the black-box methods described here; see the footnote on non-generic attacks for details. Shoup's bound covers methods without precomputation. Corrigan-Gibbs and Kogan extend it to methods that do a one-time precomputation of P operations followed by T operations per key: these must satisfy PT + T² ≳ N, so P + T ≳ √N ("The Discrete-Logarithm Problem with Preprocessing," Eurocrypt 2018, <https://eprint.iacr.org/2017/1113>, Theorem 10).

[^23]: In the *generic group model* (Shoup, Eurocrypt 1997, <https://www.shoup.net/papers/dlbounds1.pdf>), an algorithm sees group elements only as opaque labels; any such algorithm needs about √N group operations to compute a discrete logarithm in a group of order N, i.e., about 2¹²⁸ for 256-bit curves. Pollard's rho achieves this bound and has been the best known attack on well-chosen prime-field curves. Attacking L keys at once doesn't help much: the total cost is at least about √(LN) (Yun, Eurocrypt 2015, <https://doi.org/10.1007/978-3-662-46803-6_27>). A generic attacker may also precompute advice of S bits about the group; then the online cost is at least about √(N/S) (Corrigan-Gibbs and Kogan, <https://eprint.iacr.org/2017/1113>). The known way to reach a cube-root online cost this way (Bernstein and Lange, <https://eprint.iacr.org/2012/318>) needs a precomputation of about N^(2/3) ≈ 2¹⁷¹ operations, far beyond reach. This cannot be improved: a generic algorithm with precomputation time P and online time T must satisfy PT + T² ≳ N (Corrigan-Gibbs and Kogan, Theorem 10), so 2⁸⁵ operations per key require a precomputation of about 2¹⁷¹ operations. A budget of $10⁸–10⁹ buys perhaps 2⁸⁵–2⁸⁸ curve operations (see the cost-estimate note). So unless the reported figure refers to a much smaller group, the attack must be *non-generic*: it uses the concrete representation of curve points, e.g., their coordinates. The classical example of non-generic attacks is index calculus, which makes discrete logarithms in multiplicative groups of finite fields subexponential; such attacks behave very differently from generic ones as parameters grow.

[^25]: For discrete logarithms in finite fields, index-calculus methods improved from L(1/2) to L(1/3) complexity with the number field sieve. The isogeny-based scheme SIDH was broken in practice in 2022, and follow-up work extended the attack to a polynomial-time attack on all parameters within weeks (Castryck and Decru, <https://eprint.iacr.org/2022/975>; Robert, <https://eprint.iacr.org/2022/1038>). Not every line of attack improves this way; summation-polynomial methods for elliptic curves over extension fields have not led to feasible attacks (see the survey by Galbraith and Gaudry, <https://doi.org/10.1007/s10623-015-0146-7>), for example. The point is that nobody can rule out rapid improvement.

[^27]: Shor's algorithm already breaks elliptic curves on a large enough quantum computer; what matters for Q-Day is how many qubits and gates it needs. Regev's 2023 quantum factoring algorithm (<https://arxiv.org/abs/2308.06572>) reduced the gate count by building in classical index-calculus structure (smooth numbers). It extends to discrete logarithms in finite fields (Ekerå and Gärtner, <https://arxiv.org/abs/2311.05545>) but not to elliptic curves, precisely because elliptic-curve groups have had no usable notion of smoothness. If the new attack provides such structure, a Regev-style quantum algorithm for elliptic curves becomes conceivable. This is a conditional possibility, not a prediction.

[^28]: Alfred Menezes on LinkedIn, <https://www.linkedin.com/feed/update/urn:li:activity:7534562438206275584/>: the NSA's guidance is "consistent with" a cube-root attack, but "this is just speculation, of course." He refers to Neal Koblitz and Alfred Menezes, "A Riddle Wrapped in an Enigma," 2015, <https://eprint.iacr.org/2015/1018>, Section 3.2. See also Neil Madden's summary, <https://neilmadden.blog/2026/12/04/is-elliptic-curve-crypto-broken/>. Note that a black-box attack of this kind cannot be feasible: by the lower bound in the footnote on non-generic attacks, a black-box method that breaks each 256-bit key in about 2⁸⁵ operations needs a one-time precomputation of at least about 2¹⁷¹ operations. So a feasible cube-root attack would also have to look inside the black box.

[^29]: Daniel J. Bernstein and Tanja Lange, "Non-uniform cracks in the concrete: the power of free precomputation," Asiacrypt 2013, <https://eprint.iacr.org/2012/318>, Section 3. The attack works for every curve of this size, not specifically for P-256, and the precomputation can be reused for all keys on the same curve. That no black-box attack can avoid this trade-off follows from Corrigan-Gibbs and Kogan, "The Discrete-Logarithm Problem with Preprocessing," Eurocrypt 2018, <https://eprint.iacr.org/2017/1113>, Theorem 10: with P operations of one-time precomputation and T operations per key, PT + T² ≳ N.

[^30]: Adrian et al., "Imperfect Forward Secrecy: How Diffie-Hellman Fails in Practice," ACM CCS 2015, <https://weakdh.org/>. For 512-bit groups, a precomputation of about a week allowed individual connections to be broken in about a minute. For 1024-bit groups, the authors concluded that the precomputation is plausible for a nation-state, and that doing it for a single widely used group would allow passive eavesdropping on 18% of popular HTTPS sites. They put the cost of special-purpose hardware for this precomputation on the order of hundreds of millions of dollars, dominated by the linear-algebra step (Section 4.1).

[^31]: In the SEC 2 naming scheme, "k" marks a Koblitz curve and "r" a curve with random-looking parameters; P-256 is secp256r1 (Standards for Efficient Cryptography Group, "SEC 2: Recommended Elliptic Curve Domain Parameters," version 2.0, 2010, <https://www.secg.org/sec2-v2.pdf>). secp256k1 is the curve y² = x³ + 7. It has an efficiently computable endomorphism (x, y) ↦ (βx, y), where β is a cube root of unity modulo p, which acts as multiplication by a fixed scalar. This speeds up signature verification (Gallant, Lambert and Vanstone, CRYPTO 2001), but it also speeds up Pollard's rho by a factor of about √3 compared with curves such as P-256 (√6 in total, including the factor √2 from negation that every curve gets; Duursma, Gaudry and Morain, Asiacrypt 1999, Section 4.2, <https://doi.org/10.1007/978-3-540-48000-6_10>). Whether this structure helps the new attack is unknown.

[^nyt]: Dustin Volz and Kate Conger, "How an Encryption Breakthrough by A.I. Ignited a Race to Protect the Internet," *The New York Times*, Dec 9, 2026, <https://www.nytimes.com/2026/12/09/us/anthropic-ai-encryption-internet-security.html>; and "A.I. May Threaten Vital Tool for Digital Security, N.S.A. Fears," Dec 7, 2026, <https://www.nytimes.com/2026/12/07/us/politics/nsa-encryption-ai.html>.

[^edge]: Microsoft Edge team, "Post-quantum certificate changes coming to Microsoft Edge," Dec 4, 2026, <https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/>.

[^cloudflare]: Cloudflare, "Project Quantum Leap: Cloudflare will be fully post-quantum in 2027," Dec 3, 2026, <https://blog.cloudflare.com/project-quantum-leap/>. The deadline moved from 2029 to 2027.

[^ncsc]: The Record, "UK cyber agency confirms new encryption threat, separate from Anthropic research," Dec 3, 2026, <https://therecord.media/uk-cryptography-cyber-encryption>. The NCSC's CTO also said there was no immediate threat to the public.

-------------------------

seed-cat | 2026-12-12 14:30:57 UTC | #2

Thank you for the detailed post.  If the attack is practical then:

* Shouldn't we expect other labs / intelligence agencies to soon replicate OpenAI / Antropic's results?
* If all public keys become vulnerable then how do we migrate?  Even if we soft-fork tomorrow it is unlikely a large fraction of supply migrates before the attack hits.

-------------------------

jamesob | 2026-12-12 14:31:52 UTC | #3

I agree with your epistemological basis here: we can't rule out an existential threat to secp256k1 (whether or not we consider it credible) and so our top priority must be solving that reliance.

In a low-information environment, we must do so in a way that minimizes risk and any "collateral damage" that may result from the intervention, and preserves to the extent possible the orthogonal properties of the system.

This is why proceeding with SHRINCS alone in a maximally flexible way seems appealing. It gets us out of "potential existential risk" territory and into a regime where we can weigh the addition of future cryptosystems or scripting features with an appropriate level of care and caution.

-------------------------

Specter1 | 2026-12-12 14:52:42 UTC | #4

Thanks for writing this up. When Google, Apple, Microsoft and the NSA (whether we like them or not) all move this fast at the same time, survival instinct should kick in

With P-521 + SHRINCS and a tripwire, we cover most of the bad scenarios, and we start preparing the whole ecosystem today: wallets, exchanges, users. If nothing happens, good. Current secp256k1 addresses never go away, and a secp256k1 leaf can still be added to P2MR later with another soft fork. And if something does happen, we'll be glad we didn't wait.

Your precomputation point makes this even clearer. A standalone secp256k1 leaf for small outputs only makes sense if every key is expensive to break. If most of the cost is one-time, being small doesn't protect them, they're all part of the same target.

People keep asking for concrete proof of an ECC break. But once there's proof, there's nothing left to debate, and no time left to prepare either. From that point it's a race against anyone with the means to use it, and Bitcoin can't change faster than a soft fork allows. That's exactly when the tripwire kicks in, and why the way out has to be built before.

To me it's a choice between a risk that costs time and one that could cost trust in Bitcoin, maybe for good.

-------------------------

AdamISZ | 2026-12-12 14:53:42 UTC | #5

Really useful post, Tim, thanks.

[quote="real-or-random, post:1, topic:3588"]
We can’t be certain, and we are unlikely to become certain before we have to decide. What matters for the decision is whether it is **plausible** that the attack is real, and it is. The NSA is not the only source of the claim: Anthropic and OpenAI, competitors who found their results independently, confirmed the weaknesses in a joint statement, and Google and Cloudflare took steps that are costly for them. All of them could be mistaken or misled. But it is entirely plausible that they are not, and a conservative decision has to assume the plausible bad case.
[/quote]

The fact that the steps are costly for certain parties is a signal, to some extent, true. But I would point out that it'd be extremely dubious to argue that any of this is costly for Anthropic or OpenAI. It's very easy to argue it's immensely profitable for them, and while that might be irrelevant, it might not.

Seen through that lens you have to at least consider the contrary position: if in the absence of proof (which as you discuss, *is* possible), we react with enormous disruption, what's to stop further disruption (in fact: it's very likely that there will be further enormous disruption).

None of this even begins to refute the position you're taking, but I think it has to be seriously considered. I think we have to accept the discomfort of knowing very little indeed.

I would point out that the "precautionary principle" as an idea is fundamentally fallacious, as it ignores the cost of taking action against threats. There are costs to every possible decision, including doing nothing, including doing a lot.

-------------------------

shinobi | 2026-12-12 15:09:17 UTC | #6

Thank you for taking the time to write this, I agree entirely with the framing as it pertains to the risk itself and the potential cost to us in the worst case scenario. The only disagreement here is scoping decisions to respond to these risks differently.

We know *nothing* in terms of facts, as you reiterated every step through your post (and I do thank you immensely for being repetitively clear about that). Trying to make a decision like this at the consensus layer, structured in the way the current proposal is where it creates a binary zero-sum choice, is inherently contentious. 

I consider myself a very informed person compared to most Bitcoin users, and even I am in a situation where I frankly don't know what to trust or not, and every single line of argumentation cutting both ways standing on equally speculative footing lacking in any empirical or factual foundations. 

That is the place that a lot of the pushback about tripwire + removal of secp256k1 from the new output type is coming from. *None of us* know anything that everyone else doesn't. In that environment, to many of us, the most prudent response, both from a purely technical point of view as well as the larger social/political context that all of this is and has to unfold in, is to additively provide maximal optionality, not subtractively remove options. 

Bitcoin is ultimately a system founded on voluntary association, and cryptographic verification of the results of those associations. This threat, whatever it is, whatever it's severity, presents a potential existential risk to that cryptographic verification of associations. But on the other hand, establishing a precedent like this, in an environment such as we are in with *zero* information that isn't speculation or inference, is at its core saying "in a situation of maximal uncertainty just trust us." That is also, in a different scope, an existential threat to Bitcoin, to it's nature as a system of informed voluntary consent. 

No reasonable person in these discussions is downplaying the cryptographic risks here, but I think in a myopic fixation on the cryptographic/technical issues here many developers have completely lost sight of the social aspects of things. Bitcoin is a technological system, but those technological aspects of the system exist *solely* to facilitate the social aspects of the system.

-------------------------

Danblitz | 2026-12-12 15:16:52 UTC | #7

Very good write, I agree, we have to assume the worse and act, that's why is so frustrating to see the never ending discussions, we need a soft fork now.

-------------------------

pinheadmz | 2026-12-12 15:27:21 UTC | #8

Tim what do you think about moving forward quickly with P521 and leaving open a future soft fork for PQ? The motivation would be optimizing for our community, addressing the most urgent threat as quickly as possible.

-------------------------

jla | 2026-12-12 15:41:15 UTC | #9

[quote="pinheadmz, post:8, topic:3588"]
moving forward quickly with P521 and leaving open a future soft fork for PQ?

[/quote]

Considering that we do not know how extensive the ***potential*** break is, I would say that the only way to get us out of the “potential existential risk territory” is having a PQ based spending path. 

IMO, getting us out of the “potential existential risk territory” should be P0, we should identify the smallest change possible to accomplish it and act on it. That is why I think the [hashcover](https://github.com/bitcoin-hashcover) approach seems best to me.

I even wonder why we should wait until end of Jan for more complex proposals (that can be done as follow ups).

-------------------------

pinheadmz | 2026-12-12 15:44:48 UTC | #10

The only entity that knows precisely how extensive the break is, recommends P521.

-------------------------

Specter1 | 2026-12-12 16:11:54 UTC | #11

Not knowing for sure doesn't mean ignoring the signs. This year the Riemann hypothesis and Navier-Stokes were both solved with AI. The concern isn't coming out of nowhere and real or not, as long as we don't know, it makes sense to be careful. That's what insurance is: you pay a cost, without knowing if you'll ever need it.

On keeping a standalone secp256k1 leaf in P2MR: Tim's precomputation point is exactly why I'm wary of it. If most of the cost is one-time, small outputs aren't safe just because they're small.

I also don't see where the design asks anyone to "just trust us". Current addresses stay as they are, and P2MR is opt-in. If you use it, you accept the tripwire upfront, like any output type comes with its own rules. Day to day it costs almost nothing and changes nothing for the user. What it does is give wallets a real reason to build and test their SHRINCS path now, instead of leaving it for later.

And maximal optionality has its own trust issue. If even you can't tell how serious this threat is, the average user can't either. They won't weigh the risk themselves, they'll just go with whatever their wallet picks. So it's still "trust us", just with wallets instead of the protocol. I'm not sure why that would be better.

-------------------------

sjors | 2026-12-12 17:45:13 UTC | #12

Thanks for this write-up.

I did some vibe-modeling to wrap my head around things. It started with the premise of an attacker with a $10 billion budget. My initial question was: how many bits of security do we need to lose before that attacker can crack a single key within a year.

It turns out the answer is 37, but also that it's the wrong question to ask - as your post explains.

So then as a follow-up I had the agent draw curves for the hypothesis that this is a cube-root attack, sub-exponential, etc. And how that fits with the public statements on various curves. One caveat is that I had the model read your post while working on the follow-up.

![Scenarios|690x430](upload://iHg6trQBmUYcR48WRnU7FzVnOg0.svg)

My particular interest here is to answer the question whether P-521 buys us at least a decade of EC, assuming the attack is real and the worst plausible form, or just a few months, making such a soft-fork a waste of time (i.e. better to just do SHRINCS). 

It still feels like reading tea-leaves, but it does seem that we can read them with quite some precision without running into contradictions.

https://git.sprovoost.nl/bitcoin-doom-clock

-------------------------

shinobi | 2026-12-12 16:55:13 UTC | #13

[quote="pinheadmz, post:8, topic:3588"]
Tim what do you think about moving forward quickly with P521 and leaving open a future soft fork for PQ?

[/quote]

Even I don't think this is a logical move. Adding a new output type without a true PQ signature scheme, even with a larger curve, isn't really adding much beyond an increased attack cost if the attack winds up being simply a security reduction. That would make a more substantial difference in the case of a curve-wide attack rather than a per-key attack, but it's still not adding much protection beyond the higher cost in the security reduction case that isn't available today by adopting a bunker-mode approach with existing hashed output types.

-------------------------

shinobi | 2026-12-12 16:57:48 UTC | #14

[quote="Specter1, post:11, topic:3588"]
I also don’t see where the design asks anyone to “just trust us”. Current addresses stay as they are, and P2MR is opt-in. If you use it, you accept the tripwire upfront, like any output type comes with its own rules.

[/quote]

That is a choice made under coercion, by the zero sum binary nature of the choice presented.

-------------------------

shocknet_justin | 2026-12-12 17:07:19 UTC | #15

Good post, I think this correctly focuses on the bit-erosion concern and not the hyperbolic curves are dead hysteria that carries with it drastic and hasty changes to Bitcoin that themselves may do untold harm.

Another important data point in recent days are the words of the most important US defense contract who said "just add bits"

I hope to gain support for a tactical solution to the immediate concern, The Big Beautiful Curve: https://delvingbitcoin.org/t/draft-bip-segwit-v3-512-bit-curve-upgrade-the-big-beautiful-curve-finney-512/3557

-------------------------

xstoicunicornx | 2026-12-12 17:07:39 UTC | #16

[quote="Specter1, post:11, topic:3588"]
Not knowing for sure doesn’t mean ignoring the signs

[/quote]

No one has suggested ignoring the signs.

[quote="Specter1, post:11, topic:3588"]
Tim’s precomputation point is exactly why I’m wary of it. If most of the cost is one-time, small outputs aren’t safe just because they’re small.

[/quote]

Small outputs aren't necessarily safe with tripwire either, because they are effectively unspendable. It's not obvious to me that Tim's extremely valid precomputation point necessarily means that we don't also consider other scenarios.

[quote="Specter1, post:11, topic:3588"]
If you use it, you accept the tripwire upfront, like any output type comes with its own rules.

[/quote]

It's a bit disingenuous to act like tripwire isn't an entirely different and unprecedented type of spending rule. Not being able to recognize this might be why you "don’t see where the design asks anyone to “just trust us"".

[quote="Specter1, post:11, topic:3588"]
So it’s still “trust us”, just with wallets instead of the protocol. I’m not sure why that would be better.

[/quote]

One asks you to trust how something was implemented (though with AI its much more feasible to reduce trust here now) while the other asks you to trust that protocol design can predict the future in a extremely uncertain environment.

[quote="Specter1, post:11, topic:3588"]
I also don’t see where the design asks anyone to “just trust us”.

[/quote]

[quote="Specter1, post:11, topic:3588"]
So it’s still “trust us”, just with wallets instead of the protocol.

[/quote]

Seems you can see where the design asks anyone to "just trust us"?

-------------------------

Specter1 | 2026-12-12 17:17:25 UTC | #17

[quote="shinobi, post:14, topic:3588"]
That is a choice made under coercion, by the zero sum binary nature of the choice presented.

[/quote]

I don't really see the coercion. Your coins are still yours and you can move them whenever you want, before or after the tripwire fires, as long as your wallet has the SHRINCS backup. Nothing gets locked, there's no deadline, no point where you lose access. It's just a protocol rule like a lot of others.

And I don't think a rule like that is against individual freedom. A signature is how you prove the coins are yours. Once ECC is broken, an ECC signature doesn't prove that anymore, anyone with the attack can make one. Turning that path off at that point is the same logic as "no spending without a valid signature": the rule isn't there to stop you, it's there to stop someone pretending to be you. You still have your SHRINCS path to prove you're the actual owner.

You'd obviously pick a wallet with a SHRINCS backup anyway. The question is more about everyone else. Do we just leave them as they are, or do we give wallets a reason to actually build and maintain that backup, so it still works the day they need a way out?

So on one side there's a path that doesn't restrict anyone's freedom, gives everyone a safe way out, and keeps users and devs from panicking if it ever happens. On the other, a path that could do a lot more damage, maybe even break trust in the protocol for good. Even if the bad case is only, say, a 5% chance, I'm not sure that's a risk worth taking.

-------------------------

shinobi | 2026-12-12 17:23:38 UTC | #18

I have really tried to avoid going here in terms of analogy, but this is no different than "You are free to go anywhere, you just have to get the vaccine. You aren't being forced to vaccinate, but if you don't you can't work here anymore."

There is no intellectually honest way to view this proposal as it is as anything but a form of soft coercion. You are not giving users the choice to include, or not include, an ECC path in their wallets. You are telling them "You can do that, but only if you also do this other thing."

That is defintionally coercion.

-------------------------

Specter1 | 2026-12-12 18:22:50 UTC | #19

I could be okay with making the tripwire optional if that's what gets everyone on board. I'd still hope it ends up on by default, but optional should be enough. Most people will hear pretty much everywhere that turning it on is recommended, and I hope wallets will just offer it naturally instead of burying it in advanced settings. That should be enough to make them get their SHRINCS path right.

Anyway, that's not really the main topic of this thread, we're drifting a bit, so I'll leave it there.

-------------------------

sjors | 2026-12-12 18:38:56 UTC | #20

[quote="Specter1, post:17, topic:3588"]
I don’t really see the coercion. Your coins are still yours and you can move them whenever you want, before or after the tripwire fires, as long as your wallet has the SHRINCS backup.
[/quote]

[quote="shinobi, post:18, topic:3588"]
You are not giving users the choice to include, or not include, an ECC path in their wallets. You are telling them “You can do that, but only if you also do this other thing.”
[/quote]

If Tim's analysis is correct, I think we should forget about tripwires.

My thoughts on how to implement a migration evolve by the day. The worry has shifted from "quantum in a decade" (with some people believing years) to "fatal EC-break in months":

[quote="real-or-random, post:1, topic:3588"]
Until about a week ago, my biggest concern about the security of Bitcoin’s signatures was quantum computers, a medium-term concern. But according to the NYT’s sources, the new attack runs on classical (i.e., non-quantum) computers,<sup class="footnote-ref">[\[12\]](#footnote-10179-12)</sup> which makes it a short-term concern.
[/quote]

Even if tomorrow Anthropic releases the paper and it's clear we have a decade, that still erodes trust in `secp256k1` to the point where "keep a taproot-like experience until a few years before q-day, then tripwire" doesn't make sense anymore. Only if the paper turns out to be a complete nothing-burger, should we return to that plan.

The soft-fork designs are only gradually following this shift, imperfectly and with much confusion.

If we're now focussed on a potential urgent EC break, it's worth seriously considering _only_ fixing that - dealing with post-quantum later. In any case, an urgent fork needs to keep things as simple as possible.

The simplest upgrade (I can currently think of) is a `p2mr()`  where leaves can use `secp256k1`, `P-521` or both.

A wallet that supports Taproot today, and only wants to implement `secp256k1`, needs ~10 lines of code: add a `p2mr({pk(A)})` descriptor, which spends from the first (and only) script-path. instead of key-path. This adds no security, but is trivial to support. Given that some people, including major custodians who should know better, are actually moving back to SegWit, this is a better alternative.^[Especially with hardware wallets, see BIP341 [footnote 17](https://github.com/bitcoin/bips/blob/c1adae92e056679a24d0849d46a9909e5f3cbf93/bip-0341.mediawiki#cite_ref-17-0)]. If many people prefer it over Taproot, despite slightly higher fees, it would also grow the anonymity set.

Our friendly wallet developer then proceeds to clone the new `libsecp521r1`, which would have the same API as `libsecp256k1`, just with bigger keys. Then they generate a  `p2mt({big_pk(B)})`, or if they're feeling fancy `p2mt({pk(A) AND big_pk(B)})`. Fees are slightly higher, but otherwise no UX change.

SHRINCS requires much more thinking for wallet developers, though so far I think stateful UX is very doable.

It fits in this design right away, but it can also be a followup soft-fork, just like future post-quantum schemes would be.I'm not sure what the right call is, but developer resources are scarce.

Without tripwires, wallet implementers can pick and choose which signature scheme(s) to implement. And of course they can keep using taproot, segwit, legacy, etc.

I think the information so far justifies getting a spec and software written as quickly as possible. This is entirely separate from the question of whether such a soft-fork should be _deployed_ before we know more.

-------------------------

JackH | 2026-12-12 18:31:30 UTC | #21

We had these discussions back in the days of Bitcoin, prior to Segwit, when Segwit was happening and after Segwit too. 

We had these discussions with Grin as well, and we covered (a lot covered in #bitcoin-wizards) in all instances how stacking more and more signatures or hashing algorithms on top of each other is not a solution, but a larger attack surface. We are on top of that speculating that 256k1 is broken too? 

What seems to have changed is that we have no solution that is bulletproof, but stacking more curves as multiple locks or thinking a 512-bit curve is the solution takes us back from having a protocol, to a software stack with enough locks to keep out something we do not yet know and understand, which again might change in 6 months time. 

In Grin we solved it (the ASIC hash resistance) by hard forking every 6 months, in order to keep away the ASIC miners. The solutions passed about today, seem to be heading the same direction.

-------------------------

Specter1 | 2026-12-12 18:53:31 UTC | #22

[quote="sjors, post:20, topic:3588"]
The simplest upgrade (I can currently think of) is a `p2mr()` where leaves can use `secp256k1`, `P-521` or both.

[/quote]

If the worry is an urgent EC break, I'm not sure I get what a secp256k1-only leaf in P2MR buys us. It adds no security, as you say, and it's the cheapest and easiest option, so a lot of wallets might just stop there. Users would think they've migrated when they're exactly as exposed as before.

You already have the hybrid in there, and to me that's the point: each curve covers the other. If secp256k1 breaks there's still P-521, and if P-521 ends up with an implementation bug, secp256k1 implementation has been battle-tested for years. But on its own, secp256k1 is the one curve we're actually worried about, so bringing it back as a standalone option doesn't really make sense to me. A secp256k1-only leaf in P2MR leaves you in the same spot as today's addresses: you'd still have to watch the news and rush to migrate if something breaks.Most people don't follow any of this, they'd find out from the headlines, probably too late.

Would it make sense to drop it and make P-521 or the hybrid the minimum?

-------------------------

shinobi | 2026-12-12 19:36:22 UTC | #23

I really do not see a distinguishing value-add of a new hashed output type without also implementing SHRINCS. That new output would need a migration, and then any future tapscript versioning with it to include SHRINCS would require a second migration on top of that, and in the first middle period that address type offers nothing materially different than existing hashed address types beyond an increased attack cost if we are dealing with an attack that simple reduces security. 

As much as I have serious issues with the lack of secp256k1 and tripwire in the original proposal, I very much do not like this backsliding towards implementing a new address type without even doing SHRINCS support in the initial version.

-------------------------

sjors | 2026-12-12 20:04:26 UTC | #24

[quote="shinobi, post:23, topic:3588"]
I very much do not like this backsliding towards implementing a new address type without even doing SHRINCS support in the initial version.
[/quote]

Everything depends on the timeline. If we have two years, I would insist on doing both. If we have two months, I want to do the absolute minimum.

[quote="shinobi, post:23, topic:3588"]
any future tapscript versioning with it to include SHRINCS would require a second migration on top of that
[/quote]

This would happen invisibly to the user. A new leaf type keeps the same SegWit version, so addresses will look the same. As soon as you send coins, your change is now secure. If there's a rush, wallets could suggest a single send-to-self to quantum-secure(tm).

It doesn't require a new mnemonic. If we follow the usual `m/{44,49,84,86,...}'/1'/0'` key derivation pattern then no new metadata backup is needed.

Advanced users with fancy schemes of course do need to backup their new descriptors (shameless plug for [BIP138](https://github.com/bitcoin/bips/blob/c1adae92e056679a24d0849d46a9909e5f3cbf93/bip-0138.md)).

[quote="shinobi, post:23, topic:3588"]
an increased attack cost if we are dealing with an attack that simple reduces security.
[/quote]

My main question is whether the bigger curve buys us months, years or decades. It looks like the latter based on what we now know, but that's rather little.

-------------------------

shinobi | 2026-12-12 20:56:24 UTC | #25

This is kind of why my stance is lets just do all three, secp256k1, secp521r1, and SHRINCS. I know its not a trivial thing, but it covers all possible scenarios optionality-wise. Time would be better spent agreeing on something that is user-determined at the application layer and getting to work. IMO it's a waste of time to sit here and speculate on what the truth of the claimed vulnerability is, lets assume all possible scenarios could be the case, and prepare.

-------------------------

shehzanmaredia | 2026-12-12 21:44:51 UTC | #26

Tim, your post pushed me to write this up. It makes a strong case for urgency, but it doesn't give any actual evidence that secp256k1 is affected. It argues we can't rule it out. I think that uncertainty points toward giving people more options, not fewer, and here's why. I also posted this on X at https://x.com/MarediaShehzan/status/2131865906171031948, so if you'd rather respond there, I'd love to hear your thoughts.

Giving people real options is the fastest and safest way for us to reach consensus and upgrade Bitcoin, and secp256k1 needs to be one of them. Since my last post I've talked with a lot of the developers here, people across the industry, and Bitcoin holders, and what I keep hearing is that people want options. When I ask what anyone actually knows about the rumored weaknesses in elliptic curves, it's all secondhand. Nobody can say which curves are affected, how badly, or what an attack would cost.

To be clear, I'm not saying we should ignore the rumors. We should act on them, and we should upgrade as fast as we can. But we have to be honest that we don't know what's real yet. When we don't know, the right move is to give people options with good defaults so they can make an informed decision for themselves.

Right now nobody has published any evidence or proof. We have an NSA advisory with no explanation, a statement from two AI labs that won't share what they found, and press rumors. Nobody outside can verify any of it. Your post above is upfront that there's no public proof, and it doesn't offer any either. The government's own statement says this isn't an immediate and widespread threat. Rob Joyce, who used to run the NSA's Cybersecurity Directorate, says elliptic curve crypto is still solid. And nothing from the labs or the government names secp256k1.

Giving a proof wouldn't even be hard. Google did it earlier this year with a zero-knowledge proof of its quantum circuits for attacking secp256k1, so anyone could check the claim without learning the attack. The labs could do the same thing here and prove what they found, on which curves, and what it costs, without revealing how. I'd ask them to. Until they do, we need to reject any proposal that designs Bitcoin's changes around rumors.

And even if 256-bit curves really have been weakened, we don't know by how much. We don't know what an attack costs up front or per key after that. Your precomputation scenario is possible, but so are scenarios where an attack stays out of reach for almost everyone for a long time. The "hundreds of millions to billions of dollars" number is just a rumor too. Nobody knows the cost structure, so it can't be what drives the design. Which coins are at risk, and when, is something each holder has to decide for themselves.

Based on everything we know today, secp256k1 is still the most practical choice for everyday spends, for concrete reasons.

* It has the most tested signing code we have, with more than a decade of review and real money behind it
* Every hardware wallet, multisig setup, custodian, and PSBT flow already supports it
* It's the cheapest to spend, and the other options all cost more in fees, which can be too much for smaller coins
* It lets wallets move into P2MR now without shipping brand new signing code first

Way more coins get lost to implementation and operational mistakes than to broken math. The reported Ledger Taproot issue this week is just the latest one. Forcing everyone to sign with new code on day one is a real security risk.

Leaving secp256k1 out of P2MR also isn't a neutral choice. Anyone who wants to keep using it would have to stay on the old output types, and that has real costs.

* New script features will likely only land in P2MR. That's what happened with Tapscript, and core devs have historically refused to add new features to older output types.
* Old output types could get restricted or frozen later. That should never happen, period. But there are already proposals for it, so it's a risk people will weigh, and it'll push them toward P2MR even if all they want is to keep using secp256k1.
* Wallets, custodians, and insurers will treat P2MR as the standard over time, so older types will get less and less support.

So people who want secp256k1 shouldn't be pushed onto outdated output types just to keep it.

I made a proposal earlier in the main thread, and for anyone who didn't read it, here's what I suggested.

Keep P2MR and SHRINCS as the proposal has them, and add two leaf types the proposal doesn't have today, a standalone secp256k1 leaf and a SHRINCS plus secp256k1 hybrid. That means a P2MR output could have up to three separate leaves.

1. secp256k1 for everyday spends, using the signing code wallets already have
2. SHRINCS paired with secp256k1 as the fallback if quantum breaks every curve
3. Optionally, P-521, for anyone who wants it

This doesn't take anything away from the current proposal. All the leaf types already in it stay. Anyone who doesn't want secp256k1 at all can still use P-521, SHRINCS, SHRINCS plus P-521, or any of the other combinations exactly as proposed. I'm just adding secp256k1 as a choice.

The key idea is that committing to a key is much easier than signing with it. At launch, wallets commit to the SHRINCS key, and a P-521 key if they want that leaf, by deriving it from the seed and hashing it into the address. They don't need to sign with it yet. That gets coins into outputs with a fallback right away, and gives the new signing code time to get built and tested properly before anyone has to rely on it. Under the current proposal, anyone who migrates is signing with brand new P-521 code from their first spend. A shared reference signer for the fallbacks, built in the open and reviewed heavily, would make the safe path easy for every wallet to adopt.

The main pushback I've seen, from Matt and others, is that if people who chose secp256k1 get robbed, Bitcoin loses its value for everyone. I strongly disagree. First, it's not even clear that's going to happen. There's no evidence secp256k1 is broken, and even if it's been weakened, nobody knows what it would cost to actually steal those coins. Second, people are going to secure their bitcoin however they want, whether that's with tools the protocol gives them or with weak setups and companies that get hacked. That's been true since day one, and Bitcoin has survived every exchange collapse, wallet bug, and hack so far. Gold has been stolen, raided, and seized by companies and countries for all kinds of reasons over centuries, and it's still the store of value people trust most. Bitcoin is just as resilient.

The protocol shouldn't be deciding how people can or can't secure their coins. That goes against what Bitcoin is. Its job is to give people good, thoughtful options that make sense, not to be the authority on how everyone secures their bitcoin. I'm not saying we should add every curve and every tool someone asks for. But the options in this proposal are the ones that make sense given the evidence and the trade-offs, and they let people and companies make the choices that fit their own risks. Based on everything public today, secp256k1 is a reasonable choice, and anyone who disagrees can leave it out.

Specter1 pointed out that most users just go with whatever their wallet picks. I agree, which is why defaults matter so much. Wallets should commit a SHRINCS fallback by default. That protects the average user without taking the choice away from people and companies who want to make their own decisions.

I also want to bring up the backdoor question, because it matters for which curve ends up as the default.

The NIST curves, including P-256 and P-521, were generated from seeds the NSA never explained. The NSA has backdoored a standard before. Dual_EC_DRBG was standardized in 2006, researchers flagged a possible backdoor in 2007, and the Snowden documents in 2013 showed it was deliberate. And that wasn't a one-off. The same documents showed the NSA working to weaken encryption standards and to collect as much of the internet's traffic as it could. So we should be very skeptical of anything it tells us about cryptography, especially when it comes with no explanation.

With so much we don't know, one thing we do know is that secp256k1 isn't backdoored. We can thank Satoshi for choosing the right curve.

So there are two possible explanations for what the labs found. One is a new general attack on 256-bit curves. The other is a backdoor in specific curves like P-256. The public evidence can't tell these apart.

Some people will point out that Curve25519 was flagged too, even though the NSA had nothing to do with it. But the advisory flags every curve that isn't on the NSA's approved list, and Curve25519 was never on that list. Flagging everything off the list also pushes people onto the curves the NSA does approve, which is exactly what you'd expect if it wanted people on something it could have backdoored. So Curve25519 being flagged doesn't tell us anything about whether it's actually affected.

The backdoor possibility is worth taking seriously. Finding a weakness in one specific curve is a lot easier for a model than finding a new attack on every curve, which mathematicians have tried and failed at for decades. And if it were a general attack, publishing a proof would be the obvious way to get everyone to migrate.

If it is a backdoor in P-256, secp256k1 isn't affected. But P-521, the curve we're being told to move to, was generated the same way as P-256, from an NSA seed that was never explained. If P-256 was backdoored, P-521 could be too, and on a curve that big it'd be much harder for anyone outside to find or confirm. I'm fine keeping P-521 as an optional leaf. Anyone securing funds with it should seriously consider that risk, though, and it shouldn't be the default everyone gets pushed onto.

If it's a general attack, we still don't know what it costs, and all the reasons above for keeping secp256k1 still hold. It's the most practical option for everyday spends, leaving it out pushes people onto outdated output types, and anyone who doesn't want it can leave it out. Either way it makes sense to keep it.

On the Tripwire, it should be opt-in, and it needs a better name. I'd call it Curve Break Protection, since that's what it does. If someone proves a curve is broken, the spending paths on that curve shut off for outputs that opted in. There should be one per curve, so a problem with one doesn't take down the other. If you're worried about a break it only helps you, so you'll turn it on, and wallets can turn it on by default. But some people will want to keep spending with secp256k1 even after a break is proven, because a proven break doesn't tell you what it costs to attack their coins, and that should be up to them. Making it opt-in also gets rid of one of the biggest objections in this thread, the worry that a mandatory one sets a precedent for disabling older output types. As I've said before, we should never set that precedent. Older output types should never be disabled.

To sum it up, here's what I'm proposing.

1. P2MR with SHRINCS as the post-quantum fallback
2. A standalone secp256k1 leaf and a SHRINCS plus secp256k1 hybrid, alongside every leaf type already in the proposal
3. P-521 as an optional leaf
4. Curve Break Protection, one per curve, opt-in

Bitcoin was built so nobody has to trust claims they can't verify, and we shouldn't redesign it around rumors nobody can check. We all want the community to stay aligned and reach consensus on this, and giving people real options and letting them choose is the best path to get there.

Thanks to shinobi, benthecarman, James O'Beirne, and Specter1, whose comments have helped shape my views, and to everyone at Localhost, Chaincode, Brink, and elsewhere working on this. Everyone here wants what's best for Bitcoin, and it's good to see the community discussing the best solution this quickly.

-------------------------

Jane | 2026-12-12 22:30:27 UTC | #27

You say

> TL;DR: Two AI labs appear to have found a real weakness in elliptic-curve cryptography, the kind of cryptography Bitcoin’s signatures (ECDSA and Schnorr) are built on.

Then go on to say

> We really don’t know how bad it is

Then say

> My main point is that a very bad attack is well within the realm of possibility

So to reiterate the first point, the AI labs haven't actually found a real weakness, the entire argument is based on the trust of the people who claim to have broken ECC?

I just want to ask you, if the exact same people said the same things about ML-DSA, would you react the exact same way? Something doesn't add up with the urgency as of late.

-------------------------

Danblitz | 2026-12-12 22:35:14 UTC | #28

[quote="shehzanmaredia, post:26, topic:3588"]
The main pushback I’ve seen, from Matt and others, is that if people who chose secp256k1 get robbed, Bitcoin loses its value for everyone. I strongly disagree. First, it’s not even clear that’s going to happen. There’s no evidence secp256k1 is broken, and even if it’s been weakened, nobody knows what it would cost to actually steal those coins. Second, people are going to secure their bitcoin however they want, whether that’s with tools the protocol gives them or with weak setups and companies that get hacked. That’s been true since day one, and Bitcoin has survived every exchange collapse, wallet bug, and hack so far. Gold has been stolen, raided, and seized by companies and countries for all kinds of reasons over centuries, and it’s still the store of value people trust most. Bitcoin is just as resilient.

[/quote]

Are you a developer, because is a very developer centric pov, push the responsibility towards the user, most people won't even know what secp256k1 is and what SHRINCS is, they will use the cheapest and wallet default.

Bitcoin is not as resilient at all, adoption stalled even shrinked, it lost quite a lot of confidence with stuff like gold card and many other hacks, people trust gold because their parents trusted gold and they can touch it.

Btc is a shit store of value past 5 years, doesn't even cover inflation, I know people are deluding themselves with the "cycle" but no, things are not going well for btc, especially with future of millions of hacked coins hitting soon the mark. The drop from 60k to 40k, was just 100k coins sold.


[quote="Jane, post:27, topic:3588"]
So to reiterate the first point, the AI labs haven’t actually found a real weakness, the entire argument is based on the trust of the people who claim to have broken ECC?

[/quote]

Is based on the NSA official warning, and the quick falling in line of all the corporate world, then is based on plausibility, if their proved RN wouldn't couldn't they crack ecc too. When in doubt assume the worst.

-------------------------

sipa | 2026-12-12 23:40:20 UTC | #29

Great write-up, @real-or-random, I agree entirely.

I want to highlight one aspect of it, because it is for me the most impactful aspect, even though it is rather technical.

Today's assumption that elliptic curve cryptography has n/2 bits of security is based on the assumption that elliptic curves have **no exploitable structure** beyond being a cyclic group. It isn't merely "n/2 is the best known attack" (which is also true), but it is known to be the best we can do without exploitable structure.

*Any* improvement beyond n/2 means that contrary to our assumptions, there is *some* exploitable structure in there. And once the door to those is open, I doubt whatever attack was found will be the best one.

To me, this means it is time to work on moving away from secp256k1, much as that pains me as the original author of libsecp256k1. And I believe that implies we should not continue supporting secp256k1 as an option within an output type designed to migrate away from it, except as an additive-security hybrid.

It is entirely possible that the concerns turn out to be unfounded. If that is the case, it is entirely possible to amend the proposal to include a secp256k1 option still, or soft fork it back in as an additional option later. Going in the other direction is however not an option.

-------------------------

shinobi | 2026-12-13 00:06:27 UTC | #30

[quote="sipa, post:29, topic:3588"]
It is entirely possible that the concerns turn out to be unfounded. If that is the case, it is entirely possible to amend the proposal to include a secp256k1 option still, or soft fork it back in as an additional option later. Going in the other direction is however not an option.

[/quote]

I think this completely ignores the social and political realities and coordination costs involved in a fork. Especially one where the most wealthy players with no reason to care about costs at the margins are those most influential in determining consensus. 

It also ignores the conflict of interest in incentives that most of those players offer custodial services as alternatives to directly interacting with the network.

-------------------------

Jane | 2026-12-13 00:27:31 UTC | #31

Suppose this is all true, shouldn't we just move to lattice based encryption then? Why are we even bothering with bigger EC's if we are already expecting the attack to be more rigorous after subsequent generations of attacks. Even the current proposal at this time doesn't even work, how can block sizes withstand SHRINCS+P-521, may as well go the full way with big key sizes + sigs from now on?

-------------------------

KaixuanZ | 2026-12-13 01:49:42 UTC | #32

I think the cost argument can be addressed without holding back the migration.

1. Users who are concerned about the additional costs of PQC can simply remain on their existing ECC addresses, at least during the transition period. Those who prioritize quantum resistance can voluntarily migrate to new PQC addresses. Why should the cost of migration prevent others from adopting better security?
2. More importantly, if the purpose of the upgrade is to protect Bitcoin against quantum attacks, why should new addresses still support ECC-only spending? Wouldn’t that defeat the very purpose of the upgrade?

I think we should distinguish between maintaining backward compatibility for existing addresses and designing new addresses for long-term security. The former may be necessary during a transition, but it doesn’t mean we should carry the same cryptographic vulnerability into the new system.

-------------------------

conicalflask | 2026-12-13 08:58:25 UTC | #33

[quote="real-or-random, post:1, topic:3588"]
Hashing offers little protection in the first place: addresses get reused, and public keys are routinely shared with wallet software and services.

[/quote]

This statement is extremely deceptive. Hashing does, in fact, offer strong protection. It requires that any attack be executable between broadcast and confirmation. That some people choose to forego that protection does not mean the protection does not exist. That an attack *could* be so bad that this protection wouldn't save you does not mean the protection does not exist.

Address reuse is bad practice, **and has always been** bad practice.

Giving an xpub to a third party is bad practice, **and has always been** bad practice.

Statements like yours only further encourage these bad practices.

The material reality is that an ephemeral public key (or script) kept secret until a time-bounded attack window is *significantly* more secure. Had Bitcoin been mined to p2pkh by default from the beginning, nobody would be worried about old coins being stolen by hypothetical quantum computers. The underlying principle is the entire reason we're even talking about p2mr. Security comes from minimizing attack surface.

This is also why losing non-hardened BIP32 child key derivation in PQC isn't a gigantic issue; you can, and arguably *should* generate a list of addresses on your airgapped device, and import those into a watch-only wallet (unfortunately many wallets have bad JABOA watch-only wallet support).

In the event of a full-blown break of ECC, addresses with secret public keys are not vulnerable until a spend is attempted. Recovery options exist for such addresses, where there is asymmetric information ala BIP 32 zkps. Addresses with revealed public keys are vulnerable from the moment the attack exists, with no mitigation beyond hoping you can move the coins before you're attacked.

This is defense in depth in practice, and that Satoshi made the mistake of ignoring it with p2pk, and then we replicated that mistake with tr, does not make defense in depth any less real.

-------------------------

AdamISZ | 2026-12-13 12:48:45 UTC | #34

[quote="sipa, post:29, topic:3588"]
*Any* improvement beyond n/2 means that contrary to our assumptions, there is *some* exploitable structure in there. And once the door to those is open, I doubt whatever attack was found will be the best one.

To me, this means it is time to work on moving away from secp256k1, much as that pains me as the original author of libsecp256k1. And I believe that implies we should not continue supporting secp256k1 as an option within an output type designed to migrate away from it, except as an additive-security hybrid.
[/quote]

How much of that applies to random oracle modelling of SHA2?

It does not have "absolutely no structure", right; we tend to hand-wave with "it's not algebraic", but there is literally algebra involved, if you squint at it right :) And people are grinding through, trying to attack its rounds,now. What's my point, just that there is no simple rule to apply. Hash based signatures have been around since the 70s and are not broken, at least not as a general algo. SHA1 is broken, but it's still in Bitcoin script :laughing: . And while it's broken, it's not *entirely* broken, even 25ish years after the first attacks were published. RSA has weakened, but in plausible ways, and it hasn't died (yet!). And that's like 40-50 years at this point.

All I'm saying is that, while your perspective there is very reasonable, it's not an unambiguous rule to apply: "if we find any structure so that we can't treat it as a generic group, stop using it". I mean technically that ship sailed when they made the curve, because they used a=0 in the short weierstrass form!

-------------------------

Phlebas | 2026-12-13 12:54:32 UTC | #35

[quote="conicalflask, post:33, topic:3588"]
This statement is extremely deceptive. Hashing does, in fact, offer strong protection.

[/quote]

Completely agree with this, and it could be the cornerstone of a migration.

1. Stop using addresses with exposed public keys now, no change to bitcoin needed. The cat is out of the bag and with half the block space, about 90% of BTC by value could move in a couple of days. Moving the largest exposed UTXOs first limits the fallout for smaller holders too and gives Bitcoin more options if things get worse.

2. Create new secure addresses along the lines of the [design discussed in this thread](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/1).

3. Make a commit–reveal rule for coins whose public keys are still hidden. Have that rule fully tested and ready to activate if sub-hour attacks become possible.

4. Now the one nobody will agree on. A lot will depend on how fast the first key and then subsequent keys can be broken. Knowing that in advance will be unlikely.  All sides should prepare their own rules and have them ready to deploy for coins whose public keys are already exposed and whose owners haven’t moved them. A chain split will be hard to avoid. Large economic actors would then choose which chain they accept and which to dump.

-------------------------

Specter1 | 2026-12-13 13:40:20 UTC | #36

> It does not have “absolutely no structure”, right; we tend to hand-wave with “it’s not algebraic”, but there is literally algebra involved, if you squint at it right :slight_smile: And people are grinding through, trying to attack its rounds,now. What’s my point, just that there is no simple rule to apply. Hash based signatures have been around since the 70s and are not broken, at least not as a general algo. SHA1 is broken, but it’s still in Bitcoin script :laughing: . And while it’s broken, it’s not *entirely* broken, even 25ish years after the first attacks were published. RSA has weakened, but in plausible ways, and it hasn’t died (yet!). And that’s like 40-50 years at this point.

Fair point that there's no simple rule. But even if weakening is gradual, you still need a line, otherwise it all becomes arbitrary. If you reason by amount, someone with $20 could say even 60 bits is fine since nobody will bother attacking them, and we'd end up allowing weak curves for special cases. For something securing this much value, the line has to be 128 bits with a big margin. Bitcoin has to stay ahead of every other system. An upgrade here isn't like a company rotating its keys, it takes years and you can't undo it.

And 40 years without a big break doesn't guarantee much. It's the Thanksgiving turkey thing, every day it's fed, it gets more confident, right up to the day it isn't. Those decades of slow progress happened before AI could do math. Look at what happened this year alone, Riemann, Navier-Stokes. A year ago, most mathematicians would have given very low odds of Riemann being solved this decade, and here we are a few months later. Cryptography is just math. And the problem is that the day an attack becomes practical, everything happens in a rush. People will ask what devs were doing all this time, trust takes a hit, and a rushed migration is exactly when the most coins get lost, through panic and people racing attackers. Even if we estimate the risk correctly instead of underestimating it, it's not worth what we'd lose if it goes wrong.

SHA-1 is a good example of the opposite: it can sit there broken because almost nothing depends on it. secp256k1 secures nearly every coin. And SHA-256 isn't a fair comparison either. If it breaks, mining, txs and addresses go with it, so we'd have to switch the hash function anyway. SHRINCS doesn't add any assumption Bitcoin isn't already making, a curve does.

Paranoia and anticipation are a big part of why Bitcoin has kept running for 17 years.

-------------------------

sipa | 2026-12-13 14:54:42 UTC | #37

I think that ignores the distinction between "no structure" and "no exploitable structure". Of course elliptic curves have structure, there is a formula. The point isn't whether that structure exists in its definition, but whether there is means to exploit it.

And to be fair, even with that distinction, you're right but in a very limited way. Elliptic curves in general do have an endomorphism of order two (negating points don't change the X coordinate). Secp256k1 specifically also has an endomorphism of order 3. Both of these give small constant factor gains to an attacker. So I should qualify it as "No known structure that is exploitable to change the asymptotics".

Something similar can be said about SHA256. It has one aspect that makes it exploitably different from a RO, namely length extensions. Double-SHA256 doesn't have them, and they're not relevant in many (but not all) security concerns.

Maybe this diagram illustrates what I mean better, showing the various breakthroughs in integer DLP and their timeline.
![1850|509x500](upload://7CWnixf2ogIh77fSy79jQbhyDXq.png)

The two dotted lines are generic methods, which apply to all cyclic groups, including elliptic curves. The bottom one of the two is asymptotically known to be the best generic attack. All the full curved lines below are integer DL specific, exploiting the specific structure of those groups.

We don't know what is up, if anything, with elliptic curves. But I think we should prepare for the fact that if anything under the dotted line exists, there is suddenly a lot of room for progress in attacks.

-------------------------

landabaso | 2026-12-13 18:21:47 UTC | #38

(post deleted by author)

-------------------------

adssx | 2026-12-13 19:33:12 UTC | #39

Thanks @real-or-random for the excellent write-up.

Much of your argument regarding the *immediacy* of the threat relies on the actions of organisations with access to non-public information. However, I'm struggling to reconcile some of their actions.

While Chrome, Edge and Apple are phasing out trust in P-256 CAs by March 2027:

* [Google Pay](https://developers.google.com/pay/api/web/guides/resources/payment-data-cryptography) and [Apple Pay](https://developer.apple.com/help/account/certificates/create-a-certificate-signing-request) still rely on secp256**r**1 for payment processing.
* [Apple's Secure Enclave](https://developer.apple.com/documentation/Security/protecting-keys-with-the-secure-enclave) and [Microsoft Entra Verified ID](https://learn.microsoft.com/en-us/entra/verified-id/signing-key-upgrade) still rely on secp256**r**1.
* [Google Cloud KMS](https://cloud.google.com/kms/docs/algorithms) and [Azure Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/keys/about-keys-details) still support **secp256k1**.

Similarly, the [NSA's official website](https://www.nsa.gov/resources/cnsa-suite/?utm_source=chatgpt.com) still specifies a phased transition through **2031** for US national security systems.

I appreciate the particularly high value of CA keys. But if we're inferring the threat timeline from these organisations' behaviur, shouldn't we also consider their other security-critical products?

-------------------------

jla | 2026-12-13 19:45:12 UTC | #40


[quote="adssx, post:39, topic:3588"]
I appreciate the particularly high value of CA keys. But if we’re inferring the threat timeline from these organisations’ behaviur, shouldn’t we also consider their other security-critical products?

[/quote]

Having experience working inside these companies, I wouldn’t read too much into individual products still supporting those curves as a reliable signal on timelines.

Internally, different product areas have very different incentives, dependencies, hardware constraints, and client migration hurdles, so teams move at uneven speeds even under the same roof.

-------------------------

AdamISZ | 2026-12-13 19:52:08 UTC | #41

Yes. None of that is decisive of course, but to be borne in mind. Also to be borne in mind is the phrase "do not present an immediate and widespread threat" that was used by the NSA. Nor, apparently, did it change any deadlines?

-------------------------

Specter1 | 2026-12-13 20:04:25 UTC | #42

The NSA said it wasn't an "immediate and widespread threat", but that isn't the same as far away. 

For a migration that takes years, a threat a few years out is already urgent. And unlike Bitcoin, these companies can prepare everything internally and push major updates overnight without telling the public.

So their silence on parts of their security doesn't mean they're doing nothing. Saying exactly what they're updating would also give away some details about the attack itself.

-------------------------

real-or-random | 2026-12-13 20:56:07 UTC | #43

[quote="seed-cat, post:2, topic:3588"]
If the attack is practical then:

* Shouldn’t we expect other labs / intelligence agencies to soon replicate OpenAI / Antropic’s results?
[/quote]

Yes, we should. (And that's rather independent of whether the attack turns out to be practical.)

[quote="seed-cat, post:2, topic:3588"]
* If all public keys become vulnerable then how do we migrate? Even if we soft-fork tomorrow it is unlikely a large fraction of supply migrates before the attack
[/quote]

Well, that's the hard thing. If an attack happens tomorrow, it's really bad, of course. (But that's super unlikely!)

If we soft-fork in a few months, and an attack happens in a year, we're already in a much better position. If we soft-fork and the attack never happens (before a quantum computer), then everything is alright. (Note that this is entirely possible. My point is not that there will be an attack. We cannot know. But it's plausible that there will be an attack and we should be prepared for it.)

-------------------------

conicalflask | 2026-12-13 22:49:18 UTC | #44

It seems strange to say "don't read too much into individual products still supporting those curves" when one product no longer supporting those curves is being used as a key part of the argument to the contrary.

It bears pointing out that Google and Mozilla updating their browsers to reject P256 for CAs actually incurs very little cost to either of them. It also bears pointing out that the NSA has been recommending a minimum EC key length of 384 since 2016, and that your web browser dropping support for 256-bit keys is just applying that long-standing guidance. This is all happening 6 months after an executive order for the NSA and friends to 'accelerate the adoption of PQ standards' was signed, with many of its deadlines coming due, wouldn't you know it, this month.

We're all speculating based on very little information. We're reading tea leaves.

It's a worthwhile exercise to harden Bitcoin, and plan what we might do in the event of a failure of our cryptography regardless.

The EO in question, for those who haven't seen it: https://www.whitehouse.gov/presidential-actions/2026/06/securing-the-nation-against-advanced-cryptographic-attacks/

-------------------------

maaku | 2026-12-14 00:08:55 UTC | #45

It is not strange. The two statements are asymmetrical.

(1) These organizations are changing, or have set schedules to change signing algorithms across some product lines. This is an expensive reallocation of developer resources on a short timescale. This is significant information.

(2) These organizations are not changing all signing algorithms across all product lines, that we can see. In other words there exist some products they run or support which have not had key rotation announced. This is not meaningful information because it is the default prior: one expects that across a large organization there are many products or services for which migration will be harder (e.g. HSMs are involved, deployed keys, or coordination with other orgs) and delay in these is practical reality, not indicative of lack of urgency.

This is "there exists" vs "for all" and the priors for both ought to be different.

-------------------------

real-or-random | 2026-12-14 08:34:00 UTC | #46

[quote="AdamISZ, post:5, topic:3588"]
The fact that the steps are costly for certain parties is a signal, to some extent, true. But I would point out that it’d be extremely dubious to argue that any of this is costly for Anthropic or OpenAI. It’s very easy to argue it’s immensely profitable for them, and while that might be irrelevant, it might not.
[/quote]

Fair point. I still suspect that this costly for Anthropic or OpenAI because the entire story may put AI in a bad light. And dealing with an embargo can very annoying and time-consuming (and probably 10x if a government is involved) But in the end, this is my speculation and I don't have evidence for that claim.

[quote="AdamISZ, post:5, topic:3588"]
I would point out that the “precautionary principle” as an idea is fundamentally fallacious, as it ignores the cost of taking action against threats. There are costs to every possible decision, including doing nothing, including doing a lot.
[/quote]

Fully agreed. We need to take into account the costs for every option. I tried to capture this in my post hinted at the costs of taking action ("I’m aware that this has real costs: design, review and implementation have to happen faster than usual, and the new signatures are large"). But sure, I the post deliberately focuses on the cost of the other side: the reason I wrote this is that my impression was that the costs of not taking action are underestimated.

-------------------------

sjors | 2026-12-14 09:43:30 UTC | #47

[quote="sipa, post:29, topic:3588"]
*Any* improvement beyond n/2 means that contrary to our assumptions, there is *some* exploitable structure in there. And once the door to those is open, I doubt whatever attack was found will be the best one.
[/quote]

Indeed, but it doesn't answer the question of whether we have two months or two years (or more). As long as that first scenario is on the table, I think the trade-offs for a good-enough soft-fork design are different.

[quote="sipa, post:29, topic:3588"]
And I believe that implies we should not continue supporting secp256k1 as an option within an output type designed to migrate away from it, except as an additive-security hybrid.
[/quote]

I do think offering secp256k1 behind a hash is useful, because we don't know if the attack is so bad that it can take in-flight coins (in the short run). Some people may prefer to take their chances with that, holding off on P521 for a while, and they also don't want to pay 3x^[3x fees for the signature itself, but the full transaction fee increases much less than that] for the hybrid.

*Update*: it's not just the cost in fees, it's also the engineering effort needed for wallet software to quickly support at least some part of the new soft-fork. It just needs to bump the SegWit version and spend a leaf instead of key-path. Though even that is more work than spending-to-taproot was...^[https://whentaproot.org]

That choice comes with a foot-gun. If over time the attack does become cheap, those people have to _change their descriptor_ to remove the secp256k1 path entirely. They may realize this only when it's too late, and have to result to private mempool broadcast. Still, in the soft-fork-soon scenario, my inclination is to allow it, but make this trade-off very clear and recommend the hybrid (especially for long-term storage).

-------------------------

real-or-random | 2026-12-14 09:20:38 UTC | #48

[quote="pinheadmz, post:8, topic:3588"]
Tim what do you think about moving forward quickly with P521 and leaving open a future soft fork for PQ?
[/quote]

As I said, I remain very much concerned about quantum computers. They're not the *most* urgent threat now, but they are a still an urgent serious threat. My ideal timeline for a PQ migration would pretty match [what Google had announced already before this story, namely 2029](https://blog.google/innovation-and-ai/technology/safety-security/cryptography-migration-timeline/). 

My main argument against two separate upgrades is that users need to upgrade twice, as described here (though I don't agree with pubkeys behind hashes being a solution as I explained in my post):

[quote="shinobi, post:23, topic:3588"]
I really do not see a distinguishing value-add of a new hashed output type without also implementing SHRINCS. That new output would need a migration, and then any future tapscript versioning with it to include SHRINCS would require a second migration on top of that, and in the first middle period that address type offers nothing materially different than existing hashed address types beyond an increased attack cost if we are dealing with an attack that simple reduces security.
[/quote]

For any softfork, I assume the hardest part will be getting users to actually migrating their UTXOs to new cryptography. In every migration, we'll end up leaving some coins behind. One migration is challenging enough, so let's avoid two. (This doesn't exclude further upgrades that are more PQ schemes with better efficiency or functionality. But these will just be optimizations, so security will not depend on users actually migrating.)

-------------------------

real-or-random | 2026-12-14 09:31:37 UTC | #49

[quote="Jane, post:27, topic:3588"]
the AI labs haven’t actually found a real weakness, the entire argument is based on the trust of the people who claim to have broken ECC?
[/quote]
We don't need to trust them and my argument isn't based on that. My point is that we should not dismiss the possibility that they're telling the truth.

[quote="Jane, post:27, topic:3588"]
I just want to ask you, if the exact same people said the same things about ML-DSA, would you react the exact same way? Something doesn’t add up with the urgency as of late.
[/quote]
In a hypothetical world in which Bitcoin used ML-DSA, sure! If we're no longer confident in the security of X, we need to stop using X. This is true for all X.

-------------------------

real-or-random | 2026-12-14 10:02:00 UTC | #50

(About hashed pubkeys:)
[quote="conicalflask, post:33, topic:3588"]
This is defense in depth in practice, and that Satoshi made the mistake of ignoring it with p2pk, and then we replicated that mistake with tr, does not make defense in depth any less real.
[/quote]

Fair, this is useful defense in depth, and that's why I think P2MR makes sense now. But for defense in depth to make sense, you first need proper "defense in shallow". 

[quote="conicalflask, post:33, topic:3588"]
Hashing does, in fact, offer strong protection. It requires that any attack be executable between broadcast and confirmation.
[/quote]

Okay, you can choose to use a JABAO watch-only wallets, not to share your xpub with other parties (which pretty much precludes multisig), and prefer recovery options instead of a signature upgrade. But relying on a (timely) confirmation still doesn't not strong protection.

 - What if the your fee is too low and your transaction never confirms?
 - What if blocks are full and necessarily some transactions will need to wait?
 - What if the attacker controls the nodes you're connected to or your network?
 - What if you use a hardware wallet but the attacker controls the software running on your laptop (and sees your transaction before it confirms)? 
 - What if you as a recipient insist that address reuses is bad practice, but some sender does reuses an address anyway?

I really prefer the assumption that any attack needs ~2^128 computation over the assumption that  any attack is executable between broadcast and confirmation.

-------------------------

conicalflask | 2026-12-14 12:55:16 UTC | #51

To be clear, first: I absolutely support the introduction of new signature types to for the purposes of hardening Bitcoin. I *am* skeptical of the urgency at this moment, but introducing something like SHRINCs optionality as a backup alongside p2mr seems reasonably uncontroversial to me.

My issue is that people have misrepresented by omission the value of hash-based addresses for years, and continue to do so. It doesn't seem that SHRINCs (or any hash-based signature scheme) is going to ever replace ECC in its entirety. If and when we adopt 'PQ' signature schemes as a functional replacement for ECC, the benefits of hash-based addresses will continue to apply.

> not to share your xpub with other parties (which pretty much precludes multisig)

It doesn't. Multisig is beneficial for contexts where it's me alone, it's beneficial for contexts where I can be reasonably confident the people I'm participating with are not well-funded state-level attackers (eg: inheritance spend paths for family), and it's beneficial for contexts where I'm comfortable with a lower degree of security for a smaller amount of coins, for some real functionality (eg: lightning). In few of these scenarios would I *need* to share an xpub. A pub, sure, and of course it would be ideal for that public key to have >=128 bits of security. But in practical, real-world terms, how much I *actually* need is situational.

* If my fee is too low and my transaction never confirms, I can RBF it.
* If blocks are full and necessarily some transactions will need to wait, I can not broadcast the transaction.
* If the attacker controls the nodes I'm connected to, or my network, I can use onion nets, private broadcast, even third party broadcast if I *really* need to.
* I control the software running on my laptop, but if I have a signed transaction on an internet connected device, it's because I'm broadcasting it to the network..?
* If a sender sends to an address I haven't spent from already, no real harm done. If they send to an address I've spent from, despite my asking them not to, I can try to move it to a safe address. If it's stolen in that time, that's the sender's problem.

Of course, these are all for the case where I'm attempting to spend a UTXO via its normal, ECC spend path in an environment where coins are actually being stolen, and don't apply (or only very loosely applies) to recovery spend paths we could deploy in such an environment.

> I really prefer the assumption that any attack needs \~2^128 computation over the assumption that any attack is executable between broadcast and confirmation.

As do I. That doesn't change the basic, obvious fact that if my coins are locked behind a public key which an attacker with a quantum computer, or exploitable asymmetric scheme flaw, doesn't know, they can't attack my coins.

Again: had the Bitcoin client mined to p2pkh rather than p2pk by default in the early years, would people be worried about Satoshi et al's coins being stolen right now?

-------------------------

