# MCP tools: 002

| Tool | Input | Output | Errors |
|---|---|---|---|
| `start_session` | `instructions: str`, `voice?: str`, `max_seconds?: int` | `{session_id, call_url, status}`. `call_url` opens the browser page (local mode opens it automatically) | `too_many_sessions` |
| `say` | `session_id`, `text: str` | `{ok}`. Sends `response.create` so the assistant speaks this content | `not_live`, `unknown_session` |
| `listen` | `session_id`, `timeout_s?: int = 30` | `{text, at}` for the next final user turn, or `{timeout: true}` | `not_live`, `unknown_session` |
| `get_transcript` | `session_id` | `{turns: [...]}` | `unknown_session` |
| `end_session` | `session_id` | `{ended, duration_s, turns}` | `unknown_session` |
| `session_status` | `session_id` | `{status, seconds_left}` | `unknown_session` |

Errors are returned as MCP tool errors with the code in the message.
