# Projeto-Maven

A Java Maven project for learning software testing practices with CI/CD integration.

## Structure

- `src/main/java/com/exemplo/` — Main source code
- `src/test/java/com/exemplo/` — Test classes
- `.github/workflows/` — GitHub Actions CI workflow
- `pom.xml` — Maven build configuration

## Build & Test

Requires Java 17 and Maven.

```bash
mvn clean test
```

## Dependencies

- **JUnit Jupiter 5.10.0** — Unit testing framework (test scope)
- **H2 Database 2.4.240** — In-memory database (runtime scope)

## Notes

This project was developed as a learning exercise for software testing and CI/CD workflows.
