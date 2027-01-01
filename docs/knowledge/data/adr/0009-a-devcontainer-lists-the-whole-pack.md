---
type: adr
stage: accepted
---

# A devcontainer lists the whole extension pack

Dev Containers installs each extension that `devcontainer.json` lists into the
container, where the host extension cannot run. A project lists the pack anyway:
VS Code then shows the disabled host extension with **Install Locally**, and one
click for each Mac installs it.

## Considered Options

- List only the workspace extension, and tell users to install the pack on the
  Mac. Rejected: a window that is opened without that step shows nothing to
  click.
