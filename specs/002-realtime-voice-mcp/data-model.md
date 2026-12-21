# Data model: 002

All state is in memory and dies with the process.

## VoiceSession
| Field | Type | Notes |
|---|---|---|
| id | str | random, returned to the MCP client |
| page_token | str | 32-byte random, one use, opens the call page; expires in 5 min if unused |
| call_id | str or None | from the `Location` header after SDP exchange |
| status | enum | `waiting_for_browser` -> `live` -> `ended` / `failed` |
| instructions | str | system instructions for the Realtime session |
| voice | str | default `marin` |
| transcript | list[Turn] | appended from sideband events |
| started_at, ended_at | datetime | for caps and the benchmark |
| max_seconds | int | default 600 |

## Turn
| Field | Type | Notes |
|---|---|---|
| role | `user` / `assistant` | |
| text | str | final transcript only (no partials) |
| at | datetime | event time, used for latency |

Rules: at most `MAX_SESSIONS` (default 3) sessions not `ended`; a session past `max_seconds` is ended by the server and the sideband closed.
