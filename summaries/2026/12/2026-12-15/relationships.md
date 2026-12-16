# Paper relationship graph — 2026-12-15

> [← Daily summary](../2026-12-15.md)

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
  c4["2612.21487"]
  c5["2612.21728"]
  c7["2612.22396"]
  c9["2612.22942"]
  c10["2612.20551"]
  c15["2612.17324"]
  c16["2612.20174"]
  c18["2612.20721"]
  c19["2612.21946"]
  c20["2612.20776"]
  c21["2612.06439"]
  c23["2612.22658"]
  c24["2612.19976"]
  c32["2612.19892"]
  c33["2612.04027"]
  c37["2612.22746"]
  c39["2612.19911"]
  c41["2612.20369"]
  c44["2612.17933"]
  c46["2612.16641"]
  c19 ---|"Shared method · High"| c41
  c9 ---|"Shared method · High"| c23
  c5 ---|"Shared method · High"| c37
  c16 ---|"Shared method · High"| c20
  c4 ---|"Shared method · High"| c44
  c10 ---|"Shared method · High"| c44
  c24 ---|"Shared problem · High"| c33
  c21 ---|"Shared evaluation · High"| c46
  c7 ---|"Shared method · High"| c15
  c5 ---|"Shared evaluation · High"| c32
  c24 ---|"Shared problem · High"| c39
  c18 -.->|"Enabling dependency · Medium"| c20
