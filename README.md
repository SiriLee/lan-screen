# 局域网投屏（MediaMTX）

把一台局域网里的 Linux 主机变成多人投屏服务：每个主播只开 OBS，填同一个服务器地址和自己的房间号；观众用浏览器打开对应地址即可。只做实时视频转发，不做录制、转码、鉴权或公网发布。

> 实测环境：Ubuntu Server 26.04.1 LTS（x86_64，内核 `7.0.0-48-generic`），MediaMTX v1.22.1。数字与路径以 2026-12 为准。
>
> 本机实例取值见 `local/instance.md`（不入库），约定见 [`local/README.md`](local/README.md)。正文一律使用占位符。

**范围**：OBS → RTMP → MediaMTX → HLS → 浏览器，仅限局域网。不需要 Docker、FFmpeg、Nginx、公网域名或证书。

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

- 一台常开的 Linux 主机，局域网地址固定。建议在路由器按 MAC 做 DHCP 地址保留。
- 服务器使用 UFW，并且当前 SSH 登录和已有的服务不能断。
- 至少一个局域网客户端能运行 OBS；观众有浏览器即可。
- `1935`（RTMP 入口）和 `8888`（HLS 出口）两个 TCP 端口空闲。如果冲突，先查清并停止占用进程，不要直接覆盖。
- 房间号只是流路径，不是账号；本方案不提供鉴权，只适合可信局域网。
- HLS 是秒级延迟。需要亚秒级延迟的话，那是另一个项目。

## 1. 原理

```
OBS 房间 screen-101 ──RTMP/TCP :1935──┐
OBS 房间 screen-102 ──RTMP/TCP :1935──┼──> MediaMTX ──HLS/HTTP/TCP :8888──> 浏览器
OBS 房间 screen-103 ──RTMP/TCP :1935──┘
```

- **1935**：OBS 把编码后的视频推给 MediaMTX；在服务器上必须对局域网开放。
- **8888**：MediaMTX 把收到的流转成 HLS，并自带浏览器播放页；观众不连接 1935。
- **房间号 = OBS 推流码**：MediaMTX 按推流码动态创建独立路径，不同房间互不影响，不需要逐房间改配置或重启服务。
- **`overridePublisher: false`**：同一个房间正在直播时，后来的推流会被拒绝，不会顶掉当前主播。
- 服务端不转码，只做协议封装和分发；编码由主播端的 OBS 完成。

常见误解：

- 浏览器不能直接播 RTMP；所以需要 8888 上的 HLS 页面。
- 端口放行解决网络可达，不解决身份认证；房间号不是密码。
- DNS 名不会带端口；本文默认直接用 IP 和端口，不依赖 DNS。若局域网 DNS 已有记录，也可以用主机名。

## 2. 占位符

| 占位符 | 含义 | 示例 |
|---|---|---|
| `<LAN_IP>` | 服务器局域网地址 | `192.168.50.10` |
| `<LAN_SUBNET>` | 局域网网段 | `192.168.50.0/24` |
| `<LAN_HOST>` | 可选的局域网 DNS 名 | `host.home.arpa` |
| `<ROOM>` | 房间号 / OBS 推流码 | `screen-101` |

真实取值见 `local/instance.md`。

## 3. 部署

以下操作在服务器上执行。仓库根目录的 `mediamtx.yml` 和 `mediamtx.service` 就是需要安装的文件；把仓库放到服务器上（`git clone` 或 `scp`）后，在仓库目录中执行即可。

### 3.1 预检

```bash
ip -4 -br addr show scope global
sudo ss -ltn '( sport = :1935 or sport = :8888 )'
sudo ufw status verbose
```

期望：地址为 `<LAN_IP>`；1935 和 8888 无输出；UFW 已启用且已有 SSH 规则。端口有占用时先查清并停止，不要直接覆盖。

### 3.2 下载并校验 MediaMTX

固定使用 v1.22.1：

```bash
mkdir -p /tmp/mediamtx-install
cd /tmp/mediamtx-install

curl -fLO https://github.com/bluenviron/mediamtx/releases/download/v1.22.1/mediamtx_v1.22.1_linux_amd64.tar.gz
curl -fLO https://github.com/bluenviron/mediamtx/releases/download/v1.22.1/checksums.sha256

grep 'mediamtx_v1.22.1_linux_amd64.tar.gz' checksums.sha256 | sha256sum -c -
```

应输出 `OK`；校验失败就不要继续。该 tarball 的实测 SHA256 为 `654fefeaefacec7af6b439ab918cddef24189111a50a6df23ee29aa0c0c31d13`。

```bash
tar -xzf mediamtx_v1.22.1_linux_amd64.tar.gz
sudo install -D -m 0755 mediamtx /usr/local/bin/mediamtx
/usr/local/bin/mediamtx --version
```

期望 `v1.22.1`。不需要安装 Ubuntu 软件包；服务器上不需要 FFmpeg。

### 3.3 写入配置

```bash
sudo install -D -m 0644 ./mediamtx.yml /etc/mediamtx/mediamtx.yml
/usr/local/bin/mediamtx --validate-conf=/etc/mediamtx/mediamtx.yml
```

期望 `configuration file is valid`。配置只启用 RTMP 和 HLS，关闭其余协议和管理接口；`paths.all_others` 接受任意房间名，`overridePublisher: false` 防止活动房间被顶替。

### 3.4 配成 systemd 服务

```bash
sudo install -D -m 0644 ./mediamtx.service /etc/systemd/system/mediamtx.service
sudo systemctl daemon-reload
sudo systemctl enable --now mediamtx
```

验证：

