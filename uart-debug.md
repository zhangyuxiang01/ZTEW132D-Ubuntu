# W132D 串口诊断与恢复 · UART Debug & Recovery（2026-11-30 更新）

现场：`ubuntu2204.2` 包已刷写（RKDevTool 两段 100%），接 HDMI 黑屏、网口灯不亮、路由器无 IP、RKDevTool 找不到设备。已用 USB-TTL 抓到完整上电日志，并拍了主板照片。

---

## 一、日志判读（结论已收敛）

| 关键行 | 含义 |
|---|---|
| `U-Boot SPL 2026.10_armbian-… (Nov 28 2026 - 11:27:59 +0000)` | 这是 `image-head.bin` 里的 SPL，head 段已写入；SoC/内存初始化正常（LPDDR4、2 GiB、1056 MHz） |
| `Trying to boot from MMC1` | SPL 从板级 U-Boot 标记为 mmc1 的设备加载第二阶段。该板已确认无 SD 卡槽；mmc 编号需按板级配置判断，不能按其他 Rockchip 板的编号推断 |
| `## Checking hash(es) for config conf / atf-1 / uboot / fdt / atf-2 / atf-3 / optee … OK` | 加载到的 FIT 是 **7 个条目、含 optee** |
| `BL31: v2.3():v2.3-841-g719d9b1c8:derrick.huang` / `BL31: Built : 17:46:19, Sep 30 2024` | 跑的是厂商 ATF（2024-09-30 构建） |
| `No OPTEE provided by BL2 boot loader` / `Error initializing runtime service opteed_fast` | BL31 说 BL2 没给它 OP-TEE 镜像 |
| `U-Boot 2017.09 (Nov 21 2025 - 14:45:12 +0800), Build: jenkins-ha_w132d-3` | 第二阶段是**厂商 Android 的 U-Boot 2017.09** |
| `optee check api revision fail: -1.0` → `### ERROR ### Please RESET the board` | 该 U-Boot 编了 OP-TEE 客户端，查 TEE 版本拿不到（SMC_UNK），直接 hang（已确认：停住不重启） |

**与本地镜像逐字节核对的结果：**

| 项目 | 自建包里的 | 设备实际跑的 |
|---|---|---|
| 第二阶段 U-Boot | `U-Boot 2026.10_armbian-2026.10-S5508-Pa034-H1b0f-V279f-Bd0d2-R448a (Nov 28 2026 11:27:59)` | `U-Boot 2017.09 (Nov 21 2025) jenkins-ha_w132d-3` |
| u-boot.itb 的 FIT | `u-boot / atf-1 / atf-2 / atf-3 / fdt-1`，配置节点 `config-1`，**无 optee**；位置 = 镜像偏移 `0x300000`（磁盘 8 MiB / sector 16384） | `conf / atf-1 / uboot / fdt / atf-2 / atf-3 / optee` |

在 2.3 GB 的 `image-system.bin` 里全文搜索 `2017.09`、`jenkins-ha_w132d`、`derrick.huang`、`v2.3-841`，命中数 **0**。

**根因现在可以从刷机地址定位：RKDevTool 把 `0x00500000` 当作 LBA 扇区号，而不是字节偏移。** 镜像清单要求 `image-system.bin` 从 LBA 10240（十六进制 `0x2800`，即字节偏移 5 MiB）开始；此前日志显示它被写到 LBA `0x500000`（约 2.5 GiB）。因此第 64 扇区附近的 `image-head.bin` 已更新，启动 U-Boot 所在的第 16384 扇区却仍是 Android 原版 FIT。这个位置错位与串口里“新 SPL + 旧 Android U-Boot”完全吻合。设备在 U-Boot 的 OP-TEE 检查处停止，Linux 内核尚未加载，所以 HDMI 黑屏、网口灯不亮与 rootfs 中的 `udev/kmod` 无关。

---

## 二、现在按顺序做

### 第 1 步：用 Reset 针孔进入 MaskROM

1. 设备断电，按住 USB 3.0 口旁的 Reset 针孔。
2. 保持按住时接通设备电源，并用 USB 数据线直连电脑；约 5 秒后松开。
3. 确认 RKDevTool 显示 MASKROM。使用可传数据的线并直连电脑，不经 Hub。

若 USB 3.0 口连接后电脑完全没有设备变化：先断开设备电源和 USB，再改用主板照片中标注的 Type-C J2000 数据口重试同一上电顺序；一次只接一条 USB 线。Windows 设备管理器在连接前后都打开，观察「通用串行总线设备」和「其他设备」是否刷新。

- 出现未知设备或硬件 ID 含 `VID_2207`：多半已枚举但驱动未绑定。以管理员身份运行 `windows-tools\DriverAssitant\DriverInstall.exe`，先卸载旧驱动，再安装；拔插后重新进入 MaskROM。
- 出现 `Rockchip USB Device` / RKDevTool 显示 MASKROM：设备已被识别，可继续加载 loader。
- 两个接口、已知可传数据的线、电脑直连端口都没有任何设备变化：这不是单纯安装驱动能解决的；先不要短接主板，记录尝试的接口/线材及串口是否重新输出启动日志。

如果按正确时序仍无法枚举 MaskROM，先停止操作。不要按通用经验短接 SPI/eMMC 引脚或撕导热垫；未知点位短接可能损坏主板，需先有这块板的电路图和明确测点。

### 第 2 步：按 LBA 地址重刷

在 RKDevTool「下载镜像」页选择 EMMC，勾选「强制按地址写」，Loader 选择 `flash\loader.bin`。按下表配置并勾选两行：

| 镜像 | 地址栏（LBA 扇区） |
|---|---:|
| `image-head.bin` | `0x00000000` |
| `image-system.bin` | `0x00002800` |

