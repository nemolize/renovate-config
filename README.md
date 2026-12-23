# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) preset.

## Usage

Extend it from a repository's Renovate config:

```json
{
  "extends": ["github>nemolize/renovate-config"]
}
```

## What this preset sets

On top of [`config:recommended`](https://docs.renovatebot.com/presets-config/#configrecommended):

| Option | Value | Why |
|---|---|---|
| `dependencyDashboard.enabled` | `false` | Do not create a Dependency Dashboard issue in repositories using this preset. |
| `pinDigests` | `true` | Pin Docker images and GitHub Actions to immutable digests or commit SHAs. Renovate itself leaves actions covered by a committed `.github/workflows/actions.lock` on their tags, so those actions need no override. |
| `pinDigests` (via `packageRules`) | `false` for tool versions passed through `with:` in GitHub Actions (`uses-with`) | Renovate cannot add a first digest to these versions. While pinning is enabled, it drops the updates of some of them, such as `jdx/mise` and `node`, without an error. |
| `automerge` (via `packageRules`) | enabled for `minor`, `patch`, `pin`, `digest` only | Non-major updates automerge once checks pass; **major updates require manual review**. |
| `minimumReleaseAge` | `3 days` | A freshly published release (potentially broken or compromised) is not automerged until it has been out for 3 days. |
| `lockFileMaintenance` | enabled, with `automerge` and `platformAutomerge: false` | A locked transitive version otherwise moves only when an update to another dependency happens to re-resolve it. Renovate regenerates the lock file on its default weekly schedule (before 4am on Monday, in the preset's `timezone`). Renovate merges this PR itself, on a later run: GitHub's auto-merge waits only for required checks and would ignore a pending `renovate/stability-days`. |
| `minimumReleaseAgePackageManagerSync` | `true` | A regenerated lock file has no release timestamps for Renovate to check, so the three days are [passed to the package manager](https://docs.renovatebot.com/key-concepts/minimum-release-age/#lockfilemaintenance-updates) instead. Where Renovate cannot confirm that the manager enforces them (no integration, or a pnpm version it cannot determine from `packageManager`, `engines` or a tool-manager pin), the maintenance PR stays pending and is not merged; it still counts against `prConcurrentLimit`. The option is experimental and applies to ordinary updates too: with pnpm, their lock file update can fail with an artifact error while the lock file still holds a release younger than three days. |
| `internalChecksFilter` | `strict` | Hold updates that have not yet satisfied `minimumReleaseAge` instead of merging them early. |
| `minimumReleaseAgeBehaviour` (via `packageRules`) | `timestamp-optional` for `docker` deps on `mcr.microsoft.com` and `ghcr.io` | Those registries serve tag lists without release timestamps, and the default reads a missing timestamp as not-yet-aged — so `strict` holds the update indefinitely rather than for the three days above, with nothing to show why. Docker Hub does return timestamps and keeps aging normally. |
| `prConcurrentLimit` | `5` | Cap concurrent Renovate PRs so consumer repos are not flooded. Raise it per-repo if you have more capacity. |
| `rebaseWhen` | `conflicted` | Rebase a Renovate PR only when it conflicts. The default (`auto`) rebases every open automerge PR whenever the base branch moves, re-running CI on each, which grows quadratically with the number of open PRs. Repos whose ruleset requires branches to be up to date before merging must override it with `behind-base-branch`. |
| `timezone` | `Asia/Tokyo` | Reference timezone for any scheduling a consumer adds. |
| `configMigration` | `true` | Renovate opens a PR to migrate deprecated config fields automatically. |
| `groupName` (via `packageRules`) | `playwright` for the Playwright npm packages and the `mcr.microsoft.com/playwright` image | The image bundles browsers built for one Playwright version, so updating the packages and the image in separate PRs breaks E2E runs. Renovate's monorepo data groups the npm packages with each other but does not reach the Docker image, which comes from the `docker` datasource. |
| `groupName` (via `packageRules`) | `ai-sdk` for `ai` and the `@ai-sdk/*` packages | They are typed against each other, so updating one half alone leaves two copies of `@ai-sdk/provider-utils` and fails type-checking until the other lands; the red PR then gets rebased and re-run on every base-branch change. |
| `groupName` (via `packageRules`) | `cloudflare workers-sdk` for anything sourced from `cloudflare/workers-sdk` | `@cloudflare/vite-plugin` asserts at load time that the installed `wrangler` satisfies its peer range and throws outright when it does not — a mismatch its own source notes a deduplicating package manager can produce — so updating the two in separate PRs leaves the build broken until both land. Renovate's monorepo data carries no `cloudflare` entry, so `group:monorepos` does not cover this. The rule matches on source URL rather than package name so that `@cloudflare/workers-types` stays out, since it ships from `cloudflare/workerd` on that repo's own cadence. The trade-off is that other packages published from the same repo (`create-cloudflare`, `@cloudflare/kv-asset-handler`) join the group as well, which batches unrelated updates together rather than breaking anything. |
| `customManagers` + `customDatasources` | a regex manager on `compatibility_date` in `wrangler.json` / `wrangler.jsonc`, fed by a custom datasource that reads `@cloudflare/vitest-pool-workers` from the npm registry; the bump joins the `cloudflare workers-sdk` group | Workers pin runtime behaviour by date and wrangler **requires** the field, so it is set once at scaffold time and then silently freezes. The candidate dates are not `cloudflare/workerd` release tags: `vitest-pool-workers` pins an exact `miniflare` whose bundled workerd refuses newer dates, and it can go weeks without a release, so a tag-based date failed tests for as long as that gap lasted. Each `vitest-pool-workers` release instead offers the date in its `miniflare` version, and grouping keeps the date from landing before the lockfile carries that release. A repo that does not use `vitest-pool-workers` is capped by it anyway, which only holds its date back. |

## Assumptions

Automerge only protects you if your CI gates it. Each consumer repo **should enable branch protection with required status checks** — otherwise a non-major update or a regenerated lock file can merge with no CI run. Renovate uses the platform's native auto-merge (`platformAutomerge`, on by default), so the required-check gate is enforced by the platform. Lock file maintenance is the exception: Renovate merges it once every status on the branch passes.

To opt a repo out of automerge, override it locally:

```json
{
  "extends": ["github>nemolize/renovate-config"],
  "packageRules": [{ "matchUpdateTypes": ["minor", "patch", "pin", "digest", "lockFileMaintenance"], "automerge": false }]
}
```

## Decisions

- [1. Group `ai` with the `@ai-sdk/*` packages in the shared preset](docs/adr/0001-group-ai-sdk-in-the-shared-preset.md)
