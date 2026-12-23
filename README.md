# Nordmende / Onvo / Saba Smart TV (`TP.SK706S.PC822` / `m7332`) — Clean Firmware Partition Backups & Recovery

> 🇹🇷 **[Türkçe açıklama için buraya tıklayın (README.tr.md)](README.tr.md)**

Clean, **non-personal** raw eMMC partition backups (`.img.gz` + `SHA256SUMS.txt`) and recovery reference for AOSP Android 11 (`userdebug`) CVTE StarkOS Smart TVs built on the **`TP.SK706S.PC822`** (`m7332` / `MT9632EAATAF`) mainboard (**Nordmende**, **Onvo**, **Saba**, **Sunny**, etc., customer `ONVO`, `SW_414`, panel `PANDA_CC500PV6D`).

## Download Firmware Partition Backups

➡️ **[Download `v1.0.0` from GitHub Releases](https://github.com/Kerem4838/nordmende-m7332-cvte-tv-guide/releases/tag/v1.0.0)** (~138 MB compressed)

| File | Size | Partition Purpose |
|---|---|---|
| `MBOOT.img.gz` / `MBOOTBAK.img.gz` | 1.4 MB each | Bootloader & backup |
| `boot.img.gz` | 8.3 MB | Linux kernel + ramdisk |
| `recovery.img.gz` | 15 MB | Android Recovery |
| `dtb.img.gz` | 13 KB | Device Tree Blob |
| `optee.img.gz` | 5.1 MB | Trusted Execution Environment (TEE) |
| `armfw.img.gz` | 121 KB | ARM firmware |
| `RTPM.img.gz` | 22 KB | Power management firmware |
| `tvconfig.img.gz` | 9.5 MB | CVTE / MTK TV config |
| `project_id.img.gz` | 24 KB | Panel & project ID |
| `cusdata.img.gz` | 2.7 MB | Customer (`ONVO`) customization |
| `linux_rootfs_a.img.gz` | 47 MB | Low-level Linux rootfs |
| `tvservice.img.gz` | 43 MB | TV hardware services |
| `3rd_a.img.gz` | 5.6 MB | System/3rd-party extensions |
| `SHA256SUMS.txt` | 1.2 KB | Integrity checksums |

Verify integrity after downloading:
```bash
sha256sum -c SHA256SUMS.txt
```

- **Excluded for privacy & device safety:** `tvcertificate`, `ciplus`, `eeprom_a`, `factorydata`, `factory_a`, `MPOOL`, `userdata`, `cha`, `chb`, `dvbsdb_a`, `schedpvr`.
- **Not a direct FAT32 USB package:** These are raw eMMC dumps for UART/eMMC recovery and reference — they cannot be dropped onto a FAT32 USB drive as `allupgrade706_...bin` without MBoot repacking.
- **Not included yet:** `super` (`system` + `vendor` + `product` + `odm`, ~2.1 GB raw).

> [!CAUTION]
> **CRITICAL WARNING:** **NEVER disable or uninstall the stock launcher (`com.cvte.tv.launcher.space`) on this CVTE firmware!**
> Because this firmware lacks a Direct Boot / `FallbackHome` fallback, disabling `com.cvte.tv.launcher.space` causes Android to find **no `HOME` activity** during boot (`No activity found`), leaving the TV **permanently stuck on the boot animation (bootloop)**.

---

## 1. Hardware & Firmware Specifications

| Property | Value |
|---|---|
| **Model** | `NORDMENDE SMART TV` (`MD_CVTE_OVERSEA_MT9632EAATAF_11_0_1P5GB_STARKOS`) |
| **Mainboard (CVTE)** | `TP.SK706S.PC822` (Customer: `ONVO`, Version: `SW_414`, Baseline: `3.4.0`) |
| **SoC / CPU** | MediaTek `m7332` / `MT9632EAATAF` (4× ARMv7 `armv7l`) |
| **GPU** | Mali-G52 |
| **ABI / Architecture** | **32-bit only (`armeabi-v7a`, `armeabi`)** — `arm64-v8a` APKs will NOT install |
| **RAM / Storage** | 1.5 GB DDR (~1.3 GB usable + 500 MB zRAM/Swap) / 8 GB eMMC (`/data` ~2.8 GB) |
| **OS** | Android 11 (API / SDK `30`, Build `RP1A.200720.011`, `userdebug/dev-keys`) |
| **Linux Kernel** | `Linux 4.19.116+ #1 SMP PREEMPT armv7l` |
| **Panel (this unit)** | `PANDA_CC500PV6D` (50" 4K) |
| **Tuner** | `TUNER_EDU-12908INPRA` / `TUNER_RAFAEL_RT710` (DVB-S) |
| **USB Recovery Filename** | `allupgrade706_an11_8GB_1P5GB_ref52.bin` *(must match your panel!)* |

---

## 2. Hidden Service Menu Codes

Enter these sequences using the TV remote:

- **`MENU → 6 6 8 6`**: Debug / Developer menu (**ADB Enable: ON** is located here)
- **`MENU → Left → Up → Left → Up → Back`**: Factory / Service menu
- **`MENU → 7 9 0 5`**: BISS Key menu
- **`MENU → 1 1 4 8`**: License / Certificate menu
- **Super Password:** `4711`

---

## 3. ADB & Root Access

After enabling `MENU → 6 6 8 6` → `Debug` → `ADB Enable: ON`:

- ADB listens over TCP port **`5555`** and **persists across reboots** (`persist.service.adb.enable=1`, `persist.adb.tcp.port=5555`).
- Because the build is `userdebug`, **`adb root` works out of the box**:

```bash
adb connect <TV_IP>:5555
adb -s <TV_IP>:5555 root
adb -s <TV_IP>:5555 shell id
# uid=0(root) gid=0(root) context=u:r:xu:s0
```

### Why USB-ADB Does NOT Work

In `/vendor/etc/init/hw/init.m7332.usb.rc`, CVTE explicitly commented out USB OTG device mode:

```rc
on property:sys.usb.config=adb
    start adbd
    setprop sys.usb.state ${sys.usb.config}
    ## cvte del start
    ## exec - root system drmrpc -- /vendor/bin/usb_otg_agent device
    ## cvte del.
```

Therefore, USB-to-PC ADB is not possible; interactive shell access is only available via **Network ADB (Wi-Fi / Ethernet)** or hardware **UART (`ttyS0`, `115200` baud)**.

---

## 4. Boot Animation Hang (Bootloop) Recovery Guide — Without Factory Reset

If `com.cvte.tv.launcher.space` was disabled, the TV gets stuck on the boot animation and Wi-Fi may not connect yet. **Do NOT factory reset** (factory resetting some CVTE builds can cause a soft-brick). If ADB was previously enabled, you can recover the TV over **Ethernet** with zero data loss!

### Requirements
- A Linux PC (or any router/PC with DHCP)
- An **Ethernet cable** connected directly between the TV and your router (easiest) or directly between your Linux PC and the TV
- `adb` (and `dnsmasq` if connecting directly PC ↔ TV)

### Step 1: Connect TV via Ethernet & Get Its IP

**Option A (Easiest — via Router):** Plug an Ethernet cable from your home router into the TV, power-cycle the TV, and check your router's DHCP client list for the TV's IP.

**Option B (Direct Ethernet Cable: Linux PC ↔ TV):**

```bash
# Find your Ethernet interface name (e.g. eno1 or eth0)
nmcli dev status

# Temporarily unmanage it so NetworkManager does not flush the static IP
sudo nmcli dev set eno1 managed no
sudo ip link set eno1 up
sudo ip addr replace 10.42.0.1/24 dev eno1

# Start a temporary DHCP-only server
sudo dnsmasq --bind-interfaces --interface=eno1 --port=0 \
  --dhcp-range=10.42.0.10,10.42.0.50,12h \
  --dhcp-leasefile=/tmp/tv_dhcp.leases --log-dhcp
```

Unplug the TV for 5 seconds and plug it back in. Within 20–40 seconds, check the assigned IP:

```bash
cat /tmp/tv_dhcp.leases
# Example: ... <MAC> 10.42.0.28 * ...
```

### Step 2: Connect via ADB and Re-Enable the Stock Launcher

```bash
adb connect 10.42.0.28:5555

# Re-enable stock launcher and set it as default HOME
adb -s 10.42.0.28:5555 shell "pm enable com.cvte.tv.launcher.space"
adb -s 10.42.0.28:5555 shell "cmd package set-home-activity --user 0 com.cvte.tv.launcher.space/.MainActivity"

# Disable any problematic 3rd-party launcher (e.g. Projectivy)
adb -s 10.42.0.28:5555 shell "pm disable-user --user 0 com.spocky.projengmenu"

# Clean up leftover accessibility / notification listener entries
adb -s 10.42.0.28:5555 shell "settings delete secure enabled_accessibility_services; settings put secure accessibility_enabled 0"
adb -s 10.42.0.28:5555 shell "settings delete secure enabled_notification_listeners"

# Launch HOME immediately (or reboot)
adb -s 10.42.0.28:5555 shell "am start -a android.intent.action.MAIN -c android.intent.category.HOME"
```

### Step 3: Clean Up Linux PC Network (if Option B was used)

```bash
sudo pkill -x dnsmasq
sudo ip addr del 10.42.0.1/24 dev eno1
sudo nmcli dev set eno1 managed yes
sudo rm -f /tmp/tv_dhcp.leases
```

---

## 5. Packages You MUST Keep Enabled

- **`com.cvte.tv.launcher.space`**: Must stay enabled (disabling causes bootloop).
- **`com.cvte.tvservice` / `com.cvte.tv.api.impl` / `com.cvte.tv.setting` / `com.mediatek.tv.service`**: Required for Live TV (DTV/ATV), HDMI inputs, and hardware settings.
- **Note on GMS / Play Store:** `/vendor/tvconfig/menu_config_xml/cvte_white_black_list.ini` contains `[disableinlivetv]`, so CVTE automatically toggles `com.google.android.gms` and `com.android.vending` to save RAM during Live TV.

---

## 6. App Sideloading & `scrcpy` Tips

- **APK compatibility:** Choose **32-bit (`armeabi-v7a`)** APKs targeting **Android 11 (SDK 30) or lower**. Split APKs (`.apks`/`.xapk`) must be extracted and installed via `adb install-multiple *.apk`.
- **`scrcpy`:** This TV lacks an `opus` audio encoder, so default `scrcpy` fails on audio initialization. Use:
  ```bash
  # Video only (most reliable)
  scrcpy -s <TV_IP>:5555 --no-audio -m 1280 --max-fps=30

  # With AAC audio
  scrcpy -s <TV_IP>:5555 --audio-codec=aac -m 1280 --max-fps=30
  ```
- **Live TV (DTV) Binder note:** CVTE switches inputs via `TvApiService` Binder (`ITvApiManager` tx `27` → `ITVApiSystemInputSourceAidl` tx `3`) rather than standard Android TV TIF (`content://android.media.tv/...`).

---

## 7. Firmware Partition Backups (Releases)

Clean, **non-personal** raw partition backups (`.img.gz` + `SHA256SUMS.txt`) are attached in the **[GitHub Releases](../../releases)** section:

- Included: `MBOOT`, `MBOOTBAK`, `dtb`, `optee`, `armfw`, `RTPM`, `project_id`, `tvconfig`, `boot`, `recovery`, `linux_rootfs_a`, `3rd_a`, `tvservice`, `cusdata`
- **Excluded for privacy & device safety:** `tvcertificate`, `ciplus`, `eeprom_a`, `factorydata`, `factory_a`, `MPOOL`, `userdata`, `cha`, `chb`, `dvbsdb_a`, `schedpvr`

*(Note: Raw partition dumps are for UART/eMMC recovery and reverse-engineering reference — they are not directly flashable as a FAT32 `allupgrade706_...bin` USB package without MBoot repacking.)*

---

## 8. eMMC Partition Layout (`mmcblk0`)

| Partition | Device | Notes |
|---|---|---|
| `MBOOT` / `MBOOTBAK` | `mmcblk0p1` / `p5` | Bootloader & backup |
| `MPOOL` | `mmcblk0p2` | MBoot environment variables |
| `tvcertificate` | `mmcblk0p3` | DRM / HDCP / CI+ certificates (**never wipe**) |
| `eeprom_a` | `mmcblk0p4` | Board / panel calibration |
| `project_id` | `mmcblk0p6` | Panel & project ID |
| `tvconfig` | `mmcblk0p7` | CVTE / MTK TV config |
| `cusdata` | `mmcblk0p8` | Customer (`ONVO`) customization |
| `misc` | `mmcblk0p9` | Boot/recovery flags |
| `recovery` | `mmcblk0p10` | Android Recovery |
| `boot` | `mmcblk0p11` | Linux kernel + ramdisk |
| `optee` / `armfw` / `RTPM` | `mmcblk0p12`–`p14` | TEE & power management firmware |
| `dtb` | `mmcblk0p15` | Device Tree Blob |
| `linux_rootfs_a` | `mmcblk0p16` | Low-level Linux rootfs |
| `3rd_a` / `3rd_rw` | `mmcblk0p17` / `p19` | System/3rd-party extensions |
| `tvservice` | `mmcblk0p18` | TV hardware services |
| `ciplus` / `dvbsdb_a` | `mmcblk0p20` / `p21` | CI+ & DVB-S database |
| `cha` / `chb` | `mmcblk0p22` / `p23` | Channel lists |
| `upgrade` | `mmcblk0p24` | OTA / upgrade staging |
| `schedpvr` | `mmcblk0p25` | PVR schedules |
| `factorydata` / `factory_a` | `mmcblk0p26` / `p29` | Factory data |
| `super` | `mmcblk0p27` | Dynamic partitions (`system`, `vendor`, `product`, `odm`) |
| `cache` | `mmcblk0p28` | Cache (~870 MB) |
| `userdata` | `mmcblk0p30` | User data & apps (~2.8 GB) |
