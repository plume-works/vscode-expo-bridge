---
type: adr
stage: accepted
---

# The bridge is a consent surface, not a security boundary

A devcontainer window already gives the container reach onto the Mac: a
container-side extension can open a local terminal through VS Code's own
commands, and the SSH and GPG agents are forwarded into the container. The
bridge cannot remove that reach, so it does not claim to contain a hostile
container. It adds no reach, and it gates its one privileged action, `build`,
behind trust per workspace and a confirmation per build, both given on the Mac.
A confirmed build runs project code as the Mac user, unsandboxed. The iOS
Simulator does not contain code either: its processes have the file access of
the Mac user.

## Considered Options

- Contain the build with `sandbox-exec`. Rejected: macOS does not apply a
  sandbox inside another, and SwiftPM sandboxes itself in the build. Turning its
  sandbox off for one build depends on Expo's script internals, Xcode's
  script-phase `PATH`, and an undocumented Xcode default.
- Turn off SwiftPM's manifest sandbox through global Xcode defaults. Rejected:
  it weakens every Xcode build on the Mac.
- Build as a dedicated macOS user with low privileges. Rejected: it needs a
  second account, a sudoers rule, and a root-owned wrapper, which is a standing
  privileged path on the Mac. The home of the account persists, so one hostile
  build can poison the next.
