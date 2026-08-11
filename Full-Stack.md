# Full stack

The controller on its own gives you a service with no interface. The complete deployment adds Home
Assistant for control and an MQTT broker to connect them.

```
                 Raspberry Pi 3 B  (arm64)
    ┌───────────────────────────────────────────────────────────────┐
    │  compose project "solax"          (all state on bind mounts)  │
    │                                                               │
    │   solax-controller ──MQTT──▶ mosquitto ◀──MQTT── homeassistant│
    │          │                   (no host port)          │ :8123  │
    └──────────┼──────────────────────────────────────────┼─────────┘
               ▼ Modbus TCP                               ▼
        inverter, EV charger                        LAN browsers
```

## Secrets stay on the target

Configuration and secrets live in `/opt/solax/.env` on the target machine. That file is never
committed and never copied by the deploy script — you create it once, by hand.

```bash
IMAGE_TAG=latest

TZ=Europe/Prague
INVERTER_HOST=192.168.2.6
EV_CHARGER_HOST=192.168.2.10

# must match the broker's password file
MQTT_USERNAME=solax
MQTT_PASSWORD=<a long random password>

# optional — without these, forecast refreshes are skipped
SOLCAST_API_KEY=
SOLCAST_RESOURCE_ID=
```

## Create the broker credentials

The broker refuses anonymous connections, so it needs a password file before anything can connect.
Create it once, with a username matching `MQTT_USERNAME`.

```bash
docker run --rm -v /opt/solax/mosquitto/config:/mosquitto/config \
  eclipse-mosquitto:2 \
  mosquitto_passwd -c -b /mosquitto/config/passwd solax '<password>'

sudo chown 1883:1883 /opt/solax/mosquitto/config/passwd

# then bring the stack up
cd /opt/solax && docker compose up -d
```

## How the pieces are wired

> [!NOTE]
> **The broker is not exposed.** It has no `ports:` entry, and only the other two containers reach
> it over the Compose network. Home Assistant is on `:8123`. All state lives on bind mounts under
> `/opt/solax`, so the containers are disposable: upgrades, rollbacks and `docker compose down` lose
> nothing.

| Service | Exposed | Memory limit | Purpose |
|---|---|---|---|
| Home Assistant | `:8123` | 600m | Control surface and dashboards |
| solax-controller | none | 200m | Polling and decision logic |
| mosquitto | none | 48m | MQTT broker between the two |

Those limits are sized for a 1 GB Pi 3 B, leaving roughly 170 MB for the OS and page cache. On a
larger host you can raise or remove them. They only take effect if cgroup memory accounting is
enabled — see [Platforms](Platforms).

## What appears in Home Assistant

MQTT discovery auto-creates a device carrying a **Charge mode** select (`Off`, `Solar`, `Forecasted`,
`FastNoBattery`), sensors for solar power and surplus, battery SOC, grid power and EV charging
current, and binary sensors for whether the car is connected and charging. The running build shows on
the device page as its software version.

An availability topic means Home Assistant marks the device unavailable if the controller stops,
rather than showing stale values. See [MQTT](MQTT) for how that works.

---

Previous: [Platforms](Platforms) · Next: [MQTT](MQTT)
