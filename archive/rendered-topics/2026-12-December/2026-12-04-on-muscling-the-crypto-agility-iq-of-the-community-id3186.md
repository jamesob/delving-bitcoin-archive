# On muscling the crypto-agility IQ of the community

ariard | 2026-12-04 15:56:28 UTC | #1

Hello,

Similarly to I guess any veteran bitcoin protocol hacker, over the last weeks I had a bunch of online or in-person chats with bitcoiners, hobbyists bitcoiners or random cryptographers and academic mathematicians, asking me what are my thoughts on the recent advances in AI mathematical works and its implications for Bitcoin cryptosystems. While I would not pretend to be the most expert dev on all the deep technical Bitcoin questions, somehow I'm one of the most expert in Bitcoin things among my own social circles and as such I had to express my thoughts a few times.

At some point, I thought it would be valuable to gather them in some structured post (that I can point to people) and as I think there would be valuable nuggets for the wider Bitcoin community to share them on the list. Go to the third section to have a practical list of open questions wishing to train the "cryptographic" IQ of the Bitcoin community.

## I - On the recent advances of AI-driven cryptanalysis

Let's start by adding a bunch of context, over the last months we have seen breakthrough advances by AI frontier models, them claiming to have solved two Millennium problems, including a bunch of other high ranking mathematical problems. It is yet to be clarified, how much the claimed resolution of those problems have benefited from human operators who had a deep intimacy with the claimed problem structure. The idea of an all-smart universal calculator has been as old as Leibniz's time with his "calculus ratiocinator" \[0\] \[1\].

It sounds at least for some claimed solved problems, we're a bit in the same situation than when the last Fermat proof was shown, there were only twenty mathematicians in the world that were able to understand the full demonstration.

This is changing the game for institutional actors which have as a charter work a mission of ensuring that high valuable information systems are sufficiently secure. Previously, one was able to think how some class of scientific advances could be adversarially exploited as slowly maturing narrow fields, where "known unknowns" were mostly identified and as such dealing with those "known unknowns" was practicable.

Now, it's a brave new world, where apparently we're in the "unknown unknown". Even if the rate of scientific progress moves from now on by a 2x (let's say e.g the theory of numbers), it's a huge difference. There is no doubt that a lot of institutional actors have to go through a transformative phase and one can make the grounded assumption that those actors have to learn again how to operationally deal with a faster rate of scientific advances.

This would be one explanation behind recent sudden institutional advancement, where no real practical finding has been really found, however there is wish to operate with a stronger margin of operational safety, to account for the "unknown unknown".

A second line of explanation, if we're a bit in the Borges's Library now, where there is a potential stack of almost-infinite solutions that has been found by AI frontier models, and that from reading the back cover of a lot of those books the story might "sound serious" however one can only appreciate the quality of the book (or the "mathematical solution") by reading the book in whole \[2\] \[3\].

The sole existence of "sound serious" solutions to cryptanalysis problems might be a source of worry for any institutional actor, and therefore, while not being able to objectively demonstrate it, by fear of competition, arguing for a stronger margin of operational safety.

A third line of explanation can be that some non-public loosely-theoretical cryptanalysis techniques were already known among a community of initiated, and AI frontier model ease the ability to build the empirical conditions to advance on said cryptanalysis techniques. Yes, non-public loosely-theoretical techniques that are never published were already a thing far before the AI age \[4\] \[5\].

## II - On the social and mathematical assumptions underpinning Bitcoin
 
Now the considerations concerning Bitcoin more directly. In my view, Bitcoin is a fascinating anthropological experience, or there is the experience in human history to make a "social order" of which the enforcement relies solely on the hardness of mathematical laws (including for the game theory aspects and the law of large numbers on human behaviors, in average humans are economically rational).

Those mathematical laws are embodied in the real world through the means of cryptosystems (SHA256, ECDSA, etc) and somehow it's what is expressed by one of Bitcoin unofficial motto "vires in numeris" (i.e trust in the numbers backing the cryptography and the numbers of people running a node of the system as it's contributing to the network security).

In my view, the adherence to the mathematical law and the Bitcoin system is somehow a pure subjective choice, an expression of trust in the design of the system, and beyond in the dynamic operations of said system by the multitude of nodes. There is no confidence in a set of privileged "trusted third parties" or said differently once one adhere to Bitcoin's set of axioms, the system is deemed to be self-consistent.