```

| Source paper | Target paper | Relationship | Direction | Confidence |
| --- | --- | --- | --- | --- |
| [2612.20369](2612.20369.md) | [2612.21946](2612.21946.md) | Shared method | Not directional | High |
| [2612.22658](2612.22658.md) | [2612.22942](2612.22942.md) | Shared method | Not directional | High |
| [2612.21728](2612.21728.md) | [2612.22746](2612.22746.md) | Shared method | Not directional | High |
| [2612.20174](2612.20174.md) | [2612.20776](2612.20776.md) | Shared method | Not directional | High |
| [2612.17933](2612.17933.md) | [2612.21487](2612.21487.md) | Shared method | Not directional | High |
| [2612.17933](2612.17933.md) | [2612.20551](2612.20551.md) | Shared method | Not directional | High |
| [2612.04027](2612.04027.md) | [2612.19976](2612.19976.md) | Shared problem | Not directional | High |
| [2612.06439](2612.06439.md) | [2612.16641](2612.16641.md) | Shared evaluation | Not directional | High |
| [2612.17324](2612.17324.md) | [2612.22396](2612.22396.md) | Shared method | Not directional | High |
| [2612.19892](2612.19892.md) | [2612.21728](2612.21728.md) | Shared evaluation | Not directional | High |
| [2612.19911](2612.19911.md) | [2612.19976](2612.19976.md) | Shared problem | Not directional | High |
| [2612.20721](2612.20721.md) | [2612.20776](2612.20776.md) | Enabling dependency | Source → target | Medium |

## Connections to previously seen papers

_The visual diagram is omitted because this graph is too large or dense for a readable snapshot; every edge remains in the table below._

| New paper | Previously seen paper | First seen by service | Relationship | Technical direction | Confidence |
| --- | --- | --- | --- | --- | --- |
| [2612.20507](2612.20507.md) | 2612.15467 ([Hugging Face](https://huggingface.co/papers/2612.15467) · [arXiv](https://arxiv.org/abs/2612.15467)) | 2026-12-10 | Shared method | Not directional | High |
| [2612.19038](2612.19038.md) | 2612.11709 ([Hugging Face](https://huggingface.co/papers/2612.11709) · [arXiv](https://arxiv.org/abs/2612.11709)) | 2026-12-08 | Shared problem | Not directional | High |
| [2612.20074](2612.20074.md) | 2611.33915 ([Hugging Face](https://huggingface.co/papers/2611.33915) · [arXiv](https://arxiv.org/abs/2611.33915)) | 2026-11-26 | Shared problem | Not directional | High |
| [2612.17324](2612.17324.md) | 2611.31098 ([Hugging Face](https://huggingface.co/papers/2611.31098) · [arXiv](https://arxiv.org/abs/2611.31098)) | 2026-12-01 | Shared method | Not directional | High |
| [2612.22746](2612.22746.md) | 2611.35081 ([Hugging Face](https://huggingface.co/papers/2611.35081) · [arXiv](https://arxiv.org/abs/2611.35081)) | 2026-11-30 | Shared method | Not directional | High |
| [2612.22942](2612.22942.md) | 2611.23143 ([Hugging Face](https://huggingface.co/papers/2611.23143) · [arXiv](https://arxiv.org/abs/2611.23143)) | 2026-11-18 | Shared method | Not directional | High |
| [2612.20369](2612.20369.md) | 2611.26408 ([Hugging Face](https://huggingface.co/papers/2611.26408) · [arXiv](https://arxiv.org/abs/2611.26408)) | 2026-11-20 | Shared problem | Not directional | High |
| [2612.18291](2612.18291.md) | 2611.37942 ([Hugging Face](https://huggingface.co/papers/2611.37942) · [arXiv](https://arxiv.org/abs/2611.37942)) | 2026-11-30 | Shared problem | Not directional | High |
| [2612.20156](2612.20156.md) | 2611.20254 ([Hugging Face](https://huggingface.co/papers/2611.20254) · [arXiv](https://arxiv.org/abs/2611.20254)) | 2026-11-17 | Shared method | Not directional | High |
| [2612.20174](2612.20174.md) | 2611.35928 ([Hugging Face](https://huggingface.co/papers/2611.35928) · [arXiv](https://arxiv.org/abs/2611.35928)) | 2026-12-03 | Complementary | Not directional | High |
| [2612.22396](2612.22396.md) | 2611.35375 ([Hugging Face](https://huggingface.co/papers/2611.35375) · [arXiv](https://arxiv.org/abs/2611.35375)) | 2026-11-30 | Shared method | Not directional | High |
| [2612.18501](2612.18501.md) | 2612.03329 ([Hugging Face](https://huggingface.co/papers/2612.03329) · [arXiv](https://arxiv.org/abs/2612.03329)) | 2026-12-03 | Shared evaluation | Not directional | High |

## Current paper key

| Paper | Analysis |
| --- | --- |
| 2612.18501 — OpenPhysics-Bench: Measuring Autonomous AI Research at the Frontier of Physics | [Read analysis](2612.18501.md) |
| 2612.20313 — NexTron: Next-Generation Training Engine for Frontier Models | [Read analysis](2612.20313.md) |
| 2612.19038 — ArcheOne-3D: Grounding Any 3D Object in the Wild | [Read analysis](2612.19038.md) |
| 2612.21487 — Thanks for Failing: Better Test-Time Search from Wrong Attempts | [Read analysis](2612.21487.md) |
| 2612.21728 — AuxGeoWAM: Auxiliary Geometry Denoising for World Action Models | [Read analysis](2612.21728.md) |
| 2612.19433 — OpenOCRv2 Technical Report: Towards the 2.0 Era of Open-Source General OCR Systems | [Read analysis](2612.19433.md) |
| 2612.22396 — HiDream Video: Advancing Physical and Causal Intelligence from Native Generation to Agentic, Programmable, and Interactive Worlds | [Read analysis](2612.22396.md) |
| 2612.18082 — CAMEL Framework: A Comprehensive Framework for Scaling Agent Systems and Applications | [Read analysis](2612.18082.md) |
| 2612.22942 — Track Action Model: Repurposing a 3D Point Tracker as a Generalizable Manipulation Policy | [Read analysis](2612.22942.md) |
| 2612.20551 — SENS: Self-Evolving LLM via OPD for Needs-Driven Synthesis | [Read analysis](2612.20551.md) |
| 2612.18192 — CoGrow: Agentic Co-Evolution for Mastering Long-Horizon Tasks | [Read analysis](2612.18192.md) |
| 2612.16507 — Cheap to Adapt, Easy to Attack: Shared Adversarial Vulnerabilities Across Typed Decision Models | [Read analysis](2612.16507.md) |
| 2612.18693 — LiveSpace: Online Spatial Memory and Real-Time Reasoning for Streaming Spatial Intelligence | [Read analysis](2612.18693.md) |
| 2612.21970 — ArtRL: Adaptively Rewriting Tasks Online for Agentic RL | [Read analysis](2612.21970.md) |
| 2612.17324 — PhysHow: Grounding Procedural Knowledge into Physical Experience | [Read analysis](2612.17324.md) |
| 2612.20174 — MTVEdit-Bench: Benchmarking Editability and Audio-Visual Quality in Multi-Turn Video Editing | [Read analysis](2612.20174.md) |
| 2612.20507 — LoopServe: Efficient Serving of Looped Language Models at Loop-Step Granularity | [Read analysis](2612.20507.md) |
| 2612.20721 — BiSeek: Repurposing Generative Video--Language Models for Fine-Grained Perception | [Read analysis](2612.20721.md) |
| 2612.21946 — SWE-Quant: Benchmarking Coding Agents on Real-World Quantitative Finance Tasks | [Read analysis](2612.21946.md) |
| 2612.20776 — EraseAnything: A Unified Video Eraser for Objects and Overlays | [Read analysis](2612.20776.md) |
| 2612.06439 — Flux Learns to Write | [Read analysis](2612.06439.md) |
| 2612.21234 — PreMortem: Predicting the Payoff of Agentic Code Changes | [Read analysis](2612.21234.md) |
| 2612.22658 — ScaleMore: Scaling Object Motion Representations for Robotic Manipulation | [Read analysis](2612.22658.md) |
| 2612.19976 — Valen-Decision-1.5 Technical Report | [Read analysis](2612.19976.md) |
| 2612.20074 — Self-Shot In-Context Learning for Robot-Use Agents | [Read analysis](2612.20074.md) |
| 2612.21036 — Dragstrip: Measuring GPU Optimization by Coding Agents as Pass Rates Approach Saturation | [Read analysis](2612.21036.md) |
| 2612.20156 — Irodori-TTS v5 Technical Report | [Read analysis](2612.20156.md) |
| 2612.10446 — Coarse-to-Sparse Diffusion for Efficient Image and Video Generation | [Read analysis](2612.10446.md) |
| 2612.22806 — Operator Language Model: a world model of PDEs with the precision of numerical solvers | [Read analysis](2612.22806.md) |
| 2612.06975 — How Far Can We Compress? On the Limits of KV Caching for Vision-and-Language Navigation | [Read analysis](2612.06975.md) |
| 2607.27955 — SciSchema.org: A Multidisciplinary Collection of Schemas for Structured Scientific Process Descriptions | [Read analysis](2607.27955.md) |
| 2612.19892 — Ego-MINT: Learning Generalist Manipulation Policies from Ego-Centric Human and Robot Data | [Read analysis](2612.19892.md) |
| 2612.04027 — Optio-Audio-Jev: An Open, Truly Unified Interface for Audio Decisions | [Read analysis](2612.04027.md) |
| 2612.20086 — HighSchoolBench: Is Your Multimodal LLM Smarter Than a High Schooler? | [Read analysis](2612.20086.md) |
| 2612.18270 — Continual Facial Deepfake Detection Using Relative Representations | [Read analysis](2612.18270.md) |
| 2612.21727 — Dual Stream Visual Perception for High-Frame-Rate Video Understanding | [Read analysis](2612.21727.md) |
| 2612.22746 — ReWAM: A Unified Framework for Representation-Centric Analysis of World-Action Modeling | [Read analysis](2612.22746.md) |
| 2612.22772 — Direct Text-Driven Humanoid Control as Motion Diffusion | [Read analysis](2612.22772.md) |
| 2612.19911 — CG-DIS: Confidence-Gated Dynamic Inference for Energy-Efficient Large Language Models on Consumer Laptops | [Read analysis](2612.19911.md) |
| 2612.20787 — Normal Is Relative: Time-Series Anomaly Detection as In-Context Comparison | [Read analysis](2612.20787.md) |
| 2612.20369 — MSP: From Weight-Space Programming to Model-Space Programming for Zero-Gradient Repair of Foundation Models | [Read analysis](2612.20369.md) |
| 2612.20272 — Hierarchical Reinforcement Learning with Temporally-extended Latent Action World Models | [Read analysis](2612.20272.md) |
| 2612.04978 — Agent Memory Scaling Laws for Verified Trainium Kernel Generation | [Read analysis](2612.04978.md) |
| 2612.17933 — MinCPSD: Distillation of a Black-Box Model into a Thinking Model with Minimal Contrastive On-Policy Self-Distillation | [Read analysis](2612.17933.md) |
| 2612.18291 — Stochastic Rounding Enables End-to-End Low-Precision Asynchronous RL | [Read analysis](2612.18291.md) |
| 2612.16641 — OT-Steering: Inference-time Scaling and Steering of Diffusion Models Via Optimal Transport | [Read analysis](2612.16641.md) |
| 2612.21959 — Auditing Rank-Based Evaluation with Finite Reference Banks | [Read analysis](2612.21959.md) |
| 2612.19103 — RuqLM: What Scales in a Small Arabic Language Model? Surface Form and Lexical Diversity Saturate, Entity Persistence Scales | [Read analysis](2612.19103.md) |

## Current papers without a published edge

- [2612.20313](2612.20313.md)
- [2612.19433](2612.19433.md)
- [2612.18082](2612.18082.md)
- [2612.18192](2612.18192.md)
- [2612.16507](2612.16507.md)
- [2612.18693](2612.18693.md)
- [2612.21970](2612.21970.md)
- [2612.21234](2612.21234.md)
- [2612.21036](2612.21036.md)
- [2612.10446](2612.10446.md)
- [2612.22806](2612.22806.md)
- [2612.06975](2612.06975.md)
- [2607.27955](2607.27955.md)
- [2612.20086](2612.20086.md)
- [2612.18270](2612.18270.md)
- [2612.21727](2612.21727.md)
- [2612.22772](2612.22772.md)
- [2612.20787](2612.20787.md)
- [2612.20272](2612.20272.md)
- [2612.04978](2612.04978.md)
- [2612.21959](2612.21959.md)
- [2612.19103](2612.19103.md)

---

[Support these research summaries on Buy Me a Coffee](https://buymeacoffee.com/vollero)
