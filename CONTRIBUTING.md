# Contributing to ItStar OSS

Thank you for your interest in contributing to ItStar open-source projects!

## Getting Started

1. Fork the target repository and create a focused branch from `main`.
2. Make sure changes are covered by tests and pass `bazel test //...` (and any `e2e/` workspaces present in the repository).
3. Keep pull requests small, self-contained, and aligned with the repository's existing Starlark and formatting conventions (such as `buildifier`).

## Commit Messages

We follow [Conventional Commits](https://www.conventionalcommits.org/) so releases and changelogs stay clear (for example, `fix: ...`, `feat: ...`, `docs: ...`, `chore: ...`).

## Pull Requests

- Describe the problem being solved and how you tested the change.
- Link any related issues.
- Avoid unrelated formatting or lockfile churn.
- By contributing, you agree that your contributions are licensed under the repository's open-source license (Apache-2.0 unless stated otherwise).
