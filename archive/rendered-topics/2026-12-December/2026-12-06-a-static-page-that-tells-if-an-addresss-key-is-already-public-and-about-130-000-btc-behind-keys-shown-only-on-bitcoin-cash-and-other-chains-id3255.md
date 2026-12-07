# A static page that tells if an address's key is already public, and about 130,000 BTC behind keys shown only on Bitcoin Cash and other chains

shridlock | 2026-12-07 08:01:30 UTC | #1

in [topic 3197](https://delvingbitcoin.org/t/after-the-joint-statement-what-wallets-should-tell-everyday-users-about-quantum-exposure-right-now/3197) the question was what a user can look at today. i made a page that answers one thing for one address, is its key already public

https://shridlock.github.io/is-my-key-public/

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

the page is one file. its source and the method are at https://github.com/shridlock/is-my-key-public and the list is in the repository next to it. the code that builds the list is in the first of them too, its input sets are not uploaded yet. my node has a weekly job that builds a new list, and for now i put it on GitHub by hand. MIT, no warranty, and it is not advice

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

