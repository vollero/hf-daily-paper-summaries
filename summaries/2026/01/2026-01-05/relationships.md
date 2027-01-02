# Paper relationship graph — 2026-01-05

> [← Daily summary](../2026-01-05.md)

> **Interpretation caveat:** Every edge is an evidence-screened editorial hypothesis, not proof of citation, influence, priority, historical use, dependency, or an author-claimed relationship.

## Legend

- Rectangular nodes are current-day papers; rounded nodes are previously seen candidates.
- A line has no technical direction. An arrow shows only a proposed technical flow for an enabling dependency or method transfer.
- Solid edges are high confidence; dotted edges are medium confidence. Confidence evaluates this editorial connection, not either paper.
- Relationship labels:
  - **Shared problem:** `shared_problem`
  - **Shared method:** `shared_method`
  - **Shared evaluation:** `shared_evaluation`
  - **Complementary:** `complementary`
  - **Enabling dependency:** `enabling_dependency`
  - **Method transfer:** `method_transfer`
  - **Assumption tension:** `assumption_tension`
  - **Result tension:** `result_tension`
  - **Shared limitation:** `shared_limitation`
  - **Follow-up opportunity:** `follow_up_opportunity`

## Same-day relationships

```mermaid
flowchart LR
  accTitle: Same-day paper relationships
  accDescr: Editorial hypotheses connecting papers from this daily collection.
  c1["2601.00393"]
  c2["2512.24615"]
  c3["2601.00664"]
  c4["2512.24695"]
  c5["2512.24271"]
  c6["2512.24330"]
  c7["2601.00417"]
  c8["2601.00796"]
  c9["2601.00747"]
  c10["2512.24146"]
  c11["2512.22955"]
  c13["2601.00671"]
  c14["2601.00830"]
  c15["2601.00575"]
  c9 ---|"Follow-up opportunity · High"| c11
  c2 ---|"Shared evaluation · High"| c11
  c15 -.->|"Enabling dependency · Medium"| c11
  c5 ---|"Shared method · High"| c6
  c2 ---|"Shared problem · High"| c6
  c4 ---|"Shared method · High"| c7
  c4 -.->|"Method transfer · Medium"| c13
  c1 ---|"Shared method · High"| c8
  c3 -.-|"Shared limitation · Medium"| c10
  c14 -.->|"Method transfer · Medium"| c5
```

| Source paper | Target paper | Relationship | Direction | Confidence |
| --- | --- | --- | --- | --- |
| [2512.22955](2512.22955.md) | [2601.00747](2601.00747.md) | Follow-up opportunity | Not directional | High |
| [2512.22955](2512.22955.md) | [2512.24615](2512.24615.md) | Shared evaluation | Not directional | High |
| [2601.00575](2601.00575.md) | [2512.22955](2512.22955.md) | Enabling dependency | Source → target | Medium |
| [2512.24271](2512.24271.md) | [2512.24330](2512.24330.md) | Shared method | Not directional | High |
| [2512.24330](2512.24330.md) | [2512.24615](2512.24615.md) | Shared problem | Not directional | High |
| [2512.24695](2512.24695.md) | [2601.00417](2601.00417.md) | Shared method | Not directional | High |
| [2512.24695](2512.24695.md) | [2601.00671](2601.00671.md) | Method transfer | Source → target | Medium |
| [2601.00393](2601.00393.md) | [2601.00796](2601.00796.md) | Shared method | Not directional | High |
| [2512.24146](2512.24146.md) | [2601.00664](2601.00664.md) | Shared limitation | Not directional | Medium |
| [2601.00830](2601.00830.md) | [2512.24271](2512.24271.md) | Method transfer | Source → target | Medium |

## Connections to previously seen papers

_The visual diagram is omitted because this graph is too large or dense for a readable snapshot; every edge remains in the table below._

