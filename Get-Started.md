# Get started

1. **Install it on the machine that will run it.** On a Raspberry Pi, Debian or Ubuntu (64-bit), one
   command on the device itself:

   ```bash
   curl -fsSL https://github.com/mpospisil/gleanvolt/releases/latest/download/install.sh | sudo sh
   ```

   Windows: `winget install MartinPospisil.Gleanvolt`, then `gleanvolt`. Docker or a NAS: see
   [Running in Docker](https://github.com/mpospisil/gleanvolt/blob/main/docs/DOCKER.md) and [Running on a NAS](https://github.com/mpospisil/gleanvolt/blob/main/docs/NAS.md).

2. **Open `http://<that machine>:8090`.** Choose a password; the setup wizard then finds the inverter
   and the charger on your network and asks for the rest.

3. **Check the readings, then charge.** Nothing is written to your devices until you start a charge
   mode on **Charging plan**.

The full version is in the README: **[Get started](https://github.com/mpospisil/gleanvolt/blob/main/README.md#get-started)**.
