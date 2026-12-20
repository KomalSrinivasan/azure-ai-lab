# Feature Specification: Azure Realtime voice MCP server

**Feature Branch**: `002-realtime-voice-mcp`
**Created**: 2026-12-20
**Status**: Draft
**Input**: "Extend azure-realtime-webrtc into an MCP server so any MCP client (Foundry agents, Agent Framework, VS Code and others) can run voice conversations through Azure OpenAI Realtime. Deploy with azd and Bicep. Ship v0.3 of the SDK alongside."

## User Scenarios & Testing

### User Story 1 - Voice session from any MCP client (Priority: P1)
A developer adds the server to their MCP client config and asks their agent to hold a short spoken conversation; the agent starts a session, speaks, listens, and gets a transcript back.

**Why this priority**: It is the core value and the demo for the YouTube video.
**Independent Test**: With the server running locally and a mic, the MCP Inspector can call `start_session`, `say`, `listen`, `end_session` and receive a transcript.

**Acceptance Scenarios**:
1. **Given** a running server, **When** a client calls `start_session` with instructions, **Then** a Realtime session opens and a session id returns.
2. **Given** an open session, **When** the user speaks, **Then** `listen` returns the transcript within the latency budget.

### User Story 2 - One-command deploy to Azure (Priority: P1)
`azd up` deploys the server to Azure Container Apps with managed identity to the Azure OpenAI resource; no keys anywhere.

**Independent Test**: From a clean personal subscription, `azd up` then the remote MCP endpoint answers a tool list call; `azd down` removes everything.

### User Story 3 - Latency measurement (Priority: P2)
The repo measures end-to-end turn latency direct-to-Realtime versus through MCP, and publishes p50/p95.

### User Story 4 - SDK v0.3 (Priority: P2)
`azure-realtime-webrtc` (npm) and `az-realtime-webrtc` (PyPI) ship v0.3 supporting current Foundry Realtime models, with updated docs and a demo.

### Edge Cases
- Client disconnects mid-session: session closes, resources released.
- Network drop on WebRTC: reconnect or clean failure with a clear error.
- Concurrent sessions beyond the deployment quota: clear refusal, no hang.

## Requirements

### Functional Requirements
- **FR-001**: Server MUST implement MCP tools for session start, speak, listen, end and status.
- **FR-002**: Server MUST support local (stdio) and remote (streamable HTTP) transports.
- **FR-003**: Remote deploy MUST use Entra ID / managed identity; remote endpoint MUST require auth.
- **FR-004**: Server MUST cap session length and concurrent sessions (configurable).
- **FR-005**: Infra MUST be Bicep through `azd`; `azd down` leaves no billable resources.

## Success Criteria
- **SC-001**: Works from at least 3 MCP clients (MCP Inspector, Agent Framework, VS Code).
- **SC-002**: Published p50/p95 turn latency, direct vs MCP.
- **SC-003**: v0.3 released on npm and PyPI; 5-minute demo video live.
- **SC-004**: `azd up` to working remote endpoint in under 15 minutes.

## Assumptions
- Realtime model access in at least one region on the personal subscription (check quota at plan time).
- Audio I/O for local mode runs on the client machine; remote mode relays via WebRTC.
