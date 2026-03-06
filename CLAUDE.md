# CLAUDE.md - Spring PetClinic

## Project Overview

Spring PetClinic is a sample Spring Boot web application demonstrating best practices for building Java web applications. It uses Spring MVC with Thymeleaf templates to manage a veterinary clinic's data (owners, pets, vets, and visits).

- **Spring Boot version**: 4.0.1
- **Java version**: 17 (minimum required)
- **License**: Apache License 2.0

---

## Build System

The project supports both **Maven** and **Gradle**.

### Maven (primary)

```bash
# Run the application
./mvnw spring-boot:run

# Run all tests
./mvnw test

# Full build with verification (includes checkstyle, format checks)
./mvnw verify

# Build a container image
./mvnw spring-boot:build-image

# Recompile CSS from SCSS sources
./mvnw package -P css

# Update project version
./mvnw versions:set -DnewVersion=<new-version>
```

### Gradle (alternative)

```bash
# Run the application
./gradlew bootRun

# Run all tests
./gradlew test
```

> Note: The CSS build profile (`-P css`) is only available in Maven, not Gradle.

---

## Project Structure

```
spring-petclinic/
├── src/
│   ├── checkstyle/                   # Checkstyle configuration
│   │   ├── nohttp-checkstyle.xml
│   │   └── nohttp-checkstyle-suppressions.xml
│   ├── main/
│   │   ├── java/org/springframework/samples/petclinic/
│   │   │   ├── PetClinicApplication.java       # Main entry point (@SpringBootApplication)
│   │   │   ├── PetClinicRuntimeHints.java      # GraalVM native image hints
│   │   │   ├── model/                          # Shared base domain classes
│   │   │   │   ├── BaseEntity.java             # Base JPA entity with id + isNew()
│   │   │   │   ├── NamedEntity.java            # BaseEntity + name field
│   │   │   │   └── Person.java                 # BaseEntity + firstName/lastName
│   │   │   ├── owner/                          # Owner/Pet/Visit domain
│   │   │   │   ├── Owner.java
│   │   │   │   ├── OwnerController.java
│   │   │   │   ├── OwnerRepository.java
│   │   │   │   ├── Pet.java
│   │   │   │   ├── PetController.java
│   │   │   │   ├── PetType.java
│   │   │   │   ├── PetTypeFormatter.java
│   │   │   │   ├── PetTypeRepository.java
│   │   │   │   ├── PetValidator.java
│   │   │   │   ├── Visit.java
│   │   │   │   └── VisitController.java
│   │   │   ├── vet/                            # Vet/Specialty domain
│   │   │   │   ├── Specialty.java
│   │   │   │   ├── Vet.java
│   │   │   │   ├── VetController.java
│   │   │   │   ├── VetRepository.java
│   │   │   │   └── Vets.java                   # XML/JSON wrapper for vet list
│   │   │   └── system/                         # Infrastructure/config
│   │   │       ├── CacheConfiguration.java
│   │   │       ├── CrashController.java
│   │   │       ├── WebConfiguration.java
│   │   │       └── WelcomeController.java
│   │   ├── resources/
│   │   │   ├── application.properties          # Main config (H2 default)
│   │   │   ├── application-mysql.properties    # MySQL profile config
│   │   │   ├── application-postgres.properties # PostgreSQL profile config
│   │   │   ├── db/
│   │   │   │   ├── h2/                         # H2 schema + seed data
│   │   │   │   ├── mysql/                      # MySQL schema + seed data
│   │   │   │   └── postgres/                   # PostgreSQL schema + seed data
│   │   │   ├── messages/                       # i18n bundles (en, de, es, fa, ko, pt, ru, tr)
│   │   │   ├── static/resources/               # CSS, fonts, images
│   │   │   └── templates/                      # Thymeleaf HTML templates
│   │   └── scss/                               # SCSS source files (compile to CSS)
│   └── test/
│       └── java/org/springframework/samples/petclinic/
│           ├── PetClinicIntegrationTests.java   # Full integration tests (H2)
│           ├── MySqlIntegrationTests.java        # MySQL tests (Testcontainers)
│           ├── PostgresIntegrationTests.java     # PostgreSQL tests (Docker Compose)
│           ├── MysqlTestApplication.java         # Test main() for MySQL dev
│           ├── model/ValidatorTests.java
│           ├── owner/                            # Owner/Pet/Visit controller+unit tests
│           ├── service/ClinicServiceTests.java
│           ├── system/                           # System controller tests
│           └── vet/                              # Vet controller+unit tests
├── docker-compose.yml                            # MySQL + PostgreSQL services
├── k8s/                                          # Kubernetes manifests
├── pom.xml
├── build.gradle
└── settings.gradle
```

