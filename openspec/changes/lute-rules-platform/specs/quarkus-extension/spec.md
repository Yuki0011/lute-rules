## REMOVED Requirements

### Requirement: Quarkus extension configuration

**Reason**: Platform and integration strategy changed to Spring Boot 4 + Kotlin; Quarkus extension module removed.

**Migration**: Business and platform use `lute-rules-spring-boot-starter` and `lute-rules-client` to call the Spring Boot platform APIs.

### Requirement: CDI injectable rule client

**Reason**: Replaced by Spring `@Autowired RuleClient` via `lute-rules-spring-boot-starter`.

**Migration**: Add starter dependency and `lute.rules.base-url` configuration.

### Requirement: Optional local rule package cache

**Reason**: Quarkus extension module removed; local cache may be reconsidered under Spring in Phase 2.

**Migration**: Use remote execution against the platform until a Spring-based cache design is specified.
