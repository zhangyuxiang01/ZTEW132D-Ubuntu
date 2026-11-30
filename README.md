# W132D · RK3528 · Ubuntu 22.04.1 LTS

**简体中文** ｜ [English](README.en.md)

<p align="center">
  <img src="assets/board-bare.jpg" width="700" alt="W132D 主板">
</p>

<p align="center"><sub>同一块板的原厂状态：散热片、eMMC、Wi-Fi 模块与四个 USB 口的位置对照</sub></p>

### 特点

- **引导链零改动**：`image-head.bin` 与原厂包 SHA256 完全一致，U-Boot、loader、内核 `7.3.6-edge-rockchip64`、DTB、initramfs、GPT 分区表全部沿用上游适配版，起不来时的排查面小很多。
- **随时可回退**：附带原厂整盘备份流程（实测 31,473,577,216 B），刷坏了能刷回 Android 9.0。
- **真机逐项验证**：HDMI、串口、SSH、有线、2.4 GHz / 5 GHz Wi-Fi 全部实测，踩过的坑写进文档而不是留在聊天记录里。
- **不依赖厂商云**：没有云账号绑定，SSH 直连，root 密码自己改。

---

## 实测状态

以下为 2026-11-30 在真机（W132D，2G+32G）上的实测结果：

| 功能 | 状态 | 说明 |
|---|---|---|
| HDMI 文本控制台 | ✅ | 1080p60，`w132d login:` 正常 |
| 串口控制台 | ✅ | 板边 3 pin，115200 8N1 |
| SSH（root 密码登录） | ✅ | `PermitRootLogin yes`，端口 22 |
| 有线 DHCP | ✅ | `eth0`，路由 metric 1024 |
| 无线 2.4 GHz | ✅ | `wlan0` + `wpa_supplicant` |
| 无线 5 GHz | ✅ | 信道 149 / 5745 MHz，实测关联与 DHCP 成功 |
| 红外键表服务 | ⚠️ | 缺键表文件报 `FAILED`，不影响使用，可 disable |
| 桌面环境 | ➖ | 未预装（`ubuntu-base` 无 GUI），可按需自装 XFCE |
| 蓝牙 | ➖ | 驱动在，未做配对配置 |

---

## 硬件规格（实测）

| 项目 | 参数 |
|---|---|
| SoC | Rockchip **RK3528-D**，4×Cortex-A53 |
| 内存 | LPDDR4X **2 GB**（`Linkage LTL4D512M32T2`，512M×32） |
| 存储 | eMMC **32 GB**（`61,472,768` 扇区 ≈ 29.3 GiB 可用） |
| 无线 | **UNISOC UWE5621DS**，802.11ac 2T2R，2.4/5 GHz + BT5 |
| 有线 | 1× RJ45 |
| 显示 | HDMI |
| USB | USB；Type-C  |
| 串口 | 板边排针，115200 8N1 |
| 特殊 | **无 SD 卡槽、无 Reset 针孔**，进下载模式需走 MaskROM（见下文） |

---

## 仓库结构

```
DBW132D/
├─ README.md                本文件（简体中文）
├─ README.en.md             英文版
├─ assets/                  图片原始文件（README 里已内联为 base64，此目录可删）
├─ flash-guide.md           十节刷机全流程（含 WiFi 实测命令）
├─ backup-android.md        整盘备份与恢复
├─ uart-debug.md            串口日志判读、LBA 根因、MaskROM 入口
├─ LICENSE                  MIT（仅覆盖本仓库脚本与文档）
├─ flash/                   刷机包本体
│  ├─ image-head.bin        3,670,016 B  （LBA 0 起：GPT + idbloader）
│  ├─ image-system.bin      2,301,624,320 B（LBA 10240 起：boot + rootfs）
│  └─ loader.bin            547,264 B    （RK3528 DDR + usbplug）
├─ windows-tools/           Windows 图形刷机环境
│  ├─ DriverAssitant/       Rockchip USB 驱动 v5.14
│  └─ RKDevTool/            RKDevTool v2.96 中文版
└─ 
```

---

## 镜像构成与校验

