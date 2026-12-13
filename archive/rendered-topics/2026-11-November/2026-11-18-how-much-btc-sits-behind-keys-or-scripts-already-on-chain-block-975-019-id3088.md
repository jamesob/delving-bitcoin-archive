# How much BTC sits behind keys or scripts already on chain (block 975,019)

duncan0k | 2026-11-18 03:32:12 UTC | #1

This follows up on https://delvingbitcoin.org/t/standardizing-an-exposure-classification-for-existing-outputs-pre-bip/2866 and adds the reuse counts asked for in the BIP 362 review at https://github.com/bitcoin/bips/pull/2294#discussion_r4469613254.

By the rule below, 7,164,754.12 BTC of the 20,109,207.36 BTC in unspent outputs at block 975,019, 35.6%, sits in outputs whose public key or script is already public.

Each output type has its own rule:

- P2PKH and P2WPKH need their program in `pubkey_hash_index.bin`.
- P2SH counts if its program is in `pubkey_hash_index.bin` or `script_hash_index_20.bin`.
- A P2WSH program has to be in `script_hash_index_32.bin`.
- P2TR, P2PK and bare multisig always count, because the key is in the output script.
- Other forms never count.

The tables hold hashes derived from public keys published on chain and from revealed scripts. P2PK, P2TR and bare multisig, which count by their form alone, hold 1,937,232.46 of the 7,164,754.12 BTC. The other 5,227,521.66 BTC, about 73%, is in P2PKH, P2WPKH, P2SH and P2WSH outputs that count only because their program was found in the tables.

| Output type | Unspent BTC | Key or script public, BTC | Share of type |
| --- | ---: | ---: | ---: |
| P2PKH | 4,502,293.81 | 1,162,510.91 | 25.8% |
| P2WPKH | 8,310,066.71 | 2,137,831.72 | 25.7% |
| P2SH | 3,678,167.10 | 1,177,704.69 | 32.0% |
| P2WSH | 1,678,829.15 | 749,474.34 | 44.6% |
| P2TR | 222,545.28 | 222,545.28 | 100% |
| P2PK | 1,714,618.81 | 1,714,618.81 | 100% |
| Bare multisig | 68.36 | 68.36 | 100% |
| Other | 2,618.15 | 0 | 0% |
| Total | 20,109,207.36 | 7,164,754.12 | 35.6% |

Unspent outputs at block 975,019, rounded to 0.01 BTC; exact amounts and output counts are on the method page. The rule for each type is in the list above the table. The P2SH row includes nested P2WPKH.

In the BIP 362 review, conduition asked "How common is this in the chain history? (reusing a pubkey between P2PK and P2PKH)", and about P2PKH/P2WPKH and "compressed vs uncompressed ECDSA pubkeys". 40,385 keys were paid to as both P2PK and P2PKH. The largest pair, P2PKH and P2WPKH, has 189,857 keys in any encoding on either side. 5,011 keys were paid to as P2PKH or P2WPKH both compressed and uncompressed. These counts cover public keys the scan found on chain by block 975,019, one per x-coordinate and matched in all six encodings; a key counts for a form if any output, spent or not, ever paid to it in that form.

Same-hash reuse was only measured on unspent outputs: 6,927 distinct 20-byte hashes, one serialized key each barring collisions, had unspent outputs under both P2PKH and P2WPKH, 93,972.89 BTC in all, which the P2PKH and P2WPKH rows above already include. For 3,301 of them, holding 49,154.61 BTC, the tables have no match, and a spend from either form would put the key on chain for both.

I built the tables and the UTXO census tool for the BIP 362 draft, but what they count differs from its `EXPOSED_AT_REST`. The differences run both ways, some come down to ambiguities in my own draft and several are unmeasured, so I can't say whether the draft's definition would count more or less. Section 11 of the extraction rules lists them, including cases the draft may not count (some table matches, outputs with no valid key): https://github.com/duncan0k/btc-exposure-index/blob/2a0f4b053cad2ae3dc101a4e4c154ac2b4706f25/docs/extraction-rules.md#11-relation-to-the-bip-362-draft

