# 1. Group `ai` with the `@ai-sdk/*` packages in the shared preset

Status: accepted

## Context

`ai` and the `@ai-sdk/*` providers must resolve one copy of `@ai-sdk/provider-utils`. When they sit on different copies, the same types are distinct and a provider's tool no longer fits `ai`'s `ToolSet` (TS2418).

Reproduced in a consuming repository, both directions, by updating one side only:

- `ai` ahead (a new `ai` with the previous provider): type-checking fails.
- provider ahead (a new provider with the previous `ai`): type-checking fails.
- both updated together: type-checking passes.

Renovate opens a PR per package by default, so each half arrives alone and is red until the other lands. Because Renovate rebases open automerge PRs whenever the base branch moves, the red PR re-ran CI on every merge to the base branch: over 100 runs on one branch in a month, nearly all failing.

The grouping rule can live in the preset (this repository) or in each consuming repository's own `renovate.json`.

## Decision

The rule lives in this preset's `packageRules`, as the `ai-sdk` group.

- The coupling is a property of the packages, not of one repository. Every repository that adopts the AI SDK has it.
- The preset already holds the same kind of rule: the Playwright group and the `workers-sdk` group both exist because splitting the update breaks the build.
- Only one consumer uses these packages today, so the rule changes nothing for the others, and the next adopter needs no extra step. A per-repository rule would have to be re-discovered, by a red PR, in each new repository.

## Consequences

- A consumer that wants the packages updated separately overrides the group in its own `renovate.json`.
- Rules about a single repository's own layout or tooling stay in that repository. Only package-level facts belong in the preset.
