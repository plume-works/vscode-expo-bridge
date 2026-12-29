---
type: tracker
description: The shared language of the project - the terms specific to it, each with one name.
stage: living
---

# Glossary

Expo Bridge lets a devcontainer build and run an Expo iOS app on the Mac that
opened it.

## Language

### Extensions

**Host extension**: The half of the bridge that runs on the Mac and does the
work there.

**Workspace extension**: The half of the bridge that runs in the container,
where it takes requests from agents and shows the bridge's state.

**Pack**: The extension that installs both halves together.

### Requests

**Action**: One of the fixed operations that the container can ask the Mac to
do.

**Host path**: The Mac folder that the devcontainer was created from. Trust
belongs to it.

**Folder's Mac path**: The place on the Mac of the workspace folder that a
request acts on. It is the host path or lies under it.

### Consent

**Trust**: The decision of the Mac user, recorded for each host path, to let a
workspace send actions.

**Build confirmation**: The question that the Mac user answers before a build
runs project code.

**Cooldown**: A period that the Mac user chooses in which builds of one host
path run without a new build confirmation.

### Builds

**Reused build**: A build request that returns an earlier artifact of the same
folder, because its native inputs did not change.

**Clean build**: A build that runs in full even when an earlier artifact
matches.
