---
type: adr
stage: accepted
---

# The workspace extension owns the panel and the diagnostics

The panel, the status bar item, and the Problems entries are in the extension
that runs in the container. That extension reads the project's files directly,
and it can evaluate `app.config.*` there without crossing a trust boundary. It
reaches the Mac only through protocol requests and through host commands without
arguments, so the prompts on the Mac still decide what runs.

## Considered Options

- The host extension contributes the views. Rejected: it moves the UI to the Mac
  and changes what each extension does.
- The host computes the diagnostics. Rejected: its file rules let it read only
  `eas.json` and `app.json`, and it would publish diagnostics on files in the
  container.
