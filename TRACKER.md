# Progress tracker

[Home](README.md) · [Roadmap](ROADMAP.md)

**Status: new plan; previous notes retained, mastery not yet validated.**

Check a box only after completing its acceptance criterion independently. Add dated evidence links beside completed tasks. Keep this page as the single source of truth; no duplicate checklists elsewhere.

## 01 Coding — 55h

- [ ] C1: Arrays/hash maps, heaps, complexity — independently solve 8 representative problems, including Top K Frequent Elements; explain time and space costs.
- [ ] C2: Two pointers, sliding window, stack, binary search — solve 12 representative problems and edge cases.
- [ ] C3: Trees, graphs, BFS/DFS, intervals — solve 15 representative problems; implement traversals.
- [ ] C4: Backtracking, greedy, basic DP — solve 15 representative problems; explain recurrence/invariants.
- [ ] C5: Practical Python — implement a bounded cache, an event aggregator, and a concurrent job runner; test invalid inputs and failure cases.
- [ ] C6: Timed practice — complete three 45-minute coding mocks, review failures and re-solve without hints.

## 02 ML & deep learning — 45h

- [ ] M1: Backpropagation — build a scalar autodiff engine, verify gradients numerically.
- [ ] M2: ML fundamentals — implement linear/logistic regression, gradient descent, stable softmax and cross-entropy; explain regularization and data splits.
- [ ] M3: PyTorch — build an MLP training loop and overfit a tiny batch; diagnose tensor-shape and gradient errors.
- [ ] M4: Optimization — implement SGD/Adam updates, explain initialization, normalization, learning rates and generalization.
- [ ] M5: Metrics/statistics — compute precision, recall, F1, calibration and bootstrap confidence intervals on synthetic data; explain leakage and sampling.
- [ ] M6: ML mock — implement two unseen ML exercises under time limits; compare to a reference and explain numerical stability.

## 03 Generative AI & LLMs — 55h

- [ ] L1: Tokenization — implement a toy byte-pair tokenizer with round-trip tests.
- [ ] L2: Attention — implement causal scaled dot-product attention and verify mask/shape behavior.
- [ ] L3: Transformer — build a tiny GPT using PyTorch; train on public or synthetic text and sample outputs.
- [ ] L4: Inference — implement sampling and explain KV caching, batching, quantization, latency/throughput trade-offs.
- [ ] L5: Post-training — explain SFT, LoRA, preference optimization (DPO/RLHF); implement or test a small preference-loss example.
- [ ] L6: Evals & agents — build a reproducible evaluation harness with baseline, held-out examples, failure taxonomy, uncertainty and tool-call checks.

## 04 System design — 25h

- [ ] S1: Delivery framework — explain requirements, constraints, APIs, data model, architecture, bottlenecks and trade-offs.
- [ ] S2: Core systems — design a rate-limited API or job queue; defend caching, retries, idempotency and storage.
- [ ] S3: LLM serving — design an inference service with batching, capacity estimates, latency metrics and fallbacks.
- [ ] S4: ML evaluation platform — design dataset versioning, asynchronous execution, metric aggregation and regression gates.
- [ ] S5: Agent system — design a tool-using assistant with permissions, reliability, observability and offline/online evaluation.
- [ ] S6: Design mocks — complete two 45-minute designs; revise diagrams and trade-offs after feedback.

## Study log

| Date | Task ID | Minutes | Evidence / link | Next step or mistake |
|---|---|---:|---|---|
| | | | | |

## Mock assessment log

| Date | Track | Score (1–5) | Gap | Next action |
|---|---|---:|---|---|
| | | | | |

Score: 1 = unable to begin; 2 = needs major hints; 3 = solves with minor help; 4 = independent and correct; 5 = independent, tested, clear trade-offs within time. Log actual results only.

**Next action:** C1 (Top K Frequent Elements), then M1 (Micrograd). Add evidence as you go.
