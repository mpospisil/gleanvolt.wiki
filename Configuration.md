# Configuration

**Most installations never edit a file.** The web UI's setup wizard and its **Settings** page set
everything a site needs: the devices, the location, the battery, the car, the tariff, the Solcast and
OpenWeatherMap keys, the Home Assistant (MQTT) link and the HTTP API. See [Get started](Get-Started).
This page is for everything else: setting up without a browser, configuring an installation ahead of
time, and the settings that have no form.

## Where a setting comes from

In order, each layer overriding the one before:

1. `appsettings.json`: `src/Gleanvolt.Worker/appsettings.json` in a clone, `/app/appsettings.json`
   inside the image. Defaults only; don't put your site here.
2. **The environment**, including `.env` (Docker, `dotnet run`) and `/etc/gleanvolt/gleanvolt.env`
   (the .deb).
3. **What was saved in the web UI or by the command line**: `data/pv-system.json` for plain settings,
   and the secret store in `data/` for passwords and keys. A saved value wins over the environment, and
   each form on Settings says where its value came from. **Revert** (or **Remove**, for a key) hands
   back to the environment.

So a value set in `.env` that the UI has since overridden shows as overridden on Settings, and the
startup log names every key `pv-system.json` overrode. Most settings saved on Settings apply at the
next restart; the page says when one is waiting for it.

## How overrides map

The app uses the ASP.NET Core convention: a double underscore `__` replaces the `:` between
configuration sections.

```
appsettings.json           environment variable
──────────────────────────────────────────────────────
Pv:Inverter:Host       →   Pv__Inverter__Host
HomeAssistant:Password →   HomeAssistant__Password
Web:PasswordHash       →   Web__PasswordHash
Controller:TimeZone    →   Controller__TimeZone
```

## Settings you will actually set

