# HTTP routes: 002

| Route | Auth | Purpose |
|---|---|---|
| `POST /mcp` | Entra bearer (remote); none on stdio | MCP streamable HTTP |
| `GET /call/{page_token}` | one-time page token | Serves `call.html` for that session |
| `POST /call/{page_token}/sdp` | same token, single use | Browser SDP offer in, SDP answer out; server attaches the sideband |
| `GET /health` | none | Liveness for Container Apps |

`/call/*` routes are custom routes, which the MCP SDK never authenticates. They rely on the random page token, single use, 5 minute TTL, and HTTPS on Container Apps.
