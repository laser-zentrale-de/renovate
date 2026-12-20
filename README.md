# Renovate

[![CI](https://github.com/laser-zentrale-de/renovate/actions/workflows/ci.yml/badge.svg)](https://github.com/laser-zentrale-de/renovate/actions/workflows/ci.yml)
[![Renovate](https://github.com/laser-zentrale-de/renovate/actions/workflows/renovate.yml/badge.svg)](https://github.com/laser-zentrale-de/renovate/actions/workflows/renovate.yml)

Central [Renovate](https://docs.renovatebot.com/) runner and shared
configuration for the `laser-zentrale-de` organization.

## How it works

- `.github/workflows/renovate.yml` runs monthly (1st of the month, 03:00 UTC) or
  manually via `workflow_dispatch`.
- Renovate authenticates via a GitHub App and autodiscovers all repositories in
  the organization.
- Only repositories with a `renovate.json` receive update PRs. All others get a
  one-time onboarding PR.

## Requirements

- Organization variable `RENOVATE_APP_ID` and organization secret
  `RENOVATE_APP_PRIVATE_KEY`, both accessible to this repository.
- The GitHub App has access to the target repositories with these permissions:
  - Contents, Pull requests, Issues, Workflows: read and write
  - Checks, Commit statuses, Metadata: read
- For automerge in a target repository: "Allow auto-merge" is enabled and the CI
  checks are configured as required status checks.

## Shared configuration

`default.json` contains the shared configuration:

- Base: `config:recommended`
- Minor, patch, pin, and digest updates are grouped into one PR and automerged.
- Major updates are grouped into one PR without automerge.

In a target repository, this `renovate.json` is enough:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>laser-zentrale-de/renovate"]
}
```

Add rules that only apply to one repository there, e.g.
`"nix": { "enabled": false }`.

## Validating the configuration

```sh
npx --package renovate renovate-config-validator default.json renovate.json
```
