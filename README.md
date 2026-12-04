# Muhammad Atashi

I build and maintain Python tooling for LLM runtime systems: inference-change evaluation, agent authorization and release gates, and durable handling of external side effects. I also write technical book chapters and proposals on transformer internals and production LLM systems; my portfolio is at [muhammad-atashi.pages.dev](https://muhammad-atashi.pages.dev), and my published packages are listed on [PyPI](https://pypi.org/user/ScholarTensor/).

## Book Proposal & Submitted Chapters

The two repositories below accompany two submitted book chapters and a book proposal. They distribute executable companion material and vector figures only; no manuscript chapters are hosted publicly.

### [transformer-backward-pass](https://github.com/TensorScholar/transformer-backward-pass)

Companion PyTorch verification suite for *The Transformer Backward Pass: Derivations, Numerics, and Memory Contracts from Autograd to Tiled Attention*. It ships a deterministic CPU reference implementation of a frozen 29-ID Pre-RMSNorm autoregressive decoder (RoPE, SwiGLU, grouped-query attention), per-chapter verification scripts for Chapters 1–17, a `pytest` reconciliation suite, and vector figures. Derivations and numerics are checked along three axes: `float64` parity against PyTorch `autograd`, central finite-difference sweeps, and silent-bug mutation controls.

### [llmlab](https://github.com/TensorScholar/llmlab)

Companion reference platform for *Inside Production LLM Systems: Engineering Latency, Cost, Reliability, and Security for Production AI Infrastructure*. It provides runnable implementations for Part 1 (Chapters 1–4: tracing and runtime contracts, KV-cache and roofline analysis, load generation and capacity planning, serving architectures) and for Chapter 10 (durable and multi-agent execution), on Python 3.11+ with PostgreSQL 16, local-first and without cloud dependencies.

## Open-Source Packages

Six standalone Python packages. Each one installs and runs on its own; none requires a hosted control plane.

| Package | Focus | PyPI | CI |
| --- | --- | --- | --- |
| [`inferenceledger`](https://github.com/TensorScholar/inferenceledger) | Paired workload evidence, attempt-level cost reconciliation, and predeclared change gates for model and provider migrations. | [`inferenceledger`](https://pypi.org/project/inferenceledger/) | [![inferenceledger CI](https://github.com/TensorScholar/inferenceledger/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TensorScholar/inferenceledger/actions/workflows/ci.yml) |
| [`decisionlock`](https://github.com/TensorScholar/decisionlock) | Signed decision receipts, credential ceilings, and reconcile-before-retry for side-effecting MCP calls. | [`decisionlock`](https://pypi.org/project/decisionlock/) | [![decisionlock CI](https://github.com/TensorScholar/decisionlock/actions/workflows/self-hosted-validation.yml/badge.svg?branch=main)](https://github.com/TensorScholar/decisionlock/actions/workflows/self-hosted-validation.yml) |
| [`permitdiff`](https://github.com/TensorScholar/permitdiff) | Scenario replay and static authority analysis for agent permission-policy changes. | [`permitdiff`](https://pypi.org/project/permitdiff/) | [![permitdiff CI](https://github.com/TensorScholar/permitdiff/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TensorScholar/permitdiff/actions/workflows/ci.yml) |
| [`proofdiff`](https://github.com/TensorScholar/proofdiff) | Offline contract-based trace replay and release gating for prompt, policy, and tool-schema changes. | [`proofdiff`](https://pypi.org/project/proofdiff/) | [![proofdiff CI](https://github.com/TensorScholar/proofdiff/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TensorScholar/proofdiff/actions/workflows/ci.yml) |
| [`claimseal`](https://github.com/TensorScholar/claimseal) | Excerpt-only drafting and digest-bound review for RFP and security-questionnaire answers. | [`claimseal`](https://pypi.org/project/claimseal/) | [![claimseal CI](https://github.com/TensorScholar/claimseal/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TensorScholar/claimseal/actions/workflows/ci.yml) |
| [`casecommit`](https://github.com/TensorScholar/casecommit) | Approval-gated support actions with write-ahead execution claims and crash reconciliation. | [`casecommit`](https://pypi.org/project/casecommit/) | [![casecommit CI](https://github.com/TensorScholar/casecommit/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TensorScholar/casecommit/actions/workflows/ci.yml) |

```bash
python -m pip install inferenceledger decisionlock permitdiff proofdiff claimseal casecommit
```

### Scope

The six packages are independent early releases and release candidates, and the set can be adopted one package at a time. Passing CI and the local demos verify package contracts rather than external pilots or production guarantees; each repository's `Current Scope` section states its own limits. The full set installs on Python 3.11 or 3.12, because `inferenceledger` does not yet support Python 3.13+.
