# Gleanvolt

A standalone background service that manages a hybrid inverter (**SolaX** or **Huawei SUN2000**) and an
EV charger (**SolaX**, **Huawei SCharger** or **go-e**) entirely over your local network — no cloud account, no vendor API, no
telemetry leaving the LAN.

| | |
|---|---|
| **Runtime** | .NET 10 Worker Service |
| **Protocol** | Modbus TCP, local only |
| **Platforms** | `linux/amd64`, `linux/arm64`, Windows Nano Server `ltsc2022` |
| **Images** | `ghcr.io/mpospisil/gleanvolt` |
| **Linux package** | `.deb` for Debian, Ubuntu and Raspberry Pi OS (64-bit), amd64 and arm64 |

## What it is

The controller polls your inverter and charger directly over **Modbus TCP** on the local network,
then applies decision logic to route surplus household energy into the car and the home battery.
Because nothing round-trips through a vendor cloud, control keeps working during an internet outage
and the decision cycle runs at LAN speed rather than cloud latency.

The simplest way to run it is the one-command Linux install, or to clone the repository and
`dotnet run`. Then open the web UI, set a password and let the setup wizard find your devices. That
alone gives you live telemetry and the controller's own web UI, with no broker, no Home Assistant and
no Docker involved. See [Get started](Get-Started).

For unattended operation it runs as a long-lived process; the reference installation is Docker
containers on a Raspberry Pi — the controller (with its own web UI) alone on a 1 GB board, or
alongside Home Assistant and an MQTT broker where there is 2 GB or more. Both control surfaces are
first-class; run either, both, or neither. See [Deployment](Deployment) for the two workflows and
which your hardware fits.

## Capabilities

