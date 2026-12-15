# Paper relationship graph — 2026-12-14

> [← Daily summary](../2026-12-14.md)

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
  c2["2612.17072"]
  c9["2612.18226"]
  c10["2612.18769"]
  c12["2612.13193"]
  c15["2612.16349"]
  c17["2612.03355"]
  c18["2612.18631"]
  c19["2612.17597"]
  c24["2612.15199"]
  c26["2612.17342"]
  c27["2612.18396"]
  c28["2612.12443"]
  c29["2612.17741"]
  c30["2612.18685"]
  c31["2612.15773"]
  c35["2612.18043"]
  c37["2612.15898"]
  c41["2612.16782"]
  c44["2612.09104"]
  c46["2612.03212"]
  c28 ---|"Shared problem · High"| c29
  c27 ---|"Shared method · High"| c44
  c15 ---|"Shared method · High"| c18
  c19 ---|"Shared method · High"| c31
  c17 ---|"Shared method · High"| c37
  c2 ---|"Shared method · High"| c12
  c9 ---|"Shared method · High"| c24
  c30 ---|"Shared limitation · High"| c41
  c26 -.->|"Enabling dependency · Medium"| c30
  c37 -.->|"Method transfer · Medium"| c2
  c10 -.->|"Method transfer · Medium"| c35
  c24 -.-|"Follow-up opportunity · Medium"| c46
