# Implementation Plan: Azure Realtime voice MCP server

**Branch**: `002-realtime-voice-mcp` | **Date**: 2026-12-21 | **Spec**: [spec.md](./spec.md)

## Summary

An MCP server that lets any MCP client run a spoken conversation through Azure OpenAI Realtime. Audio always runs in a browser tab over WebRTC (no native audio libraries). The server keeps control: it exchanges the SDP itself so the token never reaches the browser, then attaches a sideband WebSocket to the same call (`call_id`) to read transcripts and send instructions. The same code runs locally (stdio MCP, local browser tab) and on Azure Container Apps (streamable HTTP MCP, Entra-protected). The Python SDK `az-realtime-webrtc` is used for tokens and events and gets its v0.3 release out of this work.

## Technical Context

**Language/Version**: Python 3.12, `uv`
**Primary Dependencies**: `mcp` (official Python SDK, pinned at implement time), `az-realtime-webrtc` (own SDK, v0.3), `azure-identity`, `starlette`/`uvicorn` (come with `mcp`), `websockets`
**Storage**: In-memory session registry only (sessions are short-lived; nothing persisted)
**Testing**: `pytest` + `pytest-asyncio`; a fake Realtime sideband server for unit tests; one live smoke test gated on env vars
**Target Platform**: macOS/Linux locally; Azure Container Apps (Linux container) remotely
**Project Type**: Single Python service (MCP server + one static HTML page)
**Performance Goals**: MCP overhead under 150 ms p50 per turn (H1 in research.md)
**Constraints**: No keys in repo or browser; session cap 10 min and 3 concurrent sessions by default; scale-to-zero by default
**Scale/Scope**: Single developer or small team; demo and benchmark tool, not a call centre

**Azure facts checked against Microsoft Learn (Dec 2026)**:
- Realtime endpoints: `POST /openai/v1/realtime/client_secrets` (ephemeral token), `POST /openai/v1/realtime/calls?webrtcfilter=v3` (SDP), `wss://.../openai/v1/realtime?call_id=...` (sideband).
- Sideband gets events and can `session.update` / `response.create`, but never audio.
- Entra scope for tokens: `https://ai.azure.com/.default`.
- Models: `gpt-realtime` (2025-08-28) default; `gpt-realtime-2.1-mini` (2026-07-07) as the cheap option; all global deployments.

## Constitution Check

| Principle | How this plan meets it | Status |
|---|---|---|
| I. Public, free, personal | MIT repo, personal subscription, no employer code | Pass |
| II. Research that can fail | H1/H2 in research.md fixed before benchmark | Pass |
| III. Reproducible | `azd up` / `azd down`; pinned deps; scripted benchmark clips | Pass |
| IV. Cost-capped | Session length + concurrency caps in code; budget alert before deploy; scale-to-zero | Pass |
| V. Simplest thing | One audio path (browser WebRTC) for local and remote; in-memory state; no DB | Pass |
| VI. Community output | Repo, v0.3 release, demo video, post, CSV row | Planned |

Post-design re-check: still passes. The browser call page is a custom (unauthenticated) route, so it is guarded by a random one-time session token with a short TTL (see contracts).

## Project Structure

### Documentation (this feature)

```text
specs/002-realtime-voice-mcp/
├── spec.md
├── plan.md            # this file
├── research.md        # hypotheses + technical decisions
├── data-model.md
├── quickstart.md
├── contracts/
│   ├── mcp-tools.md
│   └── http-routes.md
└── tasks.md           # next: /speckit-tasks
```

### Source Code

```text
projects/002-realtime-voice-mcp/
├── pyproject.toml
├── azure.yaml                 # azd
├── infra/
│   ├── main.bicep             # Foundry/AOAI account + realtime deployment, Container Apps env + app, managed identity, RBAC
│   └── main.parameters.json
├── src/voice_mcp/
│   ├── server.py              # MCP tools + custom routes, transport selection
│   ├── sessions.py            # session registry, caps, TTL
│   ├── realtime.py            # token mint, SDP exchange, sideband client (uses az-realtime-webrtc)
│   └── static/call.html       # WebRTC page: mic, speaker, status
├── bench/
│   └── latency.py             # H1/H2 benchmark, writes results/latency.csv
└── tests/
    ├── test_sessions.py
    └── test_tools.py          # against a fake sideband
```

**Structure Decision**: Single project. The MCP server, call page and benchmark ship together. SDK changes (v0.3) go to the `azure-realtime-python` and `azure-realtime-webrtc` repos, not here.

## Complexity Tracking

None. No violations to justify.
