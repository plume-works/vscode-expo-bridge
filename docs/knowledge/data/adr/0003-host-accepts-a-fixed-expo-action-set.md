---
type: adr
stage: accepted
---

# The Mac accepts only a fixed set of Expo actions

The host extension accepts `status`, `build`, `install`, `launch`, and
`screenshot`, and validates the arguments of each. It never runs a command
string from the container.

## Considered Options

- A generic bridge for host commands, such as `dc2host`. Rejected: any process
  in the container could then run anything on the Mac.
