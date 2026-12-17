# Paper relationship graph — 2026-12-16

> [← Daily summary](../2026-12-16.md)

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
  c2["2612.22951"]
  c3["2612.11004"]
  c4["2612.21257"]
  c6["2612.13532"]
  c9["2612.24999"]
  c10["2612.24835"]
  c11["2612.20844"]
  c12["2612.24502"]
  c16["2612.24271"]
  c19["2612.14252"]
  c22["2612.24932"]
  c25["2612.18018"]
  c26["2612.21000"]
  c28["2612.25078"]
  c29["2612.20089"]
  c33["2612.12963"]
  c34["2612.20218"]
  c37["2612.21921"]
  c3 ---|"Shared problem · High"| c37
  c3 ---|"Follow-up opportunity · High"| c12
  c11 -.->|"Method transfer · Medium"| c12
  c11 ---|"Shared problem · High"| c22
  c2 ---|"Shared method · High"| c33
  c19 -.-|"Shared limitation · Medium"| c33
  c16 ---|"Shared method · High"| c26
  c10 -.->|"Enabling dependency · Medium"| c26
  c29 ---|"Complementary · High"| c34
  c29 -.->|"Method transfer · Medium"| c4
  c6 ---|"Complementary · High"| c9
  c25 ---|"Follow-up opportunity · High"| c28
