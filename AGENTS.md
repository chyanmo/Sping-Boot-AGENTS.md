# AGENTS.md

## Context Files

For an existing project, before starting a task:

1. Read `README.md`
2. Read `docs/project-status.md` if it exists
3. Read `docs/architecture.md` if it exists
4. Read relevant files under `docs/plans/` if the task matches an existing plan

### Update Rules

When completing a meaningful task:

- Update `docs/project-status.md`
- If the task is large or multi-step, create or update a file in `docs/plans/`
- If architecture changed, update `docs/architecture.md`
- If setup steps, usage, commands, entry points, environment requirements, or externally visible behavior changed, update `README.md`

## Comments

- New or modified code should include necessary comments.
- Prefer Chinese for code comments.
- Do not delete existing comments unless they are incorrect, obsolete, or no longer relevant to the code.
- When changing logic, update related comments together with the code.

## Spring Boot + MyBatis Guidelines

### General

- Prefer constructor injection with `@RequiredArgsConstructor`; avoid field injection.
- Prefer `@ConfigurationProperties` for grouped configuration.
- Use `@Slf4j` for logging.
- Avoid `@Data`; use `@Getter`, `@Setter`, `@Builder` selectively.

### Project Structure

- Follow the existing project structure and style unless refactoring is explicitly requested.

Recommended structure for new projects:

```text
com.example.demo
├── config/
├── controller/
├── service/
│   └── impl/
├── mapper/
├── entity/
├── request/
├── response/
├── common/
└── job/
```

### Models

- Suffix API request models with `Request`.
- Suffix API response models with `Response`.
- Use `Dto` for internal transfer objects when needed.
- Use `Entity` objects for database persistence models.

### Controllers

- Validate request payloads with Bean Validation annotations and `@Valid`.
- Return consistent response structures.

### Services

- Define service interfaces and implementation classes separately. Use `XxxService` for the interface and `XxxServiceImpl` for the implementation.
- Services contain business orchestration and transaction boundaries.
- Prefer placing `@Transactional` in the service layer.
- Avoid persistence-specific details leaking into higher layers.

### Exceptions

- Create custom domain exceptions by extending `RuntimeException`.
- Use `@RestControllerAdvice` and `@ExceptionHandler` for global exception handling.
- Do not expose internal exception details to API consumers.
- Log exceptions with enough context for troubleshooting.

### Logging

- Use parameterized logging with `{}` placeholders instead of string concatenation.
- Include identifiers such as requestId, userId, entityId, or traceId when relevant.

### Tests

- Prefer unit tests for isolated business logic.
- Use Mockito for mocking dependencies in unit tests.
- Use `@WebMvcTest` for controller tests.
- Use `@SpringBootTest` only when full Spring context is required.