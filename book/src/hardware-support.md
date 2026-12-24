# Hardware Support

All KeepPeek+ images target **`linux/amd64`** only and require hardware H.264 and H.265 GPU decode. No generic or CPU-only image is provided, and no `:latest` tag exists.

If you need software-only / CPU decoding, use the [KeepPeek Python object detection example](https://github.com/xnorpx/keeppeek/tree/main/examples/object_detection_service) and install software decoders yourself on your own machine.

## Overview matrix

| Tag | Architecture / Minimum | Decode + Inference Stack | Approximate Image Size |
|---|---|---|---|
| `:nvidia` | Ampere+ (`SM 8.0+`) | NVDEC + TensorRT 11.2.1 Lean + `nvJPEG` | ~87 MiB compressed |
| `:nvidia-legacy` | Pascal (`SM 6.1`) & Turing (`SM 7.5`) | NVDEC + pure-PTX CUDA + `nvJPEG` | ~40 MiB compressed |
| `:intel` | Intel Gen12 / Xe+ | oneVPL (`iHD` VA-API) + OpenCL + OpenVINO GPU-only | ~159 MiB compressed |
| `:amd` | Exact 13 compiled `gfx` targets | ROCm 6.4.4 `rocDecode` + Mesa VA-API + precompiled HIP | ~94 MiB compressed |

---

## NVIDIA Ampere+ (`:nvidia`)

Use `ghcr.io/xnorpx/keeppeek-plus:nvidia` for NVIDIA GPUs with compute capability **8.0 or higher** and a hardware NVDEC engine.

- **GeForce:** RTX 30 series (`RTX 3050`–`3090 Ti`), RTX 40 series (`RTX 4060`–`4090`), RTX 50 series (`RTX 5060`–`5090`) and newer.
- **Workstation / Server:** RTX A2000–A6000, RTX 2000–6000 Ada, L4, L40, L40S, A10, A16, A40, A100 *(only SKUs that include NVDEC)*.
- **Requirements:** Linux host with NVIDIA driver compatible with CUDA 12 and NVIDIA Container Toolkit (`--gpus all`).
- **Not supported:** Pascal or Turing GPUs (`SM < 8.0`, use `:nvidia-legacy`). Compute-only datacenter GPUs without NVDEC (H100, H200, B100, B200).

## NVIDIA Legacy (`:nvidia-legacy`)

Use `ghcr.io/xnorpx/keeppeek-plus:nvidia-legacy` for older NVIDIA GPUs with compute capability **6.1 through 7.5**. This image uses zero TensorRT, zero NVRTC, and zero cuBLAS.

- **Pascal (`SM 6.1`):** GTX 1050, 1050 Ti, 1060, 1070, 1070 Ti, 1080, 1080 Ti; Quadro P400–P6000; Tesla P4, P40.
- **Turing (`SM 7.5`):** GTX 1650, 1650 Super, 1660, 1660 Super, 1660 Ti; RTX 2060, 2060 Super, 2070, 2070 Super, 2080, 2080 Super, 2080 Ti; Quadro T400–T1000, RTX 4000–8000; Tesla T4.
- **Forward compatibility:** `:nvidia-legacy` also runs on `SM 8.0+` GPUs, though `:nvidia` is faster because it uses TensorRT 11.2.1 Lean.
- **Not supported:** Maxwell or Kepler (`SM < 6.1`, GTX 900/700 series). GT 1030 (lacks required NVDEC hardware decode).

## Intel (`:intel`)

Use `ghcr.io/xnorpx/keeppeek-plus:intel` for Intel Gen12 / Xe and newer integrated or discrete GPUs. Only the OpenVINO GPU plugin is shipped (no CPU plugin).

- **Integrated GPUs:** 11th Gen Core (Tiger Lake, Rocket Lake), 12th–14th Gen Core (Alder Lake, Raptor Lake), Core Ultra Series 1 & 2 (Meteor Lake, Arrow Lake, Lunar Lake).
- **Low-power mini-PC / NVR CPUs:** Intel **N95, N97, N100, N150, N200, N300, N305** (Alder Lake-N / Twin Lake).
- **Discrete GPUs:** Intel Arc A-Series (A310, A380, A580, A750, A770, Pro A40–A60) and Arc B-Series (B570, B580).
- **Requirements:** Native Linux `/dev/dri` passthrough with Intel `i915` or `xe` kernel driver.
- **Not supported:** 10th Gen Core and older (Ice Lake, Comet Lake, Coffee Lake, and earlier).

## AMD (`:amd`)

Use `ghcr.io/xnorpx/keeppeek-plus:amd` on native Linux systems with `/dev/kfd` and `/dev/dri`. Precompiled HIP kernels are bundled for these **exact 13 `gfx` targets**:

| Family | Compiled `gfx` Targets | Example GPUs & APUs |
|---|---|---|
| Vega APUs | `gfx90c` | Ryzen 4000G/H (Renoir), Ryzen 5000G/H (Cezanne/Barcelo) |
| RDNA 1 | `gfx1010` | RX 5600 XT, RX 5700 / 5700 XT, Pro W5700 |
| RDNA 2 | `gfx1030`, `gfx1031`, `gfx1032` | RX 6600 / 6600 XT / 6650 XT, RX 6700 / 6700 XT / 6750 XT, RX 6800 / 6800 XT / 6900 XT / 6950 XT, Pro W6600 / W6800 |
| RDNA 3 | `gfx1100`, `gfx1101`, `gfx1102`, `gfx1103` | RX 7600 / 7600 XT, RX 7700 XT / 7800 XT, RX 7900 GRE / XT / XTX, Pro W7500–W7900, Radeon 740M / 760M / 780M iGPUs |
| RDNA 3.5 | `gfx1150`, `gfx1151` | Radeon 880M / 890M (Ryzen AI 300), Radeon 8050S / 8060S (Ryzen AI Max) |
| RDNA 4 | `gfx1200`, `gfx1201` | RX 9060 / 9060 XT, RX 9070 / 9070 XT |

**Not supported on `:amd`:**

- Polaris (RX 400/500) and discrete Vega (`gfx900`)
- RX 5500 / 5500 XT (`gfx1012` is not compiled)
- RX 6400 / 6500 XT (no VCN hardware video decode)
- Ryzen 6000/7000 `gfx1035` / `gfx1036` iGPUs (not compiled)
- WSL2 (AMD ROCm `rocDecode` requires native Linux `/dev/kfd` and `/dev/dri`)

## Verify your hardware with `--preflight`

Every image includes a `--preflight` flag that checks GPU detection, H.264/H.265 hardware decode capabilities, and inference runtime loading without starting the service:

```sh
docker run --rm --gpus all ghcr.io/xnorpx/keeppeek-plus:nvidia --preflight
docker run --rm --gpus all ghcr.io/xnorpx/keeppeek-plus:nvidia-legacy --preflight
docker run --rm --device /dev/dri ghcr.io/xnorpx/keeppeek-plus:intel --preflight
docker run --rm --device /dev/kfd --device /dev/dri --group-add video --group-add render ghcr.io/xnorpx/keeppeek-plus:amd --preflight
```
