# Attention & the KV Cache — How Transformers Actually Run

> **Topic:** scaled dot-product attention, autoregressive decoding, KV cache economics
> **Interactive page:** [`site/attention-kv-cache.html`](../../site/attention-kv-cache.html)
> **Scope:** decoder-only transformers (the architecture every agent in this repo is talking to)
> **Tagline:** *Attention is two matrix multiplies and a softmax. Everything expensive about serving it comes from the cache you need to avoid doing them twice.*

---

## TL;DR

- **Attention is a soft dictionary lookup.** A dict matches keys by exact equality and returns one value. Attention matches by dot product and returns a weighted blend of *all* values. That's the whole mechanism; the rest is bookkeeping.
- **`√d_k` is a variance correction, not a fudge factor.** Unscaled scores grow as `√d_k`, softmax saturates to near-one-hot, and its Jacobian goes to zero — gradients die before the model learns anything.
- **The causal mask's triangular shape is why caching is legal.** Row *i* depends only on columns ≤ *i*, so appending a token appends a row and never invalidates the rows above it.
- **Cache K and V; never cache Q.** `k_j` and `v_j` are functions of `x_j` alone, so they're permanently valid once computed. Queries are consumed the step they're made.
- **The cache turns O(N³d) into O(N²d)** for an N-token generation — a 667× reduction in attention FLOPs at N=1000, d=4096.
- **It also turns a compute problem into a memory problem.** Cache size is now the binding constraint on serving throughput, and every production technique — GQA, PagedAttention, sliding windows, quantization, prefix caching, MLA — is an attack on one factor of `2 · L · H_kv · d_head · n · B · bytes`.
- **Prefill is compute-bound; decode is memory-bandwidth-bound.** Almost every serving architecture decision follows from that one split.

---

## 1. The Problem Attention Solves

A sequence model has to turn each token into a representation that depends on *context*. In "the animal didn't cross the street because **it** was too tired," the vector for `it` should absorb information from `animal` — five tokens back — and not from `street`.

The pre-2017 options both have a structural flaw:

| Approach | Path length between two tokens | Parallelizable across sequence? |
|---|---|---|
| Convolution (kernel *k*) | O(log_k n) stacked layers | yes |
| Recurrence | O(n) sequential steps | **no** |
| **Attention** | **O(1) — one layer** | **yes** |

Attention lets every position look at every other position directly, in one layer, all at once. It pays for that O(1) path with an *n×n* score matrix — and that quadratic cost is the thread running through everything below.

---

## 2. Query, Key, Value

Three learned projections of the same input, answering three different questions:

```
q_i = x_i W_Q    "what am I looking for?"
k_j = x_j W_K    "what do I advertise about myself?"
v_j = x_j W_V    "what do I hand over if you pick me?"
```

```
X (n × d_model) · W_Q (d_model × d_k) → Q (n × d_k)
X (n × d_model) · W_K (d_model × d_k) → K (n × d_k)
X (n × d_model) · W_V (d_model × d_v) → V (n × d_v)
```

Two details worth internalizing:

- **The W matrices do not depend on position.** The same three matrices are applied to every token. All position-awareness comes from the embeddings, or from RoPE, which rotates `q` and `k` by an angle proportional to position *before* the dot product.
- **Why three matrices and not two?** Keys and queries live in the matching space; values live in the output space. Separating them lets the model learn "tokens that *match* on grammatical role" while "carrying semantic content." Fusing Q and K would force every token to attend most strongly to itself.

---

## 3. Scores, Scaling, Softmax, Mask

### 3.1 Scores

```
S = Q Kᵀ            (n × d_k)·(d_k × n) → (n × n)
S_ij = q_i · k_j
```

**Read the index order carefully — it is the single most common confusion.** Row *i* is the token doing the looking; column *j* is the token being looked at. Row *i* of `S` is "how much token *i* cares about each other token."

### 3.2 Why divide by `√d_k`

Suppose the components of `q` and `k` are independent with mean 0 and variance 1. Their dot product is a sum of `d_k` such products, and variance adds across independent terms:

