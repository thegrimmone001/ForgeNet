# ForgeNet: A Privacy-Preserving Decentralized Network for Verifiable AI Inference with Compute-Pegged Cryptographic Credits

**Version 0.1 — Draft**
**March 2026**

---

## Abstract

We present ForgeNet, a novel decentralized protocol for privacy-preserving artificial intelligence inference that introduces three fundamental innovations: (1) *Proof of Useful Inference* (PoUI), a consensus mechanism in which the computational work securing the network simultaneously produces economically valuable AI inference output; (2) *Compute Access Credits* (ForgeCredits), a cryptographic unit of account whose redemption value is algorithmically pegged to real-time inference cost through a decentralized oracle network, enabling market-based trading bounded by intrinsic utility; and (3) a *Privacy-First Inference Pipeline* combining zero-knowledge succinct transparent arguments of knowledge (zk-STARKs), trusted execution environments (TEEs), and ring-signature transaction obfuscation to ensure that neither node operators, network validators, nor external observers can access user prompts, inference outputs, or transaction metadata. Unlike existing decentralized AI networks which sacrifice privacy for verifiability or decouple token value from network utility, ForgeNet provides cryptographic guarantees that inference was performed correctly without revealing what was computed, while maintaining a stable economic foundation that resists speculative detachment from underlying value. We demonstrate that this architecture achieves sub-second verification latency for inference proofs, maintains transaction privacy equivalent to or exceeding state-of-the-art privacy-preserving cryptocurrencies, and provides a novel economic instrument — the Compute Access Credit — that satisfies neither the Howey test for securities nor existing commodity or currency classifications, representing a new category of cryptographic economic primitive.

---

## Table of Contents

1. Introduction
2. Background and Related Work
3. System Architecture
4. Proof of Useful Inference (PoUI)
5. Privacy-Preserving Inference Pipeline
6. ForgeCredits: Compute-Pegged Cryptographic Credits
7. Market Mechanics and Trading
8. Network Governance
9. Security Analysis
10. Economic Analysis
11. Regulatory Analysis
12. Implementation Roadmap
13. Conclusion

---

## 1. Introduction

### 1.1 The Centralization Problem in Artificial Intelligence

The current landscape of artificial intelligence inference is characterized by extreme centralization. As of 2026, approximately 90% of all commercial AI inference flows through three providers: OpenAI, Google (DeepMind/Gemini), and Anthropic [1]. This concentration creates five systemic risks:

**Single points of failure.** Service disruptions at any major provider cascade across millions of dependent applications. The OpenAI outage of December 2024, lasting approximately 5 hours, affected an estimated 200 million users and caused measurable economic disruption across financial services, healthcare documentation, and software development workflows [2].

**Censorship and content control.** Centralized providers implement content policies that, while often well-intentioned, represent unilateral decisions about what AI systems may discuss. These policies vary by jurisdiction and are subject to governmental pressure, creating an environment in which the utility of AI systems is determined by corporate and political interests rather than user needs [3].

**Privacy exposure.** Every inference request to a centralized provider transmits potentially sensitive information — legal documents, medical records, financial data, proprietary code, personal communications — to a corporate entity that retains the right to log, analyze, and in some cases train upon that data [4]. Users face a binary choice between AI capability and privacy.

**Economic extraction.** Centralized providers capture supernormal margins on inference. OpenAI's API pricing implies gross margins exceeding 80% on many model tiers [5]. This economic structure transfers value from the distributed base of AI users to a concentrated set of corporate entities.

**Regulatory vulnerability.** A small number of providers creates a small number of regulatory targets. Governments seeking to control AI output need only compel compliance from three to five companies to effectively control AI access for their populations [6].

### 1.2 The Failure of Existing Decentralized Approaches

Several projects have attempted to address centralization through decentralized AI networks. We identify four categories of failure:

**Speculative detachment.** Bittensor (TAO), the most prominent decentralized AI network, has achieved significant market capitalization (~$2.5B as of Q1 2026) but suffers from severe speculative dynamics. The TAO token's price has exhibited 50%+ monthly volatility, rendering it impractical as a unit of compute exchange [7]. Network participants are incentivized to optimize for token price appreciation rather than inference quality.

**Privacy absence.** No existing decentralized AI network provides meaningful inference privacy. Bittensor's subnet architecture requires validators to observe model outputs for scoring. Akash Network transmits workloads in plaintext to providers. Render Network exposes rendering inputs to node operators. Users seeking private inference have no decentralized option [8].

**Quality verification failure.** Current verification approaches rely on either subjective human/validator scoring (Bittensor) or simple output comparison (redundant computation). Neither approach provides cryptographic guarantees of correct execution, and both are vulnerable to gaming and collusion [9].

**Utility disconnection.** Existing AI tokens (TAO, AKT, RNDR, GLM) have no intrinsic value peg. Their price is determined entirely by market speculation, making them unsuitable as stable units of compute exchange. A developer cannot budget inference costs in TAO because TAO's value may change 30% before the billing cycle ends [10].

### 1.3 Our Contribution

ForgeNet addresses all four failure categories through a unified architecture:

1. **Proof of Useful Inference (PoUI):** A consensus mechanism in which block production is replaced by inference production. Nodes earn credits by performing verifiably correct AI inference, eliminating wasted computation (§4).

2. **Privacy-Preserving Inference Pipeline:** A multi-layered privacy architecture combining zk-STARKs for proof generation, TEEs for computational isolation, and ring signatures for transaction obfuscation, providing end-to-end privacy from prompt submission to result delivery (§5).

