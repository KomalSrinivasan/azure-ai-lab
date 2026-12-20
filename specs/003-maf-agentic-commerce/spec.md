# Feature Specification: Agentic commerce on Microsoft Agent Framework

**Feature Branch**: `003-maf-agentic-commerce`
**Created**: 2026-12-20
**Status**: Draft
**Input**: "Buyer and seller agents on Microsoft Agent Framework that speak UCP, hosted on Foundry, tested against the public UCP conformance suite. Measure where LLM-driven agents break the protocol."

## User Scenarios & Testing

### User Story 1 - Buyer agent completes a UCP checkout (Priority: P1)
A buyer agent built with Agent Framework discovers a business profile, builds a cart and completes checkout against the UCP reference server.

**Independent Test**: `make demo` runs one full checkout and prints the order id and trace.

### User Story 2 - Conformance scoring (Priority: P1)
The seller side (LLM-assisted) is run against the UCP conformance suite; the report shows pass/fail per test, LLM-driven vs deterministic baseline.

**Independent Test**: `make conformance` outputs pass counts for both variants.

### User Story 3 - Failure taxonomy (Priority: P2)
Every failing test is classified (schema drift, hallucinated field, wrong status, idempotency, retry handling) with an example trace.

### User Story 4 - Foundry hosting (Priority: P3)
Agents deploy as Foundry hosted agents with tracing to Application Insights through `azd up`.

### Edge Cases
- Agent invents fields not in the schema.
- Retries without the same Idempotency-Key.
- Payment step: test credentials only, never real payment data.

## Requirements
- **FR-001**: Agents MUST use Microsoft Agent Framework (Python) and validate every outbound payload against the UCP schema before sending.
- **FR-002**: The deterministic baseline MUST share the same tests and fixtures.
- **FR-003**: Runs MUST be seeded and repeated at least 3 times; report variance.
- **FR-004**: No real payment credentials anywhere; sandbox or mock only.

## Success Criteria
- **SC-001**: Published conformance pass rate, LLM-driven vs deterministic, across 3 runs.
- **SC-002**: Failure taxonomy with at least one trace per class.
- **SC-003**: Any spec ambiguity found is filed upstream as an issue or PR.

## Assumptions
- Uses the public UCP reference server and conformance suite (Komal already contributes there).
- Personal framing only; no employer work referenced.
