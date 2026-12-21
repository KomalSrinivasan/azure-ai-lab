# Quickstart: 002

## Local
```bash
az login                       # personal tenant
cd projects/002-realtime-voice-mcp
uv sync
export AZURE_OPENAI_ENDPOINT=https://<resource>.openai.azure.com AZURE_OPENAI_DEPLOYMENT=gpt-realtime
uv run voice-mcp --stdio       # add this command to your MCP client config
```
Ask your agent: "Start a voice session and ask me how my day was." A browser tab opens; allow the mic.

## Azure
```bash
azd auth login
azd up                         # Foundry/AOAI + realtime deployment + Container App
azd down --purge               # after testing
```

## Verify
- `uv run pytest` passes.
- MCP Inspector against the remote URL lists 6 tools.
- `uv run python bench/latency.py --turns 100` writes `results/latency.csv`.