地址栏每单位为 512 字节。`0x2800 × 512 = 0x500000` 字节（5 MiB）；不要把字节偏移 `0x00500000` 填入地址栏。它会被当作扇区号，导致系统段写到约 2.5 GiB 处，留下原 Android U-Boot。

### 第 3 步：读回验证启动链

高级功能中读取 LBA `16384`、`1544` 个扇区，文件 SHA-256 应为 `9d1eb9a58898f448fe89349527f79900d011970cd495542794c2b1c8613a49ce`（`u-boot.itb`，790528 字节）。也可回读 LBA `0`、`7168` 个扇区，核对 `image-head.bin` 的 SHA-256：`253c88ec3ad81d8325a3efa8634656532a0a70fcc9509d5077e9d3cf46734737`。验证通过后重启；预期串口显示 `U-Boot 2026.10_armbian` 并继续加载内核。

---

## 三、回滚

整盘备份 `w132d-android-full.img`（31,473,577,216 字节）已确认成功：MASKROM → 载 `loader.bin` → `rkdeveloptool wl 0 w132d-android-full.img`（Linux/WSL2+usbipd）即可回 Android。

---

## 四、下一步反馈

按 `0x00002800` 地址重刷后，请回传新的串口日志（从 `Trying to boot from MMC1` 起到内核启动处），并说明读回 LBA `16384` 的 SHA-256 是否匹配。若 RKDevTool 仍无法识别 MaskROM，再提供当前设备管理器的 USB 设备名称和所用接口/线材。

---

## 五、CLK 短接与无 USB 枚举处理

目前提供的照片只能辨认 SoC、LPDDR 和 eMMC 的大致位置，不能确认 CLK 网络、串联电阻或可短接测试点。万用表测到 0 V 或不接地也不能证明某焊点就是 CLK。此前按“逐颗试短接”或挑 eMMC 供电件的做法没有板级原理图或实测依据，已撤下：**不要短接电阻/过孔/芯片引脚，也不要挑磁珠、电感或 0 Ω 电阻。**误判可能损坏 RK3528、eMMC 或供电电路。

### 先按 W132D 已记录的按键时序重试

1. 设备完全断电，并拔掉 USB 线。
2. 按住 USB 3.0 接口旁的 Reset 针孔。
3. 保持按住时接通设备电源，并用确认可传数据的 USB 线直连电脑；等待约 5 秒再松开。
4. 打开 Windows 设备管理器，观察连接前后是否出现 Rockchip 设备或未知 USB 设备。W132D 项目当前恢复指南给出的设备 ID 为 `2207:350c`；若有设备出现但驱动异常，再处理驱动。
5. 若仍完全没有 USB 设备变化，断电后换一根已验证的数据线和电脑直连 USB 口重试；一次只接一条 USB 线。记录所用板端接口、线材、电脑端口，以及串口是否仍输出启动日志。

项目安装指南使用 Reset 针孔配合上电进入下载模式；恢复指南建议无 USB 设备时检查数据线、端口、供电和按键时序。当前资料没有给出这块 W132D 主板的 CLK 短接点，因此此处不提供猜测焊点。

参考：[W132D 安装指南](https://github.com/zte-cloud-computer/w132d-linux-mainline/blob/main/docs/install.md)、[恢复与故障排查](https://github.com/zte-cloud-computer/w132d-linux-mainline/blob/main/docs/recovery.md)。

---

## 六、改走 SARADC_IN0_BOOT：RK3528 有专用的 MaskROM 引导脚

Rockchip RK3528A 硬件设计指南里明确写：**`SARADC_IN0_BOOT`（球位 AA10）对地短路即可进入 MaskROM**，"无需再通过短接 EMMC_CLK/DATA 进入 MaskROM"；该脚用不同上下拉电阻组合定义 LEVEL1~LEVEL10 十种引导顺序。厂商文档里的 "Reset 针孔" 本质就是把这个 ADC 分压点拉低。
参考：[RK3528A 设计指南摘录与实机验证贴](https://forum.armbian.com/topic/30276-help-dq08-rk3528-4go-ram-64go-ssd-cant-boot-with-multitool-with-photos/)、[RK3528 MaskROM 找点讨论](https://forum.armbian.com/topic/60659-h20-pro-rk3528-m16-r6b-l3-v10-bricked-after-writing-u-boot-to-emmc-need-maskrom-pins/)、[Rockchip Maskrom 通用指南](https://rockchips.net/rockchip-maskrom-mode/)。

### 找点判据（不要盲短，按这三条筛）

1. 位置：**SoC（RK3528-D）四周**的分压电阻网络 / 圆形测试焊盘，不在 eMMC 旁边。
2. 电压：正常上电（板子照常 hang），万用表直流档测该点到 GND，应读到 **0.3~2.5 V 的稳定中间电压**（既不是 0 V 也不是 3.3 V）；这正是 ADC 分压后的引导电平。
3. 结构：该点另一端应接到一串 **两个 0402 电阻（一上一下分压）**，且与 SoC 引脚相连；成对的金色测试焊盘里，一个通 GND、另一个是分压点。

### 操作

1. 断电，镊子夹住**分压点**并搭到 GND（等于按下 Reset），保持；
2. 保持短接的同时接电源 + 插 Type-C 数据线，约 3~5 秒后松开；
3. 设备管理器出现 `Rockchip USB Device`（`2207:350b`）= MaskROM；此时串口**不会**再打印 SPL（BootROM 已经停住），这是正常现象。

> 只短"中间电压 + 分压网络"那个点。读到 0 V 的、读到 1.8/3.3 V 的、以及 DDR 附近的 0.6 V 参考点都不要碰。