```
Var(q·k) = Σ_c Var(q_c k_c) = d_k     ⟹  std ≈ √d_k
```

With `d_k = 128`, scores routinely land around ±11. Feed ±11 into a softmax and you get a distribution that is essentially one-hot. That is bad twice over: it destroys the blending that makes attention useful, and — worse for training — **a saturated softmax has a near-zero Jacobian**, so no gradient flows back into `W_Q` and `W_K`. Dividing by `√d_k` renormalizes the variance to 1 regardless of head dimension.

### 3.3 Softmax

Applied along the last axis, independently per row, so each row is non-negative and sums to exactly 1:

```
A_ij = exp(S_ij/√d_k) / Σ_j' exp(S_ij'/√d_k)
```

> **Implementation detail that matters.** Nobody computes `exp(s)` directly — `exp(800)` overflows to `inf`. Every real implementation subtracts the row max first: `exp(s − max(s)) / Σ exp(s − max(s))`. Algebraically identical (the constant cancels), numerically safe (the largest exponent is now exactly 0). **FlashAttention's whole trick is doing this *online*** — maintaining a running max and running sum tile by tile, so the full n×n matrix never has to exist in memory.

### 3.4 The causal mask

A decoder-only LM predicts token *t+1* from tokens *1..t*. If position *t* could attend to *t+1*, the answer would be in the input. So the upper triangle is set to −∞ **before** softmax:

```
S'_ij = S_ij  if j ≤ i,  else −∞      (in code: −1e9, or −inf in fp32)
```

Since `exp(−∞) = 0`, those positions get exactly zero weight and the surviving weights still renormalize to 1. **Masking pre-softmax rather than zeroing post-softmax matters** — zeroing after would leave rows summing to less than 1, requiring a manual renormalization, and the gradients would be wrong.

### 3.5 The output

```
out_i = Σ_j A_ij · v_j          Out = A V   (n × n)·(n × d_v) → (n × d_v)
```

Because the weights are non-negative and sum to 1, each output vector lies in the **convex hull** of the value vectors. Attention cannot invent content — it can only mix what the values already carry. That mixing is the entire information-routing operation of a transformer; the MLP layers that follow do the per-token nonlinear transformation.

### 3.6 All of it, in one line

```
Attention(Q, K, V) = softmax( Q Kᵀ / √d_k + M ) V
```

---

## 4. Multi-Head

One head produces one weighted average — one notion of "relevant." But a token relates to its context in several ways at once: syntactic agreement, coreference, positional adjacency, topic. A single softmax has to pick.

```
head_i  = Attention(X W_Q^i, X W_K^i, X W_V^i)      (n × d_head)
MHA(X)  = Concat(head_1, …, head_h) · W_O
          with d_head = d_model / h
```

The cost is **free in parameters** — the projection matrices are the same total size, just reshaped. In practice it's one big projection followed by a reshape into `(batch, heads, seq, d_head)`, so it's also free in kernel launches.

Canonical head families found in trained models:

| Family | Pattern | Why it matters |
|---|---|---|
| **Previous-token** | attends to *i−1* | writes "what came before me" into each position |
| **Induction** | finds an earlier copy of the current token, attends to what followed it | with previous-token heads, forms the induction circuit behind in-context learning |
| **Attention sink** | dumps most weight on token 0 | a "do nothing this layer" no-op — softmax forces the row to sum to 1 even when nothing is relevant |
| **Delimiter** | locks onto punctuation and separators | structural segmentation |

That attention-sink quirk looks like a curiosity here. It turns out to be load-bearing in §9.

---

## 5. What Attention Costs

Per layer, for sequence length *n* and model width *d*:

| Step | Shape | FLOPs | Scaling |
|---|---|---|---|
| Q,K,V projections | (n×d)·(d×d) ×3 | 6nd² | linear in n |
| QKᵀ scores | (n×d)·(d×n) | 2n²d | **quadratic** |
| softmax | (n×n) | ~5n² | quadratic, memory-bound |
| A·V | (n×n)·(n×d) | 2n²d | **quadratic** |
| output projection | (n×d)·(d×d) | 2nd² | linear in n |

