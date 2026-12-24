# Configuration

KeepPeek+ stores state in three mounted volumes and supports environment variable overrides.

## Volumes

| Path | Purpose |
|---|---|
| `/config` | `config.toml`, generated mode-`0600` `token`, optional `mcp-token`, and pipeline state |
| `/models` | Downloaded and SHA-256-verified native model weights (persisted across restarts) |
| `/cache` | Compiled GPU kernel/engine caches |

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `KEEPPEEK_ENDPOINT` | — | HTTP(S) origin of your KeepPeek NVR server |
| `KEEPPEEK_PLUS_CONFIG` | `/config/config.toml` | Config file path when `--config` is omitted |
| `KEEPPEEK_PLUS_BIND_ADDRESS` | `127.0.0.1` | Listener IP (use `0.0.0.0` in Docker) |
| `KEEPPEEK_PLUS_PORT` | `8788` | HTTP listener port |
| `KEEPPEEK_PLUS_TOKEN` | — | Admin bearer token (32–1024 visible ASCII chars) |
| `KEEPPEEK_PLUS_AUTO_TOKEN` | `0` | Set to `1` to generate a mode-`0600` token beside config when absent |
| `KEEPPEEK_PLUS_DEVICE` | `0` | GPU device ordinal |
| `KEEPPEEK_PLUS_CACHE_DIR` | `/cache` | Compiled engine/model cache directory |
| `KEEPPEEK_PLUS_MODELS_DIR` | `/models` | Model storage directory |
| `KEEPPEEK_PLUS_DEFAULT_MODEL` | Flavor default | Path to default native model file |
| `KEEPPEEK_PLUS_DEFAULT_MODEL_SHA256` | Flavor default | Required SHA-256 hash of the default model file |
| `KEEPPEEK_PLUS_DEFAULT_MODEL_URL` | Flavor default | First-boot download URL (skipped if file exists) |
| `KEEPPEEK_PLUS_MCP_ENABLED` | `0` | Set to `1` to enable the opaque tuning MCP endpoint (`POST /mcp`) |
| `KEEPPEEK_PLUS_MCP_TOKEN` | — | Dedicated MCP bearer token (isolated from admin token) |
| `KEEPPEEK_PLUS_MCP_AUTO_TOKEN` | `0` | Set to `1` to generate a mode-`0600` `mcp-token` beside config |

## Air-gapped operation

On first boot, KeepPeek+ downloads its default native model into `/models` and verifies the SHA-256 digest before moving it into place. If the expected file already exists in `/models`, no download occurs.

To run offline, pre-populate `/models` with the exact model file matching `KEEPPEEK_PLUS_DEFAULT_MODEL` and `KEEPPEEK_PLUS_DEFAULT_MODEL_SHA256`.
