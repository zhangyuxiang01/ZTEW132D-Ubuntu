# 备份原厂 Android 9.0（W132D / RK3528）· Backup & Restore

**已实测成功。** 这台设备 eMMC 是 SAMSUNG 30019 MB，整盘备份大小 `31,473,577,216` 字节（≈29.3 GiB）。

## 为什么这样备

不进 Android 系统里拷文件，而是让芯片进入 **MaskROM / LOADER**，用 Rockchip 工具把 eMMC **从 0 扇区到最后 1 字节原样读出**。这样拿到的是完整镜像：GPT/parameter、uboot、trust、boot、vendor、system、userdata，以及 7168~10240 扇区的 vendor storage / RKSS 全在里面。不需要 root，也不依赖 Android 能否开机，恢复时原样写回即可。

## 设备参数（本次实测）

| 项目 | 值 |
|---|---|
| 颗粒 | SAMSUNG |
| 容量 | Flash Size 30019 MB |
| 总扇区 | `0x3aa0000` = **61,472,768** |
| 备份大小 | 61,472,768 × 512 = **31,473,577,216** 字节 |

## 一、准备

- USB-A **数据线**（能传数据的），直连后置 USB2.0 口，不经 Hub。
- 存放备份的盘：**NTFS 或 exFAT**，可用空间 ≥ 32 GB（FAT32 存不下 29 GB 单文件）。
- 原装电源，全程不断电。29 GB 读取约 20~40 分钟（USB2 实际 15~25 MB/s）。

## 二、装驱动、进下载模式

1. 运行 `windows-tools\DriverAssitant\DriverInstall.exe`：先“驱动卸载”，再“驱动安装”。
2. 设备断电，顶针按住 Reset 针孔，保持按住插 USB，再上电，5~10 秒后松开。
3. 打开 `windows-tools\RKDevTool\RKDevTool.exe`。

## 三、装载 loader（成败关键）

1. 切到 **“高级功能”** 页，储列表选 **`2. EMMC`**。
2. 顶部 **Boot** 栏点 `...`，选 `flash\loader.bin`，点 **“下载”**。
3. 日志出现 loader 下载成功才可以继续。

> 设备停在 Android 自带的 LOADER 模式时，`读取Flash信息` 会直接报红失败——因为那个 loader 不支持读。必须换成包里配套的 `loader.bin`，或真正进 MaskROM。

## 四、读信息、填参数

1. 点 **“读取Flash信息”**，右侧应输出：

   ```
   Manufacturer: SAMSUNG
   Flash Size:   30019MB
   Total Sector: 0x3aa0000
   ```

2. **起始扇区**：`0`
3. **扇区数**：`61472768`

   必须**连续输入纯数字**，不能带逗号或空格。输入 `61, 472, 768` 会被截成 `61`，导出的文件只有 31 KB。也可以写十六进制 `0x3AA0000`。

## 五、导出

1. 点 **“导出镜像”**。
2. 这一版**不能自选保存路径**，固定输出到 `windows-tools\RKDevTool\Output\ExportImage.img`。
3. 导出完成后立刻把这个文件改名 `w132d-android-full.img`，**移动**到 NTFS/exFAT 盘。
4. 核对大小，必须精确等于 `31,473,577,216` 字节（资源管理器显示 29.3 GB）。小于这个数说明被截断，重来。

## 六、留档（重要）

1. 算校验值（29 GB 约 3~5 分钟）：

   ```powershell
   Get-FileHash -LiteralPath "X:\w132d-android-full.img" -Algorithm SHA256
   ```

2. **存两份**：本机一份 + 移动硬盘/网盘一份。这个文件是唯一的“回厂”凭证。
3. 同目录写一个 `w132d-设备信息.txt`：型号、序列号、MAC、原固件版本号、备份日期、SHA256。
4. 自己的照片、文档请在刷机**前**在 Android 里拷到 U 盘或网盘 —— 整盘镜像不方便单独取文件。

## 七、恢复原厂 Android

**RKDevTool（图形）**

1. 进下载模式，高级功能页 Boot 选 `flash\loader.bin` 点“下载”。
2. 起始扇区填 `0`；**不要点“擦除扇区”或“擦除所有”**。切到“下载镜像”页按地址写：
   - 存储 `EMMC`，地址 `0x00000000`，路径选 `w132d-android-full.img`，勾“强制按地址写”，执行。
3. 写完后断电重上电，第一次开机走 Android 初始化，时间偏长属正常。

**rkdeveloptool（命令行，Linux/WSL）**

```bash
cd DBW132D/flash
T=tools/linux-amd64/rkdeveloptool
sudo $T db loader.bin
sudo $T wl 0 /盘/w132d-android-full.img
sudo $T rd
```

## 八、注意事项

- **先备份，再刷 Ubuntu。** 刷机包会跳过 7168~10240 扇区，但整盘备份才是最稳的退路。
- 不要点 `擦除所有` / `擦除扇区` / `清空扇区号` 做“清理”，擦完只剩 Loader 能用。
- 备份文件别放 FAT32 盘。
- 读取中途失败（线松、断电）直接重跑同一流程即可，重复读取不会损坏数据。