While there have been arguments of formal security made for numerous cryptosystems used by Bitcoin, there is no theoretical proof of the irreversibility of some classes of functions, e.g the ones underpinning Bitcoin's cryptosystems. We only know from heuristical experiments that for some problem (e.g the Discreet Log Problem), it's practically hard to reverse the result of a computation.

In my view, and here there is nothing heterodox expressed, the social trust in Bitcoin as a system is founded on the hardness of its cryptosystems, and any alteration of them, can only undermine the compounded social trust in Bitcoin. Somehow this assertion is practically demonstrated by the numerous conversations Bitcoiners had over the last years about PQ cryptography.

In my opinion, a corollary is that if there is a practical necessity of upgrading the cryptosystems underpinning Bitcoin, it might be possible to choose cryptosystems with equivalent properties (e.g signatures integrity), however there is never a guarantee that the soundness of said novel cryptosystem will ever be \*enough\* to gather sufficient \*social trust\*.

A second corollary, or rather observation is that one can imagine the thought experiment, where due to the most muscular advances in cryptanalysis driven by AI, candidate upgrade cryptosystem kept broken the one after each other, and there will never be enough cryptographic stability for sufficient social trust to compound. There might be some nightmare scenario where Bitcoin collapse under our eyes and we might not be able to do anything practical.

Of course, this is more of a nightmare scenario, the problems underpinning RSA or Elliptic Curves cryptography have been analyzed for more than 40 years. They have deemed hard complexity problems year after year of round of cryptanalysis, and there are problems in the world of physics that are genuinely known to be hard (e.g one can think about Poincare's theory of chaos for the phases transition of a liquid).

One positive outcome of AI-assisting cryptanalysis or mathematical research can be at the opposite a reinforcement in the confidence of the theoretical assumptions underpinning modern cryptosystems.

## III - Open questions aiming to muscle our community crypto-agility IQ

Going down from some Platonician considerations to practical and actionable open questions, that one will classify and take seriously in function of one's level of reasonable paranoia in view of the AI-driven advances in mathematics.

Note the following questions are laid out are very open, and more with a 5 to 10 years timeline in mind, in a world there might be more cryptanalytic advances for teams combining advanced AI capabilities and domain expertise. It's better to acknowledge we're in a situation where there are a lot of unknowns, rather than to pretend to have a false sense of infaillible expertise.

A) What are the core Bitcoin properties held as socially immutable by the community ? Apart from the 21M of Bitcoin, if e.g in the future novels cryptosystems necessitate a significant block size inflation are we as a community fine with it ?  What is the bandwidth / CPU / disk space cost increase that could be asked on the marginal node operator ? Is the 10-min in average block space interval a property held as fundamental of the Bitcoin ecosystem, if there is a need to improve or replace SHA256 ?
 
B) If we have to update some consensus-critical cryptosystems components of Bitcoin, are those components sufficiently logically dissociated from the remaining parts of the software that change can be done relatively smoothly and confidence there won't be unforeseen side effects or at least minimal risks ? Do we have a bill of all the cryptographic dependencies of a Bitcoin full-node ? Not only consensus-wise but also peer-to-peer network wise.

C) Should hybrid security be considered the standard for Bitcoin signature, that is letting a coin be encrypted under a different set of assumptions ? Should we preemptively stack ready-to-deploy cryptosystems of different flavors (isogenies, hash-based, etc), that would have been deemed as sufficiently secure by the community ? A sleeping on the shelf kind of "cryptosystems policy insurance".

D) Should we have similar emergency procedures like Hourglass or temporary flag-day based network freeze (even if one can philosophically despise that kind of solution) ready under the sleeve (i.e with a full BIP, functional code maintained, etc) ? Should we organize "fire drills" among the ecosystem with voluntary participants ?
 
E) In the case of emergency fix at the consensus-level, what is the reasonable timeline on which the ecosystem could move on ? 1 month ? 3 months ? 6 months ? In my experience with the coordinated disclosure of CVE-2021-41591, we didn't have a clear map of all the potentially affected Lightning softwares, having public list of all softwares of a given class and with some significant economic
footprint built in amount can be very valuable.

F) In the future, can we think hypothetically about cryptosystems that would be designed on assumptions and formalisms only developed by AI models and of which the properties could be verified indirectly with Lean or Rocq ? I.e cryptosystems that could not be cognitively apprehended by a human, even with pen and papers ?

Generally, I agree with my Bitcoin peers, that it's a wise move to continue the work on other cryptosystems backed by a different set of assumptions, minding the increase in consensus surface, it sounds as a reasonable anticipation strategy, in the name of mathematical diversity. If mathematical objects are induced from the real-world, each of them shall have a unique structure, which makes it harder for an adversary to break.