Some uncounted outputs are `UNDETERMINED` in the draft, so the uncounted set is not its `EXPOSED_ON_SPEND` set either. A key or script behind an uncounted output may still have been disclosed, on chain in a position the rules don't read or off chain. In a random sample of 250 uncounted outputs of each of P2PKH, P2WPKH, P2SH and P2WSH, none carried a scriptPubKey spent from at or before block 975,019 (one-sided 95% upper bound 1.19% for each type). It's a sample, not a full pass, checked through a public Esplora API, independent of the tables.

Code, extraction rules and result files are at https://github.com/duncan0k/btc-exposure-index (commit 2a0f4b0), definitions and verification steps at https://snapshots.ark0.si/method.html, and the tables in one archive of 33,654,024,835 bytes at https://snapshots.ark0.si/btc-exposure-index-975019.tar.zst. A full rescan with the repository's scanner reproduced the tables byte for byte in about 3.9 hours, reading only the blocks on a Bitcoin Core node's best-chain list. The UTXO figures need your own `dumptxoutset` at block 975,019, in the snapshot format version 2 that Bitcoin Core v28.1.0 writes.

If anything in the rules or counts looks wrong, that's useful to hear.

-------------------------

shridlock | 2026-12-05 04:42:19 UTC | #2

i counted the same thing a different way and 3,741 blocks later, at block 978,760. here is how the two line up

| output type | yours, public at 975,019 | mine, spent from at 978,760 | your share | my share |
|----|---:|---:|---:|---:|
| P2PKH | 1,162,510.91 | 1,160,338 | 25.8% | 25.9% |
| P2WPKH | 2,137,831.72 | 2,245,781 | 25.7% | 27.0% |
| P2SH | 1,177,704.69 | 1,153,754 | 32.0% | 31.6% |
| P2WSH | 749,474.34 | 798,011 | 44.6% | 45.6% |
| P2TR | 222,545.28 | 205,975.95 | 100% | 100% |
| P2PK | 1,714,618.81 | 1,709,518.79 | 100% | 100% |
| bare multisig | 68.36 | 67.48 | 100% | 100% |
| all public | 7,164,754.12 | 7,273,447 | 35.6% | 36.1% |
| other, unspent and not counted | 2,618.15 | 2,618.15 |  |  |
| all unspent | 20,109,207.36 | 20,120,897.97 |  |  |

three checks came out. P2PK differs by 5,100.02 BTC, and my node saw 5,100.02 BTC of P2PK spends between the two blocks, 103 outputs. all unspent differs by 11,690.61 BTC, and 3,741 blocks of subsidy are 11,690.63. and other is the same to the cent

my rule is narrower than yours. i count a hash address only if that address itself was spent from, public dataset up to 24 oct and my node after that. i don't match keys across output types, so the hash rows are a floor on my side. 0.77M BTC sit on addresses that held nothing on 24 oct, and i only know nobody spent from them since 22 jan

two things moved in those 26 days. P2TR went down by 16,569 BTC. and P2WPKH on spent from addresses went up by \~108,000 BTC, which is a floor too

-------------------------

duncan0k | 2026-12-05 13:52:29 UTC | #3

Thanks for counting this a different way. I checked the P2PK row by scanning blocks 975,020 to 978,760 on my node, and haven't checked your other rows. Rolling my P2PK total at 975,019 forward through those blocks gives your 978,760 figure to two decimals.

I see 207 P2PK outputs spent in that range, 101 of them created inside it (812,803 sat in all), leaving 106 that were unspent at 975,019. Three of the 106 were created after 24 October: 678 sat in block 973,495, 7,555 sat in block 974,546 and 9,232 sat in block 974,591. One transaction spent all three in block 977,423. That leaves 103 of the 106, same as your count, and both the 106 and the 103 match your spend amount to two decimals. Does your count of P2PK spends include outputs created after 24 October?

-------------------------

shridlock | 2026-12-05 14:51:32 UTC | #4

