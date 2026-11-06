# Troubleshooting

Most of these fail quietly rather than loudly, which is what makes them worth listing — the container
looks healthy while doing the wrong thing.

## Symptom → cause → fix

| Symptom | Cause | Fix |
|---|---|---|
| SOC frozen at a constant, solar and grid at 0, charger "Unknown" | The inverter and charger addresses are swapped. Both answer on port 502, so it connects fine | Swap them on Settings; the charger's own web page mentions `chargeweb` |
| All telemetry zero or the log repeats connection errors | Wrong device address, or Modbus TCP not enabled on the device | `nc -vz <host> 502` first — see [Get started](Get-Started) |
| `dotnet build` fails on the target framework | An older SDK on `PATH` | .NET **10** SDK required; check with `dotnet --version` |
| Numbers look implausible rather than absent | Register map doesn't match your firmware | Keep the charge mode `Off` and verify against the inverter's own display before enabling any write |
| Nothing on `http://localhost:8090` | The UI is on by default, so this is a fault, not a missing setting. `Web__Enabled=false` is the one setting that turns it off | Look for `Web UI enabled; listening on port 8090` in the log; check `ss -ltnp`; see [Configuration](Configuration) |
| In a container: log says the UI is listening, browser can't connect | The container's port isn't published | `-p 8090:8090`, or in Compose an obsolete `COMPOSE_FILE=` line in `.env` overriding the base file — delete it and redeploy |
| Container exits at startup, "RequireAuthentication is true but PasswordHash is not set" | `Web__RequireAuthentication=true` with no hash — nobody could ever sign in | Intentional fail-fast — set a hash, or just delete the `RequireAuthentication` line (unset means "follow the password") |
| The UI asks you to set a password, or every page goes to the setup wizard | Setup mode: a required setting is missing. Nothing is polled or controlled until it is set | Finish the wizard, then **Start Gleanvolt**. The log's `SETUP MODE` line lists what is missing; see [Configuration](Configuration#setup-mode) |
| Wizard finished, but still in setup mode | Gleanvolt has not been restarted since. Under `dotnet run` nothing restarts it | **Start Gleanvolt**, or stop and start it yourself |
| The API answers `503` "Gleanvolt is not configured" | Setup mode | As above |
| Forgot the web UI password | — | **Forgot your password?** on the sign-in page, or `set-password` on the host; see [Configuration](Configuration#the-web-ui-password) |
| The wizard's device search finds nothing in a container | It searches the container's own subnet, not your LAN | Type your LAN's range into the search, or run with `--network host` |
| `setup --file` refuses the file as readable by every user | It holds secrets | `chmod 600` the file, then run it again |
| On the .deb, a command says to run it as `gleanvolt` | The service could not read what another user wrote | `sudo -u gleanvolt /opt/gleanvolt/Gleanvolt.Worker …` |
| Container healthy, log files never appear | Host directory not writable by uid 1654 — the log sink fails silently | `chown -R 1654:1654` on `data` and `logs` |
| Sessions recorded on the wrong day | Windows container running in UTC — .NET ignores `TZ` | Set `Controller__TimeZone` to a Windows zone id |
| `mem_limit` has no effect on a Pi | cgroup memory accounting disabled in `cmdline.txt` | See [Platforms](Platforms), then confirm via `/proc/cmdline` |
| Nothing connects to the broker | Mosquitto refuses anonymous connections and has no password file | Create `passwd`, owned by 1883 |
| Worker exits immediately at startup | A timezone id that cannot be resolved | Intentional fail-fast — correct the id rather than unset it |
| Forecast sensors stay empty | No Solcast account, or Solcast refused it | Settings → Solar forecast says which — see [Solcast](Solcast) |
| Version reads `0.0.0-dev` | A local build, not a CI-published image | Pull from GHCR rather than building on the host |
| Entities missing in Home Assistant | Discovery messages not arriving | Tap the broker — see [MQTT](MQTT) |
| Controller not running, and the log ends with `stopped cleanly at the request of…` | Somebody pressed **Stop service**. Working as designed — it stays down | `docker compose start gleanvolt-controller`; see [Deployment](Deployment#stopping-and-starting-the-controller) |
| It comes straight back after pressing **Stop service** | Restart policy is `unless-stopped` (or `always`), which restarts on any exit | Use `restart: on-failure`, which reads the exit code — see [Docker](Docker) |
| Controller gone with **no** `stopped cleanly` line at the end of the log | The process died rather than stopped — killed, OOM, or the power went | The absence of that line *is* the diagnosis; check `docker inspect --format '{{.State.ExitCode}} {{.State.OOMKilled}}'` and `mem_limit` |
| `Gave up pausing the charger on shutdown after 00:00:10` | The charger stopped answering Modbus while the service was shutting down | **A car may still be drawing** at the last setpoint — check the charger. The deadline is deliberate: waiting longer risks a SIGKILL mid-write |
| Shutdown takes 20 s or more | A Modbus read already in flight can't see the stop until it times out; a silent device costs 5 s per exchange | Expected. `stop_grace_period` is 60s to cover it |

## Reading the startup log

The first line names the running build, e.g. `1.0.0 (31bf347)`. That same string appears as the
device's software version in Home Assistant, so a mismatch between the two tells you the container
you are looking at is not the one Home Assistant is talking to.

A run that ends properly also names *how* it ended, on its last line — either
`stopped cleanly at the request of <surface>` (exit code 0, stays down) or
`stopped cleanly after a termination signal` (exit code 143, comes back). **A log that ends without
either one is a run that died**, which on a Pi is often the only evidence there is: the journal is
RAM-only, so it does not survive the reboot and these files do.

```bash
# how the last few runs began and ended, in order
grep -h -E "starting\.|stopped cleanly" logs/gleanvolt-*.log | tail

docker compose logs -f gleanvolt-controller
docker compose ps
docker stats --no-stream
```

---

Previous: [Solcast](Solcast) · Back to [Home](Home)
