# Troubleshooting

## Always start with `--preflight`

```sh
docker run --rm --gpus all ghcr.io/xnorpx/keeppeek-plus:nvidia --preflight
docker run --rm --gpus all ghcr.io/xnorpx/keeppeek-plus:nvidia-legacy --preflight
docker run --rm --device /dev/dri ghcr.io/xnorpx/keeppeek-plus:intel --preflight
docker run --rm --device /dev/kfd --device /dev/dri --group-add video --group-add render ghcr.io/xnorpx/keeppeek-plus:amd --preflight
```

## Common issues

### NVIDIA: GPU below minimum compute capability

- `:nvidia` requires Ampere+ (`SM 8.0+`). If you have a Pascal (`GTX 10xx`) or Turing (`GTX 16xx` / `RTX 20xx`) card, switch to `ghcr.io/xnorpx/keeppeek-plus:nvidia-legacy`.
- Make sure `NVIDIA_DRIVER_CAPABILITIES` includes `compute,video` (set by default in the image) and that the NVIDIA Container Toolkit is installed.

### Intel: `/dev/dri` permission denied or no VA-API session

- Verify `/dev/dri/renderD128` exists on the host.
- Confirm your CPU/GPU is 11th Gen Core, N95–N305, Core Ultra, or Arc A/B-Series. Older Intel iGPUs are not supported.
- Pass `--device /dev/dri` and add the host `render` group ID (`--group-add $(getent group render | cut -d: -f3)`) if needed.

### AMD: `/dev/kfd` or `gfx` target not supported

- Verify both `/dev/kfd` and `/dev/dri` are passed into the container with `--group-add video --group-add render`.
- Check that your GPU's `gfx` ID appears in the [13 compiled targets](hardware-support.md#amd-amd).
- AMD ROCm `rocDecode` is not supported in WSL2; use native Linux.

### Filing a bug report

- Open a **[KeepPeek+ Bug Report](https://github.com/xnorpx/keeppeek-plus/issues/new?template=bug.yml)** with your exact image tag, GPU model, driver version, host kernel, and `--preflight` output.
- Remove all bearer tokens, camera URLs, IP addresses, and credentials before posting.
- For NVR recording, WebRTC, HomeKit, or camera ingest issues, file them on [xnorpx/keeppeek](https://github.com/xnorpx/keeppeek/issues).
