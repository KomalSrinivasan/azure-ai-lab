# Feature Specification: Indic voice benchmark, Azure vs Sarvam vs local

**Feature Branch**: `004-indic-voice-benchmark`
**Created**: 2026-12-20
**Status**: Draft
**Input**: "Benchmark Azure AI Speech and Azure OpenAI Realtime against Sarvam and local open models on Hindi, Telugu, Tamil and Indian English: accuracy, latency and cost. Prove or disprove vendor claims."

## User Scenarios & Testing

### User Story 1 - Speech-to-text comparison (Priority: P1)
A developer runs the benchmark on a fixed, openly licensed test set and gets WER/CER per language per system.

**Independent Test**: `make stt` prints a table of WER/CER with confidence intervals.

### User Story 2 - Latency and cost (Priority: P1)
The same run records time to first token/partial, total latency and cost per audio minute for each system.

### User Story 3 - Text-to-speech quality (Priority: P2)
TTS outputs for a fixed sentence set are rated by native speakers (blind, randomised) and scored for latency and cost.

### User Story 4 - Code-switched speech (Priority: P3)
A Hinglish/Tenglish subset shows how each system handles code-switching.

### Edge Cases
- Noisy audio (phone-quality, 8 kHz) vs clean studio audio.
- Numbers, currency and names (common failure for Indic STT).

## Requirements
- **FR-001**: Test audio MUST be from openly licensed datasets or recorded with written consent; data card required.
- **FR-002**: Every system MUST get the same audio and the same text normalisation before scoring.
- **FR-003**: Versions, regions and pricing dates MUST be recorded for each system.
- **FR-004**: Paid runs MUST be capped and the total cost published.

## Success Criteria
- **SC-001**: 4 languages x at least 4 systems scored for STT, with CIs.
- **SC-002**: Latency p50/p95 and cost per minute per system.
- **SC-003**: Results and scripts public so anyone can re-run.

## Assumptions
- Systems: Azure AI Speech, Azure OpenAI Realtime/transcribe, Sarvam, one local open model (exact list fixed at plan time).
- Builds on the Dec 2026 voice-cloning benchmark (Sarvam vs Chatterbox).