| 项目 | 数值 |
|---|---|
| 版本号 | `20261129.ubuntu2204.2` |
| 整盘镜像大小 | `2,306,867,200` |
| 根文件系统 | Ubuntu 22.04.1 `ubuntu-base` arm64（更新后显示 22.04.5 LTS） |
| 内核 | `7.3.6-edge-rockchip64`（aarch64） |
| 分区 | p1 vfat 512 MiB `armbi_boot`（`D555-947F`）；p2 ext4，首启扩到 eMMC 全容量 |
| 默认账号 | `root` / `1234`（**首次登录请立即改密**） |
| 开机自启 | `systemd-networkd`、`wpa_supplicant@wlan0`、`sshd` |

```text
253c88ec3ad81d8325a3efa8634656532a0a70fcc9509d5077e9d3cf46734737  image-head.bin
b5721d65ddc75d054ba9c034264b8d6091569326daa3d638623b356cb1e79217  image-system.bin
a9d99d180c193d9c168d34bf58a6952b1cdba5bc667a05db04d4c2268895062b  loader.bin
fe6dcaba9fe4acd219ab6165353660f647c3374caba2641449a5980ddf8fe640  flash-manifest.json
```

整盘 `image_sha256`：`6808dc5ff6a4c45ca851bc92d280592eaa0c3e24563abab81963b76689cc0e18`（打包后已通过 `FLASH_DRY_RUN_OK` 自检）。

---

## 刷机

完整流程见 [`flash-guide.md`](flash-guide.md)，这里只给最短路径和最容易踩错的地方。

### 1. 先备份（强烈建议）

按 [`backup-android.md`](backup-android.md) 导出 29.3 GiB 整盘镜像，这是唯一的回厂凭证。

### 2. 进入下载模式

| 设备当前状态 | 做法 |
|---|---|
| 停在 Android LOADER（`2207:350c`） | 在 RKDevTool「Boot」栏选 `loader.bin`，点「下载」 |
| 完全无响应 / 黑屏（`2207:350b` MaskROM） | 短接 SoC 旁 `SARADC_IN0_BOOT`（球位 AA10）对地后上电 |

> 本板**没有 Reset 针孔、没有 SD 卡槽**，。MaskROM 入口细节见 [`uart-debug.md`](uart-debug.md) 第六节。

### 3. 写入两段

在 RKDevTool「下载镜像」页，地址栏是 **LBA 扇区号（512 B），不是字节偏移**：

| 文件 | 地址栏填 | 等价字节偏移 | 长度 |
|---|---|---|---|
| `image-head.bin` | `0x00000000` | 0 | 3,670,016 B |
| `image-system.bin` | `0x00002800` | 5 MiB | 2,301,624,320 B |

`0x00500000` 是**错误值**——那是字节偏移，被当成 LBA 会写到约 2.5 GiB 处，结果启动区仍是 Android 的 U-Boot，串口会看到 `### ERROR ### Please RESET the board`。

### 4. 首次启动

HDMI 或串口出现 `w132d login:`，用 `root` / `1234` 登录（也支持 SSH，等 `eth0` 拿到 IP）。**第一件事改密码**：

```bash
passwd
```

---

## 首次启动后要做的两件事

### 根分区扩容

首启的 `w132d-grow-root` 服务实测会失败，服务本身是 oneshot、脚本里没有 reboot，失败后只是根分区停留 1.6 GB：

```bash
df -h /                     # 若显示 1.6G / 100%，执行下面三条
growpart /dev/mmcblk0 2
resize2fs /dev/mmcblk0p2
df -h /                     # 应为 ≈29G
```

**1.6 GB 一定要先扩，否则后面 `apt install` 会因空间不足半装，表现为“装完桌面进不去”。**

扩完可以把失败的服务关掉，免得每次开机红字：

```bash
systemctl disable w132d-grow-root.service
```

### 有线网络

插网线即 DHCP，`20-wired.network` 匹配 `e*`，`metric 1024`。

---

## WiFi

镜像里没有 NetworkManager，网络由 `systemd-networkd` + `wpa_supplicant` 管理，已预装 `wpasupplicant`、`iw`、`rfkill`。驱动是 `unisoc_wifi`（模块 `sprdwl_ng` + `uwe5622_bsp_sdio`）。

### 扫频并判断频段

```bash
ip link set wlan0 up
iw reg set CN
iw dev wlan0 scan | grep -E 'SSID|signal'
```

`iw scan` 里 `freq` 打在 `SSID` **上面**，要用 `-B8` 往上抓：

```bash
iw dev wlan0 scan | grep -B8 'SSID: 你的WiFi名' | grep -E 'freq|signal'
```

- `freq: 24xx` → 2.4 GHz
- `freq: 5xxx` → 5 GHz（如 5745 = 信道 149）

