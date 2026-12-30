# Paper relationship graph — 2026-12-29

> [← Daily summary](../2026-12-29.md)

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
  c1["2612.44721"]
  c2["2612.45408"]
  c3["2612.45387"]
  c4["2612.42213"]
  c7["2612.42665"]
  c11["2612.41890"]
  c12["2612.44265"]
  c13["2612.44397"]
  c17["2612.44439"]
  c19["2612.44391"]
  c20["2612.45296"]
  c21["2612.45079"]
  c22["2612.42338"]
  c24["2612.44020"]
  c32["2612.42984"]
  c33["2612.37636"]
  c35["2612.42892"]
  c36["2612.44197"]
  c1 ---|"Shared evaluation · High"| c11
  c1 ---|"Shared method · High"| c21
  c1 ---|"Shared problem · High"| c20
  c7 ---|"Shared method · High"| c33
  c24 ---|"Shared method · High"| c33
  c22 ---|"Shared method · High"| c24
  c3 ---|"Shared evaluation · High"| c22
  c12 ---|"Shared method · High"| c35
  c17 -.->|"Method transfer · Medium"| c35
  c13 ---|"Shared problem · High"| c32
  c19 ---|"Shared method · High"| c36
  c2 -.-|"Follow-up opportunity · Medium"| c4
