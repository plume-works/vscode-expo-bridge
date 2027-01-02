---
type: as-built
description: The accounts, identities, and registrations that let the release workflow publish the three extensions to the Visual Studio Marketplace and Open VSX without a stored token.
sources:
- resource: .github/workflows/release.yml
- resource: docs/knowledge/data/archive/next-release/plans/20261015-vscode-expo-bridge.md
- resource: docs/knowledge/data/archive/next-release/plans/20261023-openvsx-trusted-publishing.md
---

# Extension publishing as built

A version tag publishes the pack and both extensions to the Visual Studio
Marketplace and to Open VSX. Each registry exchanges the GitHub OIDC token of
the job for a short-lived publishing token, so the repository holds no
publishing token.

## Parts

- The release workflow: `.github/workflows/release.yml#jobs.publish`.
- The check of the tag: `packages/release/src/release.ts@checkTag`.

## State outside the repository

- The GitHub environment `release` waits for a required reviewer. Read:
  `gh api repos/plume-works/vscode-expo-bridge/environments/release`.
- That environment deploys only from `v*` tags. Read:
  `gh api repos/plume-works/vscode-expo-bridge/environments/release/deployment-branch-policies`.
- The Marketplace publisher `plume-works` has a GitHub Actions trusted
  publishing policy for this repository, the workflow `release.yml`, and the
  environment `release`. Read: the Trusted Publishing tab of the publisher on
  `https://marketplace.visualstudio.com/manage`.
- The Open VSX namespace `plume-works` is verified. Read:
  `curl -s https://open-vsx.org/api/plume-works`.
- On Open VSX, each of the three extensions has a GitHub Actions trusted
  publisher for this repository, the workflow `release.yml`, and the environment
  `release`. Read: the Open VSX step in the log of the latest release run that
  succeeded, which reports a trusted publishing token for each extension.

## Constraints

- Each registry accepts only the repository, the workflow file, and the
  environment that its registration names. A rename of the repository, of
  `release.yml`, or of the environment `release` needs the same change in the
  registrations.
- Open VSX refuses a publish, even with a trusted publishing token, unless the
  publisher's account has signed the Eclipse publisher agreement. The profile
  page `https://open-vsx.org/user-settings/profile` shows the agreement after a
  login with Eclipse.

## Failure effects

- When the Open VSX step fails, the version is already on the Marketplace, but
  the extensions that did not publish stay at their earlier version on Open VSX,
  and no GitHub Release exists. A rerun of the failed `publish` job completes
  the release, because both registries skip a version that they already have.
