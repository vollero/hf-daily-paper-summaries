# Paper relationship graph — 2026-12-23

> [← Daily summary](../2026-12-23.md)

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
  c8["2612.37602"]
  c10["2612.35112"]
  c13["2612.31345"]
  c16["2612.10888"]
  c19["2612.16076"]
  c21["2612.36522"]
  c22["2612.33075"]
  c25["2612.36781"]
  c27["2612.33171"]
  c31["2612.37754"]
  c32["2612.28209"]
  c34["2612.37697"]
  c37["2612.34425"]
  c38["2612.34255"]
  c39["2612.35528"]
  c41["2612.33016"]
  c43["2612.37373"]
  c47["2612.37124"]
  c48["2612.29375"]
  c53["2612.30616"]
  c19 ---|"Shared method · High"| c37
  c37 ---|"Follow-up opportunity · High"| c47
  c34 ---|"Shared problem · High"| c39
  c25 ---|"Shared method · High"| c31
  c25 ---|"Shared method · High"| c48
  c13 ---|"Shared evaluation · High"| c48
  c16 ---|"Complementary · High"| c38
  c8 ---|"Shared problem · High"| c53
  c41 ---|"Shared method · High"| c43
  c21 ---|"Shared problem · High"| c27
  c32 -->|"Method transfer · High"| c27
  c10 ---|"Shared limitation · High"| c22
