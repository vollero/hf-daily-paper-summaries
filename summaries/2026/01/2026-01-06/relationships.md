# Paper relationship graph — 2026-01-06

> [← Daily summary](../2026-01-06.md)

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
  c1["2512.24601"]
  c2["2601.01739"]
  c3["2512.20578"]
  c4["2601.02204"]
  c5["2601.01425"]
  c6["2601.02553"]
  c7["2601.02256"]
  c9["2512.24138"]
  c10["2601.02358"]
  c11["2601.02346"]
  c12["2601.01426"]
  c14["2601.02179"]
  c15["2601.02356"]
  c16["2601.01046"]
  c24["2512.22877"]
  c4 ---|"Shared method · High"| c7
  c4 ---|"Shared evaluation · High"| c10
  c2 ---|"Shared evaluation · High"| c11
  c2 ---|"Shared evaluation · High"| c12
  c11 ---|"Shared method · High"| c12
  c3 -.->|"Method transfer · Medium"| c11
  c3 ---|"Shared problem · High"| c14
  c16 -.->|"Method transfer · Medium"| c6
  c1 -.-|"Follow-up opportunity · Medium"| c6
  c7 ---|"Shared limitation · High"| c9
  c5 -.-|"Follow-up opportunity · Medium"| c10
  c24 -.->|"Method transfer · Medium"| c15
