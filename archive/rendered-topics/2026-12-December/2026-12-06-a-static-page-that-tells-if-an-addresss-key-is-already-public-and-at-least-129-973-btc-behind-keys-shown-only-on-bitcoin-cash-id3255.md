# A static page that tells if an address's key is already public, and at least 129,973 BTC behind keys shown only on Bitcoin Cash

shridlock | 2026-12-06 06:43:44 UTC | #1

in [topic 3197](https://delvingbitcoin.org/t/after-the-joint-statement-what-wallets-should-tell-everyday-users-about-quantum-exposure-right-now/3197) the question was what a user can look at today. i made a page that answers one thing for one address, is its key already public

https://shridlock.github.io/is-my-key-public/

you type an address and, for a kind of address the page knows, get one of four answers. key is on chain, script is on chain, key is public (Taproot), or not in the list. under the field there is a button for each answer that says what it means. if something there is wrong, show me where

### what is behind it

my node at block 978,760. 51,965,403 addresses of the four hash kinds hold coins. for 9,062,350 of them the key or the script is already public, and that is the list. it comes from my node for 2026, the public dataset for the years my node doesn't keep, and Bitcoin Cash. keys shown inside other scripts are found only in part

- 8,920,673 were spent from, so the key or the script is on chain. they hold 5.36M BTC. this fills the gap i left in topic 3197. i wrote there that the real number is between 5.36M and 6.13M, because i had not checked the past of 1,779,675 new addresses. only 16,182 of them were spent from before, with 4,029 BTC. so the number stays 5.36M, as far as the dataset is complete
- 37,856 were never spent from, but their key or script is shown elsewhere on bitcoin's chain. the address of the first block is one of them
- 103,821 were never spent from on bitcoin, but the same key spent on Bitcoin Cash after the split of aug 2017. they hold 129,973 BTC. a count on bitcoin's chain alone calls these keys hidden. it is not one holder, 206 addresses from 100 BTC hold 84,714 of it. my Bitcoin Cash data ends in may 2024 and i read no other fork, so it is a lower bound. forks as a way for keys to get out are in Stewart and others (2018) and in the Chaincode report (2025). Ilie, Karantias and Knottenbelt (2020) counted each chain on its own. i didn't find a count of bitcoin behind keys shown on the other chain. if somebody has it i'd like to compare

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

- anything after block 978,760, and spends that are not in a block yet
- keys that got out off chain, like an extended public key given to a wallet's server, a wallet connected to a web app or a signed message
- forks other than Bitcoin Cash
- keys inside the script of a 3… or long bc1q… address that was never spent from
- "not in the list" also comes out for an address that held no coins at that block, and the page can't tell the two apart

### how i checked it

- my node keeps blocks from jan 2026, older spends come from the public dataset. i took 257,468 addresses that my node saw spending in 2026 and asked the dataset about them. it found 257,448. i looked up the other 20 on my node. none of them was spent from. their key was shown by spending another kind of output, which my scan marks and the dataset doesn't name. so the dataset missed no spend
- for Bitcoin Cash i took 359,918 addresses that spent on bitcoin on 15 jul 2017, before the split. the history up to the split is shared, and all of them are in the Bitcoin Cash data
- 1,405 real addresses of every kind and every answer went through the page and gave the answer i expected
- the list holds no balances and no names, only 6 bytes of SHA-256 of the address text per address. with 6 bytes an address outside the list reads as listed ~3 times in 100 million. everything in it can be recomputed from the chain

the page is one file. its source and the method are at https://github.com/shridlock/is-my-key-public and the list is in the repository next to it. the scripts that built the list are not published yet, and the list is not rebuilt on a schedule yet. MIT, no warranty, and it is not advice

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