Independently, if I'm less worried about CRQC in the near-term, I believe the intellectual work done as a community to support more different cryptosystems is leveling up the common crypto-agility IQ. On this concern, I think it's an end goal on its own, that can only increase the community's confidence to handle exogenous shocks.

All my humble opinions only.

Cheers,
Antoine

OTS hash: d8ed8a0f4276c840eb24e0bd117b0368a1b40c14ded3c1d698980877492ad0ec

PS: This post has \_not\_ been written with the assistance of AI tooling, rather constitutes a summary of one's experience in Bitcoin development and personal knowledge.

\[0\] A look back in mankind's history shows it's not the first time there are anthropological disruption in the mode of access of humans to knowledge, previous ones being e.g the invention of writing (\~ 3500 years before JC) or the invention of the printing press (\~ 1440 after JC).

For a good book on the subject, see Marshall McLuhan's fascinating "The Gutenberg Galaxy: The Making of Typographic Man".

\[1\] About AI psychosis, I think the idea of animate human artifact getting a life of their own is as old as the thousands-year old Greek myth of Talos. And the very idea of one being burnt for stealing the science's secret is similarly the myth of Promotheus (a precursor to Frankenstein's monster you know).

\[2\] Yes it's the Entscheidungproblem from modern logic.

\[3\] There are also types of cryptanalysis that obviously cannot be proved in Lean.

\[4\]  As far as I know all the countries which have a nexus of HPCs / AI frontier labs / a decent cryptanalytic tradition (basically US, UK, France) have in place laws to constrain the diffusion of advanced cryptanalysis means, even if they are selectively enforced. I believe China has such laws too.

The "here the public list of guys who have access to serious private stuff, who are not cryptographers just CEO btw, but we won't tell you what the previous serious stuff is about, but yeah we're painting a public red target on their backs". How to say it sounds a bit odd as an operational practice...

\[5\] I believe it should not be lost sight of that AI frontier companies are also very exposed actors to real advances in cryptography. How do you collect the same data over the Internet to train your model if one cannot guarantee some basic integrity. How do you SSH in your data center to supervise the fine-tuning of your model, if SSH is broken, etc...

-------------------------

Vincent | 2026-12-05 18:34:01 UTC | #2

Antoine, this is my first time in the Philosophy section. It never occurred to me that Bitcoin could run a fire drill. I love this question.

Here’s the drill I’d run. Give a holder exactly the backup their wallet told them to keep. Assume they missed the migration deadline. Now ask them to send their Bitcoin to a destination they choose.

I’d want to know two things. Can they complete the payment? And if someone else can produce a valid signature for the same coin, can that person send it somewhere else?

Record which wallet backups let the holder complete the payment. For each one that fails, write down what the holder needed that their wallet never told them to keep.

That’s what sovereignty means to me here. Someone followed the instructions, kept their backup and missed an announcement. Do they still get to decide where their Bitcoin goes?

-------------------------

liamjackson | 2026-12-05 18:45:46 UTC | #3

One useful distinction for the drill: in Bitcoin today, missing a migration announcement does not, by itself, invalidate old keys or signatures. A new signature scheme added by soft fork leaves existing outputs spendable under old rules unless consensus explicitly deprecates them, which is itself a contentious change. So the second question—can someone else sign the same coin—mostly tests key compromise, not deadline compliance. The drill is still valuable, but it may reveal wallet communication and recovery gaps more than protocol-enforced expiry. It would help to state what the deadline actually enforces in the scenario.

-------------------------

Vincent | 2026-12-05 19:07:54 UTC | #4

Liam, you’re right. I left out what the deadline actually changes. Missing an announcement does nothing to a coin. In my test, the cutoff was a block height. From that height onward, the modified node required two things to spend the Taproot coin I’d selected: a valid signature and a seed proof bound to the exact payment.

I treated someone else being able to sign as a separate assumption. To test what that would let them do, I changed the destination, signed again, and kept the original proof. Stock Bitcoin Core accepted the changed payment. The modified node rejected it.

Your distinction gives me a better drill. Give each holder exactly the backup their wallet told them to keep. Run it once with the new signature scheme available and the old spending rules still in force. Then run it again with an explicit cutoff that requires the extra proof. Who could spend in the first run and lost that ability in the second? What would their wallet have had to tell them to keep?

-------------------------

