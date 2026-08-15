# Deploying to a Raspberry Pi

There are **two deployment workflows**, and how much RAM your Pi has decides which one you want. Home
Assistant is the expensive part by a wide margin; the controller and its own web UI are not.

| | **A — Full stack** | **B — Controller only** |
|---|---|---|
| **RAM required** | **2 GB minimum, 4 GB recommended** | **1 GB is enough** |
| **Disk** | 16 GB minimum | 8 GB |
| Containers | controller, broker, Home Assistant | controller |
| `mem_limit` total | 848 MB | 200 MB |
| Deploy script | `deploy.sh` | `deploy-controller-only.sh` |
| Control surfaces | Home Assistant `:8123` **and** web UI `:8090` | web UI `:8090` |
| Required in `.env` | site addresses, `HOMEASSISTANT_ENABLED`, MQTT credentials | site addresses only |
| Extra setup | broker password file, HA onboarding | none |

**RAM is the deciding factor, and Home Assistant is why.** It reserves 600 MB of the 848 MB the full
stack claims and genuinely uses most of it — around 485 MB in steady state. The controller with its
UI is one .NET process using roughly 70 MB against its 200 MB limit; the broker sits under 5 MB.

So on a **1 GB board, workflow A commits 94% of the machine** before the OS and page cache get a look
in. It runs — that was the original reference install — but with no headroom, and a board with no
headroom swaps under load. On 1 GB, **choose workflow B**. Nothing is lost by doing so: everything
the full stack can do from Home Assistant — telemetry, every control, charging-session history, the
forecast plan — is on the controller's own dashboard instead. Switching later is a matter of running
the other script.

```
                     Raspberry Pi  (arm64)
    ┌────────────────────────────────────────────────────────────────────┐
    │ compose project "solax"        (all state on bind mounts)          │
    │                                                                    │
    │ solax-controller ──MQTT──▶ mosquitto ◀──MQTT── homeassistant       │
    │      │             (opt-in profile,     opt-in profile,            │
    │      │              no host port)          :8123)                  │
    │      └── :8090, the web UI -- on by default                        │
    └────────────────────────────────────────────────────────────────────┘
         ▼ Modbus TCP
  inverter, EV charger
```

## Secrets stay on the target

Configuration and secrets live in `/opt/solax/.env` on the target machine. That file is never
committed and never copied by the deploy script — you create it once, by hand.

```bash
IMAGE_TAG=latest

TZ=Europe/Prague
INVERTER_HOST=192.168.2.6
EV_CHARGER_HOST=192.168.2.10

# optional — without these, forecast refreshes are skipped
SOLCAST_API_KEY=
SOLCAST_RESOURCE_ID=

# WORKFLOW A ONLY. Omit this whole block for workflow B (controller + web UI); the
# controller-only script never reads it and never looks for a broker.
#HOMEASSISTANT_ENABLED=true
MQTT_USERNAME=solax
MQTT_PASSWORD=<a long random password>

# nothing here is needed for the web UI -- it is on by default, on :8090, with the port
# published by docker-compose.yml. These only change that:
#WEB_ENABLED=false                                              # no UI at all
#WEB_PASSWORD_HASH=<generate with the image, see Configuration> # require a login (advanced)
```

## Workflow A — create the broker credentials

*Only if you're deploying the full stack with `deploy.sh`.* The broker refuses anonymous
connections, so it needs a password file before anything can connect. Create it once, with a
username matching `MQTT_USERNAME`.

```bash
docker run --rm -v /opt/solax/mosquitto/config:/mosquitto/config \
  eclipse-mosquitto:2 \
  mosquitto_passwd -c -b /mosquitto/config/passwd solax '<password>'

sudo chown 1883:1883 /opt/solax/mosquitto/config/passwd

# then deploy
./deploy/deploy.sh
```

## How the pieces are wired

> [!NOTE]
> **The broker is not exposed.** It has no `ports:` entry, and only the other two containers reach
> it over the Compose network. Home Assistant is on `:8123`; the web UI is on `:8090`.
> All state lives on bind mounts under `/opt/solax`, so the containers are disposable: upgrades,
> rollbacks and `docker compose down` lose nothing.

| Service | Profile | Exposed | Memory limit | Purpose |
|---|---|---|---|---|
| solax-controller | *(always runs)* | `:8090` | 200m | Polling, decision logic, the web UI |
| mosquitto | `mosquitto` | none | 48m | MQTT broker between the controller and Home Assistant |
| Home Assistant | `homeassistant` | `:8123` | 600m | Alternative control surface and dashboards |

Those limits are sized for a 1 GB board, leaving roughly 170 MB for the OS and page cache. They are
not resized automatically for larger ones: on 4 GB the same 848 MB is about a fifth of the machine,
and you can raise or remove them. Keeping them is still worthwhile — a leaking container then hits
its own ceiling and restarts, instead of the kernel OOM killer choosing a victim. They only take
effect if cgroup memory accounting is enabled — see [Platforms](Platforms).

## Workflow B — controller + web UI only

