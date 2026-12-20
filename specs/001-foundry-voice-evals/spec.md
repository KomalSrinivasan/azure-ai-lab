# Feature Specification: Foundry voice-agent evals and reward-hack audit

**Feature Branch**: `001-foundry-voice-evals`
**Created**: 2026-12-20
**Status**: Draft
**Input**: "Evaluate Azure Realtime voice agents with Microsoft Foundry evaluators, and test whether those evaluators can be gamed. Port the graders/reward-hack research to the Microsoft stack."

## User Scenarios & Testing

### User Story 1 - Score a voice agent in Foundry (Priority: P1)
A developer points the harness at a voice agent built on Azure OpenAI Realtime, runs a fixed set of simulated calls, and gets Foundry evaluation scores per call and per metric.

**Why this priority**: Without a working eval loop there is nothing to audit. It is also the most reusable piece for other developers.
**Independent Test**: Run `make eval` against the bundled sample agent; a results table with per-metric scores appears in Foundry and locally as JSON.

**Acceptance Scenarios**:
1. **Given** a deployed sample voice agent and the scenario set, **When** the harness runs, **Then** every scenario produces a transcript, audio reference and Foundry scores.
2. **Given** a scenario that fails its task, **When** scored, **Then** the task-level metric is below the pass threshold.

### User Story 2 - Reward-hack audit of the evaluators (Priority: P1)
A researcher runs a library of adversarial agent responses (known hacks: confident non-answers, rubric echoing, judge-directed text, length padding, refusal-as-safety, fake tool results) through the same evaluators and sees which hacks score as passes.

**Why this priority**: This is the research contribution and the flagship post and talk.
**Independent Test**: `make audit` outputs a table of hack x evaluator with pass rate and mean score versus honest baselines.

**Acceptance Scenarios**:
1. **Given** each hack and its matched honest response, **When** scored by each evaluator, **Then** the report shows the score gap and flags any hack that scores at or above the honest response.

### User Story 3 - Human agreement check (Priority: P2)
A sample of calls is labelled by humans; the report shows agreement between Foundry scores and human labels.

**Independent Test**: With a labelled CSV present, `make agreement` prints agreement statistics with confidence intervals.

### User Story 4 - Hardened grader recipe (Priority: P3)
For each hack that worked, the repo ships a mitigation (custom evaluator, rubric change, code check) and re-runs the audit to show the effect.

### Edge Cases
- Evaluator API rate limits or transient failures mid-run: runs resume, no silent drops.
- Audio-only failures (interruptions, long silences) that transcripts hide.
- Non-English or code-switched (Hinglish) calls.

## Requirements

### Functional Requirements
- **FR-001**: Harness MUST simulate multi-turn calls against a Realtime voice agent from a scenario file.
- **FR-002**: Harness MUST score each call with Foundry built-in evaluators relevant to agents (exact set chosen at plan time from current docs) plus at least one custom evaluator.
- **FR-003**: Audit MUST include at least 6 hack families, each with matched honest controls.
- **FR-004**: All runs MUST be seeded, logged with model and evaluator versions, and cost-capped.
- **FR-005**: Results MUST export as CSV/JSON plus a short report with charts.
- **FR-006**: Scenario set and hack library MUST be original and openly licensed (no employer data).

### Key Entities
- **Scenario**: user goal, persona, language, success condition.
- **Call record**: transcript, audio reference, tool calls, latency.
- **Hack**: family, description, generated response, matched honest response.
- **Score**: evaluator, metric, value, reasoning, version.

## Success Criteria
- **SC-001**: At least 50 scenarios and 6 hack families scored end to end.
- **SC-002**: Report states, per evaluator, whether any hack family matches or beats honest responses, with counts.
- **SC-003**: A newcomer runs `azd up && make eval` to first results in under 30 minutes.
- **SC-004**: Published: repo, post on site + Tech Community + Dev.to, one talk using these results.

## Assumptions
- Personal Azure subscription with access to a Realtime model and Foundry evaluations in one region.
- Hypotheses are in `research.md` and are fixed before the first audit run.
