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

## KeepPeek NVR Licensing

The companion **[KeepPeek](https://github.com/xnorpx/keeppeek)** NVR remains open source under **`AGPL-3.0-only`**, with its public WebRTC/protobuf/HTTP API under the **`MIT`** license.
