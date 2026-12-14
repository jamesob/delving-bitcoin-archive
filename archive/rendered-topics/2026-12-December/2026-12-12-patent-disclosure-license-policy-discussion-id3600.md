# Patent disclosure/license policy discussion

ajtowns | 2026-12-12 17:47:00 UTC | #1

@gmaxwell raised patent troll concerns elsewhere:

[quote="gmaxwell, post:12, topic:3559"]
I have for some time refused to use this forum because the forum owner refused to do anything about posters working for patent trolls like nchain salting the forum with covertly patented proposals (e.g. by requiring a royalty free for bitcoin declaration to participate). But unfortunately it looks like important discussions are happening here, so I don’t see a better option:

**IMPORTANT NOTICE**: By responding to my message you hereby grant a nonexclusive, irrevocable (except as below), royalty-free, fully paid-up, worldwide patent license to make, have made, use, sell, offer for sale, and import implementations of Bitcoin (defined as any open and public system stemming from the Bitcoin genesis block) under any patent claims that you or your employer(s) have the authority to license and that are necessarily infringed by implementing any technique you have proposed on this forum, the Bitcoin development list, or in the Bitcoin Core repository. You may, at your option, terminate this license for any party that brings or threatens claims over any implementation of Bitcoin. You further certify that if you have actual knowledge of any patent encumbrance relevant to your proposals, you will disclose it, and agree that concealment of such an encumbrance as part of these standard-setting discussions constitutes serious misconduct. If you do not wish to accept these terms you do not need to respond to this post.
[/quote]

Greg contacted me August 2nd 2024 on this topic proposing a ~400 word "very vague policy sketch". I replied on August 12th 2024 as follows:

#### Compatibility with pseudonymity?
 
> I'm not sure that makes sense here; delving is anon-friendly, so just
faking a new identity to promote your patents would work, and there's
not much organisation here, so even if we knew who it was and had a
signed agreement about patent rights, enforcement probably wouldn't
actually happen.

#### Banning vs disclosure vs ignoring?

> My feeling is that if someone does a post that relies on some patented
BS, it would be better to disclose that, rather than delete the post?
>
> One possibility might be to use the moderation tools to emphasise
(potential) patent encumbrance. Could use the flagging mechanism
[Flag / Something Else / "This seem to fall under nchain's (pending)
patent claims for sticking lead up your butt and clenching really hard
until it turns into gold"] and then add a moderator comment which gets
highlighted in yellow with that info, perhaps.
> 
> But, from what I understand, if you implement something you don't know
is covered by a patent, that's worse than if you do know -- in the
latter case US courts will hit you with wilful infringement and a 3x
multiplier on damages? So maybe ignoring the issue (ie, leaving it to
dedicated experts) is actually better?

#### nChain people in particular

> None of the users stand out to me as being obviously nchain-related,
but it's not like I know of more than a couple of their names in the
first place.  Should be possible for someone who does recongise them
to flag their accounts. Not sure "contracted for nchain in the past"
alone is necessarily "unambiguously bad" rather than merely unambiguously
stupid, so would be nice if there's some evidence that they're personally
a bad actor.

#### Automatic license grants

> I don't see how this would hold up -- easy to have whoever posts about ideas
not actually have sufficient ownership to grant usage rights. So "bob posts on
delving; victor implements patented tech; larry sues victor; victor claims
that the delving terms said larry had to give up rights; court laughs at victor
and puts him in jail 'til he pays larry $bazillions".
> 
> Maybe an alternative approach would be to let *organisations* sign up
to delving, and provide some sort of patent grant along those lines as
part of signing up. Discord lets you set up groups and badges and the
like, so it could be possible to setup badges/similar for "this user is
employed by this company which has signed the patent pledge". Though
that seems like it's reinventing COPA, so perhaps it could just be
"these organisations are part of COPA already" / "this user's employer
has joined the COPA pledge" rather than being a delving-specific thing.
> 
> Outsourcing worrying about this to COPA (or similar) seems like it
would be nice to me; could give someone from COPA mod privilieges to
mark threads that are realistically encumbered by non-pledged patents?
I guess OIN or similar pledges could perhaps count too?

I didn't get any further reply from Greg, so on August 21st [I bumped the "flag" text to explicitly cover potential patent infringement stuff](https://delvingbitcoin.org/t/flagging-posts-topics/1085).

Happy to discuss further if anyone has good suggestions.

-------------------------

ariard | 2026-12-14 03:30:49 UTC | #2

I should be in vacation starting this coming week with upcoming end of year celebrations, so I don't have time for a lengthy post, but yes generally I agree with some of Greg's concerns. I believe one of the reason it has been speculated Schnorr was introduced only after ECDSA in Bitcoin consensus was due to the existence of a patent on the original design that only expired somewhere in 2010. So yes that we like or not those issues can have real impact for Bitcoin development.

On *the pseudonymity reason*, no it doesn't change matters of enforcement (be it both in demand or defense). One to claim any right on a patent would have to refer to an official record of the patent and as such said identity for the record. In EU law, it has been recognized recently that one can act pseudonymously to defend one intellectual rights (in the Bansky case 25th October 2022 EUIPO boards of appeal) and conducting proceedings under a pseudonym has always been more opened under US law, if I remember correctly.

Best would be to force disclosure of any patent right known to be covering some technical matter. That way any patent troll that would lie on rightly holding a patent would *loose the benefit of good faith* which can be useful in IP proceedings matters. Knowing that something is covered, at least the community can knowingly make the choice of using or not the technical matter covered by a patent.

If there is technical element covered by a patent and we ever really need it, one strategy can be to force the patent holder to give a FRAND license to the "Bitcoin community" for using the patent at a very discounted price. That's something complex so not necessarily the most straightforward thing to do (and you have more muscular ways to legally break the arm of a patent troll, if it's necessary).

