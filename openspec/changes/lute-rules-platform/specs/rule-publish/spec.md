## ADDED Requirements

### Requirement: Rule lifecycle states

The system SHALL support rule definitions with lifecycle states including at minimum: `DRAFT`, `PUBLISHED`, and superseded/historical published versions.

#### Scenario: Create draft

- **WHEN** a user creates a new rule with key `order-discount`
- **THEN** the system SHALL persist it in `DRAFT` state without affecting production execution

#### Scenario: Publish draft

- **WHEN** a user publishes a draft that passes compilation
- **THEN** the system SHALL create an immutable published version and designate it as the active version for that key (unless a specific version is requested at execute time)

### Requirement: Version immutability

The system SHALL NOT allow in-place modification of a published rule version; changes MUST create a new version.

#### Scenario: Edit after publish

- **WHEN** a user edits a rule that already has published version `1.0.0`
- **THEN** the system SHALL require saving as a new draft version (e.g. `1.1.0` or next semver) rather than overwriting `1.0.0`

### Requirement: Rollback active version

The system SHALL allow operators to set a previously published version as the active version for a `ruleKey`.

#### Scenario: Rollback to prior version

- **WHEN** an operator rolls back `order-discount` from `1.1.0` to `1.0.0`
- **THEN** executions using `latest` for that key SHALL use `1.0.0` without deleting `1.1.0` history

### Requirement: Published rule package download

The platform SHALL expose an API for business systems to download immutable published rule packages (content + metadata + version).

#### Scenario: Download active package

- **WHEN** a business client requests `GET /api/v1/rules/order-discount/package?version=latest` with valid credentials
- **THEN** the platform SHALL return the active published rule package payload suitable for local engine loading

#### Scenario: Download specific version

- **WHEN** a client requests version `1.0.0`
- **THEN** the platform SHALL return exactly that published version or `404` if not found

### Requirement: Publish rule package to Nexus

When a rule is published, the platform SHALL deploy an immutable rule-package artifact to the company Nexus repository with Maven coordinates `com.lute.rules.pkg:{ruleKey}:{version}`.

#### Scenario: Successful Nexus deploy on publish

- **WHEN** a draft passes compilation and an operator publishes version `1.0.0` of `order-discount`
- **THEN** the platform SHALL persist the published record and SHALL deploy the rule package artifact to Nexus

#### Scenario: Business resolves from Nexus

- **WHEN** a business application is configured with Nexus repository URL and coordinate `com.lute.rules.pkg:order-discount:1.0.+`
- **THEN** it SHALL obtain the rule package from Nexus without connecting to the platform database
