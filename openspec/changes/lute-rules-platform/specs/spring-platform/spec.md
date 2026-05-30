## ADDED Requirements

### Requirement: Spring Boot 4 platform application

The `lute-rules-web-api` module SHALL be a deployable Spring Boot 4 application written in Kotlin that hosts management APIs, rule package distribution APIs, and test-bench execution.

#### Scenario: Application starts

- **WHEN** the platform application is started with required datasource configuration
- **THEN** it SHALL expose REST endpoints and report healthy via Spring Actuator

### Requirement: Kogito on platform for compile and test

The platform SHALL use Kogito via Spring Boot and `lute-rules-core` for compile validation and test-bench execution only.

#### Scenario: Test bench on platform

- **WHEN** the UI invokes test-execute with sample facts
- **THEN** the platform SHALL run rules in-process for validation purposes

### Requirement: No Quarkus runtime

The platform SHALL NOT require or embed Quarkus runtime dependencies.

#### Scenario: Dependency check

- **WHEN** the platform application is built
- **THEN** its production dependencies SHALL NOT include Quarkus artifacts

### Requirement: No business database access

The platform SHALL NOT connect to business-system databases to load facts for production rule execution.

#### Scenario: Production boundary

- **WHEN** designing production integrations
- **THEN** business facts SHALL remain in business systems per the colocated processing principle
