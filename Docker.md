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

nc -vz 192.168.2.10 502   # inverter
nc -vz 192.168.2.6  502   # EV charger
```

## 1. Pick your image tag

One name covers every platform. `ghcr.io/mpospisil/gleanvolt` is a **multi-platform manifest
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

The quickest useful thing: the controller serving its own web UI, writing nothing to your hardware.
Create the host directories first and hand them to the image's non-root user, uid **1654**. The
container cannot write to them otherwise.

```bash
mkdir -p /opt/gleanvolt/{data,logs}
sudo chown -R 1654:1654 /opt/gleanvolt/data /opt/gleanvolt/logs

docker run -d --name gleanvolt-controller --restart on-failure \
  -e TZ=Europe/Prague \
  -p 8090:8090 \
  -v /opt/gleanvolt/data:/app/data \
  -v /opt/gleanvolt/logs:/app/logs \
  ghcr.io/mpospisil/gleanvolt:latest
```

Open **<http://localhost:8090>**, or the host's LAN address, and finish the setup there: set the
password, then go through the setup wizard. The wizard's device search looks on the container's own
subnet, which under Docker's default bridge network is not your LAN; type your LAN's range into it
(for example `192.168.2.0/24`), or run the container with `--network host`. Everything the wizard saves
goes to `data/`, so it survives the container. Its **Start Gleanvolt** button restarts the container
into normal operation, which `--restart on-failure` brings straight back.

To skip the wizard, add the settings to that `docker run` instead, `:` written as `__`. See
[Configuration](Configuration):

```bash
  -e Pv__Inverter__Host=192.168.2.10 \
  -e Pv__Chargers__0__Host=192.168.2.6 \
  -e Pv__Latitude=50.08 -e Pv__Longitude=14.44 \
  -e Web__PasswordHash='<the hash>' \
```

The hash comes from the image itself, which prints it and exits:
`docker run --rm ghcr.io/mpospisil/gleanvolt:latest hash-password '<your password>'`. Or apply a setup
file with the same image: `docker run --rm -v /opt/gleanvolt/data:/app/data
ghcr.io/mpospisil/gleanvolt:latest setup --file /app/data/site.json`. On a Raspberry Pi or a Windows
host there is one extra thing to get right first: [Platforms](Platforms).

### The web UI password

The UI always requires a login. Change the password on **Settings → Password**. If you forget it,
**Forgot your password?** on the sign-in page takes the recovery key you were shown when you set it,
or a code Gleanvolt writes to its log:

```bash
docker logs gleanvolt-controller 2>&1 | grep "reset code"
```

Or set a new one from the host: `docker run --rm -it -v /opt/gleanvolt/data:/app/data
ghcr.io/mpospisil/gleanvolt:latest set-password`, then `docker restart gleanvolt-controller`.

### Running without the UI

`-e Web__Enabled=false` makes the controller headless again: no socket is bound inside the container
at all, and `-p 8090:8090` would then publish a port whose connections are refused. Drop both if you
want the MQTT-only deployment.

## 3. Verify it is working

The first line of the log is the running build — for example `1.0.0 (31bf347)`. A version of
`0.0.0-dev` with no commit hash means a local build rather than anything CI published.

```bash
docker logs -f gleanvolt-controller

# memory limits are actually being applied (Linux)
docker stats --no-stream
```

Leave the charge mode on `Off` until the telemetry looks right — that is the recommended way to
confirm you are reading the correct registers before anything writes. While the setup is unfinished the
log says `SETUP MODE` and lists what is missing. The log also says whether the UI is up:
`Web UI enabled; listening on port 8090 (all interfaces, plain HTTP), login required`. With `Web__Enabled=false` there
is no such line, nothing on 8090 and no socket in `ss -ltnp`; that is the expected state, not a
fault.

## 4. Stopping it

Ask the service to stop rather than killing it. The **Health** page in the web UI has a **Stop
service** button (Home Assistant gets one too), and `docker stop gleanvolt-controller` does the same
thing. All three run the same graceful shutdown: the charger's current setpoint is returned to the
pause current, the open charging session is closed and written, the session store is flushed.

**`docker kill`, `docker rm -f` and `kill -9` skip all of it.** Little is lost from disk — SQLite is
crash-safe here and the log is written unbuffered — but nothing revokes the charging current, so a
car keeps drawing at whatever the controller last wrote until something else changes it.

`--restart on-failure` above is what makes a stop stay a stop. The controller sets its exit code
deliberately so the policy can tell the two cases apart:

| How the run ended | Exit code | What Docker does |
|---|---|---|
| **Stop service** in the UI or Home Assistant | `0` | leaves it down until you start it |
| `docker stop` | — | leaves it down (a manual stop always wins) |
| Reboot, daemon restart, `docker restart` | `143` | starts it again |
| Crash, OOM kill, power cut | non-zero | starts it again |

With `--restart unless-stopped` instead, the Stop button becomes a restart button — the container
comes back a second later. Start it again with `docker start gleanvolt-controller`.

Every run that ends properly says so on its last line:

```
Gleanvolt stopped cleanly at the request of Web UI. Exiting with code 0: …
Gleanvolt stopped cleanly after a termination signal. Exiting with code 143: …
```

A log that ends without one of those is a run that died.

## 5. Move up to Compose

A single `docker run` is fine for a first look, but the repository ships a Compose deployment that
keeps configuration in one `.env` file on the target and can start Home Assistant and an MQTT broker
alongside the controller. That — and the `deploy.sh` / `deploy-controller-only.sh` split that decides
which containers actually run — is on the [Deployment](Deployment) page.

---

Previous: [Configuration](Configuration) · Next: [Platforms](Platforms)
