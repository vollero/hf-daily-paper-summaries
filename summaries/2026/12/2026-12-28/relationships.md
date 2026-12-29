# Paper relationship graph — 2026-12-28

> [← Daily summary](../2026-12-28.md)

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
  c1["2612.41456"]
  c3["2612.37610"]
  c4["2612.39241"]
  c6["2612.27098"]
  c7["2612.41334"]
  c8["2612.40783"]
  c10["2612.32646"]
  c11["2612.37753"]
  c12["2612.35525"]
  c13["2612.40707"]
  c14["2612.41448"]
  c15["2612.40750"]
  c17["2612.40423"]
  c18["2612.40471"]
  c19["2612.38166"]
  c21["2612.40950"]
  c14 ---|"Shared method · High"| c18
  c6 ---|"Follow-up opportunity · High"| c14
  c6 ---|"Shared problem · High"| c19
  c6 ---|"Shared method · High"| c15
  c12 ---|"Shared method · High"| c15
  c3 ---|"Shared method · High"| c8
  c4 -.->|"Method transfer · Medium"| c11
  c11 ---|"Shared method · High"| c13
  c7 ---|"Shared method · High"| c17
  c1 ---|"Shared problem · High"| c21
  c1 -.-|"Follow-up opportunity · Medium"| c10
  c7 -.->|"Method transfer · Medium"| c14
