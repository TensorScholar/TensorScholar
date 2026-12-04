<h1 align="center">TensorScholar</h1>

<p align="center">
  <strong>Deterministic governance for AI systems you have to defend.</strong>
</p>

<p align="center">
  Six packages, one contract: an action, a migration, or an answer is only trustworthy<br>
  if its evidence can be reconstructed.
</p>

<p align="center">
  <a href="https://pypi.org/project/inferenceledger/"><img src="https://img.shields.io/pypi/v/inferenceledger.svg?label=inferenceledger" alt="PyPI inferenceledger"></a>
  <a href="https://pypi.org/project/decisionlock/"><img src="https://img.shields.io/pypi/v/decisionlock.svg?label=decisionlock" alt="PyPI decisionlock"></a>
  <a href="https://pypi.org/project/permitdiff/"><img src="https://img.shields.io/pypi/v/permitdiff.svg?label=permitdiff" alt="PyPI permitdiff"></a>
  <a href="https://pypi.org/project/proofdiff/"><img src="https://img.shields.io/pypi/v/proofdiff.svg?label=proofdiff" alt="PyPI proofdiff"></a>
  <a href="https://pypi.org/project/claimseal/"><img src="https://img.shields.io/pypi/v/claimseal.svg?label=claimseal" alt="PyPI claimseal"></a>
  <a href="https://pypi.org/project/casecommit/"><img src="https://img.shields.io/pypi/v/casecommit.svg?label=casecommit" alt="PyPI casecommit"></a>
  <br>
  <a href="https://github.com/TensorScholar/inferenceledger/actions/workflows/ci.yml"><img src="https://github.com/TensorScholar/inferenceledger/actions/workflows/ci.yml/badge.svg" alt="inferenceledger CI"></a>
  <a href="https://github.com/TensorScholar/permitdiff/actions/workflows/ci.yml"><img src="https://github.com/TensorScholar/permitdiff/actions/workflows/ci.yml/badge.svg" alt="permitdiff CI"></a>
  <a href="https://github.com/TensorScholar/proofdiff/actions/workflows/ci.yml"><img src="https://github.com/TensorScholar/proofdiff/actions/workflows/ci.yml/badge.svg" alt="proofdiff CI"></a>
  <a href="https://github.com/TensorScholar/claimseal/actions/workflows/ci.yml"><img src="https://github.com/TensorScholar/claimseal/actions/workflows/ci.yml/badge.svg" alt="claimseal CI"></a>
  <a href="https://github.com/TensorScholar/casecommit/actions/workflows/ci.yml"><img src="https://github.com/TensorScholar/casecommit/actions/workflows/ci.yml/badge.svg" alt="casecommit CI"></a>
</p>

---

## The problem we build against

AI systems fail in a very specific way: the *aggregate* looks fine while the *evidence* has gone missing. A median latency dashboard hides a retry storm. A cost estimate hides a failed attempt that was silently billed as `$0.00`. An eval that passes on remembered prompts ships a contract drift nobody can reconstruct. A migration that "felt cheaper" cannot be defended to a reviewer, an auditor, or a regulator six months later.

Every TensorScholar package attacks one slice of that failure mode, and every one of them refuses to guess. Unpriced means `null`, not zero. Unverifiable means `INCONCLUSIVE`, not pass.

## The suite

