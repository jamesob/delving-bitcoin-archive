# SHRINCS: subaccounts for stateful signatures after a seed restore

sjors | 2026-12-14 12:44:35 UTC | #1

People seem reluctant about stateless signing for SHRINCS. There's also the common suggestion of only using a single static key. I think we should fully embrace stateless signing, and there's no need for key reuse.

A SHRINCS wallet restored from its seed has the keys but not the counters, so it can only sign statelessly: 5,777 bytes per input. As pointed out in an earlier [thread about BIP39 derivation](https://delvingbitcoin.org/t/deriving-shrincs-keys-from-a-bip39-seed-phrase/3583), not only is it expensive to spend existing coins, handing out new addresses also dooms them into the stateless path. Unless the user moves to a new seed, with a new backup. Which is not great UX, especially since most hardware wallets can't have two seeds.

I wrote a draft BIP that lets you keep using one seed. It's similar to the per-device identifier that @jonasnick [proposed in June](https://delvingbitcoin.org/t/shrincs-324-byte-stateful-post-quantum-signatures-with-static-backups/2158/21): a restored device draws a random public value and derives its keys from the seed and that value. As @conduition [put it](https://delvingbitcoin.org/t/shrincs-324-byte-stateful-post-quantum-signatures-with-static-backups/2158/22), a signer can only be sure nobody signed with a key if it generated the key itself.

* The identifier is two hardened path levels, a "subaccount": `m/360'/coin_type'/account'/g1'/g2'/…`, 62 bits. A device that generated the seed uses `0'/0'`, so a restore from the seed alone still finds everything. A device that got the seed from outside draws its own `g1'/g2'` and signs statefully only for coins there. It signs statelessly everywhere else.
* On-chain backup. Every transaction that spends a coin from outside the device's own subaccount carries a (masked) 12-byte `OP_RETURN` and sends its change to the own subaccount. 
* A wallet only hands out receive addresses of the new subaccount once an announcement has 6 confirmations. It can optionally still receive at `0'/0'`, but should warn the user that this is expensive.

The draft (still mostly vibed): https://git.sprovoost.nl/bips/prs/e0baba4a

My agent is implementing it in Bitcoin Core's wallet, HWI and all the device firmwares - including a [WASM-built Trezor](https://git.sprovoost.nl/trezor-firmware/prs/283a3ae6). It should have [web-based demo](https://nadonet.sprovoost.nl) ready later today.

-------------------------

