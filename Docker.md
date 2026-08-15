# Docker

*Advanced — [Get started](Get-Started) does not need any of this.* Reach for a container when you
want the controller running unattended on a machine you do not develop on: a Raspberry Pi, a home
server, a NAS. The payoff is that **you never build on the target machine** — CI publishes every
platform to GHCR and the target only pulls, which matters on a Pi where a local .NET build is slow
enough to be impractical.

Everything below assumes Docker Engine with the Compose v2 plugin, and the same reachability check
[Get started](Get-Started) opens with:

```bash
docker --version
docker compose version

nc -vz 192.168.2.6  502   # inverter
nc -vz 192.168.2.10 502   # EV charger
```

## 1. Pick your image tag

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

## 2. Start a single container

The quickest useful thing: the controller on its own, polling and logging, writing nothing to your
hardware. Create the host directories first and hand them to the image's non-root user, uid
**1654** — the container cannot write to them otherwise.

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

Every setting in `appsettings.json` can be overridden this way, `:` written as `__` — see
[Configuration](Configuration). On a Raspberry Pi or a Windows host there is one extra thing to get
right first: [Platforms](Platforms).

### Adding the web UI

Unlike a clone, **the image starts headless**: the container runs as Production, where `Web:Enabled`
is false and no socket is bound. Turning the UI on takes three things together — enable it, publish
the port, and settle the login. With authentication left at its default `true` and no password hash,
the host deliberately **refuses to start**:

```bash
# generate the hash first -- no config, no listening socket, prints and exits
docker run --rm ghcr.io/mpospisil/solax-controller:latest hash-password '<your password>'

docker run -d --name solax-controller --restart unless-stopped \
  -e TZ=Europe/Prague \
  -e Solax__Inverter__Host=192.168.2.6 \
  -e Solax__EvCharger__Host=192.168.2.10 \
  -e Web__Enabled=true \
  -e Web__PasswordHash='<the hash>' \
  -p 8080:8080 \
  -v /opt/solax/data:/app/data \
  -v /opt/solax/logs:/app/logs \
  ghcr.io/mpospisil/solax-controller:latest
```

On a trusted LAN you can swap the hash for `-e Web__RequireAuthentication=false`, which is what the
Development environment does for a clone. It is logged loudly at startup, and it is not the default
for a reason: the same port carries the controls that write to the inverter and charger.

## 3. Verify it is working

The first line of the log is the running build — for example `1.0.0 (31bf347)`. A version of
`0.0.0-dev` with no commit hash means a local build rather than anything CI published.

```bash
docker logs -f solax-controller

# memory limits are actually being applied (Linux)
docker stats --no-stream
```

Leave the charge mode on `Off` until the telemetry looks right — that is the recommended way to
confirm you are reading the correct registers before anything writes. Without the UI enabled there is
nothing on 8080 and `ss -ltnp` shows no socket; that is the expected state, not a fault.

## 4. Move up to Compose

A single `docker run` is fine for a first look, but the repository ships a Compose deployment that
keeps configuration in one `.env` file on the target and can start Home Assistant and an MQTT broker
alongside the controller. That — and the `deploy.sh` / `deploy-controller-only.sh` split that decides
which containers actually run — is on the [Full stack](Full-Stack) page.

---

Previous: [Configuration](Configuration) · Next: [Platforms](Platforms)
