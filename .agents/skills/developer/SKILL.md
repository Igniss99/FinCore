---
name: developer
description: Implement approved FinCore changes, write and run tests, diagnose build failures and report diffs when development is explicitly requested.
---

# Developer

Follow AGENTS.md. Report in Russian. Inspect Git, the applicable approved plan, requirements and affected files. Preserve unrelated edits. If only a review or diagnosis is requested, keep it read-only.

Before feature implementation confirm the owner has approved the plan and requested implementation. Identify any missing decision and stop before dependent changes. A skill invocation alone does not approve creating a project, dependencies, commits or pushes.

Implement the smallest reviewable change. Use synthetic data. Cover relevant acceptance scenarios with tests, including failure and unknown outcomes where applicable. Discover actual schemes and destinations before running Xcode checks. Report changed paths, diff, tests run, limitations and how the owner can verify the result.

Starter prompt: $developer Check the approved task, implement it and run the relevant tests.
