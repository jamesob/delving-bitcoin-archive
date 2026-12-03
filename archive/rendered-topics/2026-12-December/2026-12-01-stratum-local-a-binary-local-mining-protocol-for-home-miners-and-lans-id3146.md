# Stratum Local: A Binary Local Mining Protocol for Home Miners and LANs

mutatrum | 2026-12-01 15:34:25 UTC | #1

**Stratum Local** is a draft BIP and reference implementation for mining directly against a personal Bitcoin Core node over a trusted LAN (or optional TLS). It provides a compact, zero-allocation Cap'n Proto wire path from constrained local hardware to Bitcoin Core's multiprocess Mining IPC (`interfaces::Mining`), supporting open coinbase payouts and composable intermediaries without putting a network server inside `bitcoind`.

**Links**

* **BIP Specification:** <https://git.mutatrum.com/mutatrum/stratum-local/src/branch/master/spec/bip-stratum-local.md> ([GitHub mirror](https://github.com/mutatrum/stratum-local/blob/43aa386dcc330324804708aca823786a4dfce061/spec/bip-stratum-local.md))
* **Wire Test Vectors:** <https://git.mutatrum.com/mutatrum/stratum-local/src/branch/master/spec/bip-stratum-local/test-vectors.md> ([GitHub mirror](https://github.com/mutatrum/stratum-local/blob/43aa386dcc330324804708aca823786a4dfce061/spec/bip-stratum-local/test-vectors.md))
* **Reference Implementation (C++20):** <https://git.mutatrum.com/mutatrum/stratum-local> ([GitHub mirror](https://github.com/mutatrum/stratum-local))
* **Embedded Client (`ESP-Miner` / Bitaxe):** <https://github.com/mutatrum/ESP-Miner/tree/stratum-local>
* **Canaan Avalon Client (`canaan_sdk_for_linux`, experimental / untested on hardware):** <https://github.com/mutatrum/canaan_sdk_for_linux/tree/stratum-local>
* **Live Demo (`sl-observer` dashboard & TLS endpoint):** <https://pool.mutatrum.com> (`stratum-local+tls://pool.mutatrum.com:4332`)

---

### Motivation

Each generation of Bitcoin mining protocols solved a different boundary problem and left the home-node-to-LAN-hardware slot open:

* **Getwork** (2010) sent a fixed 80-byte header with zero coinbase or header freedom.
* **`getblocktemplate` / GBT** (BIP 22/23, 2012) restored template freedom by dumping the whole mempool block in JSON/hex, unusable on constrained hardware or Wi-Fi MCUs.
* **Stratum V1** (2012) cut out the mempool by sending only a Merkle branch, but locked the coinbase into a closed `coinb1`/`coinb2` blob, kept ASCII JSON/hex parsing, pushed solo miners onto pool-shaped LAN stacks, and offered no pre-solve consensus check on custom coinbases.
* **BetterHash → Stratum V2** (and **DATUM**) restored template freedom across an *untrusted WAN pool* boundary at the cost of multi-port Noise/Curve25519 handshakes and ~96 KB `wtxid` transfers that solve a trust problem you don't have with your own node in the closet.

Meanwhile, Bitcoin Core (v31.1 / v32.x) is moving mining to local **Mining IPC** (`interfaces::Mining` on `bitcoin-node`), exposing template creation, `checkBlock`, and `submitSolution` cleanly out-of-tree.

Stratum Local reassembles the local wire protocol from first principles: **who decides what, and which freedoms are delegated to whom**. Every flow of information moves from the party that sets a boundary to the party that can fill it:

* **Bitcoin Core (`interfaces::Mining`)** sets the consensus skeleton: chain tip, mempool transaction selection (as a Merkle path + BIP 141 witness commitment), total block reward, and reserved coinbase weight.
* **The server (and any intermediary)** decides what to lock and what to leave open, advertising explicit budgets in each `MiningJob`: `unallocatedSats`, `graffitiBudget`, `versionRollingMask`, `coinbaseWeightBudget`, and `scriptSigLen` (plus an opaque `sessionExtranonce` search-space partition at registration).
* **The miner** fills in every freedom granted within those boundaries: custom payout `TxOut`s (`minerVouts`), 0-sat `OP_RETURN`s, `minerGraffiti`, version bits (BIP 323 rolling or solo soft-fork signaling), and extranonce. It reports its `coinbaseWeightNeed` back up so the server can size `blockReservedWeight` to demand.