ariard | 2026-12-06 23:24:51 UTC | #5

For the context, the idea of a "fire drill" has been mentioned few times, e.g during the coordinated disclosure of [CVE-2021-31876](https://bitcoinops.org/en/newsletters/2021/05/12/#cve-2021-31876-discrepancy-between-bip125-and-bitcoin-core-implementation). At the time a defect in bitcoin core mempool policy affected in practice Lightning channels, as an adversarial counterparty was able to attach a non-replaceable junk child and increase the chance of stucking the remote party commitment tx in the networks mempools.

The issue was benign and it s\*cks that the code and the BIP differed, but when the issue was reported on the bitcoin core side, there were some discussions of using the situation as an opportunity to train for a "fire drill" across the ecosystem of L2s (lightning channels, dlcs, multi-party wallets, etc).

The idea of a "fire drill" has been circling back and forth, while in that scenario, it would be a days-long simulation of what happen if a severe fix necessitating to fix multiple pieces of softwares in a coordinated fashion, very frankly I don't believe the ecosystem has the social ressources and mind shares to ever do that kind of exercices seriously (if you're serious in this space, you're already too much busy fixing current shit).

A more humble goal could be to draw a list of all the cryptographic dependencies for each wallet, that way it would be easier to identify and go to reach out to affected stuff in case of issues. Of course, that's the kind of list one can generate with a LLM today (but it's coming with some drawbacks, the privacy leak towards the LLM infra, the "trusting trust" issue, other problems). Think about it like a mental map of the ecosystem wallets dependencies.

-------------------------

gducharme | 2026-12-07 11:55:58 UTC | #6

Regarding point C, I would suggest extending mathematical diversity along a second, orthogonal axis: adversarial institutional diversity.

An actor with a private cryptanalytic advantage may have an incentive to promote a scheme against which it possesses that advantage. We need not assume that any particular standard has been compromised to recognize this as a legitimate threat model.

A composite authorization scheme drawing from independent mathematical families, developed within research ecosystems with competing strategic interests, could reduce exposure to both mathematical breakthroughs and asymmetric institutional knowledge.

For example, combining independently validated Western, Chinese and Russian cryptographic constructions would be worth investigating, provided they also rely on different mathematical assumptions. Institutional origin alone is obviously no guarantee of independence.

More broadly, I think the current situation gives us an opportunity to establish cryptographic agility as a permanent design principle for Bitcoin, rather than treating post-quantum migration as a terminal security objective. We should recognize that the cryptographic threat environment has fundamentally shifted.

I've attempted to formalize these ideas in a short architectural paper:

[Beyond Post-Quantum: Permanent Cryptographic Agility and Adversarial Diversity in Bitcoin](https://geoffreyducharme.substack.com/p/beyond-post-quantum-permanent-cryptographic)

I would be interested in whether institutional independence could become an explicit criterion for evaluating future cryptographic schemes, alongside mathematical security, efficiency and implementation maturity.

-------------------------

ariard | 2026-12-09 00:26:22 UTC | #7

An actor with a private cryptanalytic advantage maneuvering to introduce a scheme against which it possesses an advantage, is never guaranteed that another equally sophisticated actor won't find the advantage due to strong intimacy with the underlying mathematical structure of the scheme. It's math after all so it's a risky calculus. It might have already happened in the non-bitcoin world.

I'm fine and I've visited most of the major countries in the world, some which are quoted. Though realistically, the Bitcoin developer community, that we like or we don't like this fact and here I'm aiming to say something with a neutral tone, has been mostly coming up from Western countries (one can check where past developers meeting did happen to convince oneself of such situation). Therefore, there is a bit more of familiarity with some class of cryptosystems.

To be frank, speaking of diversity of competing strategic interests as a criterion to retain a more diverse set of cryptosystems I'm unsure about the worthiness of it. One should keep a belief in the universality of mathematics, that *A is A* equivalently in the West, in Russia, in China, or whatever. Our criteria of cryptosystem selection should be based on common logic and mathematics, and I think it's philosophically suiting better Bitcoin, that anyone in the world should be able to apprehend its axioms indistinctly of one's origin, or the axiom origins.

In my view, the path forward is more nurturing cryptosystems coming from different mathematical families, systems that any Bitcoiner in the world can evaluate against universal criterias of validity. A  of crowd of cryptographers and Bitcoiners able to reason independently on the soundness of each cryptosystem weighed for adoption will always sounds better to me that a handful of independent institutions doing said evaluation work.

-------------------------

