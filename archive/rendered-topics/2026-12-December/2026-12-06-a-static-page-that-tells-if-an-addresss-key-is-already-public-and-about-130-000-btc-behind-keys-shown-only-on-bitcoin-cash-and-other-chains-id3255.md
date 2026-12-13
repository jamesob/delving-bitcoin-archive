# A static page that tells if an address's key is already public, and about 130,000 BTC behind keys shown only on Bitcoin Cash and other chains

shridlock | 2026-12-07 16:37:50 UTC | #1

in [topic 3197](https://delvingbitcoin.org/t/after-the-joint-statement-what-wallets-should-tell-everyday-users-about-quantum-exposure-right-now/3197) the question was what a user can look at today. i made a page that answers one thing for one address, is its key already public

https://shridlock.github.io/is-my-key-public/

![image|583x500](upload://s1ajOi9pDADNPGdR8XvklyiSh71.png)

you type an address and, for a kind of address the page knows, get one of four answers. key is on chain, script is on chain, key is public (Taproot), or not in the list. under the field there is a button for each answer that says what it means. if something there is wrong, show me where

### update 7 dec 2026

the first list was at block 978,760. on 7 dec the list is at block 979,107, and the page shows the block of the list it uses. Bitcoin Cash is read by my own node up to 6 dec 2026, and Litecoin, Dogecoin, Dash and Zcash from public datasets, each up to its own date. the code that builds the list is in the repository of the page now, and so is a script that checks an address with the network off. what changed and the new numbers are in my post of 7 dec below. the numbers in this post are those of the first list

### what is behind it

my node at block 978,760. 51,965,403 addresses of the four hash kinds hold coins. for 9,062,350 of them the key or the script is already public, and that is the list. it comes from my node for 2026, the public dataset for the years my node doesn't keep, and Bitcoin Cash. keys shown inside other scripts are found only in part

- 8,920,673 were spent from, so the key or the script is on chain. they hold 5.36M BTC. this fills the gap i left in topic 3197. i wrote there that the real number is between 5.36M and 6.13M, because i had not checked the past of 1,779,675 new addresses. only 16,182 of them were spent from before, with 4,029 BTC. so the number stays 5.36M, as far as the dataset is complete
- 37,856 were never spent from, but their key or script is shown elsewhere on bitcoin's chain. the address of the first block is one of them
- 103,821 were never spent from on bitcoin, but the same key spent on Bitcoin Cash after the split of aug 2017. they hold 129,973 BTC. a count on bitcoin's chain alone calls these keys hidden. it is not one holder, 206 addresses from 100 BTC hold 84,714 of it. for the first list my Bitcoin Cash data ended in may 2024 and i had read no other chain. it is still a lower bound, Bitcoin SV, eCash, Bitcoin Gold and the smaller forks are not read. forks as a way for keys to get out are in Stewart and others (2018) and in the Chaincode report (2025). Ilie, Karantias and Knottenbelt (2020) counted each chain on its own. i didn't find a count of bitcoin behind keys shown on the other chain. if somebody has it i'd like to compare

Taproot is not in the list. the page answers it from the kind of address

### what leaves your browser

this is why i think it is safe to type an address there. three things

1. there is no server of mine. the page and the list are static files on GitHub Pages. i get no logs, and there are no counters and no cookies
2. the first lines of the page make the browser refuse outside code and any background request except to the folder of the list. that doesn't stop a page from opening another site with your address in the link, so this line alone proves nothing
3. the test is that the page works with the network off. it holds for the page as served that day, and its SHA-256 is in the repository. the steps
   - open the page in a private window
   - press "Download the whole list" and wait until it says the list is loaded, it is 54 MB
   - turn the network off
   - type the address and read the answer
   - close all private windows and only then turn the network back on

without those steps the page fetches one piece of the list out of 4,096, picked by the first three hex digits of a hash of the address. all pieces have the same size, also after the host compresses them. GitHub and its CDN see your IP, the time, your browser's headers and which piece, that is 12 bits of a hash of the address. for more than one address of one wallet use the whole list

the page asks for an address and nothing else. if you type a seed phrase or a private key and press Check, it clears the field and says so. nobody should type those into any checker

### what it cannot see

- anything after the block of the list, and spends that are not in a block yet
- keys that got out off chain, like an extended public key given to a wallet's server, a wallet connected to a web app or a signed message
- chains that were not read for the list
- keys inside the script of a 3… or long bc1q… address that was never spent from
- "not in the list" also comes out for an address that held no coins at that block, and the page can't tell the two apart

### how i checked it

- my node keeps blocks from jan 2026, older spends come from the public dataset. i took 257,468 addresses that my node saw spending in 2026 and asked the dataset about them. it found 257,448. i looked up the other 20 on my node. none of them was spent from. their key was shown by spending another kind of output, which my scan marks and the dataset doesn't name. so the dataset missed no spend
- for Bitcoin Cash i took 359,918 addresses that spent on bitcoin on 15 jul 2017, before the split. the history up to the split is shared, and all of them are in the Bitcoin Cash data
- 1,405 real addresses of every kind and every answer went through the page and gave the answer i expected
- the list holds no balances and no names, only 6 bytes of SHA-256 of the address text per address. with 6 bytes an address outside the list reads as listed ~3 times in 100 million. everything in it can be recomputed from the chain

the page is one file. its source and the method are at https://github.com/shridlock/is-my-key-public and the list is in the repository next to it. the code that builds the list is in the first of them too, and its input sets, 20.3 GB, are files of the release sets-979107 there. my node has a weekly job that builds a new list, and for now i put it on GitHub by hand. MIT, no warranty, and it is not advice

english isn't my first language. an LLM helps me with the code, the queries and the english. the idea and the decisions are mine and i'll answer myself

-------------------------

Anzus_GemWallet | 2026-12-06 09:24:51 UTC | #2

Thanks for following up on this, and for closing the 5.36M vs 6.13M gap. The Bitcoin Cash finding is the part I didn't expect. From the support side, I'd guess many of those are people who claimed BCH in 2017 by importing their Bitcoin seed or keys into a BCH wallet and never realised that exposed their BTC key too. That's worth knowing when someone asks "I've never spent from this address, am I fine?"

-------------------------

shridlock | 2026-12-06 14:53:55 UTC | #3

i checked your guess against the data. by coins it fits almost all of it, by addresses about six in ten

63,942 of the 103,821 addresses still hold a coin from before the split, so there was Bitcoin Cash on them to take. they hold 123,161 of the 129,973 BTC. 60,040 of them spent on Bitcoin Cash only once up to may 2024, and 38,663 of those did it in 2017. that looks like what you describe, take the fork coins once and leave

most of the BTC is on a few of these. 1,569 addresses hold coins from before and from after the split, 95,155 BTC

the other 39,879 addresses were empty at the split. the same key spent on Bitcoin Cash after it, for 10,078 of them the last time in 2022 or after. one thing stands out. for 69% of them the first bitcoin came in the same year as the key's first spend on Bitcoin Cash, random pairs would give 14%. to me that looks like bitcoin sent to a Bitcoin Cash address by mistake, the old address format is the same, or one seed used for both coins. does support see either of these?

so for support i'd ask more than "did you claim". was this seed or key ever in a wallet that held Bitcoin Cash, and was anything sent from it there

my Bitcoin Cash data ends on 13 may 2024

-------------------------

Anzus_GemWallet | 2026-12-07 02:31:37 UTC | #4

Thanks for checking it, that's a cleaner answer than my guess.

Yes, we see both. Sending to the wrong chain because the legacy formats look identical is one of the most common BCH tickets. I wrote up the address mix-ups we see on BCH Research last month, and it goes both ways. Shared keys are less visible to us, because they depend on the wallet. A wallet that derives Bitcoin Cash on its own coin type (145) gives different keys from the same seed, while one that reuses Bitcoin's path, or a key imported into both, shares them. In Gem they're separate paths, so one seed holding both coins doesn't share keys. Older split-era setups are where I'd expect most of your 40K.

Agreed on the support question. "Did you ever use this seed or key in a Bitcoin Cash wallet, and did you send anything from it there?" is a better question than "did you claim".

-------------------------

shridlock | 2026-12-07 08:02:12 UTC | #5

update, what changed since the first post

the list is not a snapshot any more. my node has a weekly job that builds a new one, and for now i put it on GitHub by hand. it is at block 979,107 now

the Bitcoin Cash part no longer stands only on the public dataset that ends in may 2024. i ran a Bitcoin Cash node once, read every block from the split to block 980,570 (6 dec 2026) and removed the node. on the blocks both sources cover, the node names all 10,000,006 script addresses of the dataset and 55,685,060 of its 55,907,646 key addresses. the other 222,586 are keys the node didn't name: 222,585 in spends of bare multisig in three blocks of 2 feb 2018, and one in pay-to-pubkey spends of 2 aug 2017. in both kinds the key is in the spent output and not in the input. i kept them from the dataset, and all of them are shown on bitcoin's own chain too. the node names no key address that the dataset doesn't have, and 563 script addresses of a newer kind that the dataset writes another way

the first post said 103,821 addresses and 129,973 BTC at block 978,760. i counted again at block 979,074 (6 dec). by then 1,033 BTC of those had moved on bitcoin, net, so the dataset alone gives 103,660 addresses and 128,941 BTC behind keys shown on Bitcoin Cash and never on bitcoin. with the blocks after may 2024 it is 108,251 addresses and 129,583 BTC. @Anzus_GemWallet my reply to you stopped at may 2024, this is the rest: 4,591 of these addresses are new since then, with 642 BTC. so it still happens

i count addresses that were inputs of the same Bitcoin Cash transaction as one owner. that way the 108,251 addresses belong to no more than about 71,000 owners. 33 of them hold half of the BTC and 24 hold 1,000 BTC or more each

four more chains where the same key can sign are read from public datasets: Litecoin, Dogecoin, Dash and Zcash. at the same block they add 3,529 addresses and 130 BTC, so in all it is 111,780 addresses and 129,713 BTC behind keys shown on another chain and never on bitcoin. each chain is read up to its own date, and for a 1… or short bc1q… address the page prints those dates with the answer

the code that builds the list is in the repo of the page, folder list/. the scripts that made its input sets are not there yet, and the sets, about 20 GB, are not uploaded yet. so for now nobody can rebuild the same list without me. what you can check today: the 4,096 pieces add up to all.bin, the SHA-256 of all.bin is the one in the table in the README of the list, and any address you know against your own node

there is also a script that checks an address with the network off, folder offline_check/. one file, standard python, about 290 lines. read it before you run it

not read: Bitcoin SV, eCash, Bitcoin Gold and the smaller forks. so all of it is still a lower bound

-------------------------

hellostranger | 2026-12-07 12:53:25 UTC | #6

Props for keeping this going. A weekly list, a full Bitcoin Cash node read and an offline script would  be really useful for people.

Two suggestions:

1. Labels. In 3197 the Gem team asked whether wallets should show BIP 362 levels. Your four answers map closely onto them: "key is on chain" and "script is on chain" are keys revealed by a spend, "key is public (Taproot)" is EXPOSED_AT_REST, and "not in the list" is the closest thing to NOT_EXPOSED. If the explain button named the BIP 362 level next to your plain words, wallets that adopt BIP 362 (bitcoin/bips#2294) and your page would tell a user the same thing. The other-chain case is the one BIP 362 doesn't cover, since it reads only bitcoin's chain. Your numbers make a good case for it to say so in its Limitations, next to the off-chain disclosures it already mentions there.

2. The piece fetch. Fetching one of 4,096 pieces by the first three hex digits tells GitHub 12 bits of the address hash, together with the visitor's IP. A one-line note on the page that someone checking many addresses from one IP leaks more than one lookup would make the trade-off more obvious.

3. Comparison. I'm building a per-key census on my own node with a classifier that matches 142 of 145 BIP 362 reference vectors. Once it runs, I'll post per-key and per-output counts at a stated block, so we can compare like for like with your list for the bitcoin-only part.

Louise
Stranger

-------------------------

Anzus_GemWallet | 2026-12-07 14:02:00 UTC | #7

Thanks for following up on it. 4,591 new addresses since May 2024 is the useful part for support. It means this isn't a 2017 split leftover, it still happens today, most likely through the mistaken sends and shared-key setups you described. That's worth telling users who assume "never spent from" means "never exposed".

@hellostranger, the BIP 362 mapping would help us too. A wallet label and a lookup page using the same level names would make the answer much easier to explain to users.

-------------------------

shridlock | 2026-12-07 19:39:38 UTC | #8

thanks to both of you. @hellostranger all three help, the comparison is the one i want most. @Anzus_GemWallet the part on the labels is for your question too

on the labels, i checked them against the draft at the head of the PR, version 0.8.0. "key is on chain" for a reason on bitcoin's chain and "script is on chain" are EXPOSED_AT_REST by the derived condition, a confirmed transaction revealed the key or the script. "key is public" is EXPOSED_AT_REST by the structural one, as you wrote. "not in the list" is where i read it differently. it is not NOT_EXPOSED, the draft keeps that level for output types whose rules need a post-quantum signature on every spending path and says no deployed type qualifies. it is not EXPOSED_ON_SPEND from my data either. that level needs the derived condition checked against every confirmed transaction, and my list doesn't check all of it, the gaps are below. so by the fail-closed rule it is UNDETERMINED, and EXPOSED_ON_SPEND is the best it could be. the page also says "not in the list" for an address with no coins

so today three of the four explain buttons could name a level honestly, and for "not in the list" that level is UNDETERMINED. "key is on chain" can't, it mixes two reasons, a key shown only on another chain is not EXPOSED_AT_REST in the draft

you're right that the levels don't cover the other chains. the draft names them though, under Out-of-Band Disclosure, as "spends on a fork that shares Bitcoin's UTXO history" and reuse of the key on other protocols. it puts them outside the classification and asks to report them as a separate signal, labelled as not chain-derived. my page doesn't do that. it gives the same "key is on chain" for a key shown on bitcoin and for a key shown only on another chain. what my count adds is a size for it, 111,779 addresses with 129,693 BTC at block 979,107 whose key my list finds on another chain and not on bitcoin's. chains i haven't read would add to it, and the gaps below take some away, 140 of them with 29 BTC had the same key spent on bitcoin from its other address form

here is what i know will make your census and my list differ on the bitcoin part. the list has P2PKH, P2SH, P2WPKH and P2WSH addresses only, no P2PK, no bare multisig, no Taproot. it counts addresses that hold coins at the block, one per scriptPubKey. it doesn't apply the P2SH-P2WPKH rule, so a 3… address never spent from reads "not in the list" even when the key it wraps is published. it matches a key only in the encoding it was published in, not the other five, and it doesn't match 32-byte x-only keys. a script spent as P2WSH doesn't bring in the 3… addresses of the same script. a script spent behind a 3… address, plain or as P2SH-P2WSH, doesn't bring in its P2WSH address, at block 979,107 that leaves out 144 addresses with 2,979 BTC. the public dataset names only the spent address and the keys of P2PK and bare multisig. so where my list has a spend only from the dataset, a key spent from a 1… address doesn't bring in the short bc1q… address of the same key, nor the other way round. that leaves out 6,391 addresses with 552 BTC. and before 2026 a key shown only inside a spent 3… or long bc1q… script is missing. at block 979,107 the list has 8,953,061 addresses with 4,989,525 BTC for a reason on bitcoin's chain: 3,865,678 P2PKH, 1,042,848 P2SH, 3,948,349 P2WPKH and 96,186 P2WSH. if your census can run at that block, these are the numbers to compare. if not, my node is set to build the next list on 13 dec

the two gaps i gave numbers for i can close with the data i have. i changed the builder and ran it on the data of block 979,107, it brings in those 6,535 addresses with 3,531 BTC, and the next list will have them. the others need keys and scripts of old spends that my node doesn't keep

on the 12 bits, the page says it under "Who sees what": several addresses of one wallet checked from one place can single the wallet out, so for more than one address use the whole list

two changes since my post above. the sets of the list for block 979,107 are uploaded now, 20.3 GB, as files of the release sets-979107 in the repo of the page, and the scripts that merged six of them and read Bitcoin Cash from my node are in list/sets/. from the sets, the code in the repo and a snapshot of my node i built that list again in an empty folder and got the same SHA-256. i don't know of anyone else who has run it. what it doesn't show is that the sets are right, it takes them as they are. one of them, prev_btc.bin, the addresses earlier lists held for a reason on bitcoin's chain, holds every address the build listed for that reason, so on that side the rebuild can't disagree. without that file the other sets give all but 2,468 of the 9,064,840 addresses, those are in the list only because earlier lists held them. the scripts that took the exports from the public datasets, the exported files and the scripts and files of the first list are not there, and some scripts in list/sets/ read those files

### update 7 dec 2026, 18:52 UTC

the list is at block 979,179 now, 9,075,386 addresses. the two gaps i gave numbers for are closed in it, and a third of the same kind. a key shown by a spend from the 3… address that wraps it now brings in the 1… and short bc1q… addresses of that key. the other way round is still open, a 3… address that was never spent from is not found by the key it wraps. on this list the rule brings in 7,862 addresses. on the data of block 979,107 it was 7,869 with 3,818 BTC, 144 of them P2WSH with 2,979 BTC and 1,334 with 287 BTC from the third. addresses whose key my list finds only on another chain are now 111,631 with 129,653 BTC. the rule is in list/ of the repository of the page

-------------------------

hellostranger | 2026-12-08 11:05:09 UTC | #9

@shridlock nice one for the update and for working through the labels, agree on not_listed as UNDETERMINED and on keeping "shown only on another chain" as its own signal rather than a chain-derived one.

Since your mapping already matches BIP-362 would you take a small PR that adds a level and a reason to each entry in your list file? Then a wallet could read your list and show the same words as your page.

I'll run it at 979,107 so the Bitcoin-only part compares like for like. Once it's done would you be up for reproducing it on your node? I can share the per-key BIP-362 classifier with you privately ahead of its release, and we could post the numbers together?

-------------------------

shridlock | 2026-12-08 14:58:10 UTC | #10

glad you read the levels the same way

people type their address into the page, so the page, the list and the code that builds it i keep to my own commits. a wallet needs no PR to show the same words as the page, it can read the list as it is. the format is in the readme and offline_check.py gives the four answers from it. the whole list is safer than pieces, several pieces asked from one place can single a wallet out

a level per entry adds little. three of the four answers map to a level as in my last post, and "key is public" and "not in the list" have no entry to carry one. "key is on chain" can't name a level, it covers a key shown on bitcoin and one shown only on another chain

my numbers at 979,107 by address kind are in that post too. thanks for offering the classifier, i'd rather keep the two counts apart, each from its own code. once yours are up they can sit side by side

-------------------------

LearnBitcoin.com | 2026-12-08 17:02:14 UTC | #11

You asked in your first post whether anyone had a count to compare with. Here is one.

We run ChainQuery, which keeps its own list of addresses whose key or script a spend has revealed, built from our own walk of the chain. I compared it with your list address by address: our UTXO snapshot at block 978,978 against your list for block 979,179, read through its published fingerprints.

Of 52,005,813 funded P2PKH, P2SH, P2WPKH and P2WSH addresses:

* 8,864,921 addresses with 5,262,279 BTC are in both lists.
* 61,435 addresses with 90,982 BTC differ only because of the 201 blocks between the two snapshots. 
* 155,995 addresses with 130,640 BTC are in your list and not in ours, and were never spent from on Bitcoin. Those are your keys shown on other chains and your other-address-forms rule. 
* 3,283 addresses with 3,036 BTC are spent-from P2SH and P2WSH addresses that we leave out on purpose, because we count a revealed script only if it holds a public key and a CHECKSIG.

So where the two lists look at the same thing, they agree, and the gap is in our list: about 130,600 BTC exposed on other chains. ChainQuery's exposure report now says so and points to your work.

-------------------------

shridlock | 2026-12-08 19:42:36 UTC | #12

thanks, this is the comparison i asked for, and address by address is more than i hoped for. i read the report too, thanks for pointing to the list

my split of your third line. 111,631 addresses on the list for block 979,179 have a key that my list finds only on another chain. they hold 129,653 BTC at my block and 129,503 at yours, one of them got 150 BTC in between. so of your 130,640 BTC about 129,500 is other chains, and by my list the rest, about 1,100 BTC, is on bitcoin itself: addresses never spent from whose key or script is on bitcoin's chain anyway, in an output script or in a spend from another address

one thing on the fourth line. two P2WSH addresses in my list hold 2,976 BTC between them and were never spent from. each script is a 2-of-3 multisig, a spend from the 3… address of the same script showed it in aug 2019. your third line has no room for them, so i think they are in your fourth. if they are, most of its 3,036 BTC is not on spent-from addresses and not a script without a key, it is a multisig behind another address form. can you look?

for the rest of that line, yes. my list doesn't look inside a script, if a spend showed it the address is in

-------------------------

sorukumar | 2026-12-10 19:06:08 UTC | #13

here's the comparison at 979,107. My node keeps full history, so I also sized the gaps you said need old spends. Like your list, mine matches an input key only in the encoding it was published in.

I get 8,971,692 addresses with 4,994,094.21 BTC, about 752 BTC more than your list plus the other-forms rule. Four gaps account for about 724 of it.

P2SH: own-spent is identical, 1,042,848. My key/script count is 4,337 higher, exactly your two open 3… gaps: 4,126 addresses never spent from whose wrapped key is public (546.10 BTC), and 211 whose script was shown by a P2WSH spend (1.57 BTC).

P2WSH: 96,328 here, 96,330 with your other-forms rule.

P2PKH + P2WPKH: 7,828,179 here vs 7,821,752 with the rule, 6,427 more. Keys shown only inside a P2SH or P2WSH script, first before block 933,344: at most 5,480 addresses, 173.49 BTC (fewer if the key showed up in a script again later, where your node sees it). Keys shown only as x-only keys, in Taproot outputs or tapscripts: 966 addresses, 2.40 BTC.

The first 3… gap doesn't need old spends. For 3,936 of the 4,126 (530.87 of 546.10 BTC) the wrapped key was shown by a spend from its own 1… or short bc1q… address, all but 2 of them within your dataset. The 3… address commits to `HASH160(0x00 0x14 <key hash>)`, and the spent address already gives the key hash. Your Bitcoin set keeps only fingerprints of the address text, so this means decoding the dataset's addresses again, as you already do for the other chains. For new blocks, your node already has the key hash where it writes a key's fingerprints, so the 3… one can go next to them.

-------------------------

shridlock | 2026-12-13 04:20:57 UTC | #14

thanks for running it at the same block. your 1,042,848 own-spent 3… from full history is the same as mine from the dataset, i couldn't check that from my node

first the 28 BTC that your four lines leave of the 752. that gap is on my side. in my post of 7 dec i wrote that 140 addresses with 29 BTC, which my list holds for another chain, had the same key spent on bitcoin from another address form. with the third form it is 144 with 29.07 BTC (other addresses than the 144 P2WSH). the 7,869 counts only what the rule brings into the list, so they were in neither of the two numbers you added. with them the bitcoin part with the rule is 8,961,074 addresses with 4,993,372.05 BTC at 979,107. between us 722.16 BTC are left, your four lines make 723.56

the gaps that need old spends i sized too in the meantime. i ran one pass over the whole history, blocks 0 to 979,085, read from a public copy of the chain, every block checked against the headers of my node. for the addresses with coins at block 979,179 it finds 13,205 that the list of that block doesn't have, with 1,331.76 BTC. they are in the list from today, block 979,912. all but 15 held those coins at 979,107 already, so i put them next to your lines

- 3… that wraps a key shown elsewhere: 5,306 with 570.51 BTC, you 4,126 with 546.10
- 3… whose script a spend of another form showed: 210 with 1.57, you 211 with 1.57
- 1… and short bc1q…, key inside a script: 5,305 with 171.15, you at most 5,480 with 173.49
- 1… and short bc1q…, key shown as x-only: 984 with 2.29, you 966 with 2.40
- 1… and short bc1q…, key on the witness stack or in the scriptSig of another kind of spend: 750 with 4.35
- 1… and short bc1q…, key shown only in the other length, 33 bytes when the address is of the 65 or the other way round: 631 with 581.87
- and 19 more with 0.02 BTC

the last two lines i think you don't have. your key addresses are 6,283 over mine (with the rule and the 144), 966 of them x-only, so 5,317 are left for a key inside a script. mine are 5,305. in the last line 519.71 BTC is one address, its key was spent in 65 bytes in block 501,886 and the coins sit on the address of the 33-byte key

my first line has 1,180 more than yours. of the whole line 112 come through an x-only key. from the rest i checked the 20 largest and 80 at random. of the 80, 63 are like your 3,936, a spend from the key's own 1… or short bc1q… address showed it. in 14 the key is only an item on the witness stack of a script spend, its own 1… and short bc1q… addresses were never spent from. one example is c697a09a583142e134c4fd7955cffedf91200f073194645b6a85fcccdfd0362f in block 970,707. the input is P2SH-P2WSH, the script holds hashes of keys, two keys come on the stack, and the third output pays 693 sat to the 3… that wraps the first key. 14 in 80 would be about 900 of mine, and in yours 190 are not from the key's own address. so i think your key table doesn't read the witness stack of script spends, and most of the 750 above come from there too. of the other 3, two keys sit inside a script and one was published in 65 bytes while the 3… wraps the 33. one of the 20 largest is like that last one, 14.84 BTC

the 2 P2WSH between us are probably two of mine, 19,000 and 15,000 sat, never spent from. they have been on my list since an earlier build. the dataset, my node and the pass don't show their script

on the 3… rule you're right both times. for new blocks the code that reads them (list/keytool.c) writes the 1… and short bc1q… fingerprints of a key and not the 3… one. i changed that on my node today. for old blocks the pass did it in place of the dataset. but the pass only holds addresses that had coins at block 979,179, and new ones keep coming: 133 of the 13,205 got their first coins in the 1,008 blocks before it, 36 of them 3… with 5.34 of the 6.53 BTC. a 3… fingerprint for every key hash the dataset names, the way you describe it, wouldn't have that limit. i haven't built that set

-------------------------