```

| Source paper | Target paper | Relationship | Direction | Confidence |
| --- | --- | --- | --- | --- |
| [2612.12443](2612.12443.md) | [2612.17741](2612.17741.md) | Shared problem | Not directional | High |
| [2612.09104](2612.09104.md) | [2612.18396](2612.18396.md) | Shared method | Not directional | High |
| [2612.16349](2612.16349.md) | [2612.18631](2612.18631.md) | Shared method | Not directional | High |
| [2612.15773](2612.15773.md) | [2612.17597](2612.17597.md) | Shared method | Not directional | High |
| [2612.03355](2612.03355.md) | [2612.15898](2612.15898.md) | Shared method | Not directional | High |
| [2612.13193](2612.13193.md) | [2612.17072](2612.17072.md) | Shared method | Not directional | High |
| [2612.15199](2612.15199.md) | [2612.18226](2612.18226.md) | Shared method | Not directional | High |
| [2612.16782](2612.16782.md) | [2612.18685](2612.18685.md) | Shared limitation | Not directional | High |
| [2612.17342](2612.17342.md) | [2612.18685](2612.18685.md) | Enabling dependency | Source → target | Medium |
| [2612.15898](2612.15898.md) | [2612.17072](2612.17072.md) | Method transfer | Source → target | Medium |
| [2612.18769](2612.18769.md) | [2612.18043](2612.18043.md) | Method transfer | Source → target | Medium |
| [2612.03212](2612.03212.md) | [2612.15199](2612.15199.md) | Follow-up opportunity | Not directional | Medium |

## Connections to previously seen papers

_The visual diagram is omitted because this graph is too large or dense for a readable snapshot; every edge remains in the table below._

| New paper | Previously seen paper | First seen by service | Relationship | Technical direction | Confidence |
| --- | --- | --- | --- | --- | --- |
| [2612.03212](2612.03212.md) | 2611.38517 ([Hugging Face](https://huggingface.co/papers/2611.38517) · [arXiv](https://arxiv.org/abs/2611.38517)) | 2026-12-01 | Shared method | Not directional | High |
| [2612.09104](2612.09104.md) | 2611.30597 ([Hugging Face](https://huggingface.co/papers/2611.30597) · [arXiv](https://arxiv.org/abs/2611.30597)) | 2026-11-24 | Enabling dependency | Previous → new | High |
| [2612.09104](2612.09104.md) | 2612.08887 ([Hugging Face](https://huggingface.co/papers/2612.08887) · [arXiv](https://arxiv.org/abs/2612.08887)) | 2026-12-08 | Follow-up opportunity | Not directional | High |
| [2612.12697](2612.12697.md) | 2612.13358 ([Hugging Face](https://huggingface.co/papers/2612.13358) · [arXiv](https://arxiv.org/abs/2612.13358)) | 2026-12-09 | Shared method | Not directional | High |
| [2612.13193](2612.13193.md) | 2611.34778 ([Hugging Face](https://huggingface.co/papers/2611.34778) · [arXiv](https://arxiv.org/abs/2611.34778)) | 2026-12-04 | Shared method | Not directional | High |
| [2612.14598](2612.14598.md) | 2611.36290 ([Hugging Face](https://huggingface.co/papers/2611.36290) · [arXiv](https://arxiv.org/abs/2611.36290)) | 2026-12-02 | Shared problem | Not directional | High |
| [2612.14829](2612.14829.md) | 2612.13684 ([Hugging Face](https://huggingface.co/papers/2612.13684) · [arXiv](https://arxiv.org/abs/2612.13684)) | 2026-12-09 | Shared problem | Not directional | High |
| [2612.15490](2612.15490.md) | 2612.11333 ([Hugging Face](https://huggingface.co/papers/2612.11333) · [arXiv](https://arxiv.org/abs/2612.11333)) | 2026-12-09 | Shared evaluation | Not directional | High |
| [2612.15909](2612.15909.md) | 2611.24408 ([Hugging Face](https://huggingface.co/papers/2611.24408) · [arXiv](https://arxiv.org/abs/2611.24408)) | 2026-11-19 | Method transfer | Previous → new | High |
| [2612.16349](2612.16349.md) | 2611.32562 ([Hugging Face](https://huggingface.co/papers/2611.32562) · [arXiv](https://arxiv.org/abs/2611.32562)) | 2026-12-04 | Shared method | Not directional | High |
| [2612.16782](2612.16782.md) | 2612.13005 ([Hugging Face](https://huggingface.co/papers/2612.13005) · [arXiv](https://arxiv.org/abs/2612.13005)) | 2026-12-09 | Shared method | Not directional | High |
| [2612.18943](2612.18943.md) | 2612.12225 ([Hugging Face](https://huggingface.co/papers/2612.12225) · [arXiv](https://arxiv.org/abs/2612.12225)) | 2026-12-09 | Shared method | Not directional | High |

## Current paper key

| Paper | Analysis |
| --- | --- |
| 2612.16318 — LingSante-3.1-flash: Pushing the Frontier of Medical Intelligence | [Read analysis](2612.16318.md) |
| 2612.17072 — From My Robot to Yours: Turning Local Experience into Transferable Robot Skills | [Read analysis](2612.17072.md) |
| 2612.18627 — Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces | [Read analysis](2612.18627.md) |
| 2612.17541 — Benchmarking and Improving Robot Policies under Timing Shifts of Uncontrolled Partners | [Read analysis](2612.17541.md) |
| 2612.18985 — Action-Conditioned Video World Model as a Generalist Robotic Data Platform | [Read analysis](2612.18985.md) |
| 2612.10413 — SuperArt: Articulated Object Decomposition with Consistent Superquadrics | [Read analysis](2612.10413.md) |
| 2612.15490 — StreamJIT: Duplex inference for Timely Proactive Video Interaction | [Read analysis](2612.15490.md) |
| 2612.18943 — Qwen-Image-2.1: A General, Fast, and Strong Open Image Generation Foundation Model | [Read analysis](2612.18943.md) |
| 2612.18226 — CoWISE: Jointly Training LLM Agents and World Models to Express and Use World Information | [Read analysis](2612.18226.md) |
| 2612.18769 — RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recursive Self-Improvement | [Read analysis](2612.18769.md) |
| 2612.09384 — SiliconCoder: Learning to Code Professionally across the Semiconductor Design Flow | [Read analysis](2612.09384.md) |
| 2612.13193 — Robota-RSI: Toward Unified Harness Pre-Training, Consolidation, and Post-Training for Robot-Use Agents | [Read analysis](2612.13193.md) |
| 2612.18324 — WaveRL: Reinforcement Learning for Expressive Speech Distillation in Large Audio Language Models | [Read analysis](2612.18324.md) |
| 2612.16368 — ResiSight: Adapting Decoders to Visual Token Compression via On-Policy Self-Distillation | [Read analysis](2612.16368.md) |
| 2612.16349 — Frame Attention: Frame-Aware Sparse Attention for Efficient Video Diffusion | [Read analysis](2612.16349.md) |
| 2612.03282 — Harnessing Intact Semantic Representation for Discrete Visual Generation | [Read analysis](2612.03282.md) |
| 2612.03355 — LatentCommBench: Benchmarking and Diagnosing Latent Communication in Multi-Agent LLM Systems | [Read analysis](2612.03355.md) |
| 2612.18631 — Can We Linearize Transformers without Training? An Analysis of Random Feature Approximation for Attention Maps | [Read analysis](2612.18631.md) |
| 2612.17597 — EfficientJev: Data-Free Typed Decision Acceleration with Binary Balanced Permutations | [Read analysis](2612.17597.md) |
| 2612.18003 — Self-Awareness in Frontier Language Models | [Read analysis](2612.18003.md) |
| 2612.12662 — Vibrics: Evaluating, Diagnosing, and Refining Video Generation Pipelines | [Read analysis](2612.12662.md) |
| 2612.14829 — X-Live: Concurrent Speaking and Acting in Real-Time Voice Agents | [Read analysis](2612.14829.md) |
| 2612.12533 — AnyTool-Agent: API-Guided Tool Use for Data-Scarce Ecosystems via Execution-Grounded Policy Optimization | [Read analysis](2612.12533.md) |
| 2612.15199 — DejaWorld: Scaling Action-Conditioned World Models through In-Context Dynamics Grounding | [Read analysis](2612.15199.md) |
| 2612.13771 — Async Attention | [Read analysis](2612.13771.md) |
| 2612.17342 — MAGE: Metric Agentic Geometry Estimation using Accidental Rulers | [Read analysis](2612.17342.md) |
| 2612.18396 — Σ-0: Learning Humanoid Dexterous Whole-Body Manipulation from Any Demonstration | [Read analysis](2612.18396.md) |
| 2612.12443 — ProbTraj: Benchmarking and Post-Training for Probabilistic Forecasting | [Read analysis](2612.12443.md) |
| 2612.17741 — SwingState: Benchmarking How AI Forecasters Search, Revise and Commit to Decisions | [Read analysis](2612.17741.md) |
| 2612.18685 — Mosaic4D: Ray-Anchored 4D Mesh Generation | [Read analysis](2612.18685.md) |
| 2612.15773 — DecisionScore: Exploring Decision Models for Summarization Evaluation | [Read analysis](2612.15773.md) |
| 2612.17323 — Thinking with Spatial Evidence: 3D-Grounded Evidence Learning for Video Spatial Understanding | [Read analysis](2612.17323.md) |
| 2612.18167 — MolParser-2-Evolving: A Self-Evolving OCSR System without Human Annotation | [Read analysis](2612.18167.md) |
| 2612.12697 — Loxi-Edit: Real-Time Reference-Guided Character Replacement for Live Video Streams | [Read analysis](2612.12697.md) |
| 2612.18043 — Practice to Recover, Learn to Practice: Recursive Self-Improvement of Assembly Recovery through Real-to-Sim Practice | [Read analysis](2612.18043.md) |
| 2612.14598 — VistaSpec: Preventing Speculative Decoding Degradation in Long-Horizon Multimodal Agents | [Read analysis](2612.14598.md) |
| 2612.15898 — Agentic Skill Attribution via Causal Graph Discovery | [Read analysis](2612.15898.md) |
| 2612.15909 — Self-Supervised Camera-Controllable World Models with Latent Transform Attention | [Read analysis](2612.15909.md) |
| 2612.18451 — Config2Weights: Generating LLM Initializations from Architecture Configurations | [Read analysis](2612.18451.md) |
| 2612.16826 — EvidenceQuest: A Woven, Deterministically Graded Benchmark for Reproducible Evaluations of Web Agents | [Read analysis](2612.16826.md) |
| 2612.16782 — Grog3D: 3D Grounded Generation of Complete Scenes from Sparse Views | [Read analysis](2612.16782.md) |
| 2612.18922 — TRACER: Dual Evidence Modeling for Generalizable Image Forgery Detection | [Read analysis](2612.18922.md) |
| 2612.17179 — From Coverage to Checking: A Post-Training Recipe for SystemVerilog Testbench Stimulus and Checking | [Read analysis](2612.17179.md) |
| 2612.09104 — JEV-WAM: In-Context Learning from Human Ego Demonstrations | [Read analysis](2612.09104.md) |
| 2612.02471 — Language Models Under False Lean 4 Reports: Initial Decisions and Final Proofs | [Read analysis](2612.02471.md) |
| 2612.03212 — Not Where You Think: Which Steps Matter to Robot Policies | [Read analysis](2612.03212.md) |
| 2612.13924 — PatchlessBench: Can Coding Agents Spot High-Severity Fixes Inside the Patchless Window? | [Read analysis](2612.13924.md) |
| 2612.13763 — Can AI Agents Repair Patient World Models? | [Read analysis](2612.13763.md) |

## Current papers without a published edge

- [2612.16318](2612.16318.md)
- [2612.18627](2612.18627.md)
- [2612.17541](2612.17541.md)
- [2612.18985](2612.18985.md)
- [2612.10413](2612.10413.md)
- [2612.09384](2612.09384.md)
- [2612.18324](2612.18324.md)
- [2612.16368](2612.16368.md)
- [2612.03282](2612.03282.md)
- [2612.18003](2612.18003.md)
- [2612.12662](2612.12662.md)
- [2612.12533](2612.12533.md)
- [2612.13771](2612.13771.md)
- [2612.17323](2612.17323.md)
- [2612.18167](2612.18167.md)
- [2612.18451](2612.18451.md)
- [2612.16826](2612.16826.md)
- [2612.18922](2612.18922.md)
- [2612.17179](2612.17179.md)
- [2612.02471](2612.02471.md)
- [2612.13924](2612.13924.md)
- [2612.13763](2612.13763.md)

---

[Support these research summaries on Buy Me a Coffee](https://buymeacoffee.com/vollero)
