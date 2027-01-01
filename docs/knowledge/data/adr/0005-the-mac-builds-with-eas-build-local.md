---
type: adr
stage: accepted
---

# The Mac builds with `eas build --local`

A local build uses the same `eas.json` profiles as EAS cloud and costs no EAS
quota. It builds in a fresh directory outside the workspace, with its own
dependency install, so it never touches the Linux `node_modules` of the
container.

## Considered Options

- `expo run:ios` on the Mac. Rejected: it builds in the shared workspace against
  the Linux `node_modules` of the container.
