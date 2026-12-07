# 2009. a 5 year exit for the early P2PK coins instead of a freeze, and P2PK spend stats 2018-2026

shridlock | 2026-12-06 22:46:01 UTC | #1

this is an idea for what to do with the early P2PK coins if old signatures get broken. it is the first of three parts and the most urgent one, and it needs no new signature scheme. i wouldn't post it if something in it didn't add up for me. if it doesn't add up for you, show me where

how i see the problem. the network can't tell an owner from a thief. it can only tell who knows a secret. the early coins have their key on chain and they are older than wallet seeds. so once that key can be broken there is no secret left, and no proof can sort the owner from the thief

i don't know what form a break would take. but if only the first key is hard and the next ones are cheap, there is no time to react after the first theft. 1.7M BTC sit on these keys, 8.5% of all coins, and without a cap all 44,439 outputs fit into six blocks, about an hour

a freeze is the worst option for me. a real owner can lose his coins forever, and to unfreeze them he would have to prove he is not a hacker. that kills privacy, and privacy is one of the things bitcoin stands on. letting everything go at once is the other bad option. so no freeze, no ID, and never all of it in one day

### the rules

1. a P2PK coin can leave only through a line, under a cap that is shared and not per address. nothing new can be sent to P2PK any more. Hourglass V2 has the same stop, it only lets the rest go back to the script being spent
2. the cap is the stock divided by the time you give it to leave. i take 5 years. today that is 1,709,519 BTC / 262,800 blocks, so i fix the cap at 6.5 BTC per block, the same from start to end. it is a number in the rules and it doesn't follow the stock. the cap doesn't end while P2PK coins are left. 5 years is how long the line is if all of today's coins stand in it at once
3. to stand in the line you put a signed tx on chain as data. it moves the whole coin to your new address. as posted it has one input, the coin, and no time lock, and it isn't carried out yet. anybody can put it there for you and pay for that. nodes check it when it lands, and one that could never go into a block counts for nothing. from then on the coin can go only to that address and in that amount, whoever signs. if two are posted for one coin, the one earlier in the chain wins
4. the order in the line is drawn by the hash of the coin's script, and coins with the same script go by txid and output number. when no coin is next, the waiting coin with the lowest hash becomes next, and it stays next until it opens
5. a coin waits from the block its tx lands in until it opens. every block in which a coin waits adds 6.5 BTC of room. when the room covers the next coin, that coin is open, the room goes down by its size and the line moves on by itself. an open coin can go into any later block and anybody can send its tx. nobody has to act for the line to move, and a tx that nobody mines holds up only its own coin
6. the fee is inside the tx, so it leaves under the cap like the rest and it can't buy a place. the coin can't pay more than one block of room, 6.5 BTC

until a new address type exists the coin goes to a fresh hash address of today's kind. there it is as safe as any coin on a hash address and no more. to spend it again safely you still need the new signatures

so nobody can buy a better place in the line, no miner can push a coin out of it, and nobody can stop the line, because nobody has to act when a turn comes. an owner whose tx is deep in the chain before anybody can sign for his key is safe on the way out, whoever can sign later. he can't change that tx afterwards either, so the new key has to be kept

this step doesn't wait for new signatures, so it can go first and alone. i think it should be active within a year

### why 5 years and not 1 BTC per block

