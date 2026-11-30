# 中兴 W132D 刷 Ubuntu 22.04.1 步骤（Flash Guide）

适用：RK3528 / 2G+32G / 原厂 Android 9.0。刷完是 Ubuntu 22.04.1 LTS arm64 命令行系统，SSH 可用；根分区首次启动的自动扩容实测会失败，需按第六节手动 `growpart` 扩到整块 eMMC。

**前置条件：已经按 `backup-android.md` 完成整盘备份。** 没有备份不要往下做。

---

## 一、准备

- USB-A **数据线**（能传数据的），直连电脑后置 USB2.0 口，不经 Hub。
- 原装电源；刷写全程不断电。
- 关闭杀毒软件对 `RKDevTool.exe` 的拦截（部分安全软件会拦写盘工具）。

## 二、装驱动

1. 运行 `windows-tools\DriverAssitant\DriverInstall.exe`。
2. 先点 **“驱动卸载”**（清掉旧版），再点 **“驱动安装”**。
3. 完成后拔插一次 USB，设备管理器里应出现 `Rockchip USB Device`。

## 三、进入下载模式

1. 设备断电。
2. 顶针按住 USB 3.0 接口旁的 Reset 针孔不放。
3. 保持按住时接通设备电源，并用 USB 数据线直连电脑（不经 Hub）。
4. 约 5 秒后松开。
5. 打开 `windows-tools\RKDevTool\RKDevTool.exe`，状态栏应显示 **“发现一个 MASKROM 设备”** 或 **“LOADER 设备”**。

## 四、装载 loader（关键一步）

1. 切到 **“高级功能”** 页。
2. 顶部 **Boot** 栏点 `...`，选 `flash\loader.bin`。
3. 点右侧 **“下载”**，右侧日志出现下载成功（`Download Boot Success` 之类）。

这步是把 RK3528 的 usbplug 装进设备内存。**不做这一步，后面读、写都可能失败**——Android 自带的 LOADER 只支持写，不支持读。

## 五、写入镜像

1. 切到 **“下载镜像”** 页。
2. 点 **“清空”**。这个版本自带别的板子的默认配置（`rk3588.cfg` + `SPI NOR` 行），必须清掉。
3. 表格空白处**右键 → 添加项**，填第 1 行：
   - 勾选最左复选框
   - **存储**：`EMMC`
   - **地址**：`0x00000000`
   - **名字**：`head`
   - **路径**：`flash\image-head.bin`
4. 再右键加第 2 行：
   - **存储** `EMMC`
   - **地址** `0x00002800`
   - **路径** `flash\image-system.bin`
5. 底部 **`Loader:`** 右侧 `...` 选 `flash\loader.bin`。
6. 勾选 **“强制按地址写”**。
7. 点 **“执行”**，日志区显示写入进度，2.3 GB 约 5~10 分钟。

**RKDevTool 地址栏使用 LBA 扇区号（每扇区 512 字节），不是字节偏移。** `image-system.bin` 应从第 10240 扇区写入，即 `0x2800`；它对应字节偏移 `0x500000`（5 MiB）。不要把字节偏移 `0x00500000` 原样填入地址栏，否则它会被解释为 LBA `0x500000`，系统段将写到错误位置，旧 U-Boot 仍留在启动位置。设备保留区为第 7168 至 10239 扇区，`image-system.bin` 的正确起始位置正好在其后。

## 六、首次启动

1. 写入完成后断开 USB，断电重新上电。
2. HDMI 接显示器 + USB 键盘。**首次启动要加载 DRM 等模块，HDMI 出画面可能要 40~90 秒**，期间黑屏属正常，别急着判定失败。
3. 登录：`root` / `1234`（HDMI + 键盘直连）；或插网线等 40~90 秒，在路由器里找新 IP，`ssh root@<设备IP>`。**SSH 能进就说明系统正常，显示问题可以后面单独排查。**
4. 确认扩容：

   ```bash
   df -h /
   ```

   正常应显示约 29 GB。若仍是 1.6 G，手动：

   ```bash
   sudo growpart /dev/mmcblk0 2
   sudo resize2fs /dev/mmcblk0p2
   ```

   > **实测（2026-11-30）**：本版镜像首启的 `w132d-grow-root.service` 会报 `FAILED`，根分区停在 1.6 G，必须按上面两条手动扩容。扩容成功后把失败的服务关掉，避免每次开机红字：`systemctl disable w132d-grow-root.service`。**务必在装桌面/装大包之前完成扩容**，否则 `apt` 会因空间不足半装。

