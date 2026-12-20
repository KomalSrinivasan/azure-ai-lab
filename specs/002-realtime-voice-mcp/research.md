# Research plan: 002

## Hypotheses
- **H1**: Routing turns through MCP adds under 150 ms at p50 compared with a direct Realtime connection in the same region.
- **H2**: Remote MCP hosted on Container Apps with scale-to-zero adds a cold-start penalty above 2 s on the first turn; min-replica 1 removes it.

## Method
- 100 scripted turns per configuration, fixed audio clips, same region. Report p50/p95/p99 and cost per 100 turns.

## What would disprove it
H1 fails if MCP overhead exceeds 150 ms at p50; then the post covers where the time goes and whether it matters for voice UX.
