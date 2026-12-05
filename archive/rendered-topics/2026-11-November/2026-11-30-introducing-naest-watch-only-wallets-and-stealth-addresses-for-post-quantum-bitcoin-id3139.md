# Introducing NAEST: Watch-Only Wallets and Stealth Addresses for Post-Quantum Bitcoin

nazirk | 2026-11-30 16:44:00 UTC | #1

# Background

**For the full motivation behind this proposal, see our [blog post](https://lclhost.org/blog/naest).**

In preparation for a CRQC, the Bitcoin community has been in search of cryptographically conservative signature schemes. Some of this research has culminated in the excellent SHRINCS proposal, which adapts two battle-tested hash-based signature schemes to the constraints of the Bitcoin blockchain.

Unfortunately, the very nature of these schemes is such that they are somewhat inflexible–they do not support many of the features that Bitcoiners depend on in their day-to-day workflows. The question everyone is asking is: can we remain in Bitcoin's conservative trust window while preserving some of these beloved features?

We believe that it is in fact possible. To that end, we are excited to share some constructions we've designed on top of a family of quantum-secure signature schemes known as FAEST.

This writeup briefly explains how FAEST works, then introduces NAEST (Nested FAEST) in two variants: a simpler one that supports watch-only wallets, and a more advanced one that supports both watch-only wallets and stealth addresses with a single proving statement.

Our goal with this research is to offer the community a chance to consider an alternative "stateless" path for SHRINCS (with the caveat that SHRINCS's native hybrid key format would need to be replaced).

## FAEST in brief

Ordinary FAEST signs by proving knowledge of an AES key. Schematically, its public key is $(x,y)$, its secret key is $\mathrm{sk}$, and the proved relation is

$$
\mathcal{R}_{\mathrm{FAEST}}
=\left\{\bigl((x,y);\mathrm{sk}\bigr)
\;:\; y=\operatorname{AES}(\mathrm{sk}, x)\right\}.
$$

The semicolon separates public inputs from the private witness, the secret value the signer proves it knows. A QuickSilver-based protocol checks the correctness of the AES computation using VOLE correlations supplied by VOLE-in-the-Head, with pseudorandomness generated using pseudorandom generators (PRGs). Fiat–Shamir then binds the proof to the public key and the message we want to sign. The security of the overall scheme rests on conservative assumptions about AES and hash functions. An important property is that, unlike traditional stateless hash-based signatures, it is truly stateless: signing consumes no one-time keys and needs no persistent signing counter. For more details, see the [FAEST specification](https://faest.info/faest-spec-v3.0.pdf).

## How to modify FAEST for advanced Bitcoin features

FAEST's proof system is what makes it flexible. VOLE-in-the-Head lets a prover show that it knows a witness satisfying any circuit, and FAEST uses it for one circuit: a single AES evaluation. To modify FAEST, we extend the statement and leave the proof system alone. The prover commits to a larger witness and proves more constraints about it. The commitments, VOLE correlations, QuickSilver checks and Fiat–Shamir transform stay as they are.

The tradeoff is that each extension has to be built into the verifier ahead of time, and each one makes signatures larger.

# Watch-only wallets from nested AES

First, we'd like to propose an extension that enables watch-only wallets from nested AES. This is a simple scheme and paints a nice picture of FAEST's flexibility.

For illustration, use AES-128 and a public constant $x_0$ fixed once for the entire scheme, identical for every wallet. The signing wallet retains $\mathrm{sk}$ and computes

$$
y_0=\operatorname{AES}(\mathrm{sk}, x_0).
$$

Unlike the output in ordinary FAEST, this intermediate $y_0$ is kept confidential. It serves as a viewing key that can be shared with the watch-only device, but spending still requires knowledge of $\mathrm{sk}$. For each child $i$, either wallet computes

$$
y_1^{(i)}=\operatorname{AES}(y_0, x_i).
$$

The public child key is $(x_i,y_1^{(i)})$, from which an address can be constructed.

It remains to show how both wallets can independently derive $x_i$. For child inputs, the signing wallet independently samples a confidential seed $s$ and shares it with the watch-only device along with $y_0$. A pseudorandom function (PRF), keyed by $s$, maps each index $i$ to a reproducible 128-bit value:

$$
x_i=\operatorname{PRF}(s,i),
$$

where $\operatorname{PRF}(s,i)$ denotes the 128-bit output on input $i$ under key $s$. Both wallets can regenerate the inputs deterministically. Under the PRF's security assumption, the sequence looks random to an observer without $s$. Outputs equal to $x_0$ or an earlier input are skipped. The scheme is illustrated in the diagram below.

![f0e93cae-a36d-441f-a134-f88628b75b1e|690x442](upload://uJgShPiZxOpZA56wkKOFjflLVVk.png)

To summarize, the table below shows which values each party can access or compute through this protocol. It assumes the watch-only device has received the viewing descriptor and the observer sees a published child public key, but no viewing data.

| Variable | What it means | Signing device | Watch-only device | External Observer |
|----|----|----|----|----|
| $\mathrm{sk}$ | Master spending secret, needed for the combined proof. | Yes | No | No |
| 𝑠 | Confidential PRF key for generating child inputs. | Yes | Yes | No |
| 𝑖 | Unpublished counter used as the PRF input. | Yes | Yes | No |
| 𝑥₀ | Public plaintext constant shared by every wallet in the scheme. | Yes | Yes | Yes |
| 𝑥ᵢ | Public plaintext for child i, generated by the PRF. | Yes | Yes | Yes |
| 𝑦₀ | Confidential viewing key, used as the AES key for children. | Yes | Yes | No |
| 𝑦₁⁽ⁱ⁾ | Public AES output for child i; paired with xᵢ in its verification key. | Yes | Yes | Yes |

Wallets without watch-only access keep both $s$ and $y_0$ locally and generate addresses themselves. Every wallet uses the same nested relation and on-chain format, whether or not it shares viewing data.

Finally, to spend, the signing device proves both AES computations together in one zero-knowledge proof bound to the transaction:

$$
\mathcal{R}_{\mathrm{nested}}
=\left\{
\bigl((x_i,y_1^{(i)});(\mathrm{sk},y_0)\bigr)
\;:\;
\begin{aligned}
y_0&=\operatorname{AES}(\mathrm{sk}, x_0)\\
y_1^{(i)}&=\operatorname{AES}(y_0, x_i)
\end{aligned}
\right\}.
$$

The signer uses its master secret for every child, so separate child signing keys are unnecessary. Each spend proves only that child's two computations, regardless of how many other addresses exist. The watch-only device knows $y_0$ and could prove the outer computation alone, but the inner computation is what requires the spending-secret witness. Generating $x_i$ remains outside the proof, so the PRF adds no signature overhead and neither $s$ nor $i$ is published.

Note that keeping $y_0$ confidential is essential for unlinkability: anyone who learns it can recognize the wallet's public child keys. Given $y_0$ and a public key $(x_i,y_1^{(i)})$, an observer can check whether

$$
\operatorname{AES}(y_0, x_i)=y_1^{(i)}.
$$

This is why $y_0$ must remain hidden in the spending proof. A security proof of the modified construction remains future work.

### Hierarchical watch-only derivation

The construction above supports one level of derivation. Additional AES nesting could extend the viewing hierarchy: with three AES computations, each first-level child could itself have many children:

$$
\begin{aligned}
y_0 &= \operatorname{AES}(\mathrm{sk},x_0),\\
y_1^{(i)} &= \operatorname{AES}(y_0,x_i),\\
y_2^{(i,j)} &= \operatorname{AES}(y_1^{(i)},x_{i,j}).
\end{aligned}
$$

In this deeper tree, both $y_0$ and $y_1^{(i)}$ would be confidential intermediate viewing keys. A wallet receiving $y_0$ and the necessary PRF keys could derive the entire tree. A wallet receiving only $y_1^{(1)}$ and that branch's PRF key could generate inputs $x_{1,j}$ and derive descendants of branch 1. This would allow separate accounts to have their own viewing descriptors, or a service to receive access to only one branch.

Each additional AES layer would increase the signature size in this approach, so deeper hierarchies may be impractical without further optimization.

### Estimated size overhead

For the two-AES construction, the public-key size stays at 32 bytes. The child key $(x_i,y_1^{(i)})$ contains two 16-byte values, just like ordinary FAEST-128f. ^[The more compact FAEST-128s v3 has a 4,066-byte signature, but verification takes 1.679 ms in the same benchmark—about seven times longer. We therefore prioritize 128f for Bitcoin. See Tables 3.2 and 9.1.] The viewing key $y_0$ and PRF key $s$ remain private, and the global constant $x_0$ needs no per-key encoding.

The signature size grows because the proof checks an additional AES computation, while sharing the commitment and checking machinery. For a back-of-the-envelope estimate, assume the combined circuit doubles the extended witness from 960 to 1,920 bits, with all other parameters unchanged. At the FAEST-128f setting of 17 VOLE groups, the witness-dependent part contributes 17 signature bits per witness bit. This follows from the size formula in [FAEST §3.1](https://faest.info/faest-spec-v3.0.pdf):

$$
\Delta |\sigma|
\approx \frac{17\,(1{,}920-960)}{8}
=2{,}040\ \text{bytes},
$$

$$
|\sigma_{\mathrm{nested}}|
\approx 5{,}170+2{,}040
=7{,}210\ \text{bytes}.
$$


| Construction | Public key | Signature |
|----|---:|---:|
| Ordinary FAEST-128f v3 | 32 B | 5,170 B |
| Proposed nested AES-128 | 32 B | ≈7,210 B |

The estimated increase is **about 2.0 KB, or 39%**, with no increase in public-key size. Further optimization may reduce the signature size.

### Limitations

[BIP32](https://bips.dev/32/) supports recursive derivation and allows subtrees to be exported with viewing or spending authority. The present one-level construction provides a more limited capability: one viewing descriptor generates receiving addresses, while the signing device retains the spending secret. The deeper viewing hierarchy described above is a proposed extension.

**Accounts.** The basic two-AES construction gives a viewing key access to every address under its root and different derivation seeds do not isolate accounts that share that viewing key. To give a device access to only one account, the signing device can derive a separate root and viewing descriptor for each account from a common master seed. Alternatively, the additional AES nesting described above could support a hierarchy of viewing keys, at the cost of larger signatures.

**Spending delegation.** The current construction uses the same root secret to authorize spends from every child and it does not provide separate child signing keys.

## One relation for both wallet modes

To support stealth addresses, we need a receiving value that Bob can advertise without giving observers a way to recognize his outputs. In the nested construction above, advertising $y_0$ also exposes the viewing key: anyone can check whether $\operatorname{AES}(y_0,x_i)=y_1^{(i)}$.

Our second construction swaps the roles. $y_0$ becomes the *plaintext*, and a fresh per-output secret becomes the *key*. The two wallet modes then differ in how this key is obtained.

The signing device holds a root spending secret $\mathrm{sk}$. Fix two public constants for the entire scheme: a plaintext $x_0$ and a nonzero block $\Delta$. Using AES-128, compute

$$
y_0=\operatorname{AES}(\mathrm{sk},x_0).
$$

The value $y_0$ is a reusable receiving value. It can be given to a watch-only wallet or advertised to senders.

For each output, use a fresh 128-bit key $K$ and compute

$$
\begin{aligned}
y_1&=\operatorname{AES}(K,y_0),\\
y_2&=\operatorname{AES}(K,y_0\oplus\Delta).
\end{aligned}
$$

The ordered pair

$$
\mathrm{pk}=(y_1,y_2)
$$

is the output’s 32-byte public verification key. An address or locking script would commit to this pair.  The exact Bitcoin encoding is left open.

The two modes differ in how $K$ is obtained:

* **Watch-only derivation:** the watch-only device and signing device derive $K$ deterministically from a confidential seed.
* **Stealth addresses:** the sender and recipient establish $K$, for example using an appropriate post-quantum KEM.

But both modes use the same verification-key format and spending relation.

![faest-design-2-data-flow|690x485](upload://mGn37CgVsAxgPrQ6wWylwYMdFno.png)

### Watch-only address derivation

The signing device creates a confidential derivation seed $s$ and sends the viewing key

$$
(y_0,s)
$$

to the watch-only device.

Locally at the device, a pseudorandom function keyed by $s$ maps each index $i$ to a reproducible AES key:

$$
K_i=\operatorname{PRF}(s,i),
$$

where $\operatorname{PRF}(s,i)$ denotes the 128-bit output on input $i$ under key $s$. For each index $i$, the device computes

$$
\begin{aligned}
y_1^{(i)}&=\operatorname{AES}(K_i,y_0),\\
y_2^{(i)}&=\operatorname{AES}(K_i,y_0\oplus\Delta).
\end{aligned}
$$

It can generate receiving addresses and monitor their outputs while the signing device stays offline. Both wallets follow the same index convention and address-discovery policy.

To spend, the signing device regenerates $K_i$ from $s$, or receives it from the device, and combines it with $\mathrm{sk}$ to produce the spending proof.

#### Accounts and viewing hierarchies

Separate account seeds can be derived from a master viewing seed. An account descriptor contains $y_0$ and only that account’s seed. Receiving and change branches can be separated in the same way, using domain-separated derivation.

A watch-only device receiving one account seed can derive that account’s addresses without receiving the seeds for sibling accounts.

Note that this hierarchy lives in the seed derivation and does not require additional AES layers in the spending proof: each output still uses the same three-AES relation, regardless of its account or derivation depth.

### Stealth addresses

Bob generates a keypair $(\mathrm{ek},\mathrm{dk})$ for an appropriate post-quantum key-encapsulation mechanism. His reusable stealth address contains $(y_0,\mathrm{ek})$: the receiving value and the public encapsulation key. He keeps $\mathrm{dk}$ for scanning, while $\mathrm{sk}$ remains the spending secret.

Alice reads this address and encapsulates to $\mathrm{ek}$, obtaining a fresh shared secret $z$ and a public ciphertext $c$. She derives a 128-bit AES key $K$ from $z$ using a domain-separated key-derivation function, then computes

$$
\mathrm{pk}=
\left(
\operatorname{AES}(K,y_0),
\operatorname{AES}(K,y_0\oplus\Delta)
\right).
$$

She sends the payment to the address corresponding to $\mathrm{pk}$ and includes $c$ in the funding transaction, associated with that output. The reusable address and the payment data serve different purposes: $(y_0,\mathrm{ek})$ tells Alice how to pay Bob, while $c$ lets Bob recover this payment's key. Neither $y_0$ nor $\mathrm{ek}$ needs to appear alongside the output. The exact Bitcoin encoding remains open.

Bob scans candidate payments, decapsulates each ciphertext using $\mathrm{dk}$, derives $K$, and checks whether the resulting pair matches the output. A watch-only device can perform this scanning with $(y_0,\mathrm{dk})$, while $\mathrm{sk}$ stays on the signing device. To spend, the payor's device supplies $K$ to the signing device.

This is a stealth-address construction: payments carry a KEM ciphertext as on-chain notification data. [BIP352](https://bips.dev/352/) avoids this data by reusing elliptic-curve input keys for Diffie–Hellman, a capability our symmetric signing primitives do not provide. Generic key agreement from one-way functions alone faces [black-box impossibility results](https://doi.org/10.1145/73007.73012), so our approach adds a separate post-quantum KEM and thus does not achieve notification-free silent payments.

**Regular payments.** To avoid identifying the mode just by the presence of $c$, payments to deterministically derived addresses can use the same ciphertext field. The sender performs a fresh, valid encapsulation and discards its shared secret, while the actual AES key remains $K_i=\operatorname{PRF}(s,i)$. If the sender has no recipient encapsulation key, a fresh throwaway KEM keypair can supply one. The ciphertext is then only cover data, and the receiving wallet recognizes the payment using its derived addresses. 

Alice knows $y_0$ and $K$ for a payment to a stealth address, so she can compute the two outer AES evaluations. She does not know a root key satisfying

$$
y_0=\operatorname{AES}(\mathrm{sk},x_0).
$$

The intended security property is that she cannot find any alternative witness satisfying the complete relation either.

Again, neither KEM operations nor key derivation are checked inside the spending proof. They are local wallet operations. Even if the chosen KEM uses lattices, Bitcoin's signature verifier would not need lattice arithmetic. The KEM must also hide which recipient a ciphertext is intended for; secrecy of the shared key alone does not establish that property. The KEM choice and notification format remain open.

### What is public?

The table assumes the device has the relevant derivation or scanning capability.

| Value | Meaning | Signing device | Payor's device | Outside observer |
|----|----|----|----|----|
| $\mathrm{sk}$ | Root spending secret | Yes | No | No |
| $s$ | Seed for deterministic address derivation | Yes | Yes | No |
| $K$ | Per-output AES key | Yes, when spending | Yes | No |
| $x_0,\Delta$ | Scheme-wide constants | Yes | Yes | Yes |
| $y_0$ | Reusable receiving value | Yes | Yes | May be advertised |
| $y_1,y_2$ | Public child verification key | Yes | Yes | Yes |
| $\mathrm{ek}$ | Public KEM encapsulation key | Not needed for spending | Yes | Advertised |
| $\mathrm{dk}$ | Secret KEM scanning key | Not needed for spending | Yes | No |
| $c$ | Per-payment KEM ciphertext | Available on-chain | Yes | Yes |

For a payment to a stealth address, Alice also knows that payment’s $K$. The deterministic derivation seed $s$ is not needed for this mode. 

Although $y_0$ may be publicly advertised, the spending proof must not reveal which $y_0$ was used, otherwise unlinkability is violated. It is not necessarily secret from everyone but it is hidden in this particular proof.

### The spending proof

The hardware wallet proves all three AES computations together:

$$
\mathcal R=
\left\{
\bigl((y_1,y_2);(\mathrm{sk},K,y_0)\bigr)
\;:\;
\begin{aligned}
y_0&=\operatorname{AES}(\mathrm{sk},x_0),\\
y_1&=\operatorname{AES}(K,y_0),\\
y_2&=\operatorname{AES}(K,y_0\oplus\Delta)
\end{aligned}
\right\}.
$$

Again, the semicolon separates public inputs from the private witness. The constants $x_0,\Delta$ are implicit global parameters. One combined QuickSilver-based proof checks the entire relation, with Fiat–Shamir binding it to the transaction and public key. 

## Security intuition

The intended security claim is that finding any satisfying witness for a generated public key is hard, including when the adversary knows $y_0$ or $K$. An alternative witness must satisfy both

$$
\begin{aligned}
\operatorname{AES}^{-1}(K',y_1)\oplus\operatorname{AES}^{-1}(K',y_2)&=\Delta,\\
\operatorname{AES}(\mathrm{sk}',x_0)&=\operatorname{AES}^{-1}(K',y_1).
\end{aligned}
$$

For a fresh unknown $K$, the ideal-cipher intuition is that the output pair does not identify $y_0$. Hiding $y_0$ and $K$ in the spending proof aims to preserve this unlinkability after spending. A formal analysis remains open, and full protocol privacy also depends on the KEM and notification mechanism.

Fixing $x_0$ for every wallet introduces a multi-user security loss: when many receiving values $y_0$ are advertised, one AES key guess can be tested against all of them. This tradeoff may be acceptable with one-way-function parameters chosen to account for the number of targets and the desired classical and quantum security levels but concrete bounds and parameter choices remain future work.

### Estimated size and computation

A straightforward adaptation of FAEST’s witness encoding uses:

| Component | Witness bits |
|----|---:|
| Two AES keys and their key schedules | $2\times448$ |
| Three AES encryption computations | $3\times512$ |
| Hidden intermediate $y_0$ | $128$ |
| **Total** | **$2,560$** |

The outer encryptions reuse one key schedule. XOR with fixed $\Delta$ requires no additional witness. The underlying witness costs come from [FAEST Table 3.3](https://faest.info/faest-spec-v3.0.pdf#page=15).

Holding the remaining FAEST-128f parameters fixed, its signature-size formula gives

$$
\begin{aligned}
|\sigma_{\mathrm{proposed}}|
&\approx
5{,}170+
\frac{17(2{,}560-960)}{8}\\
&=\boxed{8{,}570\text{ bytes}}.
\end{aligned}
$$

See [FAEST §3.1](https://faest.info/faest-spec-v3.0.pdf#page=13).

| Construction | Public verification key | Spending signature | Ciphertext data per new output |
|----|---:|---:|----|
| Ordinary FAEST-128f v3 | 32 B | 5,170 B | None required |
| Proposed three-AES: regular payment, no cover | 32 B | ≈8,570 B | 0 B |
| Proposed three-AES: stealth payment or regular payment with cover | 32 B | ≈8,570 B | $C_{\mathrm{KEM}}$ B |

This is approximately 3.4 KB above ordinary FAEST-128f, or 1.36 KB above the earlier two-AES construction’s estimate. $C_{\mathrm{KEM}}$ denotes the ciphertext size in bytes for the chosen KEM. Ciphertext data is carried in the transaction creating the output, the spending signature is paid later, when that output is spent. Note that carrying a ciphertext in both modes adds transaction bytes, but does not enlarge the three-AES spending proof. These figures exclude script framing.

## Concluding Thoughts

Schnorr signatures represent a rare ideal. They are compact, fast to verify, and flexible enough that complex protocols can settle without leaving a distinct footprint on-chain. No post-quantum scheme within reach of Bitcoin consensus today offers that same combination of efficiency and capability.

The two constructions we described illustrate this tradeoff: if Bitcoin commits to a single extended FAEST verifier, every user bears the cost of larger signatures whether they need the extra features or not. If instead it supports a minimal verifier alongside extended ones, basic spends stay smaller, but the anonymity set splits and usage becomes fingerprintable.

The question we have to ask: how important are advanced features to the very shape of Bitcoin? It is tempting to treat post-quantum migration purely as a security emergency and leave flexibility for a later soft fork. Maybe Bitcoin gets a second chance at that decision, and maybe it does not.

Whatever the case, we believe the time to have this conversation is now.

What makes FAEST worth investigating in that context is that, while staying within symmetric cryptography, it behaves less like a rigid signature scheme and more like a design-time platform. Because VOLE-in-the-Head can prove knowledge of a witness for an arbitrary circuit (plain FAEST simply fixes that circuit to one AES evaluation), protocol designers can choose which Bitcoin primitives to fold into a single symmetric-key verifier, rather than bolting general-purpose SNARKs onto hash-based signatures later.

Importantly, that is a different kind of flexibility than Schnorr's: any new statement has to be anticipated and committed to in consensus up front, not invented permissionlessly off-chain. Recent papers exploring FAEST [adaptor signatures](https://eprint.iacr.org/2026/2155.pdf), [blind signatures](https://eprint.iacr.org/2026/109.pdf), show how rich the design space is.

We have also been looking into thresholdization. FAEST gives designers more to work with than hash-based schemes do, albeit with caveats. For instance, threshold signing introduces additional commitment and opening data. We expect the resulting signature to be larger than ordinary FAEST, but smaller than collecting $T$ independent signatures, with the precise overhead depending on the commitment construction. Unlike the wallet extensions above, this requires changes to the distributed proving protocol and commitment verification, rather than simply extending the AES relation.

Whatever the community ultimately converges on, we'll support. In the meantime, we're excited to put this construction on the table to instigate discussion around FAEST and its potential.

-------------------------

conduition | 2026-11-30 20:33:29 UTC | #2

This is a very cool result! So basically the FAEST relation becomes *"I know an AES key $\mathrm{sk}$ for which $y_1^{(i)} = \mathrm{AES}(\mathrm{AES}(\mathrm{sk}, x_0), x_i)$", and the pubkey is $(x_i, y_1^{(i)})$*, and by increasing the recursion depth we get a greater degree of hierarchy separating the witness (seckey) from the statement (pubkey), which introduces this notion of intermediate keys that can be used to derive child public keys but cannot sign. 

An odd consequence of this design is if you give the intermediate ciphertext $y_0 = \mathrm{AES}(\mathrm{sk}, x_0)$ out, that party can use it as a standard FAEST key to produce signatures as the (non-nested) FAEST pubkey $(x_i, y_1^{(i)})$. This wouldn't be dangerous (as long as public keys properly commit to their degree of nesting), and would actually introduce a novel concept: 'watch only' child keys can sign to authenticate themselves independently of the parent.

I have a couple of questions pertaining to follow-up/alternative research tracks:

1. Have you investigated using recursive proofs? Your current design uses a flat proof of nested AES, but if we consider a proof system that admits recursion, one could perhaps improve the signature size, as the circuit size of a NAEST verifier would be logarithmic in the nesting level, rather than linear. Though this would require a very highly optimized verifier circuit so i'm not sure if it's realistic for FAEST.
2. Have you surveyed if using other ciphers or one-way functions as the underlying primitive would affect the speed/size performance? (I'm not super familiar with VitH schemes, how easy is it to replace the cipher?)
3. Have you assessed the **Even-Mansour** variant of FAEST, and its performance when nested? 


I would also be curious to know how signing and verification runtime performance is affected by nesting. I'm guessing signing would be a linear slowdown, but what about verification?

-------------------------

nazirk | 2026-11-30 20:58:35 UTC | #3

Thanks for the thoughtful questions!  Yes, as you noted, enforcing the nested relation and nesting depth is essential, so we require every spending signature to prove the full nested relation.

1. We left recursive proofs and other proof-composition techniques as future optimization work. The size calculations deliberately use a naive, flat construction, so they should be read as a rough upper-bound estimate under the stated assumptions.
2. We haven’t done a broad survey of other primitives. SHA-256 was our main alternative, since both AES and SHA-256 are standardized and extensively studied. VOLE-in-the-Head is not inherently tied to AES, but efficiency depends heavily on how the computation is encoded. A naive SHA-256 circuit would be costly with QuickSilver, particularly because of its nonlinear Boolean operations and carry computations in modular additions. Making it competitive would likely require an optimized encoding or a proof system tailored to that computation, which remains a research direction.
3. We haven’t benchmarked the nested construction yet, so the quoted signature sizes come from applying FAEST’s size formula to the larger witness required by nesting. We plan to benchmark it soon and would be open to including FAEST-EM in that evaluation. For this initial writeup, we focused on ordinary AES-based FAEST for the reasons above.

Regarding runtime, we expect both signing and verification to grow roughly linearly with the number of AES computations. But again, we haven’t benchmarked the nested construction yet, so concrete signing and verification times remain to be measured.

-------------------------

jonasnick | 2026-12-02 10:31:27 UTC | #4

Great writeup, and a helpful contribution to the discussion. Using nesting to get watch-only wallets and stealth addresses is a really nice idea, and I think it is very useful to explore further.

You present NAEST as an alternative "stateless" path for SHRINCS. I think it should be a separate proposal, for two reasons.

First, the stateless path in BIP SHRINCS has advantages of its own, so replacing it with NAEST would not be a strict improvement:
- The stateless signature in BIP SHRINCS is 5,777 bytes. Your estimates for NAEST are 7,210 bytes (+25%) and 8,570 bytes (+48%), plus a KEM ciphertext per output for stealth addresses (1,088 bytes with ML-KEM-768). Additionally, FAEST-128f appears to be slower to verify than the SHRINCS stateless path and NAEST would be even slower. If a longer verification time were acceptable, the SLH-DSA parameters could also be tuned to result in smaller signatures than 5,777 bytes.
- The stateless path uses the SLH-DSA algorithms of FIPS 205 unchanged, just with a different parameter set. We benefit from the analysis that happened during standardization and afterwards. And it helps adoption because there are existing implementations.
- SLH-DSA has security proofs, and there are [draft proofs](https://github.com/SHRINCS/Security-Analysis) of the entire SHRINCS construction. For NAEST this is future work, as you say.
- I'm biased, but FAEST looks considerably more complex to me. That is hard to quantify. In our experience it takes less than an hour to explain SLH-DSA to an engineer with some cryptography background, including an intuition for why it is secure. Code size is a weak metric for complexity, but an AI-generated comparison of the two reference implementations puts FAEST's verification logic at around five times the code of SPHINCS+.

Second, I don't see how NAEST's watch-only and stealth address techniques can be combined with the SHRINCS stateful path. No one but the signer can compute a fresh public key for the stateful part, and reusing parts of the public key across different outputs defeats the point of watch-only and stealth addresses. Without the stateful path we lose the 548-byte signature optimization that SHRINCS offers.

I'd also like to point out that comparing just the signature sizes across schemes can be misleading, because size can be traded against key generation, signing and verification cost. Just as an example, with SLH-DSA parameters for the same 2^40 signature budget, you can get [4 kB signatures](https://blockstreamresearch.github.io/SPHINCS-Parameters/site/stateless.html#x=1,277.97132677592884,92.85068839729371,5.881553701063502,20&w=20,0.1,0.1,0.1,0.1&ow=1&c=40,5,44,12,256) at much higher signing and verification cost. The comparison gets more complicated once you take into account hardware acceleration (SHA-NI, AES-NI, vector instructions) and the average and worst-case verification time of a block (I am proposing the [verification density](https://github.com/SHRINCS/shrincs-bip/issues/32#issuecomment-7004825021) metric to help with that).

Overall I see NAEST as a proposal on a different, longer timeline than BIP SHRINCS. We have been exploring what we call SHRINCS+, which replaces SLH-DSA in the stateless path with more modern hash-based constructions, and I view NAEST along similar lines. SHRINCS+ so far keeps the same "poor" feature set as other hash-based signatures, but it can get 3.3 kB signatures at about 1.3x the signing and verification cost of the SHRINCS stateless path.

The next steps you outline here and in the blog post all look reasonable. An efficient, featureful and conservative signature scheme would be extremely valuable, including one that defaults to stealth addresses. I'm hoping the cost of those features can be reduced.

-------------------------

nazirk | 2026-12-03 20:47:59 UTC | #5

Thank you for the thoughtful and detailed feedback!



\> You present NAEST as an alternative “stateless” path for SHRINCS. I think it should be a separate proposal, for two reasons.


\> Second, I don’t see how NAEST’s watch-only and stealth address techniques can be combined with the SHRINCS stateful path.



Right, NAEST's advanced functions don't translate to SHRINCS' stateful path. We left a small note in the original writeups about NAEST not working with SHRINCS' hybrid public key format to hint at the incompatibility.



For us, SHRINCS gives a really useful way to think about PQ Bitcoin in the near term: a compact path for users who can handle state, backed by a safer but larger fallback. We like this framework and want to extend upon it. Specifically, we hope to spark discussion around the possibility of enhancing it with something that has some additional flexibility.



For now, we haven't researched the implementation-level details of a verifier that supports both a stateful hash-based signature and something NAEST-like. Our initial read is that the SHRINCS-like fallback structure is unsuitable.



While SHRINCS is particularly intuitive in its composition, we shouldn't let its single-verifier structure be a hard requirement in the conversation (and to be clear, we're not implying you are making that claim). Ultimately we have many options available to us. The reasonable ones should all be explored.



This research can be looked at as an opportunity to consider decoupling one of SHRINCS' constituent parts from the other. Or perhaps something else entirely. While the original post and blog post reference NAEST as a replacement to SLH-DSA in SHRINCS, that is more a starting point for discussion than a prescriptive proposal.



All that's to say: if a NAEST descendant was to mature to the point of a specification, it would most certainly warrant its own distinct proposal.



\> If a longer verification time were acceptable, the SLH-DSA parameters could also be tuned to result in smaller signatures than 5,777 bytes.

\> I’d also like to point out that comparing just the signature sizes across schemes can be misleading, because size can be traded against key generation, signing and verification cost.



Definitely! FAEST has a parameter spectrum as well which deserves exploration. Base FAEST can go as low as \~3.5 kB (3,498 bytes for pk + sig in FAEST v3) with the FAEST-EM-128s variant, albeit with a hit to verifier speeds.



As you noted, our NAEST figures are estimates derived from FAEST’s size formula. If deemed worthwhile, we will measure signing and verification, compare parameter choices at comparable security and validation costs, and include the transaction overhead of stealth addresses.



\> SLH-DSA has security proofs, and there are draft proofs of the entire SHRINCS construction.



FAEST itself already has security proofs and builds on the established approach of constructing signatures from zero-knowledge proofs of knowledge.



There is quite a bit of prior work behind this framework. Picnic is one example and made it to NIST’s third round as an alternate candidate, though it used LowMC, whose security NIST felt needed more analysis.



FAEST uses AES, which gives us a much more extensively studied primitive to build on. The proof machinery has been through peer review too: FAEST and VOLE-in-the-Head were published at CRYPTO 2023, QuickSilver at CCS 2021, and FAEST recently advanced to Round 3 of NIST's additional signatures process.



NAEST reuses that proof machinery, so while the modified construction needs its own analysis, we won’t be starting from scratch.



\> I’m biased, but FAEST looks considerably more complex to me.



This question of complexity is going to come up a lot, so I do want to take a moment to separate concerns for other readers out there. Complexity lives on multiple axes, and it's important not to view it as a single thing.



Most conversations rest on the underlying mathematical complexity of structured hardness assumptions. There’s a wide gap between “we know of no efficient quantum attack” and “we can prove that no such attack exists.” We can call that unmanaged complexity.



Then there is the complexity of a VOLEitH-like protocol: the proof system itself, how the protocol fits together, and the implementation details. While there is overhead here, it's something that can be systematically worked down. We can call this managed complexity. This is not to hand-wave protocol or implementation complexity. A subtle bug in a complex verifier or an edge case in a proof system can be just as dangerous as a broken assumption.



The difference is that managed complexity can be addressed with a good specification, independent implementations, and formal verification. And there's of course a spectrum. I think a fixed-circuit VOLEitH signature sits somewhere in-between SLH-DSA and a general-purpose SNARK verifier.



So the tradeoff NAEST is trying to explore isn't "simple vs. complex" in the abstract; it's whether taking on more protocol complexity is worth it to regain wallet features. Whether that tradeoff clears Bitcoin's bar is an open question (and perhaps the answer changes on different time horizons).

-------------------------

benjaminevans | 2026-12-04 18:36:28 UTC | #6

One concrete implementation point: commit the nesting depth and NAEST variant in the address/public-key encoding and include them in the Fiat–Shamir transcript, not only inside the proof. Otherwise an intermediate watch-only ciphertext used as a plain FAEST key could verify under a top-level key unless every verifier enforces a canonical depth tag. This also gives wallets a clean way to reject cross-depth address reuse.

-------------------------

nazirk | 2026-12-04 21:47:35 UTC | #7

Thanks for flagging this! The verifier already fixes the full nested relation, so a plain FAEST signature wouldn’t pass anyway.

-------------------------

