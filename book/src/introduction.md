# Introduction

**KeepPeek+** Linux Docker containers (`ghcr.io/xnorpx/keeppeek-plus`) are free, hardware-accelerated GPU inference containers designed to pair with **[KeepPeek](https://github.com/xnorpx/keeppeek)**, the open-source local-first NVR.

Each Linux container decodes H.264 and H.265 video directly on your GPU and runs native inference without copying decoded frames back to system RAM. The Linux Docker edition is **inference-only** (no camera viewer) and is managed mainly through its **web GUI**.

## Editions

| Platform | Price | Included Features | Interface |
|---|---|---|---|
| **Linux Docker** (`ghcr.io/xnorpx/keeppeek-plus`) | **Free** | **Inference only** (no camera viewer) | **Web GUI** (plus HTTP API and optional MCP tuning endpoint) |
| **Other platforms** (non-Linux) | **Subscription** | **Viewer + inference** built in | **Native GUI** |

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
