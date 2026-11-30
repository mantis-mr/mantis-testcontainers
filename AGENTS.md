# AGENTS.md

`mantis-testcontainers` is one repository of the Mantis multi-repository workspace split from
Netflix/mantis; see [README.md](README.md) for what it contains and which sibling
repositories it builds against.

- JDK 17, Gradle wrapper 8.11.1: always use `./gradlew`.
- `../mantis-common` must be checked out (shared build conventions). Other
  sibling repositories checked out next to this one (`../<name>`) are included
  as Gradle composite builds and replace the published `io.mantisrx` artifacts;
  missing ones fall back to the published release.
- `./gradlew build akkaTest` runs everything CI runs: `test` excludes classes
  named `*AkkaTest`, `akkaTest` runs only those. Narrow with
  `--tests "*.SomeTest.someMethod"`.
- Shared build settings (versions, the `libraries` map, test suites) live in
  `mantis-common/build-logic`; change them there, not per repository.
- A change to a module another repository consumes is visible to that
  repository's build immediately; build the consumers before calling an API
  change done (see "Used by" in README.md).
- Keep the Apache license header on new source files.
