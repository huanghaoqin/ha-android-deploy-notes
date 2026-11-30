# 在安卓手机上用 Linux Deploy 部署 Home Assistant Core —— 完整实录

> 一份踩坑记录：从零部署到稳定运行，包含所有环境差异、故障现象、根因分析与修复方法。
>
> 适用范围：无公网 IP 的安卓手机 + Linux Deploy 容器 + Debian 12 arm64 上部署 Home Assistant Core。
>
> 整理日期：2026-11-30

---

## 目录

1. [最终环境](#1-最终环境)
2. [整体架构](#2-整体架构)
3. [部署流程（按时间线）](#3-部署流程按时间线)
4. [问题与解决全集](#4-问题与解决全集)
5. [关键路径速查](#5-关键路径速查)
6. [服务脚本与自启机制](#6-服务脚本与自启机制)
7. [经验总结与建议](#7-经验总结与建议)
8. [附录：常用命令](#附录常用命令)

---

## 1. 最终环境

### 硬件 / 宿主

| 项目 | 值 |
|---|---|
| 手机 | 小米 Note 3 |
| 系统 | Android 9，内核 4.4.153 |
| 权限 | ADB root 可用 / Magisk 已安装 |
| 容器方案 | Linux Deploy |
| 容器镜像 | `/sdcard/debian12.img`，12 GB ext4 |
| 容器系统 | Debian 12 (bookworm) arm64 |
| 网络 | WiFi 局域网，无公网 IPv4（运营商 CGNAT） |

### 软件版本

| 项目 | 值 |
|---|---|
| Home Assistant Core | 2026.11.2 |
| Python | 3.14.2（uv 管理，位于 `/opt/uv-python`） |
| HA 虚拟环境 | `/opt/homeassistant` |
| HA 配置目录 | `/var/lib/homeassistant/.homeassistant` |
| 运行用户 | `homeassistant`（UID 997） |
| 局域网访问 | `http://<手机局域网IP>:8123` |

> 说明：本文所有密码、Token、IP、域名均用占位符表示（`<PASSWORD>`、`<TOKEN>`、`<手机局域网IP>`、`<域名>`），实际值请自行替换。

### Linux Deploy 关键配置（`Debian12.conf`）

```sh
SSH_PORT="<SSH端口>"
INCLUDE="bootstrap extra/ssh init init/run-parts"
INIT="run-parts"
INIT_PATH="/etc/rc.local.d"
INIT_USER="root"
```

---

## 2. 整体架构

```
┌─────────────────────── 安卓手机 (Android 9, root) ───────────────────────┐
│                                                                          │
│  /sdcard/debian12.img  (12GB ext4 loop 镜像)                             │
│         │ mount 到 /data/local/mnt                                       │
│         ▼                                                                │
│  ┌──────────────── Debian 12 arm64 容器 ────────────────┐                │
│  │                                                      │                │
│  │  /opt/homeassistant   HA Core venv                    │                │
│  │  /opt/uv-python       Python 3.14.2                   │                │
│  │  /var/lib/homeassistant/.homeassistant   配置/.storage│                │
│  │  /usr/local/bin/{start,stop,restart}-ha   服务脚本     │                │
│  │  /etc/rc.local.d      开机自启（单文件）              │                │
│  │  /usr/local/bin/ddns-go   DDNS（可选）                │                │
│  │                                                      │                │
│  │  进程名: hass (UID 997)   监听 :8123 / :22 / :9876    │                │
│  └──────────────────────────────────────────────────────┘                │
│                                                                          │
│  Linux Deploy 进程：负责容器 mount / init / 组件管理                      │
└──────────────────────────────────────────────────────────────────────────┘
```

**核心约束**（贯穿全部部署决策）：

1. 容器是 **sysvinit**（PID 1 是 init），**没有 systemd**，不能用 `systemctl`。
2. 容器网络需要把服务用户加入 `aid_inet`（gid 3003）才能创建 socket。
3. 容器镜像用 `seclabel` 挂载，文件 SELinux 标签异常（`unlabeled`），是若干"诡异权限问题"的根源。
4. 手机无公网 IPv4，从公网访问 HA 需要内网穿透或公网 IPv6。

---

## 3. 部署流程（按时间线）

### 阶段 0：背景 —— Windows QEMU 虚拟机（旁支）

最初按一份教程在 Windows 上用 QEMU 跑 ARM64 Debian 虚拟机部署 HA：

- QEMU 11.1.0，`-M virt -cpu max -accel tcg,thread=multi`，分配 4GB/4 核，端口转发 2222→22、8123→8123。
- 官方 Debian 12 generic arm64 云镜像 + cloud-init（`seed.iso`）。
- 问题：原镜像内部 GRUB 配置被 NUL 清零，卡在 `grub>` 命令行，最终重新下载官方镜像解决。
- 结论：QEMU 纯 TCG 模拟性能有限，这套环境后来被手机容器方案取代，最终已从 Windows 清理。

> 这段经历的价值：确认了 HA Core 在 arm64 上的安装流程（uv + Python 3.14.2 + venv），这套流程原样迁移到了手机容器。

### 阶段 1：手机端容器准备

1. 手机已 root / Magisk，ADB 可用。
2. Linux Deploy 原本配置是 Ubuntu 18.04（旧 HA 占用 8123），通过 CLI 新建 `Debian12` profile：
   - 12GB ext4 镜像 `/sdcard/debian12.img`，bookworm arm64。
   - 修复 debootstrap 遗留的 apt 依赖问题后安装完成。
3. 旧 Ubuntu 容器里的 HA 备份到 `/sdcard/ha-old-config-backup.tar.gz`，停掉旧进程，让新 Debian12 容器接管 8123。

### 阶段 2：在容器里安装 HA Core

关键步骤（与 QEMU 流程一致，但有手机特有的坑）：

```sh
# 1. 装 uv，用它管理 Python 3.14.2
curl -LsSf https://astral.sh/uv/install.sh | sh
uv python install 3.14.2

# 2. 建 venv 并装 HA Core
uv venv /opt/homeassistant --python 3.14.2
/opt/homeassistant/bin/pip install homeassistant==2026.11.2

# 3. 创建服务用户
useradd -r -M -s /usr/sbin/nologin -u 997 homeassistant
usermod -aG aid_inet homeassistant        # 手机容器必需：否则无法创建 socket
```

**手机特有的三个坑**：

- uv 默认把 managed Python 放在 `/root/.local`，`homeassistant` 用户穿越 `/root` 会被拒 → 把 Python 迁到 `/opt/uv-python`，重指向 venv 软链。
- chroot 内服务用户不在 `aid_inet`（gid 3003）时无法 bind 端口 → 加入该组。
- HA 继承 `/root` 作为工作目录导致 uv 读配置失败 → 启动脚本里 `cd /var/lib/homeassistant` 并显式设 `HOME`。

### 阶段 3：导入旧 HA 配置（跨 3 年）

旧备份来自 HA 2023.11.1 / Python 3.11，当前是 2026.11.2 / Python 3.14.2。选择**仅导入配置、跳过旧数据库**。

导入内容：`.storage`（账号/集成/设备/实体）、`configuration.yaml`、`automations.yaml`、`scripts.yaml`、`scenes.yaml`、`secrets.yaml`、`custom_components`、`ssl`、`www`、`themes`、`.cloud`。

跳过：2023 年的 `home-assistant_v2.db`（跨版本数据库不兼容）。

额外处理：清掉 Python 3.11 留下的 `__pycache__/*.pyc`，`chown` 成 uid/gid 997。回滚点：`/root/ha-config-before-import.tar.gz`。

结果：账号恢复、8 个 config entries 正常加载、haier 组件仅有"未测试"警告。

### 阶段 4：账号与 SSH

- 容器 root 初始被 LOCKED（`/etc/shadow` 为 `root:*`），只有普通用户能登录 → 设置 root 密码，写 `/etc/ssh/sshd_config.d/99-root-login.conf`（`PermitRootLogin yes` + `PasswordAuthentication yes`），重启 sshd。
- SSH 端口从 2222 改为 22，**必须同时改两处**：Linux Deploy profile 的 `SSH_PORT`（否则容器重启时组件会用旧端口覆盖）和容器内 `sshd_config` 的 `Port`。
- 换端口后 SSH 客户端报 host key 缓存冲突属正常，`ssh-keygen -R <手机局域网IP>` 或接受新 key 即可。

### 阶段 5：自启与服务脚本

详见 [第 6 节](#6-服务脚本与自启机制)。核心是写 `/usr/local/bin/{start-ha,stop-ha,restart-ha}` 三个脚本，并通过 Linux Deploy 的 `init/run-parts` 组件在容器启停时调用。

### 阶段 6：自定义集成修复

- **haier 集成报错**：`custom_components/haier/climate.py` 被损坏成了目录（文件系统损坏后遗症）。从 GitHub 获取匹配版本恢复，导入验证通过。
- **xiaomi_home 图标不显示**：`icon.png` 文件头（magic）损坏。用缓存中的正确 PNG 覆盖后修复。

### 阶段 7：附加组件 —— ddns-go（可选）

- 装 ddns-go v6.18.0 arm64 到 `/usr/local/bin/ddns-go`，Web 界面 `:9876`。
- 同样不能用 systemd，沿用 `/etc/rc.local.d` 机制，加 `start-ddnsgo` / `stop-ddnsgo`。
- Cloudflare 配置：网页字段 `AccessKey Secret` 就是 API Token；Zone ID 按域名自动查询，无需手填。
- **结论**：ddns-go 本身工作正常，但手机无公网 IPv4（CGNAT），DDNS 更新的是运营商出口 IP，外部仍无法访问。公网访问需 Cloudflare Tunnel / Tailscale 等内网穿透方案。

### 阶段 8：日志轮转

容器无 systemd，用 `logrotate` + `cron`：

- 日志被进程用 `>>` 持续追加、长期持有 fd，必须用 `copytruncate`（不能 rename）。
- 规则 `/etc/logrotate.d/ha-ddnsgo`：daily、maxsize 20M、rotate 7、compress、missingok、notifempty、copytruncate。
- `cron` 守护进程加入 `/etc/rc.local.d` 自启，每日 06:25 触发轮转。

---

## 4. 问题与解决全集

> 以下按"现象 → 根因 → 修复"格式整理，覆盖全部实际遇到的问题。

### 问题 1：VenV 安装/运行 Permission denied

- **现象**：以 `homeassistant` 用户跑 pip 或 HA 时报 Permission denied。
- **根因**：HA 集成在运行时在线装依赖，venv 必须归运行用户所有；安装时是 root 建的。
- **修复**：`chown -R homeassistant:homeassistant /opt/homeassistant`。

### 问题 2：uv managed Python 服务用户无法执行

- **现象**：`homeassistant` 用户执行 `/opt/homeassistant/bin/hass` 报找不到 Python。
- **根因**：Python 在 `/root/.local/share/uv/python`，普通用户无法穿越 `/root` 目录。
- **修复**：迁到 `/opt/uv-python`，重指向 venv 的软链。

### 问题 3：服务用户无法 bind 端口 / 创建 socket

- **现象**：HA 启动失败，日志显示 socket 创建失败。
- **根因**：Android 容器网络需要 `aid_inet` 组。
- **修复**：`usermod -aG aid_inet homeassistant`（gid 3003）。

### 问题 4：旧 Ubuntu 容器 HA 占用 8123

- **现象**：新容器 HA 起不来，端口被占。
- **修复**：备份旧配置到 `/sdcard/ha-old-config-backup.tar.gz`，停掉旧进程。

### 问题 5：start-ha 误报 "already running"

- **现象**：旧进程没停干净时脚本提示 already running。
- **根因**：`pgrep` 匹配逻辑不严谨，且残留陈旧 `.ha_run.lock`。
- **修复**：精确匹配 `[/]opt/homeassistant/bin/hass --config`，停旧进程、清锁文件后再启动。

### 问题 6：容器 ext4 文件系统损坏 —— SSH 连不上 + Marketplace 打不开

这是最严重的一次故障，连锁反应影响多个组件。

- **现象**：Linux Deploy 显示容器已启动，但 SSH 连不上（22/2222 都无监听）；HA 的 Marketplace 集成打不开。
- **根因**：`/sdcard/debian12.img` 的 ext4 文件系统损坏。dmesg 报 `EXT4-fs error`、deleted inode referenced；`/etc/ssh/sshd_config` 读不出来（`Structure needs cleaning`）；只读 e2fsck 发现 19 个 inode 有 multiply-claimed blocks。根本原因是历史上多次 `kill -9` 强杀 HA（正在写库/日志时）累积的元数据损坏。
- **修复流程**：

```sh
stop-ha                          # 先停 HA
linuxdeploy -p Debian12 stop     # 停容器
linuxdeploy -p Debian12 umount   # 卸载镜像，确认 loop detach
/system/bin/e2fsck -f -y /sdcard/debian12.img
linuxdeploy -p Debian12 mount    # 重新挂载
```

- **e2fsck 副作用**（修复时顺带处理）：
  - `/etc/ssh/sshd_config` 主文件被删 → 重写标准配置。
  - `/etc/shadow` 被清成乱码 → 用 `openssl passwd -6 -salt <salt> <PASSWORD>` 重建（root 和普通用户密码重置，其余系统账户锁定）。
  - `.storage/marketplace.common` 被截成单个 `}` → 写回最小合法 JSON（含 `data.channels` 和 `data.custom_repositories`）。
  - `.storage/haier` 本应是目录却变成 32768 字节文件 → 改名 `.corrupt-file` 后重建空目录。
  - `.cache/brands/integrations/spook` 同类问题 → 删掉让 HA 重建。
  - `/etc/rc.local.d` 目录项被清掉 → 重建（见问题 8）。
- **坑**：Linux Deploy 组件启动语法是 `start extra/ssh`（不是 `start ssh`）；shadow 损坏时 `shell -u root` 会 Authentication failure。

### 问题 7：HA 再次未启动 —— runuser 误用 + 陈旧锁

- **现象**：容器重启后 HA 进程消失，8123 无监听。
- **根因**：以外层已降权身份调 `start-ha`，脚本里的 `runuser -u homeassistant` 报 `may not be used by non-root users`；但脚本用 `&` 后台化掩盖了失败，误报 "Home Assistant started"。另有陈旧 `.ha_run.lock`。
- **修复**：**必须以 root 调 `start-ha`**（脚本内部自己降权），先删陈旧锁。
- **教训**：`&` 后台化会掩盖启动失败，必须额外校验进程/端口，不能只看脚本回显。

### 问题 8：`/etc/rc.local.d` 目录丢失 / 报 Permission denied

- **现象 A**：e2fsck 后 `/etc/rc.local.d` 目录整个消失，自启断链，HA 不启动。
  - **修复**：按原样重建目录与 `start-ha` wrapper（接受 start/stop 参数）。
- **现象 B**：容器启动时 `/etc/rc.local.d` 报 Permission denied，但文件明明是 755 root:root。
  - **排查**：不是 Unix 权限位问题。实测目录 `drwxr-xr-x root root`、脚本 `-rwxr-xr-x root root` 都正常。
  - **根因**：镜像以 `seclabel` 挂载，容器内所有文件（连 `/bin/sh`）SELinux 标签都是 `u:object_r:unlabeled:s0`。Enforcing 模式下受限域执行 `unlabeled` 文件被拒。
  - **关键判别实验**：Magisk su（`u:r:magisk:s0`，permissive 域）下 `chroot /data/local/mnt /bin/true` 与直接执行脚本都 rc=0 → 文件本身可执行，问题在执行上下文。
  - **修正的归因**：最初以为"用 `cat >` 重写导致标签丢失"，实测推翻——从未改动的 `/bin/sh`、`/etc/passwd` 也全是 unlabeled，这是 Linux Deploy loop 镜像 + seclabel 挂载的固有状态，与重写无关。
  - **解决**：把 `INIT_PATH` 从目录改为**单文件** `/etc/rc.local.d`（Linux Deploy 的 run-parts 组件两种形式都支持），正规启动流程显示 `rc.local.d ... done`，无 Permission denied。
  - **注意**：标签隐患（全镜像 unlabeled）本质仍在，若再出现需回到 SELinux 上下文方向排查，或重建干净镜像。
- **坑**：Git Bash 会把 adb 命令里的 `/data/...` 转成 Windows 路径，需 `export MSYS_NO_PATHCONV=1 MSYS2_ARG_CONV_EXCL='*'` 才能 adb push 到设备绝对路径。

### 问题 9：`stop-ha` 强杀导致文件系统损坏

- **现象**：原 `stop-ha` 在 SIGTERM 后只等 3 秒就 `kill -9`，是 ext4 损坏的元凶。
- **修复**：改为 SIGTERM 后轮询最多 30 秒，超时才强杀；进程匹配用 `[/]opt/homeassistant/bin/hass --config` 精确匹配。
- **端到端验证**：直接 `linuxdeploy stop`（不预先 stop-ha）→ `start`，HA 自启成功，不再强杀。

### 问题 10：pip 依赖冲突 —— bemfa 要 paho-mqtt 1.6.1

- **现象**：`Requirements for bemfa not found: ['paho-mqtt==1.6.1']`。
- **根因**：bemfa 集成锁 `paho-mqtt==1.6.1`，而 HA 自带 MQTT 组件锁 `paho-mqtt==2.1.0`，同一 venv 里无法同时满足。
- **处理**：系统 apt 装了 1.6.1 成功，但没有强行降级 HA venv（会破坏 MQTT 组件）。这类冲突需在集成层面解决，或各集成用独立 venv。

### 问题 11：域名访问不通 —— 无公网 IPv4

- **现象**：ddns-go 配置后，域名 `<域名>` 访问不了。
- **排查**：ddns-go 日志显示 `Added/Updated ... successfully`；多公共 DNS 交叉确认 Cloudflare 记录正确写入（A=运营商出口 IP，AAAA=蜂窝 IPv6）。HA 从手机本地访问 8123 返回 200。
- **根因**：
  1. IPv4 是运营商级 NAT（CGNAT）出口，不指向手机，从公网访问被丢。
  2. IPv6 是蜂窝网的，访问端没有公网 IPv6，且蜂窝前缀会变、可能被防火墙拦。
- **结论**：DDNS 只负责把地址写对，手机没有可被公网直连的地址时，DDNS 解决不了访问问题。改 AAAA 记录为 WiFi IPv6 后仍不通，属于同一类问题。
- **可行方案**：
  - **Cloudflare Tunnel**（免费、最稳，无需公网 IP）
  - **Tailscale / ZeroTier**（虚拟局域网，安全性最好）
  - 路由器端口映射（前提是有公网 IPv4）
  - 注意：Cloudflare 橙云代理不支持非标端口 8123（仅 80/443/8080/8443 等），需 Nginx 反代到 443。

### 问题 12：日志无限增长

- **现象**：需要定期清理日志。
- **约束**：日志被进程用 `>>` 持续追加并持有 fd，直接 `rm` 或 rename 无效。
- **解决**：logrotate + copytruncate + cron（见阶段 8）。验证：`logrotate -f /etc/logrotate.d/ha-ddnsgo`，日志切为 `.1.gz`，原文件清零后进程继续写，服务存活。

### 非致命告警（可忽略）

以下日志告警不影响 HA 启动与访问：

- `libturbojpeg` 未找到（摄像头快照性能下降）
- 蓝牙缺 `NET_ADMIN/NET_RAW` 能力
- `libpcap` 不可用（DHCP 监听受限）
- 米家湿度传感器返回非数值字符串（如 `40-70`）

**查进程的坑**：HA 进程名显示为 `hass`，用户显示为 UID `997`，用 `ps | grep homeassistant` 会漏判，应用 `ps | grep hass`。

---

## 5. 关键路径速查

### 容器内路径（SSH 进去看到的）

| 用途 | 路径 |
|---|---|
| HA Core 虚拟环境 | `/opt/homeassistant` |
| HA 可执行入口 | `/opt/homeassistant/bin/hass` |
| Python 解释器 | `/opt/uv-python` |
| 配置目录 | `/var/lib/homeassistant/.homeassistant` |
| 主配置文件 | `/var/lib/homeassistant/.homeassistant/configuration.yaml` |
| 集成/账号/设备数据 | `/var/lib/homeassistant/.homeassistant/.storage/` |
| 自定义集成 | `/var/lib/homeassistant/.homeassistant/custom_components/` |
| HA 运行日志 | `/var/lib/homeassistant/ha.log` |
| 服务脚本 | `/usr/local/bin/start-ha`、`stop-ha`、`restart-ha` |
| 开机自启（单文件） | `/etc/rc.local.d` |
| 日志轮转规则 | `/etc/logrotate.d/ha-ddnsgo` |
| ddns-go（可选） | `/usr/local/bin/ddns-go`，配置 `/etc/ddns-go/config.yaml` |

### Android 宿主机路径（加 `/data/local/mnt` 前缀）

| 用途 | 宿主机路径 |
|---|---|
| 容器根挂载点 | `/data/local/mnt` |
| 容器镜像文件 | `/sdcard/debian12.img` |
| 旧配置备份 | `/sdcard/ha-old-config-backup.tar.gz` |
| Linux Deploy CLI | `/data/user/0/ru.meefik.linuxdeploy/files/bin/linuxdeploy` |
| profile 配置 | `/data/user/0/ru.meefik.linuxdeploy/files/config/Debian12.conf` |

---

## 6. 服务脚本与自启机制

### 启动命令

`start-ha` 实际执行（**必须以 root 调用**）：

```sh
runuser -u homeassistant -- env HOME=/var/lib/homeassistant \
  nohup /opt/homeassistant/bin/hass \
  --config /var/lib/homeassistant/.homeassistant \
  >> /var/lib/homeassistant/ha.log 2>&1 </dev/null &
```

### 三个服务脚本的行为

| 脚本 | 行为 |
|---|---|
| `start-ha` | root 调用，内部降权；清陈旧锁；启动后轮询最多 90s 确认进程出现才报成功，失败打印日志尾并 exit 1 |
| `stop-ha` | 精确进程匹配，SIGTERM 后轮询最多 30s 优雅退出，超时才强杀；清锁文件 |
| `restart-ha` | 调 stop-ha + start-ha 并校验结果 |

### 自启 wrapper（`/etc/rc.local.d`，单文件）

```sh
#!/bin/sh
case "$1" in
  start)
    rm -f /var/lib/homeassistant/.homeassistant/.ha_run.lock
    /usr/local/bin/start-ha
    /usr/local/bin/start-ddnsgo
    pgrep -x cron >/dev/null 2>&1 || /usr/sbin/cron
    ;;
  stop)
    /usr/local/bin/stop-ddnsgo
    /usr/local/bin/stop-ha
    ;;
  *) echo "usage: $0 {start|stop}" >&2; exit 1 ;;
esac
exit 0
```

要点：

- Linux Deploy 的 `init/run-parts` 组件在容器 start/stop 时调用此脚本并传 `start`/`stop` 参数。
- **stop 分支必须优雅停 HA**：HA 关闭时会写数据库，强杀会损坏 ext4 元数据。
- 把服务挂到这里，而不是 SSH 组件上（SSH 组件状态显示可能误报）。
- MIUI 里需允许 Linux Deploy 开机自启、关闭电池优化，否则容器重启后自启不生效。

### 备份建议

```sh
tar czf /sdcard/ha-config-backup.tar.gz \
  -C /var/lib/homeassistant/.homeassistant \
  .storage configuration.yaml custom_components
```

---

## 7. 经验总结与建议

1. **能用官方镜像就别修损坏镜像**：QEMU 那次镜像 GRUB 被 NUL 清零，修了很久最后还是重下官方镜像。手机容器镜像 ext4 损坏后虽 e2fsck 救回，但一直带病（bitmap corrupt），长期看重建干净镜像 + 迁移配置更稳妥。
2. **永远不要 `kill -9` HA**：这是 ext4 元数据损坏的头号元凶。停服务一律先 SIGTERM、给足超时、超时才强杀。
3. **容器里没有 systemd 是常态**：Linux Deploy 的 Debian 容器是 sysvinit，所有服务的自启都要走 `init/run-parts` + `/etc/rc.local.d`，别写 systemd unit。
4. **权限问题先分清层次**：Unix rwx 权限、Android 对 adb 的隔离、SELinux 标签/上下文是三件不同的事。755 文件执行被拒，可能是 SELinux 上下文而非权限位。判别方法是换 permissive 域（Magisk su）执行同一文件。
5. **后台启动必须校验结果**：`nohup ... &` 会掩盖启动失败，脚本要轮询确认进程/端口，不能只看回显。
6. **跨大版本导配置要挑着导**：`.storage`、YAML、凭据、custom_components 可以导；旧数据库跳过，Python 缓存（`.pyc`）要清。
7. **DDNS 解决不了没有公网地址的问题**：手机在 CGNAT 后，DDNS 更新的是运营商出口 IP。要外网访问就用内网穿透（Cloudflare Tunnel / Tailscale）。
8. **改端口要改两处**：Linux Deploy profile（组件重启时会覆盖）和容器内 sshd_config，缺一不可。
9. **日志用 logrotate + copytruncate**：常驻进程持有 fd 的日志不能简单改名或删除。

---

## 附录：常用命令

### 服务管理

```sh
/usr/local/bin/start-ha        # 启动（必须以 root 调用）
/usr/local/bin/stop-ha         # 停止（优雅）
/usr/local/bin/restart-ha      # 重启
```

### Linux Deploy CLI 管理容器

```sh
LD=/data/user/0/ru.meefik.linuxdeploy/files/bin/linuxdeploy
sh $LD -p Debian12 status       # 状态
sh $LD -p Debian12 stop         # 停容器（会调 init 优雅停 HA）
sh $LD -p Debian12 start        # 启容器（会自启 HA）
sh $LD -p Debian12 shell -u root "command"   # 以 root 在容器内执行命令
```

### 日志轮转

```sh
logrotate -f /etc/logrotate.d/ha-ddnsgo   # 立即轮转
logrotate -d /etc/logrotate.d/ha-ddnsgo   # dry-run 预演
cat /var/lib/logrotate/status             # 查看上次轮转时间
```

### 排障

```sh
ps -A | grep hass                          # 查 HA 进程（注意用 hass 不是 homeassistant）
curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:8123/   # 容器内网访问测试
getenforce                                  # SELinux 状态
ls -Z /bin/sh                               # 看文件 SELinux 标签
```

---

*本文记录的所有操作均在实际环境中执行并验证，敏感信息已脱敏。*