---

## Architecture

### Domain Model

The application follows a **layered architecture** without a separate service layer — controllers interact directly with Spring Data JPA repositories.

**Entity hierarchy:**
- `BaseEntity` — `@MappedSuperclass` with `Integer id` + `isNew()` helper
  - `NamedEntity` — adds `name` field (used by `PetType`, `Specialty`)
  - `Person` — adds `firstName`/`lastName` (used by `Owner`, `Vet`)
    - `Owner` — has a `List<Pet>` (EAGER, CASCADE ALL)
    - `Vet` — has a `Set<Specialty>` (EAGER)

**Key relationships:**
- `Owner` → `Pet` (one-to-many, cascade all, eager)
- `Pet` → `Visit` (one-to-many)
- `Pet` → `PetType` (many-to-one)
- `Vet` → `Specialty` (many-to-many via `vet_specialties`)

### Controllers (Spring MVC)

All controllers are package-private classes annotated with `@Controller`. They use constructor injection and return Thymeleaf view names or `ModelAndView`.

| Controller | Routes |
|---|---|
| `WelcomeController` | `GET /` |
| `OwnerController` | `GET/POST /owners/**` |
| `PetController` | `GET/POST /owners/{ownerId}/pets/**` |
| `VisitController` | `GET/POST /owners/{ownerId}/pets/{petId}/visits/**` |
| `VetController` | `GET /vets.html`, `GET /vets` (JSON) |
| `CrashController` | `GET /oups` (error demo) |

**Pagination:** `OwnerController` and `VetController` paginate results using Spring Data's `Pageable` with a page size of 5.

**REST endpoint:** `VetController.showResourcesVetList()` is annotated `@ResponseBody` and returns JSON at `GET /vets`.

### Repositories

All repositories extend `JpaRepository<T, Integer>` and use Spring Data query method naming conventions. No custom `@Query` annotations are used — queries are derived from method names.

### Caching

The `vets` query result is cached using JCache (JSR-107) backed by **Caffeine**. Cache configuration lives in `CacheConfiguration.java`. Only the `vets` cache is configured.

### Templates

Thymeleaf HTML5 templates in `src/main/resources/templates/`. A shared layout fragment is in `templates/fragments/layout.html`. Input and select field fragments are reused via `fragments/inputField.html` and `fragments/selectField.html`.

---

## Database Configuration

Default database is **H2 (in-memory)**, initialized via SQL scripts on startup.

| Profile | Database | Command |
|---|---|---|
| (default) | H2 in-memory | `./mvnw spring-boot:run` |
| `mysql` | MySQL | `./mvnw spring-boot:run -Dspring-boot.run.profiles=mysql` |
| `postgres` | PostgreSQL | `./mvnw spring-boot:run -Dspring-boot.run.profiles=postgres` |

**Key `application.properties` settings:**
```properties
database=h2
spring.sql.init.schema-locations=classpath*:db/${database}/schema.sql
spring.sql.init.data-locations=classpath*:db/${database}/data.sql
spring.jpa.hibernate.ddl-auto=none           # DDL managed by SQL scripts
spring.jpa.open-in-view=false
spring.jpa.hibernate.naming.physical-strategy=org.hibernate.boot.model.naming.PhysicalNamingStrategySnakeCaseImpl
spring.jpa.properties.hibernate.default_batch_fetch_size=16
```

