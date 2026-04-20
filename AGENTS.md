# AGENTS.md

## Context Files

### Read these when relevant

- `README.md`: project overview, setup, usage, and existing documentation entry point
- `docs/project-status.md`: current implementation status, known issues, next steps
- `docs/architecture.md`: architecture and module responsibilities
- `docs/plans/`: task-specific implementation plans

### Update Rules

When completing a meaningful task:
- Update `docs/project-status.md`
- If the task is large or multi-step, create or update a file in `docs/plans/`
- If architecture changed, update `docs/architecture.md`
- If setup steps, usage, commands, entry points, environment requirements, or externally visible behavior changed, update `README.md`

### Documentation Bootstrapping Rules

When bootstrapping documentation for an existing project:

#### `docs/project-status.md`

Include:
- current project phase
- implemented major features
- features in progress
- known issues or technical debt visible from the code

Do not invent completed features that cannot be verified from the repository.

If uncertain, mark the item as "needs verification".

#### `docs/architecture.md`

Include:
- tech stack
- repository/module structure
- responsibilities of key packages/directories
- main request/data flow
- important integration points
- notable design constraints visible from the code

Keep it concise and code-driven.

Do not write generic architecture descriptions that are not specific to this repository.

## Spring Boot Development Guidelines

### Lombok

* Use `@RequiredArgsConstructor` for constructor injection.
* Use `@Slf4j` for logging.
* Use `@Builder(setterPrefix = "with")` for complex object creation when builder style improves readability.
* Avoid `@Data`; prefer `@Getter` and `@Setter` for more granular control.
* Use Lombok selectively; do not hide important business semantics behind annotations.

### Spring Annotations

* Use `@Service` for business logic classes.
* Use `@Repository` for persistence-layer components that access the database directly or encapsulate data access logic.
* For MyBatis, prefer dedicated `Mapper` interfaces for database access.
* Use `@RestController` for web controllers.
* Use `@Component` for generic Spring-managed components.
* Use `@Configuration` for Spring configuration classes.
* Prefer constructor injection in production code.
* Avoid field injection except in tests or framework-constrained scenarios.
* Prefer `@ConfigurationProperties` over multiple `@Value` annotations when binding related configuration properties.
* Prefer placing `@Transactional` in the service layer.
* Do not use `@Order` as a workaround for poor dependency design.

### Layered Architecture

* For new projects, prefer a clear layered structure.
* For existing projects, follow the current structure unless refactoring is explicitly requested.

Recommended structure for new projects:

```text
com.example.demo
├── DemoApplication.java
├── config/
├── controller/
├── service/
│   ├── UserService.java
│   └── impl/
├── mapper/
├── entity/
├── request/
├── response/
├── common/
│   ├── constant/
│   ├── enums/
│   ├── exception/
│   ├── result/
│   ├── util/
│   └── context/
└── job/
```

### Controllers

* Validate request payloads with Bean Validation annotations and `@Valid`.
* Return consistent response structures.

### Services

* Define service interfaces and implementation classes separately. Use `XxxService` for the interface and `XxxServiceImpl` for the implementation.
* Services should contain business orchestration and transaction boundaries.
* Keep service methods focused and cohesive.
* Avoid persistence-specific details leaking into higher layers.

### Exception Handling

* Create custom domain exceptions by extending `RuntimeException`.
* Use `@RestControllerAdvice` and `@ExceptionHandler` for global exception handling.
* Map exceptions to appropriate HTTP status codes.
* Do not expose internal exception details to API consumers.
* Log exceptions with enough context for troubleshooting.

### Testing

* Use JUnit 5 for unit and integration tests.
* Use Mockito for mocking dependencies in unit tests.
* Use `@WebMvcTest(ControllerClass.class)` for controller-layer tests.
* Use `@SpringBootTest` only for integration tests that require full Spring context.
* Prefer unit tests for isolated business logic.
* Use given/when/then structure when it improves test readability.
* Avoid reflection in tests unless it is explicitly required.
* Avoid business logic in tests; focus on behavior verification.

### Logging

* Use `@Slf4j` for logging.
* Log at appropriate levels: `DEBUG`, `INFO`, `WARN`, `ERROR`.
* Use parameterized logging with `{}` placeholders instead of string concatenation.
* Include useful tracing identifiers when appropriate, such as requestId, traceId, userId, or entityId.
* Avoid logging sensitive data such as secrets, tokens and passwords.
* Prefer structured logging when supported by the logging platform.

### Naming Conventions

* Suffix API request models with `Request`.
* Suffix API response models with `Response`.
* Use `Dto` for internal transfer objects when needed.
* Use clear package names by responsibility, for example `controller`, `service`, `repository`, `mapper`, `config`.

### REST API Design

* Use HTTP methods semantically: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`.
* Return appropriate HTTP status codes.
* Keep API contracts consistent and backward-compatible where practical.

### Comments

* Do not delete existing comments unless they are incorrect, obsolete, or no longer relevant to the code.
* New or modified code should include necessary comments.
* Prefer Chinese for code comments.
* When changing logic, update related comments together with the code.