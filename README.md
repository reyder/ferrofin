# Ferrofin for Arch Linux

This repository packages [Ferrofin](https://github.com/mangoleaf/ferrofin), a Rust
media server compatible with the Jellyfin API.

The `ferrofin-server` package provides `jellyfin-server` and replaces the
previously named `ferrofin` package. It conflicts with upstream
`jellyfin-server`; do not install both servers together.

The package follows upstream Ferrofin **1.6.0**. Building it also compiles
the upstream-pinned libjpeg-turbo 3.2.1 dependency from its checksummed source.

## Build and install

Build the package with `makepkg -si`. The package builds Ferrofin from the
upstream release source and installs a systemd unit, a system user, and a
configuration file.

After installation, start the service when ready:

```sh
sudo systemctl enable --now ferrofin-server
```

By default, the service listens only on `127.0.0.1:8096`. Open
<http://127.0.0.1:8096/web> to set an administrator password before exposing
the server to other devices. Then edit `/etc/ferrofin/config.toml`, set
`bind_addr = "0.0.0.0"`, and restart the service if LAN access is wanted.

The service runs as the `ferrofin` user and stores server state in
`/var/lib/ferrofin`. Add that user to the group that can read your media
directories. The service joins the `render` group for VAAPI/QSV hardware
transcoding; install the appropriate video driver.

## Runtime components

- `jellyfin-ffmpeg` is required for media probing and transcoding.
  The systemd service uses its `/usr/lib/jellyfin-ffmpeg/` binaries explicitly.
- `jellyfin-web` is required and served from `/usr/share/jellyfin/web` through
  `/var/lib/ferrofin/web`, which is created by the package's tmpfiles rule.
- `7zip` is optional and enables reading RAR comic archives.

Before upgrading to 1.6.0, back up `/var/lib/ferrofin` and ensure there is
free disk space roughly equal to the `BaseItems` database table. The first
startup runs migrations and repairs before the server starts listening; its
SQLite WAL may grow by about that table's size. See upstream
[`docs/UPGRADING.md`](https://github.com/mangoleaf/ferrofin/blob/v1.6.0/docs/UPGRADING.md#160)
for details.

The service is installed but not enabled automatically. See upstream
[`docs/CONFIG.md`](https://github.com/mangoleaf/ferrofin/blob/main/docs/CONFIG.md)
for all configuration options and upstream
[`docs/INSTALL.md`](https://github.com/mangoleaf/ferrofin/blob/main/docs/INSTALL.md)
for migration guidance. Database adoption from Jellyfin is one-way; back up
your data before migrating.
