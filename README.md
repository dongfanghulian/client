# 东方互联客户端 · 官方下载与版本归档

本仓库用于提供 **东方互联（DFHL）** 各平台官方正式版客户端的备用直链下载与历史版本归档，不含任何源代码。

- 📦 **当前最新版本**：[v1.8.31（Latest）](https://github.com/dongfanghulian/client/releases/latest)
- 🗂️ **历史版本归档（回退旧版）**：[查看全部 Releases](https://github.com/dongfanghulian/client/releases)
- 📖 **Linux 全版本图文使用教程（含 3 秒智能选包向导）**：[在线查看教程](https://dongfanghulian.github.io/client/)
- 🔐 **完整性校验文件**：[下载 SHA256SUMS.txt](https://github.com/dongfanghulian/client/releases/latest/download/SHA256SUMS.txt)

> 💡 下方所有链接均采用**固定无版本号直链**（`releases/latest/download/...`），后续发布新版本后链接地址保持不变，始终自动指向最新正式版。

---

## 📱 Android 客户端

| 版本文件 | 架构说明 | 大小 | 永久最新版直链 |
| :--- | :--- | :---: | :--- |
| `app-arm64-v8a-release.apk` | **64 位 ARM（推荐，绝大多数现代安卓手机）** | 30.8 MB | [立即下载](https://github.com/dongfanghulian/client/releases/latest/download/app-arm64-v8a-release.apk) |
| `app-armeabi-v7a-release.apk` | 32 位 ARM（部分较老款安卓机型） | 29.1 MB | [立即下载](https://github.com/dongfanghulian/client/releases/latest/download/app-armeabi-v7a-release.apk) |
| `app-x86_64-release.apk` | x86_64（安卓模拟器 / x86 平板） | 31.5 MB | [立即下载](https://github.com/dongfanghulian/client/releases/latest/download/app-x86_64-release.apk) |

---

## 💻 Windows 客户端（64 位）

| 版本文件 | 形态说明 | 大小 | 永久最新版直链 |
| :--- | :--- | :---: | :--- |
| `dfhl-Setup.exe` | **标准安装版（推荐，支持开机自启与系统服务）** | 23.1 MB | [立即下载](https://github.com/dongfanghulian/client/releases/latest/download/dfhl-Setup.exe) |
| `dfhl-windows.zip` | 免安装绿色便携版（解压即用） | 31.8 MB | [立即下载](https://github.com/dongfanghulian/client/releases/latest/download/dfhl-windows.zip) |

---

## 🐧 Linux 全版本客户端（桌面 / 命令行 / 软路由 Docker）

不确定选哪个版本或哪个 CPU 架构？先看 👉 **[Linux 全版本图文使用教程（含 3 秒智能选包）](https://dongfanghulian.github.io/client/)**，或在终端执行 `uname -m`（`x86_64` 选 x64/amd64，`aarch64` 选 arm64）。

### 1. Linux 桌面图形版（GUI，已内置 `dfhld` 命令行工具）

支持 GNOME / Unity / KDE Plasma 5 & 6 原生系统代理、PAC 自动分流与系统 TUN 全局接管（要求 glibc ≥ 2.36）。

| 版本文件 | 架构 | 大小 | 永久最新版直链 |
| :--- | :---: | :---: | :--- |
| `dfhl-linux-x64.tar.gz` | x86_64 (Intel/AMD) | 30.1 MB | [立即下载](https://github.com/dongfanghulian/client/releases/latest/download/dfhl-linux-x64.tar.gz) |
| `dfhl-linux-arm64.tar.gz` | ARM64 (树莓派桌面等) | 29.3 MB | [立即下载](https://github.com/dongfanghulian/client/releases/latest/download/dfhl-linux-arm64.tar.gz) |

### 2. Linux 精简命令行版（纯无头 `dfhld`，原生支持 `--tun` 全局网卡接管）

零 GTK 图形库依赖、体积仅约 12 MB，默认免 root 端口代理；支持 **`sudo ./dfhld up --tun`** 一键接管全局网卡（自动启用 **SSH / 公网入站回包防失联**，并默认将 `22`/`3389`/`5900-5910`/`4000`/`9090`/`21115-21119` 等远程端口排除在全局之外，支持 `--bypass-port` / `--bypass-ip` 自定义扩展），内置交互式中文菜单与断网自愈（要求 glibc ≥ 2.36）。

| 版本文件 | 架构 | 大小 | 永久最新版直链 |
| :--- | :---: | :---: | :--- |
| `dfhld-linux-x64.tar.gz` | x86_64 (Linux 服务器 / VPS) | 12.0 MB | [立即下载](https://github.com/dongfanghulian/client/releases/latest/download/dfhld-linux-x64.tar.gz) |
| `dfhld-linux-arm64.tar.gz` | ARM64 (树莓派 / 甲骨文 ARM) | 11.7 MB | [立即下载](https://github.com/dongfanghulian/client/releases/latest/download/dfhld-linux-arm64.tar.gz) |

### 3. 软路由 / NAS Docker 镜像版（内置轻量 Web 控制台）

自带 Debian 12 运行环境，**不挑宿主机 glibc/musl**，适配 iStoreOS、OpenWrt、爱快、群晖、威联通、飞牛 NAS、PVE 等；零特权运行（`--cap-drop ALL`），环境变量登录纯内存不落盘。内置免依赖 Web 控制台（默认 `http://<设备IP>:9090`，支持 `DFHL_WEB_PORT` / `DFHL_LISTEN` 自定义端口同机多开、网页热切节点并持久记住、一键暂停/启动代理、实时活跃连接与规则热重载）。

| 版本文件 | 架构 | 大小 | 永久最新版直链 |
| :--- | :---: | :---: | :--- |
| `dfhl-docker-amd64.zip` | amd64 (x86 软路由 / 爱快 / NAS) | 42.1 MB | [立即下载](https://github.com/dongfanghulian/client/releases/latest/download/dfhl-docker-amd64.zip) |
| `dfhl-docker-arm64.zip` | arm64 (R4S/R5S/R6S / 树莓派 / ARM NAS) | 49.6 MB | [立即下载](https://github.com/dongfanghulian/client/releases/latest/download/dfhl-docker-arm64.zip) |

---

## 🍎 iOS 与 macOS 说明

- **iOS**：通过 Apple **TestFlight** 获取最新正式测试版，请关注官网或公告频道获取邀请链接。
- **macOS**：新版本正在同步适配中，发布后将第一时间同步上架本仓库。

---

## 🔐 下载完整性校验（SHA-256）

每个 Release 均附带完整的 `SHA256SUMS.txt`，可在下载后核对文件指纹：

- **Linux / macOS**：
  ```bash
  sha256sum -c --ignore-missing SHA256SUMS.txt
  ```
- **Windows（PowerShell）**：
  ```powershell
  Get-FileHash .\dfhl-Setup.exe -Algorithm SHA256
  ```
