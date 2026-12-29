---
type: adr
stage: accepted
---

# A build is reused as a whole artifact, matched by the project's fingerprint

A development build loads its JavaScript from Metro, so its artifact depends
only on native inputs. The host keeps the artifacts of each workspace folder and
returns one when its key matches: the project's own `expo/fingerprint` hash plus
the inputs that the hash leaves out. The fingerprint step evaluates project
code, so it runs only inside a confirmed build. An artifact that embeds a
JavaScript bundle is never stored.

## Considered Options

- Keep the working directory, the pods, and DerivedData between builds.
  Rejected: `eas-cli-local-build-plugin` refuses a working directory that is not
  empty, so no state carries over between local builds.
- Use the fingerprint that eas-cli computes. Rejected: a local build does not
  upload it, and to intercept the input of the build plugin means to handle an
  internal handoff that carries credentials. `eas fingerprint:generate` writes a
  record to the EAS project on every build.
- Put a new JavaScript bundle into a stored Release artifact. Rejected: it
  implements Xcode's bundle phase and signing again.

## Consequences

- An input outside the key needs `--clean` after it changes: the environment
  variables on the EAS servers, the login environment of the Mac, and the
  versions of the macOS and simulator runtimes.
