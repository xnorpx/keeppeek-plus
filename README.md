<div align="center">
  <h1>KeepPeek+</h1>
  <p>
    <strong>Free hardware-accelerated Linux GPU computer vision containers for <a href="https://github.com/xnorpx/keeppeek">KeepPeek</a>.</strong><br>
    Zero-copy hardware decode and native GPU inference for NVIDIA, Intel, and AMD.
  </p>
  <p>
    <a href="https://xnorpx.github.io/keeppeek-plus/"><img src="https://img.shields.io/badge/Docs-1E8A58?style=flat-square&logo=mdbook&logoColor=white" alt="The KeepPeek+ Book"></a>
    <a href="https://github.com/xnorpx/keeppeek"><img src="https://img.shields.io/badge/KeepPeek_NVR-3C424E?style=flat-square&logo=github&logoColor=white" alt="KeepPeek NVR"></a>
    <a href="https://github.com/xnorpx/keeppeek-plus/issues"><img src="https://img.shields.io/badge/Issues-BE4B12?style=flat-square" alt="Issues"></a>
    <a href="https://github.com/xnorpx/keeppeek-plus/discussions"><img src="https://img.shields.io/badge/Discussions-0969DA?style=flat-square" alt="Discussions"></a>
    <a href="https://discord.gg/sNxh3qJweK"><img src="https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord"></a>
  </p>
</div>

