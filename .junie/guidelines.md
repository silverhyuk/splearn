Project: splearn (Spring Boot + Gradle, Java 21)

This document captures project-specific knowledge to speed up local setup, builds, testing, and ongoing development.

Build and Configuration
- Java runtime requirement: Use JDK 17+ to run the Gradle build (plugins require >= 17). The project’s Java toolchain compiles target code with JDK 21.
  - If you see an error like “Dependency requires at least JVM runtime version 17. This build uses a Java 8 JVM,” switch your Gradle JVM to JDK 17+.
  - Recommended: JDK 21 (LTS). 
  - Options to point Gradle at a specific JDK:
    - Temporarily: export JAVA_HOME=/path/to/jdk-21 and ensure $JAVA_HOME/bin is first on PATH before running ./gradlew.
    - Gradle property: create gradle.properties (project or ~/.gradle) with org.gradle.java.home=/absolute/path/to/jdk-21.
- Build tooling
  - Gradle Wrapper 8.x (use the wrapper: ./gradlew …).
  - Spring Boot 3.5.3 with dependency-management plugin 1.1.7.
- Repositories: Maven Central.
- Dependencies of note
  - Runtime DB drivers: H2 (embedded), MySQL connector/J. You can run locally with H2 by default (no DB config required).
  - developmentOnly("org.springframework.boot:spring-boot-docker-compose") enables Boot’s Docker Compose integration when running the app.
  - Lombok is enabled (annotationProcessor + compileOnly). Ensure your IDE has Lombok plugin and annotation processing turned on if you add Lombok-annotated code.
- Application configuration
  - src/main/resources/application.yml defines only spring.application.name. No explicit datasource properties are set; Spring Boot will auto-configure H2 in-memory DB when no external database is provided.
  - To use MySQL, provide datasource properties (example below) or rely on Boot’s Docker Compose integration.

Run the Application
- With H2 (no external DB):
  - ./gradlew bootRun
  - Or build and run: ./gradlew clean bootJar && java -jar build/libs/splearn-0.0.1-SNAPSHOT.jar
- With MySQL via Docker Compose:
  - The root compose.yaml sets up mysql:latest on host port 3307, database "splearn", user "spring", password "secret", root password "verysecret".
  - Start manually: docker compose up -d
  - Configure Spring Boot (application-local.yml or environment variables). Example application-local.yml:
    spring:
      datasource:
        url: jdbc:mysql://localhost:3307/splearn
        username: spring
        password: secret
      jpa:
        hibernate:
          ddl-auto: update
        properties:
          hibernate:
            dialect: org.hibernate.dialect.MySQL8Dialect
  - Then run with the profile: ./gradlew bootRun --args='--spring.profiles.active=local'
- With Spring Boot Docker Compose integration (developmentOnly starter):
  - In Spring Boot 3.1+, if compose.yaml is present at the project root, Boot can manage lifecycle on application start (dev only). Ensure Docker is running. If you opt in, Boot will start the defined services when the app launches from your IDE/bootRun. Consult Spring Boot docs if you want to customize service readiness and env mapping.

Testing
- Framework and conventions
  - JUnit 5 (JUnit Platform) via spring-boot-starter-test; Gradle is configured to useJUnitPlatform().
  - Default package: davidspring.splearn. Keep test classes under src/test/java mirroring main package structure.
- Run all tests
  - ./gradlew test
  - To run a specific test class: ./gradlew test --tests "davidspring.splearn.SplearnApplicationTests"
  - To run a single method: ./gradlew test --tests "davidspring.splearn.SplearnApplicationTests.contextLoads"
  - Note: The Gradle build and plugin resolution require running on JDK 17+.
- Adding a new test (example)
  - Example unit test that does not require Spring context:
    package davidspring.splearn;

    import org.junit.jupiter.api.Test;
    import static org.junit.jupiter.api.Assertions.*;

    class SimpleMathTests {
        int add(int a, int b) { return a + b; }

        @Test
        void addsNumbers() {
            assertEquals(5, add(2, 3));
        }
    }
  - Example Spring Boot integration test (context load):
    package davidspring.splearn;

    import org.junit.jupiter.api.Test;
    import org.springframework.boot.test.context.SpringBootTest;

    @SpringBootTest
    class SplearnApplicationTests {
        @Test
        void contextLoads() {}
    }
- Tips
  - Prefer plain JUnit tests for pure logic (fast). Use @SpringBootTest for slice/integration tests only when necessary.
  - Use @DataJpaTest, @WebMvcTest, etc., for focused slices to speed up integration testing.
  - H2 is on the classpath; for repository tests use H2 by default unless you specifically need MySQL semantics. For MySQL-specific behavior, run the compose service and point your datasource to localhost:3307.

Development Notes and Conventions
- Java 21 language features are available; ensure your IDE’s project SDK is set to 21 for code assistance even though Gradle can still compile via toolchains.
- Package structure starts at davidspring.splearn; place new code under src/main/java/davidspring/splearn to keep component scanning straightforward.
- Spring Boot 3.5.x uses Jakarta EE 10+ APIs (jakarta.*). When adding dependencies or code that previously used javax.*, migrate to jakarta.* equivalents.
- Database
  - Start with H2 during early development to avoid external dependencies.
  - Switch to MySQL when you need to verify DDL, indexes, collations, or MySQL-specific SQL. Update application-*.yml with datasource settings shown above.
- Docker Compose
  - The compose file maps MySQL 3306 to host 3307; ensure your local MySQL (if any) isn’t already using 3307. You can change the host port if needed.
  - Consider using Spring Boot’s testcontainers for integration tests that require real MySQL without a persistent external dependency.
- Lombok
  - If you add Lombok annotations (e.g., @Getter/@Setter/@Builder), enable annotation processing in your IDE. The project’s Gradle already includes annotationProcessor and compileOnly for Lombok.

Troubleshooting
- Gradle complains about JVM 8 (or similar): Use JDK 17+ to run Gradle. Setting JAVA_HOME to JDK 21 is recommended.
- Tests fail to discover with JUnit 5: Ensure useJUnitPlatform() is present (it is), and your tests use org.junit.jupiter.* annotations.
- MySQL connection refused: Verify docker compose ps shows mysql healthy; confirm port 3307 is open; check credentials and URL.

Verified commands (expected)
- ./gradlew clean build                # Full build with tests (requires JDK 17+ for Gradle)
- ./gradlew test                       # Run test suite
- ./gradlew bootRun                    # Run app (H2 by default)
- docker compose up -d                 # Start MySQL from compose.yaml, host port 3307

Note: Running the Gradle build requires a Java 17+ runtime for the Gradle process itself due to Spring Boot 3.5.x plugin requirements; the toolchain then compiles with JDK 21. Ensure your local environment adheres to this to reproduce the commands above.