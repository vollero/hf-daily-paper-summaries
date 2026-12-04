# Paper relationship graph — 2026-12-03

> [← Daily summary](../2026-12-03.md)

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
  c2["2612.03216"]
  c3["2612.01618"]
  c4["2612.04349"]
  c6["2612.01413"]
  c7["2612.04169"]
  c8["2612.02557"]
  c16["2612.00098"]
  c17["2611.36547"]
  c20["2611.39516"]
  c23["2611.35460"]
  c30["2612.02942"]
  c32["2611.31891"]
  c40["2612.03426"]
  c43["2612.04204"]
  c47["2612.01612"]
  c49["2612.02421"]
  c53["2611.41228"]
  c55["2611.41874"]
  c61["2611.29665"]
  c63["2612.03522"]
  c16 ---|"Shared problem · High"| c61
  c53 ---|"Shared method · High"| c61
  c23 ---|"Shared method · High"| c32
  c8 ---|"Shared method · High"| c32
  c17 ---|"Shared problem · High"| c55
  c6 ---|"Shared method · High"| c20
  c20 ---|"Shared problem · High"| c49
  c47 ---|"Shared method · High"| c53
  c2 ---|"Shared method · High"| c3
  c7 ---|"Shared method · High"| c30
  c40 ---|"Shared evaluation · High"| c63
  c43 -.->|"Enabling dependency · Medium"| c4