**Database schema tables:** `owners`, `pets`, `types`, `visits`, `vets`, `specialties`, `vet_specialties`

### Starting databases via Docker

```bash
# MySQL
docker compose up mysql

# PostgreSQL
docker compose up postgres
```

Credentials (all databases): user=`petclinic`, password=`petclinic`, db=`petclinic`

---

## Testing

### Test Types

| Test class | Type | Database |
|---|---|---|
| `OwnerControllerTests`, `PetControllerTests`, etc. | `@WebMvcTest` + Mockito | None (mocked) |
| `ValidatorTests`, `VetTests`, etc. | Unit tests | None |
| `ClinicServiceTests` | `@DataJpaTest` | H2 |
| `PetClinicIntegrationTests` | `@SpringBootTest` | H2 |
| `MySqlIntegrationTests` | `@SpringBootTest` + Testcontainers | MySQL (Docker) |
| `PostgresIntegrationTests` | `@SpringBootTest` + Docker Compose | PostgreSQL |

### Running Tests

```bash
# All tests (H2 only, no Docker needed)
./mvnw test

# Full verification including integration tests
./mvnw verify

# MySQL integration tests (requires Docker)
./mvnw test -Dspring.profiles.active=mysql
```

### Test Conventions

- Controller tests use `@WebMvcTest(ControllerClass.class)` with `MockMvc`
- Dependencies are mocked with `@MockitoBean` (Spring Boot 3.4+ style)
- Use `given(...).willReturn(...)` (BDDMockito style) for mock setup
- Annotate with `@DisabledInNativeImage` and `@DisabledInAotMode` for tests that don't support GraalVM native compilation
- Test class names mirror the class under test with a `Tests` suffix
- Test methods use `testXxx()` naming convention

---

## Code Style and Conventions

### Formatting

The project enforces **Spring Java Format** (via `spring-javaformat-maven-plugin`). The format is validated on every `./mvnw validate` and `./mvnw verify`.

To apply formatting automatically:
```bash
./mvnw spring-javaformat:apply
```

### Checkstyle

**nohttp-checkstyle** enforces that no HTTP (non-HTTPS) URLs appear in source files. Configuration is in `src/checkstyle/nohttp-checkstyle.xml`.

### Code Conventions

- **Visibility**: Controllers and configuration classes are package-private (no `public` modifier) unless Spring requires otherwise
- **Constructor injection**: All dependencies injected via constructor, no `@Autowired` on fields
- **No service layer**: Controllers call repositories directly — this is intentional for this sample app
- **Entity IDs**: Always `Integer` (nullable), not `int`. Use `isNew()` to check if an entity has been persisted
- **Validation**: Bean Validation (`jakarta.validation`) annotations on entity fields; `@Valid` on controller method parameters
- **`@InitBinder`**: Used in controllers to disallow binding of the `id` field from form parameters
- **`@ModelAttribute`**: Used to look up existing entities by path variable before controller methods run
- **Flash attributes**: Use `RedirectAttributes.addFlashAttribute("message", ...)` for success and `"error"` for failure after form POST redirects
- **Copyright header**: All source files must include the Apache 2.0 copyright header

### Naming Conventions