The result is a thin companion daemon (`sl-server`), ~800-byte binary jobs on TCP port `3332`, and open, composable stages in front of it without shipping mempool transactions to a miner control board or putting a network server inside `bitcoind`.

---

### Core Ideas

**Open template by budgets.**  
Over the same port, `MiningJob` advertises explicit budgets (`unallocatedSats`, `graffitiBudget`, `versionRollingMask` per BIP 323, `coinbaseWeightBudget`, `scriptSigLen`). Solo setups can lock rewards to cold storage on the server (`unallocatedSats = 0`, zero wallet config on miners, while still allowing 0-sat `OP_RETURN` outputs within `coinbaseWeightBudget`), or leave part or all open for `minerVouts` and `minerGraffiti`. Shares report `coinbaseWeightNeed` so `sl-server` sizes `blockReservedWeight` to demand, shields Open Mode `scriptSig` against legacy sigop inflation, and pre-validates novel coinbases via `Mining.checkBlock(checkPow = false)`.

**Opaque outputs & composable stages.**  
Outputs cross the wire as opaque `TxOut` bytes (`minerVouts || templateVouts`, keeping the BIP 141 witness commitment last). Because the coinbase sits at Leaf 0 with a zero SegWit `wtxid`, intermediaries can subdivide `sessionExtranonce` and prepend outputs (`minerVouts || V_mid || templateVouts`) with zero Merkle or witness recomputation. Behaviors like fee splits, non-custodial micro-pool payouts, or coinbase `OP_RETURN` commitments become **stage policy** on the same wire format rather than separate protocol modes.

**Zero-allocation parsing & single-pass streaming.**  
Messages use single-segment, unpacked **Cap'n Proto** structs with zero defaults over 4-byte length-prefixed TCP (`stratum-local://`, port `3332`). C firmware reads header scalars and Merkle branches at fixed 64-bit word offsets without `malloc`, XOR unmasking, or hex decoding. Under default node settings (~8,000 WU reserve), jobs are ~800-850 bytes and fit a 2-4 KiB static buffer; scalars and `scriptSig` slices also precede `templateVouts` in Segment 0 so constrained parsers can stream large payout sets directly into `SHA-256` without buffering outputs in RAM.

**Broadcast-identical jobs.**  
Search space is partitioned once at registration (`sessionExtranonce`) using prefix-free, UTF-8-style High-Bit slot bytes (1 byte up to 128 sessions; up to 4 bytes at scale). `MiningJob` stays free of per-miner state, keeping serialization `O(1)` and enabling optional single-datagram LAN multicast (`stratum-local+mcast://`) alongside unicast TCP.

**Session / job separation.**  
Miners register once per connection; jobs are self-contained work units. A router can listen to multiple upstreams and switch jobs mid-session, either as failover, race-to-tip, highest-reward, or weighted rotation, without miners reconnecting.

---

### Minimal Deployment & Optional Stages

A home solo setup needs only one companion binary beside Bitcoin Core:

```text
miners  ──►  sl-server (TCP :3332)  ──►  bitcoin-node (Mining IPC)
```

Because every stage speaks the same `StratumMessage` schema, optional components drop in without changing miner firmware. For example:

```text
bitcoin-node (interfaces::Mining)
      │
  sl-server ──────► sl-observer (WebSockets / JSON / Prometheus)
      │
  sl-router (Failover / Highest-Reward / Weighted Split)
      │
   sl-pool  (Accountless On-Chain PPLNS Micro-Pool)
   ┌──┴──────────────┐
Native SL Miners   sl-sv1-listener ──► Stock SV1 ASICs
```