UWE5621DS 是**双频芯片**，5 GHz 实测可用。`5500~5720 MHz` 在 `country 00` 下因缺 DFS 主模式被禁用，选 **149/153/157/161/165** 即可。

### 连接并取 IP

```bash
wpa_passphrase "你的WiFi名" "你的密码" > /etc/wpa_supplicant/wpa_supplicant-wlan0.conf
systemctl enable --now wpa_supplicant@wlan0
sleep 6
iw dev wlan0 link

printf '[Match]\nName=wlan0\n\n[Network]\nDHCP=yes\n\n[DHCP]\nRouteMetric=2000\n' > /etc/systemd/network/25-wlan0.network
networkctl reload
networkctl reconfigure wlan0
sleep 8
ip -br addr show wlan0
```

`RouteMetric` 必须是 **2000**：本镜像 `eth0` 实测 metric 是 `1024`（不是传统发行版的 100），填 600 会让 WiFi 抢在网线前面。

用 `networkctl reconfigure wlan0` 而不是 `systemctl restart systemd-networkd`——后者会重配 `eth0`，走 SSH 时会断连。

### 验证（拔网线）

```bash
ip route            # 期望 default via 192.168.31.1 dev wlan0 metric 2000
ping -c 3 223.5.5.5
ping -c 3 www.aliyun.com
```

不拔网线时 ping 通的是有线，无法判断 WiFi 是否真能用。

### 实测参数

| 项 | 值 |
|---|---|
| SSID / 频段 | 5 GHz，5745 MHz，信道 149 |
| 信号 | -35 dBm |
| 驱动 | `unisoc_wifi`（`sprdwl_ng` + `uwe5622_bsp_sdio`） |
| DHCP | 网关 `192.168.31.1`，`RouteMetric=2000` |
| 延迟 | `ping 223.5.5.5` ≈ 3.5 ms |

---

## 备份与回滚

- **备份**：RKDevTool「高级功能」→ 起始扇区 `0`、扇区数 `61472768` → 「导出镜像」。实测 31,473,577,216 B。注意：设备必须先在 Boot 栏写 `loader.bin` 才能读 eMMC；扇区数不能带分隔符；输出路径固定为 `RKDevTool\Output\ExportImage.img`。
- **回滚原厂**：把整盘备份按地址 `0x0` 写回，见 [`backup-android.md`](backup-android.md) 末节。
- **回到上游 Debian 13**：用上游 `w132d-flash.zip`，工具相同。

---

## 来源与致谢

- 启动链、内核、DTB、原厂刷机包：[`zte-cloud-computer/w132d-linux-mainline`](https://github.com/zte-cloud-computer/w132d-linux-mainline)
- 用户空间：[Ubuntu Base 22.04.1](https://cdimage.ubuntu.com/ubuntu-base/releases/22.04.1/release/)
- 工具：RKDevTool v2.96、DriverAssitant v5.14（来自 Radxa 公开镜像）

## 许可与免责

- 本仓库的脚本与文档以 MIT 许可发布；Ubuntu 用户空间、U-Boot、内核遵循各自上游许可。
- `COPYING.rkbin` 约束的 Rockchip 专有二进制（DDR init、ATF 等）**不得商用再分发**，仅限个人研究与维修使用。
- 刷机会清空设备数据并改写分区表，请先完成整盘备份。因操作导致的设备损坏、数据丢失由使用者自行承担。

---

## 打赏作者

这套东西是在没有原理图、没有厂商支持、机器变砖，靠反复试错和串口日志啃出来的：一天里刷了十几次机、拆了散热片、抓了完整上电日志、把 U-Boot 的 FIT 结构拆开比对字节，才有了现在能一次点亮的包。文档里的每一条"坑"都是真的踩过。

如果这个镜像帮你省下了几个晚上，或者救活了一台已经准备吃灰的机器，可以请作者喝杯咖啡。
<p align="center">
  <img src="/assets/pay-wechat.jpg" width="240" alt="微信收款码">
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="/assets/pay-alipay.jpg" width="240" alt="支付宝收款码">
</p>

本项目继续以 MIT 发布，不设付费墙，也不会把镜像放到需要付费才能下载的地方。比起打赏，更欢迎你提 issue、补文档、或者把实测结果（尤其是不同批次的 eMMC、内存颗粒和 Wi-Fi 子型号）反馈回来。
