## ADDED Requirements

### Requirement: Load published rule packages

The system SHALL load a published rule package by `ruleKey` and `version` into a Kogito-backed runtime session for execution.

#### Scenario: Load known version

- **WHEN** a published rule package exists for `ruleKey=order-discount` and `version=1.0.0`
- **THEN** the runtime SHALL successfully compile and hold the rule assets for execution

#### Scenario: Reject missing version

- **WHEN** no published package exists for the requested `ruleKey` and `version`
- **THEN** the runtime SHALL fail with a clear not-found error

### Requirement: Compile-time validation

The system SHALL validate rule assets (DRL and supported decision table formats) using the Kogito/Drools compiler before marking a version as published.

#### Scenario: Invalid DRL blocked

- **WHEN** a user attempts to publish a rule package containing syntactically invalid DRL
- **THEN** the system SHALL reject publication and return compiler diagnostics

#### Scenario: Valid package accepted

- **WHEN** rule assets compile without errors
- **THEN** the system SHALL allow the publish operation to complete

### Requirement: Execute rules with facts

The system SHALL execute loaded rules given a map or structured facts payload and return matched outcomes and/or modified facts as defined by the rule set.

#### Scenario: Rule fires successfully

- **WHEN** facts satisfy conditions in a published DRL rule
- **THEN** the system SHALL return execution results including any actions/consequences defined by the rules