5. 改密码、建普通用户：

   ```bash
   passwd
   adduser yourname
   usermod -aG sudo yourname
   ```

6. 更新：

   ```bash
   sudo apt update && sudo apt -y upgrade
   ```

## 七、网络（有线 + 无线）

### 7.1 有线

插网线即 DHCP，无需配置。`/etc/systemd/network/20-wired.network` 匹配 `e*` 网卡，`systemd-networkd` 已开机自启。

### 7.2 无线（WiFi）

本镜像**没有 NetworkManager**，网络由 `systemd-networkd` + `wpa_supplicant` 管理（已预装 `wpasupplicant`、`iw`、`rfkill`），驱动是 UWE5621DS（双频 802.11ac 2T2R，模块名 `uwe5622_bsp_sdio` / `sprdwl_ng`，实测 2.4 GHz 与 5 GHz 均可关联）。全部命令用 root 执行。

**第 1 步：确认无线网卡在位**

```bash
ip -br link | grep -i wl      # 期望看到 wlan0
rfkill list                   # 看 Soft/Hard blocked 是否为 no
iw dev                        # 列出 phy / wlan0
dmesg | grep -iE 'sprdwl|uwe5621|wlan' | tail -20
```

- 没有 `wlan0`：先 `rfkill unblock all`，再 `ip link set wlan0 up`；仍没有就 `modprobe sprdwl_ng`，然后重启看 `dmesg`。
- `rfkill` 显示 `Hard blocked: yes`：说明射频被硬开关关掉，先解除再继续。

**第 1.5 步：先扫频，再判断是 2.4G 还是 5G（实测必做）**

```bash
ip link set wlan0 up
iw reg set CN
iw dev wlan0 scan | grep -E 'SSID|signal'
```

选中目标 SSID 后查它的频段。注意 `iw scan` 里 `freq` 打在 `SSID` 的**上面**，必须往上抓：

```bash
iw dev wlan0 scan | grep -B8 'SSID: 你的WiFi名' | grep -E 'freq|signal|SSID'
```

- `freq: 24xx`（如 2437 = 信道 6）→ 2.4 GHz；
- `freq: 5xxx`（如 5745 = 信道 149）→ 5 GHz。

本板 UWE5621DS 是**双频芯片**（802.11ac 2T2R，2.4/5 GHz），实测 5 GHz 可正常关联，不必强制回 2.4 GHz。5 GHz 段 `5500~5720 MHz` 在 `country 00` 下因缺 DFS 主模式是 `disabled`，选 **149/153/157/161/165** 这些非 DFS 信道即可：

```bash
iw phy phy0 info | grep -E 'Band [0-9]|\* 5[0-9]{3} MHz' | head -40
```

如果扫描结果里同名 SSID 有 2.4G/5G 两个 BSS，可在配置里用 `bssid=` 锁定具体热点，避免连到 2.4G：

```bash
echo "bssid=XX:XX:XX:XX:XX:XX" >> /etc/wpa_supplicant/wpa_supplicant-wlan0.conf
```

**第 2 步：写连接配置**

```bash
mkdir -p /etc/wpa_supplicant
cat > /etc/wpa_supplicant/wpa_supplicant-wlan0.conf <<'EOF'
ctrl_interface=/run/wpa_supplicant
update_config=1
country=CN

network={
    ssid="你的WiFi名"
    key="你的WiFi密码"
}
EOF
chmod 600 /etc/wpa_supplicant/wpa_supplicant-wlan0.conf
```

不想在文件里留明文密码，就改用：

```bash
wpa_passphrase "你的WiFi名" "你的WiFi密码" >> /etc/wpa_supplicant/wpa_supplicant-wlan0.conf
```

（`wpa_passphrase` 只生成 `network{}` 段，`ctrl_interface` 那三行仍需手写在前。）

**第 3 步：启动 wpa_supplicant（按网卡命名为 wlan0）**

```bash
systemctl enable --now wpa_supplicant@wlan0
systemctl status wpa_supplicant@wlan0 --no-pager
```

**第 4 步：让 networkd 给 wlan0 分配地址**

```bash
printf '[Match]\nName=wlan0\n\n[Network]\nDHCP=yes\n\n[DHCP]\nRouteMetric=2000\n' > /etc/systemd/network/25-wlan0.network
networkctl reload
networkctl reconfigure wlan0
sleep 8
ip -br addr show wlan0
networkctl status wlan0 | head -20
```

