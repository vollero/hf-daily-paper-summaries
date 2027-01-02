# Paper relationship graph — 2027-01-01

> [← Daily summary](../2027-01-01.md)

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
  c1["2612.39189"]
  c2["2612.51192"]
  c3["2612.49973"]
  c4["2612.44359"]
  c5["2612.48539"]
  c6["2612.47935"]
  c8["2612.48314"]
  c9["2612.51119"]
  c11["2612.47348"]
  c15["2612.50249"]
  c16["2609.37656"]
  c17["2612.49288"]
  c18["2612.48018"]
  c19["2612.49350"]
  c20["2612.36489"]
  c9 ---|"Shared method · High"| c20
  c1 ---|"Shared method · High"| c6
  c11 ---|"Shared problem · High"| c18
  c16 ---|"Shared method · High"| c18
  c5 ---|"Shared method · High"| c8
  c17 -.->|"Enabling dependency · Medium"| c5
  c15 ---|"Shared method · High"| c17
  c15 ---|"Shared problem · High"| c19
  c3 -.-|"Shared problem · Medium"| c4
  c1 -.->|"Method transfer · Medium"| c4
  c2 -.->|"Method transfer · Medium"| c6
  c2 -.->|"Method transfer · Medium"| c17
```

| Source paper | Target paper | Relationship | Direction | Confidence |
| --- | --- | --- | --- | --- |
| [2612.36489](2612.36489.md) | [2612.51119](2612.51119.md) | Shared method | Not directional | High |
| [2612.39189](2612.39189.md) | [2612.47935](2612.47935.md) | Shared method | Not directional | High |
| [2612.47348](2612.47348.md) | [2612.48018](2612.48018.md) | Shared problem | Not directional | High |
| [2609.37656](2609.37656.md) | [2612.48018](2612.48018.md) | Shared method | Not directional | High |
| [2612.48314](2612.48314.md) | [2612.48539](2612.48539.md) | Shared method | Not directional | High |
| [2612.49288](2612.49288.md) | [2612.48539](2612.48539.md) | Enabling dependency | Source → target | Medium |
| [2612.49288](2612.49288.md) | [2612.50249](2612.50249.md) | Shared method | Not directional | High |
| [2612.49350](2612.49350.md) | [2612.50249](2612.50249.md) | Shared problem | Not directional | High |
| [2612.44359](2612.44359.md) | [2612.49973](2612.49973.md) | Shared problem | Not directional | Medium |
| [2612.39189](2612.39189.md) | [2612.44359](2612.44359.md) | Method transfer | Source → target | Medium |
| [2612.51192](2612.51192.md) | [2612.47935](2612.47935.md) | Method transfer | Source → target | Medium |
| [2612.51192](2612.51192.md) | [2612.49288](2612.49288.md) | Method transfer | Source → target | Medium |

## Connections to previously seen papers

_The visual diagram is omitted because this graph is too large or dense for a readable snapshot; every edge remains in the table below._

| New paper | Previously seen paper | First seen by service | Relationship | Technical direction | Confidence |
| --- | --- | --- | --- | --- | --- |
| [2609.37656](2609.37656.md) | 2611.40308 ([Hugging Face](https://huggingface.co/papers/2611.40308) · [arXiv](https://arxiv.org/abs/2611.40308)) | 2026-12-04 | Method transfer | New → previous | High |
| [2612.36489](2612.36489.md) | 2612.11007 ([Hugging Face](https://huggingface.co/papers/2612.11007) · [arXiv](https://arxiv.org/abs/2612.11007)) | 2026-12-08 | Method transfer | New → previous | High |
| [2612.39189](2612.39189.md) | 2612.17072 ([Hugging Face](https://huggingface.co/papers/2612.17072) · [arXiv](https://arxiv.org/abs/2612.17072)) | 2026-12-14 | Shared method | Not directional | High |
| [2612.44359](2612.44359.md) | 2612.33947 ([Hugging Face](https://huggingface.co/papers/2612.33947) · [arXiv](https://arxiv.org/abs/2612.33947)) | 2026-12-22 | Shared evaluation | Not directional | High |
| [2612.47935](2612.47935.md) | 2612.19034 ([Hugging Face](https://huggingface.co/papers/2612.19034) · [arXiv](https://arxiv.org/abs/2612.19034)) | 2026-12-17 | Shared method | Not directional | High |
| [2612.47935](2612.47935.md) | 2612.15277 ([Hugging Face](https://huggingface.co/papers/2612.15277) · [arXiv](https://arxiv.org/abs/2612.15277)) | 2026-12-11 | Shared problem | Not directional | High |
| [2612.48018](2612.48018.md) | 2612.24625 ([Hugging Face](https://huggingface.co/papers/2612.24625) · [arXiv](https://arxiv.org/abs/2612.24625)) | 2026-12-16 | Complementary | Not directional | High |
| [2612.48314](2612.48314.md) | 2612.15631 ([Hugging Face](https://huggingface.co/papers/2612.15631) · [arXiv](https://arxiv.org/abs/2612.15631)) | 2026-12-11 | Shared method | Not directional | High |
| [2612.48539](2612.48539.md) | 2612.00957 ([Hugging Face](https://huggingface.co/papers/2612.00957) · [arXiv](https://arxiv.org/abs/2612.00957)) | 2026-12-08 | Follow-up opportunity | Not directional | High |
| [2612.49296](2612.49296.md) | 2612.13428 ([Hugging Face](https://huggingface.co/papers/2612.13428) · [arXiv](https://arxiv.org/abs/2612.13428)) | 2026-12-09 | Shared evaluation | Not directional | High |
| [2612.49296](2612.49296.md) | 2612.27215 ([Hugging Face](https://huggingface.co/papers/2612.27215) · [arXiv](https://arxiv.org/abs/2612.27215)) | 2026-12-17 | Complementary | Not directional | High |
| [2612.51119](2612.51119.md) | 2612.48633 ([Hugging Face](https://huggingface.co/papers/2612.48633) · [arXiv](https://arxiv.org/abs/2612.48633)) | 2026-12-31 | Shared method | Not directional | High |

## Current paper key

| Paper | Analysis |
| --- | --- |
| 2612.39189 — MetaEnv: Learning to Build an Agent-Native World | [Read analysis](2612.39189.md) |
| 2612.51192 — DreamOne: Video-Only Dreaming Enables Self-Improving Unified World-Action Models | [Read analysis](2612.51192.md) |
| 2612.49973 — ABForge: Advancing Experimental Reasoning in LLMs from Verification Targets to Controlled Ablation Design | [Read analysis](2612.49973.md) |
| 2612.44359 — webProgramBench: Can Coding Agents Reconstruct Live Applications from Scratch via Black-Box Interaction? | [Read analysis](2612.44359.md) |
| 2612.48539 — ReconViaGen-Agent: Enhancing Open-Weight VLMs for Editable Scene Reconstruction | [Read analysis](2612.48539.md) |
| 2612.47935 — Reflex-RUA: Fast and Cost-Effective Robot Use Agents via Co-Evolved Wrappers and Mixture-of-Policies | [Read analysis](2612.47935.md) |
| 2612.49296 — Dropout Forcing: Unbiased Historical Regularization for Minute-Scale Video Generation | [Read analysis](2612.49296.md) |
| 2612.48314 — Compiling Omni-Modality via Unified Programmatic Representation | [Read analysis](2612.48314.md) |
| 2612.51119 — It Takes Two: Learning from Replayed Robot Failures via Proactive and Reactive Takeovers | [Read analysis](2612.51119.md) |
| 2612.47860 — HiBlock: Learning Hierarchical Block-Size Policy for Cross-Domain Generalisation in Diffusion Large Language Models | [Read analysis](2612.47860.md) |
| 2612.47348 — CausalMix: Benchmarking Hybrid Causal Discovery with Language Models | [Read analysis](2612.47348.md) |
| 2612.43762 — In Search of Lost Consistency in Dataset Distillation | [Read analysis](2612.43762.md) |
| 2612.51060 — ARM-FAT: Adaptive veRtex Mixup Federated Adversarial Training Against Adversarial Attacks | [Read analysis](2612.51060.md) |
| 2612.49429 — Serbian Parliament 2013-2022: 2,150.7 Hours of Speech with the Time of Every Word and Every Letter | [Read analysis](2612.49429.md) |
| 2612.50249 — The Return of Classical Operators: Medical Image Segmentation in the LLM Era | [Read analysis](2612.50249.md) |
| 2609.37656 — Tracing the Evidence: Faithful Token Attribution Through Vision-Language Reasoning | [Read analysis](2609.37656.md) |
| 2612.49288 — MatDuet: Agentic Procedural Material Extraction from Generative Video Models | [Read analysis](2612.49288.md) |
| 2612.48018 — Remembering Can Cause Forgetting, and Should: Retrieval-Induced Inhibition Against Proactive Interference in LLMs | [Read analysis](2612.48018.md) |
| 2612.49350 — PAVE: Paired Asymmetric Views for Efficient and Unified Medical Image Representation Learning | [Read analysis](2612.49350.md) |
| 2612.36489 — Successful, but Lucky: Policy-Free Physical Health Checks and Repair for Robot Demonstrations | [Read analysis](2612.36489.md) |
| 2612.41929 — ACGaussian: Atlas-Compressed Object Semantics for 3D Gaussian Splatting | [Read analysis](2612.41929.md) |

## Current papers without a published edge

- [2612.47860](2612.47860.md)
- [2612.43762](2612.43762.md)
- [2612.51060](2612.51060.md)
- [2612.49429](2612.49429.md)
- [2612.41929](2612.41929.md)

---

[Support these research summaries on Buy Me a Coffee](https://buymeacoffee.com/vollero)
