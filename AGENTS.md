# AGENTS.md

## Cursor Cloud specific instructions

This is a pure Java Maven project (Isolation Forest anomaly detection library). No external services, databases, or containers are needed.

### Prerequisites

- JDK 8+ (JDK 21 works fine via backward compatibility)
- Apache Maven 3.x (`sudo apt-get install -y maven` if not present)

### Build & Run

- **Compile:** `mvn compile`
- **Package (fat JAR):** `mvn package`
- **Run demo:** `java -cp target/classes Test`
  - Trains an Isolation Forest on 1000 random 2D samples (990 normal in [0,10], 10 anomalies near 100) and prints labels (1=normal, 0=anomaly).

### Notes

- The `pom.xml` assembly plugin sets `mainClass` to `Demo`, but the actual main class is `Test`. Running via `java -jar` on the fat JAR will fail with `ClassNotFoundException: Demo`. Use `java -cp target/classes Test` instead.
- There are no automated tests (no test framework configured). The only verification is running `Test.main()`.
- No lint tooling is configured in the project.