```bash
systemctl is-active mediamtx
sudo journalctl -u mediamtx -n 30 --no-pager
sudo ss -ltnp | grep -E ':(1935|8888)\b'
```

期望：`active`；MediaMTX 只监听 1935 和 8888。服务以 systemd 动态非特权用户运行，并禁用了写系统和读家目录，不需要创建系统账号，也不向磁盘写入流状态。

### 3.5 防火墙

```bash
sudo ufw allow from <LAN_SUBNET> to any port 1935 proto tcp
sudo ufw allow from <LAN_SUBNET> to any port 8888 proto tcp
sudo ufw status verbose
```

- 只允许局域网来源；不要对任意来源开放。
- 不要把这两个端口从路由器映射到公网。
- 如果已有覆盖这两个端口的规则，不要重复添加。
- WireGuard 客户端网段若不在 `<LAN_SUBNET>` 中，默认也不可达；需要时单独放行对应网段。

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

示例：推流码 `screen-101` → `http://<LAN_IP>:8888/screen-101`。每个房间单独开播即可，不用改服务器配置或重启服务。房间号建议只使用字母、数字和短横线。OBS 保持默认 H.264/AAC 编码最兼容。

如果局域网 DNS 已有指向 `<LAN_IP>` 的主机名 `<LAN_HOST>`，可以把 OBS 服务器和观看地址里的 `<LAN_IP>` 都换成它：

```text
rtmp://<LAN_HOST>:1935
http://<LAN_HOST>:8888/<ROOM>
```

前提是 OBS 所在设备和观众设备都能解析这个名字。`.home.arpa` 只在局域网 DNS 中有效，端口仍要自己写；解析失败时回到 IP 地址即可。

先开播再打开页面；没有推流时打开页面看不到画面是正常的。

## 5. 验收

- [ ] 下载校验通过，`mediamtx --version` 为 `v1.22.1`
- [ ] `mediamtx --validate-conf` 通过
- [ ] `systemctl is-enabled mediamtx` 为 `enabled`，`is-active` 为 `active`
- [ ] MediaMTX 只监听 1935/8888，不监听 RTSP/WebRTC/SRT/MoQ 端口
- [ ] UFW 只允许 `<LAN_SUBNET>` 访问 1935/8888
- [ ] 用 OBS 推一个房间，另一台局域网设备能打开对应页面并播放
- [ ] 如果使用 `<LAN_HOST>`，OBS 与浏览器所在设备都能解析该名字
- [ ] 同时开启两个不同房间，互不影响
- [ ] 同房间第二个人推流会被拒绝，第一路不被顶掉
- [ ] 服务器重启后服务自动启动，房间可再次使用
- [ ] 清楚临时停用：`sudo systemctl stop mediamtx`

## 6. 排错

| 现象 | 最可能原因 | 处理 |
|---|---|---|
| OBS 一直重连或连接失败 | 服务未运行；1935 未放行；来源不在允许的网段 | `systemctl status mediamtx`、`journalctl -u mediamtx`、`ufw status` |
| 日志有 `someone is already publishing to path` | 同房间正在直播 | 换一个房间号，或确认原主播已经停止 |
| 页面打不开 | 8888 未放行，或来源网段不对 | 检查 UFW 和客户端所在网段 |
| 页面能开但一直黑屏 | 还没有推流；HLS 首屏需要几秒；房间号不一致 | 确认 OBS 正在直播，URL 路径与推流码完全一致 |
| 有声音没画面或浏览器不支持 | OBS 编码与浏览器不兼容 | OBS 改回 H.264 + AAC，避免 H.265/AV1 |
| 端口被占 | 其他进程占用 1935/8888 | 用 `sudo ss -ltnp '( sport = :1935 or sport = :8888 )'` 查进程；不要直接覆盖 |

## 7. 干净还原

```bash
sudo systemctl disable --now mediamtx
sudo rm -f /etc/systemd/system/mediamtx.service
sudo systemctl daemon-reload

sudo rm -f /usr/local/bin/mediamtx
sudo rm -rf /etc/mediamtx

sudo ufw delete allow from <LAN_SUBNET> to any port 1935 proto tcp
sudo ufw delete allow from <LAN_SUBNET> to any port 8888 proto tcp

rm -rf /tmp/mediamtx-install
```

- 仅临时停用：`sudo systemctl stop mediamtx`，配置保留。
- 本次没有安装软件包，没有创建系统账号；录制关闭，不产生录像文件。
- 如果防火墙规则在部署前就有，不要删除原有规则；先用 `sudo ufw status numbered` 确认。

## 8. 边界与取舍

- 仅用于可信局域网：无鉴权；房间号可被猜测，局域网内其他人可向未占用的房间推流。
- `overridePublisher: false` 只防止进行中的房间被顶替，不是访问控制。
- 只支持 HLS 秒级延迟；不启用 WebRTC/SRT。需要亚秒级时应该单独设计。
- 服务端不转码、不录制；所有编码由 OBS 完成。
- 只允许 IPv4 局域网来源访问；如果要让 WireGuard 客户端观看，需要另加对应网段规则，本文未配置。
- 单实例、无高可用；服务器关机后投屏服务不可用。
- 公网侧不需要也不应该为 1935/8888 做端口映射。

## 参考

- [MediaMTX](https://github.com/bluenviron/mediamtx)
- [MediaMTX 文档：RTMP](https://mediamtx.org/docs/publish/rtmp-cameras-and-servers)
- [MediaMTX 文档：Web 浏览器观看](https://mediamtx.org/docs/read/web-browsers)

## 变更日志

- 2026-12-17：初版；MediaMTX v1.22.1，RTMP 1935 + HLS 8888，仅局域网，多房间。
- 2026-12-17：补充可选的局域网 DNS 主机名用法。