- Entity classes: `PascalCase`, singular (e.g., `Owner`, `Pet`, `Visit`)
- Repository interfaces: `<Entity>Repository` (e.g., `OwnerRepository`)
- Controller classes: `<Domain>Controller` (e.g., `OwnerController`, `VetController`)
- View constants: `VIEWS_<DOMAIN>_<NAME>` (e.g., `VIEWS_OWNER_CREATE_OR_UPDATE_FORM`)
- Database columns: `snake_case` (via Hibernate's `PhysicalNamingStrategySnakeCaseImpl`)

---

## Key Dependencies

| Dependency | Purpose |
|---|---|
| `spring-boot-starter-webmvc` | Spring MVC web framework |
| `spring-boot-starter-data-jpa` | Spring Data JPA + Hibernate |
| `spring-boot-starter-thymeleaf` | Thymeleaf templating engine |
| `spring-boot-starter-validation` | Bean Validation (Jakarta) |
| `spring-boot-starter-cache` + `caffeine` | JCache-backed caching |
| `spring-boot-starter-actuator` | Health/metrics endpoints |
| `h2` | Default in-memory database |
| `mysql-connector-j` | MySQL JDBC driver |
| `postgresql` | PostgreSQL JDBC driver |
| `webjars` (bootstrap, font-awesome) | Frontend CSS/JS via WebJars |
| `spring-boot-devtools` | Hot reload during development |
| `testcontainers` | Docker-based integration tests |
| `jacoco` | Code coverage reports |

---

## CI/CD

GitHub Actions workflows in `.github/workflows/`:

| Workflow | Trigger | What it does |
|---|---|---|
| `maven-build.yml` | Push/PR to `main` | `./mvnw -B verify` on JDK 17 |
| `gradle-build.yml` | Push/PR to `main` | Gradle build |
| `deploy-and-test-cluster.yml` | (scheduled/manual) | Cluster deployment tests |

**DCO**: All commits must include a `Signed-off-by` trailer. See `.github/dco.yml`.

---

## GraalVM Native Image

The project supports building a native executable via GraalVM. Runtime hints are registered in `PetClinicRuntimeHints.java`. Build with:

```bash
./mvnw native:compile -Pnative
```

Some tests are annotated `@DisabledInNativeImage` and `@DisabledInAotMode` because they cannot run in native or AOT compilation modes.

---

## CSS / Frontend

- CSS lives in `src/main/resources/static/resources/css/petclinic.css`
- It is **generated** from SCSS sources in `src/main/scss/`
- Bootstrap 5 SCSS is pulled from the `bootstrap` WebJar at build time
- To regenerate after changing SCSS:
  ```bash
  ./mvnw package -P css
  ```
- Do **not** manually edit `petclinic.css` — edit the `.scss` files instead

---

## Internationalization

Message bundles are in `src/main/resources/messages/`. Available locales: `en`, `de`, `es`, `fa`, `ko`, `pt`, `ru`, `tr`. Default is `messages.properties`. Add new UI strings to all locale files to maintain parity — the `I18nPropertiesSyncTest` test verifies all locale files have the same keys.

---

## Actuator Endpoints

All actuator endpoints are exposed by default:
```properties
management.endpoints.web.exposure.include=*
```

Available at `http://localhost:8080/actuator/`. Includes build info (`/actuator/info`) populated from `git.properties` and `META-INF/build-info.properties`.

---

## Common Development Tasks

### Add a new entity/feature

1. Create the entity class extending `BaseEntity` (or `NamedEntity`/`Person`) in the appropriate package
2. Create a `JpaRepository` interface in the same package
3. Add SQL schema changes to all three `db/{h2,mysql,postgres}/schema.sql` files
4. Add seed data to all three `db/{h2,mysql,postgres}/data.sql` files
5. Create the controller with `@Controller` (package-private), constructor-injected repository
6. Add Thymeleaf templates in `src/main/resources/templates/<domain>/`
7. Write `@WebMvcTest` tests for the controller
8. Run `./mvnw verify` to confirm all style checks and tests pass

### Switch database

```bash
# MySQL (start DB first)
docker compose up -d mysql
./mvnw spring-boot:run -Dspring-boot.run.profiles=mysql

# PostgreSQL (start DB first)
docker compose up -d postgres
./mvnw spring-boot:run -Dspring-boot.run.profiles=postgres
```

### View H2 console

While running with default profile, go to `http://localhost:8080/h2-console`. Use the JDBC URL printed to the console at startup (format: `jdbc:h2:mem:<uuid>`).
