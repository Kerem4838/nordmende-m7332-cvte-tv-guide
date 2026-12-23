> 🇬🇧 **[Read in English (README.md)](README.md)**

# Nordmende / Onvo / Saba Smart TV (`TP.SK706S.PC822` / `m7332`) — Temiz Firmware Bölüm Yedekleri & Kurtarma

Bu depo, **`TP.SK706S.PC822`** (`m7332` / `MT9632EAATAF`) anakartlı AOSP Android 11 (`userdebug`) CVTE StarkOS televizyonlar (**Nordmende**, **Onvo**, **Saba**, **Sunny** vb., müşteri `ONVO`, `SW_414`, panel `PANDA_CC500PV6D`) için **kişisel veri içermeyen temiz ham eMMC bölüm yedeklerini** ve kurtarma bilgilerini barındırır.

## Firmware Bölüm Yedeklerini İndir

➡️ **[GitHub Releases `v1.0.0` sürümünden indirin](https://github.com/Kerem4838/nordmende-m7332-cvte-tv-guide/releases/tag/v1.0.0)** (sıkıştırılmış ~138 MB)

| Dosya | Boyut | Açıklama |
|---|---|---|
| `MBOOT.img.gz` / `MBOOTBAK.img.gz` | 1.4 MB (her biri) | Bootloader ve yedeği |
| `boot.img.gz` | 8.3 MB | Linux çekirdeği + ramdisk |
| `recovery.img.gz` | 15 MB | Android Recovery |
| `dtb.img.gz` | 13 KB | Device Tree Blob |
| `optee.img.gz` | 5.1 MB | Güvenli ortam (TEE) |
| `armfw.img.gz` | 121 KB | ARM firmware |
| `RTPM.img.gz` | 22 KB | Güç yönetimi firmware |
| `tvconfig.img.gz` | 9.5 MB | CVTE / MTK TV yapılandırması |
| `project_id.img.gz` | 24 KB | Panel ve proje kimliği |
| `cusdata.img.gz` | 2.7 MB | Müşteri (`ONVO`) özelleştirme |
| `linux_rootfs_a.img.gz` | 47 MB | Alt seviye Linux rootfs |
| `tvservice.img.gz` | 43 MB | TV donanım servisleri |
| `3rd_a.img.gz` | 5.6 MB | Sistem / 3. parti eklentiler |
| `SHA256SUMS.txt` | 1.2 KB | Bütünlük doğrulama özetleri |

İndirdikten sonra bütünlüğü doğrulamak için:
```bash
sha256sum -c SHA256SUMS.txt
```

- **Gizlilik ve cihaz güvenliği için hariç tutulanlar:** `tvcertificate`, `ciplus`, `eeprom_a`, `factorydata`, `factory_a`, `MPOOL`, `userdata`, `cha`, `chb`, `dvbsdb_a`, `schedpvr`.
- **Doğrudan FAT32 USB flash paketi değildir:** Bu dosyalar UART/eMMC kurtarma ve referans amaçlı ham bölüm yedekleridir; MBoot paketlemesi olmadan FAT32 USB belleğe `allupgrade706_...bin` gibi atılıp doğrudan yüklenemez.
- **Henüz eklenmeyen:** `super` (`system` + `vendor` + `product` + `odm`, ham ~2.1 GB).

> [!CAUTION]
> **EN ÖNEMLİ UYARI:** Bu cihazda stok başlatıcı olan **`com.cvte.tv.launcher.space` paketini kesinlikle devre dışı bırakmayın (disable) veya kaldırmayın!**
> Sistemde `FallbackHome` / Direct Boot uyumlu yedek bir başlatıcı bulunmadığı için `com.cvte.tv.launcher.space` kapatıldığında Android açılışta `HOME` aktivitesi bulamaz (`No activity found`) ve TV **boot animasyonunda sonsuza kadar takılı kalır**.

---

## 1. Donanım ve Yazılım Özellikleri

| Özellik | Değer |
|---|---|
| **Model** | `NORDMENDE SMART TV` (`MD_CVTE_OVERSEA_MT9632EAATAF_11_0_1P5GB_STARKOS`) |
| **Anakart (CVTE)** | `TP.SK706S.PC822` (Customer: `ONVO`, Sürüm: `SW_414`, Baseline: `3.4.0`) |
| **İşlemci / SoC** | MediaTek `m7332` / `MT9632EAATAF` (4× ARMv7 `armv7l`) |
| **GPU** | Mali-G52 |
| **Mimari (ABI)** | **Sadece 32-bit (`armeabi-v7a`, `armeabi`)** — `arm64-v8a` APK'lar kurulmaz |
| **RAM / Depolama** | 1.5 GB DDR (kullanılabilir ~1.3 GB + 500 MB zRAM/Swap) / 8 GB eMMC (`/data` ~2.8 GB) |
| **İşletim Sistemi** | Android 11 (API / SDK `30`, Build ID `RP1A.200720.011`, `userdebug/dev-keys`) |
| **Linux Çekirdeği** | `Linux 4.19.116+ #1 SMP PREEMPT armv7l` |
| **Panel (bu örnekte)** | `PANDA_CC500PV6D` (50" 4K) |
| **Tuner** | `TUNER_EDU-12908INPRA` / `TUNER_RAFAEL_RT710` (DVB-S) |
| **USB Recovery Dosya Adı** | `allupgrade706_an11_8GB_1P5GB_ref52.bin` *(panel uyumu zorunludur!)* |

---

## 2. Gizli Servis Menü Kodları

Kumanda üzerinden aşağıdaki tuş kombinasyonları çalışır:

- **`MENU → 6 6 8 6`**: Geliştirici / Debug menüsü (**ADB Enable: ON** buradan açılır)
- **`MENU → Sol → Yukarı → Sol → Yukarı → Geri`**: Fabrika / Servis menüsü
- **`MENU → 7 9 0 5`**: BISS Key menüsü
- **`MENU → 1 1 4 8`**: Lisans / Sertifika menüsü
- **Süper Şifre:** `4711`

---

## 3. ADB ve Root Erişimi

`MENU → 6 6 8 6` → `Debug` → `ADB Enable: ON` açıldıktan sonra:

- TV ağ üzerinden **`5555`** portunda ADB dinler ve bu ayar yeniden başlatmalarda **kalıcıdır** (`persist.service.adb.enable=1`, `persist.adb.tcp.port=5555`).
- Yazılım `userdebug` olduğu için doğrudan **root** erişimi verir:

```bash
adb connect <TV_IP>:5555
adb -s <TV_IP>:5555 root
adb -s <TV_IP>:5555 shell id
# uid=0(root) gid=0(root) context=u:r:xu:s0
```

### USB üzerinden ADB neden çalışmıyor?

`/vendor/etc/init/hw/init.m7332.usb.rc` dosyasında CVTE tarafından USB OTG `device` modu bilinçli olarak kapatılmıştır:

```rc
on property:sys.usb.config=adb
    start adbd
    setprop sys.usb.state ${sys.usb.config}
    ## cvte del start
    ## exec - root system drmrpc -- /vendor/bin/usb_otg_agent device
    ## cvte del.
```

Bu yüzden USB kablo ile bilgisayardan ADB bağlantısı yapılamaz; etkileşimli erişim yalnızca **Ağ ADB (Wi-Fi / Ethernet)** veya donanımsal **UART (`ttyS0`, `115200` baud)** üzerinden mümkündür.

---

## 4. Boot Animasyonunda Takılma (Bootloop) Kurtarma Rehberi (Sıfırlamadan)

`com.cvte.tv.launcher.space` devre dışı bırakıldığında TV boot animasyonunda takılır ve Wi-Fi henüz bağlanmayabilir. **Fabrika sıfırlaması yapmadan** (bazı CVTE cihazlarda sıfırlama soft-brick riski taşır) Ethernet üzerinden TV'yi kurtarabilirsiniz.

### Gerekenler
- Linux bilgisayar (veya DHCP sunucusu çalıştırabilen herhangi bir PC / yönlendirici)
- Bilgisayar ile TV arasına doğrudan bağlanan **Ethernet kablosu** (veya TV'yi doğrudan modeme Ethernet ile bağlamak)
- `adb` ve (doğrudan PC'ye bağlıysa) `dnsmasq`

### Adım 1: TV'yi Ethernet ile bağla ve IP ver

**Yöntem A (En kolay):** TV'yi doğrudan ev modemine Ethernet kablosuyla bağlayın, modem arayüzünden TV'nin aldığı IP'yi görün.

**Yöntem B (Doğrudan Linux PC ↔ TV kablosu ile):**

```bash
# Ethernet arayüz adını kontrol et (ör. eno1 veya eth0)
nmcli dev status

# NetworkManager'ın IP'yi sıfırlamasını geçici olarak durdur
sudo nmcli dev set eno1 managed no
sudo ip link set eno1 up
sudo ip addr replace 10.42.0.1/24 dev eno1

# Geçici DHCP sunucusu başlat
sudo dnsmasq --bind-interfaces --interface=eno1 --port=0 \
  --dhcp-range=10.42.0.10,10.42.0.50,12h \
  --dhcp-leasefile=/tmp/tv_dhcp.leases --log-dhcp
```

TV'yi fişten çekip tekrar takın. 20–40 saniye içinde TV IP alacaktır:

```bash
cat /tmp/tv_dhcp.leases
# Örnek çıktı: ... <MAC> 10.42.0.28 * ...
```

### Adım 2: ADB ile bağlan ve stok launcher'ı geri aç

```bash
adb connect 10.42.0.28:5555

# Stok launcher'ı yeniden etkinleştir ve varsayılan HOME yap
adb -s 10.42.0.28:5555 shell "pm enable com.cvte.tv.launcher.space"
adb -s 10.42.0.28:5555 shell "cmd package set-home-activity --user 0 com.cvte.tv.launcher.space/.MainActivity"

# Sorun çıkaran 3. parti launcher varsa devre dışı bırak (ör. Projectivy)
adb -s 10.42.0.28:5555 shell "pm disable-user --user 0 com.spocky.projengmenu"

# Artık erişilebilirlik / bildirim dinleyici kayıtlarını temizle
adb -s 10.42.0.28:5555 shell "settings delete secure enabled_accessibility_services; settings put secure accessibility_enabled 0"
adb -s 10.42.0.28:5555 shell "settings delete secure enabled_notification_listeners"

# Ana ekranı hemen başlat veya yeniden başlat
adb -s 10.42.0.28:5555 shell "am start -a android.intent.action.MAIN -c android.intent.category.HOME"
```

### Adım 3: Linux PC ağ temizliği (Yöntem B kullanıldıysa)

```bash
sudo pkill -x dnsmasq
sudo ip addr del 10.42.0.1/24 dev eno1
sudo nmcli dev set eno1 managed yes
sudo rm -f /tmp/tv_dhcp.leases
```

---

## 5. Dokunulmaması Gereken Paketler & İpuçları

- **`com.cvte.tv.launcher.space`**: Kesinlikle açık kalmalı (bootloop sebebi).
- **`com.cvte.tvservice` / `com.cvte.tv.api.impl` / `com.cvte.tv.setting` / `com.mediatek.tv.service`**: Canlı TV (DTV/ATV), HDMI girişleri ve donanım ayarları için zorunlu.
- **Not (GMS / Play Store):** `/vendor/tvconfig/menu_config_xml/cvte_white_black_list.ini` içinde `[disableinlivetv]` kuralı vardır; CVTE canlı TV'de RAM kazanmak için `com.google.android.gms` ve `com.android.vending` paketlerini otomatik yönetir.

### Animasyon Hızlandırma
```bash
adb -s <TV_IP>:5555 shell "
settings put global window_animation_scale 0.5
settings put global transition_animation_scale 0.5
settings put global animator_duration_scale 0.5
"
```

---

## 6. Uygulama Kurulumu & `scrcpy` İpuçları

- **APK seçimi:** Cihaz **32-bit (`armeabi-v7a`)** ve **Android 11 (SDK 30)** olduğu için:
  - `arm64-v8a`-only APK'lar kurulmaz (`INSTALL_FAILED_NO_MATCHING_ABIS`).
  - `minSdk >= 31` isteyen APK'lar kurulmaz (`INSTALL_FAILED_OLDER_SDK`).
  - Split APK (`.apks` / `.xapk`) dosyaları doğrudan `adb install` ile değil, zipten çıkarılıp `adb install-multiple *.apk` ile kurulmalıdır.
- **`scrcpy` kullanımı:** TV'de `opus` ses kodlayıcısı bulunmadığı için varsayılan `scrcpy` komutu ses hatasıyla düşer. Doğru kullanım:
  ```bash
  # Sadece görüntü (en kararlı)
  scrcpy -s <TV_IP>:5555 --no-audio -m 1280 --max-fps=30

  # Ses ile denemek için
  scrcpy -s <TV_IP>:5555 --audio-codec=aac -m 1280 --max-fps=30
  ```
- **Canlı TV (DTV) teknik notu:** CVTE yazılımında standart Android TV TIF (`content://android.media.tv/...`) yerine `TvApiService` Binder arayüzü (`ITvApiManager` tx `27` → `ITVApiSystemInputSourceAidl` tx `3`) üzerinden kaynak değişimi yapılır.

---

## 7. eMMC Bölüm Tablosu (`mmcblk0`)

Referans amaçlı tam bölüm listesi (`/dev/block/by-name`):

| Bölüm | Aygıt | Açıklama |
|---|---|---|
| `MBOOT` / `MBOOTBAK` | `mmcblk0p1` / `p5` | Bootloader ve yedeği |
| `MPOOL` | `mmcblk0p2` | MStar/MTK boot ortam değişkenleri |
| `tvcertificate` | `mmcblk0p3` | DRM / HDCP / CI+ sertifikaları (**asla silmeyin**) |
| `eeprom_a` | `mmcblk0p4` | Panel / kart kalibrasyon verisi |
| `project_id` | `mmcblk0p6` | Panel & proje kimliği |
| `tvconfig` | `mmcblk0p7` | CVTE/MTK TV yapılandırması |
| `cusdata` | `mmcblk0p8` | Müşteri (ONVO) özelleştirme verisi |
| `misc` | `mmcblk0p9` | Boot/recovery komut bölümü |
| `recovery` | `mmcblk0p10` | Android Recovery |
| `boot` | `mmcblk0p11` | Linux çekirdeği + ramdisk |
| `optee` / `armfw` / `RTPM` | `mmcblk0p12`–`p14` | Güvenli ortam (TEE) & güç yönetimi firmware |
| `dtb` | `mmcblk0p15` | Device Tree Blob |
| `linux_rootfs_a` | `mmcblk0p16` | Alt seviye Linux rootfs |
| `3rd_a` / `3rd_rw` | `mmcblk0p17` / `p19` | 3. parti/sistem eklentileri |
| `tvservice` | `mmcblk0p18` | TV donanım servisleri |
| `ciplus` / `dvbsdb_a` | `mmcblk0p20` / `p21` | CI+ ve uydu (DVB-S) veritabanı |
| `cha` / `chb` | `mmcblk0p22` / `p23` | Kanal listesi |
| `upgrade` | `mmcblk0p24` | OTA / yükseltme alanı |
| `schedpvr` | `mmcblk0p25` | PVR kayıt zamanlayıcı |
| `factorydata` / `factory_a` | `mmcblk0p26` / `p29` | Fabrika ayarları |
| `super` | `mmcblk0p27` | Dinamik bölümler (`system`, `vendor`, `product`, `odm`) |
| `cache` | `mmcblk0p28` | Önbellek (~870 MB) |
| `userdata` | `mmcblk0p30` | Kullanıcı verileri & uygulamalar (~2.8 GB) |

---

## 8. Stok Sistem Paketleri Listesi

<details>
<summary>Tüm ön yüklü sistem paketlerini göster (`pm list packages -s`)</summary>

```text
android
android.ext.services
android.ext.shared
com.android.backupconfirm
com.android.bluetooth
com.android.captiveportallogin
com.android.certinstaller
com.android.companiondevicemanager
com.android.cts.ctsshim
com.android.cts.priv.ctsshim
com.android.documentsui
com.android.dreams.basic
com.android.dynsystem
com.android.externalstorage
com.android.hotspot2.osulogin
com.android.htmlviewer
com.android.inputdevices
com.android.inputmethod.latin
com.android.keychain
com.android.localtransport
com.android.location.fused
com.android.modulemetadata
com.android.networkstack
com.android.networkstack.permissionconfig
com.android.networkstack.tethering
com.android.networkstack.tethering.inprocess.rro
com.android.networkstack.tethering.rro
com.android.packageinstaller
com.android.pacprocessor
com.android.permissioncontroller
com.android.printspooler
com.android.providers.calendar
com.android.providers.contacts
com.android.providers.downloads
com.android.providers.media
com.android.providers.media.module
com.android.providers.settings
com.android.providers.tv
com.android.providers.userdictionary
com.android.proxyhandler
com.android.se
com.android.sharedstoragebackup
com.android.shell
com.android.soundpicker
com.android.statementservice
com.android.systemui
com.android.traceur
com.android.vending
com.android.vpndialogs
com.android.wallpaperbackup
com.android.wallpaperpicker
com.android.webview
com.android.wifi.resources
com.android.wifi.resources.rro
com.cvte.fac.menu
com.cvte.factory.at
com.cvte.factory.service
com.cvte.license.at
com.cvte.settings
com.cvte.tv.api.impl
com.cvte.tv.burn
com.cvte.tv.globalui
com.cvte.tv.launcher.space
com.cvte.tv.launcher.space.skin
com.cvte.tv.media
com.cvte.tv.pictorial
com.cvte.tv.provision
com.cvte.tv.remotedebug
com.cvte.tv.setting
com.cvte.tv.steward
com.cvte.tv.systemupgrade
com.cvte.tv.taskmanager
com.cvte.tv.tools
com.cvte.tv.ucservice
com.cvte.tvservice
com.google.android.apps.restore
com.google.android.apps.wellbeing
com.google.android.ext.shared
com.google.android.feedback
com.google.android.gms
com.google.android.gms.location.history
com.google.android.gsf
com.google.android.onetimeinitializer
com.google.android.partnersetup
com.google.android.syncadapters.contacts
com.mediatek.android.boot.appsplashscreen
com.mediatek.android.leanbacklauncher.partnercustomizer
com.mediatek.androidbox
com.mediatek.bootvideo
com.mediatek.loadingequalizer
com.mediatek.network
com.mediatek.tv.service
com.mediatek.tvinput
com.mstar.android.tv.disclaimercustomization
com.onvo.mag.string.bg.globalui
com.onvo.mag.string.bg.launcherspace4
com.onvo.mag.string.bg.media
com.onvo.mag.string.bg.pictorial
com.onvo.mag.string.bg.starkstore
com.onvo.mag.string.bg.wfdsinktest
com.onvo.mag.string.settings
com.onvo.mag.string.tv.provision
com.onvo.mag.string.tv.setting
com.onvo.mag.string.tv.taskmanager
com.seraphic.openinet.cvte
com.stark.store
com.syncmint.edgeacr
fusion.android.tv.demo
```

</details>