```

| Source paper | Target paper | Relationship | Direction | Confidence |
| --- | --- | --- | --- | --- |
| [2612.40471](2612.40471.md) | [2612.41448](2612.41448.md) | Shared method | Not directional | High |
| [2612.27098](2612.27098.md) | [2612.41448](2612.41448.md) | Follow-up opportunity | Not directional | High |
| [2612.27098](2612.27098.md) | [2612.38166](2612.38166.md) | Shared problem | Not directional | High |
| [2612.27098](2612.27098.md) | [2612.40750](2612.40750.md) | Shared method | Not directional | High |
| [2612.35525](2612.35525.md) | [2612.40750](2612.40750.md) | Shared method | Not directional | High |
| [2612.37610](2612.37610.md) | [2612.40783](2612.40783.md) | Shared method | Not directional | High |
| [2612.39241](2612.39241.md) | [2612.37753](2612.37753.md) | Method transfer | Source → target | Medium |
| [2612.37753](2612.37753.md) | [2612.40707](2612.40707.md) | Shared method | Not directional | High |
| [2612.40423](2612.40423.md) | [2612.41334](2612.41334.md) | Shared method | Not directional | High |
| [2612.40950](2612.40950.md) | [2612.41456](2612.41456.md) | Shared problem | Not directional | High |
| [2612.32646](2612.32646.md) | [2612.41456](2612.41456.md) | Follow-up opportunity | Not directional | Medium |
| [2612.41334](2612.41334.md) | [2612.41448](2612.41448.md) | Method transfer | Source → target | Medium |

## Connections to previously seen papers

_The visual diagram is omitted because this graph is too large or dense for a readable snapshot; every edge remains in the table below._

| New paper | Previously seen paper | First seen by service | Relationship | Technical direction | Confidence |
| --- | --- | --- | --- | --- | --- |
| [2612.40074](2612.40074.md) | 2611.02509 ([Hugging Face](https://huggingface.co/papers/2611.02509) · [arXiv](https://arxiv.org/abs/2611.02509)) | 2026-12-07 | Shared method | Not directional | High |
| [2612.37545](2612.37545.md) | 2612.24815 ([Hugging Face](https://huggingface.co/papers/2612.24815) · [arXiv](https://arxiv.org/abs/2612.24815)) | 2026-12-22 | Shared method | Not directional | High |
| [2612.38166](2612.38166.md) | 2612.04027 ([Hugging Face](https://huggingface.co/papers/2612.04027) · [arXiv](https://arxiv.org/abs/2612.04027)) | 2026-12-15 | Complementary | Not directional | High |
| [2612.27098](2612.27098.md) | 2612.12517 ([Hugging Face](https://huggingface.co/papers/2612.12517) · [arXiv](https://arxiv.org/abs/2612.12517)) | 2026-12-09 | Shared problem | Not directional | High |
| [2612.32646](2612.32646.md) | 2612.01173 ([Hugging Face](https://huggingface.co/papers/2612.01173) · [arXiv](https://arxiv.org/abs/2612.01173)) | 2026-12-03 | Shared evaluation | Not directional | High |
| [2612.37610](2612.37610.md) | 2612.15352 ([Hugging Face](https://huggingface.co/papers/2612.15352) · [arXiv](https://arxiv.org/abs/2612.15352)) | 2026-12-10 | Shared problem | Not directional | High |
| [2612.37753](2612.37753.md) | 2612.37373 ([Hugging Face](https://huggingface.co/papers/2612.37373) · [arXiv](https://arxiv.org/abs/2612.37373)) | 2026-12-23 | Follow-up opportunity | Not directional | High |
| [2612.39241](2612.39241.md) | 2612.01881 ([Hugging Face](https://huggingface.co/papers/2612.01881) · [arXiv](https://arxiv.org/abs/2612.01881)) | 2026-12-02 | Follow-up opportunity | Not directional | High |
| [2612.40471](2612.40471.md) | 2612.02329 ([Hugging Face](https://huggingface.co/papers/2612.02329) · [arXiv](https://arxiv.org/abs/2612.02329)) | 2026-12-04 | Complementary | Not directional | High |
| [2612.40783](2612.40783.md) | 2611.39431 ([Hugging Face](https://huggingface.co/papers/2611.39431) · [arXiv](https://arxiv.org/abs/2611.39431)) | 2026-12-01 | Method transfer | Previous → new | High |
| [2612.41448](2612.41448.md) | 2612.21728 ([Hugging Face](https://huggingface.co/papers/2612.21728) · [arXiv](https://arxiv.org/abs/2612.21728)) | 2026-12-15 | Shared problem | Not directional | High |
| [2612.41456](2612.41456.md) | 2612.18693 ([Hugging Face](https://huggingface.co/papers/2612.18693) · [arXiv](https://arxiv.org/abs/2612.18693)) | 2026-12-15 | Shared problem | Not directional | High |

## Current paper key

| Paper | Analysis |
| --- | --- |
| 2612.41456 — One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction | [Read analysis](2612.41456.md) |
| 2612.34357 — Angle-Scheduled Muon: Replacing Implicit Step Decay with an Explicit Schedule | [Read analysis](2612.34357.md) |
| 2612.37610 — Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent | [Read analysis](2612.37610.md) |
| 2612.39241 — Don't Just Flag Errors, Show Models a Way Forward - SteerGen: Steering LLM agents with data-temporal policies | [Read analysis](2612.39241.md) |
| 2612.37545 — Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training | [Read analysis](2612.37545.md) |
| 2612.27098 — Skydive Duo: Bridge, Don't Swallow -- Differentiable Latent Bridging for Drift-Free Multimodality and Full-Duplex Speech | [Read analysis](2612.27098.md) |
| 2612.41334 — NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale | [Read analysis](2612.41334.md) |
| 2612.40783 — Obs2Act: Co-Evolving Reusable Tools and Task Experience from Structured Execution Feedback | [Read analysis](2612.40783.md) |
| 2612.40074 — Love an Elephant, Write Larger Numbers: Subliminal Traces Carry the Meaning of a Trait | [Read analysis](2612.40074.md) |
| 2612.32646 — Towards Everyday Egocentric Assistants: Benchmarking Memory Across Recurring Daily Experiences | [Read analysis](2612.32646.md) |
| 2612.37753 — UniVA-Skill: A Full-Stack Agent Harness for Video Production Automation | [Read analysis](2612.37753.md) |
| 2612.35525 — TRACER: Temporal Response-Aware Calibration for Error Reduction in Quantized Causal World Models | [Read analysis](2612.35525.md) |
| 2612.40707 — BenchSage: Building Executable Agent Benchmarks from Plain-Language Requests | [Read analysis](2612.40707.md) |
| 2612.41448 — Motion World Models for Robot Control | [Read analysis](2612.41448.md) |
| 2612.40750 — UniLatent: Scalable Latent Alignment Across Heterogeneous Image and Video VAEs | [Read analysis](2612.40750.md) |
| 2612.40160 — Product Error Networks: A Deep Learning Framework for Probabilistic Bias Correction of Radar Rainfall Errors across CONUS | [Read analysis](2612.40160.md) |
| 2612.40423 — Where Ribs Meet Walls: Junction Evidence for CAD Agents on Partially Scanned Thin-Walled Parts | [Read analysis](2612.40423.md) |
| 2612.40471 — HOI-World: Joint Video and 4D Geometry Generation for Hand-Object Interaction | [Read analysis](2612.40471.md) |
| 2612.38166 — AF-JEV: Audio-Faithful JEV Models That Keep Listening as They Learn New Skills | [Read analysis](2612.38166.md) |
| 2612.27322 — MinervaE: Training an Open-Source Multilingual MoE with Two Pivot Languages | [Read analysis](2612.27322.md) |
| 2612.40950 — SIFT-4D: Learning Selective Transfer for Feed-forward 4D Reconstruction and Tracking in Real-world Videos | [Read analysis](2612.40950.md) |

## Current papers without a published edge

- [2612.34357](2612.34357.md)
- [2612.40160](2612.40160.md)
- [2612.27322](2612.27322.md)

---

[Support these research summaries on Buy Me a Coffee](https://buymeacoffee.com/vollero)
