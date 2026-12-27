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
| `KEEPPEEK_PLUS_SCENE_ENABLED` | `1` | Set to `0` to disable scene description VLM completely (zero downloads) |
| `KEEPPEEK_PLUS_SCENE_DISABLED` | `0` | Set to `1` to disable scene description VLM completely (zero downloads) |
| `KEEPPEEK_PLUS_SCENE_PRESET` | `smolvlm2-500m` | Scene VLM preset: `smolvlm2-500m` (Apache-2.0), `smolvlm2-2.2b` (Apache-2.0), `lfm3-vl-2b` (opt-in, LFM Open License v1.0), or `none` |
| `KEEPPEEK_PLUS_ACCEPT_LFM_OPEN_LICENSE_UNDER_10M` | `0` | Required (`1`) to download/load `lfm3-vl-2b`; confirms eligibility under LFM Open License v1.0 (`<$10,000,000` USD annual gross revenue, non-profit, research, or separate Liquid AI license) |
| `KEEPPEEK_PLUS_SCENE_ALLOW_LOW_VRAM` | `0` | Set to `1` to bypass the recommended `6 GiB` GPU VRAM check for `lfm3-vl-2b` |
| `KEEPPEEK_PLUS_SCENE_SKIP_KNOWN_FACES` | `1` | Skip free-form scene captions when a face is confidently recognized |
| `KEEPPEEK_PLUS_SCENE_FACE_FALLBACK` | Preset default | Verify borderline/unknown person faces with the scene VLM (`1` by default for `lfm3-vl-2b`, `0` for `smolvlm2-*`) |
| `KEEPPEEK_PLUS_SCENE_FACE_FALLBACK_THRESHOLD` | `0.58` | Trigger VLM face verification when the faster face matcher's confidence is below this threshold |
| `KEEPPEEK_PLUS_SCENE_FACE_FALLBACK_MIN_CONFIDENCE` | `0.75` | Minimum VLM confidence required to promote a fallback face verification match to `Known` |
| `KEEPPEEK_PLUS_MCP_ENABLED` | `0` | Set to `1` to enable the opaque tuning MCP endpoint (`POST /mcp`) |
| `KEEPPEEK_PLUS_MCP_TOKEN` | — | Dedicated MCP bearer token (isolated from admin token) |
| `KEEPPEEK_PLUS_MCP_AUTO_TOKEN` | `0` | Set to `1` to generate a mode-`0600` `mcp-token` beside config |

## Optional LFM3-VL-2B & Face Verification Fallback

By default, KeepPeek+ uses the Apache-2.0 `SmolVLM2-500M-Video-Instruct` model for scene descriptions. To disable scene description in deployment with zero downloads, set `KEEPPEEK_PLUS_SCENE_ENABLED=0` (or `KEEPPEEK_PLUS_SCENE_DISABLED=1` / `KEEPPEEK_PLUS_SCENE_PRESET=none`).

`LiquidAI/LFM3-VL-2B` is an **opt-in, not bundled** alternative governed by the **LFM Open License v1.0** ([LICENSE](https://huggingface.co/LiquidAI/LFM3-VL-2B/blob/main/LICENSE)), which permits free personal, non-profit, research, and commercial use below **$10,000,000 USD annual gross revenue** (organizations at or above $10M require a separate commercial license from Liquid AI). It is never downloaded or loaded unless both `KEEPPEEK_PLUS_SCENE_PRESET=lfm3-vl-2b` and `KEEPPEEK_PLUS_ACCEPT_LFM_OPEN_LICENSE_UNDER_10M=1` are set on a GPU with at least **6 GiB VRAM** (override with `KEEPPEEK_PLUS_SCENE_ALLOW_LOW_VRAM=1`).

When `lfm3-vl-2b` is enabled, it also acts by default as a low-confidence face verification fallback: borderline matches below `KEEPPEEK_PLUS_SCENE_FACE_FALLBACK_THRESHOLD` (default `0.58`) or unknown person detections are checked against enrolled reference photos, while high-confidence matches bypass the VLM entirely.

## Air-gapped operation

On first boot, KeepPeek+ downloads its default native model into `/models` and verifies the SHA-256 digest before moving it into place. If the expected file already exists in `/models`, no download occurs.

To run offline, pre-populate `/models` with the exact model file matching `KEEPPEEK_PLUS_DEFAULT_MODEL` and `KEEPPEEK_PLUS_DEFAULT_MODEL_SHA256`.
