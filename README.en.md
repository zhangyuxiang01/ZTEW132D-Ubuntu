# W132D · RK3528 · Ubuntu 22.04.1 LTS

[简体中文](README.md) ｜ **English**

<p align="center">
  <img src="/assets/board-bare.jpg" width="880" alt="W132D main board with heatsink removed">
</p>

<p align="center"><sub>A · <b>Rockchip RK3528-D</b> (4×Cortex-A53)　　B · <b>LPDDR4X 2 GB</b> (Linkage LTL4D512M32T2)<br>C · <b>eMMC 32 GB</b> (KONSEMI K584GAB0)　　D · <b>Wi-Fi/BT</b> (UNISOC UWE5621DS)</sub></p>

<div align="center">

![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04.1%20LTS-E95420)
![Kernel](https://img.shields.io/badge/Kernel-7.3.6--edge--rockchip64-blue)
![SoC](https://img.shields.io/badge/SoC-RK3528-green)
![Arch](https://img.shields.io/badge/Arch-aarch64-lightgrey)
![Verified](https://img.shields.io/badge/Real%20Hardware-Verified-success)

</div>

## What is this

The ZTE W132D is a carrier-grade cloud terminal: Rockchip RK3528 (4×Cortex-A53), 2 GB LPDDR4X, 32 GB eMMC, HDMI, RJ45, 4×USB, shipped with Android 9.0 and locked to a vendor cloud desktop.

Upstream community project [`zte-cloud-computer/w132d-linux-mainline`](https://github.com/zte-cloud-computer/w132d-linux-mainline) reverse-engineered the boot chain, but only publishes a **Debian 13 (trixie)** disk image — no Ubuntu. This project takes a different route on the same hardware: **keep the vendor-validated boot chain byte-for-byte, replace only the user space with upstream Ubuntu 22.04.1 LTS (arm64)**.

The result is an ordinary arm64 mini server: HDMI console, SSH, `apt install`, 2.4/5 GHz Wi-Fi, no cloud account binding. Good for a bypass gateway, Home Assistant, print server, MQTT gateway or a cross-compile node.

<p align="center">
  <img src="/assets/board-assembled.jpg" width="700" alt="W132D in factory condition with heatsink">
</p>

<p align="center"><sub>Same board in factory condition: heatsink, eMMC, Wi-Fi module and the four USB ports</sub></p>

### Highlights

- **Boot chain untouched** — `image-head.bin` is byte-identical to the original package (same SHA256); U-Boot, loader, kernel `7.3.6-edge-rockchip64`, DTB, initramfs and GPT are all from the vendor-validated upstream build.
- **Always revertible** — a full-disk backup procedure is included (measured 31,473,577,216 B), so you can go back to Android 9.0.
- **Verified on real hardware** — HDMI, serial, SSH, wired Ethernet, 2.4 GHz and 5 GHz Wi-Fi each tested; every pitfall is documented.
- **No vendor cloud** — root password is yours, SSH is direct, nothing calls home.

---

## Verified status

Measured on a real W132D (2 GB + 32 GB) on 2026-11-30:

| Feature | Status | Notes |
|---|---|---|
| HDMI text console | ✅ | 1080p60, `w132d login:` |
| Serial console | ✅ | 3-pin header, 115200 8N1 |
| SSH (root password) | ✅ | `PermitRootLogin yes`, port 22 |
| Wired DHCP | ✅ | `eth0`, route metric 1024 |
| Wi-Fi 2.4 GHz | ✅ | `wlan0` + `wpa_supplicant` |
| Wi-Fi 5 GHz | ✅ | channel 149 / 5745 MHz, association + DHCP OK |
| Rootfs growth | ⚠️ | first-boot service fails; `growpart` + `resize2fs` gives 29 GB |
| IR keymap service | ⚠️ | missing keymap file, harmless, can be disabled |
| Desktop | ➖ | not preinstalled (`ubuntu-base`, no GUI) |
| Bluetooth | ➖ | driver present, not paired |

---

## Hardware

| Item | Detail |
|---|---|
| SoC | Rockchip **RK3528-D**, 4×Cortex-A53 |
| RAM | LPDDR4X **2 GB** (`Linkage LTL4D512M32T2`) |
| Storage | eMMC **32 GB** (61,472,768 sectors ≈ 29.3 GiB usable) |
| Wi-Fi/BT | **UNISOC UWE5621DS**, 802.11ac 2T2R, 2.4/5 GHz + BT5 |
| Video | HDMI |
| USB | USB 2.0; Type-C download port (silkscreen `J2000`) |
| UART | board-edge header, 115200 8N1 |
| Notes | **no SD slot, no reset pinhole** — MaskROM entry required |

---

## Repository contents

```
DBW132D/
├─ README.md                Chinese documentation
├─ README.en.md             this file
├─ flash-guide.md           full flashing procedure (Chinese, with Wi-Fi commands)
├─ backup-android.md        full-disk backup / restore
├─ uart-debug.md            UART log analysis, LBA root cause, MaskROM entry
├─ SHA256SUMS.txt           checksums
├─ assets/                  source photos (embedded as base64 in README; folder optional)
├─ flash/                   image payload
│  ├─ image-head.bin        3,670,016 B  (LBA 0: GPT + idbloader)
│  ├─ image-system.bin      2,301,624,320 B (LBA 10240: boot + rootfs)
│  └─ loader.bin            547,264 B    (RK3528 DDR + usbplug) 
└─ windows-tools/           Rockchip USB driver v5.14 + RKDevTool v2.96

```

---

## Image facts

| Item | Value |
|---|---|
| Version | `20261129.ubuntu2204.2` |
| Disk image size | `2,306,867,200` B (≈2.15 GiB) |
| Rootfs | Ubuntu 22.04.1 `ubuntu-base` arm64 (shows 22.04.5 after apt) |
| Kernel | `7.3.6-edge-rockchip64` (aarch64) |
| Partitions | p1 vfat 512 MiB `armbi_boot` (`D555-947F`); p2 ext4, grows to full eMMC |
| Login | `root` / `1234` — **change it immediately** |
| Services | `systemd-networkd`, `wpa_supplicant@wlan0` (when configured), `sshd` |

```text
253c88ec3ad81d8325a3efa8634656532a0a70fcc9509d5077e9d3cf46734737  image-head.bin
b5721d65ddc75d054ba9c034264b8d6091569326daa3d638623b356cb1e79217  image-system.bin
a9d99d180c193d9c168d34bf58a6952b1cdba5bc667a05db04d4c2268895062b  loader.bin
```

Whole-disk `image_sha256`: `6808dc5ff6a4c45ca851bc92d280592eaa0c3e24563abab81963b76689cc0e18`.

---

## Flashing

Full procedure: [`flash-guide.md`](flash-guide.md) (Chinese). The short version:

1. **Back up first** — see [`backup-android.md`](backup-android.md), 29.3 GiB full-disk dump.
2. **Enter download mode** — from Android LOADER (`2207:350c`) load `loader.bin` in RKDevTool's Boot field and click Download; from a dead device short `SARADC_IN0_BOOT` (ball AA10) to GND and power on to reach MaskROM (`2207:350b`).
3. **Write two segments** — the address field is **LBA sectors (512 B)**, not byte offsets:

| File | Address | Byte offset | Size |
|---|---|---|---|
| `image-head.bin` | `0x00000000` | 0 | 3,670,016 B |
| `image-system.bin` | `0x00002800` | 5 MiB | 2,301,624,320 B |

`0x00500000` is **wrong** — it is a byte offset; entering it makes the system segment land near 2.5 GiB and the serial console will print `### ERROR ### Please RESET the board`.

4. **First boot** — `w132d login:` appears on HDMI or serial; log in as `root` / `1234`, then run `passwd` first.

### Grow the root partitions (required)

The first-boot `w132d-grow-root` service fails on this image, so the rootfs stays at 1.6 GB:

```bash
growpart /dev/mmcblk0 2
resize2fs /dev/mmcblk0p2
df -h /                              # expect ≈29G
systemctl disable w132d-grow-root.service
```

**Do this before installing anything large**, otherwise `apt` half-installs and the desktop never starts.

---

## Wi-Fi

No NetworkManager in the image: `systemd-networkd` + `wpa_supplicant` manage networking (`wpasupplicant`, `iw`, `rfkill` preinstalled). Driver: `unisoc_wifi` (`sprdwl_ng` + `uwe5622_bsp_sdio`).

```bash
ip link set wlan0 up
iw reg set CN
iw dev wlan0 scan | grep -E 'SSID|signal'
iw dev wlan0 scan | grep -B8 'SSID: YourSSID' | grep -E 'freq|signal'   # freq is ABOVE the SSID line

wpa_passphrase "YourSSID" "YourPassword" > /etc/wpa_supplicant/wpa_supplicant-wlan0.conf
systemctl enable --now wpa_supplicant@wlan0

printf '[Match]\nName=wlan0\n\n[Network]\nDHCP=yes\n\n[DHCP]\nRouteMetric=2000\n' > /etc/systemd/network/25-wlan0.network
networkctl reload
networkctl reconfigure wlan0
ip -br addr show wlan0
```

Notes:

- `RouteMetric` must be **2000**: this image's `eth0` uses metric `1024` (not the classic 100), so 600 would put Wi-Fi ahead of the cable.
- Prefer `networkctl reconfigure wlan0` over `systemctl restart systemd-networkd` — the latter reconfigures `eth0` and drops your SSH session.
- The UWE5621DS is dual-band; 5 GHz works. Channels 52–64 and 100–144 are DFS-disabled under `country 00`, use **149/153/157/161/165**.
- Verify by **unplugging the Ethernet cable**, otherwise you are only testing the wire:

```bash
ip route            # expect: default via 192.168.31.1 dev wlan0 metric 2000
ping -c 3 223.5.5.5
```

Measured: 5 GHz / 5745 MHz / channel 149 / −35 dBm / ~3.5 ms to 223.5.5.5.

---

## Known issues

| Issue | Cause | Fix |
|---|---|---|
| `Failed to start W132D grow root filesystem` | first-boot growth fails | manual `growpart` + `resize2fs`, then disable the service |
| `Failed to start Load W132D IR keymap` | keymap file missing | harmless, disable it |
| Black HDMI after flashing, no link LED | system segment written to 2.5 GiB | reflash at LBA `0x00002800` |
| UART stops at `### ERROR ### Please RESET the board` | Android U-Boot + OP-TEE still in the boot area | same, verify LBA 16384 SHA256 |
| 5 GHz fails with `failed to set freq` | DFS channel | use 149–165 |
| Repeated `reason=15` | router uses WPA3 / 802.11w | set pure WPA2-AES |
| Desktop won't start after install | rootfs never grown, apt half-installed | grow first, then `apt -f install` |

---

## Backup & rollback

- Backup: RKDevTool → Advanced → start sector `0`, sector count `61472768` → Export. Output path is fixed to `RKDevTool\Output\ExportImage.img`; the sector count must be plain digits (`61,472,768` gets truncated to `61`). Device must have `loader.bin` loaded first, or eMMC reads fail.
- Rollback to Android: write the dump back at address `0x0`.
- Back to upstream Debian 13: use upstream `w132d-flash.zip`, same tools.

---

## Building

`build/` scripts run inside WSL2 (Ubuntu) with `qemu-user-static` + binfmt: `01_prepare.sh`, `06_build_rootfs.sh`, `08_chroot.sh`, `09_finish.sh`, `10_package.sh`, plus `12_diag_boot.sh` / `13_fix_base.sh` / `14_repack.sh` for troubleshooting. `fitdump.py` and `strscan.py` analyse FIT structures and embedded strings.

Key lesson: copy BSP files from a **whitelist**. Overwriting whole directories such as `/usr/bin` with Debian binaries silently breaks Ubuntu's glibc dependencies (1,299 files in our case).

---

## Credits & license

- Boot chain, kernel, DTB, original package: [`zte-cloud-computer/w132d-linux-mainline`](https://github.com/zte-cloud-computer/w132d-linux-mainline)
- User space: [Ubuntu Base 22.04.1](https://cdimage.ubuntu.com/ubuntu-base/releases/22.04.1/release/)
- Tools: RKDevTool v2.96, DriverAssitant v5.14 (from Radxa public images)

Scripts and documentation are MIT licensed. Ubuntu, U-Boot and the kernel keep their upstream licenses. Rockchip proprietary binaries covered by `COPYING.rkbin` (DDR init, ATF) must not be redistributed commercially. Flashing wipes the device — back it up first; use at your own risk.

---

## Support the author

This image was reverse-engineered without schematics or vendor support — dozens of reflashes, a stripped heatsink, full UART logs and byte-level FIT comparisons went into making it boot on the first try. Every "pitfall" in these docs was hit for real.

If this saved you a few evenings, you can buy the author a coffee:

<p align="center">
  <img src="/assets/pay-wechat.jpg" width="240" alt="WeChat Pay QR">
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="/assets/pay-alipay.jpg" width="240" alt="Alipay QR">
</p>

Donations are entirely optional and unlock nothing: the project stays MIT-licensed with no paywall. Issues, documentation fixes and hardware reports (other eMMC/RAM batches, Wi-Fi variants) are more valuable than money.
