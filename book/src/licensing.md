# Licensing & Codecs

## KeepPeek+ Freeware Binary License (Linux Docker)

KeepPeek+ Linux Docker container images (`ghcr.io/xnorpx/keeppeek-plus`) are proprietary, closed-source, **inference-only** binaries (no camera viewer, web GUI) offered **free of charge** for anyone to use with **[KeepPeek](https://github.com/xnorpx/keeppeek)**.

KeepPeek+ native apps on other platforms (macOS and iOS coming soon; Windows and Android if there is demand) include a native viewer and push notifications (plus built-in local inference on macOS) and require a **subscription** to cover ongoing app development, code signing/notarization, and push notification relay costs. They are not covered by the freeware Linux Docker grant. Any developer can build their own push notification bridge or native app against KeepPeek's [MIT-licensed public API](https://github.com/xnorpx/keeppeek/tree/main/api).

The full license and third-party notices ship inside every image at:

- `/usr/share/licenses/keeppeek-plus/LICENSE`
- `/usr/share/licenses/keeppeek-plus/NOTICE`

And in this repository: [LICENSE](https://github.com/xnorpx/keeppeek-plus/blob/main/LICENSE) and [NOTICE](https://github.com/xnorpx/keeppeek-plus/blob/main/NOTICE).

## Zero Software H.264 / H.265 Codecs

KeepPeek+ does **not** bundle, distribute, or license any software H.264/AVC or H.265/HEVC decoder or encoder. All images are audited in CI to reject:

- `ffmpeg`, `libavcodec`, `libavformat`, `libavfilter`, `libavutil`, `libswscale`
- `libx264`, `libx265`, `libopenh264`, `libde265`, `libkvazaar`
- GStreamer software codec plugins
- `.onnx` model files and ONNX Runtime libraries

Hardware video decoding runs exclusively through your host GPU and vendor drivers (NVIDIA NVDEC, Intel oneVPL/VA-API, or AMD ROCm `rocDecode`/VA-API).

If you need software-only / CPU decoding, use the [KeepPeek Python object detection example](https://github.com/xnorpx/keeppeek/tree/main/examples/object_detection_service) and install software decoders yourself on your own machine.

## Optional Scene VLM Licensing (`LFM3-VL-2B`)

By default, KeepPeek+ uses **`HuggingFaceTB/SmolVLM2-500M-Video-Instruct`** (`Apache-2.0`) for optional scene descriptions. You can disable scene description entirely in deployment by setting `KEEPPEEK_PLUS_SCENE_ENABLED=0` (or `KEEPPEEK_PLUS_SCENE_PRESET=none`).

**`LiquidAI/LFM3-VL-2B`** is supported strictly as an **opt-in, not bundled** alternative for higher-quality scene descriptions and low-confidence face recognition fallback. It is governed by the **LFM Open License v1.0** ([LICENSE](https://huggingface.co/LiquidAI/LFM3-VL-2B/blob/main/LICENSE)), which permits free personal, non-profit, research, and commercial use for organizations below **$10,000,000 USD annual gross revenue**. Organizations at or above $10M must obtain a separate commercial license from Liquid AI.

KeepPeek+ never downloads or loads `LFM3-VL-2B` unless you explicitly opt in with both `KEEPPEEK_PLUS_SCENE_PRESET=lfm3-vl-2b` and `KEEPPEEK_PLUS_ACCEPT_LFM_OPEN_LICENSE_UNDER_10M=1` on hardware meeting the recommended **6 GiB GPU VRAM** threshold.

## KeepPeek NVR Licensing

The companion **[KeepPeek](https://github.com/xnorpx/keeppeek)** NVR remains open source under **`AGPL-3.0-only`**, with its public WebRTC/protobuf/HTTP API under the **`MIT`** license.
