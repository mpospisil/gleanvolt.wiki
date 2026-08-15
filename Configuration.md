# Configuration

Settings live in `appsettings.json` — `src/Solax.Worker/appsettings.json` in a clone, `/app/appsettings.json`
inside the image — and **any of them can be overridden by an environment variable** without editing
the file or rebuilding.

Running from source, editing the file is the simplest thing and the table below reads as
`Solax:Inverter:Host`. Running a container, you cannot edit it, so the same settings arrive as the
`__` variables shown. Both forms mean the same setting; the environment wins where both are present.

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
| `Web__Enabled` | | Serve the controller's own web UI — see below. **Off** in `appsettings.json`, **on** in `appsettings.Development.json`. |
| `Web__Port` | | Port the UI listens on. Default `8080`; in a container it must match the published port. |
| `Web__RequireAuthentication` | | Gate every page behind a login. Default **true** — and **false** under Development. |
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

`Web:Enabled` serves a dashboard, every control Home Assistant has, charging-session history and the
forecast plan, straight from the controller — no broker and no Home Assistant required. Disabled
means *nothing is listening*: the process binds no socket at all, rather than serving an empty site.

**The default depends on the environment, deliberately.** Two files, two answers:

| | `Web:Enabled` | `Web:RequireAuthentication` | Applies to |
|---|---|---|---|
| `appsettings.json` | `false` | `true` | Containers and anything else running as Production |
| `appsettings.Development.json` | `true` | `false` | `dotnet run` and the VS Code debugger |

So a clone serves the UI on `localhost:8080` with no login and no configuration — that is the
[Get started](Get-Started) experience — while the published image starts headless until you turn the
UI on yourself. The convenience is scoped to a developer machine instead of being shipped to every
deployment.

With `RequireAuthentication` true, every page redirects an anonymous visitor to a login form checked
against `Web__PasswordHash`: one shared password for the whole UI, no per-user accounts. If it is
true and no hash is configured, the host **refuses to start** rather than silently serving an
unprotected UI — so enabling the UI in a container means setting *both* `Web__Enabled=true` and
either a hash or `Web__RequireAuthentication=false`.

In the compose deployment these arrive from `.env` under their own names —
`WEB_ENABLED`, `WEB_PORT`, `WEB_REQUIRE_AUTHENTICATION`, `WEB_PASSWORD_HASH` — plus `COMPOSE_FILE`,
which is what actually publishes the port. See [Full stack](Full-Stack).

Generate the hash with the app itself — no configuration or listening socket involved, it just prints
the hash and exits:

```bash
# from a clone
dotnet run --project src/Solax.Worker -- hash-password '<your password>'

# or with the image
docker run --rm ghcr.io/mpospisil/solax-controller:latest hash-password '<your password>'
```

Put the result in `Web__PasswordHash` (`.env`'s `WEB_PASSWORD_HASH` in the compose deployment) —
never in `appsettings.json`, same as any other secret here.

## The two directories it writes to

Both are relative to the app root — the worker's output directory when you run from source,
`/app` inside the image, where they should be bind-mounted so they outlive the container.

| Path | Contents | If you skip the mount |
|---|---|---|
| `data/` → `/app/data` | Charging-session SQLite database | Session history is lost on the next `docker rm`. This is the one thing that cannot be regenerated. |
| `logs/` → `/app/logs` | Rolling log files | Logs vanish with the container |

> [!WARNING]
> **Silent failure if you get the ownership wrong.** If the host directory is not writable by uid
> **1654**, the log sink fails *silently* — the container runs, `docker logs` looks healthy, and the
> log files simply never appear. The session store logs one error and then records nothing for the
> entire run. Always `chown` both directories.

---

Previous: [Get started](Get-Started) · Next: [Docker](Docker)
