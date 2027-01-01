---
type: adr
stage: accepted
---

# Requests travel over VS Code command routing between two extensions

The container must ask the Mac to act and get a result back. VS Code routes a
command to the extension host that registered it, with JSON arguments and a JSON
result. So the bridge is two extensions, one that runs in the container and one
that runs on the Mac, and a request crosses as a command. It opens no network
port, and the firewall allowlist of the devcontainer does not change.

## Considered Options

- A network port on the Mac. Rejected: command routing needs none, and a port
  needs a change to the firewall allowlist.
- One extension with a URI handler, reached through `code --open-url`. Rejected:
  a URI handler returns nothing, so results come back only by polling files.
- A self-hosted GitHub Actions runner on the Mac. Rejected: it needs CI
  plumbing, and an open editor window cannot reach it.