in february Jameson Lopp wrote in the Hourglass V2 thread that 1 BTC per block "is somewhat arbitrary" and that it would be interesting to see "the on-chain statistics of what P2PK UTXO spend volume we have seen in recent years" ([his message](https://gnusha.org/pi/bitcoindev/CADL_X_eb8byZs3VKORoUzaPoBvguSbxJ=KyKifsQFWFqyqHeRA@mail.gmail.com/)). i didn't find anyone who posted them. so i counted. the source is bigquery-public-data.crypto_bitcoin, inputs with type pubkey, and my own node, the one behind [askthetape](https://askthetape.com). i checked the series against my node only from block 975,020, older years are the public dataset as is

| Year | BTC spent from P2PK | of which in inputs of 50 BTC or more |
|----|---:|---:|
| 2018 | 8,029 | 7,751 |
| 2019 | 4,500 | 4,301 |
| 2020 | 6,795 | 6,697 |
| 2021 | 11,824 | 11,254 |
| 2022 | 1,448 | 1,400 |
| 2023 | 1,851 | 1,650 |
| 2024 | 11,725 | 10,200 |
| 2025 | 2,378 | 500 |
| 2026, to 2 Dec | 3,801 | 2,900 |
| 3-4 Dec 2026, to block 978,806 | 6,500 | 6,500 |

from 2018 to 2 dec 2026 it is 52,351 BTC, 5,869 BTC a year, 0.11 BTC per block. then from 3 to 4 dec 2026, between blocks 978,573 and 978,806, 130 block rewards of 50 BTC were spent, each from its own key. 125 of them were mined between 15 dec 2009 and 10 jan 2010

my node at block 978,760 shows 1,709,518.79 BTC in 44,439 P2PK outputs and 37,517 different keys. duncan0k had 1,714,618.81 BTC at block 975,019 ([topic 3088](https://delvingbitcoin.org/t/how-much-btc-sits-behind-keys-or-scripts-already-on-chain-block-975-019/3088)). the difference is 5,100.02 BTC and it matches what P2PK spends moved between those blocks on my node

so the owners' normal flow is small and both caps let it through. the difference shows when somebody can sign for every key. then the cap is the length of the line for everyone, the real owner too. at 1 BTC per block the line is 32.5 years. that is a freeze with another name, and old coins become hostages. at 6.5 it is 5 years. the price is 936 BTC a day, \~2 daily subsidies today and \~4 after the 2028 halving. 5 years is where the early coins come back at the pace the network itself issued new coins in 2020-2024. that was 6.25 BTC per block, \~1.7% of the supply a year, and in 2016-2020 it was 12.5. those 130 rewards alone would take 45 days at 1 BTC per block and 7 days at 6.5

### where it breaks and what i do about it

1. before the rules are active nothing protects anybody. only moving early helps, like whoever moved those 130 rewards. that is true for every proposal i read
2. coins with no owner go to whoever can sign for them. that is the price of no freeze. but they open over 5 years and not in a day. open coins that nobody moves can still move together later. that is the same as moving on time and selling later, and no cap stops it
3. an owner who comes after the thief gets nothing, and once somebody can sign for his key he can't win a race with him. so he has to post his tx before that day
4. who posted first is a race in the first blocks after keys are broken, and the miner of a block picks the order in it. that money goes to miners and nothing is burnt
5. a coin opens whole. the biggest one is 3,233 BTC, it takes about 3.5 days of room, nothing else opens in that time, and then it can go in one block
6. a fee signed years ahead can be too low when the turn comes. then the coin stays open and safe until somebody pays the rest. if the tx was signed to allow it, anybody can add an input of his own and pay. either way nobody can change where the coin goes or how much arrives
7. this covers only the early coins. coins on addresses that were already spent from and Taproot coins have their key on chain too, and nothing here slows them down. part 2 is about the other coins that sleep and part 3 about live coins that don't move in time. i'm working on both and i'll post them when they add up
8. a posted tx can't be changed, by the owner either. a later rule that stops sends to today's addresses or switches old signatures off, like phases A and B of BIP-361, has to leave posted txs alone, or those coins are frozen

### what is not mine

the cap for P2PK and the stop on new P2PK outputs are Hourglass (Hunter Beast and Michael Casey), and Mike Casey called the number a trade off between how quickly the whole set can be liquidated and how long an owner has to wait. the authors of BIP-361 support an Hourglass style limit for P2PK because no rescue is known for those outputs. the earliest claim winning is from Fawkescoin (Bonneau and Miller 2014) and Tim Ruffing (2018). a commitment to a new key signed with the old P2PK key before the break is in Cory Fields' landmines, and in the same thread he said an auction for these coins could work more like a lottery. bnv's quarantine mode on the list (jan 2026) fixes the outputs ahead, signed by the holder, and lets somebody else publish it and pay. Nadav Ivgi (2025) proposed to lock most of a vulnerable coin until heights picked by a deterministic random rule. a budget over all old signatures and fees that count against the limit are in Martin's topic 1929. tying the pace to issuance was said by Garlo Nicon (a share of the coinbase), by Manuel Polavieja on 3 dec ("akin to the mining issuing schedule") and by muneeb on X. Jameson Lopp answered Polavieja that Hourglass rules "can create odd incentives for miners to game the throughput rule", and the line is my answer to that

### what i didn't find anywhere

a cap worked out from the exit time, stock divided by blocks, instead of a round number. and a line under that cap in an order by script hash instead of a fee auction. the signed commitment itself is not new, here it waits for its turn in the line instead of for a number of blocks

### questions

1. does it add up? is there a way for somebody to get out faster than the line lets him, or to hold somebody else back? correct me if i'm wrong
2. the query and the monthly totals are under the fold below. if somebody has a P2PK spend series from his own node i'd like to compare one year. i can post the daily file too
3. is there anything left in the line that a miner or a thief can play with?

[details="the query and monthly totals"]
```sql
-- P2PK spend volume by day since 2018-01-01 (public dataset bigquery-public-data.crypto_bitcoin).
-- 'pubkey' = inputs spending pay-to-pubkey outputs; 'multisig' and 'nonstandard' are included as a control.
SELECT DATE(block_timestamp) AS date_utc, type AS input_type, COUNT(*) AS n_inputs, SUM(value) AS sats,
       COUNTIF(value >= 5000000000) AS n_inputs_ge_50btc, SUM(IF(value >= 5000000000, value, 0)) AS sats_in_inputs_ge_50btc,
       COUNT(DISTINCT block_number) AS n_blocks
FROM `bigquery-public-data.crypto_bitcoin.inputs`
WHERE block_timestamp >= TIMESTAMP('2018-01-01') AND type IN ('pubkey', 'nonstandard', 'multisig')
GROUP BY 1, 2
ORDER BY 1, 2;
```

monthly totals of the rows with type pubkey, from the public dataset as of 4 dec 2026

| month | BTC spent from P2PK | in inputs of 50 BTC or more | inputs |
|----|---:|---:|---:|
| 2018-01 | 4,412.01 | 4,350.12 | 22,522 |
| 2018-02 | 363.74 | 350.01 | 21,506 |
| 2018-03 | 722.20 | 700.05 | 45,796 |
| 2018-04 | 375.73 | 350.05 | 48,085 |
| 2018-05 | 205.87 | 200.00 | 49,528 |
| 2018-06 | 318.51 | 250.00 | 81,018 |
| 2018-07 | 106.47 | 100.00 | 61,563 |
| 2018-08 | 105.88 | 100.00 | 57,112 |
| 2018-09 | 9.14 | 0.00 | 58,145 |
| 2018-10 | 5.94 | 0.00 | 54,991 |
| 2018-11 | 620.91 | 600.06 | 56,113 |
| 2018-12 | 782.24 | 751.03 | 57,822 |
| 2019-01 | 56.23 | 50.00 | 57,863 |
| 2019-02 | 125.28 | 100.00 | 52,851 |
| 2019-03 | 206.38 | 200.22 | 58,721 |
| 2019-04 | 96.97 | 50.00 | 96,549 |
| 2019-05 | 206.03 | 200.17 | 58,638 |
| 2019-06 | 1,592.54 | 1,550.12 | 73,409 |
| 2019-07 | 308.86 | 300.00 | 85,435 |
| 2019-08 | 56.54 | 50.00 | 62,813 |
| 2019-09 | 117.18 | 100.00 | 71,420 |
| 2019-10 | 210.48 | 200.00 | 63,631 |
| 2019-11 | 1,457.25 | 1,450.00 | 57,220 |
| 2019-12 | 65.99 | 50.00 | 69,337 |
| 2020-01 | 5.91 | 0.00 | 59,153 |
| 2020-02 | 62.98 | 50.00 | 63,147 |
| 2020-03 | 1,106.33 | 1,100.00 | 63,325 |
| 2020-04 | 66.69 | 50.00 | 66,531 |
| 2020-05 | 306.29 | 300.00 | 58,191 |
| 2020-06 | 113.12 | 100.00 | 67,446 |
| 2020-07 | 155.76 | 150.00 | 57,657 |
| 2020-08 | 112.86 | 100.00 | 63,554 |
| 2020-09 | 99.90 | 96.76 | 31,276 |
| 2020-10 | 1,358.54 | 1,350.00 | 29,902 |
| 2020-11 | 2,253.47 | 2,250.00 | 33,623 |
| 2020-12 | 1,153.51 | 1,150.01 | 27,933 |
| 2021-01 | 3,862.50 | 3,850.40 | 34,535 |
| 2021-02 | 1,405.39 | 1,400.15 | 30,221 |
| 2021-03 | 1,309.92 | 1,300.69 | 33,598 |
| 2021-04 | 354.71 | 350.24 | 22,244 |
| 2021-05 | 103.95 | 100.00 | 4,994 |
| 2021-06 | 1,175.20 | 1,150.00 | 628 |
| 2021-07 | 50.00 | 50.00 | 53 |
| 2021-08 | 160.04 | 150.54 | 74 |
| 2021-09 | 125.76 | 100.70 | 56 |
| 2021-10 | 825.55 | 550.51 | 56 |
| 2021-11 | 2,401.21 | 2,200.13 | 104 |
| 2021-12 | 50.17 | 50.16 | 47 |
| 2022-01 | 100.08 | 100.06 | 227 |
| 2022-02 | 200.01 | 200.01 | 36 |
| 2022-03 | 41.01 | 0.00 | 54 |
| 2022-04 | 250.01 | 250.00 | 25 |
| 2022-05 | 50.01 | 50.00 | 119 |
| 2022-06 | 301.13 | 300.00 | 486 |
| 2022-07 | 100.15 | 100.00 | 523 |
| 2022-08 | 50.00 | 50.00 | 29 |
| 2022-09 | 100.27 | 100.27 | 73 |
| 2022-10 | 0.01 | 0.00 | 108 |
| 2022-11 | 100.00 | 100.00 | 30 |
| 2022-12 | 155.17 | 150.03 | 52 |
| 2023-01 | 0.01 | 0.00 | 39 |
| 2023-02 | 50.00 | 50.00 | 27 |
| 2023-03 | 50.00 | 50.00 | 30 |
| 2023-04 | 250.02 | 50.00 | 22 |
| 2023-05 | 100.00 | 100.00 | 3 |
| 2023-06 | 201.02 | 200.01 | 760 |
| 2023-07 | 50.11 | 50.00 | 1,072 |
| 2023-08 | 0.00 | 0.00 | 18 |
| 2023-09 | 0.00 | 0.00 | 7 |
| 2023-10 | 0.03 | 0.00 | 276 |
| 2023-11 | 100.00 | 100.00 | 16 |
| 2023-12 | 1,050.00 | 1,050.00 | 21 |
| 2024-01 | 100.00 | 100.00 | 2 |
| 2024-02 | 0.00 | 0.00 | 47 |
| 2024-03 | 5,750.47 | 5,350.40 | 136 |
| 2024-04 | 52.00 | 50.00 | 3 |
| 2024-05 | 2,100.00 | 2,100.00 | 43 |
| 2024-06 | 295.04 | 50.00 | 11 |
| 2024-07 | 0.50 | 0.00 | 6 |
| 2024-08 | 25.02 | 0.00 | 4 |
| 2024-09 | 300.00 | 300.00 | 10 |
| 2024-10 | 51.00 | 50.00 | 8 |
| 2024-11 | 2,800.20 | 2,150.00 | 80 |
| 2024-12 | 251.13 | 50.00 | 16 |
| 2025-01 | 0.00 | 0.00 | 2 |
| 2025-02 | 51.51 | 50.00 | 8 |
| 2025-03 | 325.08 | 0.00 | 17 |
| 2025-04 | 300.03 | 50.00 | 14 |
| 2025-05 | 400.06 | 0.00 | 19 |
| 2025-06 | 50.20 | 50.02 | 539 |
| 2025-07 | 750.10 | 250.00 | 26 |
| 2025-08 | 400.64 | 0.00 | 17 |
| 2025-09 | 0.00 | 0.00 | 3 |
| 2025-10 | 0.00 | 0.00 | 1 |
| 2025-11 | 0.01 | 0.00 | 1 |
| 2025-12 | 100.04 | 100.04 | 7 |
| 2026-01 | 2,000.01 | 2,000.00 | 43 |
| 2026-02 | 50.01 | 50.00 | 2 |
| 2026-03 | 0.01 | 0.00 | 5 |
| 2026-04 | 400.04 | 0.00 | 17 |
| 2026-05 | 0.01 | 0.00 | 1 |
| 2026-06 | 0.00 | 0.00 | 8 |
| 2026-07 | 50.00 | 50.00 | 2 |
| 2026-08 | 50.52 | 50.00 | 16 |
| 2026-09 | 1,100.07 | 600.00 | 63 |
| 2026-10 | 0.24 | 0.00 | 44 |
| 2026-11 | 150.03 | 150.02 | 99 |
| 2026-12, to 4 Dec | 5,700.00 | 5,700.00 | 126 |

[/details]

english isn't my first language. an LLM helps me with the math, the queries and the english. the idea and the decisions are mine and i'll answer myself

-------------------------

Phlebas | 2026-12-05 09:40:04 UTC | #2

[quote="shridlock, post:1, topic:3199"]
a freeze is the worst option for me. a real owner can lose his coins forever, and to unfreeze them he would have to prove he is not a hacker. that kills privacy, and privacy is one of the things bitcoin stands on. letting everything go at once is the other bad option. so no freeze, no ID, and never all of it in one day

[/quote]

Proving that the owner is not a hacker does not kill privacy. Numerous people have proposed solutions for that, including myself. These solutions also preserve the ambiguity around Satoshi’s coins indefinitely. 

https://groups.google.com/g/bitcoin-dev-moderation/c/nedIwLRiFgI/m/1y5blg2eEAAJ

-------------------------

shridlock | 2026-12-05 11:30:22 UTC | #3

your scheme is a freeze. after the fork these coins are frozen, and a coin is unfrozen only if its hash was put on chain before the cutoff. whoever put none there is frozen for good. the first message of your thread calls a permanent freeze "undesirable", and for every coin without that hash your scheme is one

you answered the privacy half of my sentence. the first half is that a real owner can lose his coins forever. in your scheme that is every owner who didn't act before your day, because the proof is made before the freeze or never. you wrote it yourself in january, "I have seen no protocol to prove ownership after a post-quantum freeze for the coins that I’m targeting"

a commitment made before the break is in my post too. rule 3 puts a signed tx on chain, and an owner whose tx is there before anybody can sign for his key is safe. it needs no freeze. for everybody else your scheme adds the freeze. here the owner can still post his tx until somebody else posts one for the coin first, and even then the coin leaves through the line, under the cap. the thief stands in that line too. i wrote that down as the price

from 2018 to block 978,806 \~58,850 BTC were spent from P2PK, \~3% of these coins. 1.7M BTC are still there, and after your fork every one of them is frozen unless its owner moved or committed in time

-------------------------

Phlebas | 2026-12-05 16:04:22 UTC | #4

I understand your objection to a freeze. We disagree on that, and there’s no perfect solution. I was replying specifically to your claim that unfreezing coins kills privacy. Your reply leaves that point unanswered.

-------------------------

shridlock | 2026-12-05 21:13:13 UTC | #5

for an owner who puts his hash on chain before the cutoff your scheme asks for no name and no papers. he shows the preimage. for him my sentence is wrong, it was too wide

i meant the owner who comes after the freeze with no hash on chain. he has the key and nothing else, and after the break a key proves nothing. a freeze can give him only two ends. either some way back that asks who he is, with old files or a court, and that kills privacy. or no way back. your scheme takes the second

so i don't argue about the owner who acted in time. i argue about the one who didn't

-------------------------

Vincent | 2026-12-06 05:38:38 UTC | #6

You counted how much early bitcoin actually moved and invited others to check your numbers. That deserves applause. You also kept asking about the person who hears too late. We care about that person too.

A colleague and I tested that case with a newer wallet. On our private test chain, he restored a Taproot wallet from its 12 words. Even after the test deadline, he could choose where the coins went. His wallet used those words to prove the payment he chose. Changing the address and signing again with just the spending key failed.

Would you be willing to run the same test yourself with a fresh test wallet? We can send you the steps. You may see something we missed.

-------------------------

shridlock | 2026-12-06 06:06:50 UTC | #7

thank you, it is good to read that. and thanks for testing it for real. i think we care about the same person from two sides. you start from the owner who still has his seed, i started from the one who never had one. the seed case is part 3 of my post, and on my side it added up too, i even counted what it costs in block space. what held parts 2 and 3 back was the coins with no seed. send the steps, i'd like to read them. i won't run a patched node on my machines, but i'll check your rule against mine and tell you where the two differ

-------------------------

shridlock | 2026-12-07 01:27:59 UTC | #8

one more count for this topic

i read Bitcoin Cash with my own node up to 6 dec 2026 and looked at the P2PK coins that were unspent on bitcoin at block 978,760 (4 dec). Bitcoin SV and the other forks are not read

1,087 of them are block rewards of 2011 and 2012. for 23 of these, 1,153.54 BTC, the copy on Bitcoin Cash was spent between 15 jan and 28 jun 2020, and the keys signed nothing else there. so on bitcoin these coins look abandoned, and somebody held their keys in 2020. it may be one person, the spends came in four groups

32,845 are rewards of 2009 and 2010, on as many keys, with 1,642,150 BTC. none was spent on Bitcoin Cash and none of the keys signed there. 21,923 of them are on Sergio Lerner's list, which covers the first 50,000 blocks, so much of this zero may be one miner. and the zero can't tell a lost key from an owner who waits. since that block 211 of these rewards, 10,550 BTC, moved on bitcoin (up to block 979,094), and their keys had not signed on Bitcoin Cash either

so "has not moved" is a bad test for "has no owner". a freeze locks such owners out on a date the rule sets, even if no key is ever broken. under the cap in my first post nothing is taken until somebody else can sign for the key, and an owner who posted his tx before that day only waits in the line

i also fixed a date in the first post. block 978,806 is from 4 dec, so the row is 3-4 dec

-------------------------

