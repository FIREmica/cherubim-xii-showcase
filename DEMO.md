# Walkthrough — from a failing test to a reviewed proposal

> **Illustrative scenario with synthetic data.** This is not a live demonstration, a screenshot of the private engine, a real customer case or a working GitHub integration.

Imagine a developer finds a failing unit test in a sample application. The goal is to understand the failure and propose a correction without giving an AI unrestricted write access.

![Illustrated review workflow; fictional status and data](assets/supervised-workflow.svg)

## 1. Define the objective

**Task:** investigate a fictional failing validation test.
**Allowed:** inspect the provided synthetic test result and propose a change.
**Not allowed:** deploy, access secrets, modify unrelated files or merge code.

The planning and knowledge roles would organize the task and separate available evidence from assumptions.

## 2. Diagnose before proposing

| Synthetic evidence | Example observation |
| --- | --- |
| Expected result | Empty input should be rejected |
| Observed result | Empty input is accepted |
| Test scope | One fictional validation test |
| Hypothesis | A missing or ineffective empty-input check |

The hypothesis is not treated as a confirmed root cause. A reviewer would need to inspect the relevant implementation.

## 3. Produce a bounded correction proposal

The diagnostic and engineering roles could suggest checking the validation condition and adding a regression test. The governance role would review the proposal against the allowed scope.

**Proposed change:** reject empty input and add a focused test, subject to confirmation of the hypothesis.

**Execution state:** awaiting human approval. No patch, merge or deployment is performed by this demonstration.

## 4. Evaluate and retain lessons

If a real implementation were later authorized, the evaluation would compare the original test with the regression test, record results and resources, and distinguish observed outcomes from hypotheses. A proposed lesson would remain subject to the applicable review and memory controls.

## What is real today?

The private engine has internal evidence of supervised planning, bounded local-model experiments, persistent diagnostics, reviewed correction proposals and controlled memory. This specific software-development scenario is illustrative: the GitHub App, repository write integration and end-to-end automated pull request workflow are **not available**.

[Development validation](VALIDATION.md) · [Role architecture](ARCHITECTURE.md) · [Request early access](https://github.com/FIREmica/cherubim-xii-showcase/issues/new?template=early-access.yml)

[Ver demostración en español](DEMO.es.md)
