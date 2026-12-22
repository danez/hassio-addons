# Home Assistant app: Resticprofile Backup

## How to Use

After installing the app, you can start it immediately. On the first run, a new
password for restic backups will be generated and saved in `password.txt`, along
with an example configuration file, `profiles.yaml.example`. Both files are
located in `/addon_configs/xxx_resticprofile-backup/`.

After these files are created, the app will stop automatically because no
configuration exists yet. This is expected behavior.

**Important:** Back up the password to a safe place! This password is
**REQUIRED** to restore your backups. If you lose it, you will **PERMANENTLY**
lose access to all your backups. Store it securely (e.g., in a password
manager), or ensure that App configs are included in your default Home Assistant
backup.

### Creating a resticprofile Configuration

After the initial start, copy the contents of `profiles.yaml.example` to a new
file named `profiles.yaml` and modify to your own needs. Alternatively, you can
create your own configuration from scratch. After every change to the config
file, the app **needs to be restarted** in order to pick up the new
configuration!

For details on creating or modifying the configuration, refer to the
[resticprofile documentation](https://creativeprojects.github.io/resticprofile/configuration/index.html).

For every repository added in the `profiles.yaml` file, the app will also check
if it is initialized and automatically call `restic init` if not.

The following Home Assistant folders are mounted (read-only) inside the app
container:

- `/addon_configs`: configuration folders for all installed apps. This is useful
  when you want this app to back up other apps' configuration data. The current
  app's own files are also visible here in a folder named like
  `/addon_configs/xxx_resticprofile-backup/`.
- `/addons`: locally installed apps, for example apps placed in the Home
  Assistant `addons` folder.
- `/backup`: Home Assistant backup archives created by Home Assistant or other
  apps.
- `/data`: this app's internal data directory.
- `/homeassistant`: the main Home Assistant configuration directory. This is the
  folder commonly shown as `/config` inside Home Assistant itself and contains
  files such as `configuration.yaml`, automations, scripts, custom components,
  and similar Home Assistant configuration data.
- `/ssl`: Home Assistant SSL certificates.

The following Home Assistant folders are mounted (read-write) inside the app
container:

- `/config`: this app's own configuration folder. The generated `password.txt`,
  `profiles.yaml.example`, and your `profiles.yaml` live here. On the Home
  Assistant host this is the same data that appears under
  `/addon_configs/xxx_resticprofile-backup/`. This is **not** the main Home
  Assistant configuration directory; use `/homeassistant` for that.
- `/media`: the Home Assistant media folder. You can back up files here or use
  a mounted drive as a repository (for example, `local:/media/wd2/backup/restic`).
- `/share`: the Home Assistant shared folder. This can be used as a writable
  staging area for files created by `run-before` commands, database dumps, or
  other temporary backup sources.

If you back up `/media`, exclude any repository stored under it from the backup.
Make sure the external drive is mounted before starting the app. Otherwise, the
app may initialize a repository on Home Assistant's internal storage.

### Mounting Local Disks

To mount local disks (such as USB drives or secondary internal drives), use the
`localdisks` configuration option. This option accepts a comma-separated list of
identifiers, which can be device names (e.g., `sda1`), UUIDs (e.g.,
`0000-0000`), or filesystem labels (e.g., `mylabel`).

Example:

```yaml
localdisks: sda1,0000-0000, mylabel
```

When the app starts, it will attempt to mount each specified disk. The app logs
will display all available disks that can be mounted, as well as all supported
filesystems at start. This information can help you identify the correct
identifiers to use in your configuration.

Ensure that the disks you want to mount are connected and recognized by the host
system before starting the app.

### Mounting SMB Shares

To mount SMB shares for your backups, configure them in the app settings.

Example:

```yaml
- host: //192.168.0.1/Backup/
  local: /mnt/my-nas
  username: myusername
  password: secretpassword
```

#### host (required)

The network address of the SMB share to connect to.

#### local (required)

The mount point for the SMB share inside the app. This folder will be created
when the app starts.

It is recommended to mount shares inside the `/mnt` folder, which exists and is
writable in the app container, to avoid conflicts.

#### username (optional)

Username for accessing the SMB share.

#### password (optional)

Password for accessing the SMB share.

#### smb_version (optional)

Specify the SMB protocol version to use when connecting. By default, the client
will attempt to negotiate the best available protocol version.

For available options, see the
[cifs-utils manpage](https://manpages.debian.org/unstable/cifs-utils/mount.cifs.8.en.html#vers=arg).

Only set this if you encounter compatibility or performance issues.

### PostgreSQL Backups

The app includes PostgreSQL client tools such as `pg_dump`, `pg_dumpall` and
`psql`, which you can use to back up and manage PostgreSQL databases. For usage
details, refer to the
[PostgreSQL documentation](https://www.postgresql.org/docs/current/reference-client.html).

Example profiles.yaml:

> **Note:** The backup commands reference a `.pgpass` file for PostgreSQL
> authentication. To create this file, add a line for each database in the
> format: `hostname:port:database:username:password` Save the file as `.pgpass`
> in your app config directory (e.g.,
> `/addon_configs/371a6e26_resticprofile-backup/.pgpass`) and set its
> permissions to be readable only by the app for security.
>
> For more details, see the
> [PostgreSQL password file documentation](https://www.postgresql.org/docs/current/libpq-pgpass.html).

```yaml
# yaml-language-server: $schema=https://creativeprojects.github.io/resticprofile/jsonschema/config.json

version: "1"
postgres:
  repository: "local:/mnt/sda1"
  password-file: "password.txt"

  backup:
    run-before:
      - "PGPASSFILE=/addon_configs/371a6e26_resticprofile-backup/.pgpass pg_dump
        -U immich -h db21ed7f-postgres-latest -p 5432 immich >
        /share/postgres/immich.sql"
      - "PGPASSFILE=/addon_configs/371a6e26_resticprofile-backup/.pgpass pg_dump
        -U paperless -h db21ed7f-postgres-latest -p 5432 paperless >
        /share/postgres/paperless.sql"
    schedule: "02:42"
    source:
      - "/share/postgres"
```