On the last element on automatic license grant I think we should favor intellectual property rights staying under the ownership or control of an individual contributor. I believe philosophically the idea of open source is to favor individual contributions, or at least be neutral between the contributions made by an individual (e.g the hobbyist academic) or the one made by a corporation (whatever its forms). 

The problem with a construction-like like the COPA pledge as far as I know there is a legal uncertainty on the value of unilateral contractual commitment (there are more of the kind of "forward-looking statements). COPA is also construed under Californian laws, so if you ask to any non-American entity there might not be willing to contribute valuable intellectual property under the COPA terms for that precise reason, even if they would philosophically agree with the idea (I'm fine with the US law depending on the legal question asked, though I have the chance to have some familiarity with the US culture, history and its legal system, go to ask the same to an open-source bitcoin contributor based in Nigeria or India...). 

Now the good thing (well at least to simplify the reasoning), the intellectual property laws are widely harmonized among almost all the juridictions of the world, so having a generic automatic license grant that would be structured to protect the Bitcoin community and avoid patent troll a la nChain would be a positive thing in my opinion.

As it was pointed out by Greg on some [legal-technical discussions](https://news.ycombinator.com/item?id=43058081) (and which is obvious to anyone who has been trained in international private law) is that generally open source license don't have a choice of venue provision. Historically, if I remember correctly it's because originally they aim to offer the most legally neutral possible framework, adapted to a worldwide environment like the global Internet is, however it's not necessarily the wisest in view of real litigation.

One way to solve this question of choice of venue while respecting the open-source spirt could be to have an arbitration provision in the "automatic" license terms themselves. Neutral arbitration that's what people do in international trade since hundreds of years, literally. Going even one step further, it's possible to have open-ended arbitration provisions that in view of the residency / citizenship of the litigants have a geographically and culturally neutral arbitration seat to be designated at the time of the litigation.

In my personal view, building more certainty on that kind of matters is valuable to build a culture of trust that favors a more collaborative spirit among the Bitcoin community, and by consequence a more solid Bitcoin network (anyone can observe it arises during a conversation about some security fixes concerning the future of the network). IMHO.

-------------------------