```

| Source paper | Target paper | Relationship | Direction | Confidence |
| --- | --- | --- | --- | --- |
| [2612.11004](2612.11004.md) | [2612.21921](2612.21921.md) | Shared problem | Not directional | High |
| [2612.11004](2612.11004.md) | [2612.24502](2612.24502.md) | Follow-up opportunity | Not directional | High |
| [2612.20844](2612.20844.md) | [2612.24502](2612.24502.md) | Method transfer | Source → target | Medium |
| [2612.20844](2612.20844.md) | [2612.24932](2612.24932.md) | Shared problem | Not directional | High |
| [2612.12963](2612.12963.md) | [2612.22951](2612.22951.md) | Shared method | Not directional | High |
| [2612.12963](2612.12963.md) | [2612.14252](2612.14252.md) | Shared limitation | Not directional | Medium |
| [2612.21000](2612.21000.md) | [2612.24271](2612.24271.md) | Shared method | Not directional | High |
| [2612.24835](2612.24835.md) | [2612.21000](2612.21000.md) | Enabling dependency | Source → target | Medium |
| [2612.20089](2612.20089.md) | [2612.20218](2612.20218.md) | Complementary | Not directional | High |
| [2612.20089](2612.20089.md) | [2612.21257](2612.21257.md) | Method transfer | Source → target | Medium |
| [2612.24999](2612.24999.md) | [2612.13532](2612.13532.md) | Complementary | Not directional | High |
| [2612.18018](2612.18018.md) | [2612.25078](2612.25078.md) | Follow-up opportunity | Not directional | High |

## Connections to previously seen papers

_The visual diagram is omitted because this graph is too large or dense for a readable snapshot; every edge remains in the table below._

| New paper | Previously seen paper | First seen by service | Relationship | Technical direction | Confidence |
| --- | --- | --- | --- | --- | --- |
| [2612.24271](2612.24271.md) | 2611.19559 ([Hugging Face](https://huggingface.co/papers/2611.19559) · [arXiv](https://arxiv.org/abs/2611.19559)) | 2026-11-18 | Shared method | Not directional | High |
| [2612.13532](2612.13532.md) | 2612.01086 ([Hugging Face](https://huggingface.co/papers/2612.01086) · [arXiv](https://arxiv.org/abs/2612.01086)) | 2026-12-02 | Shared method | Not directional | High |
| [2612.21000](2612.21000.md) | 2612.09104 ([Hugging Face](https://huggingface.co/papers/2612.09104) · [arXiv](https://arxiv.org/abs/2612.09104)) | 2026-12-14 | Shared problem | Not directional | High |
| [2612.24835](2612.24835.md) | 2611.30597 ([Hugging Face](https://huggingface.co/papers/2611.30597) · [arXiv](https://arxiv.org/abs/2611.30597)) | 2026-11-24 | Shared evaluation | Not directional | High |
| [2612.19799](2612.19799.md) | 2611.41803 ([Hugging Face](https://huggingface.co/papers/2611.41803) · [arXiv](https://arxiv.org/abs/2611.41803)) | 2026-12-01 | Shared problem | Not directional | High |
| [2612.24939](2612.24939.md) | 2611.33915 ([Hugging Face](https://huggingface.co/papers/2611.33915) · [arXiv](https://arxiv.org/abs/2611.33915)) | 2026-11-26 | Complementary | Not directional | High |
| [2612.20844](2612.20844.md) | 2611.37952 ([Hugging Face](https://huggingface.co/papers/2611.37952) · [arXiv](https://arxiv.org/abs/2611.37952)) | 2026-12-01 | Shared method | Not directional | High |
| [2612.22951](2612.22951.md) | 2611.32445 ([Hugging Face](https://huggingface.co/papers/2611.32445) · [arXiv](https://arxiv.org/abs/2611.32445)) | 2026-11-30 | Shared problem | Not directional | High |
| [2612.25016](2612.25016.md) | 2611.22495 ([Hugging Face](https://huggingface.co/papers/2611.22495) · [arXiv](https://arxiv.org/abs/2611.22495)) | 2026-11-23 | Complementary | Not directional | High |
| [2612.24502](2612.24502.md) | 2612.11333 ([Hugging Face](https://huggingface.co/papers/2612.11333) · [arXiv](https://arxiv.org/abs/2612.11333)) | 2026-12-09 | Shared evaluation | Not directional | High |
| [2612.24482](2612.24482.md) | 2611.41412 ([Hugging Face](https://huggingface.co/papers/2611.41412) · [arXiv](https://arxiv.org/abs/2611.41412)) | 2026-12-01 | Complementary | Not directional | High |
| [2612.20218](2612.20218.md) | 2611.30895 ([Hugging Face](https://huggingface.co/papers/2611.30895) · [arXiv](https://arxiv.org/abs/2611.30895)) | 2026-11-26 | Shared method | Not directional | High |

## Current paper key

| Paper | Analysis |
| --- | --- |
| 2612.22573 — 360°-JEPA: Latent Prediction Is All You Need | [Read analysis](2612.22573.md) |
| 2612.22951 — Just-in-Time Worlds: An Agentic World Model That Grows Where You Go | [Read analysis](2612.22951.md) |
| 2612.11004 — AV-DuplexBench: Benchmarking Interaction Dynamics in Full-Duplex Audio-Visual Dialogue | [Read analysis](2612.11004.md) |
| 2612.21257 — InnovatorVL-v2: A Multimodal Large Language Model for Scientific Discovery and Industry | [Read analysis](2612.21257.md) |
| 2612.24800 — Sage Evolve: A Self-Evolving Framework Driven by Blackbox Dynamic Observation | [Read analysis](2612.24800.md) |
| 2612.13532 — Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation | [Read analysis](2612.13532.md) |
| 2612.23625 — Finding scientific opportunities for artificial intelligence | [Read analysis](2612.23625.md) |
| 2612.15996 — Edge-Expert VLA: Efficient Multi-View Integration for Vision-Language-Action Models | [Read analysis](2612.15996.md) |
| 2612.24999 — Hierarchical Policy Learning for Dexterous Manipulation: Status and Future | [Read analysis](2612.24999.md) |
| 2612.24835 — Anneal: Hand Pose, Camera Trajectory, and Action Language from a Single World Model for Egocentric Video | [Read analysis](2612.24835.md) |
| 2612.20844 — Delta-Softmax Attention: Unbounded Recall with Key-Selective Erasure and Constant-Memory Scaling | [Read analysis](2612.20844.md) |
| 2612.24502 — TileStream: A Codec-Guided Omni Model for Offline and Streaming Video Understanding | [Read analysis](2612.24502.md) |
| 2612.24625 — CertMem: Towards Reliable Long-Term Memory for LLM Agents via Certain Answers | [Read analysis](2612.24625.md) |
| 2612.12933 — Poisson-Kernel Attention Initialization for Sparse MoE Pretraining | [Read analysis](2612.12933.md) |
| 2612.21700 — Connecting the Dots: Turning Video Collections into Illustrated Learning Reports | [Read analysis](2612.21700.md) |
| 2612.24271 — From States to Transitions: Revisiting Representation Alignment in World-Action Models | [Read analysis](2612.24271.md) |
| 2612.24370 — AstroWM: Recursive World Modeling for Astronomical Transient Forecasting | [Read analysis](2612.24370.md) |
| 2612.24780 — Unlimited SVG Works: Trace On - Projection of Visual Worlds into SVG-Anything | [Read analysis](2612.24780.md) |
| 2612.14252 — Follow the BEEP: Belief over Entities for Embodied Spatial Perception | [Read analysis](2612.14252.md) |
| 2612.15111 — AGX Cave: A Physics-Based Learning Framework for Autonomous Heavy Machinery and Mobile Robots | [Read analysis](2612.15111.md) |
| 2612.24280 — More Agents, More Echo: Why LLM Multi-Agent Systems Overlook What Only One Agent Knows | [Read analysis](2612.24280.md) |
| 2612.24932 — Looped Delta N-gram: Recitation as the Address of a Forward-Written N-gram Memory | [Read analysis](2612.24932.md) |
| 2612.22634 — AS1Bench: Evaluating System-One Decisions Across the Agent Lifecycle | [Read analysis](2612.22634.md) |
| 2612.25075 — Theta: A Foundation Model of Neural Networks | [Read analysis](2612.25075.md) |
| 2612.18018 — No More Engine Support Required: Turning Any PyTorch Model into Fast LLM Inference | [Read analysis](2612.18018.md) |
| 2612.21000 — I-WAM: Data-Efficient In-Context Learning from Human Videos with Supervised Interaction Tokens | [Read analysis](2612.21000.md) |
| 2612.25016 — IDEdit: IDentity-Preserving Post-Training for Faithful Video Editing | [Read analysis](2612.25016.md) |
| 2612.25078 — Estimating LLM Serving Latency Near and Beyond the Training Data | [Read analysis](2612.25078.md) |
| 2612.20089 — Visual Reasoning in Foundation Models: A Unified Decision-Theoretic Framework, Empirical Analysis, and Research Roadmap | [Read analysis](2612.20089.md) |
| 2612.07945 — CutTex: Sharp Heat Kernel Textures via Learnable Cuts and Heights | [Read analysis](2612.07945.md) |
| 2612.24195 — UniBody: One Decoder Is Enough for Label-Free Acceleration of SAM 3D Body | [Read analysis](2612.24195.md) |
| 2612.22969 — SkillRefiner: Offline Skill Refinement from Historical Agent Traces | [Read analysis](2612.22969.md) |
| 2612.12963 — WildTrack3D: Metric 3D Tracking in the Wild | [Read analysis](2612.12963.md) |
| 2612.20218 — EgoShift: Bounding the Action-Only Shortcut in Egocentric Spatial Updating for Vision-Language Models | [Read analysis](2612.20218.md) |
| 2612.24939 — RehearseBot: Specification-Grounded Rehearsal in Physical Sandboxes for Agentic Manipulation | [Read analysis](2612.24939.md) |
| 2612.12715 — State-Aware Adaptive Task Synthesis for Goal-Oriented Multimodal Planning | [Read analysis](2612.12715.md) |
| 2612.21921 — Fish Audio Automatic Turn Detection Technical Report | [Read analysis](2612.21921.md) |
| 2612.19799 — FullDexArt: Full-Body Dexterous Manipulation of Articulated Objects | [Read analysis](2612.19799.md) |
| 2612.24482 — Rethinking Semantic Segmentation Strategies for Earth Observation Foundation Models | [Read analysis](2612.24482.md) |

## Current papers without a published edge

- [2612.22573](2612.22573.md)
- [2612.24800](2612.24800.md)
- [2612.23625](2612.23625.md)
- [2612.15996](2612.15996.md)
- [2612.24625](2612.24625.md)
- [2612.12933](2612.12933.md)
- [2612.21700](2612.21700.md)
- [2612.24370](2612.24370.md)
- [2612.24780](2612.24780.md)
- [2612.15111](2612.15111.md)
- [2612.24280](2612.24280.md)
- [2612.22634](2612.22634.md)
- [2612.25075](2612.25075.md)
- [2612.07945](2612.07945.md)
- [2612.24195](2612.24195.md)
- [2612.22969](2612.22969.md)
- [2612.12715](2612.12715.md)

---

[Support these research summaries on Buy Me a Coffee](https://buymeacoffee.com/vollero)
