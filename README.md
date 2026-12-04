# Muhammad Atashi

I build and maintain Python tooling and reference systems for LLM infrastructure: inference-change evaluation, agent authorization and release gates, and durable handling of external side effects. My portfolio is at [muhammad-atashi.pages.dev](https://muhammad-atashi.pages.dev), and my published packages are listed on [PyPI](https://pypi.org/user/ScholarTensor/).

## Research & Reference Systems

### [transformer-backward-pass](https://github.com/TensorScholar/transformer-backward-pass)

Deterministic CPU PyTorch/NumPy reference and numerical verification suite for a Pre-RMSNorm autoregressive decoder (RoPE, SwiGLU, grouped-query attention). Validates gradient derivations, numerical stability, and memory contracts across 17 modular stages using `float64` PyTorch `autograd` parity checks, central finite-difference sweeps, and silent-bug mutation controls.

### [llmlab](https://github.com/TensorScholar/llmlab)

Local-first reference platform for LLM serving and durable agent execution on Python 3.11+ and PostgreSQL 16. Implements runtime tracing contracts, KV-cache and roofline analysis, load generation and capacity planning, serving architectures, and crash-safe multi-agent orchestration without cloud dependencies.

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