- **Real-time polling** of PV generation, battery state of charge, grid import/export and charger status.
- **Surplus-aware EV charging** — ramps charge current up and down to track available household surplus.
- **Battery discharge hold** — stops the home battery serving house load, so the car charges from PV and grid while the battery still absorbs surplus.
- **Fast charge without the battery** — a "I leave in an hour" mode that pulls maximum current from PV and grid, holds the battery out of it, and returns to `Off` by itself when the car is full. You can also say **how much** — an amount in kWh, or a battery target like 80% — and it stops there instead. And **when you leave**: given a departure it waits, starting as late as it can and still finish, so a car charged above 80% sits at that state of charge for minutes rather than all night. It still charges flat out; only the start moves.
- **Targeted charging** — "15 kWh in the car by 17:00, and use as little grid as you can". The car is paced across the whole window at the rate the deadline needs, taking every watt of sun above that rate for free, because the charger can only use the sun that shines *while it runs*. On a forecast the sun can cover, a target set at 02:00 buys nothing overnight and starts when the surplus first clears the charger's minimum. It returns itself to `Off` once the energy is delivered.
- **Solar forecasting** via a cached [Solcast](Solcast) forecast, logged against actual generation.
- **The weather each session ran in** — optional, via [OpenWeatherMap](Weather): the conditions at each end of a session and the day's daylight window, so a finished session can be read against the day it happened on rather than only against the forecast.
- **Self-hosted web UI** — a dashboard served by the controller itself on `:8090`, on by default and needing no configuration: live telemetry, every control, charging-session history, the energy history, the solar forecast for today and tomorrow, and the forecast plan, no Home Assistant or broker required. A first run opens on a setup wizard that finds the devices on your network; everything it sets can be changed later on the Settings page. Login is required, with a recovery key for a forgotten password. See [Get started](Get-Started).
- **Home Assistant integration** over [MQTT](MQTT) discovery, with runtime mode control and full telemetry.
- **Charging session history** — every controlled session recorded to local SQLite: when it ran, which strategy drove it, and how much energy came from solar, grid and battery.
- **A graceful stop from either surface** — stopping the service from the web UI or Home Assistant releases the charger, closes the open session and flushes the store, none of which happens if the process is killed. It then stays stopped until you start it again, while a reboot or power cut still brings it straight back. See [Deployment](Deployment#stopping-and-starting-the-controller).

## Hardware targets

| Device | Reference installation |
|---|---|
| Hybrid inverter | SolaX X3-HYB-G4 PRO |
| EV charger | SolaX X1/X3-HAC |
| Home battery | SolaX T-BAT H 2.5 + BMS, through the inverter |

### Supported inverters

<!-- include: docs/SUPPORTED_INVERTERS.md -->
Hybrid inverters Gleanvolt can drive, by manufacturer. Each model links to its manufacturer's page;
discontinued models go to the manufacturer's home page. The tiers are explained in
[Supported PV systems](https://github.com/mpospisil/gleanvolt/blob/main/docs/SUPPORTED_PV_SYSTEMS.md#at-a-glance),
and [`gleanvolt-discover`](https://github.com/mpospisil/gleanvolt/blob/main/README.md#finding-your-devices)
names a device by the serial prefix or model name given here.

### SolaX

Driver `solax`, over Modbus TCP.

| Model | Family | Serial prefix | Tier | Battery hold | Caveats |
|---|---|---|---|---|---|
| [**X3-HYB-G4 PRO**](https://www.solaxpower.com/our-products/x3-hyb-g4-pro.html) | GEN6 hybrid | `10K` | **Verified** | **Verified** 2026-07-27 — see [DECISIONS.md](https://github.com/mpospisil/gleanvolt/blob/main/docs/DECISIONS.md) | — |
| [**X3-Hybrid G4**](https://www.solaxpower.com/our-products/x3-hybrid-g4.html) | GEN4 hybrid | `H34` | Expected | Supported upstream | — |
| [**X1-Hybrid G4**](https://www.solaxpower.com/our-products/x1-hybrid-g4.html) | GEN4 hybrid | `H43`, `H44`, `H450`, `H460`, `H475` | Expected | Supported upstream | [3](#3-x1-models-and-the-block-read) |
| [**X1-IES**](https://www.solaxpower.com/our-products/x1-ies.html) | GEN5 hybrid | `H53`, `H55`, `H56`, `H58` | Expected | Supported upstream | [1](#1-only-pv-strings-1-and-2-are-read) on 5–8 kW |
| [**X3-IES**](https://www.solaxpower.com/our-products/x3-ies.html) | GEN5 hybrid | `H35…`, `P35…` | Expected | Supported upstream | — |
| [**X3-Ultra**](https://www.solaxpower.com/our-products/x3-ultra.html) | GEN5 hybrid | `H3B…` | Expected | Supported upstream | [1](#1-only-pv-strings-1-and-2-are-read) on some sizes, [2](#2-only-battery-1-is-read) |
| [**X3-Aelio**](https://www.solaxpower.com/our-products/x3-aelio-hybrid-inverter.html) | GEN5 hybrid (commercial) | `8021` | Expected | Supported upstream | [1](#1-only-pv-strings-1-and-2-are-read) |
| [**X1-VAST**](https://www.solaxpower.com/our-products/x1-vast.html) | GEN6 hybrid | `10M` | Expected | **Untested anywhere** | [1](#1-only-pv-strings-1-and-2-are-read), [3](#3-x1-models-and-the-block-read) |
| [**X1-Hybrid G2**](https://www.solaxpower.com/) (SK-TL, SK-SU) | GEN2 hybrid | `L30`, `U30`, `L37`, `U37`, `L50`, `U50` | Readings and charging only | None | — |
| [**X1-Hybrid G3**](https://www.solaxpower.com/) | GEN3 hybrid | `H1E`, `H1I`, `HCC`, `HUE`, `XRE` | Readings and charging only | None | — |
| [**X3-Hybrid G3**](https://www.solaxpower.com/) | GEN3 hybrid | `H3DE`, `H3E`, `H3LE`, `H3PE`, `H3UE` | Readings and charging only | None | — |

The battery hold on the X3-HYB-G4 PRO is Gleanvolt's own evidence, not upstream's. The upstream
integration classes the G4 PRO as GEN6 and does not enable `0x7C` for it, citing incomplete documentation
for that generation; its newer "mode 8" control was reported to have no effect on a G4 PRO
([discussion #1776](https://github.com/wills106/homeassistant-solax-modbus/discussions/1776)). A
different firmware revision may behave differently.

The Modbus Power Control block at `0x7C` exists from GEN4 on. Leave `BatteryHold:Enabled` off on the G2
and G3 hybrids: there is nothing at that address for the hold to write to.

Not supported:

- **AC-coupled, RetroFit and FIT inverters** — X1-AC G3 (`XAC`), X3-RetroFit G3 (`F3D`, `F3E`),
  X1-RetroFit G4 (`F43`, `F450`, `F460`, `F475`, `PRE`), X3-Fit G4 (`F34`), X1-FIT G3 (`PRI`). They have
  no DC PV input, so `0x0A`/`0x0B` read nothing: solar shows 0 and every house-load and surplus figure
  derived from it is wrong.
- **PV-only inverters** — X1-Boost, X1-Mini, X1-Air, X1-SMART-G2, X3-MIC / MIC PRO. A different map, and
  no battery.
- **Other SolaX lines with their own register maps** — X3-MEGA / FORTH G2, A1-Hybrid, J1-Hybrid,
  X1-Hybrid-LV, X1-Lite-LV.

Caveats:

#### 1. Only PV strings 1 and 2 are read

Gleanvolt reads PV power from `0x0A` and `0x0B`. On a model with three or more MPPT inputs, power on
input 3 and above is **missing from solar and from house load**. The larger X1-IES, some X3-Ultra sizes,
the X1-VAST and the X3-Aelio (5–6 inputs) all have them. Strings wired only to inputs 1 and 2 are
unaffected.

#### 2. Only battery 1 is read

On GEN5 and GEN6, `0x16` and `0x1C` belong to the first battery. A second battery — possible on the
X3-Ultra — is not counted.

#### 3. X1 models and the block read

The inverter is read in one request from `0x00` to `0x74`, because SolaX asks for at least a second
between Modbus instructions. The per-phase registers at `0x6C`–`0x74` exist only on three-phase (X3)
models, so a single-phase inverter might refuse the whole block. Untested. A single-phase site does not
need those registers — they serve only
[`UnmeteredGridPhase`](https://github.com/mpospisil/gleanvolt/blob/main/README.md#the-pv-system-the-pv-section),
which is a three-phase correction.

### Huawei

Driver `huawei` ([#316](https://github.com/mpospisil/gleanvolt/issues/316)), over Modbus TCP. How to
connect it, enable Modbus TCP and set up an EMMA:
**[Setting up a Huawei SUN2000](https://github.com/mpospisil/gleanvolt/blob/main/docs/HUAWEI_SETUP.md)**.
Huawei's product pages move by region, so the models link to Huawei's solar home page. There is no
serial prefix: discovery names these by the model name at register `30000`, which starts with `SUN2000`.

| Model | Family | Meter | Tier | Battery hold |
|---|---|---|---|---|
| [**SUN2000-…KTL-M1**](https://solar.huawei.com/) (3–10 kW) | Three-phase hybrid | DTSU666-H | Expected | **Untested** |
| [**SUN2000-…K-MAP0**](https://solar.huawei.com/) | Three-phase hybrid | DTSU666-H | Expected | **Untested** |
| [**SUN2000-…KTL-L1**](https://solar.huawei.com/) | Single-phase hybrid | DDSU666-H | Expected | **Untested** |
| [**SUN2000-…K-LC0**](https://solar.huawei.com/) | Single-phase hybrid | DDSU666-H | Expected | **Untested** |

The same models **behind an EMMA** energy manager are in the same tiers: set *Connected through* to EMMA
([#322](https://github.com/mpospisil/gleanvolt/issues/322)). Not supported: the larger SUN2000 models (M2
and up), the SmartLogger, the FusionSolar cloud API and direct RS485.

- **Nothing has run on a real device yet.** The readings come from Huawei's *Solar Inverter Modbus
  Interface Definitions* and evcc's `huawei-sun2000-hybrid.yaml` and `huawei-emma.yaml` (MIT). Which way
  the meter and the battery count is the documented sign, not one observed. The EMMA's grid sign is
  assumed to be the meter's. A tester's register snapshot settles all three
  ([#325](https://github.com/mpospisil/gleanvolt/issues/325)).
- **No output per phase**, so
  [`UnmeteredGridPhase`](https://github.com/mpospisil/gleanvolt/blob/main/README.md#the-pv-system-the-pv-section)
  is not available.
- **One Modbus client.** The SDongle serves very few clients, and the EMMA exactly one. Home Assistant's
  `huawei_solar` integration competes for it. See
  [the setup page](https://github.com/mpospisil/gleanvolt/blob/main/docs/HUAWEI_SETUP.md#2-only-one-client-at-a-time).
- **The battery hold is a lasting setting.** It writes the maximum discharging power (`47077`) as 0, and
  the original back to release ([#323](https://github.com/mpospisil/gleanvolt/issues/323)). Unlike
  SolaX's command it does not lapse, so:
  - the original is stored in `data/inverter-state.json` before 0 is written, and written back on
    release and when Gleanvolt stops normally;
  - after a crash or a power cut, the first poll finds the register at 0 with an original stored, and
    puts it back (or keeps the hold, if one is due);
  - a register that already reads 0 with nothing stored was set by someone else, and is left alone;
  - arming is spaced at least a minute after the last write, until it is known whether the setting wears
    out flash memory.

  If Gleanvolt is gone for good while a hold is on, set the maximum discharging power back in the
  FusionSolar app. Behind an EMMA, the EMMA's own AI energy optimisation must be off, with the EMMA in
  maximum self-consumption mode.

### Tigo

A SolaX inverter under Tigo's name: driver `solax`, over Modbus TCP.

| Model | Family | Serial prefix | Tier | Battery hold |
|---|---|---|---|---|
| [**TSI X3**](https://www.tigoenergy.com/ei-residential-solution-eu) | GEN4 hybrid | `H31` | Expected | Supported upstream |

### Qcells

A SolaX inverter under Qcells' name: driver `solax`, over Modbus TCP.

| Model | Family | Serial prefix | Tier | Battery hold |
|---|---|---|---|---|
| [**Q.VOLT HYB-G3-3P**](https://www.qcells.com/) | GEN4 hybrid (listed by upstream) | — | Expected | Supported upstream |

### Dražice (DZ Dražice)

Reviewed 2026-11-07 from [dzd.cz](https://www.dzd.cz/fotovoltaika-drazice/stridace). These are sold as
Dražice's own, but match SolaX models by their datasheets. Their tier is the SolaX model's **if** the unit
is the SolaX hardware with SolaX firmware; no statement from Dražice confirms it, and no unit has been run.
Before relying on a row, check that
[`gleanvolt-discover`](https://github.com/mpospisil/gleanvolt/blob/main/README.md#finding-your-devices)
names the device by a SolaX serial prefix. A unit it cannot name runs firmware this page knows nothing
about.

| Dražice model | Matches | Tier | Why we think so |
|---|---|---|---|
| [**IN.HYBRID COMPACT PRO**](https://www.dzd.cz/fotovoltaika-drazice/stridace/fotovoltaicky-stridac-in-hybrid-compact-pro) 5–15 kW | SolaX **X3-HYB-G4 PRO** | Verified on the SolaX unit, not on this one | Identical datasheet: 2 or 3 MPPT at 20 A, 110–950 V, 200 % PV oversizing, 110 % AC, 2× EPS for 10 s, 560×503×210 mm, 38 kg, two battery ports with a 2-in-1 cable, the same VPP list (OpenADR, IEEE 2030.5, FCAS, API) |
| [**IN.HYBRID COMPACT S**](https://www.dzd.cz/fotovoltaika-drazice/stridace/fotovoltaicky-stridac-in-hybrid-compact-s) 15–30 kW | SolaX **X3-Ultra** | Expected — caveats [1](#1-only-pv-strings-1-and-2-are-read), [2](#2-only-battery-1-is-read) | 15–30 kW including a 19.9K size, 36 A per MPPT, 696×526×240 mm, 47 kg, two battery ports |
| [**IN.HYBRID COMPACT M**](https://www.dzd.cz/fotovoltaika-drazice/stridace/fotovoltaicky-stridac-in-hybrid-compact-m) 50/60 kW | SolaX **X3-Aelio** | Expected — caveat [1](#1-only-pv-strings-1-and-2-are-read) | 50 and 60 kW, 6 MPPT at 40 A, two battery ports |
| **IN.HYBRID COMPACT** (earlier, `-D`/`-M` sizes) | SolaX **X3-Hybrid G4** | Expected | 5–15 kW three-phase hybrid with the same `-D`/`-M` variants as the G4 |
| **IN.ENTITY S/M/L, IN.COMPACT, IN.One** | — | Not supported | Grid-tied, no battery |

Dražice's datasheets list RS485 and a "Datapoint" interface but say nothing about Modbus TCP on the LAN
port. The 10-year warranty requires the inverter to be connected to the DZD cloud, which suggests
Dražice's own firmware or dongle. Whether Modbus TCP is open on these units is the open question.

### Other manufacturers

Not supported yet. GoodWe is planned.
<!-- end include -->

### Supported EV chargers

<!-- include: docs/SUPPORTED_CHARGERS.md -->
EV chargers Gleanvolt can drive, by manufacturer. Each model links to its manufacturer's page. The tiers
are explained in
[Supported PV systems](https://github.com/mpospisil/gleanvolt/blob/main/docs/SUPPORTED_PV_SYSTEMS.md#at-a-glance).
One charger is supported per installation. A tester's register snapshots
([issue #354](https://github.com/mpospisil/gleanvolt/issues/354)) move a row up a tier.

### SolaX

Driver `solax`, over Modbus TCP. The HAC models link to SolaX's Smart EV Charger G2 page, the EVC to its
Smart EV Charger page.

| Model | Family | Serial prefix | Tier | Notes |
|---|---|---|---|---|
| [**X1/X3-HAC**](https://www.solaxpower.com/our-products/smart-ev-charger-g2.html) | GEN2 (HAC) | `5` + model code + power code | **Verified** | The reference installation |
| [**X1-HAC, X3-HAC, X1-HAC-S, X3-HAC-S, A1-HAC, J1-HAC, C1-HAC, C3-HAC**](https://www.solaxpower.com/our-products/smart-ev-charger-g2.html) — 4.6, 7.2, 11 and 22 kW | GEN2 (HAC) | `5` + model code + power code | Expected | Same four registers as the reference |
| [**X1-EVC 7 kW, X3-EVC 11 kW, X3-EVC 22 kW**](https://www.solaxpower.com/our-products/smart-ev-charger.html) | GEN1 (EVC) | `C107`, `C311`, `C322` | Expected | Upstream enables all four registers. With firmware 7.0 or later upstream treats the unit as a HAC. Early units were reported with Modbus TCP port 502 closed and reachable only over RS485 at address 70 ([discussion #349](https://github.com/wills106/homeassistant-solax-modbus/discussions/349), 2023) |

Not supported:

- **A charger controlled through a SolaX Datahub.** Charge current is then `0x624`, which Gleanvolt does
  not write.
- **Several chargers in parallel mode.** The mode register is then `0x669`.
- **A charger linked to the inverter for SolaX's own Green/ECO modes** was reported to stop answering
  Modbus directly (same discussion). Gleanvolt needs the charger on its own Modbus TCP connection.

Caveats:

- **Gleanvolt writes two charger registers**: `0x628` every time the setpoint changes, and `0x60D` when a
  mode starts or stops. Run `ChargeControl:DryRun` first and compare the logged values with the charger.
- **Not yet confirmed: EEPROM.** SolaX warns that some holding-register writes are stored in EEPROM, which
  has a limited number of write cycles. The inverter's `0x7C` command is documented as not stored; for the
  charger's `0x628` and `0x60D` this project has no answer from SolaX's protocol document yet.
- **6–32 A, no phase switching.** On three phases the charger's 6 A floor is about 4.2 kW.
- **One Modbus client.** The charger drops a second Modbus TCP connection on its first request. A charger
  that evcc or Home Assistant already controls has to be **handed over** to Gleanvolt, not shared. Take
  snapshots with the button on Settings: it uses Gleanvolt's own connection.

### Huawei

Over Modbus TCP, port 502. How to switch its Modbus server on, and what to do behind an EMMA:
**[Setting up a Huawei SCharger](https://github.com/mpospisil/gleanvolt/blob/main/docs/CHARGER_SETUP.md#huawei-scharger)**.
Huawei's product pages move by region, so the models link to Huawei's solar home page.

| Model | Driver | Tier | Notes |
|---|---|---|---|
| [**SCharger-7KS-S0**](https://solar.huawei.com/) (7.4 kW, one phase) | `huawei-7ks` | Expected | Behind an EMMA, keep it in dry-run |
| [**SCharger-22KT-S0**](https://solar.huawei.com/) (22 kW, three phases) | `huawei-22kt` | Expected | As the 7KS |

- **No status.** The protocol has none, so no car and a waiting car both read *unknown*, not *available*.
- **The setpoint is power**, written in 100 W steps and converted from amps.
- **Port 502 refused** on 2023/2024 firmware is reported by owners in evcc's tracker.
- **One Modbus client.** The SCharger may drop a second connection, as the SolaX does. A charger an EMMA
  already manages has to be handed over, not shared.
- Start, stop and the setpoint are implemented as documented, and every test recording is synthetic.

### go-e

Driver `goe`, over the go-e's local HTTP API v2 on port 80. How to switch the API on:
**[Setting up a go-e](https://github.com/mpospisil/gleanvolt/blob/main/docs/CHARGER_SETUP.md#go-e-charger)**.

| Model | Driver | Tier | Notes |
|---|---|---|---|
| [**Gemini, Gemini flex, HOMEfix and HOME+**](https://go-e.com/) (hardware V3 or later), 11 and 22 kW | `goe` | Expected | The API is off by default. Phase switching is the go-e's own; Gleanvolt does not command it |

- **A pause is the force state *off***, because the go-e refuses a current below 6 A.
- **The current and the force state are settings the go-e keeps**; Gleanvolt writes them only when they
  change.
- Start, stop and the setpoint are implemented as documented, and every test recording is synthetic.

### Other manufacturers

Not supported yet.
<!-- end include -->

## Safety posture

> [!WARNING]
> **Read before enabling anything.** Two features **write** to your hardware: `ChargeControl` (the
> charger) and `BatteryHold` (the inverter). Both ship disabled, and `BatteryHold` additionally
> defaults to dry-run. Register addresses vary between SolaX generations and firmware revisions —
> **verify them against your own device before turning either on.** A wrong address writes to a real
> inverter.

> [!NOTE]
> **A first run is safe by default.** Starting the controller writes nothing to your hardware. Charge
> control always boots in mode `Off` — whatever the config says — and takes control only when you
> pick a mode, in the web UI or in Home Assistant. No mode persists across a restart, so after a
> crash, power cut or redeploy the charger is left exactly as its owner set it.

## Where to next

**Start here**: install or build it, run it, finish the setup in the browser. That is the whole first pass; nothing in the
*Advanced* table below is needed for it.

| Page | What's on it |
|---|---|
| [Get started](Get-Started) | Install or build it, run it, and finish the setup wizard |
| [Configuration](Configuration) | Where settings come from, setting up from the command line, and the settings with no form |
| [Solcast](Solcast) | Optional solar forecasting — when to bother, and how to get a key |
| [Weather](Weather) | Optional weather on each recorded session — what it answers, and how to get a key |
| [Troubleshooting](Troubleshooting) | Symptom → cause → fix |

**Advanced** — for unattended operation, or a second control surface.

| Page | What's on it |
|---|---|
| [Docker](Docker) | Image tags, and running the controller as a container |
| [Platforms](Platforms) | Linux x64, Raspberry Pi and Windows Nano Server — and what differs |
| [Deployment](Deployment) | Controller, Home Assistant and MQTT broker via Compose |
| [MQTT](MQTT) | How the controller and Home Assistant actually talk |
