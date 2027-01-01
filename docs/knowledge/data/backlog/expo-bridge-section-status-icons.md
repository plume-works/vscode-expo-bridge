---
type: task
created: 2026-10-28
stage: pending
rank: 500
priority: medium
description: Give each section of the Expo bridge panel an icon that rolls up its items — green when all pass, else the icon of its most severe failing item — so a collapsed section still shows its state.
sources:
- resource: docs/knowledge/data/archive/next-release/plans/20261026-expo-bridge-panel.md
---

# Show each Expo bridge panel section's state on its row

The panel's sections — Connection, Mac tools, Project, Trust & token, and
Simulator — have no icon of their own. Collapsed, a section hides whether any of
its checks fail, so a failing check is visible only with its section expanded.

Each section row should carry an icon summing up its items:

- the green pass icon when every item passes;
- otherwise the icon of its most severe failing item: error over warning.

Anchors:

- `packages/workspace/src/panelmodel.ts@sectionNodes` — its section nodes set no
  `icon`
- `packages/workspace/src/panelmodel.ts@checkNode` — sets each item's icon from
  its check's severity
