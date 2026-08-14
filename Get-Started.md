# Get started

Everything here uses the prebuilt image. **You never need to build on the target machine** — CI
publishes every platform to GHCR and the target only pulls, which matters on a Pi where a local .NET
build is slow enough to be impractical.

## 1. Check the prerequisites

You need Docker Engine with the Compose v2 plugin, and network reachability from the container host
to both devices with Modbus TCP enabled on them.

```bash
# Docker Engine + Compose v2 plugin
docker --version
docker compose version

# the devices must answer on the Modbus TCP port
nc -vz 192.168.2.6  502   # inverter
nc -vz 192.168.2.10 502   # EV charger
```

Substitute your own addresses. If these fail, fix that first — the controller cannot poll what it
cannot reach, and a misconfigured address looks identical to a device that is off.

## 2. Pick your image tag

One name covers every platform. `ghcr.io/mpospisil/solax-controller` is a **multi-platform manifest
list**, so the same tag resolves to the correct image on a Raspberry Pi, an x64 Linux server or a
Windows host — you name a version, never an architecture.

| Tag | What it is | Use it for |
|---|---|---|
| `:latest` | Manifest list, built from `main` | Tracking development |
| `:1.0.0` `:1.0` `:1` | Manifest list, from a `v*` release tag | Normal production use |
| `:sha-abc1234` | Manifest list, every build | Rollback to a known-good build |
| `:<version>-linux-arm64` | Single platform | Pinning one architecture |
| `:<version>-linux-amd64` | Single platform | Pinning one architecture |
| `:<version>-nanoserver-ltsc2022` | Single platform | Pinning the Windows image |

Prefer a manifest-list tag. Reach for a platform-suffixed one only when you deliberately want to stop
a host resolving its own architecture.

## 3. Start a single container

The quickest useful thing: the controller on its own, polling and logging, writing nothing. Create
the host directories first and hand them to the image's non-root user, uid **1654** — the container
cannot write to them otherwise.

```bash
mkdir -p /opt/solax/{data,logs}
sudo chown -R 1654:1654 /opt/solax/data /opt/solax/logs

docker run -d --name solax-controller --restart unless-stopped \
  -e TZ=Europe/Prague \
  -e Solax__Inverter__Host=192.168.2.6 \
  -e Solax__EvCharger__Host=192.168.2.10 \
  -v /opt/solax/data:/app/data \
  -v /opt/solax/logs:/app/logs \
  ghcr.io/mpospisil/solax-controller:latest
```

On a Raspberry Pi or a Windows host there is one extra thing to get right first — see
[Platforms](Platforms).

## 4. Verify it is working

The first line of the log is the running build — for example `1.0.0 (31bf347)`. A version of
`0.0.0-dev` with no commit hash means a local build rather than anything CI published.

```bash
docker logs -f solax-controller

# memory limits are actually being applied (Linux)
docker stats --no-stream
```

Leave the charge mode on `Off` until the telemetry looks right. That is the recommended way to
confirm you are reading the correct registers before anything writes.

## 5. Add an interface

The container above polls and logs, but nothing yet lets you see or change anything. Two options,
independent of each other — run either, or both:

- **The controller's own web UI** — no broker, no Home Assistant, `Web__Enabled=true` and a
  published port away. See [Configuration](Configuration).
- **Home Assistant and an MQTT broker** alongside it — the [Full stack](Full-Stack) page.

---

Next: [Configuration](Configuration)
