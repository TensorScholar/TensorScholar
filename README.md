# Muhammad Atashi

I build verifiable LLM systems: numerical and memory correctness in Transformer internals, and deterministic runtime and release controls for models and agents.<br>
The shared discipline is explicit contracts, reproducible evidence, bounded authority, and failure handling under retries, crashes, and partial state.

[Portfolio](https://muhammad-atashi.pages.dev) · [PyPI](https://pypi.org/user/ScholarTensor/) · [Contact](https://muhammad-atashi.pages.dev/about#contact)

## Research & Reference Systems

**[transformer-backward-pass](https://github.com/TensorScholar/transformer-backward-pass)** — Deterministic CPU reference for a Pre-RMSNorm decoder with RoPE, SwiGLU, and grouped-query attention. `float64` autograd parity, central finite differences, and mutation controls verify vector-Jacobian products; tiled-attention tests check numerical stability and SRAM/HBM memory contracts across 17 stages.

**[llmlab](https://github.com/TensorScholar/llmlab)** — Local-first LLM serving and durable execution reference on Python 3.11+ and PostgreSQL 16. Combines KV-cache and roofline models, load and capacity testing, and runtime tracing with crash-safe multi-agent orchestration; CI runs `mypy --strict` and a PostgreSQL-backed suite.

## Open-Source Packages

| Package | Focus | PyPI | CI |
| --- | --- | --- | --- |
| [`inferenceledger`](https://github.com/TensorScholar/inferenceledger) | Inference-change evidence, contract gates, and cost reconciliation | [PyPI](https://pypi.org/project/inferenceledger/) | [![inferenceledger CI](https://github.com/TensorScholar/inferenceledger/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TensorScholar/inferenceledger/actions/workflows/ci.yml) |
| [`decisionlock`](https://github.com/TensorScholar/decisionlock) | Fail-closed MCP authorization, bounded credentials, and retry reconciliation | [PyPI](https://pypi.org/project/decisionlock/) | [![decisionlock CI](https://github.com/TensorScholar/decisionlock/actions/workflows/self-hosted-validation.yml/badge.svg?branch=main)](https://github.com/TensorScholar/decisionlock/actions/workflows/self-hosted-validation.yml) |
| [`permitdiff`](https://github.com/TensorScholar/permitdiff) | Authority-expansion analysis for agent permission changes | [PyPI](https://pypi.org/project/permitdiff/) | [![permitdiff CI](https://github.com/TensorScholar/permitdiff/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TensorScholar/permitdiff/actions/workflows/ci.yml) |
| [`proofdiff`](https://github.com/TensorScholar/proofdiff) | Contract-based trace replay and behavioral release gates | [PyPI](https://pypi.org/project/proofdiff/) | [![proofdiff CI](https://github.com/TensorScholar/proofdiff/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TensorScholar/proofdiff/actions/workflows/ci.yml) |
| [`claimseal`](https://github.com/TensorScholar/claimseal) | Evidence-bound external claims with digest-checked review | [PyPI](https://pypi.org/project/claimseal/) | [![claimseal CI](https://github.com/TensorScholar/claimseal/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TensorScholar/claimseal/actions/workflows/ci.yml) |
| [`casecommit`](https://github.com/TensorScholar/casecommit) | Durable external-effect claims with approval gates and crash reconciliation | [PyPI](https://pypi.org/project/casecommit/) | [![casecommit CI](https://github.com/TensorScholar/casecommit/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TensorScholar/casecommit/actions/workflows/ci.yml) |
