# 04 · System design

[Home](../README.md) · [Tracker](../TRACKER.md)

**Budget: 25 hours.** Focus on the ability to reason about production software and ML/LLM systems.

## Resources

- [Hello Interview — System Design in a Hurry](https://www.hellointerview.com/learn/system-design/in-a-hurry/introduction) — delivery framework and core concepts.
- [Full Stack Deep Learning](https://fullstackdeeplearning.com/) — reference for ML deployment, data, monitoring and evaluation.

## Order

| Task | Design |
|---|---|
| S1 | Requirements, APIs, estimates, data model, high-level design |
| S2 | Rate-limited API / job queue |
| S3 | LLM inference service |
| S4 | Evaluation platform |
| S5 | Tool-using assistant |
| S6 | Timed mocks |

First action: read Hello Interview's introduction and delivery framework. Sketch a simple API and explain where it fails under 10x load.

## Template for each design

1. Functional and nonfunctional requirements.
2. Traffic, storage and latency estimates with assumptions.
3. Interfaces and data model.
4. Architecture diagram and request flow.
5. Bottlenecks, failure recovery, security and observability.
6. For ML: data/model versioning, quality metrics, evaluation and rollout.
7. Alternatives and trade-offs.

Save each original design here as a Markdown document. Completion is tracked in [TRACKER.md](../TRACKER.md).
