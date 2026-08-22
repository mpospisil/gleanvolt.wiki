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
| `Web__Enabled` | | Serve the controller's own web UI — see below. **On by default**; set `false` to bind no socket at all. |
| `Web__Port` | | Port the UI listens on. Default `8090`; in a container it must match the published port. |
| `Web__PasswordHash` | | *Advanced.* Hash of the single shared UI password. Unset by default, which means **no login** — setting it is what turns the login on. See below. |
| `Web__RequireAuthentication` | | *Advanced.* Overrides the line above in either direction; leave unset. See below. |
| `HomeAssistant__Enabled` | | Publish to Home Assistant over MQTT discovery — see [MQTT](MQTT). Off by default. |
| `HomeAssistant__BrokerHost` | | MQTT broker hostname — the compose service name, not `localhost` |
| `HomeAssistant__Username`<br>`HomeAssistant__Password` | | Broker credentials; must match the broker's password file. Only needed if `HomeAssistant__Enabled` is true. |
| `Solcast__ApiKey`<br>`Solcast__ResourceId` | | Optional — needed only for the `Forecasted` mode. See [Solcast](Solcast). |
| `Weather__ApiKey`<br>`Weather__Latitude`<br>`Weather__Longitude` | | Optional — records the weather each charging session ran in. Nothing in charge control reads it. See [Weather](Weather). |
| `ChargeControl__DryRun` | **Writes** | Simulate charger writes instead of performing them |
| `BatteryHold__Enabled`<br>`BatteryHold__DryRun` | **Writes** | Off and dry-run by default. Verify registers first. |

Home Assistant and the web UI are independent — run either, both, or neither. See
[Deployment](Deployment) for which deploy script (`deploy.sh` vs. `deploy-controller-only.sh`)
decides which containers actually start; the `Web__*`/`HomeAssistant__*` variables above only control
what the *controller itself* does once it's running.

## The self-hosted web UI

The controller serves a dashboard, every control Home Assistant has, charging-session history and the
forecast plan straight from itself — no broker and no Home Assistant required.

**It is on by default, everywhere, and needs no configuration.** A clone, the published image and the
compose stack all serve it on port `8090` the moment they start; there is no environment-dependent
default and nothing to enable. `Web__Enabled=false` turns it off, and *off* means nothing is
listening: the process binds no socket at all, rather than serving an empty site.

This is the opposite of the Home Assistant integration, and for a concrete reason — the UI needs no
broker, no credentials and no onboarding to be useful, so there is nothing an operator could
usefully decide by being asked first.

### The password is optional

**There is no login out of the box.** Anyone who can reach port 8090 gets the dashboard and every
control on it. That suits a household LAN and is what makes "no configuration" true; it does not suit
a network with guests on it, or a port that is reachable from outside.

Turning the login on is **one setting** — configure `Web__PasswordHash` and every page starts
redirecting anonymous visitors to a login form. One shared password gates the whole UI; there are no
per-user accounts. There is no second switch to remember, so a configured password cannot end up
unenforced.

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

`Web__RequireAuthentication` overrides that inference and is rarely worth setting:

| `RequireAuthentication` | `PasswordHash` | Result |
|---|---|---|
| unset (default) | not set | UI served openly; a warning is logged at every startup |
| unset (default) | set | login required — **the normal way to protect the UI** |
| `true` | set | login required; identical to the row above |
| `true` | not set | **refuses to start** — nobody could ever sign in |
| `false` | either | UI served openly even with a password configured; warning logged |

The single refusal is the combination that cannot be honoured: a login demanded with nothing to check
it against would leave the UI permanently unreachable, so the host stops and says so instead of
looking like a broken page.

In the compose deployment these arrive from `.env` under their own names — `WEB_ENABLED`, `WEB_PORT`,
`WEB_PASSWORD_HASH`, `WEB_REQUIRE_AUTHENTICATION` — and none of them has to be present. The port is
published by `docker-compose.yml` itself; the `COMPOSE_FILE` line earlier releases required is
obsolete, and should be deleted from any `.env` that still carries it. See
[Deployment](Deployment).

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
