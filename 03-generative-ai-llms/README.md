# 03 · Generative AI & LLMs

[Home](../README.md) · [Tracker](../TRACKER.md)

**Budget: 55 hours.** Understand models from the inside and connect the theory to practical evaluation.

## Primary resource

[Stanford CS336 — Language Modeling from Scratch](https://cs336.stanford.edu/) — use the course syllabus and assignments as a reference. Select fundamentals, architecture, inference, evaluation and post-training. Do not attempt the full course workload.

Use the basics assignment selectively (tokenizer, attention, transformer, training loop). Start on CPU with tiny dimensions. Avoid large-scale training costs.

## Order

| Task | Focus |
|---|---|
| L1 | Tokenization, embeddings, next-token prediction |
| L2 | Causal attention, masking, position encoding |
| L3 | Transformer blocks, normalization, tiny GPT training |
| L4 | Decoding, KV cache, inference optimization |
| L5 | SFT, LoRA, preference data, DPO/RLHF concepts |
| L6 | Evaluation, agents, reliability and safety |

First action: read the CS336 overview and tokenization lecture. Before full transformer implementation, finish M1–M3 in the ML track.

## Capstone: evaluation harness

Use a small public or synthetic dataset and two baselines. Define metrics and failure categories before running experiments. Report sample sizes, uncertainty, judge limitations and reproducible configurations. Add a few tool-use and adversarial examples. This is a useful public demonstration of applied AI and evaluation skills.

Optional reference: [Anthropic research](https://www.anthropic.com/research). Read only papers relevant to a task or target role.

Completion is tracked in [TRACKER.md](../TRACKER.md).
