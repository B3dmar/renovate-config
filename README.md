# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) preset for B3dmar's Astro sites.

Keeps the whole fleet's dependencies — especially the **Astro toolchain** — moving
together and low-noise, so version bumps (Astro in particular) are one grouped PR
per repo instead of a hand-sync chore.

## Usage

Add a `renovate.json` to a repo:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>B3dmar/renovate-config"]
}
```

Then make sure the [Renovate GitHub App](https://github.com/apps/renovate) is
installed on the `B3dmar` org for that repo.

## What the preset does

- Extends `config:recommended`.
- **Groups `astro` + `@astrojs/*` + `astro-og-canvas` + fontsource fonts into one
  "astro ecosystem" PR** — they are coupled, so bumping them together avoids the
  partial-upgrade breakage that a lone `astro` bump would cause.
- **Holds Astro/adapter majors** behind the Dependency Dashboard for a deliberate,
  reviewed upgrade (minors and patches flow automatically).
- No weekday window: PRs and lockfile maintenance can be raised on any Renovate run.
  (The hosted app's runs rarely landed in the old Monday-before-9am window.)
- Waits 7 days after a release before proposing it, and passes the same age to npm so
  lockfile maintenance and transitive dependencies follow it. This is best effort: if npm
  cannot resolve within it, an ordinary update is retried without it and lockfile
  maintenance reports an error. `minimumReleaseAgePackageManagerSync` (experimental) keeps
  lockfile maintenance from waiting on a release date it does not have.
- Security fixes for **direct** dependencies skip the 7 days and the major-version
  approval. They are found through OSV (`osvVulnerabilityAlerts`, experimental) and, where
  enabled, the repository's Dependabot alerts. Fixes to purely transitive packages arrive
  through lockfile maintenance, after the 7 days.
- No automerge — every update is a PR you review and merge. Enable automerge later
  per repo if you want patch/minor to self-merge on green CI.
