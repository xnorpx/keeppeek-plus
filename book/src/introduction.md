# Introduction

**KeepPeek+** Linux Docker containers (`ghcr.io/xnorpx/keeppeek-plus`) are free, hardware-accelerated GPU inference containers designed to pair with **[KeepPeek](https://github.com/xnorpx/keeppeek)**, the open-source local-first NVR.

Each Linux container decodes H.264 and H.265 video directly on your GPU and runs native inference without copying decoded frames back to system RAM. The Linux Docker edition is **inference-only** (no camera viewer) and is managed mainly through its **web GUI**.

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

## Design principles

- **Free inference-only Linux containers:** Download and run the official images at no cost for local video analytics paired with KeepPeek. Use KeepPeek's web viewer for live and recorded video.
- **No software video codecs:** Images contain zero FFmpeg, zero `libx264`/`libx265`, and zero OpenH264. Hardware GPU decode is mandatory.
- **No ONNX:** Every flavor uses its vendor-native runtime (TensorRT 11.2.1 Lean, pure-PTX CUDA, OpenVINO GPU, or precompiled HIP).
- **Lean, hardened runtime:** Non-root user (`65532:65532`), stripped binaries, no source files, and SHA-256-verified first-boot model downloads.
- **Decoupled from recording:** KeepPeek+ attaches over KeepPeek's [MIT-licensed public API](https://github.com/xnorpx/keeppeek/tree/main/api). Stopping KeepPeek+ drops zero recorded camera frames.

## Related links

- **[KeepPeek NVR (GitHub)](https://github.com/xnorpx/keeppeek)** — Main open-source NVR repository.
- **[The KeepPeek Book](https://xnorpx.github.io/keeppeek/)** — Installation, cameras, live wall, HomeKit, and Home Assistant documentation.
- **[KeepPeek+ Issues](https://github.com/xnorpx/keeppeek-plus/issues)** — Bug reports and GPU compatibility reports.
- **[KeepPeek+ Discussions](https://github.com/xnorpx/keeppeek-plus/discussions)** — Q&A, setup help, and feature suggestions.
