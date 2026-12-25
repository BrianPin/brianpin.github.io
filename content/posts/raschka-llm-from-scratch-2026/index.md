---
title: "Build a Large Language Model (From Scratch) in 2026: What Aged, What Didn't"
date: 2026-12-25
categories: ["machine learning", "llm"]
summary: "Raschka's book teaches a GPT-2-era architecture, so its recipes are dated — but the fundamentals in chapters 2-5 are evergreen. Read those, skip chapter 6, and continue with the repo's modern bonus material (GQA, MLA, MoE) and the Qwen3 and DeepSeek technical reports."
math: false
toc: true
---

# The short answer

Sebastian Raschka's *Build a Large Language Model (From Scratch)* (Manning, 2024)
is still worth reading — as a foundation, not as a recipe. The book builds a
GPT-2-style model end to end: tokenization, attention, the GPT architecture,
pretraining, then finetuning for classification (chapter 6) and instruction
following (chapter 7), with LoRA in an appendix.

The core ideas have not aged. The specific architecture and training setup
have. If you read it knowing which parts are which, it is one of the clearest
ways to build a mental model of how LLMs actually work.

# What is outdated

- **Architecture details.** The book uses learned absolute positional
  embeddings, LayerNorm, GELU, and plain multi-head attention. Modern models
  (Llama, Qwen, DeepSeek) have largely moved to RoPE, RMSNorm, SwiGLU, and
  grouped-query attention (GQA) — or multi-head latent attention (MLA) in
  DeepSeek's case — usually without biases. These are not cosmetic
  differences; they directly affect long-context behavior and inference cost.
- **Context length and inference.** The book works at roughly a 1K-token
  context and generates naively, recomputing everything per token. Production
  systems run 128K–1M contexts on top of FlashAttention, KV caching,
  PagedAttention, continuous batching, speculative decoding, and quantization
  (FP8/INT4). The book barely touches inference engineering.
- **Pretraining at scale.** The book trains on a small text corpus on one
  machine to teach the loop. Real pretraining is mostly data engineering
  (deduplication, filtering, synthetic data, mixing ratios), scaling laws, and
  distributed training (FSDP, tensor/pipeline parallelism) with bf16 mixed
  precision — almost none of which is in the book.
- **Chapter 6, classification finetuning.** Swapping in a classification head
  to build a spam classifier is not how anyone uses an LLM in 2026;
  classification is usually prompting or a smaller encoder model. Skim or skip.
- **Chapter 7, instruction finetuning.** Alpaca-style SFT is still a real
  concept, but alignment has moved on to preference optimization (DPO and
  friends), RL-based reasoning training (RLVR/GRPO), tool use, and
  distillation. Using GPT-4 as a judge, as the book does, is only the
  introductory version of evaluation.
- **Not covered at all:** mixture-of-experts (MoE), multimodality, RAG,
  agents, and structured output — much of today's application layer.

# What is still worth learning

- **Chapters 2–4 are the heart of the book.** BPE tokenization, embeddings,
  QKV self-attention, causal masking, multi-head attention, and residual
  connections. This math and intuition will not change in the next decade, and
  once you have implemented it by hand, every newer variant (GQA, MLA,
  sliding-window attention) reads as a variation rather than a mystery.
- **Chapter 5, the pretraining loop.** Cross-entropy loss, AdamW, learning-rate
  schedules, temperature/top-k sampling, and loading OpenAI's GPT-2 weights
  into your own implementation to verify it. That mental model transfers
  directly to modern training code.
- **The LoRA appendix.** Parameter-efficient finetuning is still a mainstream
  technique.
- **The teaching quality.** The code is unusually readable — every line has an
  obvious reason to exist. For someone working on search and ranking systems,
  understanding attention and embeddings at this level pays off directly.

# The book is frozen in 2024; the repo is not

The printed book stops in 2024, but the official companion repository,
[rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch), keeps
growing. Its bonus material now covers KV caching, GQA, MLA, sliding-window
attention, MoE, and DPO, plus from-scratch implementations of newer
architectures such as Llama 3.2 and Qwen3.

So the reading path I would recommend:

1. Book chapters 2–5, plus the LoRA appendix, for the foundation.
2. Skip chapter 6; read chapter 7 for concepts only.
3. Continue with the repo's bonus material for the modern architecture pieces:
   RMSNorm and SwiGLU first (small), then RoPE, then GQA, then MLA.
4. Then read two technical reports back to back:
   [Qwen3](https://arxiv.org/abs/2505.09388) as the "modern standard recipe"
   baseline (dense and MoE lines, GQA, hybrid thinking), and
   [DeepSeek-V3](https://arxiv.org/abs/2412.19437) for MLA, DeepSeekMoE with
   auxiliary-loss-free load balancing, FP8 training, and multi-token
   prediction.

# When to skip it

If you can already write multi-head attention and a training loop from memory,
this book is review material. Go straight to the repo bonus sections and the
Qwen3/DeepSeek reports instead.
