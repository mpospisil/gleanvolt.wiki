# MQTT

*Advanced, and only relevant if you want Home Assistant.* Nothing on this page is needed to run the
controller and its own web UI — see [Get started](Get-Started).

MQTT is how the controller and Home Assistant talk to each other. Neither one ever connects to the
other directly — a broker sits in the middle, and that indirection is the point.

## What MQTT is

MQTT is a lightweight **publish/subscribe** messaging protocol. Instead of calling each other,
programs publish messages to named **topics**, and any program that cares subscribes to those topics.
A **broker** routes messages between them.

The practical consequence is decoupling. The controller does not know Home Assistant exists; it
publishes what it measured. Home Assistant does not know the controller exists; it subscribes to what
it wants and publishes commands back. Either can restart, crash or be upgraded without the other
needing to reconnect to anything new.

```
solax-controller ──publish──▶  ┌──────────┐  ──▶ Home Assistant
   (telemetry)                 │ mosquitto│      (subscribes)
                               │  broker  │
   (subscribes) ◀──────────────│          │ ◀──── (publishes commands)
solax-controller               └──────────┘       Home Assistant
```

## How this project uses it

The controller publishes telemetry on a fixed interval and subscribes to command topics for the
things you can change at runtime — the charge mode, the battery hold switch, and the numeric targets.
That is why changing the mode in Home Assistant takes effect without restarting anything.

### Discovery — why you write no YAML

The controller uses **Home Assistant MQTT Discovery**. On connect it publishes configuration messages
under the discovery prefix describing each entity it offers; Home Assistant reads those and creates
the device and all its entities automatically. You do not hand-configure sensors.

What appears is a single device with a row of **charging buttons** — *Charge from solar*, *Charge from
forecast*, *Charge fast*, *Activate target* and *Charge off* — a read-only **Charge mode** sensor
saying which one is driving, a **Battery discharge hold** switch, settable numbers (daily EV target,
session energy target, minimum battery SOC, target energy and departure time), a set of sensors for
solar, battery, grid, EV and targeted-charge figures, binary sensors for whether the car is connected
and charging, and a **Stop service** button.

> Charging is started by a **button**, not by picking a mode from a select. A select is a statement of
> intent that waits for the world to agree with it — chosen while the charger sat in `Green` it did
> nothing at all, which was the single most common "it isn't working" report this project produced. A
> button writes the charger's use-mode as part of pressing it, so something happens. **Charge mode** is
> now a sensor that reports what a button did, and it moves on its own when a self-ending mode
> finishes.

That last one is published with `entity_category: config`, so it lands in the device's
*Configuration* section rather than on the auto-generated dashboard card — the right amount of
friction for a control that cannot be undone from here. Only an exact `PRESS` payload on its topic
acts, so a stray retained message cannot take the controller off the air. Pressing it shuts the
service down gracefully; since the service is what speaks MQTT, nothing in Home Assistant can start
it again — that needs a shell on the host. See
[Deployment](Deployment#stopping-and-starting-the-controller).

### Availability

The controller also publishes to an **availability topic**. If it stops, Home Assistant marks the
whole device unavailable rather than leaving the last values on screen looking current. A dashboard
that has gone grey is telling you the controller is down.

This is also the acknowledgement you get for the **Stop service** button: a button has no state to
report, so the device simply going unavailable a moment after the press is how you know it worked.

## Settings

The integration is **disabled by default**. Non-secret settings live in `appsettings.json`;
credentials do not.

| Setting | Default | What it does |
|---|---|---|
| `Enabled` | `false` | Turn the whole MQTT integration on |
| `BrokerHost` | `localhost` | Broker hostname. In the Compose stack this is the service name `mosquitto`, **not** `localhost`. |
| `BrokerPort` | `1883` | Standard unencrypted MQTT port |
| `DiscoveryPrefix` | `homeassistant` | Topic root Home Assistant watches for discovery messages |
| `BaseTopic` | `solax` | Topic root for this controller's own telemetry and commands |
| `DeviceId` | `solax_controller` | Stable id for the device in Home Assistant |
| `DeviceName` | `SolaX Local Controller` | Display name on the device page |
| `StatusInterval` | `00:00:15` | How often telemetry is published |

Credentials are secrets and must come from the environment rather than `appsettings.json`:

```bash
HomeAssistant__Enabled=true
HomeAssistant__BrokerHost=mosquitto
HomeAssistant__Username=<user>
HomeAssistant__Password=<pass>
```

## Security posture

> [!NOTE]
> **Authenticated, and not on your LAN.** In the deploy stack the broker has **no published port** —
> only the controller and Home Assistant reach it, over the Compose network. Authentication is
> required regardless of that, so a later decision to expose it does not silently open the control
> topics to anyone on the network. Port 1883 carries no encryption, which is exactly why the broker
> is kept off the LAN.

## Watching the traffic

When something is not appearing in Home Assistant, subscribe to both topic roots and watch what is
actually being published. This is the fastest way to tell "the controller is not publishing" apart
from "Home Assistant is not listening".

```bash
# against the development stack in dev/homeassistant/
docker exec -it solax-dev-mosquitto \
  mosquitto_sub -t 'homeassistant/#' -t 'solax/#' -v
```

A ready-to-run broker and Home Assistant for local development live in `dev/homeassistant/` — that
stack uses an anonymous broker and is deliberately separate from the production one. Do not point one
at the other.

---

Previous: [Deployment](Deployment) · Next: [Solcast](Solcast)