**KeepPeek+** provides free, closed-source Linux Docker container images (`ghcr.io/xnorpx/keeppeek-plus`) that add hardware-accelerated object detection to **[KeepPeek](https://github.com/xnorpx/keeppeek)**, the open-source local-first NVR.

The Linux Docker edition is **free**, **inference-only** (no camera viewer), and managed mainly through its **web GUI**. Use **[KeepPeek](https://github.com/xnorpx/keeppeek)** for live and recorded video viewing.

This repository hosts **documentation, the mdBook guide, issue tracking, and community discussions** for KeepPeek+. It contains no source code.

## Editions

| Platform | Web UI ([KeepPeek](https://github.com/xnorpx/keeppeek)) | KeepPeek+ (AI Inference / Native App) |
|---|---|---|
| **Linux** | **Free & open source** (`AGPL-3.0-only`) — optimized for local LAN previews | **Free** closed-source GPU Docker container (`ghcr.io/xnorpx/keeppeek-plus`) — inference only (no camera viewer), managed via Web GUI, HTTP API, and optional MCP tuning endpoint · [Feedback & hardware (#1)](https://github.com/xnorpx/keeppeek-plus/discussions/1) |
| **macOS** | **Free & open source** — optimized for local LAN previews | **Coming soon** (*subscription*) — native app with viewer, push notifications, and built-in local inference · [Feedback & interest (#2)](https://github.com/xnorpx/keeppeek-plus/discussions/2) |
| **iOS** | **Free & open source** — optimized for local LAN previews | **Coming soon** (*subscription*) — native app with viewer and push notifications · [Feedback & interest (#3)](https://github.com/xnorpx/keeppeek-plus/discussions/3) |
| **Windows** | **Free & open source** — optimized for local LAN previews | **If there is demand** (*subscription* if built) — upvote or share interest in [Discussion #4](https://github.com/xnorpx/keeppeek-plus/discussions/4) |
| **Android** | **Free & open source** — optimized for local LAN previews | **If there is demand** (*subscription* if built) — upvote or share interest in [Discussion #5](https://github.com/xnorpx/keeppeek-plus/discussions/5) |

### Why native apps require a subscription (and how to build your own)

The subscription is straightforwardly there to cover the real ongoing costs of shipping native apps: developing and maintaining separate platform codebases, platform developer accounts, code signing and notarization, and running the push notification relay infrastructure.

There is zero lock-in:

- **[KeepPeek](https://github.com/xnorpx/keeppeek)** (NVR server + local-LAN-optimized Web UI) remains **free and open source** (`AGPL-3.0-only`).
- **KeepPeek+ Linux GPU Docker containers** remain **free** to pull and run locally.
- Any developer is welcome to build and host their own **push notification bridge** or **native app** directly against KeepPeek's **[MIT-licensed public API](https://github.com/xnorpx/keeppeek/tree/main/api)**.

> **No software video codecs.** Every image requires a supported GPU with hardware H.264 and H.265 decode. No generic or CPU-only image is provided. Images contain zero FFmpeg, zero `libx264`/`libx265`, and zero OpenH264. If you need software-only / CPU decoding, use the [KeepPeek Python object detection example](https://github.com/xnorpx/keeppeek/tree/main/examples/object_detection_service) and install software decoders yourself on your own machine.

---

## Supported Hardware (`linux/amd64`)

Pick the tag that matches your GPU. No `:latest` tag exists so you never pull the wrong hardware stack.

| Container Tag | Minimum / Architecture | Supported GPUs & Models | Not Supported |
|---|---|---|---|
| `ghcr.io/xnorpx/keeppeek-plus:nvidia` | **Ampere+ (`SM 8.0+`)**<br>NVDEC + TensorRT 11.2.1 Lean | **GeForce:** RTX 30 series (`RTX 3050`–`3090 Ti`), RTX 40 series (`RTX 4060`–`4090`), RTX 50 series (`RTX 5060`–`5090`) and newer.<br>**Workstation / Server:** RTX A2000–A6000, RTX 2000–6000 Ada, L4 / L40 / L40S, A10 / A16 / A40 / A100 *(must include NVDEC)*.<br>Requires NVIDIA Container Toolkit and CUDA 12-capable Linux driver. | Pascal/Turing (`SM < 8.0`, use `:nvidia-legacy`). Compute-only GPUs without NVDEC (H100, H200, B100, B200). |
| `ghcr.io/xnorpx/keeppeek-plus:nvidia-legacy` | **Pascal & Turing (`SM 6.1`–`7.5`)**<br>NVDEC + pure-PTX CUDA *(zero TensorRT)* | **Pascal (`SM 6.1`):** GTX 1050 / 1050 Ti / 1060 / 1070 / 1070 Ti / 1080 / 1080 Ti, Quadro P400–P6000, Tesla P4 / P40.<br>**Turing (`SM 7.5`):** GTX 1650 / 1650 Super / 1660 / 1660 Super / 1660 Ti, RTX 2060–2080 Ti, Quadro T400–T1000 & RTX 4000–8000, Tesla T4.<br>*(Also runs on `SM 8.0+`, though `:nvidia` is faster.)* | Maxwell / Kepler (`SM < 6.1`, GTX 900/700 series). GT 1030 (lacks required NVDEC). |
| `ghcr.io/xnorpx/keeppeek-plus:intel` | **Intel Gen12 / Xe+**<br>oneVPL + `iHD` VA-API + OpenCL + OpenVINO GPU-only | **iGPUs:** 11th Gen Core (Tiger/Rocket Lake), 12th–14th Gen Core (Alder/Raptor Lake), Core Ultra Series 1 & 2 (Meteor/Arrow/Lunar Lake), **N95 / N97 / N100 / N150 / N200 / N300 / N305**.<br>**Discrete:** Intel Arc A-Series (A310, A380, A580, A750, A770, Pro A40–A60) and Arc B-Series (B570, B580).<br>Requires `/dev/dri` passthrough. | 10th Gen Core and older (Ice/Comet/Coffee Lake and earlier). CPU fallback is disabled. |
| `ghcr.io/xnorpx/keeppeek-plus:amd` | **13 compiled `gfx` targets**<br>ROCm 6.4.4 `rocDecode` + Mesa VA-API (`radeonsi`) + precompiled HIP | **Vega APUs (`gfx90c`):** Ryzen 4000G/H (Renoir), Ryzen 5000G/H (Cezanne/Barcelo).<br>**RDNA 1 (`gfx1010`):** RX 5600 XT, RX 5700 / 5700 XT, Pro W5700.<br>**RDNA 2 (`gfx1030`, `gfx1031`, `gfx1032`):** RX 6600 / 6600 XT / 6650 XT, RX 6700 / 6700 XT / 6750 XT, RX 6800 / 6800 XT / 6900 XT / 6950 XT, Pro W6600 / W6800.<br>**RDNA 3 (`gfx1100`–`gfx1103`):** RX 7600 / 7600 XT, RX 7700 XT / 7800 XT, RX 7900 GRE / XT / XTX, Pro W7500–W7900, **Radeon 740M / 760M / 780M iGPUs**.<br>**RDNA 3.5 (`gfx1150`, `gfx1151`):** **Radeon 880M / 890M**, **Radeon 8050S / 8060S**.<br>**RDNA 4 (`gfx1200`, `gfx1201`):** RX 9060 / 9060 XT, RX 9070 / 9070 XT.<br>Requires native Linux `/dev/kfd` + `/dev/dri`. | Polaris (RX 400/500), discrete Vega (`gfx900`), RX 5500/5500 XT (`gfx1012`), RX 6400/6500 XT (no VCN decode), Ryzen 6000/7000 `gfx1035`/`gfx1036` iGPUs, and WSL2. |

See the [Hardware Support chapter](https://xnorpx.github.io/keeppeek-plus/hardware-support.html) for full details and `--preflight` output examples.

---

## Quickstart

Run `--preflight` first to verify that your container can access your GPU's hardware H.264 and H.265 decoders and inference runtime.

### NVIDIA Ampere+ (`:nvidia`) or Legacy (`:nvidia-legacy`)

```sh
docker run --rm --gpus all ghcr.io/xnorpx/keeppeek-plus:nvidia --preflight
# For Pascal (GTX 10xx) or Turing (GTX 16xx / RTX 20xx):
docker run --rm --gpus all ghcr.io/xnorpx/keeppeek-plus:nvidia-legacy --preflight
```

```sh
docker run -d --name keeppeek-plus --gpus all \
  -p 8788:8788 \
  -e KEEPPEEK_ENDPOINT=http://keeppeek:8081 \
  -e KEEPPEEK_PLUS_BIND_ADDRESS=0.0.0.0 \
  -e KEEPPEEK_PLUS_AUTO_TOKEN=1 \
  -v keeppeek-plus-config:/config \
  -v keeppeek-plus-models:/models \
  -v keeppeek-plus-cache:/cache \
  ghcr.io/xnorpx/keeppeek-plus:nvidia
```

### Intel (`:intel`)

```sh
docker run --rm --device /dev/dri ghcr.io/xnorpx/keeppeek-plus:intel --preflight
```

### AMD (`:amd`)

```sh
docker run --rm --device /dev/kfd --device /dev/dri \
  --group-add video --group-add render \
  ghcr.io/xnorpx/keeppeek-plus:amd --preflight
```

> On first boot, the container downloads and SHA-256-verifies its native model weights into `/models`. Warm starts make zero network requests. See [Quickstart](https://xnorpx.github.io/keeppeek-plus/quickstart.html) and [Configuration](https://xnorpx.github.io/keeppeek-plus/configuration.html) for Docker Compose files and air-gapped mounting.

---

### Optional Scene & Face-Verification Model (`LFM3-VL-2B`)

By default, KeepPeek+ uses the Apache-2.0 `SmolVLM2-500M-Video-Instruct` model for scene descriptions. You can disable scene description entirely in deployment with:

- `KEEPPEEK_PLUS_SCENE_ENABLED=0` (or `KEEPPEEK_PLUS_SCENE_PRESET=none`)

`LiquidAI/LFM3-VL-2B` is supported as an **opt-in, not bundled** alternative for higher-quality scene descriptions and low-confidence face recognition fallback. It is governed by the **LFM Open License v1.0** ([LICENSE](https://huggingface.co/LiquidAI/LFM3-VL-2B/blob/main/LICENSE)), which is free for personal, non-profit, research, and commercial use below **$10,000,000 USD annual gross revenue** (organizations at or above $10M require a separate license from Liquid AI).

To opt in on a GPU with at least **6 GiB VRAM**:

- `KEEPPEEK_PLUS_SCENE_PRESET=lfm3-vl-2b`
- `KEEPPEEK_PLUS_ACCEPT_LFM_OPEN_LICENSE_UNDER_10M=1`
- Optional: `KEEPPEEK_PLUS_SCENE_FACE_FALLBACK=1` (enabled by default with `lfm3-vl-2b`), `KEEPPEEK_PLUS_SCENE_FACE_FALLBACK_THRESHOLD=0.58`, `KEEPPEEK_PLUS_SCENE_FACE_FALLBACK_MIN_CONFIDENCE=0.75`

---

## Optional MCP Tuning Server

KeepPeek+ includes a disabled-by-default opaque tuning MCP endpoint (`POST /mcp`) so an LLM agent can adjust camera tuning knobs using coarse performance metrics. It uses a separate token isolated from admin routes and exposes no internal implementation or debugging endpoints.

See [MCP Tuning Server](https://xnorpx.github.io/keeppeek-plus/mcp-tuning.html) for setup details.

---

## Resources & Links

- **[The KeepPeek+ Book](https://xnorpx.github.io/keeppeek-plus/)** — Hardware matrix, quickstart, Docker Compose, configuration, MCP tuning, and troubleshooting.
- **[KeepPeek (Open-Source NVR)](https://github.com/xnorpx/keeppeek)** — Main NVR server, WebRTC viewer, Reolink Baichuan protocol, HomeKit export, and public MIT API.
- **[The KeepPeek Book](https://xnorpx.github.io/keeppeek/)** — NVR installation, camera setup, live wall, HomeKit, and Home Assistant guides.
- **[Issues](https://github.com/xnorpx/keeppeek-plus/issues)** — Report bugs and GPU compatibility results. For NVR bugs, file an issue on [xnorpx/keeppeek](https://github.com/xnorpx/keeppeek/issues).
- **[Discussions](https://github.com/xnorpx/keeppeek-plus/discussions)** — Questions, hardware reports, and feature ideas.
- **[Discord Community](https://discord.gg/sNxh3qJweK)** — Chat with KeepPeek and KeepPeek+ users.

---

## License

KeepPeek+ Linux container images are freeware binary distributions governed by [LICENSE](LICENSE) and [NOTICE](NOTICE). They contain no software H.264/H.265 codecs. The main [KeepPeek](https://github.com/xnorpx/keeppeek) NVR remains open source under `AGPL-3.0-only` with an `MIT`-licensed public API.
