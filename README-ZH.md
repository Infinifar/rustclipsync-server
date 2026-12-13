# RustClipSync Server

[English](README.md) · 简体中文 · [3.0.1 发布说明](releases/v3.0.1.md)

RustClipSync 是用 Rust 编写的自托管剪贴板服务，可在电脑和手机之间同步 UTF-8 文本，单条上限 10 MiB。每台设备可选择双向同步、仅推送、仅接收或暂停。设备重连时只补发最近一条符合条件的文本。

同一实例的所有账户共享一个剪贴板。客户端默认跳过来源应用标记为敏感的文本。传输使用 HTTPS，数据库使用 SQLCipher 加密，服务端运行时可以读取正文。

## 客户端

服务端 3.0.1 使用协议 3。协议 2 客户端请搭配服务端 `v2.0.0`。

| 平台 | 客户端 | 配套版本 |
| --- | --- | --- |
| Windows / Linux | [RustClipSync Desktop](https://github.com/Infinifar/rustclipsync-desktop) | 0.5.3 |
| Android | [RustClipSync Mobile](https://github.com/Infinifar/rustclipsync-mobile) | 0.2.2 |
| Android 输入法 | [小企鹅输入法](https://github.com/Infinifar/fcitx5-android-bibi-keyboard) | 0.1.6 |
| Omarchy | [Omaclipsync](https://github.com/Infinifar/omaclipsync) | 0.4.2 |

## Docker Compose 部署

首次部署时，在空目录中运行以下命令，下载 [Compose 文件](docker-compose.yml) 并生成数据库密钥和管理员密码。先将 `your-user` 改为同步账户名，`https://sync.example.com` 改为你的 HTTPS 地址（含非默认端口，不含路径）。按提示输入至少 12 字节的同步密码。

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

将 HTTPS 反向代理或 Cloudflare Tunnel 指向 `http://127.0.0.1:8090`，转发所有路径，保留原始 `Host` 头并启用 WebSocket。代理读取超时应超过 25 秒。可用 `curl -f https://sync.example.com/healthz` 检查服务。

- **配对设备**时，填写 HTTPS 根地址、`RCS_USER` 和 `password.secret` 中的密码。
- **登录管理页**时，打开 `https://sync.example.com/admin/`，使用 `.env` 中的 `RCS_ADMIN_USER` 和 `RCS_ADMIN_PASSWORD`。管理员和同步账户的名称须不同。

## 设备管理

在[管理页](ADMINISTRATION.md)的“设备”标签下可以查看同步方向和最近活动，给设备添加备注或撤销访问权限。“账户”页可为多台设备创建共用的同步账户。

![设备页展示同步方向、暂停状态和最近活动](docs/screenshots/admin-devices.png)

“设置”中的重连补发窗口默认为 **5 分钟**，可设为 0–1440 分钟。设为 0 会清空待补发的离线消息，在线同步照常工作。如果设备收不到消息，可在“关于”页查看分发统计。

![关于页展示版本和分发统计](docs/screenshots/admin-about.png)

## 升级与恢复

升级前停服并备份数据卷 `rustclipsync_data`、`.env` 和 `password.secret`。丢失 `RCS_DB_KEY` 将无法解密数据库。沿用原有密钥和密码，按[迁移指南](ADMINISTRATION.md#migrating-an-existing-compose-deployment)补齐配置后运行 `docker compose pull` 和 `docker compose up -d`。

以下操作均需停服，并确保没有其他进程访问数据库。

- 迁移明文数据库时，运行 `docker compose run --rm --no-deps rustclipsync --migrate-db`。迁移会保留一份明文备份。
- 从备份恢复数据库后，运行 `docker compose run --rm --no-deps rustclipsync --rotate-epoch`。这会撤销所有设备令牌，设备须重新配对。

## 开发

[共享 Rust 核心 0.4.1](https://github.com/Infinifar/rustclipsync-core) · [接口协议](PROTOCOL.md) · [同步方向与补发机制](docs/DIRECTION-PROTOCOL.md) · [MIT 许可](LICENSE)

```sh
cargo fmt --check
cargo clippy --locked --all-targets --all-features -- -D warnings
cargo test --locked --all-features
cargo build --release --locked
python3 benchmarks/api_benchmark.py target/release/rustclipsync-server
```
