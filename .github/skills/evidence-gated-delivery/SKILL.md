---
name: evidence-gated-delivery
description: Use when implementing, testing, reviewing or preparing changes with reproducible evidence.
---
Inspect project instructions, manifests, lockfiles and CI. Make isolated changes. Run applicable checks in an authorized environment and record commands, runtime versions, exit codes and evidence. Keep failures and missing evidence visible. Merge or deploy only after required independent review and verification. In read-only reviews, such as the `portfolio-verifier` agent, do not edit files or run checks: report the missing evidence and the exact commands to run.
