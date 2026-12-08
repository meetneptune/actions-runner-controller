---
name: code-review
description: Review a pull request in this repository for the factory review gate. Use for a correctness or excess review brief.
---

# Code review

Review only what the pull request changes, compared with its base branch.

## Correctness

A blocking finding is a defect that the change introduces or makes worse:

- a crash, wrong output, or data loss;
- a security defect: a secret in the diff, a wider permission or token scope, a third-party action not pinned to a full commit SHA, or a workflow that runs code from a fork with secrets;
- a broken build or required check.

A defect that already exists on the base branch is minor. Label it pre-existing.

## Excess

List each cut: its place, what it removes, what else covers it, the lines saved and the risk. A cut must not change behavior.

## Findings

Give each finding a path and a line when the line is in the diff. Mark it blocking or minor. Approve when no blocking finding remains.