| Package | What it governs | Gate it enforces |
| --- | --- | --- |
| [`inferenceledger`](https://github.com/TensorScholar/inferenceledger) | Model, provider, and execution-policy changes | Predeclared, non-compensatory change gates over paired workloads, with attempt-chain receipts and route-vs-observed billing reconciliation |
 [![CI](https://github.com/TensorScholar/decisionlock/actions/workflows/ci.yml/badge.svg)](https://github.com/TensorScholar/decisionlock/actions/workflows/ci.yml) | [`decisionlock`](https://github.com/TensorScholar/decisionlock) | High-stakes MCP tool calls | Decision-bound credential ceilings plus verifiable execution evidence |
| [`permitdiff`](https://github.com/TensorScholar/permitdiff) | AI-agent permission changes | CI gate for permission edits that can grant more power |
| [`proofdiff`](https://github.com/TensorScholar/proofdiff) | Evolving AI-system behavior | Evidence-first behavioral change analysis before a release ships |
| [`claimseal`](https://github.com/TensorScholar/claimseal) | RFP and security-questionnaire answers | Claim provenance: every answer traceable to an artifact |
| [`casecommit`](https://github.com/TensorScholar/casecommit) | High-impact support resolutions | Approval-gated actions with grounded evidence and measured outcomes |

## Architecture overview

```
  ┌──────────────────────────────────────────────────────┐
  │                     ACTION SPACE                     │
  │        decisionlock · permitdiff · proofdiff         │
  │        who may act · can it grant more · what        │
  │              did the change actually do              │
  └──────────────────────────────────────────────────────┘
                              │
                              │
                              │
                              ▼

  ┌──────────────────────────────────────────────────────┐
  │                   inferenceledger                    │
  │           receipts · paired change gates ·           │
  │                billing reconciliation                │
  └──────────────────────────────────────────────────────┘
                              │
                              │
                              │
                              ▼

  ┌──────────────────────────────────────────────────────┐
  │                     GROUND TRUTH                     │
  │        claimseal · casecommit · audit bundle         │
  │        grounded answers · governed actions ·         │
  │                reconstructable proof                 │
  └──────────────────────────────────────────────────────┘

every branch fails closed: unpriced → null, unverified → INCONCLUSIVE

```

The stack is deliberately composable rather than monolithic. Each package is independently installable, independently tested, and independently deployable — but they share the same evidence semantics, so a decision produced by one can be reconstructed inside another.

## Install

```bash
pip install inferenceledger        # inference-change assurance
pip install decisionlock           # action integrity for agents and MCP
pip install permitdiff             # permission-change CI gates
pip install proofdiff              # behavioral change analysis
pip install claimseal              # evidence-governed RFP answers
pip install casecommit             # approval-gated support operations
```

Or the whole deterministic governance stack in one command:

```bash
pip install inferenceledger decisionlock permitdiff proofdiff claimseal casecommit
```

Python 3.11+ on every package (`inferenceledger` supports 3.11–3.12).

## 60 seconds to a defensible decision

```bash
pip install inferenceledger
git clone https://github.com/TensorScholar/inferenceledger
cd inferenceledger
PYTHONPATH=src python examples/quickstart.py
```

That prints a real deterministic walkthrough — receipts, billing reconciliation, and a
predeclared change gate that returns `no_go` instead of a silent pass. Same input, same
output, every time.

> The installable distribution is `inferenceledger`; the Python import package is
> `inference_engine`. Both names are stable by design.

## Principles

- **Evidence or it did not happen.** A metric without provenance is dropped, not defaulted.
- **Predeclare, then judge.** Thresholds are registered before the data is seen.
- **Non-compensatory gates.** A win on one metric never offsets a loss on another.
- **Fail closed, loudly.** Missing coverage, unregistered floors, and identity mismatches degrade to `INCONCLUSIVE` with a reason string.
- **No fabricated metrics.** No echo responses, no hardcoded savings, no placeholder integrations presenting as complete.

## Status and honesty

These are engineering-verified packages, not commercial validations. Each repository states its own evidence level explicitly and keeps them separate — engineering verification, external execution, external validation, pilot validation, commercial validation, and production guarantee are never collapsed into one another. Historical experiment outcomes are immutable and are not rewritten to fit newer semantics.

## Links

- [TensorScholar on GitHub](https://github.com/TensorScholar)
- [inferenceledger](https://pypi.org/project/inferenceledger/) ·
  [decisionlock](https://pypi.org/project/decisionlock/) ·
  [permitdiff](https://pypi.org/project/permitdiff/) ·
  [proofdiff](https://pypi.org/project/proofdiff/) ·
  [claimseal](https://pypi.org/project/claimseal/) ·
  [casecommit](https://pypi.org/project/casecommit/)
- Issues and security policy: per-repository, under each repo's `.github/` directory

---

<p align="center">
  <sub>Maintained by the <a href="https://github.com/TensorScholar">TensorScholar</a> org. Built for the people who have to answer for the model in production.</sub>
</p>
