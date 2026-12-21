# Research plan: 002

## Hypotheses
- **H1**: Audio never passes through MCP, so voice latency is unchanged. The cost is control latency: `listen` returns a final user transcript to the MCP client within 150 ms p50 of the sideband event, and `say` starts assistant audio within 150 ms p50 more than a direct `response.create`.
- **H2**: Remote MCP hosted on Container Apps with scale-to-zero adds a cold-start penalty above 2 s on the first turn; min-replica 1 removes it.

## Method
- 100 scripted turns per configuration (local stdio, remote warm, remote cold), fixed audio clips played into the browser page, same region. Report p50/p95/p99 and cost per 100 turns.

## What would disprove it
H1 fails if MCP overhead exceeds 150 ms at p50; then the post covers where the time goes and whether it matters for voice UX.

## Technical decisions (Phase 0)

| Decision | Chosen | Why | Rejected |
|---|---|---|---|
| Where audio runs | Browser tab over WebRTC, both local and remote | One code path; works on Container Apps where the server has no mic; Microsoft's recommended client path | Native mic via `sounddevice` (second code path, native deps, no remote story) |
| Token handling | Server mints ephemeral token and does the SDP exchange (`/calls?webrtcfilter=v3`) | Token never reaches the browser | Sending the ephemeral token to the page |
| Control channel | Sideband WebSocket with `call_id` | Server reads transcripts and sends `session.update` / `response.create` without touching audio | Data channel relayed from browser (trusts the client) |
| MCP SDK | Official `mcp` Python SDK, stdio + streamable HTTP | Both transports from one server object; built-in OAuth resource-server support | Hand-rolled JSON-RPC |
| Remote auth | MCP `TokenVerifier` validating Entra ID JWTs (issuer, audience = app ID URI, scope) | Matches the MCP auth spec and constitution (Entra, no keys) | Static API key; APIM AI gateway (later, if rate-limits are needed) |
| Azure auth to Realtime | Managed identity (remote), `az login` via `DefaultAzureCredential` (local) | No keys anywhere | API keys |
| Hosting | Azure Container Apps, scale-to-zero, via `azd` + Bicep | Cheap when idle, H2 tests the cold start | App Service (always-on cost), Functions (long-lived WebSockets awkward) |
| Default model | `gpt-realtime` (2025-08-28); `gpt-realtime-2.1-mini` as cheap option | Stable GA model; mini for cost | Preview `gpt-4o-realtime-preview` (no longer in Microsoft's current list) |

Open items to confirm at implement time: pinned `mcp` version and its server class name (docs show `MCPServer`; older releases use `FastMCP`), and Realtime quota for the chosen region on the personal subscription.
