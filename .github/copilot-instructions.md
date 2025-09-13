# Copilot Instructions

This Spring Boot learning project (`splearn`) helps developers practice Spring Boot concepts with JPA, MySQL, and modern Java development patterns.

## Project Structure

**Base Package**: `davidspring.splearn` - All Java classes should be created under this package
**Java Version**: 21 (configured via `.sdkmanrc` for SDKMAN users)
**Build Tool**: Gradle with Kotlin DSL (`build.gradle.kts`)

## Development Environment

**Prerequisites**:
- Java 21+ (use `sdk env` to auto-configure from `.sdkmanrc`)
- Docker for database (MySQL runs in container)

**Key Commands**:
```bash
# Environment setup
sdk env                           # Auto-configure Java 21 via SDKMAN

# Build and run
./gradlew bootRun                 # Start application (port 8080)
./gradlew build                   # Full build with tests
./gradlew test                    # Run tests only
./gradlew clean                   # Clean build artifacts

# Database
docker compose up                 # Start MySQL on port 3307
docker compose down               # Stop database
```

## Database Configuration

**Development**: H2 (in-memory, automatic)
**Production**: MySQL via Docker Compose
- Database: `splearn`
- User: `spring` / Password: `secret`  
- Port: 3307 (mapped from container port 3306)
- Connection configured via Spring Boot Docker Compose support

## Architecture Patterns

**Database Access**: 
- Use Spring Data JPA repositories
- Entities should use Lombok for boilerplate reduction
- Follow `@Entity`, `@Repository`, `@Service`, `@Controller` layering

**Configuration**:
- Primary config in `application.yml` (minimal by design)
- Database connection auto-configured via `spring-boot-docker-compose`
- No explicit datasource configuration needed

**Testing**:
- Use `@SpringBootTest` for integration tests
- H2 automatically used for tests (no additional config needed)
- Test classes should follow `*Tests.java` naming convention

## Code Conventions

**Package Structure**:
```
davidspring.splearn/
├── entity/          # JPA entities
├── repository/      # Spring Data repositories  
├── service/         # Business logic
├── controller/      # REST controllers
└── config/          # Configuration classes
```

**Dependencies Available**:
- Spring Boot Web (REST endpoints)
- Spring Data JPA (database access)
- Lombok (reduce boilerplate)
- MySQL Connector + H2 (dual database support)
- JUnit 5 (testing)

## Common Tasks

**Adding a new entity**:
1. Create `@Entity` class in `entity` package
2. Use Lombok annotations (`@Data`, `@Entity`, `@Table`)
3. Create corresponding `@Repository` interface extending `JpaRepository`
4. Add `@Service` class for business logic
5. Create `@RestController` for API endpoints

**Database changes**:
- Application auto-connects to Docker MySQL when running
- Use `./gradlew test` to verify changes work with H2
- No manual schema management - rely on JPA auto-DDL

**Adding dependencies**:
- Edit `build.gradle.kts` dependencies block
- Follow existing Spring Boot starter pattern
- Refresh Gradle after changes