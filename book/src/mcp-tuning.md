# MCP Tuning Server

KeepPeek+ includes an opt-in, black-box **MCP tuning server** at `POST /mcp` (Streamable HTTP) so an AI agent can tune camera performance parameters based on coarse metrics.

## Security model

- **Disabled by default.** Set `KEEPPEEK_PLUS_MCP_ENABLED=1` to activate it.
- **Isolated authentication.** `POST /mcp` requires its own bearer token (`KEEPPEEK_PLUS_MCP_TOKEN` or `KEEPPEEK_PLUS_MCP_AUTO_TOKEN=1` stored at `/config/mcp-token`, mode `0600`).
  - The MCP token is rejected (`401`) on all admin endpoints (`/api/*`, `/metrics`, logs).
  - The admin token is rejected (`401`) on `/mcp`.
- **Opaque interface.** Camera identifiers are per-process salted handles (`cam_<12hex>`). Metrics are quantized and omit internal stage timings, model names, and backend details.
- **Bounded mutations.** Tuning updates are rate-limited to 10 mutations per 60 seconds with a rollback stack depth of 10.

## Exposed tools

| Tool | Purpose |
|---|---|
| `list_cameras` | List active camera handles |
| `get_performance_metrics` | Read coarse throughput and health metrics |
| `get_tuning` | Read current tuning parameters for a camera handle |
| `apply_tuning` | Apply bounded tuning adjustments (`target_fps`, `max_detections`, `detail_mode`, `stationary_timeout_sec`, `high_detail`) |
| `revert_tuning` | Roll back the previous tuning change |

## Example

```sh
-e KEEPPEEK_PLUS_MCP_ENABLED=1 \
-e KEEPPEEK_PLUS_MCP_AUTO_TOKEN=1
```

Read the generated token with:

```sh
docker exec keeppeek-plus cat /config/mcp-token
```
