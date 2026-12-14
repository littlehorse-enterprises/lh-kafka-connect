# LittleHorse Connectors for Kafka Connect

## Dependencies

- docker
- java

## Utilities

- httpie
- jq
- pre-commit

## Getting Started

Install pre-commit hooks:

```shell
pre-commit install
```

Build plugin bundle:

```shell
./gradlew buildConfluentBundle
```

Run compose (builds the plugin bundle first):

```shell
./gradlew dockerComposeUp
```

Rebuild the plugin bundle and restart Kafka Connect to load the new build:

```shell
./gradlew updateConfluentBundle
```

Check that LH plugin was installed:

```shell
http :8083/connector-plugins connectorsOnly==false | jq -r '.[].class|select(startswith("io.littlehorse"))'
```

## Services

The `dockerComposeUp` task starts the following services, available on `localhost`:

| Service           | Port    | Description                                 |
|-------------------|---------|---------------------------------------------|
| `kafka1`          | `19092` | Kafka broker (external listener)            |
| `kafka2`          | `29092` | Kafka broker (external listener)            |
| `kafka3`          | `39092` | Kafka broker (external listener)            |
| `schema-registry` | `8081`  | Confluent Schema Registry REST API          |
| `kafka-connect`   | `8083`  | Kafka Connect REST API                      |
| `kafka-ui`        | `8090`  | Kafka & Kafka Connect web UI                |
| `apicurio`        | `8080`  | Apicurio Registry v3 REST API               |
| `apicurio-ui`     | `8888`  | Apicurio Registry web UI                    |
| `littlehorse`     | `2023`  | LittleHorse gRPC API                        |
| `littlehorse-ui`  | `3000`  | LittleHorse dashboard                       |

## Tests

Run unit tests:

```shell
./gradlew test
```

Run e2e tests:

```shell
./gradlew e2e
```

## Locally scanning JVM dependencies 

From the repository root, use the Gradle wrapper with JDK 17 and internet access.
OWASP Dependency-Check scans the resolved dependencies of the connector,
`examples-common`, and the example modules. It skips test configurations by
default and uses a mirror of the NVD feed.
For additional coverage from Sonatype OSS Index, generate a
[Sonatype Guide user token](https://help.sonatype.com/en/manage-guide-user-tokens.html).
In Bash or Zsh, run `read`, paste the token with input hidden, then export it.

```shell
read -rs SONATYPE_GUIDE_TOKEN
export SONATYPE_GUIDE_TOKEN
```

```shell
./gradlew dependencyCheckAggregate --rerun-tasks
```

The first scan downloads vulnerability data. Later scans reuse the local cache.
To refresh the cache separately, run `./gradlew dependencyCheckUpdate`.
Open `build/reports/dependency-check/dependency-check-report.html` after a
successful scan. Gradle can report success even when the report contains findings.

The [suppression file](gradle/dependency-check-suppressions.xml) records the
advisory and evidence for each verified false positive. Its rules match specific
Maven artifact versions, so a dependency upgrade triggers a fresh review if the
same CVE appears again.

In the report, check **Referenced In Projects/Scopes** for each finding.
`connector:runtimeClasspath` supplies the dependencies bundled in the shaded
connector JAR. Kafka Connect also appears on `connector:compileClasspath`
because the worker provides its API at runtime. Findings limited to
`example-*` or `examples-common` apply to the examples.
To trace how a dependency enters the bundle, pass its module name to
`dependencyInsight`. This example traces `json-path`.

```shell
./gradlew :connector:dependencyInsight --dependency json-path --configuration runtimeClasspath
```

## Code Style

Apply code style:

```shell
./gradlew spotlessApply
```

## Useful Commands

For more useful commands go to [COMMANDS.md](COMMANDS.md).

## Links

- [Confluent Schema Registry REST Interface](https://docs.confluent.io/platform/current/schema-registry/develop/api.html)
- [Kafka Connect REST Interface](https://docs.confluent.io/platform/current/connect/references/restapi.html)