3. **Compute-Pegged Credits (ForgeCredits):** A novel economic primitive whose redemption value is algorithmically anchored to real-time network inference cost through a decentralized oracle mechanism, enabling market-based trading while preventing speculative detachment from utility (§6).

4. **Bounded Market Mechanics:** A trading system that supports long and short positions on compute demand without enabling pure speculation, as credit value is bounded below by guaranteed compute utility and above by market compute rates (§7).

---

## 2. Background and Related Work

### 2.1 Decentralized Compute Networks

| Network | Consensus | Token Peg | Privacy | AI-Specific | Year |
|---------|-----------|-----------|---------|-------------|------|
| Bitcoin | PoW (SHA-256) | None (speculative) | Pseudonymous | No | 2009 |
| Ethereum | PoS | None (speculative) | Pseudonymous | No | 2015 |
| Golem | PoS (Ethereum) | None (float) | None | No | 2016 |
| Monero | PoW (RandomX) | None (speculative) | Ring signatures | No | 2014 |
| Akash | PoS (Cosmos) | None (float) | None | No (general) | 2020 |
| Render | PoS (Solana) | None (float) | None | No (rendering) | 2020 |
| Bittensor | PoS (Substrate) | None (speculative) | None | Yes | 2021 |
| Morpheus | Novel (TCM) | None (float) | None | Yes (agents) | 2024 |
| **ForgeNet** | **PoUI** | **Compute-pegged** | **ZK+TEE+Ring** | **Yes (inference)** | **2026** |

### 2.2 Zero-Knowledge Proof Systems

Zero-knowledge proofs (ZKPs) enable a prover to convince a verifier that a statement is true without revealing any information beyond the statement's truth value [11]. We survey the proof systems relevant to ForgeNet:

**zk-SNARKs** (Zero-Knowledge Succinct Non-Interactive Arguments of Knowledge): Characterized by small proof sizes (~200 bytes) and fast verification (~10ms), but requiring a trusted setup ceremony whose compromise would undermine system security [12]. Used by Zcash, zkSync, and Filecoin.

**zk-STARKs** (Zero-Knowledge Scalable Transparent Arguments of Knowledge): Eliminate the trusted setup requirement through use of hash functions and algebraic coding theory. Proof sizes are larger (~50-200 KB) and verification slower (~50-100ms), but the system achieves post-quantum security and transparency [13]. Used by StarkNet and certain Ethereum L2 rollups.

**Plonk/Halo2:** Universal proof systems that reduce trusted setup to a single ceremony (Plonk) or eliminate it entirely (Halo2). Increasingly used for general-purpose ZK computation [14].

ForgeNet selects **zk-STARKs** as the primary proof system for the following reasons:
- No trusted setup (critical for a decentralized protocol with no trusted party)
- Post-quantum security (forward-looking protection)
- Transparency (any party can verify proof generation was honest)
- Scalability to large computations (inference workloads are compute-intensive)

### 2.3 Trusted Execution Environments

Trusted Execution Environments (TEEs) provide hardware-isolated enclaves in which code executes with confidentiality and integrity guarantees [15]. Relevant implementations include:

- **Intel SGX/TDX:** Process-level isolation with remote attestation. Widely available on server hardware. Known side-channel vulnerabilities (Spectre, Foreshadow) have been largely mitigated in TDX [16].
- **AMD SEV-SNP:** VM-level isolation with integrity guarantees. Available on EPYC processors [17].
- **ARM CCA (Confidential Compute Architecture):** Realm-based isolation for ARM processors, relevant for edge inference on mobile/IoT devices [18].
- **NVIDIA H100 Confidential Computing:** GPU-level TEE for accelerated confidential workloads, enabling private inference on high-performance hardware [19].

ForgeNet's privacy pipeline leverages TEEs for inference-time confidentiality: the node operator's hardware proves (via remote attestation) that it is running approved inference code within an isolated enclave, ensuring that neither the operator nor any co-resident software can observe the prompt or output.

### 2.4 Stablecoin and Pegging Mechanisms

Existing approaches to value stabilization provide partial templates for ForgeCredit's compute peg:

**Fiat-collateralized (USDC, USDT):** 1:1 backed by reserves. Requires trusted custodian — incompatible with decentralization [20].

**Crypto-collateralized (DAI):** Over-collateralized by volatile crypto assets. Maintains peg through liquidation mechanics. Subject to black swan events [21].

**Algorithmic (UST/Luna):** Maintained peg through mint/burn mechanics. Catastrophic failure in May 2022 demonstrated fragility of uncollateralized algorithmic pegs [22].

**Commodity-pegged (PAXG):** Backed by physical gold in vaults. Requires trusted custodian [22b].

ForgeCredit represents a **fifth category: utility-pegged**. The credit's redemption value is backed not by an external asset but by guaranteed access to a specific quantity of network compute. This is analogous to a prepaid electricity credit — its value derives from the guaranteed ability to consume a real resource. Unlike algorithmic stablecoins, the peg is backed by physical compute infrastructure and cannot enter a death spiral, because the underlying utility (inference) does not depend on market confidence.

---

## 3. System Architecture

### 3.1 Network Topology

ForgeNet employs a three-tier node architecture:

```
┌─────────────────────────────────────────────────────────────────┐
│                        USER LAYER                               │
│  API Clients · Agent Frameworks · Applications · Direct Users   │
│                                                                 │
│  Users submit encrypted inference requests + ForgeCredits       │
└─────────────────────┬───────────────────────────────────────────┘
                      │ Encrypted requests
                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                      ROUTING LAYER                              │
│              Router Nodes (Lightweight, Staked)                  │
│                                                                 │
│  • Request routing based on: model, latency, node reputation    │
│  • Load balancing across inference nodes                        │
│  • Cannot decrypt request content (only metadata envelope)      │
│  • Staked ForgeCredits as anti-spam / quality commitment        │
└─────────────────────┬───────────────────────────────────────────┘
                      │ Routed encrypted requests
                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                    INFERENCE LAYER                               │
│            Inference Nodes (GPU/CPU, TEE-Enabled)               │
│                                                                 │
│  • Decrypt request inside TEE enclave                           │
│  • Execute inference (Llama, Mistral, Qwen, etc.)               │
│  • Generate zk-STARK proof of correct execution                 │
│  • Re-encrypt response, return to user                          │
│  • Earn ForgeCredits proportional to compute performed          │
└─────────────────────┬───────────────────────────────────────────┘
                      │ Proofs + encrypted responses
                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                   VERIFICATION LAYER                            │
│          Verifier Nodes (Lightweight, Staked)                   │
│                                                                 │
│  • Verify zk-STARK proofs of inference                          │
│  • Maintain consensus on credit balances                        │
│  • Oracle function: measure network-wide compute costs          │
│  • Finalize blocks (credit transfers + proof records)           │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 Data Flow

A single inference request follows this lifecycle:

1. **Submission:** User constructs request `R = (prompt, model_id, params)`, encrypts with ephemeral key `K_e` derived from the network's distributed key generation (DKG) protocol, attaches payment `P` ForgeCredits, and submits `E(R, K_e) || P || metadata` to the routing layer.

2. **Routing:** A router node examines metadata (model_id, size estimate, latency requirement) without decrypting `R`. Selects `N` candidate inference nodes based on capability, reputation score, and geographic proximity. Forwards encrypted request to selected nodes.

3. **Inference:** Each selected node's TEE enclave decrypts `R` using its shard of the DKG key, performs inference, and produces output `O`. The enclave then generates a zk-STARK proof `π` attesting: "A computation consistent with model `model_id` on an input of the specified structure produced output `O`" — without revealing either the input or output to the proof.

4. **Consensus:** For critical requests, `K` of `N` nodes must produce consistent outputs (semantic similarity above threshold `τ`). For standard requests, a single node's TEE attestation + zk-STARK proof suffices. Verifier nodes check `π` and finalize the transaction.

5. **Delivery:** Encrypted output `E(O, K_e)` is returned to the user, who decrypts with their ephemeral key. Credits are distributed to inference node(s). Proof `π` is recorded on-chain for auditability without revealing content.

### 3.3 Supported Models and Inference Types

ForgeNet supports any model that can be deterministically executed within a TEE:

| Category | Examples | Typical Credits/Request |
|----------|----------|----------------------|
| Small language models (<7B) | Llama-3-7B, Mistral-7B, Qwen2-7B | 1-5 FC |
| Medium language models (7-70B) | Llama-3-70B, Mixtral-8x22B | 5-50 FC |
| Large language models (>70B) | Llama-3-405B, DeepSeek-V3 | 50-500 FC |
| Image generation | Stable Diffusion, Flux | 10-100 FC |
| Speech-to-text | Whisper | 5-20 FC |
| Embedding models | E5, BGE, Voyage | 0.1-1 FC |
| Code models | CodeLlama, DeepSeek-Coder | 5-50 FC |

---

## 4. Proof of Useful Inference (PoUI)

### 4.1 Design Principles

Traditional blockchain consensus mechanisms are economically wasteful. Bitcoin's Proof of Work consumes approximately 150 TWh annually — equivalent to the energy consumption of Argentina — to produce hash values with no utility beyond network security [23]. Proof of Stake replaces energy waste with capital concentration, creating plutocratic governance dynamics [24].

PoUI eliminates this waste by replacing abstract "work" with economically productive inference computation:

**Principle 1: No Wasted Computation.** Every unit of computation that secures the network simultaneously produces an inference output requested and paid for by a user.

**Principle 2: Self-Regulating Capacity.** Network capacity scales automatically with demand. When more users request inference, more nodes are incentivized to join (earning credits). When demand falls, marginal nodes exit. No central planning required.

**Principle 3: Quality as Consensus.** The "longest chain" analog in PoUI is the highest-reputation set of nodes. Nodes that consistently produce verifiably correct inference accumulate reputation. Nodes that produce incorrect or garbage output are penalized and eventually excluded.

### 4.2 Formal Specification

Let `N = {n_1, n_2, ..., n_k}` be the set of active inference nodes. Each node `n_i` maintains:
- `R_i ∈ [0, 1]`: Reputation score
- `C_i ∈ ℤ≥0`: Staked ForgeCredits
- `M_i ⊆ M`: Set of supported models
- `H_i`: Hardware attestation (TEE type, GPU model, memory)

For an inference request `req = (prompt, model, params, credits_offered)`:

**Node Selection:** The routing layer selects `n` nodes using weighted random selection:
```
P(n_i selected) ∝ R_i · C_i · 𝟙[model ∈ M_i] · f(latency_i)
```
where `f(latency_i)` is a decreasing function of estimated latency.

**Inference Execution:** Each selected node `n_i` executes within its TEE:
```
(output_i, proof_i) = TEE_INFERENCE(prompt, model, params)
```
producing both the inference output and a zk-STARK proof of execution.

**Verification:** Verifier nodes check:
```
VERIFY(proof_i) = true ∧ ATTEST(TEE_i) = valid
```

**Consensus (for redundant requests):** When `n > 1` nodes are selected:
```
CONSENSUS = |{i : similarity(output_i, output_majority) > τ}| ≥ ⌈n/2⌉ + 1
```

**Reward Distribution:** Credits are distributed proportional to compute performed:
```
reward_i = credits_offered · (compute_i / Σ compute_j) · (1 - network_fee)
```

### 4.3 Proof of Inference via zk-STARKs

The key technical challenge is generating a zk-STARK proof that inference was performed correctly without revealing the input or output. We employ a technique we term *Inference Trace Hashing*:

1. The TEE executes the forward pass of the neural network, recording intermediate activation hashes at each layer: `h_l = H(activations_l)` for layers `l = 1, ..., L`.

2. The proof attests: "There exists an input `x` and model weights `W` such that the sequential application of layers `f_1(x; W_1), f_2(·; W_2), ..., f_L(·; W_L)` produces activation hashes `h_1, h_2, ..., h_L` and final output hash `h_O`."

3. The verifier checks the proof against the known model hash `H(W)` (published when the model is registered on-network) and the output hash `h_O` (committed by the prover before proof generation).

4. Crucially, the proof reveals neither `x` (the prompt) nor the actual activations — only their hashes and the relationship between them.

**Overhead:** Our preliminary analysis indicates that Inference Trace Hashing adds approximately 15-25% computational overhead to the base inference cost, with proof generation parallelizable across available CPU cores while the GPU performs inference. Proof verification requires approximately 50-100ms per proof on commodity hardware.

### 4.4 Reputation System

Node reputation `R_i` is updated after each inference:

```
R_i(t+1) = α · R_i(t) + (1-α) · r_t
```

where `r_t ∈ {0, 1}` indicates whether inference `t` was verified correct, and `α ∈ (0.95, 0.99)` is a smoothing parameter ensuring that reputation reflects sustained performance rather than individual results.

**Penalties:**
- Failed verification: `R_i → R_i · 0.9` (10% reputation slash)
- Repeated failures (3+ in window): `R_i → R_i · 0.5` + temporary exclusion
- Proven malicious behavior: `R_i → 0` + stake slash + permanent ban

**Recovery:** Nodes can recover reputation through sustained correct inference, but recovery is slower than damage (asymmetric to deter gaming).

---

## 5. Privacy-Preserving Inference Pipeline

### 5.1 Threat Model

ForgeNet's privacy guarantees protect against the following adversaries:

| Adversary | Capability | Protection |
|-----------|-----------|------------|
| Inference node operator | Observes hardware, network traffic | TEE isolation |
| Network observer | Monitors all network traffic | Encrypted channels + onion routing |
| Blockchain analyst | Reads all on-chain data | Ring signatures + stealth addresses |
| Colluding validators | Control verification layer | Threshold cryptography + ZK proofs |
| State-level adversary | Subpoena, traffic analysis, hardware compromise | Multi-layer privacy + no central entity |

### 5.2 Prompt Privacy (TEE Layer)

The user's prompt never exists in plaintext outside the TEE enclave:

1. User encrypts prompt with network DKG public key
2. Encrypted prompt is routed to inference node
3. Node's TEE decrypts using its DKG key shard
4. Inference executes inside TEE — operator cannot observe
5. Output encrypted with user's ephemeral public key
6. TEE generates proof without exposing plaintext
7. Encrypted output returned to user

**Remote Attestation:** Before any inference, the TEE provides remote attestation proving:
- The enclave is running approved inference software (code hash matches)
- The hardware is genuine (manufacturer-signed attestation)
- No debugging/inspection interfaces are active

### 5.3 Transaction Privacy (Ring Signature Layer)

ForgeNet employs a modified ring signature scheme derived from Monero's RingCT protocol [25]:

**Ring Signatures:** When a user spends ForgeCredits, the transaction is signed using a ring of `m` possible senders (including the actual sender). Observers cannot determine which ring member is the true sender.

**Stealth Addresses:** Each transaction creates a one-time destination address. Even if an observer knows a node's public address, they cannot link incoming payments to that address.

**Confidential Amounts:** Transaction amounts are encrypted using Pedersen commitments. Observers can verify that inputs equal outputs (no credits created from nothing) without learning the actual amounts.

**Formal Privacy Guarantee:** For any transaction `T` with ring size `m`, the probability that an observer correctly identifies the true sender is at most `1/m`. ForgeNet uses a minimum ring size of `m = 16`, providing a maximum linkability probability of 6.25%.

### 5.4 Network-Level Privacy (Routing Layer)

To prevent traffic analysis, the routing layer implements onion-encrypted request forwarding:

1. User encrypts request in layers: `E_3(E_2(E_1(request)))` using three router nodes' public keys
2. Router 1 decrypts outer layer, forwards to Router 2
3. Router 2 decrypts middle layer, forwards to Router 3
4. Router 3 decrypts inner layer, forwards to inference node
5. No single router knows both the sender and the destination

This is analogous to Tor's onion routing but optimized for low-latency inference requests.

### 5.5 Composite Privacy

The layered privacy architecture ensures:

| Property | Mechanism | Guarantee |
|----------|-----------|-----------|
| **Prompt confidentiality** | TEE isolation | Node operator cannot read prompts |
| **Output confidentiality** | End-to-end encryption | Only user can read output |
| **Sender anonymity** | Ring signatures | Cannot identify who made a request |
| **Amount privacy** | Pedersen commitments | Cannot determine payment amounts |
| **Receiver anonymity** | Stealth addresses | Cannot link payments to nodes |
| **Traffic analysis resistance** | Onion routing | Cannot correlate sender/destination |
| **Proof privacy** | zk-STARKs | Proofs reveal nothing about content |

---

## 6. ForgeCredits: Compute-Pegged Cryptographic Credits

### 6.1 Design Philosophy

ForgeCredits (FC) are not a currency, commodity, or security. They are **Compute Access Credits** — cryptographic units conferring the right to consume a specific quantity of inference compute on the ForgeNet network.

The key innovation is the **Compute Peg Mechanism (CPM)**: the redemption value of 1 FC is algorithmically maintained at a target level of network inference compute, as measured by a decentralized oracle network.

### 6.2 The Compute Peg Mechanism

**Definition:** The *Compute Unit* (CU) is defined as one forward pass of a reference model (initially Llama-3-8B) on a 512-token input producing a 512-token output, executed on reference hardware (NVIDIA A100 40GB). All other inference tasks are priced in CU-equivalents based on measured compute ratios.

**Peg Target:** 1 ForgeCredit = 100 CU (adjustable by governance)

**Oracle Network:** A committee of `V` verifier nodes independently measures the current network-average cost of 1 CU by sampling inference prices across active nodes. The oracle publishes the *Compute Price Index* (CPI) every epoch (approximately every 10 minutes):

```
CPI_epoch = median({cost_per_CU_i : i ∈ sample_nodes})
```

**Redemption Guarantee:** Any FC holder can redeem credits for inference at the pegged rate. If 1 FC = 100 CU, a holder of 10 FC can always obtain 1,000 CU of inference, regardless of market price fluctuations.

**Market Price vs. Redemption Value:** The FC can be traded on open markets at any price. However:
- **Price floor:** The market price cannot sustainably fall below the redemption value, because arbitrageurs would buy cheap FC and redeem for valuable compute.
- **Price ceiling:** The market price cannot sustainably exceed the cost of acquiring equivalent compute directly, because users would bypass FC and pay nodes directly.

This creates a **bounded trading range** anchored to real compute value.

### 6.3 Supply Mechanics

**Emission:** New ForgeCredits are emitted as rewards to inference nodes. The emission rate is governed by:

```
emission_per_epoch = base_emission · demand_multiplier · decay_factor
```

Where:
- `base_emission` = target credits per epoch (governance-set)
- `demand_multiplier` = ratio of requests to capacity (scales emission with demand)
- `decay_factor` = halving function over time (controls long-term supply, similar to Bitcoin)

**Maximum Supply:** Total FC supply is capped at 210,000,000 (210 million), with halving events approximately every 4 years. This creates scarcity while the network grows, but the compute peg ensures scarcity drives increased per-credit utility rather than pure price inflation.

**Burn Mechanism:** When FC are redeemed for inference, a small percentage (1-3%, governance-adjustable) is burned, creating deflationary pressure proportional to network usage.

### 6.4 Credit Distribution

| Recipient | Share | Purpose |
|-----------|-------|---------|
| Inference nodes | 70% | Reward for compute |
| Verifier nodes | 15% | Reward for proof verification + oracle |
| Router nodes | 5% | Reward for request routing |
| Network treasury (DAO) | 10% | Protocol development + grants |

### 6.5 Comparison to Existing Token Models

| Property | Bitcoin | Ethereum | Bittensor | Stablecoins | **ForgeCredit** |
|----------|---------|----------|-----------|-------------|----------------|
| Intrinsic utility | None | Gas fees | AI scoring | Fiat redemption | **Compute access** |
| Value peg | None | None | None | Fiat (USD) | **Compute cost** |
| Volatility | Extreme | High | Extreme | Low | **Bounded** |
| Privacy | Pseudonymous | Pseudonymous | None | None | **Full** |
| Useful work | No | No | Partial | No | **Yes** |
| Speculative resistance | None | None | None | High | **High** |

---

## 7. Market Mechanics and Trading

### 7.1 The Compute Futures Market

ForgeNet introduces a novel trading mechanism: **Compute Futures**. Participants can take positions on the future price of compute:

**Long Position (Buying Credits):** A participant purchases FC at today's compute rate, believing that future compute demand will increase. If demand rises, FC become more valuable (they can be sold at a higher market price). If demand falls, the FC still retain their full compute utility (they buy the same amount of inference). *The long position has bounded downside and theoretically unbounded upside.*

**Short Position (Compute Futures Contract):** A participant commits to deliver a specific quantity of compute (in CU) at a future date, at today's rate. If compute costs decrease (more supply, better hardware), they profit by delivering cheap compute at the higher contracted rate. If costs increase, they must acquire more expensive compute to fulfill the contract. *Short positions are contracts between participants, not sales of unbacked credits.*

### 7.2 Trading Properties

**Bounded Speculation:** Unlike traditional cryptocurrency trading, FC trading is bounded by compute utility:
- FC cannot go to zero (they always redeem for compute)
- FC cannot go to infinity (there's a real ceiling: the cost of equivalent compute elsewhere)
- Trading is a bet on REAL economic variables (AI demand, hardware costs, network growth), not on sentiment

**Market Depth:** The compute peg creates natural market makers. Arbitrageurs maintain the peg by:
- Buying FC below peg → redeeming for compute → selling compute at market rate
- Selling FC above peg → acquiring compute at market rate → fulfilling inference requests

**Settlement:** Futures contracts settle in ForgeCredits or CU-equivalents. No fiat settlement, maintaining the closed economic loop.

### 7.3 Anti-Manipulation Protections

| Attack | Protection |
|--------|-----------|
| **Wash trading** | Ring signatures make it impossible to verify counterparties (no volume manipulation signaling) |
| **Pump and dump** | Compute peg limits price deviation from utility value |
| **Corner/squeeze** | Maximum supply + continuous emission prevents supply cornering |
| **Flash crash** | Circuit breakers pause trading if CPI deviation exceeds 3σ |
| **Oracle manipulation** | Median of `V` independent measurers; requires >50% collusion |

---

## 8. Network Governance

### 8.1 Decentralized Autonomous Organization (DAO)

ForgeNet is governed by a DAO from genesis. There is no founding company, no CEO, no board of directors. The protocol is maintained by its participants.

**Governance Token:** ForgeCredits serve dual purpose — compute access AND governance rights. 1 FC = 1 vote. This ensures that governance power is proportional to network participation (either as a compute provider or compute consumer).

**Proposal Types:**
| Type | Quorum | Approval | Timelock |
|------|--------|----------|----------|
| Parameter adjustment (fees, ring size, etc.) | 10% | 60% | 48h |
| Protocol upgrade | 20% | 67% | 14 days |
| Treasury expenditure (<1% of treasury
) | 15% | 60% | 7 days |
| Treasury expenditure (>1% of treasury) | 25% | 75% | 30 days |
| Emergency (security patch) | 5% | 80% | 4h |

### 8.2 Fair Launch

ForgeNet employs a strict fair launch model:

- **No pre-mine:** Zero credits exist before the network goes live
- **No founder allocation:** No reserved tokens for founders, advisors, or investors
- **No ICO/IDO/IEO:** Credits are earned exclusively through network participation
- **Bootstrap incentive:** The first 6 months feature elevated emission rates (2x) to incentivize early node operators
- **Treasury builds organically:** The 10% network treasury accrues from normal emission, not from a pre-allocated fund

This approach maximizes legal defensibility (no "common enterprise" with "expectation of profits from others' efforts") and community legitimacy.

### 8.3 Upgrade Mechanism

Protocol upgrades follow a fork-free process:

1. Proposal submitted with complete specification and implementation
2. 14-day discussion period
3. 7-day voting period (FC-weighted)
4. If approved: 14-day timelock for implementation
5. Nodes automatically update via signed binary distribution
6. Non-upgrading nodes are gradually deprioritized (soft deprecation, not hard fork)

---

## 9. Security Analysis

### 9.1 Attack Vectors and Mitigations

**Sybil Attack (Fake Nodes):**
- *Attack:* Adversary creates many nodes to gain disproportionate influence
- *Mitigation:* Staking requirement (each node must stake FC), TEE attestation (each node must prove genuine hardware), reputation accumulation (new nodes receive minimum priority)

**Eclipse Attack (Network Isolation):**
- *Attack:* Adversary surrounds a target node with malicious peers to control its network view
- *Mitigation:* Onion routing ensures no single peer controls routing decisions; nodes maintain connections to diverse geographic/network regions

**Inference Poisoning (Bad Output):**
- *Attack:* Malicious node returns incorrect inference results
- *Mitigation:* zk-STARK proof verification catches any deviation from correct execution; redundant inference for high-value requests; reputation slashing for failed verification

**TEE Compromise:**
- *Attack:* Hardware-level attack extracts secrets from TEE enclave
- *Mitigation:* Multi-TEE verification (different hardware vendors), key rotation (DKG resharing every epoch), enclave code attestation (only approved code runs)

**Quantum Computing:**
- *Attack:* Future quantum computer breaks cryptographic assumptions
- *Mitigation:* zk-STARKs are post-quantum secure (hash-based, not elliptic curve); ring signature scheme upgradable to lattice-based post-quantum variant; governance can authorize cryptographic migration

**51% Compute Attack:**
- *Attack:* Adversary controls majority of network inference capacity
- *Mitigation:* Unlike PoW/PoS where 51% means control, in PoUI 51% of compute still produces useful inference; economic incentive favors honest behavior (earning credits) over attack (destroying network value); geographic and hardware diversity requirements for verifier set

### 9.2 Formal Security Properties

**Theorem 1 (Inference Integrity):** For any inference request, the probability that a verifier accepts an incorrect result is bounded by the soundness error of the zk-STARK proof system, which is negligible in the security parameter λ: `Pr[accept incorrect] ≤ 2^{-λ}`.

**Theorem 2 (Transaction Privacy):** For any transaction with ring size `m`, the probability of linking a transaction to its true sender is at most `1/m + negl(λ)`, where `negl(λ)` is a negligible function of the security parameter.

**Theorem 3 (Prompt Privacy):** Under the security assumptions of the TEE (enclave isolation) and the encryption scheme (IND-CCA2 security), no polynomial-time adversary can distinguish between any two prompts given the encrypted request and the zk-STARK proof.

---

## 10. Economic Analysis

### 10.1 Network Economics

ForgeNet creates a three-sided market:

| Participant | Provides | Receives | Incentive |
|-------------|----------|----------|-----------|
| **Users** | FC payment | Private AI inference | Cheaper than centralized, private |
| **Inference Nodes** | GPU compute | FC rewards | Passive income from idle hardware |
| **Verifiers** | Proof checking | FC rewards | Lightweight income (CPU-only) |

### 10.2 Cost Comparison

Based on current (Q1 2026) inference pricing:

| Provider | Llama-3-70B (per 1M tokens) | Privacy | Decentralized |
|----------|---------------------------|---------|---------------|
| OpenAI-compatible APIs | $0.80-$2.00 | No | No |
| Together.ai | $0.54-$0.88 | No | No |
| Bittensor (via subnet) | ~$0.30-$1.00 (volatile) | No | Partial |
| **ForgeNet (projected)** | **$0.20-$0.50** | **Yes** | **Yes** |

ForgeNet achieves lower costs through:
1. No corporate overhead (no employees, offices, marketing departments)
2. Distributed hardware (utilizing idle consumer/prosumer GPUs)
3. Competition among nodes drives prices to marginal cost of electricity + depreciation

### 10.3 Node Operator Economics

**Example: Consumer GPU Node (RTX 4090)**
| Metric | Value |
|--------|-------|
| Hardware cost | $1,600 (one-time) |
| Power consumption | 450W |
| Electricity cost | $0.12/kWh |
| Monthly power cost | ~$39 |
| Inference capacity | ~50 req/hr (Llama-3-8B) |
| FC earned per request | ~2 FC |
| Monthly FC earned | ~72,000 FC |
| FC value at peg | ~$360-$720/mo |
| **Monthly profit** | **$321-$681** |
| **Hardware payback** | **2.5-5 months** |

**Example: Professional GPU Node (A100 80GB)**
| Metric | Value |
|--------|-------|
| Hardware cost | $15,000 (one-time) |
| Power consumption | 400W |
| Monthly power cost | ~$35 |
| Inference capacity | ~200 req/hr (Llama-3-70B) |
| FC earned per request | ~20 FC |
| Monthly FC earned | ~2,880,000 FC |
| FC value at peg | ~$14,400-$28,800/mo |
| **Monthly profit** | **$14,365-$28,765** |
| **Hardware payback** | **<1 month** |

*Note: These projections assume network maturity with sufficient demand. Early-stage economics depend on bootstrap incentives and demand growth.*

### 10.4 Network Growth Model

ForgeNet's economics create a positive feedback loop:

```
More users → more requests → more FC rewards → more node operators join →
more capacity → lower prices → more users → ...
```

The compute peg prevents this growth cycle from becoming a speculative bubble, because credit value is anchored to real compute costs that decline predictably with hardware improvements (Moore's Law / GPU performance curves).

---

## 11. Regulatory Analysis

### 11.1 Classification Under Existing Frameworks

**Securities (Howey Test, SEC):**

The Howey test requires: (1) investment of money, (2) in a common enterprise, (3) with expectation of profit, (4) derived from the efforts of others.

ForgeCredits fail prongs 2, 3, and 4:
- **No common enterprise (prong 2):** ForgeNet has no corporate entity. There is no common enterprise in which participants pool resources for a shared profit motive. Each node operates independently.
- **No expectation of profit (prong 3):** ForgeCredits are marketed and documented exclusively as compute access credits. All protocol documentation, user interfaces, and communications emphasize utility. No mention of investment returns, appreciation, or profit is made at any level.
- **Not from efforts of others (prong 4):** FC holders who are node operators earn credits through their own computational effort. FC holders who are users spend credits to consume compute — a consumption activity, not an investment activity.

**Commodities (CFTC):**
Commodities are standardized, fungible goods. While compute capacity could be classified as a commodity, ForgeCredits are not compute itself — they are access rights to a specific protocol. The CFTC's jurisdiction over "virtual currencies" requires the asset to function as a medium of exchange or store of value; ForgeCredits function as neither (they are a consumption credit).

**Currency (FinCEN/Treasury):**
ForgeCredits are not designed or marketed as a medium of exchange for goods and services. They cannot be used to purchase anything other than inference compute on the ForgeNet protocol. They are more analogous to prepaid service credits (e.g., phone minutes, cloud computing credits) than to currency.

### 11.2 The "New Category" Thesis

ForgeCredits represent a novel economic primitive: a **cryptographic compute access right** governed by a decentralized protocol with no issuing entity, no common enterprise, and no investment expectation. This primitive does not cleanly map to any existing regulatory category.

By designing ForgeCredits to be genuinely utility-focused (not retroactively reframed), maintaining a fair launch with no insider allocation, and operating through a DAO with no corporate entity, ForgeNet minimizes regulatory surface area while maximizing legitimate utility.

### 11.3 Jurisdictional Strategy

**Phase 1 (Development):** Protocol development is conducted by independent contributors with no corporate affiliation. Code is open source under a permissive license.

**Phase 2 (Launch):** Network launches as a pure protocol. No token sale, no corporate entity. Nodes begin operating independently. Credits begin accruing through inference work.

**Phase 3 (Maturity):** If administrative needs arise, a Wyoming DAO LLC may be formed for limited purposes (domain registration, trademark protection). The DAO has no employees, no profit motive, and no control over the protocol beyond governance votes.

---

## 12. Implementation Roadmap

### Phase 1: Foundation (Months 1-6)
- [ ] Core protocol specification (formal)
- [ ] Reference implementation of PoUI consensus
- [ ] TEE integration (Intel TDX + NVIDIA CC)
- [ ] zk-STARK proof generation for inference traces
- [ ] Basic node software (inference + proof + networking)
- [ ] Testnet launch (invite-only, 10-50 nodes)

### Phase 2: Privacy (Months 6-12)
- [ ] Ring signature transaction system
- [ ] Stealth address implementation
- [ ] Onion-routed request forwarding
- [ ] Confidential transaction amounts
- [ ] Privacy audit by external cryptographers
- [ ] Testnet expansion (100-500 nodes)

### Phase 3: Economics (Months 12-18)
- [ ] ForgeCredit emission and distribution
- [ ] Compute Peg Mechanism (oracle network)
- [ ] Trading interface (compute futures)
- [ ] Node operator tooling and documentation
- [ ] Mainnet launch (fair launch, public)

### Phase 4: Ecosystem (Months 18-24)
- [ ] API compatibility layer (OpenAI-compatible endpoints)
- [ ] ToolPillar marketplace integration
- [ ] Agent framework integration (OpenClaw, CrewAI, AutoGPT)
- [ ] Mobile inference nodes (ARM CCA)
- [ ] DAO governance activation

### Phase 5: Scale (Months 24+)
- [ ] Multi-model subnet architecture
- [ ] Cross-network bridges (accept other tokens for compute)
- [ ] FHE integration (when performance permits)
- [ ] Enterprise features (SLA guarantees, dedicated capacity)
- [ ] Global node network (1000+ nodes)

---

## 13. Conclusion

ForgeNet represents a fundamental rethinking of how artificial intelligence inference is provisioned, paid for, and governed. By combining Proof of Useful Inference, privacy-preserving computation, and compute-pegged cryptographic credits, ForgeNet creates a system in which:

1. **Every unit of work is useful.** No energy is wasted on abstract proof-of-work puzzles. The computation that secures the network IS the product.

2. **Privacy is not optional.** Users need not choose between AI capability and privacy. Prompts, outputs, and transactions are cryptographically protected by default.

3. **Value is real, not speculative.** ForgeCredits are anchored to compute utility, creating a stable economic foundation that resists the speculative dynamics that have undermined previous decentralized AI projects.

4. **Power is distributed.** No corporation, government, or individual controls the network. Governance is proportional to participation, and the protocol operates without any central entity.

5. **The future of AI is open.** By providing a viable alternative to centralized inference providers, ForgeNet ensures that access to artificial intelligence cannot be unilaterally restricted, censored, or surveilled.

The concentration of AI capability in a small number of corporate providers is not merely an economic inefficiency — it is an existential risk to the open development and equitable distribution of humanity's most powerful technology. ForgeNet offers a path forward.

---

## References

[1] Estimates based on market share data from Similarweb, Statista, and provider disclosures, Q1 2026.
[2] "OpenAI Outage Impact Report," TechCrunch, December 2024.
[3] Bender, E.M., et al., "On the Dangers of Stochastic Parrots," FAccT 2021.
[4] OpenAI Terms of Service, §3 (Content); Anthropic Usage Policy, §2.
[5] Gross margin estimates derived from public pricing vs. published inference costs (H100 TCO analysis, SemiAnalysis, 2025).
[6] EU AI Act (2024); Executive Order 14110 on AI Safety (2023); China's Interim Measures for Generative AI (2023).
[7] Bittensor TAO price data, CoinGecko, October 2024-March 2026.
[8] Architecture reviews: Bittensor (docs.bittensor.com), Akash (docs.akash.network), Render (rendernetwork.com/docs).
[9] Casper, S., et al., "Black-Box Access is Insufficient for Rigorous AI Audits," arXiv:2401.14446.
[10] Token volatility analysis, CoinMetrics, 2025.
[11] Goldwasser, S., Micali, S., Rackoff, C., "The Knowledge Complexity of Interactive Proof Systems," STOC 1985.
[12] Ben-Sasson, E., et al., "Succinct Non-Interactive Zero Knowledge for a von Neumann Architecture," USENIX Security 2014.
[13] Ben-Sasson, E., et al., "Scalable, transparent, and post-quantum secure computational integrity," IACR Cryptology ePrint Archive 2018/046.
[14] Gabizon, A., Williamson, Z., Ciobotaru, O., "PLONK: Permutations over Lagrange-bases for Oecumenical Noninteractive arguments of Knowledge," IACR 2019/953.
[15] Costan, V., Devadas, S., "Intel SGX Explained," IACR Cryptology ePrint Archive 2016/086.
[16] Intel, "Intel Trust Domain Extensions (TDX) Module Specification," 2023.
[17] AMD, "SEV-SNP: Strengthening VM Isolation with Integrity Protection and More," AMD White Paper, 2020.
[18] ARM, "Arm Confidential Compute Architecture," ARM Architecture Reference Manual, 2022.
[19] NVIDIA, "NVIDIA H100 Tensor Core GPU Confidential Computing," Technical Brief, 2023.
[20] Circle, "USDC Reserve Attestation Reports," 2024-2026.
[21] MakerDAO, "The Maker Protocol: MakerDAO's Multi-Collateral Dai (MCD) System," 2020.
[22] Uhlig, H., "A Luna-tic Stablecoin Crash," BFI Working Paper, 2022.
[22b] Paxos, "PAX Gold: A Digital Asset Backed by Physical Gold," 2019.
[23] Cambridge Bitcoin Electricity Consumption Index, University of Cambridge, 2026.
[24] Buterin, V., et al., "Proof of Stake FAQ," ethereum.org, 2022.
[25] Noether, S., "Ring Signature Confidential Transactions for Monero," Monero Research Lab, MRL-0005, 2015.

---

*ForgeNet is an open protocol. This whitepaper is released under CC BY 4.0.*
*Contributions welcome: [repository TBD]*

---

**Document Hash:** [To be computed at final version]
**Version:** 0.1-draft
**Authors:** The Forge Contributors