```

| Source paper | Target paper | Relationship | Direction | Confidence |
| --- | --- | --- | --- | --- |
| [2612.41890](2612.41890.md) | [2612.44721](2612.44721.md) | Shared evaluation | Not directional | High |
| [2612.44721](2612.44721.md) | [2612.45079](2612.45079.md) | Shared method | Not directional | High |
| [2612.44721](2612.44721.md) | [2612.45296](2612.45296.md) | Shared problem | Not directional | High |
| [2612.37636](2612.37636.md) | [2612.42665](2612.42665.md) | Shared method | Not directional | High |
| [2612.37636](2612.37636.md) | [2612.44020](2612.44020.md) | Shared method | Not directional | High |
| [2612.42338](2612.42338.md) | [2612.44020](2612.44020.md) | Shared method | Not directional | High |
| [2612.42338](2612.42338.md) | [2612.45387](2612.45387.md) | Shared evaluation | Not directional | High |
| [2612.42892](2612.42892.md) | [2612.44265](2612.44265.md) | Shared method | Not directional | High |
| [2612.44439](2612.44439.md) | [2612.42892](2612.42892.md) | Method transfer | Source → target | Medium |
| [2612.42984](2612.42984.md) | [2612.44397](2612.44397.md) | Shared problem | Not directional | High |
| [2612.44197](2612.44197.md) | [2612.44391](2612.44391.md) | Shared method | Not directional | High |
| [2612.42213](2612.42213.md) | [2612.45408](2612.45408.md) | Follow-up opportunity | Not directional | Medium |

## Connections to previously seen papers

_The visual diagram is omitted because this graph is too large or dense for a readable snapshot; every edge remains in the table below._

| New paper | Previously seen paper | First seen by service | Relationship | Technical direction | Confidence |
| --- | --- | --- | --- | --- | --- |
| [2612.27445](2612.27445.md) | 2611.39249 ([Hugging Face](https://huggingface.co/papers/2611.39249) · [arXiv](https://arxiv.org/abs/2611.39249)) | 2026-12-07 | Shared problem | Not directional | High |
| [2612.41890](2612.41890.md) | 2612.14829 ([Hugging Face](https://huggingface.co/papers/2612.14829) · [arXiv](https://arxiv.org/abs/2612.14829)) | 2026-12-14 | Shared problem | Not directional | High |
| [2612.41976](2612.41976.md) | 2612.04357 ([Hugging Face](https://huggingface.co/papers/2612.04357) · [arXiv](https://arxiv.org/abs/2612.04357)) | 2026-12-04 | Shared evaluation | Not directional | High |
| [2612.42338](2612.42338.md) | 2612.40964 ([Hugging Face](https://huggingface.co/papers/2612.40964) · [arXiv](https://arxiv.org/abs/2612.40964)) | 2026-12-25 | Shared method | Not directional | High |
| [2612.42892](2612.42892.md) | 2612.40471 ([Hugging Face](https://huggingface.co/papers/2612.40471) · [arXiv](https://arxiv.org/abs/2612.40471)) | 2026-12-28 | Shared method | Not directional | High |
| [2612.42984](2612.42984.md) | 2612.28290 ([Hugging Face](https://huggingface.co/papers/2612.28290) · [arXiv](https://arxiv.org/abs/2612.28290)) | 2026-12-18 | Shared problem | Not directional | High |
| [2612.44332](2612.44332.md) | 2612.03065 ([Hugging Face](https://huggingface.co/papers/2612.03065) · [arXiv](https://arxiv.org/abs/2612.03065)) | 2026-12-03 | Shared evaluation | Not directional | High |
| [2612.44397](2612.44397.md) | 2612.03907 ([Hugging Face](https://huggingface.co/papers/2612.03907) · [arXiv](https://arxiv.org/abs/2612.03907)) | 2026-12-04 | Shared method | Not directional | High |
| [2612.44721](2612.44721.md) | 2612.35593 ([Hugging Face](https://huggingface.co/papers/2612.35593) · [arXiv](https://arxiv.org/abs/2612.35593)) | 2026-12-23 | Follow-up opportunity | Not directional | High |
| [2612.45296](2612.45296.md) | 2612.21921 ([Hugging Face](https://huggingface.co/papers/2612.21921) · [arXiv](https://arxiv.org/abs/2612.21921)) | 2026-12-16 | Shared problem | Not directional | High |
| [2612.45387](2612.45387.md) | 2612.21728 ([Hugging Face](https://huggingface.co/papers/2612.21728) · [arXiv](https://arxiv.org/abs/2612.21728)) | 2026-12-15 | Follow-up opportunity | Not directional | High |
| [2612.45408](2612.45408.md) | 2612.22951 ([Hugging Face](https://huggingface.co/papers/2612.22951) · [arXiv](https://arxiv.org/abs/2612.22951)) | 2026-12-16 | Shared method | Not directional | High |

## Current paper key

| Paper | Analysis |
| --- | --- |
| 2612.44721 — LLaDA3.0-Live: Listening, Speaking, and Delegating in Real-Time Full Duplex | [Read analysis](2612.44721.md) |
| 2612.45408 — GWM-Elysium-v1: Towards Agent-Driven World Models for Real-Time Omni Streaming Interaction | [Read analysis](2612.45408.md) |
| 2612.45387 — Look Ahead Together, Act Locally: Learning a Shared Predictive Brain for Multi-Robot Manipulation | [Read analysis](2612.45387.md) |
| 2612.42213 — TerraWeld: Persistent 3D Worlds from Imperfect Generated Views | [Read analysis](2612.42213.md) |
| 2612.41976 — Real-Time Computer Use Agents with Asymmetric Self-Play | [Read analysis](2612.41976.md) |
| 2612.45136 — Code2Pref: Visual Code as an Interface for Constructing Multimodal Preference | [Read analysis](2612.45136.md) |
| 2612.42665 — FileMem: Remembering Personal Files at the Right Level of Detail | [Read analysis](2612.42665.md) |
| 2612.31986 — Learning Transferable Interaction Capabilities in Omni-modal LLMs | [Read analysis](2612.31986.md) |
| 2612.44332 — C2A-Kernel-Bench: Benchmarking Continuous Kernel Evolution for CUDA-to-Ascend Migration | [Read analysis](2612.44332.md) |
| 2612.44940 — Can Image Models Animate on Cue? A Benchmark and Agentic Workflow for GIF Generation | [Read analysis](2612.44940.md) |
| 2612.41890 — Chronicle: A Unified Data, Post-Training, and Evaluation Framework for Real-Time Dual-Brain Voice Agents | [Read analysis](2612.41890.md) |
| 2612.44265 — Gamma-Zero (γ\_0): A Coarse-to-Fine World-Action Model for Humanoid Loco-Manipulation | [Read analysis](2612.44265.md) |
| 2612.44397 — ReDAPT: Recurrent Depth Adaptation for Large Reasoning Models | [Read analysis](2612.44397.md) |
| 2612.37771 — Decision Assistants | [Read analysis](2612.37771.md) |
| 2612.27445 — Improving Generalist Policies via Contrastive Flow at Test-Time | [Read analysis](2612.27445.md) |
| 2612.32309 — Semantic dynamics of LLM agent populations as an early warning of hidden cooperation | [Read analysis](2612.32309.md) |
| 2612.44439 — Crumble: Large-Scale Pretraining for Human-Object Interaction Reconstruction | [Read analysis](2612.44439.md) |
| 2612.42483 — Team Agents for Multi-User Collaboration: Coordination Mechanisms and Governance | [Read analysis](2612.42483.md) |
| 2612.44391 — Codar-DNA-Bench: systematic evaluation of DNA language models on homologous and repetitive regions of the human genome | [Read analysis](2612.44391.md) |
| 2612.45296 — OMNIVIA Technical Report | [Read analysis](2612.45296.md) |
| 2612.45079 — LEND: Ultra-Long-Context Speculative Decoding Needs Only One Reader | [Read analysis](2612.45079.md) |
| 2612.42338 — Code2World2Action: Code-Guided World Action Models | [Read analysis](2612.42338.md) |
| 2612.41896 — Position Without Positional Embeddings: A Directional Mechanism in NoPE Transformers | [Read analysis](2612.41896.md) |
| 2612.44020 — Sim-to-Real Distillation and Adapter Scaling for Autonomous Laboratory Agents | [Read analysis](2612.44020.md) |
| 2612.44071 — TouchOrPose: Auditing Whether Vision-to-Touch Models See Force or Only Hand Pose | [Read analysis](2612.44071.md) |
| 2612.38874 — Unsupervised Joint Segmentation and Decipherment of Substitution Ciphers | [Read analysis](2612.38874.md) |
| 2612.44518 — CodeWM-RL: Training a Small Language Model to Write Executable World Models from Verifier Feedback | [Read analysis](2612.44518.md) |
| 2612.45090 — WeTrain: Decoupling an Agent-Native Training Control Plane from Heterogeneous Execution Engines | [Read analysis](2612.45090.md) |
| 2612.45073 — Should Chinese Open-Weight Language Models Be Trusted in Production? A Controlled Comparison of Five Chinese and Five US Models | [Read analysis](2612.45073.md) |
| 2612.21216 — Covert Attenuation and Trainable Persistence of Antagonistic Behavior in LLMs | [Read analysis](2612.21216.md) |
| 2612.31372 — Social Robots and Loneliness: A Meta-Analysis | [Read analysis](2612.31372.md) |
| 2612.42984 — LiveOPD: Advantage Freshness Governs Stability in Asynchronous On-Policy Distillation | [Read analysis](2612.42984.md) |
| 2612.37636 — Trust, but Countersign: Building the Laboratory Around Pathology Agents | [Read analysis](2612.37636.md) |
| 2612.41484 — DEYES: Denoise Everything You Ever Saw: Pretrained Visual Priors for Spatiotemporal Monte Carlo Denoising | [Read analysis](2612.41484.md) |
| 2612.42892 — HOIDirector: Unified Co-Generation of Motion and Videos for Hand-Object Interaction | [Read analysis](2612.42892.md) |
| 2612.44197 — Contextual Person Search with Extended Identity | [Read analysis](2612.44197.md) |

## Current papers without a published edge

- [2612.45136](2612.45136.md)
- [2612.31986](2612.31986.md)
- [2612.44940](2612.44940.md)
- [2612.37771](2612.37771.md)
- [2612.32309](2612.32309.md)
- [2612.42483](2612.42483.md)
- [2612.41896](2612.41896.md)
- [2612.44071](2612.44071.md)
- [2612.38874](2612.38874.md)
- [2612.44518](2612.44518.md)
- [2612.45090](2612.45090.md)
- [2612.45073](2612.45073.md)
- [2612.21216](2612.21216.md)
- [2612.31372](2612.31372.md)
- [2612.41484](2612.41484.md)

---

[Support these research summaries on Buy Me a Coffee](https://buymeacoffee.com/vollero)