no, it doesn't, and my line was only part of it. the 103 outputs and 5,100.02 BTC were spends of P2PK outputs that existed at my snapshot on 24 oct, block 972,967. i counted from a list made at that snapshot, so anything created later was not in it. that is the 3 and the 101 you found

here is the full pass on my node, blocks 975,020 to 978,760. 207 P2PK outputs spent, 5,100.02835268 BTC. 103 of them from the list, 5,100.02005 BTC. 3 created after the snapshot and before 975,020, 17,465 satoshi, in the same three blocks as yours and all spent in block 977,423. 101 created and spent inside the range, 812,803 satoshi. the same as yours to the last satoshi

and the roll forward. your total at 975,019 minus the 106 outputs, 5,100.02022465 BTC, plus 40 P2PK outputs created in the range and still unspent at 978,760, 31,300 satoshi, gives 1,709,518.79

one more number from the same pass. 148 P2PK outputs were created between my snapshot and block 978,760, 0.012 BTC in all, the biggest 340,000 satoshi. 44 of them were still unspent at 978,760

-------------------------

sorukumar | 2026-12-10 18:36:09 UTC | #5

@duncan0k I ran the same per-type rules at 975,019 on my own node's index. Here is what I see.

Unspent matches your census exactly, 163,658,747 UTXOs and 20,109,207.36373994 BTC. So does every type, except 21 nonstandard outputs (68,874 sats) that my classifier calls bare multisig.

On exposed BTC I'm 630.07 lower, 7,164,124.05 vs your 7,164,754.12, and it comes from two places.

P2WSH is 109.51 higher on my side, and it looks like your `extraction-rules.md` §11.2 item 3. At 975,019, 12 P2WSH scripts (97 to 1,377 bytes) holding 308 UTXOs and 109.54 BTC have native spends that pass the control-block test, and none of them were revealed any other way. The other 0.03 BTC is 8 UTXOs going the other way, net, which I haven't traced. A check on byte 0 would rule all 12 out. BIP 341's leaf-version footnote lists values that can't be the first byte of a valid P2WSH script, so spends can be classified without the spent output, and none of the 12 starts with one. For tapscript, leaf version 0xc0 gives byte 0 of 0xc0 or 0xc1.

P2PKH, P2WPKH and P2SH are 739.58 lower on my side, and that part is my key table, not yours. It hashes keys only as serialized and reads fewer push positions than your six-encoding tables. On script reveals alone we're within 2 P2SH UTXOs (15,500 sats).

Two more §11.2 items look small from here. For item 6 I sized only the script forms, not the TapLeaf/TapBranch matches: they add 1 P2SH output (5,500 sats) and no P2WSH. For item 2, inside 0xc0 tapscripts, taking every 32-byte push as a key instead of only pushes before CHECKSIG/CHECKSIGVERIFY/CHECKSIGADD adds 18 outputs (0.0049 BTC). My CHECKSIG rule also skips leaves over 200 bytes, so over yours it's at most that.

And at 978,760 my count of hash addresses spent from is the same as @shridlock's in [#3255](https://delvingbitcoin.org/t/a-static-page-that-tells-if-an-addresss-key-is-already-public-and-about-130-000-btc-behind-keys-shown-only-on-bitcoin-cash-and-other-chains/3255): 8,920,673 addresses, 5,361,749 BTC.

-------------------------

duncan0k | 2026-12-12 14:25:54 UTC | #6

Thanks for running the per-type rules on your own index and for the detailed comparison. Item 3 of Section 11.2 covers the case you describe. The scan behind the census classifies spends without looking up the spent output, and its control-block test ignores the first byte, so a native P2WSH spend whose witness script passes that test is processed as a Taproot spend, and the script is not recorded as revealed. Section 11.2 lists it as a difference where the census counts fewer exposed outputs than draft 0.7.0, size not measured; I haven't measured it, so I can't confirm your figure for it. A first-byte check based on BIP 341's leaf-version footnote would keep valid P2WSH scripts out, at the cost of missing Taproot spends with leaf versions outside the recommended set, which consensus allows. The snapshot at 975,019 stays as published, with this item listed among its known differences.

-------------------------

