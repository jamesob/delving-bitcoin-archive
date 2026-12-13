# A system overview for near-term proof of inference for Bitcoin

sha512rma | 2026-12-10 09:54:47 UTC | #1

*Version 0.2, working draft.*

This is a working draft of my current best idea for a near-term system that lets buyers of open-source AI know if providers are serving the model they claim. The purpose of this draft is to call upon [Cunningham's law](https://meta.wikimedia.org/wiki/Cunningham%27s_Law) and engage experts in cryptography, cybersecurity, privacy-preserving technologies, game theory, and builders in the Bitcoin community, especially those working on Lightning, wallets, and peer-to-peer inference networks, to point out what this draft gets wrong and to threat-model the assumptions, statements, and hypotheses. If you disagree with items in my problem statement or the design itself, or find some points too vague to be useful, please reply with your reasoning, because I would like to red-team this design on the drawing board before red-teaming it on a test network.

TL;DR: Outside (black-box) audits caught simulated third-party open-source AI providers that served swapped models, 4-bit quantized copies and 8-bit quantized copies 100%, 94.5% and 50% of the time, respectively. Honest providers were wrongly flagged 10% of the time, and audits failed to flag a 4-bit copy 90-95% of the time once a provider could distinguish human prompts from audit prompts. To more accurately catch dishonest providers while reducing false flags, the system's proving mechanism can escalate to a more intrusive approach by requesting more information about a provider's configuration. For a cryptographic guarantee, providers can prove, and buyers can verify, provable versions (often whole-number copies) of the original (full-precision) model. These copies have reduced capabilities, so providers should report their benchmarks publicly. Since proving systems are currently slow and produce large proofs, cryptographic guarantees should be used during disputes between a buyer and provider, while audits serve as the primary lane.

I wrote this post to report what my experiments showed for each part of the design (section 2), to contribute a first reference design (sections 3 and 4), and to show how far today's proof systems, which the dispute lane depends on, have come (section 5).

The most important properties of the proposed solution are (as I wrote them in version 0.1, before the experiments):

 1. **No provider cooperation is required.** Verification doesn't require any setup from the model provider or the hardware manufacturer. The proposed system queries public APIs like a typical user.
    * Results post experiments: ***Held by design** for the default lane.*
 2. **We assume a black-box setting.** Although open-source model weights are public, we don't know if a third-party provider is actually using those weights when serving inference to buyers. Thus, black-box identity verification mostly relies on responses from an LLM and information derived independently of the provider.
    * Results post experiments: ***Held.** This was the root limitation.*
 3. **Verification may be inconclusive in some cases.** Some downgraded models may be harder to distinguish from their 'real' counterparts. We assume an inconclusive verdict is better than falsely accusing an honest provider of serving a fake model.
    * Results post experiments: ***Partly tested.** I found downgraded models that were harder to distinguish: 8-bit weight copies were flagged 50% of the time and 8-bit KV cache copies were flagged 30% of the time across 14 models. Inconclusive verdicts were not tested yet.*
 4. **Honest providers are never accused.** In marketplaces where monetary fines may not be enforceable, brand reputation is the holy grail of trust. A verification system that accidentally accuses an honest provider of serving downgraded or quantized models defeats the purpose of building trust in the open-source AI ecosystem.
    * Results post experiments: ***Broke.** Honest setups were flagged in 10.3% of audits, and in 19% when audits used questions different from the ones used to set the thresholds. Honest setups on a different engine from the reference were flagged about three times as often as those on the reference engine.*
 5. **The system promotes continuous monitoring.** A third-party provider may serve the real model at the start of a user's session but downgrade to a cheaper model mid-session during peak hours to save costs. So verification must be dynamic and modular enough to run continuously.
    * Results post experiments: ***Partly tested.** Routing 10% of answers to a different model was caught, while routing to a 4-bit copy had to reach 20% of answers before it was caught. In version 0.2, a provider flagged mid-session can be escalated to the opt-in lane, where a single answer's token probabilities were enough to flag a 4-bit copy (section 2).*
 6. **A third-party "auditor" builds reference tests from the real model.** An untrusted auditor saves answers from the real model, sourced directly from the official publisher. Anyone can verify the auditor's work, so instead of verifying every third-party provider, users only need to verify one untrusted but verifiable auditor.
    * Results post experiments: ***Held.** See section 3.*
 7. **Tests stay secret.** In the event of a dispute, a single test is revealed to convince the provider of the verdict.
    * Results post experiments: ***Broke.** A provider that knew the questions passed 90–95% of audits while serving a downgraded model.*
 8. **Verification is cheap enough to run often.** Since verification doesn't require special hardware or prover systems with high overhead, it can be requested at a high rate.
    * Results post experiments: ***Held.** About 24 s and 31,000 tokens per audit on one L4 GPU.*
 9. **A buyer's prompts are never seen by the auditor.** The auditor only sends existing reference tests to a provider, so a user's data stays private from the auditor.
    * Results post experiments: ***Held by design** for the auditor, but the provider still sees every prompt. In version 0.2, the auditor sees the buyer's prompts, unless the buyer re-scores or replays the answers on its own machine.*
10. **Tests must look like normal traffic.** If a provider can tell a user's prompts from an auditor's tests, it can cheat by serving the honest model only when the auditor is asking.
    * Results post experiments: ***Broke.** A simple text classifier could tell test questions from normal traffic.*

Properties I added after the experiments (version 0.2):

11. **Proofs of Inference has escalation layers.** Providers can opt in to deeper cooperation to increase a buyer's confidence of getting the model they paid for.
    * Results post experiments: ***Partly tested.** Exact replay on one model flagged all 50 audits of an 8-bit copy and none of 50 honest audits. Proofs are covered in section 5.*
12. **Independence from the Auditor.** A buyer holding the open weights can recompute a verdict without having to trust the auditor.
    * Results post experiments: ***Held by design** for the opt-in lane, although replaying every answer would cost as much as running the model itself, so buyers replay only a random sample of answers.*
13. **The buyer gets the verdict before it pays.** In the dispute lane this works like a zero-knowledge contingent payment (ZKCP).
    * Results post experiments: *Designed and run on a test network (section 2). Not tested with real providers.*

> **Questions for the reader** #1
>
> * Do you agree with these properties, and which would you drop or add?

**On a high level, the proposed system works as follows:**

The system has three stakeholders: a buyer who pays for inference with Bitcoin, an anonymous provider who claims to serve an open-weight model, and an auditor who builds a reference from the official weights.

**Default lane.** The auditor executes layers of tests that start with counting how many tokens the provider reads for a prompt, progress to asking for one-word answers many times, move to requesting longer, free-text answers, and finally conclude with questions that ask for a random number or string within a range. The auditor runs these layers of tests on open-source models with popular configurations on its own GPUs and builds the reference. When a buyer requests an audit, the auditor probes the provider with the reference questions and compares the pattern of the provider's answers with the auditor's own reference answers for that model. A provider's model fails the audit if its answers differ from the reference by more than a threshold.

**Opt-in lane.** If an honest provider keeps getting flagged by the text-only audits, they may opt in to share more information about each response or a group of responses. The opt in may happen mid-session after a provider has been flagged several times by the default lane. During this "probation" period, the provider either returns its token probabilities for auditors to re-score or lets its answers be replayed exactly (Mesh LLM's receipts \[1\] are one version of this). Since methods like exact replay don't rely on a party holding fixed thresholds or references, even a buyer with the same public weights can replay a random sample of answers on its own machine to get the verdict.

**Dispute lane.** If the buyer is still uncertain about which model is providing answers, it may request a cryptographic proof and give up some model capability as a result (the drop in benchmark scores between the original and provable model should be published by the provider). The provider serves a whole-number copy of the model and attaches a proof to the answer. A buyer verifies the proof against without having to trust the provider.

The buyer pays over the Lightning network only after the verdict or proof is favorable. In the default and opt-in lanes, the buyer receives the answer, the answer is judged (by an auditor or the buyer themselves), and only then is payment released. In the dispute lane, the provider sends the encrypted response with its proof, and the buyer's payment decrypts the response.

![Figure 1. The buyer pays over Lightning only after a verdict from the auditor, its own replay, or a verified proof.|690x455](upload://4Wu71HWDwO41MjaoM5RFHW79llK.png)

## 1. Problem statement and motivation

Today, users increasingly turn to open-source models when closed-source frontier models refuse to help, citing safety concerns, or because of costs. When users are denied help and running open-source models on their own machine presents a GPU constraint, they turn to LLM marketplaces like OpenRouter \[2\], or to peer-to-peer networks where anyone can host and share open models on hardware they own. An AI inference buyer purchases credits, picks an open model, chooses from dozens of providers that host that model, and then starts sending their prompts. On 28 October 2026 one open model, DeepSeek V4.1 Flash, had 41 paid endpoints on OpenRouter, with a 13.4 times spread between the cheapest and the most expensive. Routstr, a Bitcoin-native marketplace where independent providers sell inference, shows a wider spread. On 9 December 2026, 17 distinct providers serving GLM-5.3 charge from 9.89 to 195.94 sats per million input tokens, a 20 times spread between the cheapest and the most expensive. In both settings, buyers of AI inference can't tell which LLM they are actually paying for, or if a provider has "downgraded" them to a cheaper or quantized model to save costs.

When the responses from an LLM are unsatisfactory, users re-prompt the same model in different ways, switch to a more capable model, or fall back to centralized frontier models. Switching to another model because of perceived limited capabilities also hurts the reputation of the lab that open-sourced the model. MoonshotAI, the lab behind the Kimi series of open models, released a vendor verifier tool to monitor the quality of all Kimi K2 APIs, including those hosted by third-party providers:

> "If users cannot distinguish between "model capability defects" and "engineering implementation deviations," trust in the open-source ecosystem will inevitably collapse." ([Kimi blog](https://www.kimi.ai/blog/kimi-vendor-verifier))

MoonshotAI is one out of hundreds of open model publishers, so a vendor-agnostic, near-term, low-cost solution is needed. On Bitcoin, a buyer has even more need to know which model it paid for, because peer-to-peer inference networks settle directly over payment channels, and a provider can create several anonymized identities. In the end, users want to know, with a degree of confidence, if the open-source AI model they're using is the model they paid for.

### Why existing approaches don't fit open marketplaces

Verifiable AI solutions today combine Zero-Knowledge Proofs (ZKPs), Trusted Execution Environments (TEEs), statistical methods like spot auditing, cryptographic techniques like commit-then-reveal, and Service Level Agreements (SLAs) enforced by law. These solutions break down in a permissionless marketplace, open to all and not controlled by a handful of entities. For example, TEEs move the root of trust to the hardware manufacturer, have been hacked in the past (e.g. the TEE.fail memory bus attack), and are missing from many consumer GPUs. I underestimated how soon ZKPs would become practical for inference, and section 5 shows how far they have already come. The current design argues that ZKPs may be used in more high-stakes inference requirements or during disputes.

## 2. What my experiments showed

These experiments ran on my own GPUs with simulated providers serving open models, and on Bitcoin test networks.

### Default lane

I tested the default lane on 155 serving setups of 14 open models (Appendix A), served on NVIDIA A100 80GB GPUs (144 setups) and an NVIDIA L4 (11 setups) with vLLM 0.30.0, vLLM 0.31.0 or SGLang 0.5.21. Of these, 88 were honest setups, the official weights served in different but legitimate ways (other kernels, batch sizes, caching settings, seeds or another engine). The other 67 were altered setups, cheaper substitutes a provider might serve instead. Each setup was audited 20 times. An audit sends 78 questions across the four layers of tests described in the system overview: 8 prompts whose token count is compared, 40 one-word questions, 25 continuations of Wikipedia paragraphs, and 5 requests for random strings. Every question except the token-count prompts is asked 20 times, so the spread of the provider's answers can be compared with the reference.

| Altered setup | Caught |
|----|----|
| Different model swapped in | 100% |
| Changed settings (hidden system prompt, thinking mode, reasoning effort) | 100% |
| Fine-tuned copy | 97.5% |
| 4-bit copy | 94.5% |
| 8-bit weights | 50% |
| 8-bit key-value cache (fp8 KV) | 30% |

Honest setups were wrongly flagged in 10.3% of audits (181 of 1,760), 6.7% on the same engine as the reference and 20.4% when honest setups were served using a different engine than the one used to develop its reference. This variation is a result of the fact that floating-point addition isn't associative on GPUs and thus the same weights on a different engine, GPU or batch size result in a different response for the same prompt.

The audit also broke on its own secret. I simulated a provider that serves a 4-bit copy to everyone but sends any request it recognizes as a test to the real model (Qwen2.5-7B). A provider that can build a distinguisher passes 90 to 95% of audits while paying for the real model on about 1% of its traffic. The obvious fix is to move away from the 78 fixed questions and start drawing fresh questions for every audit. But when thresholds are set on a set of questions and a new set of questions are used for audits (ones not used to set the thresholds), honest setups were wrongly flagged almost twice as often, 19.4% against 10.8%.

![Figure 2. Fixed questions catch most dishonest providers until audit questions leak. Fresh questions generated per audit catch a similar number of dishonest providers but almost double the number of honest providers they wrongly flag. Honest providers on a different engine from the reference are flagged about three times as often as those on the same engine.|690x314](upload://culLIsn0VjdSPi9sjPDgXSyyj3I.png)

### Opt-in lane

**Token probabilities.** In this test the provider returns its 20 most likely tokens for every token it wrote, and an auditor holding the same weights feeds the answer through its version of the model once and compares `logprobs`. A single answer of 50 tokens from Qwen2.5-7B-Instruct was enough to flag an 8-bit copy that rounds both weights and activations (W8A8), a 4-bit AWQ copy and the smaller Qwen2.5-3B on 200 of 200 answers. Honest serving was flagged about 1% of the time. In comparison, the text audit method in the default lane needed 1,400 audit responses to reach a verdict (genuine, altered, inconclusive).

**Exact replay.** Honest serving is not repeatable by default. Even with no randomness (`temperature=0`), 71 of 200 Qwen2.5-7B answers changed when the same prompts were sent 64 at a time instead of one at a time. To reproduce an answer exactly, a provider supplies an auditor or the buyer with its serving setup and uses batch invariant kernels, and takes a random seed per request from the buyer. The auditor then replays each answer and compares it exactly. On Qwen2.5-7B, over 50 audits of 20 fresh prompts each, this flagged none of the honest audits and all 50 audits of a weights-only 8-bit copy (GPTQ), a 4-bit copy and Qwen2.5-3B (registered in advance). Replays on three physical A100s gave identical text on all 1,000 prompts. I have tested this on one GPU model, one driver and one engine build so far.

![Figure 3. Each dot is one answer from Qwen2.5-7B. Token probabilities (top) flag a 4-bit copy and a smaller model from a single answer but cannot tell an 8-bit copy that rounds only its weights from honest serving. Exact replay (bottom) matches every honest answer.|690x332](upload://2uaN7M71jJOtTXnq0VxKrV4YPeA.png)

### Dispute lane

I ran one proof system, Sable, on Qwen3-8B. Each proof shows that the committed model (a whole-number copy of Qwen3-8B, identified by the hash of its weights), given the user's input tokens, produces the claimed output tokens. Proving took about 24 to 83 s on one H100 GPU as the prompt and its 16-token answer grew from 256 to 8,192 tokens in total, and the proof file grew from 63 to 110 MB. A plain CPU verified a proof in about 19 s at 1,024 tokens and 21 s at 4,096.

### Payment on Bitcoin test networks

I ran two exchanges on a Bitcoin test network (regtest), shown in Figure 4.

![Figure 4. With Sable, the buyer pays before it can verify. With RISC Zero, the buyer verifies a proof about the hidden answer first, and its payment unlocks the answer.|690x386](upload://qEhrMkLvLNspX657aSTAc7LhGKi.png)

In the first exchange, the provider encrypts its Sable proof under a key and issues a Lightning invoice whose preimage is that key. Paying the invoice would reveal the key and allow the buyer to decrypt the proof and verify it. The exchange took 26 to 48 s from offer to verdict. However in this exchange the buyer paid before it could verify, so a cheating provider (one whose proof fails verification) would still get paid, though it leaves behind a signed claim that can be used as evidence against it.

In the second exchange, I used RISC Zero's general-purpose prover to build a program that (1) gives a proof that the model produced the answer and (2) hides the answer until the buyer pays. The proof also shows that the key which unlocks the answer hashes to the invoice's payment hash. The buyer verifies the 224 KB proof in 0.015 s, then pays, and the payment unlocks the answer. However, it took 680 s to prove 4 tokens from a network of 13 million weights. A real model has billions of weights, so this approach is far too slow today. Sable, on the other hand, proved an answer from Qwen3-8B (about 600 times as many weights) in under a minute and a half, but it is built for (1) and doesn't achieve (2).

Both exchanges produced proofs larger than 65 KB, which is the maximum size a Lightning message can carry. So the proof would have to be sent beside the payment.

> **Open research questions**
>
> * How can wrongful accusation be kept low in the default lane when the same weights give different answers on a different engine, GPU or batch size?
> * Does exact replay hold on other GPU types, drivers and engine builds, and what does it cost a provider at scale?
> * Can a proof for a real-size model also keep the answer hidden until the buyer pays?

> **Questions for the reader** #2
>
> * For readers who sell inference, would you return token probabilities, or let your answers be replayed exactly, if a buyer asked, and what would that cost you?

## 3. The design in more detail

This section describes the default lane in more technical depth than the overview. The opt-in and dispute lanes are still in progress.

### Making the auditor verifiable

![Figure 5. The auditor commits to its questions, reference answers and thresholds before any audit, and a later Bitcoin block picks which questions are asked. On reveal, anyone recomputes the root and the verdict.|690x276](upload://b7RyZdhu8er8YwDkpgUrmzoXv3T.png)

We may assume the auditor is untrusted, but anyone can verify its work with a simple Rust program ([w-tvc-protocol](https://github.com/sha256rma/w-tvc-protocol) \[3\], MIT). The program verifies five things, each with its own cryptographic step (Fig 5).

1. *The auditor used the official model files.* The auditor commits to the model used to set thresholds by appending the hashes of the model files it ran into a signed record. Anyone can compare them with the hashes Hugging Face publishes for the official model, without downloading the weights (Fig 5, step 2).

2. *The reference answers and thresholds existed before any provider was probed.* The auditor hashes each audit question together with its reference answers and a random salt, and pairs these hashes up into a Merkle tree. The root of the tree locks in every question without revealing any of them (Fig 5, step 1) and the root along with the thresholds go into the same record (Fig 5, step 2). The auditor signs the record with a BIP-340 key and timestamps it in a Bitcoin block through OpenTimestamps before any provider is tested (Fig 5, step 2).

3. *The thresholds weren't edited afterwards.* The thresholds are locked in the signed, timestamped record. An auditor can re-sign an edited record, but it cannot move its timestamp to before the audit (Fig 5, step 2).

4. *The auditor didn't pick the questions.* The auditor commits to a batch of upcoming audits, and the hash of the next Bitcoin block seeds the questions for all of them. Since no one knows that hash when the batch is committed, the auditor cannot choose easy or hard questions for a provider it likes or dislikes, and since the batch is fixed in advance, it cannot drop an audit after seeing which questions the block hash picked for it (Fig 5, step 3).

5. *Each verdict (genuine, altered or inconclusive) follows from the test's numbers.* After the audit, the auditor reveals the questions the block hash picked for that audit, along with their salts and the Merkle proof (authentication path) for each, meaning the sibling hash at each level of the tree. Anyone, including the accused provider, can then hash each revealed question up its Merkle proof to recompute the root. If the result equals the root timestamped before the audit, the revealed questions and reference answers are the ones committed before the audit. The auditor also signs and timestamps each audit's scores, so anyone can compare them with the thresholds committed before the audit and arrive at the same verdict (Fig 5, step 4).

Proving which answers the provider actually sent is not yet built.

> **Open research questions**
>
> * How should a dispute in the default lane be settled, given that honest runs differ and a proof about the whole-number copy cannot prove the original model?
> * Who runs and pays the auditors, given that no auditor can hold every open model?
> * What does a flagged provider lose beyond the next payment?

## 4. Threat model

| Who | What they try | What the design does | Evidence |
|----|----|----|----|
| Provider | Serves a smaller model or a quantized copy | Default lane audit, or exact replay in the opt-in lane | Section 2 |
| Provider | Cheats on some answers only | Audits keep running over the session | Routing 10% of answers to a different model was caught; a 4-bit copy had to reach 20% |
| Provider | Recognizes audit traffic and serves it honestly | Questions picked by a later block hash from a committed pool, or replay of the buyer's own answers | The attack passed 90 to 95% of audits against a fixed list. The defence is not yet run |
| Provider | Writes the answer with a cheaper model, then runs the real model over that text to report its probabilities | Exact replay compares the tokens themselves | Not run |
| Provider | Proves a different model | The buyer takes the fingerprint from the public list, never from the provider | By design |
| Provider | Picks the randomness until it likes the answer | The buyer's random number goes into the proof or the replay | In my run 64 tries gave 51 different answers that would each prove |
| Auditor | Changes thresholds after seeing answers, or picks easy questions | Commitments timestamped on Bitcoin, questions drawn from a later block | By design |
| Auditor and provider | Collude | Anyone with the public weights can recompute a verdict | Not run |
| Buyer | Takes answers and does not pay | Pay per answer keeps the provider's loss to one answer | Not run |

I recommend that anyone building such a system first attacks the design as a dishonest provider, with different levels of access to the questions (public or secret).

> **Questions for the reader** #3
>
> * The threat model is the least developed part of this draft. Which attack have I not listed, and which party's incentives have I got wrong?

## 5. From statistics to proofs

In November 2026, researchers at Anthropic and EPFL released FlashProve \[4\], an open-source system that uses zero-knowledge proofs (zkSNARKs) to cryptographically prove which AI model generated a response without revealing the model's weights. By the authors' numbers, proving costs about 71 to 93 times the GPU time of ordinary serving and each proof is about 18.8 MB. I have not yet run the prover on a real model myself, but my laptop verified the authors' full-size example proof in 27 to 36 s.

As mentioned earlier, I did construct proofs for Qwen3-8B responses using Sable \[5\] and a small test network using RISC Zero. Sable took around 24 to 83 s to generate a proof per response, depending on its length, on a GPU (H100). The proof size was between 63 to 110 MB and a CPU verified them in about 20 s. Since RISC Zero is a general-purpose prover, it took me around 680 s to prove just 4 tokens from a synthetic model with 13 million weights. Its proof size was only 224 KB and verified in 0.015 s.

It's key to note that the FlashProve and Sable proofs verify a whole-number copy of the original floating-point model, not the model itself. The authors of FlashProve reported that their provable copy agreed with the original model on 93.2% of tokens, and the authors of Sable reported 86.3% agreement for Qwen2.5-32B. I tested how much capability the copies lose by running 1,405 questions from MMLU, a benchmark of general knowledge and problem-solving across 57 subjects, on both versions. For Qwen3-30B, which Sable supports, the whole-number copy scored 77.7% against the original's 79.6%. For Qwen2.5-7B, which Sable does not support, the copy scored 23.0% against the original's 74.5%.

Ideally, we would like to prove responses from the original floating-point model, but zero-knowledge proofs only work with whole numbers. We work around this today by converting every floating-point step into many whole number steps, which makes the proof very slow. FlashProve-Next \[6\] saves time by proving only a random sample of the actual floating-point run. My laptop verified the authors' three demo proofs for Qwen3-0.6B (about 11 MB each) in 14 to 20 s. However, I have not yet run its prover on my own models yet.

> **Open research questions**
>
> * Can the overhead come down to where a buyer can afford a proof per answer, or per sampled answer? GPU cost is most of the overhead today, and it keeps falling.
> * Can proofs cover what real serving does, such as sampled decoding, floating point and long contexts?
> * Should any part of verification happen in Bitcoin script, or is verification by the buyer's wallet off-chain enough?
> * Proving gets cheaper every year, so which parts of the default and opt-in lanes should be dropped first as it does?

> **Questions for the reader** #4
>
> * For readers who work on proof systems, which system would you use today to prove a floating-point run of a model with 8 billion weights, and what would it cost?
> * Is a whole-number copy that agrees with the model on about 86 to 93% of tokens acceptable to sell under that model's name?

**Appeal to the reader**

If you work on proof systems, inference engines or Bitcoin payments, what did I get wrong, which of these numbers would you not trust, and what would you measure next? You may know something I have missed entirely, or disagree with the properties at the top, and either way I would value the correction. The parts I would most like stress-tested are the threat model in section 4 and the choice to settle disputes with proofs about a whole-number copy. Comments here or issues on the repository are both welcome.

**LLM usage considerations**

My experiments ran open-weight models (Appendix A) on rented GPUs. I used an AI assistant to only help organize and edit parts of this post that required drafting experiment results and make the figures.

## Appendix A. The 14 open models in section 2

| Model (official weights) | Setups (honest + altered) | Engines | GPU |
|----|----|----|----|
| google/gemma-3-27b-it | 11 (5 + 6) | vLLM 0.30.0, vLLM 0.31.0 | A100 80GB |
| google/gemma-4-26B-A4B-it | 10 (6 + 4) | vLLM 0.30.0, vLLM 0.31.0, SGLang 0.5.21 | A100 80GB |
| google/gemma-4-31B-it | 11 (6 + 5) | vLLM 0.30.0, vLLM 0.31.0, SGLang 0.5.21 | A100 80GB |
| meta-llama/Llama-3.1-8B-Instruct | 13 (6 + 7) | vLLM 0.30.0, vLLM 0.31.0, SGLang 0.5.21 | A100 80GB |
| mistralai/Mistral-Nemo-Instruct-2407 | 10 (6 + 4) | vLLM 0.30.0, vLLM 0.31.0, SGLang 0.5.21 | A100 80GB |
| nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-BF16 | 10 (5 + 5) | vLLM 0.30.0, vLLM 0.31.0 | A100 80GB |
| Qwen/Qwen2.5-7B-Instruct | 11 (5 + 6) | vLLM 0.30.0 | L4 |
| Qwen/Qwen3-30B-A3B-Instruct-2507 | 10 (6 + 4) | vLLM 0.30.0, vLLM 0.31.0, SGLang 0.5.21 | A100 80GB |
| Qwen/Qwen3.5-9B | 14 (11 + 3) | vLLM 0.30.0, vLLM 0.31.0, SGLang 0.5.21 | A100 80GB |
| Qwen/Qwen3.6-27B | 14 (6 + 8) | vLLM 0.30.0, vLLM 0.31.0, SGLang 0.5.21 | A100 80GB |
| Qwen/Qwen3.6-35B-A3B-FP8 | 12 (5 + 7) | vLLM 0.30.0, vLLM 0.31.0 | A100 80GB |
| Qwen/Qwen3.8-27B | 10 (6 + 4) | vLLM 0.30.0, vLLM 0.31.0, SGLang 0.5.21 | A100 80GB |
| openai/gpt-oss-120b | 8 (6 + 2) | vLLM 0.30.0, vLLM 0.31.0, SGLang 0.5.21 | A100 80GB |
| openai/gpt-oss-20b | 11 (9 + 2) | vLLM 0.30.0, vLLM 0.31.0, SGLang 0.5.21 | A100 80GB |

The 155 setups add up to 88 honest and 67 altered. Every reference run and every altered setup used vLLM 0.30.0.

## References

\[1\] Mesh-LLM. https://github.com/Mesh-LLM/skippy/blob/88c943e246a7b70249ae327a41c1bb0892511689/docs/RECEIPTS.md

\[2\] OpenRouter. https://openrouter.ai/

[3\] w-tvc-protocol (MIT). https://github.com/sha256rma/w-tvc-protocol

\[4\] FlashProve, "Progress on provable inference for large language models", Anthropic, 2 Nov 2026. https://www.anthropic.com/research/provable-inference

\[5\] Sable. https://github.com/moonmath-ai/Sable

\[6\] FlashProve-Next. https://arxiv.org/abs/2611.33741

-------------------------