```

| Source paper | Target paper | Relationship | Direction | Confidence |
| --- | --- | --- | --- | --- |
| [2612.16076](2612.16076.md) | [2612.34425](2612.34425.md) | Shared method | Not directional | High |
| [2612.34425](2612.34425.md) | [2612.37124](2612.37124.md) | Follow-up opportunity | Not directional | High |
| [2612.35528](2612.35528.md) | [2612.37697](2612.37697.md) | Shared problem | Not directional | High |
| [2612.36781](2612.36781.md) | [2612.37754](2612.37754.md) | Shared method | Not directional | High |
| [2612.29375](2612.29375.md) | [2612.36781](2612.36781.md) | Shared method | Not directional | High |
| [2612.29375](2612.29375.md) | [2612.31345](2612.31345.md) | Shared evaluation | Not directional | High |
| [2612.10888](2612.10888.md) | [2612.34255](2612.34255.md) | Complementary | Not directional | High |
| [2612.30616](2612.30616.md) | [2612.37602](2612.37602.md) | Shared problem | Not directional | High |
| [2612.33016](2612.33016.md) | [2612.37373](2612.37373.md) | Shared method | Not directional | High |
| [2612.33171](2612.33171.md) | [2612.36522](2612.36522.md) | Shared problem | Not directional | High |
| [2612.28209](2612.28209.md) | [2612.33171](2612.33171.md) | Method transfer | Source → target | High |
| [2612.33075](2612.33075.md) | [2612.35112](2612.35112.md) | Shared limitation | Not directional | High |

## Connections to previously seen papers

_The visual diagram is omitted because this graph is too large or dense for a readable snapshot; every edge remains in the table below._

| New paper | Previously seen paper | First seen by service | Relationship | Technical direction | Confidence |
| --- | --- | --- | --- | --- | --- |
| [2612.16076](2612.16076.md) | 2611.37452 ([Hugging Face](https://huggingface.co/papers/2611.37452) · [arXiv](https://arxiv.org/abs/2611.37452)) | 2026-12-01 | Shared method | Not directional | High |
| [2612.35528](2612.35528.md) | 2611.32445 ([Hugging Face](https://huggingface.co/papers/2611.32445) · [arXiv](https://arxiv.org/abs/2611.32445)) | 2026-11-30 | Shared problem | Not directional | High |
| [2612.36522](2612.36522.md) | 2611.34397 ([Hugging Face](https://huggingface.co/papers/2611.34397) · [arXiv](https://arxiv.org/abs/2611.34397)) | 2026-12-08 | Shared method | Not directional | High |
| [2612.34425](2612.34425.md) | 2612.28290 ([Hugging Face](https://huggingface.co/papers/2612.28290) · [arXiv](https://arxiv.org/abs/2612.28290)) | 2026-12-18 | Shared problem | Not directional | High |
| [2612.33075](2612.33075.md) | 2612.18769 ([Hugging Face](https://huggingface.co/papers/2612.18769) · [arXiv](https://arxiv.org/abs/2612.18769)) | 2026-12-14 | Shared evaluation | Not directional | High |
| [2612.34255](2612.34255.md) | 2611.34813 ([Hugging Face](https://huggingface.co/papers/2611.34813) · [arXiv](https://arxiv.org/abs/2611.34813)) | 2026-11-27 | Shared method | Not directional | High |
| [2612.32866](2612.32866.md) | 2612.18291 ([Hugging Face](https://huggingface.co/papers/2612.18291) · [arXiv](https://arxiv.org/abs/2612.18291)) | 2026-12-15 | Shared method | Not directional | High |
| [2612.37516](2612.37516.md) | 2611.34778 ([Hugging Face](https://huggingface.co/papers/2611.34778) · [arXiv](https://arxiv.org/abs/2611.34778)) | 2026-12-04 | Shared evaluation | Not directional | High |
| [2612.31345](2612.31345.md) | 2612.35146 ([Hugging Face](https://huggingface.co/papers/2612.35146) · [arXiv](https://arxiv.org/abs/2612.35146)) | 2026-12-22 | Shared method | Not directional | High |
| [2612.29375](2612.29375.md) | 2612.02077 ([Hugging Face](https://huggingface.co/papers/2612.02077) · [arXiv](https://arxiv.org/abs/2612.02077)) | 2026-12-02 | Method transfer | Previous → new | High |
| [2612.35623](2612.35623.md) | 2611.35509 ([Hugging Face](https://huggingface.co/papers/2611.35509) · [arXiv](https://arxiv.org/abs/2611.35509)) | 2026-12-02 | Shared method | Not directional | High |
| [2612.37522](2612.37522.md) | 2612.24999 ([Hugging Face](https://huggingface.co/papers/2612.24999) · [arXiv](https://arxiv.org/abs/2612.24999)) | 2026-12-16 | Complementary | Not directional | High |

## Current paper key

| Paper | Analysis |
| --- | --- |
| 2612.36899 — WorkX: A Privacy-first and Cost-efficient AI Assistant | [Read analysis](2612.36899.md) |
| 2612.35593 — MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction | [Read analysis](2612.35593.md) |
| 2612.35514 — Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots | [Read analysis](2612.35514.md) |
| 2612.30173 — AstraBrain-Agent: Real-Time Agentic Robotics for Concurrent Human Interaction and Standing Roles | [Read analysis](2612.30173.md) |
| 2612.37744 — Nested-MoE: Learning a Model Family Across Memory Budgets from One Pretrained MoE | [Read analysis](2612.37744.md) |
| 2612.36998 — Looping Can Improve LLM Self-Assessment | [Read analysis](2612.36998.md) |
| 2612.35410 — BeyondDRC: Stress-Testing LLM Agents Against Human Experts in Analog IC Layout | [Read analysis](2612.35410.md) |
| 2612.37602 — AlienLab: Discovering Counterfactual Scientific Laws through Visually Grounded Experimentation | [Read analysis](2612.37602.md) |
| 2612.36271 — RwR: Reconstructing High-Resolution Features without Reconstruction Loss | [Read analysis](2612.36271.md) |
| 2612.35112 — med-e1: Towards Building Action Infrastructure for Medical Agents by Recursive Self-Improvement | [Read analysis](2612.35112.md) |
| 2612.35523 — States Before Pixels: Large-scale Text-to-Video Generation in Representation Space | [Read analysis](2612.35523.md) |
| 2612.37522 — Whole-Body Coordination in Mobile Manipulation: When, How, and to What End? | [Read analysis](2612.37522.md) |
| 2612.31345 — AuroRUA: Training VLMs into Open-Source Robot-Use Agents with Reflective Fine-Tuning | [Read analysis](2612.31345.md) |
| 2612.37737 — VOVR: Effective Vision-Only Video Restoration | [Read analysis](2612.37737.md) |
| 2612.36757 — Scene-to-Scene Translation in 3D with Video Generative Priors | [Read analysis](2612.36757.md) |
| 2612.10888 — ProxyEditor: Learning Task-Agnostic Video Editing via Edit-Local Executable 3D Proxies | [Read analysis](2612.10888.md) |
| 2612.30987 — One Calibration, Many Requests: Amortized Black-Box Multimodal Jailbreaking via Cross-Model Refusal Coordinates | [Read analysis](2612.30987.md) |
| 2612.31265 — Decentralized Agent Swarms: How Do Agents Communicate and Coordinate? | [Read analysis](2612.31265.md) |
| 2612.16076 — Video-CER: Annotation-Free Grounded Video Understanding via Counterfactual Evidence Rewards | [Read analysis](2612.16076.md) |
| 2612.35385 — Exploiting Complementary Item Information for Generative Recommendation | [Read analysis](2612.35385.md) |
| 2612.36522 — Benchmarking Multi-Teacher On-Policy Distillation for Practical Capability Consolidation | [Read analysis](2612.36522.md) |
| 2612.33075 — Understanding the "Recursive" in Recursive Self-Improvement: Lessons from Automated Kernel Optimization | [Read analysis](2612.33075.md) |
| 2612.35151 — Contrastive Self-Distillation from User Feedback | [Read analysis](2612.35151.md) |
| 2612.36623 — Context, Not Craft: Situational Context Outweighs Prompting Techniques in LLM Decision Support | [Read analysis](2612.36623.md) |
| 2612.36781 — Mira-Action: Canonical Visual Action Maps for Robotic World Models | [Read analysis](2612.36781.md) |
| 2612.36354 — Agreement Is Not Alignment: Measuring Shared Divergence in LLM Judge Panels | [Read analysis](2612.36354.md) |
| 2612.33171 — PostTrainBench-Pro: How Well Can AI Agents Post-Train Domain-Level Capabilities under Controlled Compute? | [Read analysis](2612.33171.md) |
| 2612.34253 — RepeatMem: Scope-Aware Retrieval for Scope-Complete Queries in Long-Horizon Agent Memory | [Read analysis](2612.34253.md) |
| 2612.35476 — When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space | [Read analysis](2612.35476.md) |
| 2612.15424 — OmniSyntax: Code as a Unified Multimodal Representation for Agents | [Read analysis](2612.15424.md) |
| 2612.37754 — EgoUniVerse: Unified Egocentric World Modeling via Video-Like Embodied Representations | [Read analysis](2612.37754.md) |
| 2612.28209 — Knowing That, Knowing How, Not Knowing When: Conditional Knowledge Failures in LLM Reasoning | [Read analysis](2612.28209.md) |
| 2612.23584 — A Gated MLP Is a Mixture of Rank-1 Experts | [Read analysis](2612.23584.md) |
| 2612.37697 — VoxWM: A Self-Evolving Voxel World Model | [Read analysis](2612.37697.md) |
| 2612.37715 — Camsistency: Consistent Multi-Trajectory Video Re-Rendering via Training-Free Attention Routing | [Read analysis](2612.37715.md) |
| 2612.37516 — RUA-Arena: Benchmarking Recursive Self-Improvement for Robot-Use Agents | [Read analysis](2612.37516.md) |
| 2612.34425 — Reinforcing Memory-Based Search Agents via Retained-State Credit Assignment | [Read analysis](2612.34425.md) |
| 2612.34255 — VS-Code Bench: Evaluating Coding Agents as General-Purpose Visual Problem Solvers | [Read analysis](2612.34255.md) |
| 2612.35528 — Atlas: Persistent Spatial Memory for Map-Grounded World Generation | [Read analysis](2612.35528.md) |
| 2612.37736 — Close encounters: decentralized multi-agent policy learning for contact-rich embodied interaction | [Read analysis](2612.37736.md) |
| 2612.33016 — Generalization Beyond Coding: An Empirical Comparison of Coding Agents and Purpose-Built Agents | [Read analysis](2612.33016.md) |
| 2612.36561 — MedTrace: Step-Verifiable Data and Reinforcement Learning for Medical Image Reasoning | [Read analysis](2612.36561.md) |
| 2612.37373 — VAgentX: Unifying Video Agent Capabilities and Evaluation | [Read analysis](2612.37373.md) |
| 2612.34997 — Looking Is Not Using: Training-Free LLM Reranking via OV-Circuit Attribution | [Read analysis](2612.34997.md) |
| 2607.27465 — Efficient Ensemble Attack for Semantic Segmentation | [Read analysis](2607.27465.md) |
| 2605.10764 — Break the Brake, Not the Wheel: Untargeted Jailbreak via Entropy Maximization | [Read analysis](2605.10764.md) |
| 2612.37124 — MAG: Unifying Retrieval, Reranking, and Search Planning through Shared Parameters | [Read analysis](2612.37124.md) |
| 2612.29375 — WAMology: What Matters in World Action Modeling | [Read analysis](2612.29375.md) |
| 2612.18237 — SAFARI: Target-Adaptive Search over Functional Regions for Zero-Shot Object Navigation | [Read analysis](2612.18237.md) |
| 2612.25545 — Count the Books, Not the Words: Scaling Laws for Neural PDE Surrogates in Physics | [Read analysis](2612.25545.md) |
| 2612.36984 — NeuraTensor: Binary Spikes as the Input of a Selective State-Space Layer, and the Cost of a Narrow Surrogate Gradient | [Read analysis](2612.36984.md) |
| 2612.30107 — When Shared Inputs Prevent Heavy Tails from Slowing Model Selection: A Minimax Separation | [Read analysis](2612.30107.md) |
| 2612.30616 — THIRD-ARC: Diagnosing Perceptual Bottlenecks of LLM Agents in Interactive Games with Unknown Rules | [Read analysis](2612.30616.md) |
| 2612.35623 — RenderWeave: Toward Texture-Free Games through Object-Centric Neural Rendering | [Read analysis](2612.35623.md) |
| 2612.32866 — ZipSRAdamW: Masterless 4-Bit AdamW via Emb32/LN32 Protection, Zero-Division Preconditioner-Space Stochastic Rounding, and Single-Pass Fused Triton Kernels | [Read analysis](2612.32866.md) |
| 2612.34680 — Plans, Not Positions: Discrete Step Codes as Compact, Editable Text Latents | [Read analysis](2612.34680.md) |

## Current papers without a published edge

- [2612.36899](2612.36899.md)
- [2612.35593](2612.35593.md)
- [2612.35514](2612.35514.md)
- [2612.30173](2612.30173.md)
- [2612.37744](2612.37744.md)
- [2612.36998](2612.36998.md)
- [2612.35410](2612.35410.md)
- [2612.36271](2612.36271.md)
- [2612.35523](2612.35523.md)
- [2612.37737](2612.37737.md)
- [2612.36757](2612.36757.md)
- [2612.30987](2612.30987.md)
- [2612.31265](2612.31265.md)
- [2612.35385](2612.35385.md)
- [2612.35151](2612.35151.md)
- [2612.36623](2612.36623.md)
- [2612.36354](2612.36354.md)
- [2612.34253](2612.34253.md)
- [2612.35476](2612.35476.md)
- [2612.15424](2612.15424.md)
- [2612.23584](2612.23584.md)
- [2612.37715](2612.37715.md)
- [2612.37736](2612.37736.md)
- [2612.36561](2612.36561.md)
- [2612.34997](2612.34997.md)
- [2607.27465](2607.27465.md)
- [2605.10764](2605.10764.md)
- [2612.18237](2612.18237.md)
- [2612.25545](2612.25545.md)
- [2612.36984](2612.36984.md)
- [2612.30107](2612.30107.md)
- [2612.34680](2612.34680.md)

---

[Support these research summaries on Buy Me a Coffee](https://buymeacoffee.com/vollero)
