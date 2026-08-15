# Troubleshooting

Most of these fail quietly rather than loudly, which is what makes them worth listing — the container
looks healthy while doing the wrong thing.

## Symptom → cause → fix

| Symptom | Cause | Fix |
|---|---|---|
| All telemetry zero or the log repeats connection errors | Wrong device address, or Modbus TCP not enabled on the device | `nc -vz <host> 502` first — see [Get started](Get-Started) |
| `dotnet build` fails on the target framework | An older SDK on `PATH` | .NET **10** SDK required; check with `dotnet --version` |
| Numbers look implausible rather than absent | Register map doesn't match your firmware | Keep the charge mode `Off` and verify against the inverter's own display before enabling any write |
| Nothing on `http://localhost:8080` | `Web:Enabled` false — the process binds no socket at all. In a container that is the *default*; from a clone it means Development settings aren't loading | Check `ss -ltnp`; see [Configuration](Configuration) |
| Container exits at startup, "RequireAuthentication is true but PasswordHash is not set" | `Web__Enabled=true` without a hash | Intentional fail-fast — generate a hash, or set `Web__RequireAuthentication=false` |
| Container healthy, log files never appear | Host directory not writable by uid 1654 — the log sink fails silently | `chown -R 1654:1654` on `data` and `logs` |
| Sessions recorded on the wrong day | Windows container running in UTC — .NET ignores `TZ` | Set `Controller__TimeZone` to a Windows zone id |
| `mem_limit` has no effect on a Pi | cgroup memory accounting disabled in `cmdline.txt` | See [Platforms](Platforms), then confirm via `/proc/cmdline` |
| Nothing connects to the broker | Mosquitto refuses anonymous connections and has no password file | Create `passwd`, owned by 1883 |
| Worker exits immediately at startup | A timezone id that cannot be resolved | Intentional fail-fast — correct the id rather than unset it |
| Forecast sensors stay empty | No Solcast credentials | Optional feature — see [Solcast](Solcast) |
| Version reads `0.0.0-dev` | A local build, not a CI-published image | Pull from GHCR rather than building on the host |
| Entities missing in Home Assistant | Discovery messages not arriving | Tap the broker — see [MQTT](MQTT) |

## Reading the startup log

The first line names the running build, e.g. `1.0.0 (31bf347)`. That same string appears as the
device's software version in Home Assistant, so a mismatch between the two tells you the container
you are looking at is not the one Home Assistant is talking to.

```bash
docker compose logs -f solax-controller
docker compose ps
docker stats --no-stream
```

---

Previous: [Solcast](Solcast) · Back to [Home](Home)
