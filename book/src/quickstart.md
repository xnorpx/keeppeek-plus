# Quickstart

KeepPeek+ connects to an existing **[KeepPeek](https://github.com/xnorpx/keeppeek)** NVR instance over HTTP and WebRTC.

## 1. Test GPU access

Run `--preflight` for your image tag first (see [Hardware Support](hardware-support.md)).

## 2. Run with Docker

Replace `TAG` with `nvidia`, `nvidia-legacy`, `intel`, or `amd`.

### NVIDIA (`:nvidia` or `:nvidia-legacy`)

```sh
docker run -d --name keeppeek-plus --restart unless-stopped \
  --gpus all \
  -p 8788:8788 \
  -e KEEPPEEK_ENDPOINT=http://YOUR_KEEPPEEK_HOST:8081 \
  -e KEEPPEEK_PLUS_BIND_ADDRESS=0.0.0.0 \
  -e KEEPPEEK_PLUS_AUTO_TOKEN=1 \
  -v keeppeek-plus-config:/config \
  -v keeppeek-plus-models:/models \
  -v keeppeek-plus-cache:/cache \
  ghcr.io/xnorpx/keeppeek-plus:nvidia
```

### Intel (`:intel`)

```sh
docker run -d --name keeppeek-plus --restart unless-stopped \
  --device /dev/dri:/dev/dri \
  -p 8788:8788 \
  -e KEEPPEEK_ENDPOINT=http://YOUR_KEEPPEEK_HOST:8081 \
  -e KEEPPEEK_PLUS_BIND_ADDRESS=0.0.0.0 \
  -e KEEPPEEK_PLUS_AUTO_TOKEN=1 \
  -v keeppeek-plus-config:/config \
  -v keeppeek-plus-models:/models \
  -v keeppeek-plus-cache:/cache \
  ghcr.io/xnorpx/keeppeek-plus:intel
```

### AMD (`:amd`)

```sh
docker run -d --name keeppeek-plus --restart unless-stopped \
  --device /dev/kfd \
  --device /dev/dri \
  --group-add video \
  --group-add render \
  -p 8788:8788 \
  -e KEEPPEEK_ENDPOINT=http://YOUR_KEEPPEEK_HOST:8081 \
  -e KEEPPEEK_PLUS_BIND_ADDRESS=0.0.0.0 \
  -e KEEPPEEK_PLUS_AUTO_TOKEN=1 \
  -v keeppeek-plus-config:/config \
  -v keeppeek-plus-models:/models \
  -v keeppeek-plus-cache:/cache \
  ghcr.io/xnorpx/keeppeek-plus:amd
```

## 3. Retrieve your access token

When `KEEPPEEK_PLUS_AUTO_TOKEN=1` is set on a non-loopback bind address, KeepPeek+ generates a random bearer token at `/config/token` (mode `0600`).

```sh
docker exec keeppeek-plus cat /config/token
```

Alternatively, pass your own 32–1024 character visible ASCII secret via `KEEPPEEK_PLUS_TOKEN`.

## 4. Connect to KeepPeek

Open the KeepPeek+ web UI at `http://YOUR_HOST:8788` and authenticate with your token. Follow [The KeepPeek Book](https://xnorpx.github.io/keeppeek/) to issue an API credential from KeepPeek and enable cameras for detection.