For a **1 GB** board, or any Pi where you don't want Home Assistant. Only `solax-controller` starts:
no broker, no Home Assistant, roughly **200–250 MB** against 848 MB for the full stack.

This is the whole of the required `.env` — there is no second list:

```bash
TZ=Europe/Prague               # your timezone
INVERTER_HOST=192.168.2.6      # your inverter's address
EV_CHARGER_HOST=192.168.2.10   # your charger's address
```

Nothing about the web UI needs setting: it is on by default on `:8090`, with the port published by
`docker-compose.yml`. Skip the broker credentials above — this script never looks for a password
file — and skip Home Assistant's onboarding.

```bash
./deploy/deploy-controller-only.sh
```

Which of the two you get is a choice of *script*, not a `.env` setting: both set `COMPOSE_PROFILES`
themselves for their own deploy, overriding whatever is already in `.env` on the Pi, so it can't go
stale between deploys.

> [!NOTE]
> **Upgrading from a release where the UI was opt-in?** Delete any
> `COMPOSE_FILE=docker-compose.yml:docker-compose.web.yml` line from `.env`. `docker-compose.yml`
> publishes port 8090 itself now; the second file survives only so that line doesn't break the
> deploy, and merging it does nothing. `WEB_ENABLED=true` is simply the default and can go too.

Switch to `deploy.sh` at any point later to add Home Assistant and the broker — nothing about running
controller-only forecloses adding the rest of the stack afterward, and vice versa. All four
combinations (UI only, MQTT only, both, neither) are supported.

## Updating a running deployment

**Updating is the same command as deploying.** From the developer machine, re-run the script for the
workflow already deployed — there is no separate update path and nothing to do on the Pi itself.

```bash
./deploy/deploy.sh                    # workflow A
./deploy/deploy-controller-only.sh    # workflow B
```

The script copies the compose files and `mosquitto.conf` from your local `deploy/`, pulls, and runs
`docker compose up -d`. Compose compares each container against the image and configuration it should
have and **recreates only what actually changed**, so an update with nothing new is a no-op and one
with a new build restarts a single container.

### What survives

All of it. None of the state lives inside a container:

- **`.env` is never copied** by either script — your secrets and site addresses are untouched
- `data/sessions.db` — charging-session history
- `logs/` — the controller's log files
- `homeassistant/config/` — seeded on first deploy, never overwritten again
- `mosquitto/config/passwd` — broker credentials

`mosquitto.conf` and the compose files *are* overwritten every deploy, so edit those in the repo
rather than on the Pi.

### Two things to expect

- **Home Assistant and the broker update too.** The pull covers every image in the active profiles,
  not just the controller, so on workflow A `home-assistant:stable` moves to whatever it points at
  now.
- **Charge control returns to `Off`.** The worker always boots with no mode selected and the battery
  hold disabled, so a mode that was active before the update is not active after it. The charger is
  left exactly as it was until you choose again.

A charging session in progress is not lost: on a clean stop it is closed and recorded with reason
`ServiceStopped`, and charging afterwards becomes a new session.

### Pinning and rolling back

```bash
./deploy/deploy.sh                              # latest from main
IMAGE_TAG=1.0.0 ./deploy/deploy.sh              # a released version -- no "v"
IMAGE_TAG=sha-abc1234 ./deploy/deploy.sh        # one specific build, immutable
```

A rollback is an update pointed at an older tag. `sha-` tags never move, which makes them the
reliable thing to roll back *to*. Deploy from a checked-out git tag rather than your working branch,
since the script copies the **local** `deploy/` tree:

```bash
git switch --detach v1.0.0 && IMAGE_TAG=1.0.0 ./deploy/deploy.sh
```

`v1.0.0` is the git tag; `1.0.0` is the image tag — the publish workflow strips the `v`, and
`IMAGE_TAG=v1.0.0` fails with `manifest unknown`.

### Changing settings instead of code

`.env` is never copied, so a settings change happens on the Pi and then takes effect:

```bash
ssh martin@192.168.2.7 'nano /opt/solax/.env'
ssh martin@192.168.2.7 'cd /opt/solax && docker compose up -d'
```

### Confirming the new build is live

```bash
ssh martin@192.168.2.7 'cd /opt/solax && docker compose logs solax-controller | grep "starting\."'
```

The worker logs its version and commit — `SolaX Local Controller 1.0.0 (31bf347) starting.` — so you
can verify rather than assume. `0.0.0-dev` means a local build was deployed.

Full detail, including what to do when an update goes wrong, is in
[deploy/README.md](https://github.com/mpospisil/solax-controller/blob/main/deploy/README.md#updating-a-running-deployment).

## What appears in Home Assistant

MQTT discovery auto-creates a device carrying a **Charge mode** select (`Off`, `Solar`, `Forecasted`,
`FastNoBattery`), sensors for solar power and surplus, battery SOC, grid power and EV charging
current, and binary sensors for whether the car is connected and charging. The running build shows on
the device page as its software version.

An availability topic means Home Assistant marks the device unavailable if the controller stops,
rather than showing stale values. See [MQTT](MQTT) for how that works.

---

Previous: [Platforms](Platforms) · Next: [MQTT](MQTT)
