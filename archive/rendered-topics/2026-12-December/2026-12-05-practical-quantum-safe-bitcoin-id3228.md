# Practical Quantum Safe Bitcoin

benedikt | 2026-12-05 18:29:50 UTC | #1

<!-- Suggested title: Practical Quantum-Safe Bitcoin Without Soft Forks: Introspection Signatures, the Distance Puzzle, and Mainnet Spends -->
*Authors: gets, Ben Fisch, Benedikt Bünz; Espresso Systems*

# Background

**For the full paper, proofs, code, and Lean 4 formalizations, see our [repository](https://github.com/EspressoSystems/Practical-Quantum-Safe-Bitcoin) and [paper (`introspection-pqsb.pdf`)](https://github.com/EspressoSystems/Practical-Quantum-Safe-Bitcoin/blob/main/Paper/introspection-pqsb.pdf).**

Most post-quantum Bitcoin proposals—such as hash-based schemes like SLH-DSA / SHRINCS or AES-based schemes like FAEST / NAEST—require a consensus soft fork to add a new signature opcode. Hash-based one-time signatures (Lamport, Winternitz, HORS) rely only on SHA-256 and RIPEMD-160, which Bitcoin Script already has, yet Script cannot verify them directly: a script never sees the transaction it authorizes, so it cannot hash the transaction and bind revealed preimages to it.

Earlier work—[Binohash](https://robinlinus.com/binohash.pdf), [QSB](https://github.com/avihu28/Quantum-Safe-Bitcoin-Transactions), and [PQB](https://github.com/fireblocks-labs/pqb/blob/e99da3d2ed5d7e248bfdadb6f935ca837214572d/whitepaper/PQB.pdf)—showed that existing Script is nevertheless enough. `OP_CHECKSIG` *does* read a digest of the transaction, and a script can force acceptance to depend on a rare relation between that digest and hash-committed witness data. The signer grinds for a satisfying transaction off-chain. However, QSB's mainnet demonstration took ~3,100 GPU-hours (~118-bit classical forgery security), PQB brought this down to ~8 RTX 4090-hours (~128-bit), and both require nonstandard bare legacy scripts that default nodes will not relay.

We ask two questions: can no-soft-fork quantum-safe spends become fast enough to run on a laptop in seconds, and can they fit inside standard SegWit v0 P2WSH relay policy so any Bitcoin node relays them?

This writeup first introduces a general abstraction—**introspection signatures**—that unifies QSB, PQB, and our schemes; then presents a new **distance puzzle** that removes elliptic-curve arithmetic from the signer's search loop; and finally describes our two constructions (**PQSB-legacy** and **PQSB-segwit**), along with their sizes, vbytes, signing times, security trade-offs, and mainnet spends.

---

# Introspection signatures: a general framework

The key challenge for hash-based signatures is *introspection*. While SCRIPT does support hashing, sufficient for hash-based signatures, SCRIPT itself does not take the transaction (aka the message for the signature) as input. We show abstractly given a signature scheme that does not take the message as input, and a puzzle that does depend on the message we can indirectly sign hte message.

Suppose a verifier can check a base one-time signature scheme $\Pi = (\mathsf{KeyGen}, \mathsf{Sign}, \mathsf{Verify})$ on short witness strings, but can access the actual message $M$ *only* through a puzzle oracle $P\bigl((M,\rho),\sigma\bigr) \in \{0,1\}$ where each fresh input passes independently with probability $p$.

An **introspection signature** with $k$ slots works as follows:

* **Key generation:** Sample $k$ independent base key pairs $(\mathrm{pk}_1, \mathrm{sk}_1), \dots, (\mathrm{pk}_k, \mathrm{sk}_k)$.
* **Signing $M$:** Pick a random nonce $\rho$. For each slot $i = 1, \dots, k$, repeatedly sample a random string ("selection") $n_i$, compute $\sigma_i \leftarrow \mathsf{Sign}(\mathrm{sk}_i, n_i)$, and test $P\bigl((M,\rho), \sigma_i\bigr) = 1$. Once slot $i$ passes, keep $(n_i, \sigma_i)$ and move to slot $i+1$. Discard all failed attempts (never releasing them). If any slot hits its attempt cap $m$, abort and restart with a fresh nonce $\rho$.
* **Verification:** Check $\mathsf{Verify}(\mathrm{pk}_i, n_i, \sigma_i) = 1$ and $P\bigl((M,\rho), \sigma_i\bigr) = 1$ for every $i \in [k]$.

**Where the asymmetry comes from.** Each base signature $\sigma_i$ produces a fresh puzzle instance in its own slot without disturbing the other slots, so the signer solves the $k$ slots *additively*, in roughly $k/p$ puzzle evaluations. A forger sees only one released signature per slot. The only input it can vary is the message $M^* \ne M$ (and nonce $\rho^*$), which changes all $k$ puzzles simultaneously—forcing roughly $p^{-k}$ evaluations. Figuratively, the signer has to flip $k$ biased coins in sequence until they all turn head, while the forger has to flip all $k$ coins at once until all are heads.

For a single round against an adversary making $Q$ puzzle queries, we prove (and machine-check in Lean):

$$
\mathrm{Adv}^{\mathrm{1\text{-}uf}} \;\le\; (Q+1)\,p^k + \frac{k^2}{p}\,\mathrm{Adv}^{\mathrm{1\text{-}suf}}_{\Pi}(\mathcal{B}^*) + \frac{k}{p\,2^\nu},
$$

where $\nu$ is the selection length and $\Pi$ must be **strongly** unforgeable—if a forger could maul a released $\sigma_i$ into $\mu_i$ distinct valid signatures, it could test $\mu = \prod_i \mu_i$ combinations per message (or even grind independently per slot). Retrying on failure divides the bound by the per-round success probability $\theta$ and adds a nonce-collision term $\varepsilon_\rho(Q)$ of order $Q/2^\eta$ for an $\eta$-bit nonce.

## Adapting the framework to Bitcoin Script

Script cannot hash a witness item together with the transaction. Instantiating introspection signatures in Script requires two relaxations (covered by our general Script security bound, Theorem 2, also machine-checked in Lean):

1. **A predicate with separate signer and forger probabilities.** Replace $P\bigl((M,\rho),\sigma_i\bigr)$ by a predicate $P_i(z_i, n_i, w_i)$ evaluated on transaction digests $z_i = H_i(M,\rho)$. A key holder holding $N$ committed secrets may test one challenge against all $N$ secrets at once (success probability $\theta_{0,i}$), whereas a forger holding only the disclosed secret(s) passes with probability at most $\alpha_i$. The ratio $\theta_{0,i}/\alpha_i$—the **selection factor**—gives a second source of signer advantage on top of additive slot search.
2. **A malleable multi-time base signature.** Instead of $k$ unrelated base keys, Bitcoin scripts commit to lists of hash preimages (like HORS without a digest). A released disclosure may admit up to $\mu$ valid rearrangements ("variants") without breaking any hash commitment; keeping $\mu$ small (ideally $\mu = 1$) bounds the forger's per-message probability by $(Q+1)\prod_i \alpha_i$.

QSB, PQB, and both PQSB constructions are all instances of this framework.

---

# The distance puzzle

In QSB and PQB, testing a candidate requires checking an elliptic-curve relation or hashing into a signature check. Our **distance puzzle** moves the search entirely into modular integer comparisons—no elliptic-curve operations are performed during signing search; curve arithmetic runs only once at the end to assemble the winning witness.

Fix the secp256k1 order $q$, the constant $\kappa = 2^{-1} \bmod q = (q+1)/2$, and the fixed public point

$$
R = \kappa G, \qquad r = x(R).
$$

On secp256k1, $r$ is famously short: its DER integer payload is only $\mathrm{Len}(r) = 21$ bytes (12 bytes shorter than a generic 33-byte x-coordinate).

Key generation samples $N$ secret scalars $s_1, \dots, s_N \in \mathbb{F}_q^\times$ using independent bucketed sampling so that the $2N$ acceptance intervals $W_L \pm s_j$ (where $W_L = \{-L,\dots,-1,1,\dots,L\}$) are pairwise disjoint, and commits to their encoded low-$s$ ECDSA signatures $\Sigma_j = (r, s_j)$.

Given a pair of transaction digests $(z_0, z_1)$, define the challenge difference $d = (z_0 - z_1)/\kappa \bmod q$. For a scalar $s_j$ and threshold $0 < L < q/2$, the ideal distance predicate checks:

$$
0 < \operatorname{dist}_q(s_j, d) \le L \quad\lor\quad 0 < \operatorname{dist}_q(s_j, -d) \le L.
$$

* **For a single disclosed scalar**, $4L$ of the $q$ values of $d$ pass, so $p = 4L/q$.
* **For the signer holding $N$ sorted scalars** $\{\pm s_1, \dots, \pm s_N\}$, one binary search tests all $N$ choices in $O(\log N)$ comparisons after computing $(z_0, z_1)$, succeeding with probability $\theta_0 = Np$.
* **For $h > 1$ positions** over the same list, chaining $h+1$ digests $z_0, \dots, z_h$ via `OP_CODESEPARATOR` gives $h$ independent differences $d_\ell = (z_\ell - z_{\ell-1})/\kappa$. The signer succeeds with probability $\theta_0 = (N)_h p^h$; an unpinned forger can assign the $h$ disclosed scalars in $h!$ ways ($\alpha = h! p^h$), giving a selection factor of $\binom{N}{h}$.

## Checking distance in Bitcoin Script

At each position, the witness supplies two ephemeral public keys $A, B$ and a short signature $T = (r, t)$ with $1 \le t \le L$, and Script runs four `OP_CHECKSIGVERIFY` checks across one `OP_CODESEPARATOR`:

| Signature | Public key | Sighash digest |
|---|---|---|
| $\Sigma = (r, s)$ | $A$ | $z_1$ |
| $\Sigma = (r, s)$ | $B$ | $z_0$ |
| $T = (r, t)$ | $A$ | $z_0$ |
| $T = (r, t)$ | $B$ | $z_1$ |

For our fixed $r$, the only curve points with x-coordinate $r$ are $\pm R$. Therefore, the two checks under $A$ imply $z_1 G + r A = e s R$ and $z_0 G + r A = a t R$ with $e, a \in \{-1, 1\}$. Subtracting eliminates the untrusted public key $A$:

$$
(z_0 - z_1)G = (at - es)R \quad\Longrightarrow\quad d + es = at.
$$

Since $1 \le t \le L$, one of the two distance conditions holds for the committed scalar $s$. Conversely, once the signer finds a matching $s_j$ by sorted lookup, it computes $t = |d + es_j|$, $A = (es_j R - z_1 G)/r$, and $B = (-es_j R - z_0 G)/r$ directly—no discrete logarithms needed.

## The relaxed predicate and unconditional soundness

Bitcoin Script's `OP_SIZE` can enforce the total DER byte length $|T| = D$ (tuning $L$ in factors of 256—i.e., 8 bits per byte), but cannot extract $T$'s $r$-component to check $x(T) = r$. An attacker could supply a short signature $T = (x, t)$ with an arbitrary small $x \ne r$, and could also pick non-canonical sighash types for $T$.

**Lemma 1** (proved without any assumption on discrete logarithms and machine-checked in Lean) bounds the acceptance probability of this relaxed Script predicate over uniform canonical digest pairs $(z_0, z_1)$ by:

$$
\Pr[\text{relaxed accept}] \;\le\; p_D + \Delta_D,
$$

where $p_D = 4L_{D-28}/q \approx 2^{-8(59-D)-7}$ is the intended probability ($2^{-7}$ at $D=59$, $2^{-31}$ at $D=56$, $2^{-39}$ at $D=55$, $2^{-47}$ at $D=54$) and $\Delta_D$ accounts for all $x \ne r$ and all 256 sighash-type bytes:

| Exact length $D$ (bytes) | Intended $p_D$ | Relaxation error $\Delta_D$ |
|---:|---:|---:|
| 59 | $\approx 2^{-7}$ | $\approx 2^{-82.30}$ |
| 56 | $\approx 2^{-31}$ | $\approx 2^{-105.97}$ |
| 55 | $\approx 2^{-39}$ | $\approx 2^{-113.68}$ |
| 54 | $\approx 2^{-47}$ | $\approx 2^{-121.45}$ |

Because Lemma 1 is an unconditional counting bound on ECDSA verification equations, **Shor's algorithm gives zero advantage on the distance puzzle**: even an adversary with an instant ECDLP oracle cannot beat $p_D + \Delta_D$ per digest pair.

---

# Construction 1: PQSB-legacy

**PQSB-legacy** targets high classical security (124–140 bits) and fast signing by using legacy bare Script, where `FindAndDelete` (triggered via `OP_CHECKMULTISIG`) lets each slot vary its own transaction sighash without disturbing earlier slots.

* **Structure:** $k = 4$ slots, each checking $h = 1$ distance predicate (29 ECDSA checks total, including an ordinary ECDSA co-signature so a spend is secure if *either* the hash-based lock or ECDSA holds).
* **Shared auxiliary hash chain:** Slots 1–3 share a single list of $K$ auxiliary commitments $C_e = \operatorname{RIPEMD160}(\operatorname{SHA256}^2(x_e))$, opening $x_e$, $\operatorname{SHA256}(x_e)$, and $\operatorname{SHA256}^2(x_e)$ respectively in disjoint subsets $X_1, X_2, X_3$ of sizes $(t_1, t_2, t_3) = (4,4,4)$ or $(3,4,5)$. Each subset deletes a distinct set of dummy pushes from the scriptCode, giving slot $i$ up to $m_i = \binom{K - g_i}{t_i} \approx 2^{26}$ independent challenges per nonce.
* **Scalar lists:** Disjoint SHA-1 commitment lists of sizes $(N_0, N_1, N_2, N_3)$ (preimage security only; SHA-1 collisions do not help).
* **Zero malleability ($\mu = 1$):** Disjointness across slots combined with the one-way hash chain forces every scalar and auxiliary subset in a forgery (short of finding a hash preimage) to equal the exact honest disclosure. The per-trial forgery probability is simply $\prod_{i=0}^{3}(p_{D_i} + \Delta_{D_i})$ with no permutation factor.

**Main 124-bit parameters:** $D = (56, 56, 56, 56)$, $K = 206$, $(t_1, t_2, t_3) = (4,4,4)$, $(N_0, N_1, N_2, N_3) = (30, 37, 40, 43)$.

* **Script:** 9,987 bytes, 199 counted operations (within the 10,000-byte and 201-op consensus limits).
* **Transaction sizes:** 9,998-byte bare funding output (10,077 vB full 1-input funding tx); spending `scriptSig` $\le$ 1,668 bytes (57 items), spend $\le$ **1,795 vB** including a 43-byte `OP_RETURN` nonce output (**1,749 vB** measured on mainnet without `OP_RETURN`).
* **Generation time:** $2^{28.71}$ expected trials. Over 30 runs on an NVIDIA RTX 5090, solver search averaged **0.76 s** (median 0.60 s, wall-clock 2.36 s). Over 5 full-parameter regtest runs on an **Apple M3 MacBook Pro**, solver search averaged **16.7 s** (17.1 s total, range 10.4–23.5 s).
* **Relay caveat:** Bare outputs of this size are nonstandard under Bitcoin Core's default relay policy and must be submitted directly to a cooperating miner (we used MARA Pool on mainnet).

---

# Construction 2: PQSB-segwit with multi-position pins

In SegWit v0 (BIP 143), `FindAndDelete` is gone, so all positions share a single nonce search ($m_1 = 1$). Standard P2WSH policy also caps the witness script at **3,600 bytes**, **201 counted operations**, and **100 witness items** (each $\le$ 80 bytes). Without extra care, opening $h$ scalars from a single pool of $N$ commitments leaves the base layer malleable with $\mu = h!$ permutations—throwing away $\log_2(h!)$ bits of forgery resistance.

Our SegWit construction eliminates all permutation malleability inside the 201-op budget using **multi-position pins**, which act as a tiny HORS-style one-time signature on the ordered selection $n = (j_1, \dots, j_h)$ itself.

## How multi-position pins work

The witness script pushes $N = 105$ standard 20-byte `OP_HASH160` commitments onto the stack as a **pool**. Recall that

$$
\operatorname{HASH160}(\Sigma) = \operatorname{RIPEMD160}\bigl(\operatorname{SHA256}(\Sigma)\bigr).
$$

Call $\operatorname{SHA256}(\Sigma)$ the 32-byte **tag** of an entry. During selection, the script removes $h = 8$ commitments by witness-supplied 0-based pool depths $j_1, \dots, j_8$ and verifies their full ECDSA openings $\Sigma_\ell$ via `OP_HASH160`. Along the way, it fires $c = 3$ asymmetric **multi-position pins**, deriving pool depths directly from the selected $j_\ell$'s, removing those 3 commitments from the same pool, and checking only their 32-byte tags via `OP_RIPEMD160`:

* **Pin 1** (after position 2, binding $\{1,2\}$): removes pool depth $p_1 = j_2 - j_1 + 51$.
* **Pin 2** (after position 4, binding $\{3,4\}$): removes pool depth $p_2 = |j_4 - j_3|$.
* **Pin 3** (after position 7, binding $\{5,6,7\}$): removes pool depth $p_3 = j_5 + j_6 - j_7$.
* **Position 8** is forced by elimination once positions 1–7 are fixed.

Because a tag reveals only the intermediate SHA-256 hash, it cannot be used at a puzzle position (which requires the full opening $\Sigma$). Conversely, although a forger can hash any disclosed $\Sigma_\ell$ forward to its tag, all 8 disclosed openings are already needed at the 8 positions, and each commitment leaves the pool once.

**Restoring $\mu = 1$.** Because the pool rule is deterministic, whenever the signer finds a nonce passing all 8 distance checks, it checks all $8! = 40{,}320$ permutations of the 8 opened entries and releases the signature only if the released ordering is the *unique* valid arrangement ($\mu = 1$; or $\mu \le 2$ for a faster 95-bit option). Over 100,000 Monte Carlo trials, $p_{\mathrm{val}} \approx 0.4351$ of random 8-tuples satisfy the pin bounds and $f \approx 0.5722$ of those have $\mu = 1$, giving $p_{\mathrm{tot}} = p_{\mathrm{val}} \cdot f \approx 0.2490$ (and $p_{\mathrm{tot}} \approx 0.3719$ for $\mu \le 2$). That yields a selection factor of $\theta/\alpha \approx 2^{51.27}$—nearly 9 bits better than unpinned $h=8$, and $5.6\times$–$8.3\times$ faster at equal security than our earlier single-position-pin layouts.

## Script resources and standardness

Every parameter level in the summary table below uses the **exact same 2,526-byte witness script**:

| Component | Script bytes | Counted ops |
|---|---:|---:|
| 105 `HASH160` commitment pushes | 2,205 | 0 |
| 8 selections + 3 multi-position pins ($8+8+9=25$ pin ops) | 119 | 65 |
| 47 `OP_2DROP` instructions (clearing remaining $105-11=94$ entries) | 47 | 47 |
| 8 chained ECDSA distance blocks (`OP_CODESEPARATOR` between pairs) | 120 | 88 |
| Ordinary compressed pubkey + final `OP_CHECKSIG` | 35 | 1 |
| **Total** | **2,526** | **201** |

* **Standard P2WSH compliance:** 2,526 B $\le$ 3,600 B limit; 201 ops = 201 limit; **44 witness items** before the script (each $\le$ 72 B $\le$ 80 B limit); **33 ECDSA checks**.
* **Transaction sizes:** Standard **43-byte P2WSH funding output** (99 sat at 2.3 sat/vB). Spending tx (1 input, 1 P2WPKH output, 1 43-byte `OP_RETURN` nonce output) has weight $\le$ 4,727–4,729 WU, i.e., **1,182 vB** at 88/95/96 bits (**1,139 vB** without `OP_RETURN`) and **1,183 vB** at 80 bits.
* **Stack soundness:** Every fixed `OP_PICK`/`OP_ROLL` depth sits strictly below the 105-item pool ($106 \le d \le 127$). If any of the 11 variable rolls pulls a non-original, at least 95 originals survive to the 47 `OP_2DROP`s (which drop 94 items), leaving a 20-byte hash commitment at depth 0 where the first ECDSA block expects a 33/65-byte public key—failing consensus. `CLEANSTACK` then forces the exact 44-item witness layout without needing any index clamp.

---

# Sizes, generation times, and mainnet transactions

## Parameter and performance summary

All configurations have **~150-bit classical security at rest** (before spending, no opening is public; an attacker must find a 160-bit hash preimage across $< 1{,}000$ commitments). The forgery target column below is the **in-flight** classical forgery bound after one spend is broadcast.

| Construction | Forgery target (in-flight) | Standard relay? | Script size | Ops | Funding output | Spend size (with / w/o `OP_RETURN`) | Expected trials | RTX 5090 (projected) | Apple M3 laptop (projected) |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| **PQSB-legacy** | ~124 bits | No (bare) | 9,987 B | 199 | 9,998 B | 1,795 vB | $2^{28.71}$ | 0.45 s | 24 s |
| **PQSB-legacy** | ~132 bits | No (bare) | 10,000 B | 199 | 10,011 B | 1,795 vB | $2^{35.15}$ | 9.4 s | 12 min |
| **PQSB-legacy** | ~140 bits | No (bare) | 9,995 B | 198 | 10,006 B | 1,793 vB | $2^{41.27}$ | 14.1 min | 17 h |
| **PQSB-segwit (PPT, $\mu=1$)** | 80.00 bits | **Yes (P2WSH)** | 2,526 B | 201 | 43 B | 1,140 vB | $2^{28.73}$ | 0.11 s | 8.6 s |
| **PQSB-segwit (PPT, $\mu=1$)** | 88.00 bits | **Yes (P2WSH)** | 2,526 B | 201 | 43 B | 1,139 vB | $2^{36.73}$ | 28 s | 37 min |
| **PQSB-segwit (PPT, $\mu=2$)** | 95.00 bits | **Yes (P2WSH)** | 2,526 B | 201 | 43 B |  1,139 vB | $2^{44.15}$ | 80 min | 4.4 d |
| **PQSB-segwit (PPT, $\mu=1$)** | 96.00 bits | **Yes (P2WSH)** | 2,526 B | 201 | 43 B | 1,139 vB | $2^{44.73}$ | 2.0 h | 6.5 d |

*Note on projected times:* All generation times above are expected search times projected from measured component rates on the optimized GPU solvers—for PQSB-legacy, $4.34 \times 10^9$ nonce trials/s and $\sim 0.6 \times 10^9$ subset trials/s on one RTX 5090 ($5.33 \times 10^7$ and $\sim 1.2 \times 10^7$ on an Apple M3 GPU); for PQSB-segwit, $4.05 \times 10^9$ candidates/s on one RTX 5090 ($5.2 \times 10^7$ on an Apple M3 GPU). Because the multi-position pin filter runs only on the ~4 candidates that pass all eight distance checks, the measured SegWit candidate rate transfers directly. The 2,526-byte PPT script itself was verified end-to-end on signed SegWit v0 transactions (all 33 ECDSA checks and 11 hash checks, rejecting 1-satoshi tampering) and across 50,000 adversarial witness fuzz runs with zero breaches.

At 2.3 sat/vB, the 124-bit PQSB-legacy funding output and spend cost ~22,996 + 4,129 sat; the 105-commitment PPT PQSB-segwit funding output and spend cost **99 + 2,719 sat** (at 88/95/96 bits) or **99 + 2,721 sat** (at 80 bits).

## Mainnet transactions

We validated both consensus paths on Bitcoin mainnet. All SegWit spends below were broadcast through ordinary P2WSH mempool relay and mined by public pools; the PQSB-legacy pair was mined directly by MARA Pool. (Our mainnet SegWit spends used earlier single-position-pin and pinless layouts, whose measured GPU rates underpin the PPT projections above.)

| Construction & layout | Target | Block(s) | Mainnet transaction(s) | Script / spend size (measured) | Measured generation time (1× RTX 5090) |
|---|---:|---:|---|---|---|
| **PQSB-legacy** (124-bit, bare, MARA Pool) | ~124 bits | 978,535 / **978,560** | Funding: [`7a7d2912...793c1f21`](https://mempool.space/tx/7a7d29122b77a77e42b7f3f2f371ceb9d34dfcf071fdf61e899c2568793c1f21)<br>Spend: [`ec6e7734...249b445f2`](https://mempool.space/tx/ec6e77343c41b96a5bd141687aabf792ef4d2dd151bb6d439701372249b445f2) | 9,987 B script, 10,077 vB funding;<br>**1,749 vB** spend (1,665 B scriptSig, 57 items) | 0.76 s mean solver (30 regtest runs at same params) |
| **PQSB-segwit** (earlier 110-comm. 4-pin, P2WSH) | 91.42 bits | **978,653** | Spend: [`d3bbe667...0a295840`](https://mempool.space/tx/d3bbe6673309c8ab83bd88efaa1fb1752227e9c2c39e7dfbff68839a0a295840) | 2,629 B script, 45 witness items;<br>**1,173 vB** (4,690 WU; 1,216 vB w/ `OP_RETURN`) | **~30 min** ($2^{42.64}$ expected) |
| **PQSB-segwit** (earlier 79-comm. 4-pin, P2WSH, F2Pool) | 88.09 bits | 978,540 / **978,542** | Funding: [`0f48e4ae...cc14266a`](https://mempool.space/tx/0f48e4ae9a71dc1848fe33c69057a09d33b640bb22e38e91bcf74565cc14266a)<br>Spend: [`fa160ab0...78cd57b4`](https://mempool.space/tx/fa160ab0659890d7d6945f63fd84448b074f1592d476b4fed931254778cd57b4) | 1,985 B script, 50 witness items;<br>**1,060 vB** (4,238 WU; $\le$1,103 vB w/ `OP_RETURN`) | **147 s** ($2^{39.07}$ tries) |
| **PQSB-segwit** (earlier 90-comm. pinless, P2WSH, Luxor) | ~80.2 bits | **978,456** | Spend: [`aa73b481...9e3bc8b7`](https://mempool.space/tx/aa73b4816285c47069c989753a756c0afe24924a7140fd4456d8c1459e3bc8b7) | 2,205 B script, 1,173 vB max | Earlier unpinned baseline |

---

# Security interpretation, formalization, and limitations

## Interpreting 88–96 bits in flight

The 80–96-bit SegWit targets (and 124-bit legacy target) apply **only while a spend is unconfirmed in the mempool** (roughly 10 minutes on average). Before broadcast, coins sit behind ~150-bit hash preimage security (plus a 256-bit P2WSH script hash in SegWit).

Because a forgery trial hashes a candidate transaction with double SHA-256—almost identical to Bitcoin mining—an attacker with forgery hashpower gives up mining rewards. At $\approx 2^{79.04}$ double-SHA-256 header hashes per block and a 3.125 BTC subsidy (treating one forgery trial as conservatively equal to two block-header hashes):

* **At 88 bits:** an expected forgery costs ~1,000 blocks of the *entire* Bitcoin network (~3,100 BTC in subsidy alone, or ~1 week of full-network hashpower).
* **At 96 bits:** an expected forgery costs ~255,000 blocks (~800,000 BTC, nearly 5 years of the entire network).
* **At 124 bits:** the opportunity cost exceeds all 21 million BTC many times over.

On quantum attacks: **Shor's algorithm provides no speedup** on either the hash commitments or the distance puzzle (Lemma 1 is unconditional). **Grover's algorithm** gives at most a quadratic reduction in query complexity, and serial circuit-depth constraints severely limit parallel Grover speedups inside a 10-minute confirmation window—though quantifying concrete quantum attack costs against 88–96-bit in-flight targets remains an active question.

## Lean 4 formalization

Two Lean 4.36 developments accompany the paper (both build with zero `sorry` and depend only on Lean's three standard axioms):

* **`Paper/introspection-lean` (VCVio):** proves the game-based security bounds for the general framework—Theorem 1 (single-round security), Corollary 1 (retrying signer), Proposition 1 (plain commit-and-reveal), and Theorem 2 (Script introspection signatures with $\varepsilon_{\mathrm{hid}} = 0$).
* **`pqsb-lean` (Mathlib, 417 theorems, replayed through `leanchecker`):** proves Lemma 1 (secp256k1 relaxed-predicate soundness), Propositions 2–3 (expected work and search simulators), all PQSB-legacy counting/target/resource bounds, and in `MultiPins.lean`, the 105-commitment multi-position pool rule, its equivalence to Script's depth-driven `OP_ROLL` sequence, a concrete $\mu = 1$ disclosure, the four secp256k1 forgery targets of Table 1, resource/fee arithmetic, and symbolic verification of all 26 fixed stack depths and pool-isolation margins.

## Limitations and caveats

* **One-time locks only.** Like Lamport/HORS, every lock must be spent at most once. Signing a second transaction from the same lock reveals additional openings and breaks the stated forgery bound. Address reuse is unsafe.
* **What Lean does *not* check.** Full consensus Bitcoin Script interpreter semantics (such as `OP_CHECKMULTISIG`, `OP_CHECKSIG` pubkey parsing, `FindAndDelete`, and `CLEANSTACK`) are argued on paper and tested against Bitcoin Core's consensus library and fuzzing, not mechanized in a formal Script VM.
* **Experimental software.** The implementation in the repo is unaudited research code storing secrets in plaintext JSON. It is not ready to protect large sums.

---

# Concluding thoughts

Introspection signatures are not a replacement for a clean post-quantum soft fork. Dedicated opcodes for stateless or stateful PQ signatures (such as SLH-DSA / SHRINCS or FAEST / NAEST) avoid off-chain grinding, support watch-only derivation and reusable workflows, and offer clean 128-bit+ security without one-time address restrictions.

What PQSB demonstrates is that Bitcoin already has a **practical, deployable, no-soft-fork fallback today**. 

We'd love feedback from the community.

-------------------------

Kidzo | 2026-12-07 03:26:47 UTC | #2

[quote="benedikt, post:1, topic:3228"]
SLH-DSA / SHRINCS

[/quote]

Couple of questions:

1. Previously owners used to hold single private key. What do they hold now to prove ownership ? Is it practical to store all secrets / share across devices / recover.
2. Also by the implementation keys will be single use only so how practical it's going to be to use on mainnet.
3. From cost POV how much expensive this implementation will be compared to previous one ?

-------------------------

benedikt | 2026-12-09 03:45:52 UTC | #3

1. You can store a single small seed and generate all secrets deterministically from it. 
2. It is a one-time signature scheme with all the usual caveats. One interesting question (that I haven't investigated) is how much the security degrates on reused. In general this is considered a stop gap not a long term solution.
3. Significantly cheaper

-------------------------

sorukumar | 2026-12-09 18:15:37 UTC | #4

A mainnet data point on the reuse question from my node. (blocks 978,000–979,429, to 9 Dec 13:28 UTC):

**Volume so far:** 4,371 PQSB-segwit spends from 4,368 distinct locks, in 4,371 txs (4.94M vB total), spending 0.136 BTC in PQSB inputs (median 1,500 sat, max 430,004 sat). 4,351 use the 1,985 B script; the 2,526 B layout has 1 spend so far, along with 11 of the 2,686 B (113-comm) and 1 of the 2,848 B (120-comm) scripts.

**Locks spent twice:**  3, all 1,985 B, each in two separate txs (exposing 15–18 distinct openings out of 79). In one of them the second spend swept a payment that arrived after the first spend.

**Payments to spent locks:** 122 outputs (306,726 sat) sit unspent on 4 already-spent locks, 110 of them paid after the lock's first spend. One lock holds 110 outputs of exactly 330 sat (100 paid after its spend); the 2,205 B lock got 9 payments after its spend.

So even if signers never reuse a lock themselves, anyone can still pay a spent lock's address, and sweeping those coins means using the one-time lock again.

-------------------------

Citrullin | 2026-12-11 03:32:05 UTC | #5

Two things, I would like Espresso Systems and the topic owner to pay attention to.

The community effort has been moved into [the repository](https://github.com/EspressoSystems/PQSB) directly.
So, I would kindly ask to respond to the discussions there.
Additionally, the link of that exact repo in this threads post is broken.

-------------------------