| New paper | Previously seen paper | First seen by service | Relationship | Technical direction | Confidence |
| --- | --- | --- | --- | --- | --- |
| [2512.22955](2512.22955.md) | 2512.24297 ([Hugging Face](https://huggingface.co/papers/2512.24297) · [arXiv](https://arxiv.org/abs/2512.24297)) | 2026-01-01 | Shared evaluation | Not directional | High |
| [2512.24146](2512.24146.md) | 2512.24176 ([Hugging Face](https://huggingface.co/papers/2512.24176) · [arXiv](https://arxiv.org/abs/2512.24176)) | 2026-01-01 | Method transfer | New → previous | Medium |
| [2512.24271](2512.24271.md) | 2512.24097 ([Hugging Face](https://huggingface.co/papers/2512.24097) · [arXiv](https://arxiv.org/abs/2512.24097)) | 2026-01-01 | Complementary | Not directional | High |
| [2512.24330](2512.24330.md) | 2512.24297 ([Hugging Face](https://huggingface.co/papers/2512.24297) · [arXiv](https://arxiv.org/abs/2512.24297)) | 2026-01-01 | Shared method | Not directional | High |
| [2512.24615](2512.24615.md) | 2512.24873 ([Hugging Face](https://huggingface.co/papers/2512.24873) · [arXiv](https://arxiv.org/abs/2512.24873)) | 2026-01-01 | Shared method | Not directional | High |
| [2512.24615](2512.24615.md) | 2512.24618 ([Hugging Face](https://huggingface.co/papers/2512.24618) · [arXiv](https://arxiv.org/abs/2512.24618)) | 2026-01-01 | Follow-up opportunity | Not directional | Medium |
| [2601.00393](2601.00393.md) | 2512.25075 ([Hugging Face](https://huggingface.co/papers/2512.25075) · [arXiv](https://arxiv.org/abs/2512.25075)) | 2026-01-01 | Shared problem | Not directional | High |
| [2601.00393](2601.00393.md) | 2512.25073 ([Hugging Face](https://huggingface.co/papers/2512.25073) · [arXiv](https://arxiv.org/abs/2512.25073)) | 2026-01-01 | Shared method | Not directional | High |
| [2601.00417](2601.00417.md) | 2512.24880 ([Hugging Face](https://huggingface.co/papers/2512.24880) · [arXiv](https://arxiv.org/abs/2512.24880)) | 2026-01-01 | Shared problem | Not directional | High |
| [2601.00664](2601.00664.md) | 2512.24551 ([Hugging Face](https://huggingface.co/papers/2512.24551) · [arXiv](https://arxiv.org/abs/2512.24551)) | 2026-01-01 | Shared method | Not directional | High |
| [2601.00796](2601.00796.md) | 2512.24766 ([Hugging Face](https://huggingface.co/papers/2512.24766) · [arXiv](https://arxiv.org/abs/2512.24766)) | 2026-01-02 | Method transfer | New → previous | Medium |
| [2601.00830](2601.00830.md) | 2512.23988 ([Hugging Face](https://huggingface.co/papers/2512.23988) · [arXiv](https://arxiv.org/abs/2512.23988)) | 2026-01-01 | Method transfer | Previous → new | Medium |

## Current paper key

| Paper | Analysis |
| --- | --- |
| 2601.00393 — NeoVerse: Enhancing 4D World Model with in-the-wild Monocular Videos | [Read analysis](2601.00393.md) |
| 2512.24615 — Youtu-Agent: Scaling Agent Productivity with Automated Generation and Hybrid Policy Optimization | [Read analysis](2512.24615.md) |
| 2601.00664 — Avatar Forcing: Real-Time Interactive Head Avatar Generation for Natural Conversation | [Read analysis](2601.00664.md) |
| 2512.24695 — Nested Learning: The Illusion of Deep Learning Architectures | [Read analysis](2512.24695.md) |
| 2512.24271 — Taming Hallucinations: Boosting MLLMs' Video Understanding via Counterfactual Video Generation | [Read analysis](2512.24271.md) |
| 2512.24330 — SenseNova-MARS: Empowering Multimodal Agentic Reasoning and Search via Reinforcement Learning | [Read analysis](2512.24330.md) |
| 2601.00417 — Deep Delta Learning | [Read analysis](2601.00417.md) |
| 2601.00796 — AdaGaR: Adaptive Gabor Representation for Dynamic Scene Reconstruction | [Read analysis](2601.00796.md) |
| 2601.00747 — The Reasoning-Creativity Trade-off: Toward Creativity-Driven Problem Solving | [Read analysis](2601.00747.md) |
| 2512.24146 — Taming Preference Mode Collapse via Directional Decoupling Alignment in Diffusion Reinforcement Learning | [Read analysis](2512.24146.md) |
| 2512.22955 — Diversity or Precision? A Deep Dive into Next Token Prediction | [Read analysis](2512.22955.md) |
| 2601.00204 — MorphAny3D: Unleashing the Power of Structured Latent in 3D Morphing | [Read analysis](2601.00204.md) |
| 2601.00671 — Fast-weight Product Key Memory | [Read analysis](2601.00671.md) |
| 2601.00830 — Can We Trust AI Explanations? Evidence of Systematic Underreporting in Chain-of-Thought Reasoning | [Read analysis](2601.00830.md) |
| 2601.00575 — InfoSynth: Information-Guided Benchmark Synthesis for LLMs | [Read analysis](2601.00575.md) |

## Current papers without a published edge

- [2601.00204](2601.00204.md)

---

[Support these research summaries on Buy Me a Coffee](https://buymeacoffee.com/vollero)