Until every **Required** setting is in place, Gleanvolt starts in [setup mode](#setup-mode). All of
them are in the setup wizard.

| Variable | | Meaning |
|---|---|---|
| *(the web UI password)* | **Required** | Set on the web UI's first page, or with `set-password`. See [The web UI password](#the-web-ui-password). |
| `Pv__Inverter__Host` | **Required** | Inverter IP address on the LAN |
| `Pv__Chargers__0__Host` | **Required** | EV charger IP address |
| `Pv__Latitude`<br>`Pv__Longitude` | **Required** | The site's location |
| `TZ` | *Linux* | Local timezone, IANA id, e.g. `Europe/Prague` |
| `Controller__TimeZone` | **Windows** | Windows zone id. Required where the host's own zone can't be trusted: on Windows, which ignores `TZ`, or on a host that reports plain UTC. Leave empty on Linux; see [Platforms](Platforms). |
| `Web__Enabled` | | Serve the controller's own web UI — see below. **On by default**; set `false` to bind no socket at all. |
| `Web__Port` | | Port the UI listens on. Default `8090`; in a container it must match the published port. |
| `Web__PasswordHash` | | *Advanced.* The UI password's hash, set ahead of time so no setup page is shown. Normally the password is set in the UI. See below. |
| `Web__RequireAuthentication` | | *Advanced.* Leave unset. `false` serves the UI with no login; see below. |
| `HomeAssistant__Enabled` | | Publish to Home Assistant over MQTT discovery. Off by default; also on Settings → Home Assistant (MQTT). See [MQTT](MQTT). |
| `HomeAssistant__BrokerHost` | | MQTT broker hostname — the compose service name, not `localhost` |
| `HomeAssistant__Username`<br>`HomeAssistant__Password` | | Broker credentials; must match the broker's password file. Only needed if `HomeAssistant__Enabled` is true. |
| `Solcast__ApiKey`<br>`Solcast__ResourceId` | | Optional — needed only for the `Forecasted` mode, and can be entered on Settings → Solar forecast instead. See [Solcast](Solcast). |
| `Weather__ApiKey` | | Optional, and can be entered on Settings → Weather instead — records the weather each charging session ran in. Nothing in charge control reads it. The site's coordinates come from `Pv__Latitude` / `Pv__Longitude`. See [Weather](Weather). |
| `Ev__Vehicles__0__BatteryCapacityKWh` | | Optional — the car's **usable** pack. Without it, no target can be asked for as a percentage. See [The car](#the-car) below. |
| `Ev__Vehicles__0__Phases` | | Optional, and the one worth getting right — see the warning under [The car](#the-car). |
| `ChargeControl__DryRun` | **Writes** | Simulate charger writes instead of performing them |
| `BatteryHold__Enabled`<br>`BatteryHold__DryRun` | **Writes** | Off and dry-run by default. Verify registers first. |

> [!WARNING]
> **Keys that have moved make the controller refuse to start**, naming the replacement, rather than
> being quietly ignored. If you are upgrading from an older release, the ones that moved are
> `Solax__Inverter__*` → `Pv__Inverter__*`, `Solax__EvCharger__*` → `Pv__Chargers__0__*`,
> `Weather__Latitude` / `Weather__Longitude` → `Pv__Latitude` / `Pv__Longitude`, and
> `Vehicle__BatteryCapacityKWh` / `Vehicle__ChargeEfficiency` / `Vehicle__Topic` → the `Ev` section
> below. Refusing beats ignoring: a value your file says is set and the controller has stopped reading
> is invisible.
>
> If you deploy with `deploy/deploy.sh`, the compose file handles all of this and your `.env` needs no
> edit — the variable names there are unchanged.

## The car

**What the car *is*, as distinct from the feed that reports on it.** All optional; describe none of it
and every charging limit is the installation's, exactly as before this section existed.

| Variable | Meaning |
|---|---|
| `Ev__Vehicles__0__Id`<br>`Ev__Vehicles__0__Name` | Identity. The id is a slug; the name is what you see. |
| `Ev__Vehicles__0__Make`<br>`Ev__Vehicles__0__Model` | Reported, never acted on. |
| `Ev__Vehicles__0__BatteryCapacityKWh` | The **usable** pack, not the brochure's gross figure — an ID.4 Pro is 77 usable of 82. Without it, no target can be asked for as a percentage. |
| `Ev__Vehicles__0__ChargeEfficiency` | Charger meter → cells, default `0.9`. Not the home battery's figure. |
| `Ev__Vehicles__0__Phases` | How many phases **the car** can use. |
| `Ev__Vehicles__0__MinChargingCurrentAmps` | The lowest current it will actually start on. |
| `Ev__Vehicles__0__MaxChargingCurrentAmps` | Its on-board charger's ceiling. |
| `Ev__Vehicles__0__Telemetry__Topic` | Where its readings arrive — see [MQTT](MQTT). |

> [!WARNING]
> **`Phases` is the one that goes wrong quietly.** Every watts-to-amps conversion in the controller
> runs through a phase count, and without this it uses the *wallbox's*. If your car charges
> single-phase behind a three-phase wallbox and you do not say so, every power figure the controller
> reasons with is overstated threefold: a fast charge scheduled for a departure starts hours late, and
> the forecast plan budgets energy the car can never take. Nothing looks broken — the numbers are
> simply wrong.

**The controller always works to the narrower of the two.** The effective minimum is the higher of the
car's and the charger's; the effective maximum is the lower; the effective phase count is the smaller.
A car can only ever *lower* a limit — an installation limited to 16 A stays limited to 16 A behind a
car that would take 32, because that is the site's supply and the wiring in the wall. All three
columns are shown on the `/pv-system` page, so "why is my 32 A car charging at 16?" is answerable in a
browser.

A car whose minimum is above the installation's maximum could never charge, and every symptom of that
is silence — so it is refused at startup naming both keys.

Only one vehicle is supported. The list is a list so that a second one does not need a configuration
change the day it can be driven.

### Reading the car: an ID.4 or a Škoda

Which live source reads the car is chosen by its own section in `.env`, **never by `Make`**. One
installation has one car, so the two live sources below are alternatives — enabling both stops startup
with a sentence naming both. The EU Data Act portal (`VW_ENABLED`, `VW_BRAND`) may run beside either.

A Volkswagen, read from volkswagen.de while it charges (a one-time code under **Car → Account** signs in):

```bash
Ev__Vehicles__0__Id=id4
Ev__Vehicles__0__Make=Volkswagen
Ev__Vehicles__0__BatteryCapacityKWh=77
VW_WEBSITE_ENABLED=true
VW_WEBSITE_USERNAME=you@example.com
VW_WEBSITE_PASSWORD=...
VW_WEBSITE_VIN=WVGZZZ...
```

A Škoda, read from the MyŠkoda Public API every 15 minutes, every 5 while charging:

```bash
Ev__Vehicles__0__Id=enyaq
Ev__Vehicles__0__Make=Škoda
Ev__Vehicles__0__BatteryCapacityKWh=77
SKODA_ENABLED=true
SKODA_VIN=TMB...
```

There is **no key in `.env`** for the Škoda. Create an API key for the car in the MySkoda app and paste
it under **Account** on the web UI's **Car** page: it is checked with Škoda once, kept in
`data/skoda-api-key.json` (owner-only — treat it as a password, since the same key can start and stop
charging), and used without a restart. Keys expire; the dashboard warns a week ahead, and renewing is
pasting a new key on the same page. The Škoda feed is built from Škoda's published spec and has not
yet been verified on a car.

Home Assistant and the web UI are independent — run either, both, or neither. See
[Deployment](Deployment) for which deploy script (`deploy.sh` vs. `deploy-controller-only.sh`)
decides which containers actually start; the `Web__*`/`HomeAssistant__*` variables above only control
what the *controller itself* does once it's running.

## The self-hosted web UI

The controller serves a dashboard, every control Home Assistant has, charging-session history and the
forecast plan straight from itself — no broker and no Home Assistant required.

**It is on by default, everywhere.** A clone, the published image, the .deb and the compose stack all
serve it on port `8090` the moment they start. `Web__Enabled=false` turns it off, and *off* means
nothing is listening: the process binds no socket at all, rather than serving an empty site.

### The web UI password

**A login is always required.** An installation with no password serves only the page that sets one:
no dashboard, no controls, until a password exists. The UI shows what the household is doing and can
change how the charger is driven, so it is not left open to whoever reaches the port first. One shared
password gates the whole UI; there are no per-user accounts.

- **Set it** on that first page, or with [`set-password`](#setting-up-from-the-command-line).
- **Change it** on **Settings → Password**. It asks for the current one.
- **Forgot it?** The sign-in page's **Forgot your password?** takes either the **recovery key** shown
  when the password was set, or a one-time code that Gleanvolt writes on the machine it runs on: to its
  log and to `password-reset-code.txt` in the data directory. The browser never sees that code, so
  reading it proves you can reach the machine. Or run `set-password` there.

```bash
docker logs gleanvolt-controller 2>&1 | grep "reset code"     # Docker
sudo cat /var/lib/gleanvolt/password-reset-code.txt            # .deb
```

Every change or reset signs out every browser and issues a new recovery key.

**Setting it ahead of time**, for an installation that should never show a setup page, is
`Web__PasswordHash`. Generate the hash with the app itself; it prints it and exits:

```bash
# from a clone
dotnet run --project src/Gleanvolt.Worker -- hash-password '<your password>'

# or with the image
docker run --rm ghcr.io/mpospisil/gleanvolt:latest hash-password '<your password>'
```

Put the result in `Web__PasswordHash` (`.env`'s `WEB_PASSWORD_HASH` in the compose deployment), never
in `appsettings.json`. A password set this way has no recovery key until it is changed in the UI.

`Web__RequireAuthentication` is rarely worth setting:

| `RequireAuthentication` | `PasswordHash` | Result |
|---|---|---|
| unset (default) | not set | **only the setup page is served**, until a password is set there |
| unset (default) | set | login required, **the normal way to run it** |
| `true` | set | login required; identical to the row above |
| `true` | not set | **refuses to start**: nobody could ever sign in |
| `false` | either | UI served openly, no setup page; a warning is logged at every startup |

`false` is for an isolated network where you deliberately want the old open dashboard.

In the compose deployment these arrive from `.env` under their own names — `WEB_ENABLED`, `WEB_PORT`,
`WEB_PASSWORD_HASH`, `WEB_REQUIRE_AUTHENTICATION` — and none of them has to be present. The port is
published by `docker-compose.yml` itself; the `COMPOSE_FILE` line earlier releases required is
obsolete, and should be deleted from any `.env` that still carries it. See
[Deployment](Deployment).

## Setup mode

Until every [required setting](#settings-you-will-actually-set) is in place, Gleanvolt starts in
**setup mode** instead of stopping:

- The web UI runs; the controller does not. Nothing polls the inverter, drives the charger, records
  sessions or talks to MQTT or a car.
- The UI shows the password page, then the setup wizard. Settings and Health list what is still missing.
- The HTTP API answers every request with `503` and "Gleanvolt is not configured".
- The log starts with a `SETUP MODE` warning listing what is missing.

When nothing required is missing, **Start Gleanvolt** restarts it out of setup mode. Docker and the
.deb's service start it again by themselves; under `dotnet run`, start it again yourself.

With the web UI turned off (`Web__Enabled=false`) there is nothing to finish a setup in, so an
incomplete configuration stops Gleanvolt at startup instead, with the reason in the log and exit
code 78.

## Setting up from the command line

The same setup without a browser: for a headless install, a script, or a site described once in a
file. It saves through the same path as the wizard, with the same checks and to the same files. None of
these commands starts Gleanvolt; each saves for the next start and says to restart.

| Command | Does |
|---|---|
| `setup --file site.json` | Checks the file and applies it. Lists every problem and exits 1 if there is any. |
| `setup --validate site.json` | Checks the file only. Writes nothing. |
| `setup --print-schema` | Prints the JSON schema of what a setup file may hold. |
| `setup` | Asks for each setting in turn, as the wizard does. Passwords and keys are not echoed. |
| `set-password`, `reset-password` | Sets a new web UI password and prints a new recovery key. |
| `discover [--json]` | Searches the LAN for the inverter and the charger. Read-only. |

A setup file is shaped like `appsettings.json`, with only the keys the wizard sets:

```json
{
  "Pv": {
    "Latitude": 50.0755,
    "Longitude": 14.4378,
    "Inverter": { "Host": "192.168.1.10" },
    "Chargers": [ { "Host": "192.168.1.11" } ]
  },
  "Controller": { "TimeZone": "Europe/Prague" },
  "ChargeControl": { "Forecast": { "BatteryCapacityKWh": 9 } },
  "Web": { "Password": "at least 8 characters" },
  "Solcast": { "ApiKey": "…", "ResourceId": "…" }
}
```

Anything else is refused by name. **Secrets may be in the file**: the password is saved as a hash and
the keys go to the secret store. Because of that, a file every user on the machine can read is refused
until it is private (`chmod 600`), and afterwards the command reminds you that the file still holds
them.

Where to run it:

| Install | Command |
|---|---|
| A clone | `dotnet run --project src/Gleanvolt.Worker -- setup --file site.json` |
| Docker, from `/opt/gleanvolt` with the file in `data/` | `docker compose run --rm --no-deps gleanvolt-controller setup --file /app/data/site.json`, then `docker compose restart gleanvolt-controller` |
| The .deb | `sudo -u gleanvolt /opt/gleanvolt/Gleanvolt.Worker setup --file /var/lib/gleanvolt/site.json`, then `sudo systemctl restart gleanvolt` |

The .deb's command must run as the `gleanvolt` user, since the service could not read files written by
anyone else, and it reads the service's own environment so it writes where the service looks. On
Windows, run it as the user Gleanvolt runs as: secrets are sealed to that user.

## The two directories it writes to

The data directory holds secrets that work like passwords, so back it up the way you would a password
file. Both are relative to the app root — the worker's output directory when you run from source,
`/app` inside the image, where they should be bind-mounted so they outlive the container.

| Path | Contents | If you skip the mount |
|---|---|---|
| `data/` → `/app/data` | The charging-session and energy databases, what was saved on Settings or by the wizard (`pv-system.json`), and the secret store: API keys, the MQTT password, a vehicle sign-in | Session history and the whole setup are lost on the next `docker rm`. |
| `logs/` → `/app/logs` | Rolling log files | Logs vanish with the container |

> [!WARNING]
> **Silent failure if you get the ownership wrong.** If the host directory is not writable by uid
> **1654**, the log sink fails *silently* — the container runs, `docker logs` looks healthy, and the
> log files simply never appear. The session store logs one error and then records nothing for the
> entire run. Always `chown` both directories.

---

Previous: [Get started](Get-Started) · Next: [Docker](Docker)
