# Train LLM From Scratch — Architecture & Code Analysis

**Repository:** [FareedKhan-dev/train-llm-from-scratch](https://github.com/FareedKhan-dev/train-llm-from-scratch)
**Author:** Fareed Khan ([LinkedIn](https://www.linkedin.com/in/fareed-khan-dev/))
**Stack:** Python · PyTorch · tiktoken · HDF5 · Streamlit · Material for MkDocs
**Reference:** *"Attention Is All You Need"* ([arXiv:1706.03762](https://arxiv.org/abs/1706.03762)) · InstructGPT · DPO · DeepSeek-R1 (GRPO)
**Tagline:** *Download data → tokenize → pretrain a GPT → then align it (SFT · RM · PPO · DPO · GRPO) — every line hand-written in plain PyTorch.*

> This repo is two things stacked on top of each other: (1) a **minimal, didactic GPT** — a decoder-only transformer you can read end-to-end in ~400 lines — and (2) a **from-scratch post-training / alignment suite** (SFT, reward modeling, PPO, DPO/ORPO/KTO, GRPO/RLVR) written without `trl`, `peft`, or `transformers`. The first part is a clean re-implementation of the nanoGPT lineage; the second part is the genuinely distinctive contribution and is engineered with real care. This document analyzes the design, the math under the hood, the code structure, the test discipline, and the rough edges.

---

## 1. The Core Idea

The repository walks a reader through the entire lifecycle of a language model in code they can actually run:

```
Pile corpus ──► tokenize (tiktoken r50k_base) ──► HDF5 token stream
                                                      │
                                                      ▼
                                          Pretrain decoder-only GPT
                                                      │  base_pretrained.pt
                                                      ▼
                                    SFT (prompt-masked LM on Alpaca/Dolly/GSM8K)
                                                      │  sft.pt
                          ┌───────────────────────────┼───────────────────────────┐
                          ▼                           ▼                           ▼
                Reward Model (Bradley-Terry)   DPO / ORPO / KTO            GRPO / RLVR
                          │                  (preference, ref-model)   (group-relative, verifiable)
                          ▼
                       PPO (GAE + clipped surrogate + KL-to-ref)
                          │
                          ▼
                 GSM8K eval · chat · inference
```

The pedagogical bet is that you learn how modern aligned models are *actually* built by building each stage yourself rather than calling a library method. The post-training docs (`docs/01`–`docs/09`) read like a narrated build log, and the code keeps the "educational model file untouched" while bolting alignment on around it.

Two design commitments make the whole thing hang together:

1. **One backbone, many heads.** The base `Transformer` exposes `forward_hidden()` (everything up to and including the final LayerNorm). PPO's value head, the reward model's scalar head, and the LM head all consume that *same* tensor. No backbone logic is duplicated and the original model file never has to change.
2. **The RL math lives in pure, testable functions.** `dpo_loss`, `compute_gae`, `ppo_policy_loss`, `grpo_loss`, `bradley_terry_loss` are free functions over tensors with no I/O, no model coupling — so `tests/test_rl_math.py` can assert their behavior on 3-element tensors in milliseconds on CPU.

---

## 2. Repository Layout & Code Structure

```
train-llm-from-scratch/
├── src/models/                    # the didactic GPT (~400 LoC total)
│   ├── mlp.py                     #  79 — 4× expand → ReLU → project
│   ├── attention.py               # 114 — Head + MultiHeadAttention (per-head nn.Linear)
│   ├── transformer_block.py       #  75 — pre-LN block, attn + MLP residuals
│   └── transformer.py             # 153 — embeddings + blocks + lm_head + generate()
│
├── src/post_training/             # the from-scratch alignment suite  ← the real contribution
│   ├── rollout.py                 # 293 — generate_with_logprobs / compute_logprobs (shared RL core)
│   ├── ppo.py                     # 100 — GAE, whiten, clipped policy/value loss, approx_kl
│   ├── grpo.py                    #  70 — group_advantages, k3 KL, token-level clipped loss
│   ├── dpo.py                     #  95 — dpo_loss + orpo_loss + kto_loss + implicit_accuracy
│   ├── reward_model.py            #  68 — scalar reward head (last-token, InstructGPT-style)
│   ├── reward_train.py            #  31 — Bradley-Terry pairwise loss + accuracy/margin
│   ├── value_head.py              #  56 — TransformerWithValueHead (actor-critic wrapper)
│   ├── sft.py                     #  63 — prompt-masked CE + sequence packing
│   ├── chat_template.py           # 154 — plain-text role markers over r50k_base + loss masks
│   ├── distributed.py             # 102 — torch.distributed DDP helpers (no accelerate)
│   ├── rewards/                   #       RLVR: verifiers.py (GSM8K reward) + parsing.py
│   ├── evaluation.py · optim.py · utils.py · inference.py · logging_utils.py
│
├── scripts/                       # one CLI entry point per stage
│   ├── train_transformer.py       # 237 — the ORIGINAL pretraining recipe (left untouched)
│   ├── pretrain_base.py           # 158 — upgraded pretrain: DDP + bf16 + grad-accum + cosine LR
│   ├── train_sft/reward/dpo/ppo/grpo.py    # the post-training orchestration loops
│   └── data_*.py · prepare_*.py · generate_text.py · chat.py · eval_post_training.py
│
├── config/                        # legacy dict config + dataclass configs + JSON loader
├── configs/  (+ configs/smoke/)   # per-stage JSON overrides + tiny smoke variants
├── data_loader/                   # HDF5 batch iterator + SFT/preference/prompt datasets
├── ui/                            # Streamlit control panel (9 stage pages)
├── docs/  (+ docs/diagrams/)      # 9 narrated stage guides + Mermaid/PNG diagrams + MkDocs
└── tests/                         # RL-math unit tests, smoke tests, live RL-optimizes checks
```

**Structural discipline worth noting:**

- **Original recipe preserved, new recipe added beside it.** `scripts/train_transformer.py` and `config/config.py` (the "tutorial" path) are deliberately left as-is; `scripts/pretrain_base.py` and `config/post_training_config.py` are the "do it for real" path. This is honest about the repo's two audiences but does create two parallel config systems (see §7).
- **Free functions over methods.** The single best structural decision is keeping log-prob math (`rollout.py`) and loss math (`ppo.py`/`grpo.py`/`dpo.py`) as free functions. The same `compute_logprobs(model, …)` runs against four parameter sets in PPO/GRPO — the trainable policy, the frozen reference, the old-policy snapshot, and the actor-critic wrapper — and `f(model, …)` composes where a bound method would not (`rollout.py:1-20`).
- **Single code path for 1 GPU and N GPUs.** `distributed.py` returns a `world_size=1` context when not under `torchrun`, and every helper (`ddp_wrap`, `reduce_scalar`, `barrier`) degrades to a no-op, so each training script has exactly one body (`distributed.py:36-58`).

---

## 3. The Base Model — a clean, deliberately un-optimized GPT

The architecture is textbook decoder-only GPT with **pre-LayerNorm** blocks and learned absolute positions.

**Block (`transformer_block.py:44`):**
```python
x = x + self.attn(self.ln1(x))   # pre-LN attention, residual
x = x + self.mlp(self.ln2(x))    # pre-LN MLP, residual
```

**Attention (`attention.py`)** is the readable-but-slow version: every head is its own set of three bias-free `nn.Linear` projections, and `MultiHeadAttention` runs them in a Python list comprehension:
```python
self.heads = nn.ModuleList([Head(n_embed // n_head, n_embed, context_length) for _ in range(n_head)])
...
x = torch.cat([h(x) for h in self.heads], dim=-1)   # attention.py:82,96
```
Each `Head` builds its own causal mask as a registered lower-triangular buffer and scales by `1/√head_size` (`attention.py:33,49-54`). This is maximally legible and maps 1:1 onto the textbook diagram — at the cost of being far slower than a fused QKV projection and `scaled_dot_product_attention`, and there is no attention/residual dropout anywhere. For a teaching repo that is the right trade; for anyone scaling it, it is the first thing to replace.

**Transformer (`transformer.py`)** wires token + position embeddings (added, not concatenated, `_pre_attn_pass:54`), the block stack, a final LayerNorm, and `lm_head`. The thoughtful touch is `forward_hidden()` (`transformer.py:56-75`), factored out precisely so post-training heads can reuse the backbone — and `tests/test_post_training_smoke.py:28` asserts `lm_head(forward_hidden(x)) == forward(x)` so that contract can't silently break.

`generate()` (`transformer.py:114-132`) is plain multinomial sampling with a context-window crop and **no KV cache** — every step re-runs the full prefix. Fine for the short sequences here, and the cost is explicitly acknowledged in `rollout.py:113`.

---

## 4. Data Path — tiktoken → flat HDF5 token stream

`scripts/data_preprocess.py` streams `.jsonl.zst` Pile shards, encodes each record's `text` with tiktoken (`r50k_base`), appends `<|endoftext|>` as a document separator, and writes one **flat, growable 1-D token array** to HDF5 (`data_preprocess.py:34,56-64`). No sequence boundaries are stored — the corpus is one long token stream.

`data_loader/get_batch_iterator` (`data_loader.py`) then carves that stream into `(context_length+1)`-token windows, shuffles window indices, and yields `(xb, yb)` shifted by one (`data_loader.py:49-56`). It loops epochs forever and reshuffles at each boundary.

Two honest limitations live here:
- **Per-example HDF5 slicing.** Each batch is built with `np.array([dataset[idx:idx+context_length+1] for idx in random_indices])` (`data_loader.py:52`) — one random-access HDF5 read *per sequence*. Simple, but I/O-bound; a real run wants memory-mapping or contiguous chunked reads.
- **Documents are not respected.** Windows straddle `<|endoftext|>` boundaries, so a training example can blend the tail of one document with the head of another. Standard for nanoGPT-style pretraining and usually benign, but worth stating.

---

## 5. The Post-Training Suite — the part that earns the repo its keep

This is where the implementation goes from "good tutorial" to "genuinely worth studying." Every alignment algorithm is implemented from the math up, and the numerical care is the kind you only get from someone who has debugged these for real.

### 5.1 Rollout & log-probs (`rollout.py`) — the shared substrate

`generate_with_logprobs` samples a completion per prompt with temperature/top-k/top-p filtering, records the **full-distribution** log-prob of each sampled token (not the truncated one), and per-row stops at the first EOT, padding the rest and excluding it via a `response_mask` (`rollout.py:132-171`). `compute_logprobs` does the teacher-forced recompute used for the importance ratio, aligned to the model's `logits[:,t] → tokens[:,t+1]` shift (`rollout.py:233-265`).

The load-bearing numerical decision, stated explicitly: **log-probs are always taken in fp32 (`logits.float()`) even under bf16 autocast**, because PPO/GRPO/DPO *subtract* log-probs and bf16 rounding there is harmful (`rollout.py:18-20`, applied at `:137,:261`). This is exactly the bug that silently wrecks home-grown RLHF, and the repo gets it right.

Because the model has learned absolute positions and **no padding-aware attention mask**, prompts must be equal-length; `rollout_prompts` length-buckets them, generates per bucket, and re-pads to a common width (`rollout.py:179-230`). The constraint is real and the workaround is reasonable.

### 5.2 SFT (`sft.py`) — masked LM with packing

SFT is ordinary next-token CE with a **per-token loss mask** that is 1 only on assistant tokens (`sft_loss:18-38`). The mask comes from the chat template, which — cleverly — uses **plain-text role markers** (`<|user|>`, `<|assistant|>`) rather than registered special tokens, because `r50k_base`'s only special token is `<|endoftext|>` (`chat_template.py:1-29`). `pack_examples` concatenates EOT-terminated examples into fixed-width rows, using the EOT itself as the separator (`sft.py:41-63`).

### 5.3 Reward model (`reward_model.py` + `reward_train.py`)

A scalar head on the backbone, read off the **last real token** (InstructGPT convention, `reward_model.py:56-68` via `gather_last`), head **zero-initialized** so rewards start near zero (`:45`), trained with the Bradley-Terry pairwise loss `-log σ(r_chosen − r_rejected)` (`reward_train.py:18-20`). Headline metric is preference accuracy. Compact and correct.

### 5.4 DPO + two variants (`dpo.py`)

- **DPO**: the standard `−log σ(β·(Δπ − Δref))` over summed response log-probs, with detached implicit rewards for logging (`dpo_loss:21-40`).
- **ORPO** (reference-free): folds SFT NLL + an odds-ratio preference term, and uses a **numerically stable `log(1−exp(x))`** helper (`_log1mexp:43-45`) — again the careful choice.
- **KTO**: from the paired data with a detached batch-mean KL baseline (`kto_loss:71-90`).

### 5.5 PPO (`ppo.py` + `scripts/train_ppo.py`)

The classic InstructGPT loop, correct on the details that usually go wrong:
- **GAE** computed in the "action frame," bootstrapping only while the *next* action is still a response token, terminal after the last response token (`compute_gae:24-57`) — the masking/termination logic is right.
- **Masked advantage whitening** (`whiten:60-65`), **clipped policy surrogate** with clip-fraction telemetry (`ppo_policy_loss:68-81`), and a **clipped value loss** (`ppo_value_loss:84-95`).
- The orchestration (`train_ppo.py`) builds per-token rewards as **KL-penalty everywhere + task reward at the last response token** (`:103-107`), recomputes `old_logp` from the actor for a clean importance ratio rather than reusing sampling log-probs, and runs multiple clipped epochs over minibatches with `approx_kl` as a health metric. Reward can come from either a trained RM or the verifiable GSM8K checker (`--reward_source`).

### 5.6 GRPO / RLVR (`grpo.py` + `rewards/`)

The DeepSeek-R1 algorithm: **no value network**. For each prompt it samples a group of G completions and uses the group's own mean/std as the baseline (`group_advantages:17-28`), with a token-level clipped surrogate minus Schulman's **k3 KL** (unbiased, non-negative) to the reference (`k3_kl:31-34`, `grpo_loss:37-70`). The reward is verifiable (`rewards/verifiers.py`): correctness-dominant (+1.0) with a small bounded format bonus (+0.2), clipped to [0, 1.2] specifically to limit reward hacking by a tiny model (`verifiers.py:1-42`). GRPO even ships an arithmetic **curriculum warm-up** before GSM8K (`GRPOConfig.curriculum_*`).

---

## 6. Reliability & Test Discipline

For a repo of this kind the testing is unusually serious and well-targeted:

- **`tests/test_rl_math.py`** asserts the actual math on tiny tensors: GAE reduces to reward-to-go at λ=1, λ<1 discounts earlier advantages, whitening is zero-mean over the mask, the clip fraction engages for large ratios, group advantages are group-relative with a zero-variance group → ~0, and k3 KL is non-negative. These are the properties that matter, tested directly (`test_rl_math.py:13-77`).
- **`tests/test_post_training_smoke.py`** pins the backbone/head contracts (`forward_hidden` reproduces `forward`; manual vs. `compute_logprobs` agreement) on a 2-block CPU model.
- **`tests/verify_rl_optimizes.py` / `grpo_live.py`** go further — they actually run a few RL steps and check the objective improves.
- **Smoke configs** (`configs/smoke/*.json`, `SMOKE` dims in `post_training_config.py:171-178`: vocab 256, 2 blocks, CPU) make every stage runnable end-to-end in seconds before committing to an H100 run.

Reproducibility is handled too: `set_seed` covers python/numpy/torch/CUDA (`utils.py:35-40`), checkpoints embed PyTorch/CUDA versions and the full config (`save_stage_ckpt:148-178`), and the original training script even prints a device/VRAM report (`train_transformer.py:20-57`).

---

## 7. Rough Edges, Risks & Things to Flag

Nothing here is fatal, but an honest review names them:

1. **`torch.load(..., weights_only=False)` everywhere** (`utils.py:82`, `reward_model.py:26`, `pretrain_base.py:68`). It's needed because checkpoints pickle the config dataclass/optimizer state, but loading an untrusted `.pt` this way is arbitrary-code-execution. For a repo whose whole premise is downloading and sharing checkpoints, a note ("only load checkpoints you trust") and ideally a `weights_only=True` path for the bare state-dict would be warranted.

2. **Two config systems that can confuse.** The legacy `config/config.py` (a module-level dict, "3 Billion" comment, `T_CONTEXT_LENGTH=16`) coexists with the dataclass `post_training_config.py` (~400M default) and the `configs/*.json` overrides. The README documents the *legacy* 13M/1B numbers while the post-training path defaults to a different model size — a new reader has to discover which path they're on.

3. **The legacy training default trains at context length 16.** `config.py` sets `CONTEXT_LENGTH=512` for the model but `T_CONTEXT_LENGTH=16` for the batches (`config.py:7,18`), so the tutorial recipe optimizes over 16-token windows even though the model supports 512. This is a big reason the README's sample generations are word-salad, and it's easy to miss. (The upgraded `pretrain_base.py` trains at the full `context_length`, so the issue is confined to the legacy path.)

4. **"Billion-parameter on a single GPU" is aspirational for the legacy path.** The legacy `train_transformer.py` uses fp32 AdamW with no autocast/grad-accum, so the ~3.4B config (n_embed 2048 × 64 blocks) is not realistically trainable on one consumer GPU once optimizer states are counted. The hardware table is more honest than the headline, and `pretrain_base.py` (bf16 + DDP + grad-accum) is the path that actually scales.

5. **Attention is O(heads) Python-looped and dropout-free.** Correct and clear, but the per-head `nn.Linear` loop and lack of any dropout are the first things to change before using this beyond pedagogy.

6. **HDF5 per-example random reads** (`data_loader.py:52`) will bottleneck a serious pretraining run.

---

## 8. Verdict

As a **teaching artifact this is top-tier**. It earns the "from scratch" claim twice over: a GPT you can read in an afternoon, and — rarer — a complete, *correct*, from-scratch alignment stack (SFT → RM → PPO → DPO/ORPO/KTO → GRPO/RLVR) with the numerical subtleties handled (fp32 log-probs under bf16, stable `log1mexp`, k3 KL, last-token reward, prompt-masked SFT) and unit tests that actually assert the math rather than just smoke-importing. The one-backbone/many-heads factoring and the free-function RL core are genuinely good engineering, not just good pedagogy, and the single-path DDP + smoke-config story makes the whole thing runnable at two very different scales.

The weak spots are exactly the ones you'd predict for a repo that grew from a tutorial: a deliberately un-optimized base model, an I/O-naive data loader, two overlapping config systems, a legacy default that quietly trains at context-length 16, and `weights_only=False` checkpoint loading. None undercut the educational value; all are worth a paragraph in the README and a few of them a small PR.

**Who should use it:** anyone who wants to *understand* — not just call — modern LLM training and alignment. **Who should not:** anyone looking for a production training framework (use the optimized `pretrain_base.py` path as a starting point and replace attention + data loading first).

---

### Appendix — Parameter counts (verified from configs)

| Config | n_embed | n_head | n_blocks | ctx | vocab | ≈ Params |
|--------|--------:|-------:|---------:|----:|------:|---------:|
| Legacy "13M" (README) | 128 | 8 | 1 | 128 | 50304 | ~13M |
| Legacy "Billion" (`config.py`) | 2048 | 16 | 64 | 512 | 50304 | **~3.4B** |
| Post-training base (`BaseModelConfig`) | 1024 | 16 | 24 | 1024 | 50304 | **~406M** |
| Smoke (`SMOKE`) | 64 | 4 | 2 | 64 | 256 | ~0.2M |

> Diagrams (Mermaid sources) for the architecture, the post-training pipeline, and the PPO/GRPO rollout loop live in `diagrams/train-llm-from-scratch/`.
