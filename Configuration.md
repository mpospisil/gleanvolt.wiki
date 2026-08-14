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
Web:PasswordHash       →   Web__PasswordHash
Controller:TimeZone    →   Controller__TimeZone
```

## Settings you will actually set

| Variable | | Meaning |
|---|---|---|
| `Solax__Inverter__Host` | **Required** | Inverter IP address on the LAN |
| `Solax__EvCharger__Host` | **Required** | EV charger IP address |
| `TZ` | *Linux* | Local timezone, IANA id — e.g. `Europe/Prague` |
| `Controller__TimeZone` | **Windows** | Windows zone id. Leave empty on Linux — see [Platforms](Platforms). |
| `Web__Enabled` | | Serve the controller's own web UI — see below. Off by default. |
| `Web__Port` | | Port the UI listens on inside the container. Default `8080`; must match the published port. |
| `Web__RequireAuthentication` | | Gate every page behind a login. Default **true**. |
| `Web__PasswordHash` | | Hash of the single shared UI password — see below. Required whenever `RequireAuthentication` is true. |
| `HomeAssistant__Enabled` | | Publish to Home Assistant over MQTT discovery — see [MQTT](MQTT). Off by default. |
| `HomeAssistant__BrokerHost` | | MQTT broker hostname — the compose service name, not `localhost` |
| `HomeAssistant__Username`<br>`HomeAssistant__Password` | | Broker credentials; must match the broker's password file. Only needed if `HomeAssistant__Enabled` is true. |
| `Solcast__ApiKey`<br>`Solcast__ResourceId` | | Optional — needed only for the `Forecasted` mode. See [Solcast](Solcast). |
| `ChargeControl__DryRun` | **Writes** | Simulate charger writes instead of performing them |
| `BatteryHold__Enabled`<br>`BatteryHold__DryRun` | **Writes** | Off and dry-run by default. Verify registers first. |

Home Assistant and the web UI are independent — run either, both, or neither. See
[Full stack](Full-Stack) for which deploy script (`deploy.sh` vs. `deploy-controller-only.sh`) and
`.env` setting (`COMPOSE_FILE`) decide which containers actually start; the
`Web__*`/`HomeAssistant__*` variables above only control what the *controller itself* does once it's
running.

## The self-hosted web UI

`Web__Enabled=true` serves a dashboard, every control Home Assistant has, charging-session history
and the forecast plan, straight from the controller — no broker and no Home Assistant required. It's
gated behind a single shared password by default (`Web__RequireAuthentication`, true unless you
deliberately turn it off for a trusted LAN): the host **refuses to start** if that's true and no hash
is configured, rather than silently serving an unprotected UI.

Generate the hash with the image itself — no configuration or listening socket involved, it just
prints the hash and exits:

```bash
docker run --rm ghcr.io/mpospisil/solax-controller:latest hash-password '<your password>'
```

Put the result in `Web__PasswordHash` (`.env`'s `WEB_PASSWORD_HASH` in the compose deployment) —
never in `appsettings.json`, same as any other secret here.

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