Total ≈ `8nd² + 4n²d`. The crossover where the quadratic term overtakes the linear one is at **n = 2d** — around 8k tokens for `d = 4096`. Below that you're dominated by the projections; above it, by the score matrix.

**Memory is the sharper problem.** A naive implementation materializes the n×n score matrix: at n = 32k, one head one layer in fp16 is 2 GB — times 32 heads times 80 layers is absurd. FlashAttention solves this by never materializing it (tiled Q/K/V in SRAM, running softmax statistics, O(n) memory).

> Note the division of labour: **FlashAttention is a compute-time optimization for processing a whole sequence; the KV cache is a generation-time optimization.** They are orthogonal. Production systems use both.

---

## 6. The Waste: Naive Autoregressive Generation

Training and generation are different beasts. In training you have the whole sequence and run one forward pass — the triangular attention matrix is computed once, in parallel. Generation is autoregressive: produce one token, append it, run again.

Run naively, at step *t* you feed the model all *t* tokens and recompute the entire *t×t* attention matrix — even though *t−1* of those rows are bit-for-bit identical to last step's. Only the bottom row is new.

Summed over a full generation of *N* tokens:

| | Attention FLOPs | N=1000, d=4096 |
|---|---|---|
| Naive | Σ_t O(t²d) = **O(N³d)** | 5.47e12 |
| Cached | Σ_t O(td) = **O(N²d)** | 8.20e9 |
| | | **667× reduction** |

---

## 7. The KV Cache

At decode step *t* you need exactly **one** output vector — the last row of the attention matrix:

```
out_t = softmax( q_t · K[1:t]ᵀ / √d_k ) · V[1:t]
        (1×d)·(d×t) → (1×t),  then (1×t)·(t×d) → (1×d)
```

Read what that expression actually needs:

| | Needed at step *t* | Cache it? |
|---|---|---|
| **Q** | only `q_t`, for the one new token | **no** — old queries are consumed the step they're made; their outputs are already emitted and frozen |
| **K** | all of `k_1…k_t` | **yes** |
| **V** | all of `v_1…v_t` | **yes** |

And the property that makes caching *sound*: **`k_j` and `v_j` are functions of `x_j` alone.** They're a linear projection of one token's embedding, with no dependence on anything after position *j* — a direct consequence of the causal mask. Once computed, they are permanently correct.

> **The asymmetry in one sentence:** queries are consumed the step they're made, keys and values are consulted on every subsequent step — which is why it's the KV cache and not the QKV cache.

```python
# ---- without cache: O(N³) total ----
for step in range(N):
    q, k, v = proj(x[:, :t])       # (b, t, d) — recompute ALL t keys/values
    out = attn(q, k, v)            # (b, t, d) — t×t matrix, discard all but last row
    x = cat(x, sample(out[:, -1]))

# ---- with cache: O(N²) total ----
K, V = prefill(prompt)             # (b, h, n_prompt, d_head)
for step in range(N):
    q, k, v = proj(x_new)          # (b, 1, d) — ONE token only
    K = cat(K, k, dim=2)           # append, don't recompute
    V = cat(V, v, dim=2)
    out = attn(q, K, V)            # (b, 1, d) — 1×t scores, one row
    x_new = sample(out)
```

**The trade you just made:** you stopped doing O(N³) FLOPs and started holding a tensor that grows linearly with every token generated, forever. On modern hardware that is a very good trade — GPUs have far more FLOPs than bandwidth — but it means the binding constraint on serving long contexts is now KV cache size.

---

## 8. Prefill vs. Decode

With a cache, inference splits into two phases with opposite performance characteristics. Conflating them is the most common source of confusion about LLM serving costs.

| | Prefill | Decode |
|---|---|---|
| Processes | the whole prompt, n tokens at once | one token per step |
| Cache | writes n entries | reads all, appends 1 |
| Matmul shape | (n×d)·(d×d) — big GEMM | (1×d)·(d×d) — GEMV |
| Arithmetic intensity | high — ~2n FLOPs per weight byte | **~2 FLOPs per weight byte** |
| Bottleneck | **compute-bound** | **memory-bandwidth-bound** |
| Latency metric | TTFT (time to first token) | TPOT / ITL (time per output token) |
| Batching helps? | marginally — already saturated | **enormously** |