**`RouteMetric` 必须填 2000，不能填 600**：本镜像里 `eth0` 实测 DHCP 路由 metric 是 **1024**（不是传统 Ubuntu 的 100），填 600 会让 WiFi 抢在网线前面。填 2000 才是"插网线走有线、拔线自动切 WiFi"。

成功后 `networkctl status wlan0` 关键几行应为：

```
Network File: /etc/systemd/network/25-wlan0.network
State: routable (configured)
WiFi access point: DJZ-2
Address: 192.168.31.180 (DHCP4 via 192.168.31.1)
Gateway: 192.168.31.1
```

`State` 若还是 `degraded (unmanaged)`、`Network File: n/a`，说明 `25-wlan0.network` 没写进去或 `Match` 段写成了 `Name=wl*` 匹配不到，重做本步。

> 优先用 `networkctl reconfigure wlan0` 而不是 `systemctl restart systemd-networkd`——后者会重配 eth0，若你正走 SSH 会瞬间断连。

**第 5 步：验证**

```bash
iw dev wlan0 link                 # 必须看到 Connected to ... 与 freq: 5745 才算关联成功
ip -br addr show wlan0            # 应拿到 192.168.x.x
ping -c 3 223.5.5.5               # 能通说明 DNS/路由正常
ping -c 3 www.aliyun.com
systemctl --failed                # 确认没有失败的单元
```

**最关键的一步：拔掉网线再测**，否则 ping 通的是有线，WiFi 是否真能用无法判断：

```bash
ip route                          # 默认路由应变为 default via 192.168.31.1 dev wlan0 metric 2000
ping -c 3 223.5.5.5
ping -c 3 www.aliyun.com
```

`iw dev wlan0 link` 显示 `Not connected`，用 `wpa_cli -i wlan0 status` 看 `wpa_state`：`SCANNING` → 还没扫到；`4WAY_HANDSHAKE` / `DISCONNECTED` → 多半是密码或加密方式问题。

**第 6 步：常见问题**

| 现象 | 处理 |
|---|---|
| 扫不到自家 WiFi | 路由器先开 **2.4 GHz**，并设成 **WPA2-PSK / AES**；这颗 UWE5621DS 驱动对 WPA3(SAE)、802.11w 支持有限，先关掉 |
| 反复 `4WAY_HANDSHAKE` | 密码错、或路由器是 WPA/WPA2 混合 + TKIP，改成纯 WPA2-AES |
| 有 `wlan0` 但连不上 | `iw reg set CN`，确认 `country=CN` 已写进配置文件 |
| 5G 连不上、日志报 `failed to set freq` | 确认目标是 149/153/157/161/165 非 DFS 信道；`5500~5720` 在这套驱动下是 `disabled` |
| `networkctl status` 显示 `degraded (unmanaged)` | `25-wlan0.network` 没生效或 `Match` 写错，重新 `networkctl reload && networkctl reconfigure wlan0` |
| 拿到 IP 但不是 WiFi 的 | `ip -br addr` 看 eth0 是否还在线；拔网线再测 |
| 重启后不自动连 | `systemctl is-enabled wpa_supplicant@wlan0` 与 `systemctl is-enabled systemd-networkd` 必须都是 `enabled` |
| 想用 `nmcli`/图形界面 | `apt install network-manager` 后 **必须先停掉 networkd 与 wpa_supplicant@wlan0**（`systemctl disable --now systemd-networkd wpa_supplicant@wlan0`），两套管理器同时跑会互相抢网卡 |
| 无线 MAC 与机身标签不一致 | 正常，MAC 按 SoC OTP 派生 |

> 无线与有线同时在线时，按 `RouteMetric` 决定默认路由：本镜像 `eth0` 实测 `metric 1024`，`wlan0` 设 `2000`，插网线走有线、拔线自动切 WiFi。
>
> 镜像预置的 `/etc/resolv.conf` 固定为 `223.5.5.5` / `119.29.29.29`（没装 systemd-resolved），所以 `networkctl status` 里 DHCP 下发的 `DNS: 192.168.31.1` 不会自动生效；想用路由器 DNS，直接改这个文件即可。

> **实测记录（2026-11-30，W132D 8#）**：驱动 `unisoc_wifi`（`sprdwl_ng` + `uwe5622_bsp_sdio`），连 `DJZ-2` 5 GHz / 5745 MHz / 信道 149 / BSSID `c8:bf:4c:bd:79:89`，信号 -35 dBm，`wpa_supplicant@wlan0` 一遍过，DHCP 拿到 `192.168.31.180/24`，网关 `192.168.31.1`，ping 223.5.5.5 延迟 3.5 ms。5 GHz 可用，无需退回 2.4 GHz。

