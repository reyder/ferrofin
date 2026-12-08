# Ferrofin for Arch Linux

This repository packages [Ferrofin](https://github.com/mangoleaf/ferrofin), a Rust
media server compatible with the Jellyfin API.

The package provides `jellyfin-server` and conflicts with the upstream
`jellyfin-server` package. Do not install both servers together.

## Build and install

Build the package with `makepkg -si`. The package builds Ferrofin from the
upstream release source and installs a systemd unit, a system user, and a
configuration file.

After installation, start the service when ready:

```sh
sudo systemctl enable --now ferrofin
```

By default, the service listens only on `127.0.0.1:8096`. Open
<http://127.0.0.1:8096/web> to set an administrator password before exposing
the server to other devices. Then edit `/etc/ferrofin/config.toml`, set
`bind_addr = "0.0.0.0"`, and restart the service if LAN access is wanted.

The service runs as the `ferrofin` user and stores server state in
`/var/lib/ferrofin`. Add that user to the group that can read your media
directories. For hardware transcoding, grant it access to the relevant render
device and install the appropriate video driver.

## Runtime components

- `jellyfin-ffmpeg` is a required dependency for media probing and transcoding.
  The systemd service uses its `/usr/lib/jellyfin-ffmpeg/` binaries explicitly.
- `7zip` is optional and enables reading RAR comic archives.
- A Jellyfin Web client is optional. Set its built directory as `web_dir` in
  `/etc/ferrofin/config.toml` to serve the dashboard. Without it, the server
  API remains available, but `/web` is not provided.

The service is installed but not enabled automatically. See upstream
[`docs/CONFIG.md`](https://github.com/mangoleaf/ferrofin/blob/main/docs/CONFIG.md)
for all configuration options and upstream
[`docs/INSTALL.md`](https://github.com/mangoleaf/ferrofin/blob/main/docs/INSTALL.md)
for migration guidance. Database adoption from Jellyfin is one-way; back up
your data before migrating.
