# CHERUBIM XII

**Supervised multi-agent intelligence — local-first, human-controlled.**

[English](#overview) · [Español](README.es.md) · [Early access](https://github.com/FIREmica/cherubim-xii-showcase/issues/new?template=early-access.yml) · [Roadmap](ROADMAP.md)

![Development stage](https://img.shields.io/badge/stage-experimental_alpha-526b85) ![Engine tests](https://img.shields.io/badge/internal_tests-180%2F180-276749) ![Browser tests](https://img.shields.io/badge/browser_tests-9%2F9-276749)

## Overview

CHERUBIM XII is an experimental multi-agent orchestration engine designed to help developers plan, diagnose, review and learn from software-development tasks under human supervision. Its design emphasizes local execution, small language models, bounded resource use and accountable decisions.

**This is the public showcase, not the engine source code.** The engine is under private development. No downloadable release or GitHub App is available yet.

### What makes the approach different?

- Twelve defined specializations with distinct responsibilities.
- Explicit approval boundaries for sensitive actions.
- Persistent evidence, reviewable diagnostics and controlled memory.
- Local model experiments with bounded token budgets.
- Separation between a proposed correction, approval and execution.

## A supervised workflow

```mermaid
flowchart LR
 A[Task] --> B[Plan and retrieve evidence]
 B --> C[Generate or perform bounded work]
 C --> D[Validate and diagnose]
 D --> E[Propose correction]
 E --> F[Human review]
 F --> G[Controlled learning]
```

The diagram is a conceptual illustration, not a screenshot or proof of a production GitHub integration.

## See a concrete example

[![Illustrated example of a supervised workflow, not a screenshot](assets/supervised-workflow.svg)](DEMO.md)

[Walk through a fictional failing test](DEMO.md) · [Spanish version](DEMO.es.md) · [FAQ](FAQ.md)

This illustration uses synthetic data; it does not show a live GitHub App or an actual product screenshot.

## Development evidence

Snapshot: **December 8, 2026**. These are internal development observations, not independent certification.

| Metric | Observed |
| --- | ---: |
| Defined agent roles | 12 |
| Roles coordinated in the conversation experiment | 6 |
| Engine tests passed | 180/180 |
| Browser tests passed | 9/9 |
| Local model pilots executed | 5 |
| Known model tokens across those pilots | 4,562 |

The first five conversation pilots did not achieve satisfactory conversational quality. In the fifth pilot, the system preserved a diagnostic and the rejected evidence, and a deterministic correction proposal was approved for future evaluation. A sixth learning experiment has been implemented and tested with simulated providers; its real execution remains pending. This demonstrates progress in supervision and diagnostic infrastructure, **not** semantic accuracy, autonomous learning or collective superiority.

[Read the public validation summary](VALIDATION.md) · [Explore the role architecture](ARCHITECTURE.md)

## Early access

Interested in local-first agent orchestration, auditable software workflows or small-model experiments?

- [Request early access](https://github.com/FIREmica/cherubim-xii-showcase/issues/new?template=early-access.yml).
- [Suggest a use case](https://github.com/FIREmica/cherubim-xii-showcase/issues/new?template=use-case.yml).
- Star this repository to follow public progress.

Applications are expressions of interest, not a promise of access or a paid subscription. The issues are public: never include credentials, private code, personal contact information or customer data.

## Status and rights

Experimental private alpha development. GitHub App integration is planned, not implemented or available. There is no claim of GitHub affiliation or endorsement.

The engine and showcase are not being released under an open-source license. See [copyright and usage](RIGHTS.md) and [security reporting](SECURITY.md).