**Why decode is memory-bound, concretely.** To generate one token the GPU must read every model weight from HBM — 140 GB for a 70B model in fp16 — and does only ~2 FLOPs per weight read. An H100 offers ~3.35 TB/s of bandwidth and ~989 TFLOP/s of fp16 compute, a ridge point of roughly 300 FLOPs per byte. At an arithmetic intensity of 2, decode uses well under 1% of available compute. **The tensor cores sit idle waiting on memory.**

This single fact explains most of modern serving architecture:

- **Continuous batching** — if you're bandwidth-bound reading weights, amortize each weight read across many sequences. Throughput scales almost linearly with batch size until the KV cache runs out of room.
- **Disaggregated serving** — prefill and decode increasingly run on separate GPU pools, because one wants compute and the other wants bandwidth and capacity, and interleaving them means a long prefill stalls everyone else's decode.

---

## 9. Cache Memory Math

```
bytes = 2 · L · H_kv · d_head · n · B · sizeof(dtype)
        ↑ one for K, one for V
```

Every factor multiplies. And unlike model weights — a fixed cost paid once — **the cache is per sequence and grows with every token generated**.

Reference points (fp16, batch 1):

| Model | L | H_kv | d_head | 8k context | 128k ctx, batch 64 |
|---|---:|---:|---:|---:|---:|
| Llama 3 70B (GQA-8) | 80 | 8 | 128 | **2.68 GB** | **2.75 TB** |
| …the same model as MHA | 80 | 64 | 128 | **21.5 GB** | — |
| Llama 3 8B (GQA-8) | 32 | 8 | 128 | 1.07 GB | — |
| DeepSeek-V3 (MLA) | 61 | — | 576 elem | 0.56 GB | — |

**The serving constraint, stated plainly.** An 80 GB H100 holding a 70B model in fp16 has ~140 GB of weights — so it's already two GPUs — and whatever is left over is the entire budget for KV cache. Divide leftover memory by per-sequence cache size and you get your maximum concurrent sequences. That number *is* your throughput ceiling.

---

## 10. The Optimization Landscape

Everything below attacks one factor in the formula above.

| Technique | Attacks | Typical saving | Cost |
|---|---|---|---|
| KV cache | redundant compute | O(N³)→O(N²) | memory grows with n |
| **GQA** | H_kv | 4–8× | slight quality loss |
| MQA | H_kv | 32–96× | real quality loss, training instability |
| MLA | H_kv·d_head | ~3.5× over GQA | architectural, needs pretraining |
| **PagedAttention** | allocation waste | 2–4× more sequences | indirection overhead |
| Sliding window | n | O(n)→O(w) | bounded receptive field |
| Attention sinks | — | makes windows viable | none, ~4 pinned tokens |
| Eviction (H2O/SnapKV) | n | ~5× | lossy; hurts retrieval |
| KV quantization | bytes/elem | 2–8× | dequant cost |
| **Prefix caching** | prefill work | up to ~10× TTFT | exact-prefix-match only |
| Cross-layer sharing | L | 2–6× | architectural |

### 10.1 MQA and GQA — fewer KV heads

Nothing in the math requires head *i*'s query to use head *i*'s key. Query heads can be split into *g* groups, each sharing one KV head:

- **MHA** — `H_kv = H_q`. Best quality, worst cache.
- **MQA** — `H_kv = 1`. Cache shrinks 32–96×. Measurable quality loss and training instability at scale.
- **GQA** — `H_kv = g`, typically 8. Quality close to MHA, cache close to MQA. **What essentially every modern open model ships.**

**Why GQA barely costs quality:** attention heads in trained models are highly redundant, and heads within a layer cluster into a few functional families. Sharing keys and values within a cluster loses little, because each head still has its *own query* projection — heads in a group can ask different questions of the same shared key space. Uptraining an MHA checkpoint into GQA takes roughly 5% of original pretraining compute.

### 10.2 PagedAttention — stop pre-allocating

