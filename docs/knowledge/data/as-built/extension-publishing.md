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
Marketplace and to Open VSX. The Marketplace takes a Microsoft Entra token that
the job gets for its GitHub OIDC token, and Open VSX takes the OIDC token
itself, so the repository holds no publishing token.

## Parts

- The release workflow: `.github/workflows/release.yml#jobs.publish`.
- The check of the tag: `packages/release/src/release.ts@checkTag`.
- The workflow that prints the Marketplace profile of the publishing identity:
  `.github/workflows/marketplace-identity.yml#jobs.profile`.

## State outside the repository

- The GitHub environment `release` waits for a required reviewer. Read:
  `gh api repos/plume-works/vscode-expo-bridge/environments/release`.
- That environment deploys only from `v*` tags. Read:
  `gh api repos/plume-works/vscode-expo-bridge/environments/release/deployment-branch-policies`.
- It holds two secrets, `AZURE_CLIENT_ID` and `AZURE_TENANT_ID`. Read:
  `gh api repos/plume-works/vscode-expo-bridge/environments/release/secrets`.
- Those secrets name a user-assigned managed identity in Azure. Azure DevOps
  shows it as `<tenant>\ff8195d2-f323-4507-99e7-6d55e837b35d`. Read: the log of
  a run of `marketplace-identity.yml`.
- That identity holds the Reader role on the resource group `vscode-publishing`.
  Read: the role assignments of the resource group in the Azure portal.
- Its federated credential has the subject
  `repo:plume-works@309183396/vscode-expo-bridge@1427809780:environment:release`.
  Read: the federated credentials of the managed identity in the Azure portal.
- That identity is a member of the Marketplace publisher `plume-works` with the
  Contributor role. Read: the Members page of the publisher on
  `https://marketplace.visualstudio.com/manage`.
- The Open VSX namespace `plume-works` is verified. Read:
  `curl -s https://open-vsx.org/api/plume-works`.
- On Open VSX, each of the three extensions has a GitHub Actions trusted
  publisher for this repository, the workflow `release.yml`, and the environment
  `release`. Read: the Open VSX step in the log of the latest release run, which
  reports a trusted publishing token for each extension.

## Constraints

- The Azure credential names the environment `release`, and the Open VSX
  publishers name the environment and the file `release.yml`. A rename of either
  needs the same change in those registrations.
