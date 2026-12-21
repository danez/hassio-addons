# Home Assistant App: AFFiNE

_Run AFFiNE as Home Assistant App._

> Requires a PostgreSQL database running with vectorchord. I recommend running
> [this App](https://github.com/alexbelgium/hassio-addons/tree/master/postgres_17)
> from alexbelgium.

![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]

## Known limitations

### MCP write access

In AFFiNE 0.27.4, the stable server offers only
[read-only MCP credentials](https://github.com/toeverything/AFFiNE/issues/15721).
Clients can search and read documents. AFFiNE disabled writes because of
[stability issues](https://github.com/toeverything/AFFiNE/issues/15567#issuecomment-5557118583).
Follow [upstream issue #15112](https://github.com/toeverything/AFFiNE/issues/15112)
for updates.

**Unsupported workaround for testing only.** Setting `AFFINE_ENV=dev` enables
canary features across the entire server, including experimental MCP writes.
Use a test instance and back up your data first.

1. In Home Assistant's `app_configs` folder (also called `addon_configs`),
   open the folder ending in `_affine` that contains `config.json`.
2. Create or edit `.env` next to `config.json`. Add or update this line,
   preserving any other settings.

   ```dotenv
   AFFINE_ENV=dev
   ```

3. Restart the AFFiNE app in Home Assistant.
4. Create a new MCP credential with read/write access in AFFiNE and use it
   in your MCP client. Existing read-only credentials stay read-only.

To undo the workaround, revoke the test credential, remove the `AFFINE_ENV`
line (or restore its previous value), and restart the app.

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
