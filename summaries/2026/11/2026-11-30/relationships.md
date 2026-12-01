# Paper relationship graph — 2026-11-30

> [← Daily summary](../2026-11-30.md)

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
  c6["2611.34703"]
  c9["2611.36826"]
  c14["2611.37359"]
  c15["2611.37561"]
  c18["2611.35321"]
  c19["2611.32016"]
  c21["2611.35786"]
  c30["2611.35375"]
  c31["2611.32445"]
  c32["2611.34920"]
  c34["2611.36611"]
  c35["2611.37857"]
  c37["2611.35909"]
  c48["2611.37090"]
  c50["2611.37957"]
  c61["2611.31740"]
  c66["2611.33560"]
  c67["2611.36361"]
  c70["2611.37461"]
  c73["2611.03850"]
  c14 ---|"Shared method · High"| c31
  c70 -.->|"Enabling dependency · Medium"| c14
  c67 -.->|"Method transfer · Medium"| c21
  c15 ---|"Shared method · High"| c67
  c61 ---|"Shared evaluation · High"| c73
  c19 ---|"Shared problem · High"| c66
  c6 ---|"Shared method · High"| c19
  c9 ---|"Shared problem · High"| c18
  c32 ---|"Shared problem · High"| c50
  c30 ---|"Shared evaluation · High"| c48
  c37 -->|"Enabling dependency · High"| c30
  c34 ---|"Shared problem · High"| c35
