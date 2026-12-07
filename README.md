# spring-data-webflux-sample

[![Java CI with Maven](https://github.com/hendisantika/spring-data-webflux-sample/actions/workflows/maven.yml/badge.svg)](https://github.com/hendisantika/spring-data-webflux-sample/actions/workflows/maven.yml)
![JDK](https://img.shields.io/badge/JDK-25-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.0-brightgreen)
![Kotlin](https://img.shields.io/badge/Kotlin-2.5.0-7F52FF)

Sample reactive microservice built with **Spring WebFlux** and **Spring Data R2DBC**, written in **Kotlin**.

## Tech Stack

| Component        | Version / Library                                  |
|------------------|----------------------------------------------------|
| JDK              | 25 (Temurin in CI)                                 |
| Spring Boot      | 4.2.0                                              |
| Kotlin           | 2.5.0 (`spring` all-open + `no-arg` compiler plugins) |
| Web              | Spring WebFlux (Reactor Netty)                     |
| Persistence      | Spring Data R2DBC + `r2dbc-postgresql`             |
| JSON             | Jackson 3 + `jackson-module-kotlin`                |
| Test             | JUnit 5, Spring Boot Test, in-memory `r2dbc-h2`    |
| Build            | Maven (multi-module)                               |

## Project Structure

```
.
├── pom.xml                 # Aggregator pom (packaging: pom)
├── employee-service/       # Employee service (Spring Boot + Kotlin)
│   ├── pom.xml
│   └── src/
│       ├── main/kotlin/    # Application sources
│       └── test/kotlin/    # Tests
└── .github/
    ├── workflows/maven.yml # CI pipeline
    └── dependabot.yml      # Automated dependency updates
```

## Prerequisites

- JDK 25 (e.g. `sdk install java 25-tem`)
- Maven 3.9+ (or use the bundled `employee-service/mvnw`)
- PostgreSQL (only needed to run the service; tests use in-memory H2)

## Build & Test

```bash
mvn -B verify
```

## Run

Configure the R2DBC connection in `employee-service/src/main/resources/application.properties`:

```properties
spring.r2dbc.url=r2dbc:postgresql://localhost:5432/employee
spring.r2dbc.username=postgres
spring.r2dbc.password=postgres
```

Then start the service:

```bash
cd employee-service
./mvnw spring-boot:run
```

## CI

GitHub Actions ([`maven.yml`](.github/workflows/maven.yml)) runs on every push / pull request to `master`:

1. Builds and tests the project with **JDK 25** (`mvn -B verify`).
2. On push to `master`, submits the Maven dependency graph to GitHub to improve Dependabot alerts.

## Dependabot

[`dependabot.yml`](.github/dependabot.yml) checks for updates **weekly (Monday 05:00 Asia/Jakarta)**:

- **Maven** (root & `employee-service`) — Spring Boot and Kotlin updates are grouped into single PRs; other minor/patch updates are grouped together.
- **GitHub Actions** — all action updates grouped into one PR.
- PRs are labelled (`dependencies`, `java` / `github-actions`) and use conventional commit prefixes (`build(deps)`, `ci(deps)`).

## Author

**Hendi Santika** — [s.id/hendisantika](https://s.id/hendisantika) · Telegram [@hendisantika34](https://t.me/hendisantika34)
