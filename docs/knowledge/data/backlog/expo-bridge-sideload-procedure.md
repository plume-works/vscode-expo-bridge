---
type: task
created: 2026-10-28
stage: pending
rank: 600
priority: low
description: Make the vscode-expo-bridge sideload procedure for a consumer container verify which workspace extension build is running, so a stale VSIX or leftover copy cannot pass for the change under test.
sources:
- resource: docs/knowledge/data/archive/next-release/plans/20261026-expo-bridge-panel.md
---

# Verify the build in the Expo bridge sideload procedure

The repository's `AGENTS.md` installs packaged VSIX files on the Mac and, for
workspace changes, in the consumer's container. Nothing in it checks that the
container then runs the build under test. A VSIX copied into the consumer
earlier keeps its version number, so reinstalling it with `--force` reports
success while the old code runs; the container's extension folder also keeps
copies of earlier versions, including the pack and host halves that Dev
Containers installs from `devcontainer.json`.

The procedure should:

- copy the VSIX into the consumer immediately before installing it;
- uninstall the workspace extension first, and remove leftover
  `plume-works.vscode-expo-bridge*` folders in the container;
- confirm the installed `dist` contains a string unique to the change, then
  reload the window.
