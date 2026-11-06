---
name: java-spring
description: Use when reading, explaining or changing a Java 17 / Spring Boot 2.7 Maven service under ~/source/gitlab/regcef (or another client repo), or when a Maven build fails with a dependency, Nexus or compiler error.
---

# Java / Spring Boot / Maven

Client microservices, read-only by default.

## The stack

- **Java 17**, **Spring Boot 2.7.x** — so `javax.*`, not `jakarta.*`.
- **Maven** with a wrapper that is committed **non-executable**: run `bash mvnw …` or `mvn …`.
  `./mvnw` fails with permission denied; do not `chmod +x` and commit the mode change to a
  client repo.
- Modules under `~/source/gitlab/regcef/`: `regcef-bff-ms` (BFF, OAuth2 resource server,
  mockoon config), `regcef-gestione-assistiti-ms`, `regcef-library`, `regcef-database`.
- Common deps: Lombok + MapStruct, Spring Security OAuth2 resource server, Sleuth, Actuator,
  springdoc-openapi-ui, JUnit 5 + Mockito.

## Rules

- **No jdtls.** Diagnostics come from the build: `bash mvnw -q -DskipTests compile`.
- **Client repositories are read-only by default.** Propose a diff, never push, never change
  a branch you do not own. Nexus credentials live in `settings.xml` — never print them.
- **Maven failures are usually credentials or a missing mirror**, not the code. Read the
  error before reaching for a dependency change.
- **Tests**: `bash mvnw test` (or `-Dtest=…` for one class). Paste the output.

## Spring Boot 2.7 specifics

- `spring-boot-starter-*` under a `2.7.x` parent; do not bump to Boot 3 (it flips to
  `jakarta.*` and breaks every import).
- Configuration in `application*.yaml`; OAuth2 via `spring-security-oauth2-resource-server`.