```

| Source paper | Target paper | Relationship | Direction | Confidence |
| --- | --- | --- | --- | --- |
| [2601.02204](2601.02204.md) | [2601.02256](2601.02256.md) | Shared method | Not directional | High |
| [2601.02204](2601.02204.md) | [2601.02358](2601.02358.md) | Shared evaluation | Not directional | High |
| [2601.01739](2601.01739.md) | [2601.02346](2601.02346.md) | Shared evaluation | Not directional | High |
| [2601.01426](2601.01426.md) | [2601.01739](2601.01739.md) | Shared evaluation | Not directional | High |
| [2601.01426](2601.01426.md) | [2601.02346](2601.02346.md) | Shared method | Not directional | High |
| [2512.20578](2512.20578.md) | [2601.02346](2601.02346.md) | Method transfer | Source → target | Medium |
| [2512.20578](2512.20578.md) | [2601.02179](2601.02179.md) | Shared problem | Not directional | High |
| [2601.01046](2601.01046.md) | [2601.02553](2601.02553.md) | Method transfer | Source → target | Medium |
| [2512.24601](2512.24601.md) | [2601.02553](2601.02553.md) | Follow-up opportunity | Not directional | Medium |
| [2512.24138](2512.24138.md) | [2601.02256](2601.02256.md) | Shared limitation | Not directional | High |
| [2601.01425](2601.01425.md) | [2601.02358](2601.02358.md) | Follow-up opportunity | Not directional | Medium |
| [2512.22877](2512.22877.md) | [2601.02356](2601.02356.md) | Method transfer | Source → target | Medium |

## Connections to previously seen papers

_The visual diagram is omitted because this graph is too large or dense for a readable snapshot; every edge remains in the table below._

| New paper | Previously seen paper | First seen by service | Relationship | Technical direction | Confidence |
| --- | --- | --- | --- | --- | --- |
| [2512.24138](2512.24138.md) | 2512.24146 ([Hugging Face](https://huggingface.co/papers/2512.24146) · [arXiv](https://arxiv.org/abs/2512.24146)) | 2026-01-05 | Shared problem | Not directional | High |
| [2601.01426](2601.01426.md) | 2512.24873 ([Hugging Face](https://huggingface.co/papers/2512.24873) · [arXiv](https://arxiv.org/abs/2512.24873)) | 2026-01-01 | Shared method | Not directional | High |
| [2601.01426](2601.01426.md) | 2512.24618 ([Hugging Face](https://huggingface.co/papers/2512.24618) · [arXiv](https://arxiv.org/abs/2512.24618)) | 2026-01-01 | Shared method | Not directional | High |
| [2601.02314](2601.02314.md) | 2601.00830 ([Hugging Face](https://huggingface.co/papers/2601.00830) · [arXiv](https://arxiv.org/abs/2601.00830)) | 2026-01-05 | Complementary | Not directional | High |
| [2601.02553](2601.02553.md) | 2512.23959 ([Hugging Face](https://huggingface.co/papers/2512.23959) · [arXiv](https://arxiv.org/abs/2512.23959)) | 2026-01-02 | Shared method | Not directional | High |
| [2512.24601](2512.24601.md) | 2512.23959 ([Hugging Face](https://huggingface.co/papers/2512.23959) · [arXiv](https://arxiv.org/abs/2512.23959)) | 2026-01-02 | Shared problem | Not directional | High |
| [2601.02358](2601.02358.md) | 2512.22905 ([Hugging Face](https://huggingface.co/papers/2512.22905) · [arXiv](https://arxiv.org/abs/2512.22905)) | 2026-01-01 | Shared method | Not directional | High |
| [2601.00501](2601.00501.md) | 2512.24271 ([Hugging Face](https://huggingface.co/papers/2512.24271) · [arXiv](https://arxiv.org/abs/2512.24271)) | 2026-01-05 | Complementary | Not directional | Medium |
| [2512.20578](2512.20578.md) | 2512.23988 ([Hugging Face](https://huggingface.co/papers/2512.23988) · [arXiv](https://arxiv.org/abs/2512.23988)) | 2026-01-01 | Follow-up opportunity | Not directional | Medium |
| [2601.02267](2601.02267.md) | 2512.25073 ([Hugging Face](https://huggingface.co/papers/2512.25073) · [arXiv](https://arxiv.org/abs/2512.25073)) | 2026-01-01 | Shared method | Not directional | High |
| [2601.02356](2601.02356.md) | 2512.24165 ([Hugging Face](https://huggingface.co/papers/2512.24165) · [arXiv](https://arxiv.org/abs/2512.24165)) | 2026-01-02 | Shared method | Not directional | High |
| [2601.02346](2601.02346.md) | 2512.22955 ([Hugging Face](https://huggingface.co/papers/2512.22955) · [arXiv](https://arxiv.org/abs/2512.22955)) | 2026-01-05 | Shared evaluation | Not directional | Medium |

## Current paper key

| Paper | Analysis |
| --- | --- |
| 2512.24601 — Recursive Language Models | [Read analysis](2512.24601.md) |
| 2601.01739 — K-EXAONE Technical Report | [Read analysis](2601.01739.md) |
| 2512.20578 — Can LLMs Predict Their Own Failures? Self-Awareness via Internal Circuits | [Read analysis](2512.20578.md) |
| 2601.02204 — NextFlow: Unified Sequential Modeling Activates Multimodal Understanding and Generation | [Read analysis](2601.02204.md) |
| 2601.01425 — DreamID-V:Bridging the Image-to-Video Gap for High-Fidelity Face Swapping via Diffusion Transformer | [Read analysis](2601.01425.md) |
| 2601.02553 — SimpleMem: Efficient Lifelong Memory for LLM Agents | [Read analysis](2601.02553.md) |
| 2601.02256 — VAR RL Done Right: Tackling Asynchronous Policy Conflicts in Visual Autoregressive Generation | [Read analysis](2601.02256.md) |
| 2601.02281 — InfiniteVGGT: Visual Geometry Grounded Transformer for Endless Streams | [Read analysis](2601.02281.md) |
| 2512.24138 — GARDO: Reinforcing Diffusion Models without Reward Hacking | [Read analysis](2512.24138.md) |
| 2601.02358 — VINO: A Unified Visual Generator with Interleaved OmniModal Context | [Read analysis](2601.02358.md) |
| 2601.02346 — Falcon-H1R: Pushing the Reasoning Frontiers with a Hybrid Model for Efficient Test-Time Scaling | [Read analysis](2601.02346.md) |
| 2601.01426 — SWE-Lego: Pushing the Limits of Supervised Fine-tuning for Software Issue Resolving | [Read analysis](2601.01426.md) |
| 2601.01576 — OpenNovelty: An LLM-powered Agentic System for Verifiable Scholarly Novelty Assessment | [Read analysis](2601.01576.md) |
| 2601.02179 — Confidence Estimation for LLMs in Multi-turn Interactions | [Read analysis](2601.02179.md) |
| 2601.02356 — Talk2Move: Reinforcement Learning for Text-Instructed Object-Level Geometric Transformation in Scenes | [Read analysis](2601.02356.md) |
| 2601.01046 — KV-Embedding: Training-free Text Embedding via Internal KV Re-routing in Decoder-only LLMs | [Read analysis](2601.01046.md) |
| 2601.01836 — COMPASS: A Framework for Evaluating Organization-Specific Policy Alignment in LLMs | [Read analysis](2601.01836.md) |
| 2601.00501 — CPPO: Contrastive Perception for Vision Language Policy Optimization | [Read analysis](2601.00501.md) |
| 2601.02267 — DiffProxy: Multi-View Human Mesh Recovery via Diffusion-Generated Dense Proxies | [Read analysis](2601.02267.md) |
| 2512.23035 — Toward Stable Semi-Supervised Remote Sensing Segmentation via Co-Guidance and Co-Fusion | [Read analysis](2512.23035.md) |
| 2601.02315 — Prithvi-Complimentary Adaptive Fusion Encoder (CAFE): unlocking full-potential for flood inundation mapping | [Read analysis](2601.02315.md) |
| 2512.21472 — IMA++: ISIC Archive Multi-Annotator Dermoscopic Skin Lesion Segmentation Dataset | [Read analysis](2512.21472.md) |
| 2601.00863 — Selective Imperfection as a Generative Framework for Analysis, Creativity and Discovery | [Read analysis](2601.00863.md) |
| 2512.22877 — M-ErasureBench: A Comprehensive Multimodal Evaluation Benchmark for Concept Erasure in Diffusion Models | [Read analysis](2512.22877.md) |
| 2601.02314 — Project Ariadne: A Structural Causal Framework for Auditing Faithfulness in LLM Agents | [Read analysis](2601.02314.md) |

## Current papers without a published edge

- [2601.02281](2601.02281.md)
- [2601.01576](2601.01576.md)
- [2601.01836](2601.01836.md)
- [2512.23035](2512.23035.md)
- [2601.02315](2601.02315.md)
- [2512.21472](2512.21472.md)
- [2601.00863](2601.00863.md)

---

[Support these research summaries on Buy Me a Coffee](https://buymeacoffee.com/vollero)
