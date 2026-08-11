# Configuration

Settings live in `appsettings.json` inside the image, and **any of them can be overridden by an
environment variable** without rebuilding.

## How overrides map

The app uses the ASP.NET Core convention: a double underscore `__` replaces the `:` between
configuration sections.

```
appsettings.json           environment variable
──────────────────────────────────────────────────────
Solax:Inverter:Host    →   Solax__Inverter__Host
HomeAssistant:Password →   HomeAssistant__Password
Controller:TimeZone    →   Controller__TimeZone
```

## Settings you will actually set

| Variable | | Meaning |
|---|---|---|
| `Solax__Inverter__Host` | **Required** | Inverter IP address on the LAN |
| `Solax__EvCharger__Host` | **Required** | EV charger IP address |
| `TZ` | *Linux* | Local timezone, IANA id — e.g. `Europe/Prague` |
| `Controller__TimeZone` | **Windows** | Windows zone id. Leave empty on Linux — see [Platforms](Platforms). |
| `HomeAssistant__Enabled` | | Publish to Home Assistant over MQTT discovery — see [MQTT](MQTT). Off by default. |
| `HomeAssistant__BrokerHost` | | MQTT broker hostname — the compose service name, not `localhost` |
| `HomeAssistant__Username`<br>`HomeAssistant__Password` | | Broker credentials; must match the broker's password file |
| `Solcast__ApiKey`<br>`Solcast__ResourceId` | | Optional — needed only for the `Forecasted` mode. See [Solcast](Solcast). |
| `ChargeControl__DryRun` | **Writes** | Simulate charger writes instead of performing them |
| `BatteryHold__Enabled`<br>`BatteryHold__DryRun` | **Writes** | Off and dry-run by default. Verify registers first. |

## The two directories it writes to

Both are relative to the app root inside the container, and both should be bind-mounted so they
outlive the container.

| Path | Contents | If you skip the mount |
|---|---|---|
| `/app/data` | Charging-session SQLite database | Session history is lost on the next `docker rm`. This is the one thing that cannot be regenerated. |
| `/app/logs` | Rolling log files | Logs vanish with the container |

> [!WARNING]
> **Silent failure if you get the ownership wrong.** If the host directory is not writable by uid
> **1654**, the log sink fails *silently* — the container runs, `docker logs` looks healthy, and the
> log files simply never appear. The session store logs one error and then records nothing for the
> entire run. Always `chown` both directories.

---

Previous: [Get started](Get-Started) · Next: [Platforms](Platforms)
