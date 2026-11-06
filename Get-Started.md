# Get started

The default way in: **clone the repository, build it, run it, and finish the setup in the browser.**
No Docker, no MQTT broker, no Home Assistant, no Solcast account. Each of those is a separate opt-in,
and none is needed to get live data out of your own hardware.

What these steps give you is a process that polls the inverter and the EV charger over Modbus TCP,
logs what it sees, and serves its own web UI on `http://localhost:8090`: dashboard, controls,
charging-session history and the forecast plan.

> [!TIP]
> **Not building it yourself?** On Debian, Ubuntu or Raspberry Pi OS (64-bit) one command installs
> Gleanvolt as a service, with no .NET and no Docker:
> `curl -fsSL https://github.com/mpospisil/gleanvolt/releases/latest/download/install.sh | sudo sh`.
> Then open `http://<that machine>:8090` and continue at [step 4](#4-finish-the-setup-in-the-browser).
> Details are in [packaging/linux/README.md](https://github.com/mpospisil/gleanvolt/blob/main/packaging/linux/README.md).
> For a container, see [Docker](Docker).

> [!NOTE]
> **A first run writes nothing to your hardware.** Until the setup is finished, Gleanvolt does not
> even poll. After that it always boots with the charge mode `Off` and the battery hold off, and
> `BatteryHold:Enabled` ships `false`. It only reads until you deliberately change that.

## 1. Check the prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download): `dotnet --version` should print `10.*`
- [Git](https://git-scm.com/)
- Network reachability from this machine to both devices, **with Modbus TCP enabled on them**

Check the last one first if you know the addresses. Gleanvolt cannot poll what it cannot reach, and an
unreachable device looks identical to a wrong register map.

```bash
nc -vz 192.168.2.10 502   # inverter
nc -vz 192.168.2.6  502   # EV charger
```

Substitute your own addresses. If these fail, fix that before going further: Modbus TCP is off by
default on some SolaX firmware and has to be enabled on the device itself. Don't know the addresses?
The setup wizard searches for the devices in step 4.

## 2. Clone and build

```bash
git clone https://github.com/mpospisil/gleanvolt.git
cd gleanvolt

dotnet build Gleanvolt.slnx
dotnet test  Gleanvolt.slnx   # optional: exercises the control logic without hardware
```

The tests mock the hardware boundary, so they pass whether or not your devices are reachable. A green
run means the decision logic is sound on your machine; it says nothing about your register map.

## 3. Run it

```bash
dotnet run --project src/Gleanvolt.Worker
```

The first log line names the running build. `0.0.0-dev` with no commit hash is expected for a local
build; only CI-published builds carry a real version.

A fresh clone has none of the required settings, so the next lines are a `SETUP MODE` warning listing
what is missing. In setup mode the web UI runs but the controller does not: nothing polls the
inverter, drives the charger or records anything until the setup is finished.

## 4. Finish the setup in the browser

Open **<http://localhost:8090>**. No broker and no Home Assistant are involved; Gleanvolt serves this
itself.

1. **Set a password.** The web UI always requires a login, and until a password exists the only page
   it serves is the one that sets it. You are shown a **recovery key** once, in five groups of five
   characters. Keep it with the password: it is one of the two ways back in if you forget it.
2. **Go through the setup wizard** at `/wizard`. Every step saves as it goes, so a closed browser
   loses nothing:
   1. **Devices.** **Search** finds SolaX devices on this machine's subnet. Choose **Use as
      inverter** and **Use as charger** yourself; Gleanvolt never assigns the roles. Or type the
      addresses in.
   2. **Site.** Location and time zone (both required), the home battery, the array.
   3. **Forecast** (optional). The [Solcast](Solcast) account.
   4. **Car** (optional). The car's battery and limits, and the account its state of charge comes from.
   5. **Extras** (optional). The tariff, the [OpenWeatherMap](Weather) key, the Home Assistant
      ([MQTT](MQTT)) link and the HTTP API with its keys.
   6. **Finish.** What is still missing, and **Start Gleanvolt**.
3. **Start it.** Under Docker or the .deb, **Start Gleanvolt** restarts it by itself. Under
   `dotnet run` nothing restarts it, so the page asks you to: stop it with `Ctrl+C` and run step 3's
   command again.

Optional steps can be skipped and done later on **Settings**, which has the same forms. Within one poll
interval of the restart the log shows live figures: PV generation, battery SOC, grid power, charger
status.

> [!WARNING]
> **Check which address is which.** Both devices answer on port 502, so a swapped pair connects fine.
> It shows only once running: the SOC freezes at some constant, solar and grid sit at 0, and the
> charger reads "Unknown". The wizard warns when you give a device the role it did not claim. The
> charger serves its own web page, which mentions `chargeweb`: `curl -s http://<address>/ | head -20`.

### No browser? Use the command line

The same setup runs from a shell, saving the same settings with the same checks:

```bash
dotnet run --project src/Gleanvolt.Worker -- setup                    # asks for each setting
dotnet run --project src/Gleanvolt.Worker -- setup --file site.json   # or applies a file
```

`setup --print-schema` describes the file, and `discover` searches for the devices. See
[Configuration](Configuration#setting-up-from-the-command-line).

### Or configure it ahead of time

Every setting can also come from `appsettings.json` or the environment, with `:` written as `__`, so an
installation can start already configured, with no wizard at all:

```bash
export Pv__Inverter__Host=192.168.2.10
export Pv__Chargers__0__Host=192.168.2.6
export Pv__Latitude=50.08
export Pv__Longitude=14.44
```

On **Windows** also set `Controller__TimeZone` to a Windows zone id (`Central Europe Standard Time`),
because .NET there ignores `TZ`. On Linux and macOS leave it empty and the OS zone is used. See
[Platforms](Platforms) and [Configuration](Configuration).

## 5. Stopping it

`Ctrl+C` is fine, or use **Stop service** on the UI's Health page, which runs the same graceful
shutdown and is the only way to stop it once it is running unattended. Either way the last line of the
log says the run ended on purpose; see [Deployment](Deployment#stopping-and-starting-the-controller)
for what that buys you and why killing the process instead is worth avoiding.

## 6. Read the telemetry before enabling anything that writes

Leave the charge mode on `Off` until the numbers match what your inverter's own display and the SolaX
app say. Register addresses vary between SolaX generations and firmware revisions, and this is the
step that catches a wrong map while nothing can act on it. Only then turn on the features that write:
`ChargeControl` (the charger) and `BatteryHold` (the inverter, dry-run by default).

## Where to go from here

Each of these is independent, and none is required for the above.

| Next step | What it adds | Where |
|---|---|---|
| Solcast API key | The forecast-driven `Forecasted` charge mode | [Solcast](Solcast) |
| OpenWeatherMap key | The weather recorded with each charging session | [Weather](Weather) |
| Run it in Docker | Unattended operation with no SDK on the target machine | [Docker](Docker) |
| Raspberry Pi or Windows host | The per-platform things that actually break setups | [Platforms](Platforms) |
| MQTT broker + Home Assistant | A second control surface beside the web UI | [Deployment](Deployment) · [MQTT](MQTT) |

---

Next: [Configuration](Configuration)
