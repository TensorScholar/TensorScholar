<h1 align="center">TensorScholar</h1>

<p align="center">
  <strong>Deterministic gates for system changes, actions, and generated answers.</strong><br>
  Six independent Python packages for decisions that need inspectable evidence.
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/stack-map-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/stack-map-light.svg">
    <img alt="TensorScholar tools across system change, action authorization, and response grounding" src="assets/stack-map-light.svg" width="820">
  </picture>
</p>

A model upgrade can pass an aggregate eval and still breach a latency ceiling. A permission edit can look cosmetic while granting a new write scope. A generated answer can read well without a source that supports it. Reviewing each decision requires a record of its inputs, policy, and evidence.

TensorScholar addresses those decision points with separately installable tools. Apply one to a specific decision, evaluate its declared policy, and retain the resulting artifact. There is no hosted control plane and no requirement to adopt all six.

## The stack

| Tool | Decision boundary | Package | CI |
| --- | --- | --- | --- |
| [`inferenceledger`](https://github.com/TensorScholar/inferenceledger) | Whether a model, provider, or execution-policy change satisfies predeclared workload gates | [`inferenceledger`](https://pypi.org/project/inferenceledger/) | [![inferenceledger CI](https://github.com/TensorScholar/inferenceledger/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TensorScholar/inferenceledger/actions/workflows/ci.yml) |
| [`decisionlock`](https://github.com/TensorScholar/decisionlock) | Whether an agent tool call stays within a decision-bound credential ceiling and leaves execution evidence | [`decisionlock`](https://pypi.org/project/decisionlock/) | [![decisionlock validation](https://github.com/TensorScholar/decisionlock/actions/workflows/self-hosted-validation.yml/badge.svg?branch=main)](https://github.com/TensorScholar/decisionlock/actions/workflows/self-hosted-validation.yml) |
| [`permitdiff`](https://github.com/TensorScholar/permitdiff) | Whether an agent permission diff expands authority beyond the allowed change | [`permitdiff`](https://pypi.org/project/permitdiff/) | [![permitdiff CI](https://github.com/TensorScholar/permitdiff/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TensorScholar/permitdiff/actions/workflows/ci.yml) |
| [`proofdiff`](https://github.com/TensorScholar/proofdiff) | Whether manifest changes and paired fixture traces produce `PASS`, `REVIEW`, or `BLOCK` under a declared policy | [`proofdiff`](https://pypi.org/project/proofdiff/) | [![proofdiff CI](https://github.com/TensorScholar/proofdiff/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TensorScholar/proofdiff/actions/workflows/ci.yml) |
| [`claimseal`](https://github.com/TensorScholar/claimseal) | Whether a questionnaire answer is bound to applicable evidence, exact review, and unchanged source identity before export | [`claimseal`](https://pypi.org/project/claimseal/) | [![claimseal CI](https://github.com/TensorScholar/claimseal/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TensorScholar/claimseal/actions/workflows/ci.yml) |
| [`casecommit`](https://github.com/TensorScholar/casecommit) | Whether a support action has the required evidence and approval, then how an ambiguous provider result is reconciled | [`casecommit`](https://pypi.org/project/casecommit/) | [![casecommit CI](https://github.com/TensorScholar/casecommit/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/TensorScholar/casecommit/actions/workflows/ci.yml) |

## Start with one boundary

- **Changing a model or provider?** Start with [`inferenceledger`](https://github.com/TensorScholar/inferenceledger) for paired workload evidence and predeclared change gates.
- **Authorizing an MCP tool call?** Start with [`decisionlock`](https://github.com/TensorScholar/decisionlock) for credential ceilings bound to a specific decision.
- **Reviewing agent permissions?** Start with [`permitdiff`](https://github.com/TensorScholar/permitdiff) for a CI-ready diff and explicit escalation findings.

## Install

Use Python 3.11 or 3.12 for the combined install; `inferenceledger` currently does not support Python 3.13+.

```bash
python -m pip install inferenceledger decisionlock permitdiff proofdiff claimseal casecommit
```

Each package also installs on its own. Its repository documents the exact CLI, fixtures, and evidence boundary.

## Shared rules

- **Predeclare the decision rule.** Do not choose thresholds after seeing the result.
- **Keep missing evidence visible.** Unknown, unsupported, and unpriced are not converted into success or zero.
- **Preserve the artifact.** A reviewer should be able to inspect what was evaluated and why the gate returned its verdict.
- **Separate engineering checks from deployment evidence.** A passing test suite is not an external pilot, a customer result, or a production guarantee.

<p align="center">
  <sub>Maintained by <a href="https://github.com/TensorScholar">TensorScholar</a>. Read each repository for its implemented scope and verification evidence.</sub>
</p>
