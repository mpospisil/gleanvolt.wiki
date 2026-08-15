# Full stack

*Advanced.* Home Assistant and the MQTT broker are **optional** (issue #51) — the controller can be
fully driven from its own [self-hosted web UI](#running-controller--web-ui-only) with neither
running, which is what [Get started](Get-Started) leaves you with. Add them when you already run Home
Assistant and want the inverter and charger in it beside everything else. This page covers both: the
complete four-container-capable deployment, and the lighter one.

```
                 Raspberry Pi 3 B  (arm64)
    ┌────────────────────────────────────────────────────────────────────┐
    │ compose project "solax"        (all state on bind mounts)          │
    │                                                                    │
    │ solax-controller ──MQTT──▶ mosquitto ◀──MQTT── homeassistant       │
    │      │             (opt-in profile,     opt-in profile,            │
    │      │              no host port)          :8123)                  │
    │      └── :8080, only while Web:Enabled                             │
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

# needed only if you deploy with deploy.sh (the full stack) — see "Running controller + web UI
# only" below for the alternative
#HOMEASSISTANT_ENABLED=true
MQTT_USERNAME=solax
MQTT_PASSWORD=<a long random password>

# optional — the self-hosted UI, see Configuration
#WEB_ENABLED=true
#COMPOSE_FILE=docker-compose.yml:docker-compose.web.yml
#WEB_PASSWORD_HASH=<generate with the image, see Configuration>
```

## Create the broker credentials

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
> it over the Compose network. Home Assistant is on `:8123`; the web UI, when enabled, is on `:8080`.
> All state lives on bind mounts under `/opt/solax`, so the containers are disposable: upgrades,
> rollbacks and `docker compose down` lose nothing.

| Service | Profile | Exposed | Memory limit | Purpose |
|---|---|---|---|---|
| solax-controller | *(always runs)* | `:8080` if `Web:Enabled` | 200m | Polling, decision logic, optional web UI |
| mosquitto | `mosquitto` | none | 48m | MQTT broker between the controller and Home Assistant |
| Home Assistant | `homeassistant` | `:8123` | 600m | Alternative control surface and dashboards |

Those limits are sized for a 1 GB Pi 3 B, leaving roughly 170 MB for the OS and page cache. On a
larger host you can raise or remove them. They only take effect if cgroup memory accounting is
enabled — see [Platforms](Platforms).

## Running controller + web UI only

Deploy with `deploy-controller-only.sh` instead of `deploy.sh` and only `solax-controller` starts —
no broker, no Home Assistant, roughly **200–250 MB of the reference Pi's 905**, against 848 MB for
the full stack above. Everything the full stack can do from Home Assistant — telemetry, every
control, charging-session history, the forecast plan — is on the controller's own dashboard instead.
See [Configuration](Configuration) for the `Web__*` settings.

```bash
./deploy/deploy-controller-only.sh
```

Which of the two you get is a choice of *script*, not a `.env` setting: both set `COMPOSE_PROFILES`
themselves for their own deploy, overriding whatever is already in `.env` on the Pi, so it can't go
stale between deploys.

The UI's port isn't published by the base `docker-compose.yml` — publishing it always, even while
`Web:Enabled` is false, would put a listening socket on the Docker host that the app-level guarantee
("disabled means no socket") doesn't cover. Add it with a second compose file instead:

```
COMPOSE_FILE=docker-compose.yml:docker-compose.web.yml
```

Switch to `deploy.sh` at any point later to add Home Assistant and the broker — nothing about running
controller-only forecloses adding the rest of the stack afterward, and vice versa. All four
combinations (UI only, MQTT only, both, neither) are supported.

## What appears in Home Assistant

MQTT discovery auto-creates a device carrying a **Charge mode** select (`Off`, `Solar`, `Forecasted`,
`FastNoBattery`), sensors for solar power and surplus, battery SOC, grid power and EV charging
current, and binary sensors for whether the car is connected and charging. The running build shows on
the device page as its software version.

An availability topic means Home Assistant marks the device unavailable if the controller stops,
rather than showing stale values. See [MQTT](MQTT) for how that works.

---

Previous: [Platforms](Platforms) · Next: [MQTT](MQTT)
