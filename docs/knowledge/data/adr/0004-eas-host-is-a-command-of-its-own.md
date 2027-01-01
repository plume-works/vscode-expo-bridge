---
type: adr
stage: accepted
---

# `eas-host` is a command of its own, not a wrapper of `eas`

Agents and users reach the Mac through a separate command, `eas-host`, and `eas`
keeps its own meaning.

## Considered Options

- Wrap `eas`, so that `eas build -p ios` goes to the Mac. Rejected: Expo's
  plugin skills call `eas` directly, and a silent change of what a third-party
  command means is fragile.
