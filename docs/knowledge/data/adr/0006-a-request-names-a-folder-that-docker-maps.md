---
type: adr
stage: accepted
---

# A request names a workspace folder, and Docker gives its Mac path

A window can hold several workspace folders, and the Expo app can be in any of
them. So each request names the workspace folder that contains the working
directory, and the host finds the Mac path of that folder in the bind mounts of
the running container. Only the running container shows the mounts that are in
force. When the folder does not map, the request is unavailable, and the host
never falls back to the root of the window. Protocol version 2 requires `folder`
in every request.

## Considered Options

- Read `workspaceFolder` from `devcontainer.json`. Rejected: a repository can
  have several configurations, the value uses variables, and compose files,
  `runArgs`, and `mounts` change the mounts that it describes.
- Get the configuration from `remote-containers.openDevContainerFile`. Rejected:
  it opens the file in an editor and returns no value.
- Walk up from the working directory to the nearest `eas.json`. Rejected: the
  workspace folder is already the unit that VS Code and the agent work in.
- An optional `folder` on protocol version 1. Rejected: an older host ignores it
  and acts on the root of the window.
