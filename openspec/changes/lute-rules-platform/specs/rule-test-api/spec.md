## ADDED Requirements

### Requirement: Platform test execution

The platform SHALL provide an API for the admin UI to execute rules against sample facts without persisting business data.

#### Scenario: Test draft rule

- **WHEN** the UI calls test-execute with a draft rule id and sample facts JSON
- **THEN** the platform SHALL compile if needed, run via `core`, and return results or compiler/runtime errors

#### Scenario: Test published version

- **WHEN** the UI test-execute references a published version
- **THEN** the platform SHALL load that version from storage and execute sample facts