### 7.3 只想用图形界面连 WiFi（需先装桌面）

本镜像基于 `ubuntu-base`，**没有桌面环境**，HDMI 上只有文本登录（`w132d login:`），所以不存在"点一下就连 WiFi"的界面。要图形化，必须先装桌面和 NetworkManager——而装包需要网络，因此顺序是**先插网线，再装桌面，之后全部用图形界面操作**。

**第 1 步：插网线联网（无需配置，DHCP 自动），确认能装包**

```bash
ping -c 3 223.5.5.5
```

**第 2 步：装轻量桌面 + 图形网络管理（2 GB 内存建议 XFCE，不要装完整 GNOME）**

```bash
apt update
apt install -y xfce4 xfce4-terminal lightdm network-manager network-manager-gnome fonts-noto-cjk
```

**第 3 步：把网络管理权从 networkd 交给 NetworkManager（关键，别两套并存）**

```bash
systemctl disable --now systemd-networkd wpa_supplicant@wlan0
systemctl enable --now NetworkManager
systemctl status NetworkManager --no-pager
```

**第 4 步：重启，走图形界面**

```bash
reboot
```

HDMI 上会出现 lightdm 登录界面，登录后（建议先用 `adduser` 建一个普通用户，不要长期用 root 桌面）：

1. 桌面右上角/托盘出现网络图标（`nm-applet`）；
2. 点图标 → 选择你的 WiFi SSID → 输入密码 → 连接；
3. 连上后图标变成信号格，`ping` 或浏览器验证即可。

**第 5 步：图形界面的常见问题**

| 现象 | 处理 |
|---|---|
| 托盘没有网络图标 | 会话里手动起 `nm-applet &`；或确认已装 `network-manager-gnome` 并 `systemctl status NetworkManager` 正常 |
| 连不上、反复要密码 | 路由器改 **WPA2-PSK / AES**，关掉 WPA3(SAE) 和 802.11w；先连 2.4 GHz |
| 装完桌面后有线也不通 | 说明 networkd 没完全停掉：`systemctl is-enabled systemd-networkd` 应为 `disabled` |
| 桌面卡顿 | 2 GB 内存 + Lima GPU，用 XFCE + 关闭合成特效（设置 → 窗口管理器微调 → 关闭合成） |

> 如果现场没有网线、又不想用命令行，只能先借手机 USB 网络共享或临时用 7.2 的命令行方式连一次 WiFi 把桌面装上；装好之后就可以全程用图形界面。

## 八、必读限制

- 内核固定 `7.3.6-edge-rockchip64`，不随 `apt upgrade` 更新。
- **不要**再添加原项目的 Debian APT 源（那是 trixie 包，会把 jammy 系统装坏）。
- 2 GB 内存别装 `ubuntu-desktop`（GNOME）；要图形界面选 `xfce4`/`lxqt`，并开 zram。
- 音频、红外、软待机等板级服务是“原样搬运”，未逐项验证。
- 首次开机会生成 machine-id、扩容分区，多花 1~2 分钟属正常。

## 九、失败排查

| 现象 | 原因 | 处理 |
|---|---|---|
| HDMI 长时间无信号 | 旧版镜像缺 `udev/kmod`，DRM 模块没加载 | 用当前版（`ubuntu2204.2`）重刷；本版已修 |
| 有画面但没有登录提示 | 缺 `util-linux`（无 agetty） | 同上，用当前版重刷 |
| 状态栏一直是 LOADER，读取/写入失败 | 没装载 loader | 回第四节，Boot 选 `loader.bin` 点“下载”；或进 MaskROM 后重试 |
| “执行”立刻报失败 | 存储列写成 SPI NOR / 地址错 | 两行都改 `EMMC`，LBA 地址用 `0x0` 与 `0x2800` |
| 写入中途断开 | 线材、供电、Hub | 换数据线、直连后置 USB2.0、用原装电源，重进下载模式重刷 |
| 刷完不开机 | 用户空间问题 | 刷回原厂整盘备份，或刷 `w132d-flash.zip`（Debian 稳定版） |

## 十、回滚

- **回原厂 Android**：RKDevTool 高级功能 → 起始扇区 `0` → 选整盘备份 → 执行（详见 `backup-android.md`）。
- **回 Debian**：刷 `E:\work\RK3528\w132d-flash.zip`。
