# Troubleshooting

Most of these fail quietly rather than loudly, which is what makes them worth listing — the container
looks healthy while doing the wrong thing.

## Symptom → cause → fix

| Symptom | Cause | Fix |
|---|---|---|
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