Not about making the cache smaller — about not wasting memory you already allocated. Naive serving reserves a contiguous slab per sequence sized for the *maximum* possible length. Three wastes stack up: **internal fragmentation** (reserved-but-unused space inside a slab — the big one), **external fragmentation** (gaps too small for a new request), and **reservation waste** (space held for future tokens of a live request).

The vLLM paper measured real systems keeping only 20–40% of KV memory in useful tokens. The fix is the oldest idea in operating systems — **virtual memory**: fixed-size blocks (typically 16 tokens), a per-sequence *block table* mapping logical positions to arbitrary physical blocks, allocation on demand. Waste drops to at most one partly-filled block per sequence, **under 4%**.

The indirection buys something the contiguous layout can't do at all: **blocks can be shared between sequences** via reference counting. Parallel samples from one prompt, or beam-search branches, point their block tables at the same physical prompt blocks, with copy-on-write when one diverges.

### 10.3 Sliding windows and attention sinks

Cap each token's view at the last *w* positions and the cache stops growing — `O(w)` instead of `O(n)`, constant memory for unbounded streams. Information still propagates further than *w*, because stacking *L* layers gives an effective receptive field of `L × w` (the same argument as a stack of convolutions). Mistral 7B used w = 4096 across 32 layers.

But naively truncating a pretrained model's cache destroys it — and the reason comes straight back to §3.3:

> **Attention sinks.** Softmax forces every row to sum to 1. A head with nothing relevant to attend to still has to put its weight *somewhere*, and models learn to dump it on the first few tokens, which every position can see. Those tokens become a no-op drain. Evict them and all that displaced weight redistributes onto real tokens, corrupting the representation. The fix (StreamingLLM) is nearly free: **keep the first ~4 tokens pinned permanently** and slide the window over everything else. That alone restores stable perplexity over millions of tokens.

Production models rarely go all-in on one pattern — **interleaving** is the norm. Gemma 2 alternates local-window and full-attention layers 1:1; later versions push to 5:1.

The **eviction** family is the adaptive cousin: score cached tokens and drop the least useful. H2O uses accumulated attention mass ("heavy hitters"); SnapKV clusters by what the end of the prompt attends to. Typical result is 20% of the cache retained with small loss on summarization. The caveat is real — an evicted token is *gone*, so these degrade on needle-in-a-haystack retrieval.

### 10.4 Quantizing the cache

fp16 → int8 halves the cache; int4 quarters it. Since decode is bandwidth-bound, this cuts latency too.

**K and V need different treatment**, and it falls out of what happens downstream:

- **Keys** have strong *per-channel* outliers — specific dimensions carry consistently huge magnitudes. Quantize per-token and one outlier channel blows out the scale for the whole vector. Keys want **per-channel** quantization, and are more sensitive overall because key error feeds a softmax that amplifies it exponentially.
- **Values** have no such structure and are only ever used in a weighted *average*, which averages errors down rather than amplifying them. **Per-token** is fine, and V tolerates lower precision than K.

Hence the common asymmetric config: **K int8 per-channel, V int4 per-token**. Practical caveat — dequantization costs cycles, so the win only materializes when you're genuinely bandwidth-bound (large batch, long context).

### 10.5 Prefix caching

Everything above shrinks the cache; this one avoids *building* it. Real traffic is enormously repetitive at the front — system prompts, few-shot blocks, RAG documents, chat histories that grow by one turn. Because of the causal mask, **same prefix ⟹ same K/V, always**. Hash it, store it, reuse it. SGLang's RadixAttention keeps prefixes in a radix tree with LRU eviction; vLLM hashes block contents and reference-counts physical blocks.

The payoff lands on **TTFT** — prefill is compute-bound and quadratic in prompt length, so skipping 2000 cached tokens of a 2100-token prompt can cut time-to-first-token by an order of magnitude.

> **Prefix caching is exact-prefix-match only.** Change one character at position 3 and every block after it is invalidated. Concrete design consequence for anyone writing agent prompts: put **stable content first** — system prompt, tool definitions, few-shot examples, retrieved documents — and **variable content last**. A timestamp at the top of your system prompt silently destroys your cache hit rate.

