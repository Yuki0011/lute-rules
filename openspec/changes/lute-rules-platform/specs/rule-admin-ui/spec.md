## ADDED Requirements

### Requirement: Rule list and search

The web UI SHALL display rules with key, name, status, active version, and last modified time, with search/filter by key and status.

#### Scenario: View all rules

- **WHEN** a user opens the rules list page
- **THEN** the UI SHALL show paginated rules retrieved from the management API

### Requirement: DRL editor for developers

The web UI SHALL provide a DRL text editor for users with developer role, with save-as-draft and syntax error display from compile API.

#### Scenario: Save valid DRL draft

- **WHEN** a developer saves valid DRL content on a draft rule
- **THEN** the UI SHALL persist the draft and show success

#### Scenario: Show compile errors

- **WHEN** a developer saves or validates invalid DRL
- **THEN** the UI SHALL display compiler messages without publishing

### Requirement: Low-code rule builder for business users

The web UI SHALL provide a guided low-code flow (e.g. condition builder and/or decision table) that generates or updates rule content without requiring DRL expertise.

#### Scenario: Create rule via wizard

- **WHEN** a business user completes the condition wizard and saves
- **THEN** the system SHALL store generated rule content as draft compatible with the runtime compiler

### Requirement: Test bench

The web UI SHALL provide a test panel to run a draft or selected published version against sample JSON facts and display results.

#### Scenario: Dry-run draft

- **WHEN** a user runs test with sample facts on a draft rule
- **THEN** the UI SHALL show execution output or errors without publishing

### Requirement: Tech stack

The admin UI SHALL be implemented with Vue 3 and Naive UI.

#### Scenario: UI framework

- **WHEN** the frontend is built
- **THEN** it SHALL use Vue 3 and Naive UI component library
