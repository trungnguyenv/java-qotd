# CLAUDE.md — AI Assistant Guide for java-qotd

## Project Overview

**java-qotd** is a Quote of the Day (QOTD) REST API built with [Quarkus](https://quarkus.io/) (v1.6.1.Final). It exposes a simple JSON API for managing and retrieving famous quotes, backed by an in-memory H2 database using Hibernate ORM with Panache.

- **Group ID**: `com.redhat.developers`
- **Artifact ID**: `java-qotd`
- **Version**: `1.0.0-SNAPSHOT`
- **Java Version**: 11
- **License**: Apache 2.0

---

## Repository Structure

```
java-qotd/
├── src/
│   ├── main/
│   │   ├── java/com/redhat/developers/
│   │   │   ├── Quote.java            # JPA entity (Panache ORM)
│   │   │   └── QuoteResource.java    # JAX-RS REST resource
│   │   ├── resources/
│   │   │   ├── application.properties  # Quarkus/datasource config
│   │   │   ├── import.sql              # Seed data (6 quotes)
│   │   │   └── META-INF/resources/
│   │   │       └── index.html          # Static welcome page
│   │   └── docker/
│   │       ├── Dockerfile.jvm          # Standard JVM container
│   │       ├── Dockerfile.native       # GraalVM native container
│   │       └── Dockerfile.fast-jar     # Quarkus fast-jar container
│   └── test/
│       └── java/com/redhat/developers/
│           ├── GreetingResourceTest.java      # JUnit 5 + RestAssured unit test
│           └── NativeGreetingResourceIT.java  # Native image integration test
├── .mvn/wrapper/                 # Maven wrapper config
├── .s2i/environment              # OpenShift Source-to-Image config
├── pom.xml                       # Maven build definition
├── mvnw / mvnw.cmd               # Maven wrapper scripts
└── README.md                     # User-facing documentation
```

---

## Key Source Files

### `Quote.java` — Entity

- Extends `PanacheEntity` (auto-generates `id` field as `Long`)
- Public fields: `quotation` (String), `author` (String)
- Custom static query: `findQuotesOfAuthor(String author)` — case-insensitive LIKE search using `lower(author)`
- Pattern for case-insensitive format: `"%%%s%%"` applied after lowercasing input

### `QuoteResource.java` — REST Resource

- Base path: `/api`
- Produces/Consumes: `application/json`
- All write operations use `@Transactional`

| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/index` | Returns string `"qotd"` |
| GET | `/api/quotes` | All quotes sorted by author |
| GET | `/api/quotes/random` | Random quote from all quotes |
| GET | `/api/quotes/{quoteId}` | Quote by numeric ID |
| GET | `/api/quotes/author/{author}` | Quotes by author (case-insensitive) |
| GET | `/api/version` | Returns `"v1"` |
| GET | `/api/writtenin` | Returns `"Java"` |
| POST | `/api/quotes/add` | Add a new quote (body: JSON Quote object) |

### Health Endpoints (SmallRye Health)

| Path | Description |
|------|-------------|
| `/health/ready` | Readiness probe |
| `/health/live` | Liveness probe |

---

## Build & Run Commands

### Development (with live reload)
```bash
./mvnw quarkus:dev
```

### Run Unit Tests
```bash
./mvnw test
```

### Package (JVM JAR)
```bash
./mvnw package
# Output: target/java-qotd-1.0.0-SNAPSHOT-runner.jar
java -jar target/java-qotd-1.0.0-SNAPSHOT-runner.jar
```

### Native Executable (requires GraalVM)
```bash
./mvnw package -Pnative
./target/java-qotd-1.0.0-SNAPSHOT-runner
```

### Native Executable via Container (no GraalVM required)
```bash
./mvnw package -Pnative -Dquarkus.native.container-build=true
```

### Integration Tests (native profile)
```bash
./mvnw verify -Pnative
```

---

## Configuration

**`src/main/resources/application.properties`**

```properties
quarkus.datasource.url=jdbc:h2:mem:quotes
quarkus.datasource.driver=org.h2.Driver
quarkus.hibernate-orm.database.generation=drop-and-create
quarkus.hibernate-orm.log.sql=true
quarkus.hibernate-orm.log.bind-param=true
```

- Database is **in-memory H2** — data is reset on every restart
- Schema is **dropped and recreated** on startup; seed data comes from `import.sql`
- SQL and bind parameters are logged (useful for debugging, consider disabling in production)

---

## Testing Conventions

- Framework: **JUnit 5** with `@QuarkusTest`
- HTTP assertions: **RestAssured** (`given().when().get(...).then(...)`)
- Unit tests: annotate with `@QuarkusTest`
- Native integration tests: annotate with `@NativeImageTest`, extend the corresponding `@QuarkusTest` class
- Test file naming: unit tests end in `*Test.java`, native integration tests end in `*IT.java`

Example pattern:
```java
@QuarkusTest
public class SomeResourceTest {
    @Test
    public void testSomeEndpoint() {
        given()
            .when().get("/api/some-path")
            .then()
            .statusCode(200)
            .body(is("expected"));
    }
}
```

---

## Code Conventions

- **Package**: all production code lives in `com.redhat.developers`
- **Entity fields**: use `public` fields (Panache convention) — no getters/setters needed
- **Static queries**: define as `public static` methods on the entity class itself (active record pattern)
- **REST responses**: always wrap in `javax.ws.rs.core.Response` for data endpoints; return plain `String` for simple string endpoints
- **Transactions**: only write operations (`POST`, `PUT`, `DELETE`) need `@Transactional`
- **Sorting**: use `Sort.by("fieldName")` from `io.quarkus.panache.common.Sort`
- **Parameters**: use `io.quarkus.panache.common.Parameters` for named query parameters

---

## Dependencies (pom.xml)

| Extension | Purpose |
|-----------|---------|
| `quarkus-resteasy` | JAX-RS REST framework |
| `quarkus-resteasy-jsonb` | JSON-B serialization for REST |
| `quarkus-jdbc-h2` | H2 in-memory JDBC database |
| `quarkus-hibernate-orm-panache` | Simplified Hibernate ORM |
| `quarkus-smallrye-openapi` | OpenAPI/Swagger UI |
| `quarkus-smallrye-health` | Health check endpoints |
| `quarkus-junit5` (test) | JUnit 5 integration |
| `rest-assured` (test) | HTTP API testing |

---

## Deployment

### OpenShift / Source-to-Image (S2I)

The `.s2i/environment` file configures artifact copying:
```
ARTIFACT_COPY_ARGS=-p -r lib/ *-runner.jar
```

### Docker

Three Dockerfiles are provided in `src/main/docker/`:
- `Dockerfile.jvm` — standard JVM image (UBI8 base)
- `Dockerfile.native` — native executable image (minimal UBI8, port 8080)
- `Dockerfile.fast-jar` — Quarkus fast-jar layout

---

## Common Tasks for AI Assistants

### Adding a New Endpoint
1. Add method to `QuoteResource.java` with `@GET`/`@POST` + `@Path` annotations
2. For queries: add a static method on `Quote.java` using Panache query DSL
3. Add a corresponding test in `GreetingResourceTest.java`

### Adding a New Entity Field
1. Add a `public` field to `Quote.java`
2. Update `import.sql` if the field should be seeded
3. Schema is auto-regenerated (`drop-and-create`) — no migration needed for dev

### Changing Database (dev only)
- Edit `quarkus.datasource.url` in `application.properties`
- Add the corresponding JDBC extension to `pom.xml`

### Debugging SQL
- SQL logging is enabled by default (`quarkus.hibernate-orm.log.sql=true`)
- Check console output during `./mvnw quarkus:dev` or test runs