```

| Source paper | Target paper | Relationship | Direction | Confidence |
| --- | --- | --- | --- | --- |
| [2611.32445](2611.32445.md) | [2611.37359](2611.37359.md) | Shared method | Not directional | High |
| [2611.37461](2611.37461.md) | [2611.37359](2611.37359.md) | Enabling dependency | Source → target | Medium |
| [2611.36361](2611.36361.md) | [2611.35786](2611.35786.md) | Method transfer | Source → target | Medium |
| [2611.37561](2611.37561.md) | [2611.36361](2611.36361.md) | Shared method | Not directional | High |
| [2611.03850](2611.03850.md) | [2611.31740](2611.31740.md) | Shared evaluation | Not directional | High |
| [2611.33560](2611.33560.md) | [2611.32016](2611.32016.md) | Shared problem | Not directional | High |
| [2611.32016](2611.32016.md) | [2611.34703](2611.34703.md) | Shared method | Not directional | High |
| [2611.35321](2611.35321.md) | [2611.36826](2611.36826.md) | Shared problem | Not directional | High |
| [2611.34920](2611.34920.md) | [2611.37957](2611.37957.md) | Shared problem | Not directional | High |
| [2611.35375](2611.35375.md) | [2611.37090](2611.37090.md) | Shared evaluation | Not directional | High |
| [2611.35909](2611.35909.md) | [2611.35375](2611.35375.md) | Enabling dependency | Source → target | High |
| [2611.36611](2611.36611.md) | [2611.37857](2611.37857.md) | Shared problem | Not directional | High |

## Connections to previously seen papers

_The visual diagram is omitted because this graph is too large or dense for a readable snapshot; every edge remains in the table below._

| New paper | Previously seen paper | First seen by service | Relationship | Technical direction | Confidence |
| --- | --- | --- | --- | --- | --- |
| [2611.24578](2611.24578.md) | 2611.25476 ([Hugging Face](https://huggingface.co/papers/2611.25476) · [arXiv](https://arxiv.org/abs/2611.25476)) | 2026-11-24 | Shared method | Not directional | High |
| [2611.30728](2611.30728.md) | 2611.03394 ([Hugging Face](https://huggingface.co/papers/2611.03394) · [arXiv](https://arxiv.org/abs/2611.03394)) | 2026-11-05 | Shared method | Not directional | High |
| [2611.31740](2611.31740.md) | 2611.26617 ([Hugging Face](https://huggingface.co/papers/2611.26617) · [arXiv](https://arxiv.org/abs/2611.26617)) | 2026-11-20 | Shared problem | Not directional | High |
| [2611.33474](2611.33474.md) | 2611.30011 ([Hugging Face](https://huggingface.co/papers/2611.30011) · [arXiv](https://arxiv.org/abs/2611.30011)) | 2026-11-24 | Shared problem | Not directional | High |
| [2611.33560](2611.33560.md) | 2611.33915 ([Hugging Face](https://huggingface.co/papers/2611.33915) · [arXiv](https://arxiv.org/abs/2611.33915)) | 2026-11-26 | Shared method | Not directional | High |
| [2611.34646](2611.34646.md) | 2611.06910 ([Hugging Face](https://huggingface.co/papers/2611.06910) · [arXiv](https://arxiv.org/abs/2611.06910)) | 2026-11-05 | Complementary | Not directional | High |
| [2611.35786](2611.35786.md) | 2611.30235 ([Hugging Face](https://huggingface.co/papers/2611.30235) · [arXiv](https://arxiv.org/abs/2611.30235)) | 2026-11-24 | Shared method | Not directional | High |
| [2611.36088](2611.36088.md) | 2611.26211 ([Hugging Face](https://huggingface.co/papers/2611.26211) · [arXiv](https://arxiv.org/abs/2611.26211)) | 2026-11-20 | Shared problem | Not directional | High |
| [2611.36203](2611.36203.md) | 2611.30597 ([Hugging Face](https://huggingface.co/papers/2611.30597) · [arXiv](https://arxiv.org/abs/2611.30597)) | 2026-11-24 | Shared evaluation | Not directional | Medium |
| [2611.36361](2611.36361.md) | 2611.26211 ([Hugging Face](https://huggingface.co/papers/2611.26211) · [arXiv](https://arxiv.org/abs/2611.26211)) | 2026-11-20 | Shared method | Not directional | High |
| [2611.36436](2611.36436.md) | 2611.19200 ([Hugging Face](https://huggingface.co/papers/2611.19200) · [arXiv](https://arxiv.org/abs/2611.19200)) | 2026-11-19 | Shared evaluation | Not directional | High |
| [2611.37946](2611.37946.md) | 2611.23144 ([Hugging Face](https://huggingface.co/papers/2611.23144) · [arXiv](https://arxiv.org/abs/2611.23144)) | 2026-11-18 | Shared problem | Not directional | High |

## Current paper key

| Paper | Analysis |
| --- | --- |
| 2611.35081 — EponaX: Recipes for Training and Deploying World-Action Models in the Real World | [Read analysis](2611.35081.md) |
| 2611.24578 — BaseRSI: Recursive Self-Improvement of a Base Vision-Language Model via Training-Free Harness Internalization | [Read analysis](2611.24578.md) |
| 2611.36088 — LongWM-Bench: Benchmarking Persistent and Navigable Worlds over Long-Horizon Interaction | [Read analysis](2611.36088.md) |
| 2611.32172 — MediaStormBench-CameraLog: Can Multimodal Models Identify a Camera's Log Curve? | [Read analysis](2611.32172.md) |
| 2611.37375 — LightDecision-1: An Open-Vocabulary Probabilistic Multimodal Decision Model | [Read analysis](2611.37375.md) |
| 2611.34703 — Maco-RL: Scaling Agent Capabilities with Mixed-Task Reinforcement Learning | [Read analysis](2611.34703.md) |
| 2611.34646 — REE: A Scientific Research Entrance Exam for AI Agents | [Read analysis](2611.34646.md) |
| 2611.36545 — KVAE-3.0: Extending Tokenizers Capabilities with Latent Alignment | [Read analysis](2611.36545.md) |
| 2611.36826 — More Informed Teachers, Less Reliable Supervision: An Empirical Analysis of Privileged On-Policy Distillation for Retrieval-Augmented Generation | [Read analysis](2611.36826.md) |
| 2611.34043 — WISER-RL: A Wake-Sleep Learning Mechanism for Robot Reinforcement Learning from One Demonstration | [Read analysis](2611.34043.md) |
| 2611.36564 — LEAP: Lean as Policy for Verifiable Robot Control | [Read analysis](2611.36564.md) |
| 2611.29912 — SuperNav-1.5: Structured Spatial Memory For Agentic Navigation Systems | [Read analysis](2611.29912.md) |
| 2611.35765 — Agent Learning from Single-Feedback Deployment Experience | [Read analysis](2611.35765.md) |
| 2611.37359 — MemoRenderer: Code-Driven Generative World Rendering with Geometry-Aligned Memory | [Read analysis](2611.37359.md) |
| 2611.37561 — DMTP: A Better First Token for Block Drafting via MTP | [Read analysis](2611.37561.md) |
| 2611.37854 — ALV: Advancing Whole-Body Intelligence in Reverse, from Action to Language to Vision | [Read analysis](2611.37854.md) |
| 2611.38444 — Mining and Simulating Engineer Workflows for Agentic CAD Modeling | [Read analysis](2611.38444.md) |
| 2611.35321 — Verifying Visual Claims Step by Step for On-Policy Distillation | [Read analysis](2611.35321.md) |
| 2611.32016 — RoboHarness-RL: Agentic Reinforcement Learning for VLM-Based Robot Manipulation | [Read analysis](2611.32016.md) |
| 2611.36484 — MeshAxiom: An Agent-Native 3D Foundation Stack for Programmable Worlds | [Read analysis](2611.36484.md) |
| 2611.35786 — GUI-JEV: Grounded Action Selection for Fast GUI Automation | [Read analysis](2611.35786.md) |
| 2611.35735 — FiatLux: Video Relighting with Lightgrams and Reciprocal Illumination Learning | [Read analysis](2611.35735.md) |
| 2611.37846 — Intrinsic Layers: Unifying Amodal Layering and Intrinsic Decomposition for Object Editing and Cross-Scene Reinsertion | [Read analysis](2611.37846.md) |
| 2611.36099 — Reconsolidatable Streaming 3D Reconstruction | [Read analysis](2611.36099.md) |
| 2611.32660 — Bathys: Advancing Deep Search Agents | [Read analysis](2611.32660.md) |
| 2611.35782 — MaLiang: Painting Playable Game Worlds from Numbers | [Read analysis](2611.35782.md) |
| 2611.35690 — Endogenous and Exogenous Memory for World Action Models | [Read analysis](2611.35690.md) |
| 2611.36327 — EnRealWorld: 4D World Creation as Agentic Engineering | [Read analysis](2611.36327.md) |
| 2611.34529 — AliceAI-Foundation-80B-A3B-Base | [Read analysis](2611.34529.md) |
| 2611.35375 — VideoCoS: When Do Executable World States Help Video Reasoning and Generation? | [Read analysis](2611.35375.md) |
| 2611.32445 — A Mesh to Remember: Persistent Appearance for Interactive Video Worlds | [Read analysis](2611.32445.md) |
| 2611.34920 — μ-Bench: Benchmarking Multi-User Task Completion in Shared Interaction Voice Agents | [Read analysis](2611.34920.md) |
| 2611.26835 — Non-Expanding Gated Continued Fraction Architecture for Feedforward Layers in Language Models | [Read analysis](2611.26835.md) |
| 2611.36611 — Iris Content Guard: Conversation Review at Scale | [Read analysis](2611.36611.md) |
| 2611.37857 — Monitoring Activations for Real-Time Detection of Cyber Misuse | [Read analysis](2611.37857.md) |
| 2611.37118 — HABI-12K: A Synthetic Indoor World Dataset | [Read analysis](2611.37118.md) |
| 2611.35909 — Entity3R: An End-to-End Entity-Aware Geometric Foundation Model | [Read analysis](2611.35909.md) |
| 2611.37898 — AnyStitch: Generative Large Parallax Image Stitching | [Read analysis](2611.37898.md) |
| 2611.37942 — PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090 | [Read analysis](2611.37942.md) |
| 2611.36565 — ReelCodeBench: Can Frontier LLMs Edit What They Rebuild? | [Read analysis](2611.36565.md) |
| 2611.36480 — Ternix: Learning and Deploying Ternary Language Models with Shared Scaling | [Read analysis](2611.36480.md) |
| 2611.36935 — G-Skill: Graph-Grounded Skill Evolution for Agentic Reinforcement Learning | [Read analysis](2611.36935.md) |
| 2611.36888 — DSArena: Evaluating LLMs as Data Science Agents through Human Preferences | [Read analysis](2611.36888.md) |
| 2611.30728 — Same Seed, Different Picture? Deciding Early at Low Resolution for Seed-Faithful Few-Step Flow Sampling | [Read analysis](2611.30728.md) |
| 2611.35430 — TACO-Zero: Zero-Shot Multi-Reference Compositional Video Editing | [Read analysis](2611.35430.md) |
| 2611.26722 — TOUMAII: A 4.5M-Pair Tool-Calling Preference Dataset and Its Source-Agnostic Generator | [Read analysis](2611.26722.md) |
| 2611.36436 — Learning to Persist in Visual Search | [Read analysis](2611.36436.md) |
| 2611.37090 — FantasyEvo: Self-Evolving Harnesses for Physically Faithful Video Generation | [Read analysis](2611.37090.md) |
| 2611.35465 — VideoNPC: Agentic Navigation with Multimodal Memory and Predictive Control for Long-Video Understanding | [Read analysis](2611.35465.md) |
| 2611.37957 — MultiVerse: A Trustworthy Tool-Use Benchmark for Real-World Task Delegation under Harnesses | [Read analysis](2611.37957.md) |
| 2611.37946 — Jojo4D: Bundle Adjustment Strikes Back in Dynamic Scenes | [Read analysis](2611.37946.md) |
| 2611.34627 — DecisionReplay: A Corpus and Offline Simulator for Ensembling Decision Models | [Read analysis](2611.34627.md) |
| 2611.35051 — Measuring Answer-Gate Selection in Multimodal Self-Training: Held-Out Accuracy on Generated Counting Tasks | [Read analysis](2611.35051.md) |
| 2611.35119 — Metric 4D Modeling for Embodied Perception | [Read analysis](2611.35119.md) |
| 2611.36185 — Effects of Structural Reward Shaping on Biophysical Properties in RL-Trained Plasmid Generators | [Read analysis](2611.36185.md) |
| 2611.34430 — One Representation to Rule Them All -- Open-Vocabulary Change Detection from Text or Visual Examples | [Read analysis](2611.34430.md) |
| 2611.36048 — VASP: Visual-anchored Agent for Scientific Poster Generation | [Read analysis](2611.36048.md) |
| 2611.35260 — Data Center Constructions in the United States: When and How does Local Resistance Succeed? | [Read analysis](2611.35260.md) |
| 2611.25214 — Steering Automated Scientific Discovery via Audited Epistemic Exploration | [Read analysis](2611.25214.md) |
| 2611.35700 — RawMoment: Recovering the Sharp Moment via Generative RAW-to-RGB Deblurring | [Read analysis](2611.35700.md) |
| 2611.31740 — LeanWAM: Learning Latent World Action Models from Frozen Video Models | [Read analysis](2611.31740.md) |
| 2611.35787 — Latent Prior GANs: Adversarial Learning for Targeted Generation-Time Decoder Finetuning | [Read analysis](2611.35787.md) |
| 2611.33474 — Streaming Tax: Can Streaming VLMs Replace Their Offline Parents? | [Read analysis](2611.33474.md) |
| 2611.37526 — Platonic Representations under Lossy Observations: Reliability-Corrected Estimation of Cross-Modal Alignment | [Read analysis](2611.37526.md) |
| 2611.37018 — A Mutual Information Perspective on Combining Sample-Wise and Feature-Wise Contrastive Learning | [Read analysis](2611.37018.md) |
| 2611.33560 — Skeptic: Grounding Failure Diagnosis for Robot Skill Discovery | [Read analysis](2611.33560.md) |
| 2611.36361 — SAVE-WAM: Speculative Action Verification with Environment Feedback for Asynchronous World-Action Models | [Read analysis](2611.36361.md) |
| 2611.36203 — StereoHand: Geometry-Aware Hand Motion Reconstruction from Egocentric Stereo Videos | [Read analysis](2611.36203.md) |
| 2611.35672 — You CAN Teach an Old Model New Tricks: Domain Adaptation via Complementary Subspace Expansion | [Read analysis](2611.35672.md) |
| 2611.37461 — FlowSurf4D: Dynamic Surface Reconstruction with Dense Correspondences from Multi-View Video | [Read analysis](2611.37461.md) |
| 2611.36394 — ArtReveal: Articulated Object Generation with Progressive Updates to Newly Revealed Structure | [Read analysis](2611.36394.md) |
| 2611.33296 — CoSMo: A Compact Spectral Space of Body Motion in Video | [Read analysis](2611.33296.md) |
| 2611.03850 — RoboScope Kit: Unified Interfaces for Fast and Scalable Embodied-AI Evaluation | [Read analysis](2611.03850.md) |
| 2611.29798 — Revisiting RadioGalaxyNET: modern detectors for radio galaxy detection and host identification | [Read analysis](2611.29798.md) |

## Current papers without a published edge

- [2611.35081](2611.35081.md)
- [2611.32172](2611.32172.md)
- [2611.37375](2611.37375.md)
- [2611.36545](2611.36545.md)
- [2611.34043](2611.34043.md)
- [2611.36564](2611.36564.md)
- [2611.29912](2611.29912.md)
- [2611.35765](2611.35765.md)
- [2611.37854](2611.37854.md)
- [2611.38444](2611.38444.md)
- [2611.36484](2611.36484.md)
- [2611.35735](2611.35735.md)
- [2611.37846](2611.37846.md)
- [2611.36099](2611.36099.md)
- [2611.32660](2611.32660.md)
- [2611.35782](2611.35782.md)
- [2611.35690](2611.35690.md)
- [2611.36327](2611.36327.md)
- [2611.34529](2611.34529.md)
- [2611.26835](2611.26835.md)
- [2611.37118](2611.37118.md)
- [2611.37898](2611.37898.md)
- [2611.37942](2611.37942.md)
- [2611.36565](2611.36565.md)
- [2611.36480](2611.36480.md)
- [2611.36935](2611.36935.md)
- [2611.36888](2611.36888.md)
- [2611.35430](2611.35430.md)
- [2611.26722](2611.26722.md)
- [2611.35465](2611.35465.md)
- [2611.34627](2611.34627.md)
- [2611.35051](2611.35051.md)
- [2611.35119](2611.35119.md)
- [2611.36185](2611.36185.md)
- [2611.34430](2611.34430.md)
- [2611.36048](2611.36048.md)
- [2611.35260](2611.35260.md)
- [2611.25214](2611.25214.md)
- [2611.35700](2611.35700.md)
- [2611.35787](2611.35787.md)
- [2611.37526](2611.37526.md)
- [2611.37018](2611.37018.md)
- [2611.35672](2611.35672.md)
- [2611.36394](2611.36394.md)
- [2611.33296](2611.33296.md)
- [2611.29798](2611.29798.md)

---

[Support these research summaries on Buy Me a Coffee](https://buymeacoffee.com/vollero)