### 10.6 MLA — cache a latent instead

GQA shrinks the cache by giving heads fewer distinct K/V. **Multi-head Latent Attention** asks a sharper question: why cache K and V at all, when you could cache a compressed thing you can reconstruct them from?

```
c_t = x_t W^DKV        (d_model → 512)
k_t^C = c_t W^UK,  v_t^C = c_t W^UV

cache/token/layer = 512 (latent) + 64 (decoupled RoPE key) = 576 elements
```

Compare to GQA-8: `2 × 8 × 128 = 2048` elements. MLA is ~3.6× smaller *again*, and DeepSeek reports it matching or beating MHA quality — unusual for a compression technique, attributed to the low-rank bottleneck acting as a regularizer. The up-projections are static weights, and can be **absorbed** into `W_Q` and `W_O` algebraically so full K and V are never materialized during decode.

The wrinkle is RoPE: a position-varying rotation can't be folded into a static weight, which breaks the absorption trick. MLA's answer is a **decoupled** design — a small extra 64-dim per-token key carries RoPE separately, concatenated onto the reconstructed content key.

Cache per token, per layer, across the whole progression:

| Scheme | Elements | Used by |
|---|---:|---|
| MHA (64 heads) | 16,384 | GPT-3, original Llama |
| GQA-8 | 2,048 | Llama 3, Mistral, Qwen — today's default |
| MQA | 256 | Falcon, PaLM |
| MLA latent | 576 | DeepSeek-V2/V3 |

---

## 11. Where This Is Heading

- **Cross-layer KV sharing** — adjacent layers' KV are highly correlated; sharing across layer groups multiplies the saving by another 2–6×.
- **Hybrid attention/SSM stacks** — Mamba-style layers carry a *constant-size* recurrent state instead of a growing cache. Interleaving a few attention layers among many SSM layers keeps exact recall where it's needed and flattens the memory curve everywhere else.
- **Offloading and disaggregation** — cold cache in CPU RAM or NVMe, streamed back on hit; prefill and decode on separate GPU pools sized to their different bottlenecks.
- **Sparse attention at decode** — retrieve only the top-*k* most relevant cached blocks per query instead of scanning all of them, making the read sublinear in context.

---

## 12. Why This Belongs in an Agent-Architecture Repo

Every agent harness in [`docs/agents/`](../agents/README.md) is making decisions whose cost model is the one described above:

- **Context compaction and summarization** exist because the cache grows linearly with context and prefill is quadratic in prompt length.
- **Prompt-caching-aware prompt layout** — the reason harnesses put system prompts and tool definitions before conversation history is §10.5, not aesthetics.
- **Sub-agent spawning** trades one long context (large cache, expensive prefill) for several short ones (small caches, shareable prefixes).
- **Tool-result eviction** (Deep Agents' large-result middleware, OpenCode's diagnostics trimming) is §10.3's eviction problem surfacing at the harness layer instead of the kernel layer.

The interactive page walks the same material with live-computed matrices, step-through generation, and a KV cache calculator across eight real model configs: [`site/attention-kv-cache.html`](../../site/attention-kv-cache.html).

---

## Further Reading

- Vaswani et al., *Attention Is All You Need* (2017) — the original formulation
- Shazeer, *Fast Transformer Decoding: One Write-Head Is All You Need* (2019) — MQA
- Ainslie et al., *GQA: Training Generalized Multi-Query Transformer Models* (2023)
- Dao et al., *FlashAttention* (2022) and *FlashAttention-2* (2023)
- Kwon et al., *Efficient Memory Management for LLM Serving with PagedAttention* (2023) — vLLM
- Xiao et al., *Efficient Streaming Language Models with Attention Sinks* (2023) — StreamingLLM
- Zhang et al., *H2O: Heavy-Hitter Oracle* (2023) — cache eviction
- Liu et al., *KIVI: Asymmetric 2bit Quantization for KV Cache* (2024)
- DeepSeek-AI, *DeepSeek-V2* (2024) and *DeepSeek-V3* (2024) — MLA
- Elhage et al., *A Mathematical Framework for Transformer Circuits* (2021) — induction heads
