# RustClipSync Server

English · [简体中文](README-ZH.md) · [3.0.1 release notes](releases/v3.0.1.md)

RustClipSync is a self-hosted clipboard server written in Rust. It syncs UTF-8 text up to 10 MiB per item across computers and phones. Each device can send, receive, do both or pause. When a device reconnects, it receives only the latest eligible item.

All accounts on one server share a clipboard. By default, clients skip text that the source app marks as sensitive. HTTPS protects data in transit and SQLCipher encrypts the database. The running server can read clipboard text.

## Clients

Server 3.0.1 uses protocol 3. For devices still on protocol 2, use server `v2.0.0`.

| Platform | Client | Compatible release |
| --- | --- | --- |
| Windows / Linux | [RustClipSync Desktop](https://github.com/Infinifar/rustclipsync-desktop) | 0.5.3 |
| Android | [RustClipSync Mobile](https://github.com/Infinifar/rustclipsync-mobile) | 0.2.2 |
| Android keyboard | [Fcitx5 Android](https://github.com/Infinifar/fcitx5-android-bibi-keyboard) | 0.1.6 |
| Omarchy | [Omaclipsync](https://github.com/Infinifar/omaclipsync) | 0.4.2 |

## Docker Compose deployment

For a new installation, run the commands below in an empty directory to download the [Compose file](docker-compose.yml) and generate a database key and administrator password. Replace `your-user` with your sync username and `https://sync.example.com` with your HTTPS origin, including any non-default port and omitting the path. Enter a sync password of at least 12 bytes when prompted.

```bash
curl -fsSLO https://raw.githubusercontent.com/Infinifar/rustclipsync-server/main/docker-compose.yml
umask 077
cat > .env <<ENV
RCS_USER=your-user
RCS_WEB_ORIGIN=https://sync.example.com
RCS_ADMIN_USER=administrator
RCS_ADMIN_PASSWORD=$(openssl rand -hex 24)
RCS_DB_KEY=$(openssl rand -hex 32)
ENV
IFS= read -rs -p 'Sync password: ' rcs_password
printf '\n'
printf '%s' "$rcs_password" > password.secret
unset rcs_password
sudo chgrp 10001 password.secret
chmod 0440 password.secret
docker compose up -d
docker compose ps
```

Point your HTTPS reverse proxy or Cloudflare Tunnel at `http://127.0.0.1:8090`. Forward all paths, preserve the original `Host` header, enable WebSocket upgrades and set the read timeout above 25 seconds. Check the public endpoint with `curl -f https://sync.example.com/healthz`.

- **Pair a device** with the HTTPS root URL, `RCS_USER` and the password in `password.secret`.
- **Sign in to the dashboard** at `https://sync.example.com/admin/` with `RCS_ADMIN_USER` and `RCS_ADMIN_PASSWORD` from `.env`. The administrator and sync usernames must be different.

## Device management

Open **Devices** in the [dashboard](ADMINISTRATION.md) to check sync direction and recent activity, label a device or revoke its access. Under **Accounts**, you can create a sync account for several devices.

![Devices showing sync direction, pause state and recent activity](docs/screenshots/admin-devices.png)

Under **Settings**, the reconnect window defaults to **5 minutes** and accepts 0–1440 minutes. Setting it to 0 clears pending offline deliveries while live sync continues. If a device misses a message, check the routing counters under **About**.

![About showing server version and routing counters](docs/screenshots/admin-about.png)

## Upgrades, backup and recovery

Before upgrading, stop the server and back up the `rustclipsync_data` volume, `.env` and `password.secret`. You need the original `RCS_DB_KEY` to decrypt the database. Keep your existing key and passwords, follow the [migration guide](ADMINISTRATION.md#migrating-an-existing-compose-deployment) to fill in missing settings, then run `docker compose pull` and `docker compose up -d`.

For either operation below, stop the server and make sure no other process is using the database.

- To migrate a plaintext database, run `docker compose run --rm --no-deps rustclipsync --migrate-db`. Migration keeps a plaintext backup.
- After restoring a database backup, run `docker compose run --rm --no-deps rustclipsync --rotate-epoch`. This revokes all device tokens. Pair each device again.

## Development

[Shared Rust core 0.4.1](https://github.com/Infinifar/rustclipsync-core) · [API reference](PROTOCOL.md) · [Sync direction and reconnects](docs/DIRECTION-PROTOCOL.md) · [MIT license](LICENSE)

```sh
cargo fmt --check
cargo clippy --locked --all-targets --all-features -- -D warnings
cargo test --locked --all-features
cargo build --release --locked
python3 benchmarks/api_benchmark.py target/release/rustclipsync-server
```