```

| Source paper | Target paper | Relationship | Direction | Confidence |
| --- | --- | --- | --- | --- |
| [2611.29665](2611.29665.md) | [2612.00098](2612.00098.md) | Shared problem | Not directional | High |
| [2611.29665](2611.29665.md) | [2611.41228](2611.41228.md) | Shared method | Not directional | High |
| [2611.31891](2611.31891.md) | [2611.35460](2611.35460.md) | Shared method | Not directional | High |
| [2611.31891](2611.31891.md) | [2612.02557](2612.02557.md) | Shared method | Not directional | High |
| [2611.36547](2611.36547.md) | [2611.41874](2611.41874.md) | Shared problem | Not directional | High |
| [2611.39516](2611.39516.md) | [2612.01413](2612.01413.md) | Shared method | Not directional | High |
| [2611.39516](2611.39516.md) | [2612.02421](2612.02421.md) | Shared problem | Not directional | High |
| [2611.41228](2611.41228.md) | [2612.01612](2612.01612.md) | Shared method | Not directional | High |
| [2612.01618](2612.01618.md) | [2612.03216](2612.03216.md) | Shared method | Not directional | High |
| [2612.02942](2612.02942.md) | [2612.04169](2612.04169.md) | Shared method | Not directional | High |
| [2612.03426](2612.03426.md) | [2612.03522](2612.03522.md) | Shared evaluation | Not directional | High |
| [2612.04204](2612.04204.md) | [2612.04349](2612.04349.md) | Enabling dependency | Source → target | Medium |

## Connections to previously seen papers

_The visual diagram is omitted because this graph is too large or dense for a readable snapshot; every edge remains in the table below._

| New paper | Previously seen paper | First seen by service | Relationship | Technical direction | Confidence |
| --- | --- | --- | --- | --- | --- |
| [2609.30719](2609.30719.md) | 2609.25498 ([Hugging Face](https://huggingface.co/papers/2609.25498) · [arXiv](https://arxiv.org/abs/2609.25498)) | 2026-12-01 | Shared method | Not directional | High |
| [2611.33257](2611.33257.md) | 2610.41994 ([Hugging Face](https://huggingface.co/papers/2610.41994) · [arXiv](https://arxiv.org/abs/2610.41994)) | 2026-11-03 | Method transfer | Previous → new | High |
| [2612.00098](2612.00098.md) | 2611.34907 ([Hugging Face](https://huggingface.co/papers/2611.34907) · [arXiv](https://arxiv.org/abs/2611.34907)) | 2026-11-26 | Shared problem | Not directional | High |
| [2612.04169](2612.04169.md) | 2611.32445 ([Hugging Face](https://huggingface.co/papers/2611.32445) · [arXiv](https://arxiv.org/abs/2611.32445)) | 2026-11-30 | Shared method | Not directional | High |
| [2612.00215](2612.00215.md) | 2611.29184 ([Hugging Face](https://huggingface.co/papers/2611.29184) · [arXiv](https://arxiv.org/abs/2611.29184)) | 2026-11-25 | Shared problem | Not directional | High |
| [2612.03216](2612.03216.md) | 2611.26107 ([Hugging Face](https://huggingface.co/papers/2611.26107) · [arXiv](https://arxiv.org/abs/2611.26107)) | 2026-11-20 | Shared method | Not directional | High |
| [2612.03065](2612.03065.md) | 2611.17621 ([Hugging Face](https://huggingface.co/papers/2611.17621) · [arXiv](https://arxiv.org/abs/2611.17621)) | 2026-11-18 | Complementary | Not directional | High |
| [2612.02018](2612.02018.md) | 2611.09894 ([Hugging Face](https://huggingface.co/papers/2611.09894) · [arXiv](https://arxiv.org/abs/2611.09894)) | 2026-11-09 | Shared method | Not directional | High |
| [2612.03034](2612.03034.md) | 2611.41711 ([Hugging Face](https://huggingface.co/papers/2611.41711) · [arXiv](https://arxiv.org/abs/2611.41711)) | 2026-12-01 | Shared method | Not directional | High |
| [2612.02557](2612.02557.md) | 2611.32016 ([Hugging Face](https://huggingface.co/papers/2611.32016) · [arXiv](https://arxiv.org/abs/2611.32016)) | 2026-11-30 | Shared method | Not directional | High |
| [2612.04174](2612.04174.md) | 2611.35690 ([Hugging Face](https://huggingface.co/papers/2611.35690) · [arXiv](https://arxiv.org/abs/2611.35690)) | 2026-11-30 | Shared method | Not directional | High |
| [2612.03790](2612.03790.md) | 2611.39362 ([Hugging Face](https://huggingface.co/papers/2611.39362) · [arXiv](https://arxiv.org/abs/2611.39362)) | 2026-12-02 | Method transfer | New → previous | Medium |

## Current paper key

| Paper | Analysis |
| --- | --- |
| 2612.04362 — EmbodiVerse: Benchmarking General Physical Intelligence for Open-World Embodiments | [Read analysis](2612.04362.md) |
| 2612.03216 — Beers: Unlocking Pixel-Space Generation in Pretrained Vision-Language Model | [Read analysis](2612.03216.md) |
| 2612.01618 — WeGen2: Native Pixel-Space Modeling for Unified Multimodal Creation | [Read analysis](2612.01618.md) |
| 2612.04349 — Seeing Motion from the Right Perspective: Improving MLLMs with Question-Aligned Relative Trajectories for 4D Understanding | [Read analysis](2612.04349.md) |
| 2612.03900 — DiffusionPOND: Scalable and Online Reinforcement Learning for Few-step Diffusion Models | [Read analysis](2612.03900.md) |
| 2612.01413 — 3AGameFactory-GameBench: A Benchmark for Evaluating LLMs' Real-World Game Development Capabilities | [Read analysis](2612.01413.md) |
| 2612.04169 — DriveBlox: Driving Video Generation from Code-Defined Blocks World with Instance-Level Memory | [Read analysis](2612.04169.md) |
| 2612.02557 — Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning | [Read analysis](2612.02557.md) |
| 2612.04359 — WAMderer: Spatially Grounded World-Action Model for Coherent Traversals | [Read analysis](2612.04359.md) |
| 2612.02018 — PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization | [Read analysis](2612.02018.md) |
| 2611.36706 — MemRSI: Learning Self-Improving Memory Agents via Recursive Policy-Harness Evolution | [Read analysis](2611.36706.md) |
| 2612.02632 — fwDiT: Boosting Diffusion Transformers with Cross-Step Feature Forwarding | [Read analysis](2612.02632.md) |
| 2612.03329 — Fantastic ML Discoveries and Where to Find Them: Expert-Verified Evaluation of Agents at the Frontier of ML Research | [Read analysis](2612.03329.md) |
| 2612.04177 — JeVLM: System 1.5 Made Easy for VLMs | [Read analysis](2612.04177.md) |
| 2612.00589 — VERVE: Verified Visual Search | [Read analysis](2612.00589.md) |
| 2612.00098 — EvoMA: Evolving Entity Memory Agent for Consistent Long Video Generation | [Read analysis](2612.00098.md) |
| 2611.36547 — KEEP: Dynamic Expert Sparsification for Mixture-of-Experts Models | [Read analysis](2611.36547.md) |
| 2612.04228 — Synchro: Learning a Unified Video World Model with View-Time Autoregression | [Read analysis](2612.04228.md) |
| 2612.04209 — PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsing | [Read analysis](2612.04209.md) |
| 2611.39516 — GameSWE: Evaluating Coding Agents in Live Game Runtimes | [Read analysis](2611.39516.md) |
| 2612.04354 — Rover: Interaction-Preserving Video Reshooting | [Read analysis](2612.04354.md) |
| 2611.30134 — WASP: Continual Weight Adaptation for Streaming LLM Personalization | [Read analysis](2611.30134.md) |
| 2611.35460 — Game408: Deep Reasoning from Clues to Actions in Long-Horizon Narrative Game Worlds | [Read analysis](2611.35460.md) |
| 2612.01173 — RePin: Benchmarking Interaction-Grounded Object Memory in Egocentric Video | [Read analysis](2612.01173.md) |
| 2612.00140 — World Turing Machine: Learning Read-Write Memory for 3D Worlds | [Read analysis](2612.00140.md) |
| 2612.03230 — STLoD-GS: Spatio-Temporal Level-of-Detail 4D Gaussian Splatting via On-Demand Test-Time Densification | [Read analysis](2612.03230.md) |
| 2612.02425 — Characterizing Latent Reasoning Dynamics in LLMs | [Read analysis](2612.02425.md) |
| 2611.40798 — AgentAssemble: Self-Improving Agents for Articulated 3D Asset Assembly | [Read analysis](2611.40798.md) |
| 2611.37479 — Particle Forcing: Guiding Spatio-Temporal Layouts, Learning Physics-Aware Generation | [Read analysis](2611.37479.md) |
| 2612.02942 — UnboundRun: Real-Time Endless Parkour Worlds with 3D Visibility-Guided Memory | [Read analysis](2612.02942.md) |
| 2612.04257 — Crashtral: A Foundation Model for Full-Vehicle Crash Simulation | [Read analysis](2612.04257.md) |
| 2611.31891 — Open-OmniCoach: Evidence-Enhanced Trajectory Learning for Omni Video Agents | [Read analysis](2611.31891.md) |
| 2611.40797 — Exceeding Structural Pruning for Diffusion Transformers without Training | [Read analysis](2611.40797.md) |
| 2612.00215 — GRAVITY: Physically Grounded Audio-Visual Object Removal | [Read analysis](2612.00215.md) |
| 2612.03790 — PVGT: Pixel-Aware Visual Geometry Transformer for Feed-Forward 3D Reconstruction | [Read analysis](2612.03790.md) |
| 2612.03471 — Simulate, Render, Measure: A Video Generation Agent That Measures Its Own Physics | [Read analysis](2612.03471.md) |
| 2612.02878 — Loop2Scenic: A Self-Refining Agentic Framework with Closed-Loop Visual Feedback for Multimodal Safety-Critical Driving Scenario Generation | [Read analysis](2612.02878.md) |
| 2612.03065 — AscendInfraBench: Benchmarking Coding Agents for Full-Lifecycle LLM Infrastructure Engineering on Ascend NPUs | [Read analysis](2612.03065.md) |
| 2611.35928 — VideoBanana: Agentic Multi-Turn Conversational Video Editing | [Read analysis](2611.35928.md) |
| 2612.03426 — MemE-WAM: Memory-Efficient World Action Models with Multiscale Context and Latent Transition Supervision | [Read analysis](2612.03426.md) |
| 2612.04174 — Fast and Adaptive Visual Memory for Video and World Models | [Read analysis](2612.04174.md) |
| 2611.33257 — SWGDN: Improving Gated Delta Networks with Sliding-Window Attention | [Read analysis](2611.33257.md) |
| 2612.04204 — CORO-V: Consistent Orientations of Multiple Objects in Video | [Read analysis](2612.04204.md) |
| 2612.02623 — Rethinking Cross-View Geo-Localization: A Probabilistic Motivation | [Read analysis](2612.02623.md) |
| 2612.04274 — What Survives Preregistered Testing in Multi-Agent Handoffs? | [Read analysis](2612.04274.md) |
| 2612.02208 — GovernRAG: Governance of Retrieval and Response Generation | [Read analysis](2612.02208.md) |
| 2612.01612 — Used Is Not READ: Testing LiDAR and Radar Grounding in Driving VLMs | [Read analysis](2612.01612.md) |
| 2611.32828 — SAVERA: Bridging Frozen Vision and Language Models via Sparse Alignment and Visual Evidence Reuse | [Read analysis](2611.32828.md) |
| 2612.02421 — Green CI, Swallowed Errors: LLM Agents Clear Warnings but Keep the Bug | [Read analysis](2612.02421.md) |
| 2611.41860 — Do AI Assistants Fetch Empty Pages More? A Pre-Specified Log Study of ChatGPT-User Fetches, Referred Visits and Index Crawls on a Long-Tail Site | [Read analysis](2611.41860.md) |
| 2612.04360 — AnyH: One Action-Chunking Policy for Any Execution Horizon | [Read analysis](2612.04360.md) |
| 2612.03165 — DexUnison: A Benchmark and Automated Data Engine for Dexterous Manipulation | [Read analysis](2612.03165.md) |
| 2611.41228 — Supervise Relations, Not Answers: Relational State Identification for Spatial World Models | [Read analysis](2611.41228.md) |
| 2612.03183 — Critical Sequence Length: A Note on How Document Structure Bounds Gradient-Noise Reduction | [Read analysis](2612.03183.md) |
| 2611.41874 — Millie 2: Streaming a 177-Billion-Parameter Language Model on Phones at Million-Token Context | [Read analysis](2611.41874.md) |
| 2612.02459 — Born Attention is Linear: Exact Sub-Quadratic Attention and Constant-State Inference from Quantum Measurement | [Read analysis](2612.02459.md) |
| 2612.03722 — Test-Time Self-Supervised Learning for Motion Diffusion from Occluded Videos | [Read analysis](2612.03722.md) |
| 2611.39279 — EAGLE: Evidence-Aware Generative LatEnts for Any-Modal Earth Observation | [Read analysis](2611.39279.md) |
| 2612.03464 — Radio2Map: Reading 3D Cities from Sparse Radio Measurements with an Image Editor | [Read analysis](2612.03464.md) |
| 2612.02530 — Pattern Recognition of Battery Material Dynamics in Global Trade Data | [Read analysis](2612.02530.md) |
| 2611.29665 — PROPS: Can Visual Generators Keep the Current Look of a Prop? | [Read analysis](2611.29665.md) |
| 2609.30719 — Werracle v2.0: Constant-Storage EVM Procedural Oracles, Multi-Chain OEV Surveillance, and Formally Verified Liquidation Models | [Read analysis](2609.30719.md) |
| 2612.03522 — SnapAct: Efficient Visual-Action Memory for Long-Horizon Vision-Language-Action Models | [Read analysis](2612.03522.md) |
| 2612.03034 — Seen, Forgotten, Regained: Label-Free Temporal Structure Recovery in MLLMs | [Read analysis](2612.03034.md) |

## Current papers without a published edge

- [2612.04362](2612.04362.md)
- [2612.03900](2612.03900.md)
- [2612.04359](2612.04359.md)
- [2611.36706](2611.36706.md)
- [2612.02632](2612.02632.md)
- [2612.03329](2612.03329.md)
- [2612.04177](2612.04177.md)
- [2612.00589](2612.00589.md)
- [2612.04228](2612.04228.md)
- [2612.04209](2612.04209.md)
- [2612.04354](2612.04354.md)
- [2611.30134](2611.30134.md)
- [2612.01173](2612.01173.md)
- [2612.00140](2612.00140.md)
- [2612.03230](2612.03230.md)
- [2612.02425](2612.02425.md)
- [2611.40798](2611.40798.md)
- [2611.37479](2611.37479.md)
- [2612.04257](2612.04257.md)
- [2611.40797](2611.40797.md)
- [2612.03471](2612.03471.md)
- [2612.02878](2612.02878.md)
- [2611.35928](2611.35928.md)
- [2612.02623](2612.02623.md)
- [2612.04274](2612.04274.md)
- [2612.02208](2612.02208.md)
- [2611.32828](2611.32828.md)
- [2611.41860](2611.41860.md)
- [2612.04360](2612.04360.md)
- [2612.03165](2612.03165.md)
- [2612.03183](2612.03183.md)
- [2612.02459](2612.02459.md)
- [2612.03722](2612.03722.md)
- [2611.39279](2611.39279.md)
- [2612.03464](2612.03464.md)
- [2612.02530](2612.02530.md)

---

[Support these research summaries on Buy Me a Coffee](https://buymeacoffee.com/vollero)
