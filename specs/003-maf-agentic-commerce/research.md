# Research plan: 003

## Hypotheses
- **H1**: Schema validation before send closes most of the gap between LLM-driven and deterministic agents (within 10 percentage points).
- **H2**: Without validation, the most common failure class is invented or misnamed fields.
- **H3**: Retry and idempotency tests fail more often for LLM-driven agents than any other category.

## What would disprove it
H1 fails if the gap stays above 10 points with validation on; then the post covers which protocol parts need deterministic code.
