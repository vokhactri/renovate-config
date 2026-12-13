# renovate-config

Shared [Renovate](https://docs.renovatebot.com) preset for my repositories.

## What it does

- Extends [`config:best-practices`](https://docs.renovatebot.com/presets-config/#configbest-practices), which pins GitHub Actions and Docker images to digests.
- Uses Conventional Commits for Renovate's commits and PR titles (`:semanticCommits`).
- Assigns every PR to `vokhactri`.
- Automerges minor, patch, pin and digest updates once CI passes. Major updates and PRs with failing checks wait for review.

## Usage

Add this `renovate.json` to a repository:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>vokhactri/renovate-config"]
}
```

Repository-specific rules (grouping, `allowedVersions`, custom managers) stay in that repository's own `renovate.json`, next to the `extends` line.
