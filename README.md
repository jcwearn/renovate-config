# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) config preset used by all repos managed by the
self-hosted Renovate bot.

## Usage

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>jcwearn/renovate-config"]
}
```

The bot writes exactly this file into its onboarding PR (via `onboardingConfig`), so new repos pick
it up with no hand-editing.

## What it sets

`config:best-practices` plus:

- `security:minimumReleaseAgePypi` — 3-day delay before raising PyPI updates, matching what
  best-practices already does for npm. Matters because non-major updates are automerged.
- `security:openssf-scorecard` — OpenSSF Scorecard badge column in PR bodies.
- `postUpdateOptions` — `npmDedupe`, `pnpmDedupe`, `gomodTidy`, `gomodUpdateImportPaths`. Each is
  read only by its own package manager, so all are inert on repos that don't use them.

- `customManagers` — one regex manager for the `# renovate:` annotation convention: a comment of the
  form `# renovate: datasource=<ds> depName=<name>` makes Renovate update the quoted value on the
  next line. `versioning=` and `extractVersion=` are picked up from the same comment when present.

  Renovate reads nothing from these comments on its own, so before this they were inert. Three
  `tofu_version: "1.12.6"` pins in `truenas-infra`'s workflows carried the annotation and had never
  produced a single PR.

  The capture deliberately steps over a leading `= `, so a Terraform pin written
  `version = "= 3.0.0"` keeps its operator across an update. The built-in `terraform` manager cannot:
  it round-trips the constraint through npm versioning, which has no `=` operator, so it rewrites
  `= 2.4.1` as a bare `3.0.0`. A repo that pins that way should disable the built-in manager for the
  file, or the two managers will fight over it.

- `packageRules` — one rule groups every `minor`, `patch`, `pin` and `digest` update into a single
  branch and PR named `all non-major dependencies`. A config's own rules are applied after everything
  it extends, and a rule that sets `groupName` also resets any earlier `groupSlug`. So the
  `group:monorepos` and `group:recommended` groups (react, vitest, oxlint and so on) and the `pin`
  group land on the same branch instead of opening separate PRs. Major updates are untouched and
  still get their own PR. Fewer PRs means fewer CI runs, and one automerge instead of many rebases.
- `lockFileMaintenance` — only `schedule` changes, to `["* 0 1 * *"]` (hour 0 of the 1st of the
  month) instead of the weekly default from `config:best-practices` (`:maintainLockFilesWeekly`).
  Lock-file maintenance stays enabled, and automerge still comes from the bot's own lock-file rule.
  This schedule replaces the repo's and the bot's top-level `schedule` for lock-file branches, so
  the PR opens on the 1st whatever window the bot otherwise runs in.

Do **not** add a top-level `minimumReleaseAge` here: `pin`, `bump`, `lockfileUpdate`, `rollback`,
`replacement` and `lockFileMaintenance` updates carry no release timestamp, so with the default
`internalChecksFilter: "strict"` they'd be withheld permanently. Use the scoped
`security:minimumReleaseAge*` presets, which carry the necessary opt-out rules.
