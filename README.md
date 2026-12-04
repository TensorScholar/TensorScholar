<h1 align="center">TensorScholar</h1>

<p align="center">
  <strong>Deterministic gates for AI systems that spend money, mutate state, or ship answers.</strong><br>
  Six standalone Python packages—no hosted control plane, no LLM judges, no guesswork.
</p>

A model swap passes your eval suite, then triples the invoice on silent retries. A three-line permission PR lands ahead of a review rule and turns `require_approval` into `allow`. A refund worker crashes mid-flight and a blind retry pays the customer twice.

Standard tooling—dashboard averages, raw `git diff`, naive retries, and ungrounded RAG—lets those failures pass silently. TensorScholar builds small, independently installable CLI and Python packages that guard each boundary locally or in CI and leave an inspectable artifact behind.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/stack-map-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/stack-map-light.svg">
    <img alt="TensorScholar tools across system change, action authorization, and response grounding" src="assets/stack-map-light.svg" width="820">
  </picture>
</p>

## The six packages

| Package | When to reach for it | PyPI | CI |
| --- | --- | --- | --- |
| [`inferenceledger`](https://github.com/TensorScholar/inferenceledger) | Migrating a model or provider—catch cost spikes, retry-tail latency regressions, and unpriced failures | [`inferenceledger`](https://pypi.org/project/inferenceledger/) | [![inferenceledger CI](https://github.com/TensorScholar/inferenceledger/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TensorScholar/inferenceledger/actions/workflows/ci.yml) |
| [`decisionlock`](https://github.com/TensorScholar/decisionlock) | Guarding side-effecting MCP calls—bind live digests and credential ceilings, reconcile before retrying | [`decisionlock`](https://pypi.org/project/decisionlock/) | [![decisionlock validation](https://github.com/TensorScholar/decisionlock/actions/workflows/self-hosted-validation.yml/badge.svg?branch=main)](https://github.com/TensorScholar/decisionlock/actions/workflows/self-hosted-validation.yml) |
| [`permitdiff`](https://github.com/TensorScholar/permitdiff) | Reviewing agent permission PRs—catch rule-ordering approval bypasses and silent scope widening in CI | [`permitdiff`](https://pypi.org/project/permitdiff/) | [![permitdiff CI](https://github.com/TensorScholar/permitdiff/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TensorScholar/permitdiff/actions/workflows/ci.yml) |
| [`proofdiff`](https://github.com/TensorScholar/proofdiff) | Gating prompt or tool-schema edits—replay paired traces offline and emit a checksummed verdict | [`proofdiff`](https://pypi.org/project/proofdiff/) | [![proofdiff CI](https://github.com/TensorScholar/proofdiff/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TensorScholar/proofdiff/actions/workflows/ci.yml) |
| [`claimseal`](https://github.com/TensorScholar/claimseal) | Filling security questionnaires or RFPs—draft strictly from excerpts and re-verify reviews at export | [`claimseal`](https://pypi.org/project/claimseal/) | [![claimseal CI](https://github.com/TensorScholar/claimseal/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TensorScholar/claimseal/actions/workflows/ci.yml) |
| [`casecommit`](https://github.com/TensorScholar/casecommit) | Automating refunds or support actions—persist write-ahead claims and reconcile after crashes | [`casecommit`](https://pypi.org/project/casecommit/) | [![casecommit CI](https://github.com/TensorScholar/casecommit/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TensorScholar/casecommit/actions/workflows/ci.yml) |

## Install

Install any single package on its own, or all six together on Python 3.11 or 3.12 (`inferenceledger` does not yet support Python 3.13+):

```bash
python -m pip install inferenceledger decisionlock permitdiff proofdiff claimseal casecommit
```

## Shared design habits

- **Predeclare the gate.** Thresholds and policies are fixed before running, never tuned after seeing output.
- **Keep missing evidence visible.** Unknown outcomes stay `unknown`, unpriced calls stay `null`, and unsupported questions stay `unanswerable`—never coerced into success or `$0.00`.
- **Leave a local, verifiable artifact.** Every tool writes evidence you can inspect offline without trusting a hosted dashboard.

## Current Scope

These six packages are independent early releases and release candidates with no hosted control plane and no requirement to adopt the full set. Passing CI and local demos verify package contracts rather than external pilots or production guarantees—see each repository's `Current Scope` section for its exact status and limits.

<p align="center">
  <sub>Maintained by <a href="https://github.com/TensorScholar">TensorScholar</a>.</sub>
</p>