*(Conversely, `sl-sv1-upstream` bridges native Stratum Local miners to external legacy SV1 pools via Closed Mode `scriptSigLen` framing, and `sl-tag` demonstrates zero-rehash `OP_RETURN` injection. Multi-stage topologies can run either as separate daemons for process isolation or inside a single `sld` process wired over in-memory KJ pipes.)*

---

### Non-Goals

* Encoding share-accounting schemes (PPLNS, FPPS, credit ledgers) in the wire protocol  
* In-tree mining servers inside `bitcoind`  
* Mandatory WAN handshakes in the base framing: cleartext `stratum-local://` is strictly for trusted private LANs; anything beyond a trusted LAN requires verified TLS (`stratum-local+tls://`, port `4332`) or an authenticated VPN tunnel, with no plaintext fallback

---

### Status

The daemon suite and `ESP-Miner` client have been running on real Bitaxe and ASIC hardware across solo, failover, miner-graffiti, micro-pool, and SV1-bridged setups, backed by unit, integration, wire-vector, and Bitcoin Core multiprocess regtest tests. Everything runs against stock upstream Bitcoin Core (`v31.1` / `v32.x` with `bitcoin-node -ipcbind=unix`).

Feedback, edge cases, and line-level notes on the draft spec are welcome, especially around the single-segment Cap'n Proto layout on constrained MCUs, dynamic `coinbaseWeightNeed` reservation sizing, `sessionExtranonce` prefix slicing, or any **local Bitcoin Core + LAN hardware** scenario you think another design handles better.

-------------------------

nicholaslewis | 2026-12-02 16:20:10 UTC | #2

Interesting direction. One thing I'd want clarified: when an intermediary composes a coinbase under coinbaseWeightBudget and graffitiBudget, who actually calls interfaces::Mining checkBlock before the solve, and does a failing check reach the device as a distinct error rather than a generic reject? Related: how is scriptSigLen enforced when the payout script is left open — a hard cap the server validates before issuing the MiningJob, or a post-hoc check on submitSolution?

-------------------------

mutatrum | 2026-12-03 00:50:32 UTC | #3

Thank you, good questions. 

On checkblock:

Only the root server calls `checkBlock` as that's the only component that connects to Mining IPC and has the full candidate block. Intermediaries only do simple wire validation (budget or wire violations, etc). 

`checkBlock` is called from 2 places: on startup of the root server, to verify payouts defined in the server. The other call is for each submitted share that has a new payout shape (cached on the hash of all downstream scriptPubKeys, ignoring nValue, own payouts and witness commitment). In the reference implementation this is done in another thread to not stall the share response. If checkBlock fails, any subsequent share of the same shape will get a `consensus-invalid` rejection.

It is possible to do this synchronously, and it is possible a malicious miner will forge a new invalid script on each submit, but it still has to adhere to the vardiff and do real work before it's offered to the node. By default it also only allows standard payments, so there is really little wiggle room to cause stress on the node.

On scriptSigLen enforcement:

`scriptSigLen` is orthogonal to `unallocatedSats > 0`. 

First closed mode (`scriptSigLen != 0`), this is primarily to be able to have an upstream with a fixed coinbase. In the reference implementation this is `sl-sv1-upstream`, to bridge an existing SV1 pool onto a Stratum Local topology, as there is no option to change the length of scriptSig.

Open mode has a budget, this is bounded by 100 (consensus limit) minus BIP-34 height, what the server already allocates and a 16 byte reserve for extranonce rolling, and each intermediary uses at least 1 byte to make each downstream session unique, and can add some graffiti if configured. (I noticed the spec and sl-server still have a default of 32 for graffitiBudget, that's not needed and should be raised to allow full use of the scriptSig.)

As with all budgets in the protocol, these are enforced at each hop when publishing a `MiningJob` and on every `SubmitShare` (rejecting with `"invalid-scriptsig-length"` or `"graffiti-budget-exceeded"`), never left to a post-hoc check on `submitSolution`.

-------------------------

