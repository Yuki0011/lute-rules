## MODIFIED Requirements

### Requirement: Remote rule execution endpoint

The platform MAY expose a **test-only** execution endpoint used by the admin UI test bench. Production rule execution for business facts SHALL occur in business applications via the embedded engine, not via this endpoint.

#### Scenario: Test bench execute

- **WHEN** an authenticated operator sends `POST /api/v1/rules/order-discount/test-execute` with sample facts from the UI
- **THEN** the platform SHALL execute against the selected draft or published version and return results for display

## REMOVED Requirements

### Requirement: API error semantics

**Reason**: Production remote execute removed; test API errors covered under `rule-test-api` and platform error handling.

**Migration**: Business apps use local `RuleEngine.execute`; operators use test bench on platform.

### Requirement: Authentication hook

**Reason**: Split—test API auth remains on platform; business execution auth is in-process.

**Migration**: Configure platform auth for admin/test APIs only.

## ADDED Requirements

### Requirement: No production remote execute

The platform SHALL NOT require business systems to send production traffic facts to a remote execute API for rule evaluation.

#### Scenario: Business production path

- **WHEN** an order service evaluates discount rules in production
- **THEN** it SHALL use the local `RuleEngine` from `lute-rules-spring-boot-starter` without calling a platform execute URL
