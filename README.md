# mantis-testcontainers

Mantis end-to-end tests: start the control plane and agent images with Testcontainers and run a job across them.

Split from [Netflix/mantis](https://github.com/Netflix/mantis) at upstream commit
`a62cebaf833a65463b3e0222640701525950e2b7`. The Git history of the retained files is preserved,
including their earlier paths; filtering rewrites commit IDs.

## Build

Install JDK 17 and run from this repository:

```bash
./gradlew build akkaTest
```

`test` skips classes named `*AkkaTest`; `akkaTest` runs only those, one fork at a time. CI runs both.

The shared Gradle conventions (plugin `io.mantisrx.conventions`: JDK 17 toolchain, Lombok, the `libraries` coordinates map, the `test`/`akkaTest` split) live in [mantis-common](https://github.com/mantis-mr/mantis-common) under `build-logic/`, so `mantis-common` must be checked out next to this repository.

Modules of other Mantis repositories are declared as `io.mantisrx:<module>:5.0.3`. Each sibling repository that is checked out next to this one is included as a Gradle composite build and replaces those artifacts with its sources, so a change there is compiled and tested here without publishing anything. A sibling that is not checked out is taken from the published `5.0.3` release on Maven Central (the upstream commit this split was taken at is that release).

Full workspace:

```text
workspace/
  mantis-common/
  mantis-connectors/
  mantis-control-plane/
  mantis-control-plane-api/
  mantis-examples/
  mantis-executor/
  mantis-publish/
  mantis-runtime/
  mantis-server-agent/
  mantis-testcontainers/
```

CI builds both ways: with all sibling repositories checked out, and with only `mantis-common`.

All repositories build version `5.0.3` (override with `-PmantisVersion=...`), so job artifacts and images that refer to each other by version agree.

## Modules

- `mantis-testcontainers/`

## Depends on

- [mantis-common](https://github.com/mantis-mr/mantis-common)
- [mantis-runtime](https://github.com/mantis-mr/mantis-runtime)
- [mantis-publish](https://github.com/mantis-mr/mantis-publish)
- [mantis-control-plane-api](https://github.com/mantis-mr/mantis-control-plane-api)
- [mantis-executor](https://github.com/mantis-mr/mantis-executor)
- [mantis-connectors](https://github.com/mantis-mr/mantis-connectors)
- [mantis-examples](https://github.com/mantis-mr/mantis-examples)
- [mantis-control-plane](https://github.com/mantis-mr/mantis-control-plane)
- [mantis-server-agent](https://github.com/mantis-mr/mantis-server-agent)

## Test environment

The end-to-end test needs Docker, network access for the image builds (`apt-get` in the generated Dockerfiles), and every sibling repository checked out; without the siblings it is skipped.

## Verification

See [build-verification.json](build-verification.json) for the local build and test results.

## Repository map

| Repository | Kind | Upstream modules |
|---|---|---|
| [mantis-common](https://github.com/mantis-mr/mantis-common) | library | `mantis-common-serde`, `mantis-common` |
| [mantis-shaded](https://github.com/mantis-mr/mantis-shaded) | library | `mantis-shaded` |
| [mantis-runtime](https://github.com/mantis-mr/mantis-runtime) | library | `mantis-network`, `mantis-remote-observable`, `mantis-runtime` |
| [mantis-publish](https://github.com/mantis-mr/mantis-publish) | library | `mantis-discovery-proto`, `mantis-publish-core`, `mantis-publish-netty`, `mantis-publish-netty-guice` |
| [mantis-control-plane-api](https://github.com/mantis-mr/mantis-control-plane-api) | library | `mantis-control-plane-core`, `mantis-control-plane-client`, `mantis-control-plane-dynamodb`, `mantis-server-worker-client`, `mantis-client` |
| [mantis-executor](https://github.com/mantis-mr/mantis-executor) | library | `mantis-runtime-loader`, `mantis-rxcontrol`, `mantis-runtime-autoscaler-api`, `mantis-jm-akka`, `mantis-runtime-executor` |
| [mantis-connectors](https://github.com/mantis-mr/mantis-connectors) | library | `mantis-connector-iceberg`, `mantis-connector-job-source`, `mantis-connector-kafka`, `mantis-connector-publish`, `mantis-source-job-kafka`, `mantis-source-job-publish` |
| [mantis-control-plane](https://github.com/mantis-mr/mantis-control-plane) | service | `mantis-control-plane-server`, `mantis-common-akka` |
| [mantis-server-agent](https://github.com/mantis-mr/mantis-server-agent) | service | `mantis-server-agent` |
| [mantis-examples](https://github.com/mantis-mr/mantis-examples) | applications | `mantis-examples-core`, `mantis-examples-groupby-sample`, `mantis-examples-jobconnector-sample`, `mantis-examples-mantis-publish-sample`, `mantis-examples-sine-function`, `mantis-examples-synthetic-sourcejob`, `mantis-examples-twitter-sample`, `mantis-examples-wordcount` |
| [mantis-testcontainers](https://github.com/mantis-mr/mantis-testcontainers) | integration-tests | `mantis-testcontainers` |
| [mantis-docs](https://github.com/mantis-mr/mantis-docs) | documentation | docs, context |

## Origin

See [UPSTREAM-README.md](UPSTREAM-README.md) for the original project overview and [split.json](split.json) for the split manifest.

## License

Apache License 2.0; see [LICENSE](LICENSE).
