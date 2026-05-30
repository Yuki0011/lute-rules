## ADDED Requirements

### Requirement: Rule package fetch from Nexus

The `lute-rules-client` module SHALL resolve and download published rule packages from the company Nexus Maven repository using Maven coordinates (primary path for business apps).

#### Scenario: Fetch from Nexus coordinate

- **WHEN** client is configured with repository URL and coordinate `com.lute.rules.pkg:order-discount:1.0.5`
- **THEN** it SHALL download the rule package artifact from Nexus without accessing the platform database

#### Scenario: Detect newer version via metadata

- **WHEN** a dynamic version or metadata poll indicates `1.0.6` is available
- **THEN** the client SHALL download the newer artifact and signal the starter to refresh the local engine

### Requirement: Spring Boot starter with local RuleEngine

The `lute-rules-spring-boot-starter` SHALL auto-configure:

- A rule package synchronizer (startup and/or scheduled) using `lute-rules-client`
- A `RuleEngine` bean backed by `lute-rules-core` and Kogito running **inside the business JVM**

#### Scenario: Local execute in business

- **WHEN** business code calls `ruleEngine.execute("order-discount", facts)` with facts built from local DB data
- **THEN** execution SHALL occur in-process without sending facts to the platform

#### Scenario: Nexus repository configured

- **WHEN** `lute.rules.repository-url` and package coordinates are configured
- **THEN** the starter SHALL pull published packages from Nexus and refresh the local engine cache on startup and on scheduled metadata checks

### Requirement: Shared core dependency

The starter SHALL depend on `lute-rules-core` for execution semantics aligned with the platform test bench.

#### Scenario: Same rule package behavior

- **WHEN** the same published package is loaded on platform (test) and business (production)
- **THEN** both SHALL use the same `core` loading and execution logic for equivalent facts

### Requirement: Publish to Nexus

Client, starter, and core artifacts SHALL be publishable to the company Nexus repository.

#### Scenario: Business resolves starter

- **WHEN** a Spring Boot project adds `lute-rules-spring-boot-starter` from Nexus
- **THEN** it SHALL transitively resolve `core`, `client`, and Kogito dependencies with aligned versions

## REMOVED Requirements

### Requirement: JVM client library

**Reason**: Replaced by package-fetch client; execute is local not HTTP POST execute.

**Migration**: Use `RuleEngine` from starter instead of `RuleClient.execute` to platform.

### Requirement: Spring Boot auto-configuration

**Reason**: Superseded by starter with local RuleEngine (see ADDED above).

**Migration**: Replace `lute.rules.base-url` execute usage with `lute.rules.platform-url` + `RuleEngine`.

### Requirement: No engine dependency

**Reason**: Business apps now embed Kogito via starter by design.

**Migration**: Accept Kogito runtime in business JVM; align BOM with platform.
