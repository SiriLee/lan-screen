# 局域网投屏（MediaMTX）

把一台局域网里的 Linux 主机变成多人投屏服务：每个主播只开 OBS，填同一个服务器地址和自己的房间号；观众用浏览器打开对应地址即可。只做实时视频转发，不做录制、转码或鉴权；本文默认仅限局域网，公网观看的可选扩展见下文。

> 实测环境：Ubuntu Server 26.04.1 LTS（x86_64，内核 `7.0.0-48-generic`），Docker Engine `29.1.3`、Docker Compose `2.40.3`，镜像 `bluenviron/mediamtx:1.22.1`。数字与路径以 2026-12 为准。
>
> 本仓库仅作为通用教程，不记录任何具体主机实例；实例取值由各服务器的私有记录管理。正文一律使用占位符。

**范围**：OBS → RTMP → MediaMTX（Docker 容器）→ HLS → 浏览器，本文以仅限局域网的基线为准。需要一台已配置 Docker Engine 和 Compose 的 Linux 主机（安装与基础配置见 [docker-deploy](https://github.com/SiriLee/docker-deploy)）；基线不需要 FFmpeg、Nginx、公网域名或证书。

公网观看是可选的网关层扩展：HLS 是普通 HTTP，可以只把 HLS 交给带自动 HTTPS 的反向代理（例如 Caddy），RTMP 推流入口不要直接映射公网，远程推流优先走 VPN。具体网关做法见 [caddy-gateway](https://github.com/SiriLee/caddy-gateway)；本教程不把它作为默认步骤。

---

## 目录

- [0. 先确认前提](#0-先确认前提)
- [1. 原理](#1-原理)
- [2. 占位符](#2-占位符)
- [3. 部署](#3-部署)
- [4. 使用](#4-使用)
- [5. 验收](#5-验收)
- [6. 排错](#6-排错)
- [7. 干净还原](#7-干净还原)
- [8. 边界与取舍](#8-边界与取舍)

---

## 0. 先确认前提

- 一台 Linux 主机，局域网地址固定。建议在路由器按 MAC 做 DHCP 地址保留。
- Docker Engine 和 Docker Compose 已安装并运行。按 `docker-deploy` 的约定使用 rootful Docker：`sudo docker` / `sudo docker compose`，不把普通用户加入 `docker` 组。
- 至少一个局域网客户端能运行 OBS；观众有浏览器即可。
- `1935` 和 `8888` 两个 TCP 端口空闲。如果冲突，先查清并停止占用进程或容器，不要直接覆盖。
- 房间号只是流路径，不是账号；本方案不提供鉴权，只适合可信局域网。
- HLS 是秒级延迟。需要亚秒级延迟的话，那是另一个项目。

## 1. 原理

```
OBS ──RTMP/TCP <LAN_IP>:1935──> [Docker 容器 mediamtx] ──HLS/HTTP/TCP <LAN_IP>:8888──> 浏览器
```

- **1935**：OBS 把编码后的视频推给 MediaMTX。
- **8888**：MediaMTX 把收到的流转成 HLS，并自带浏览器播放页；观众不连接 1935。
- **房间号 = OBS 推流码**：MediaMTX 按推流码动态创建独立路径，不同房间互不影响，不需要逐房间改配置或重启服务。
- **`overridePublisher: false`**：同一个房间正在直播时，后来的推流会被拒绝，不会顶掉当前主播。
- **容器**：Compose 用 bridge 网络运行容器，只把两个端口发布到 `<LAN_IP>`；服务由 Docker Compose 管理，不配 systemd 包装单元，容器使用 `restart: unless-stopped` 自启。
- **无状态**：配置只读挂载，HLS 数据在内存中，没有数据卷；服务端不转码，编码由主播端的 OBS 完成。

常见误解：

- 浏览器不能直接播 RTMP；所以需要 8888 上的 HLS 页面。
- Docker 发布的端口会绕过 UFW；本方案的安全边界是“只绑定 `<LAN_IP>`”，不是 UFW 规则。
- DNS 名不会带端口；本文默认直接用 IP 和端口，不依赖 DNS。若局域网 DNS 已有记录，也可以用主机名。
- 房间号不是密码。

## 2. 占位符

| 占位符 | 含义 | 示例 |
|---|---|---|
| `<LAN_IP>` | 服务器局域网地址 | `192.168.50.10` |
| `<LAN_HOST>` | 可选的局域网 DNS 名 | `host.home.arpa` |
| `<ROOM>` | 房间号 / OBS 推流码 | `screen-101` |

部署时按上表将占位符替换为实际取值；本仓库不记录实例取值。

## 3. 部署

以下操作在服务器上执行。把仓库放到服务器上（`git clone` 或 `scp`）后，在仓库目录中执行。仓库根目录的 `compose.yaml.example` 和 `mediamtx.yml` 是部署文件；`compose.yaml.example` 中的 `<LAN_IP>` 需要替换。

### 3.1 预检

```bash
ip -4 -br addr show scope global
systemctl is-active docker
sudo docker compose version
sudo ss -ltn '( sport = :1935 or sport = :8888 )'
sudo docker ps -a
```

期望：地址为 `<LAN_IP>`；Docker 为 `active`；Compose 可用；1935 和 8888 没有监听；没有占用这两个端口的旧容器。

### 3.2 拉取镜像

```bash
sudo docker pull bluenviron/mediamtx:1.22.1
```

如果拉取失败，先检查 Docker 的镜像代理配置（见 `docker-deploy`）。

### 3.3 写入文件并校验

```bash
sudo install -d -m 0755 /srv/mediamtx
sudo install -m 0644 ./mediamtx.yml /srv/mediamtx/mediamtx.yml
sudo install -m 0644 ./compose.yaml.example /srv/mediamtx/compose.yaml
sudoedit /srv/mediamtx/compose.yaml
```

把 `compose.yaml` 中两处 `<LAN_IP>` 替换为本机局域网 IP。保存后确认没有占位符残留：

```bash
sudo grep -n '<LAN_IP>' /srv/mediamtx/compose.yaml
```

应无输出。然后校验 Compose 和 MediaMTX 配置：

```bash
sudo docker compose -f /srv/mediamtx/compose.yaml config -q
sudo docker run --rm --network none \
  -v /srv/mediamtx/mediamtx.yml:/mediamtx.yml:ro \
  bluenviron/mediamtx:1.22.1 --validate-conf=/mediamtx.yml
```

期望第二条输出 `configuration file is valid`。镜像的基础环境是 scratch，没有 shell，排错时看日志，不要依赖 `docker exec ... sh`。

### 3.4 启动容器

```bash
cd /srv/mediamtx
sudo docker compose up -d
```

验证：

```bash
sudo docker compose -f /srv/mediamtx/compose.yaml ps
sudo docker logs --tail 20 mediamtx
sudo ss -ltnp | grep -E ':(1935|8888)\b'
```

期望：容器为 Up；日志只启动 RTMP 和 HLS，没有 RTSP、WebRTC、SRT 或 MoQ；监听地址是 `<LAN_IP>:1935` 和 `<LAN_IP>:8888`。

该服务不安装 systemd 单元，开机自启由 Docker 的 `restart: unless-stopped` 策略负责；前提是 `docker.service` 已 `enabled`。

### 3.5 网络边界与 UFW

- **不要把 1935/8888 加入 UFW**。Docker 发布端口不经过 UFW 的常规入站判断；本方案依靠 Compose 中显式绑定 `<LAN_IP>` 限制入口。
- 不要改成 `0.0.0.0` 或不写 IP。`ufw status` 中没有这两个端口不代表服务没监听。
- 不要把这两个端口从路由器映射到公网。
- 能访问 `<LAN_IP>` 的局域网设备可以直接使用；VPN 客户端是否可达取决于到 `<LAN_IP>` 的路由。

### 3.6 从旧版二进制迁移（可选）

旧版使用 `/usr/local/bin/mediamtx`、`/etc/mediamtx/mediamtx.yml`、systemd 单元 `mediamtx.service` 和 UFW 的 1935/8888 规则。不要和容器版同时运行：

1. 先按 3.2、3.3 拉取镜像并安装文件。
2. 如果旧的 `mediamtx.service` 仍在运行，执行 `sudo systemctl disable --now mediamtx` 停掉旧服务并确认端口已释放。
3. 按 3.4 启动容器，按第 5 节验收。
4. 验收通过后再删除旧文件、旧 unit 和旧 UFW 规则；验收前保留它们以便回滚。

```bash
sudo rm -f /usr/local/bin/mediamtx
sudo rm -rf /etc/mediamtx
sudo systemctl disable mediamtx 2>/dev/null || true
sudo rm -f /etc/systemd/system/mediamtx.service
sudo systemctl daemon-reload
sudo ufw status numbered
# 只删除 1935/tcp 和 8888/tcp 对应的旧规则
sudo ufw delete <NUMBER>
```

## 4. 使用

OBS 设置：

| 项 | 值 |
|---|---|
| 服务 | 自定义 |
| 服务器 | `rtmp://<LAN_IP>:1935` |
| 推流码 | `<ROOM>` |

点击“开始直播”后，观众打开：

```text
http://<LAN_IP>:8888/<ROOM>
```

示例：推流码 `screen-101` → `http://<LAN_IP>:8888/screen-101`。每个房间单独开播即可，不用改服务器配置或重启服务。房间号建议只使用字母、数字和短横线。OBS 保持默认的 H.264/AAC 编码最兼容。

如果局域网 DNS 已有指向 `<LAN_IP>` 的主机名 `<LAN_HOST>`，可以把 OBS 服务器和观看地址里的 `<LAN_IP>` 都换成它：

```text
rtmp://<LAN_HOST>:1935
http://<LAN_HOST>:8888/<ROOM>
```

前提是 OBS 所在设备和观众设备都能解析这个名字。`.home.arpa` 只在局域网 DNS 中有效，端口仍要自己写；解析失败时回到 IP 地址即可。

先开播再打开页面；没有推流时打开页面看不到画面是正常的。

## 5. 验收

- [ ] 镜像 `bluenviron/mediamtx:1.22.1` 已拉取
- [ ] `docker compose config -q` 和 MediaMTX 配置校验均通过
- [ ] 容器为 Up，只发布 `<LAN_IP>:1935` 和 `<LAN_IP>:8888`，重启策略为 `unless-stopped`
- [ ] 没有 `mediamtx.service` 单元；开机自启由 Docker restart policy 负责
- [ ] MediaMTX 日志只启动 RTMP 和 HLS
- [ ] 若从旧版迁移，旧二进制、`/etc/mediamtx` 和旧 UFW 1935/8888 规则已删除
- [ ] 用 OBS 推一个房间，另一台局域网设备能打开对应页面并播放
- [ ] 如果使用 `<LAN_HOST>`，OBS 与浏览器所在设备都能解析该名字
- [ ] 同时开启两个不同房间，互不影响
- [ ] 同房间第二个人推流会被拒绝，第一路不被顶掉
- [ ] 服务器重启后服务自动启动，房间可再次使用
- [ ] 清楚临时停用：`cd /srv/mediamtx && sudo docker compose stop`；恢复用 `sudo docker compose start`，显式 stop 后整机重启不会自动拉起

## 6. 排错

| 现象 | 最可能原因 | 处理 |
|---|---|---|
| OBS 一直重连或连接失败 | 服务未运行；端口未发布或只绑定了错误的地址；来源不在 LAN 可达范围 | `sudo docker compose -f /srv/mediamtx/compose.yaml ps`、`sudo docker ps -a`、`sudo docker logs mediamtx`、`sudo ss -ltnp` |
| UFW 里没有 1935/8888 | 这是正常的；端口由 Docker 发布 | 不要添加 UFW 规则；检查 Compose 的端口绑定 |
| 日志有 `someone is already publishing to path` | 同房间正在直播 | 换一个房间号，或确认原主播已经停止 |
| 页面能开但一直黑屏 | 还没有推流；HLS 首屏需要几秒；房间号不一致 | 确认 OBS 正在直播，URL 路径与推流码完全一致 |
| 端口被占或启动失败 | 其他容器占用，或旧二进制服务仍在运行 | `sudo ss -ltnp '( sport = :1935 or sport = :8888 )'`、`sudo docker ps -a`、`sudo docker compose -f /srv/mediamtx/compose.yaml ps` |
| 容器启动失败或配置报错 | Compose 中替换有误；配置无效；镜像拉取失败 | `sudo docker compose -f /srv/mediamtx/compose.yaml config`、`sudo docker logs mediamtx`；核对配置校验结果 |
| 拉取镜像失败 | Docker 镜像代理或网络问题 | 先按 `docker-deploy` 检查 Docker 的代理配置 |

## 7. 干净还原

```bash
cd /srv/mediamtx
sudo docker compose down
cd ~
sudo rm -rf /srv/mediamtx
sudo docker image rm bluenviron/mediamtx:1.22.1
```

- 仅临时停用：`cd /srv/mediamtx && sudo docker compose stop`；恢复用 `sudo docker compose start`。显式 stop 的容器在整机重启后不会自动启动。
- `docker compose down` 会停止并移除容器及 Compose 默认网络；镜像会保留，所以还原时另外执行 `docker image rm`。
- 没有数据卷，录制关闭，不产生录像文件；删除前确认没有其他容器共用该镜像。
- 如果之前加过旧的 1935/8888 UFW 规则，用 `sudo ufw status numbered` 找到对应编号后删除。
- 这是全新的 Docker 版还原步骤；旧版二进制版已从本仓库移除，历史版本见 Git 记录。

## 8. 边界与取舍

- 仅用于可信局域网：无鉴权；房间号可被猜测，局域网内其他人可向未占用的房间推流。
- `overridePublisher: false` 只防止进行中的房间被顶替，不是访问控制。
- Docker 发布端口绕过 UFW；局域网基线的安全边界是显式绑定 `<LAN_IP>`。不要把 1935/8888 直接映射到公网。若要让公网观看，只让 HTTPS 反向代理访问 HLS（可把 HLS 改为只绑定回环地址），并为入口自行评估鉴权；推流入口保持 LAN/VPN。
- 只支持 HLS 秒级延迟；不启用 WebRTC/SRT。需要亚秒级时应该单独设计。
- 服务端不转码、不录制；所有编码由 OBS 完成，容器没有数据卷，HLS 状态在内存中。
- 采用 Docker bridge 网络，不使用 host 网络；长期服务由 Docker Compose 管理，没有 systemd 包装单元，容器使用 `restart: unless-stopped` 自启。
- 容器根文件系统只读、`cap_drop: ALL`、`no-new-privileges`；配置以只读方式挂载。
- 单实例、无高可用；服务器关机后投屏服务不可用。镜像升级要显式修改标签、拉取并验证。
- `bluenviron/mediamtx` 基础镜像是 scratch，没有 shell 或常用调试工具。

## 参考

- [MediaMTX](https://github.com/bluenviron/mediamtx)
- [MediaMTX 安装文档（Docker 容器）](https://github.com/bluenviron/mediamtx/blob/main/docs/1-kickoff/2-install.md)
- [MediaMTX 镜像标签](https://hub.docker.com/r/bluenviron/mediamtx/tags)
- [服务器 Docker 部署](https://github.com/SiriLee/docker-deploy)

## 变更日志

- 2026-12-17：初版；MediaMTX v1.22.1，RTMP 1935 + HLS 8888，仅局域网，多房间。
- 2026-12-17：补充可选的局域网 DNS 主机名用法。
- 2026-12-18：改为 Docker Compose 部署；容器只绑定 LAN IP；移除独立二进制、`/etc/mediamtx` 和旧 UFW 端口规则。
- 2026-12-26：移除 `mediamtx.service` systemd 包装单元；服务改由 Docker Compose 和 `restart: unless-stopped` 管理。
- 2026-12-26：仓库改为纯通用教程，移除本机实例私有层与引用，不再作为具体主机的部署权威；补充公网 HLS 的边界说明。
