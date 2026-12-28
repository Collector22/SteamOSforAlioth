# Armada OS on Xiaomi POCO F3 / Redmi K40 (alioth)

[English](#english) | [Русский](#russian)

<p align="center">
  <img alt="OS" src="https://img.shields.io/badge/OS-Armada%2020261109.dfed5d6-7c5cf0?style=flat">
  <img alt="kernel" src="https://img.shields.io/badge/kernel-7.2.8--sm8250--steamos-18181a?style=flat">
  <img alt="device" src="https://img.shields.io/badge/device-alioth%20(POCO%20F3%20%2F%20Redmi%20K40)-2ea043?style=flat">
  <img alt="display" src="https://img.shields.io/badge/display-120%20Hz%20AMOLED-2ea043?style=flat">
  <a href="LICENSE"><img alt="license" src="https://img.shields.io/badge/license-GPL--2.0-18181a?style=flat"></a>
</p>

<a id="english"></a>
## English

A community port of **[Armada OS](https://armadaos.dev/)** (Armada `20261109.dfed5d6`,
Fedora bootc based) to the **Xiaomi POCO F3 / Redmi K40 (`alioth`, Snapdragon 870 / SM8250)**
on top of the **mainline ROCKNIX `7.2.8-sm8250-steamos` kernel**.

Rather than a Valve Steam Frame VR image, this project combines the
Armada OS rootfs with the alioth kernel/boot port from
[ShouChenICU/SteamOSforAlioth](https://github.com/ShouChenICU/SteamOSforAlioth) and
adds the hardware fixes found during bring-up. The result is a phone that boots
straight into Armada's Steam Game Mode session, with FEX and Proton for x86 games.

### What works

| Component | Status |
|---|---|
| Display | 6.67" AMOLED, 2400x1080, **120 Hz**, Adreno 650 / Turnip (Mesa) |
| Touch | **FocalTech FT8756 multitouch** (DTS panel size, level-low IRQ, vendor 62-byte frames, `ignore_id=1`) |
| Audio | **CS35L41 speaker amplifiers via PipeWire / WirePlumber + UCM** (see speaker safety warning) |
| Wireless | Wi-Fi QCA6390 (`ath11k`) and Bluetooth (`hci0`, enabled at boot with `AutoEnable=true`) |
| x86 games | Steam + **FEX** (`FEX-2612.1`) + **Proton**; `armada-guestos.service` mounts the FEX guest rootfs |
| Boot / GPT | Stock Xiaomi ABL, `boot_a` slot, active slot marked successful automatically on every boot |
| Android | **Waydroid (Android 13, Vanilla)** in Steam Game Mode via a non-Steam **Waydroid** shortcut (`/usr/local/bin/waydroid-gamemode` -> `cage` on Gamescope's Xwayland `DISPLAY=:1`, full-screen 2400x1080); touch, swipe gestures (`persist.waydroid.fake_touch = *`) and audio work |
| Other | UFS storage, charge guard, USB NCM / SSH for bring-up, inputplumber gamepad handling (Volume Up -> Steam Guide, Volume Down -> Quick Access) |

### Screenshots

| Steam Game Mode | Waydroid (Android 13) | KDE Plasma desktop |
|---|---|---|
| ![Steam Game Mode](docs/images/steam-gamemode.jpg) | ![Waydroid Android 13](docs/images/waydroid-android.jpg) | ![KDE Plasma desktop](docs/images/desktop-plasma.jpg) |

> **Desktop note:** in KDE Plasma the touchscreen currently behaves poorly, so the desktop is usable only with a mouse. A mouse is picked up immediately, and a keyboard connected to the phone works too.

### Changes in this port

- **FT8756 touchscreen**: `touchscreen-size-x = <1080>; touchscreen-size-y = <2400>;`
  in `external-and-mods/kernel-sm8250/dts/sm8250-xiaomi-alioth.dts`.
- **Kernel config**: `CONFIG_TOUCHSCREEN_FT8756=m` so the touch driver can be
  rebuilt and reloaded without building a new boot image.
- **Driver patches `0029` and `0030`** in `external-and-mods/kernel-sm8250/patches/`:
  - zero `max_x`/`max_y` fallback and bounds debug;
  - 62-byte vendor payload, level-low threaded IRQ, slot release on
    `point_num=0`, CRC mismatch tolerance, recovery-frame guard.
  - (Renamed from 0027/0028 to avoid collisions with the existing upstream
    `0027-asoc-*` and `0028-drm-msm-*` patches.)
- **Overlay** (`alioth-overlay/`):
  - `etc/modprobe.d/ft8756.conf`: `options ft8756 ignore_id=1`;
  - `etc/modules-load.d/ft8756.conf`: autoload `ft8756` at boot;
  - `alioth-mark-slot-successful.service` enabled for `multi-user.target`;
  - `etc/bluetooth/main.conf`: `AutoEnable=true`;
  - `usr/local/bin/waydroid-gamemode`: launches Waydroid (Android 13) in Steam Game Mode via `cage` on Gamescope's Xwayland `DISPLAY=:1`, resizes the cage X11 window to 0,0 2400x1080 to fill the panel, automatically adds `persist.waydroid.fake_touch = *` to `/var/lib/waydroid/waydroid.cfg` and applies it via `waydroid upgrade --offline` when missing (through the `etc/sudoers.d/waydroid-gamemode` helper), and stops the Android session on exit;
  - Waydroid services enabled in `multi-user.target`: `waydroid-container.service`, `armada-waydroid-input.service`, `inputplumber.service`;
  - `usr/lib/steamos-arm/alioth-game-tune` + `alioth-game-tune.service` (enabled for `multi-user.target`): polls the cgroup tree every 2 s for a Steam game scope (`app-steam-app*.scope`); while a game is running it switches all CPU cpufreq policies (0/4/7) and the GPU devfreq governor to `performance`, then restores the governor from the current `armada-powerd` profile (`performance`/`balanced` -> `conservative`, GPU `simple_ondemand`, or `userspace` in manual GPU mode). It only writes governors — powerd/thermal frequency caps, fan control and CPU affinity are untouched;
  - `usr/share/gamescope/reshade/Shaders/CAS.fx` + `ReShade.fxh`: AMD FidelityFX Contrast Adaptive Sharpening effect for gamescope's ReShade, patched for gamescope (`tex2Doffset` → `tex2D`);
  - Decky/Armada Control enabled in `multi-user.target`: `armada-decky-sync.service`, `armada-control.service` and `plugin_loader.service` start out of the box after flashing, so the Decky menu and the `Armada Control → Compatibility → Advanced → Turnip` driver switcher work without manual setup.
- **Docs**: [English](docs/alioth-7.2.8-ft8756.md) / [Русский](docs/alioth-7.2.8-ft8756.ru.md).

### Release `v7.2.8-ft8756`

- `boot-7.2.8-sm8250-steamos-ft8756.img` - the boot image tested on a POCO F3
  (kernel `7.2.8-sm8250-steamos`, DTB, minimal initramfs). SHA-256:
  `3bbea281046429b59ea7874726cd4a2a6e19ac8b1d05abc1201fb2ce969e1b53`
- `SHA256SUMS`

`ft8756.ko` lives in the rootfs (`/usr/lib/modules/7.2.8-sm8250-steamos/kernel/drivers/input/touchscreen/ft8756.ko`),
not in the boot image. Use the boot image together with the matching modules
from a build of this branch.

### Build (7.2.8 kernel + Armada OS rootfs)

Host requirements: x86_64 Linux (WSL2 is fine), >= 40 GiB free, `docker` or
`podman`, `dtc`/`fdtget`, `git`, `curl`, `python3`, `rsync`, `android-tools`
(`fastboot`), `btrfs-progs`, `e2fsprogs`. The full host prerequisite notes
from the kernel port are in `docs/alioth.md`.

```bash
git clone -b alioth-7.2.8-ft8756 https://github.com/Collector22/SteamOSforAlioth
cd SteamOSforAlioth

# 1. Host prerequisites for the kernel build:
#    - ROCKNIX checkout at tag 20261001 (default path: ../rocknix-20261001, or set ROCKNIX_DIR)
#    - static aarch64 busybox at work/busybox-aarch64-static
./build-alioth-kernel.sh

# 2. Extract YOUR OWN phone's signed Qualcomm firmware blobs (modem_a + vendor_a):
scripts/extract-alioth-firmware.sh <modem-dir> <vendor-dir> work/alioth-fw

# 3. Extract the Armada 20261109 rootfs deploy directory from the Armada image:
#    (the directory containing etc/os-release with ID=armada)
sudo losetup -fP --show armada-20261109.img   # p3 is the btrfs root
sudo mkdir -p /mnt/armada && sudo mount -o ro /dev/loopXp3 /mnt/armada
#    For example: /mnt/armada/ostree/deploy/default/deploy/<hash>.0

# 4. Assemble the boot image and userdata.img with the Armada rootfs + alioth overlay:
ALIOTH_FW_DIR=work/alioth-fw ./make-steamos-alioth.sh --install \
  --from-rootfs /mnt/armada/ostree/deploy/default/deploy/<hash>.0
```

Outputs are `work/steamos-alioth/boot.img` and
`work/steamos-alioth/userdata.img`.

### Install / flash

> [!WARNING]
> **This wipes `userdata` (Android `/data`, apps, photos, everything) and
> erases both `dtbo` partitions.** Android will no longer boot afterwards.
> Make backups first. Only flash `boot_a` and `userdata`; never write
> `abl_a`/`abl_b`, `xbl_a`/`xbl_b`, `super`, `modem*` or bootloader partitions.
> Recovery is `volume-down + power` to fastboot (EDL 9008 is the last resort).

```bash
fastboot erase dtbo_a
fastboot erase dtbo_b
fastboot flash boot_a work/steamos-alioth/boot.img
fastboot flash userdata work/steamos-alioth/userdata.img
fastboot --set-active=a
fastboot reboot
```

After first boot, enable the FEX guest OS service if it is masked:

```bash
systemctl unmask armada-guestos.service
systemctl enable --now armada-guestos.service
```

`alioth-firstboot` expands the root filesystem to the end of `userdata` and
marks the active slot successful; `alioth-mark-slot-successful.service` repeats
the GPT slot marking on later boots.

For kernel/module-only updates on a running system built with `ALIOTH_SSH_PUBKEY`:

```bash
./make-steamos-alioth.sh --kernel-only
scripts/alioth-selfflash-boot.sh work/steamos-alioth/boot-debug.img --slot _a --reboot
# or push modules only:
scripts/alioth-push-modules.sh
```

### Safety warnings

- **Firmware blobs**: `a650_zap.mbn` (GPU zap shader) and `adsp.mbn` (ADSP/audio)
  must be extracted from **your own** phone (`modem_a` and `vendor_a`). Qualcomm
  TrustZone rejects generic-signed blobs: the result is a black screen (GPU init
  failure) or no sound. Never commit or redistribute these blobs.
- **Speaker**: do **not** test the CS35L41 speakers at full volume and never run
  `speaker-test -D hw:0,0` directly. That bypasses PipeWire/UCM gain limits; a
  full-scale sine can burn the voice coil. Use the included safety-bounded test
  script only:
  ```bash
  scripts/alioth-speaker-test.sh    # PipeWire only, pink noise, max 5 s, level <= 1.0
  ```
- **Partitions**: keep `super`, `abl_*`, `xbl_*`, `modem_*` and the bootloader
  untouched. A mistake there may only be recoverable through EDL 9008.

### Known issues

- **FEX + .NET 8 CoreCLR (Barotrauma native Linux build)**: under FEX-2612.1 the
  game starts with
  `DOTNET_EnableWriteXorExecute=0 DOTNET_INTERNAL_ThreadSuspendInjection=0 %command%`,
  passes content loading and stays alive for >7 minutes, then still exits with
  code `-1` (FEX async-signal bug,
  [#5766](https://github.com/FEX-Emu/FEX/issues/5766),
  [#5810](https://github.com/FEX-Emu/FEX/issues/5810)). Without the variables it
  exits after ~22 s. Windows builds under Proton do not benefit from the
  Unix-only `ThreadSuspendInjection` setting.
- Non-fatal failed units: `bootc-generic-growpart`, `tuned`,
  `zz-dbg-shell`.
- `cs35l41 ... -110` errors appear during audio bring-up; audio still works.
- Steam UI may not list Bluetooth devices until Steam (or the phone) is
  restarted; `hci0` itself is up.
- KDE Plasma desktop: the touchscreen behaves poorly there; use a mouse (picked up immediately, and a keyboard connected to the phone works too).
- The stock `docs/alioth.md` contains the original kernel-port engineering notes
  (some sections are in Chinese).

### Credits

- **ShouChenICU** - [SteamOSforAlioth](https://github.com/ShouChenICU/SteamOSforAlioth):
  the alioth mainline kernel port, patches, overlay and boot/DTB work this fork is built on.
- **Armada OS** - [armada-os/armada](https://github.com/armada-os/armada): the
  ARM handheld OS, Steam/FEX/Proton rootfs and `armada-guestos` plumbing.
- **ROCKNIX** - [ROCKNIX/distribution](https://github.com/ROCKNIX/distribution):
  `7.2.8` kernel baseline and SM8250 device support.
- Upstream Linux kernel, Mesa/Turnip, PipeWire, WirePlumber, BlueZ and
  the Armada / SteamOS communities.

### License

GPL-2.0 (see [`LICENSE`](LICENSE)). Steam and SteamOS are trademarks of Valve
Corporation. Armada is a separate community project; this port is not affiliated
with Valve, Xiaomi or the Armada maintainers.

---

<a id="russian"></a>
## Русский

Порт **[Armada OS](https://armadaos.dev/)** (Armada `20261109.dfed5d6` на базе
Fedora bootc) на **Xiaomi POCO F3 / Redmi K40 (`alioth`, Snapdragon 870 / SM8250)**
с mainline-ядром **ROCKNIX `7.2.8-sm8250-steamos`**.

Это не копия VR-образа Valve Steam Frame: проект объединяет rootfs Armada OS с
портом ядра и загрузки alioth от
[ShouChenICU/SteamOSforAlioth](https://github.com/ShouChenICU/SteamOSforAlioth) и
добавляет исправления железа, найденные при запуске. В итоге телефон грузится
сразу в Steam Game Mode от Armada, а x86-игры запускаются через FEX и Proton.

### Что работает

| Компонент | Состояние |
|---|---|
| Экран | 6.67" AMOLED, 2400x1080, **120 Гц**, Adreno 650 / Turnip (Mesa) |
| Тачскрин | **FocalTech FT8756, мультитач** (размер панели в DTS, level-low IRQ, 62-байтные кадры вендора, `ignore_id=1`) |
| Звук | **усилители CS35L41 через PipeWire / WirePlumber + UCM** (см. предупреждение по громкости) |
| Связь | Wi-Fi QCA6390 (`ath11k`) и Bluetooth (`hci0`, включается при загрузке через `AutoEnable=true`) |
| x86-игры | Steam + **FEX** (`FEX-2612.1`) + **Proton**; `armada-guestos.service` монтирует FEX guest rootfs |
| Загрузка / GPT | Штатный Xiaomi ABL, слот `boot_a`, активный слот автоматически отмечается successful при каждой загрузке |
| Android | **Waydroid (Android 13, Vanilla)** в Steam Game Mode через сторонний ярлык **Waydroid** (`/usr/local/bin/waydroid-gamemode` -> `cage` на Xwayland `DISPLAY=:1` внутри Gamescope, полноэкранно 2400x1080); работают тачскрин, свайпы (`persist.waydroid.fake_touch = *`) и звук |
| Прочее | UFS, charge guard, USB NCM / SSH для отладки, обработка геймпада через inputplumber (Громкость+ -> меню Steam, Громкость- -> быстрый доступ) |

### Скриншоты

| Steam Game Mode | Waydroid (Android 13) | Рабочий стол KDE Plasma |
|---|---|---|
| ![Steam Game Mode](docs/images/steam-gamemode.jpg) | ![Waydroid Android 13](docs/images/waydroid-android.jpg) | ![Рабочий стол KDE Plasma](docs/images/desktop-plasma.jpg) |

> **Заметка про рабочий стол:** в KDE Plasma тачскрин сейчас работает криво, поэтому рабочий стол используется только с мышкой. Мышка подхватывается сразу, клавиатура тоже работает, если подключить её к телефону.

### Что добавлено в этом порту

- **Тачскрин FT8756**: `touchscreen-size-x = <1080>; touchscreen-size-y = <2400>;`
  в `external-and-mods/kernel-sm8250/dts/sm8250-xiaomi-alioth.dts`.
- **Конфиг ядра**: `CONFIG_TOUCHSCREEN_FT8756=m`, чтобы драйвер тачскрина можно
  было пересобрать и перезагрузить без сборки нового boot-образа.
- **Патчи драйвера `0029` и `0030`** в `external-and-mods/kernel-sm8250/patches/`:
  - fallback при нулевых `max_x`/`max_y` и отладочный вывод границ;
  - 62-байтный payload вендора, level-low threaded IRQ, освобождение слота при
    `point_num=0`, допуск несовпадения CRC, защита от recovery-кадра;
  - (переименованы из 0027/0028, чтобы не конфликтовать с уже существующими
    upstream-патчами `0027-asoc-*` и `0028-drm-msm-*`).
- **Overlay** (`alioth-overlay/`):
  - `etc/modprobe.d/ft8756.conf`: `options ft8756 ignore_id=1`;
  - `etc/modules-load.d/ft8756.conf`: автозагрузка `ft8756` при старте;
  - `alioth-mark-slot-successful.service` включён в `multi-user.target`;
  - `etc/bluetooth/main.conf`: `AutoEnable=true`;
  - `usr/local/bin/waydroid-gamemode`: запускает Waydroid (Android 13) в Steam Game Mode через `cage` на Xwayland `DISPLAY=:1` внутри Gamescope, изменяет размер X11-окна `cage` на 0,0 2400x1080 во весь экран, автоматически добавляет `persist.waydroid.fake_touch = *` в `/var/lib/waydroid/waydroid.cfg` и применяет его через `waydroid upgrade --offline`, если свойства ещё нет (через helper `etc/sudoers.d/waydroid-gamemode`), и останавливает сеанс Android при выходе;
  - сервисы Waydroid включены в `multi-user.target`: `waydroid-container.service`, `armada-waydroid-input.service`, `inputplumber.service`;
  - `usr/lib/steamos-arm/alioth-game-tune` + `alioth-game-tune.service` (включён в `multi-user.target`): раз в 2 с проверяет cgroup на наличие Steam-игрового scope (`app-steam-app*.scope`); пока игра запущена, переключает все CPU-политики cpufreq (0/4/7) и GPU devfreq governor на `performance`, а после выхода восстанавливает governor текущего профиля `armada-powerd` (`performance`/`balanced` -> `conservative`, GPU `simple_ondemand`, либо `userspace` в ручном GPU-режиме). Скрипт пишет только governor — лимиты частот powerd/thermal, управление вентилятором и CPU-аффинити не затрагиваются;
  - `usr/share/gamescope/reshade/Shaders/CAS.fx` + `ReShade.fxh`: эффект AMD FidelityFX Contrast Adaptive Sharpening для ReShade в gamescope, адаптированный под gamescope (`tex2Doffset` → `tex2D`);
  - Decky/Armada Control включены в `multi-user.target`: `armada-decky-sync.service`, `armada-control.service` и `plugin_loader.service` стартуют из коробки после прошивки, поэтому меню Decky и переключатель драйверов `Armada Control → Compatibility → Advanced → Turnip` работают без ручной настройки.
- **Документация**: [English](docs/alioth-7.2.8-ft8756.md) / [Русский](docs/alioth-7.2.8-ft8756.ru.md).

### Релиз `v7.2.8-ft8756`

- `boot-7.2.8-sm8250-steamos-ft8756.img` - boot-образ, проверенный на POCO F3
  (ядро `7.2.8-sm8250-steamos`, DTB, минимальный initramfs). SHA-256:
  `3bbea281046429b59ea7874726cd4a2a6e19ac8b1d05abc1201fb2ce969e1b53`
- `SHA256SUMS`

`ft8756.ko` находится в rootfs (`/usr/lib/modules/7.2.8-sm8250-steamos/kernel/drivers/input/touchscreen/ft8756.ko`),
а не в boot-образе. Используйте boot-образ вместе с подходящими модулями из
сборки этой ветки.

### Сборка (ядро 7.2.8 + rootfs Armada OS)

Требования к хосту: x86_64 Linux (подойдёт WSL2), >= 40 GiB свободно,
`docker` или `podman`, `dtc`/`fdtget`, `git`, `curl`, `python3`, `rsync`,
`android-tools` (`fastboot`), `btrfs-progs`, `e2fsprogs`. Подробные требования
из порта ядра - в `docs/alioth.md`.

```bash
git clone -b alioth-7.2.8-ft8756 https://github.com/Collector22/SteamOSforAlioth
cd SteamOSforAlioth

# 1. Подготовка хоста для сборки ядра:
#    - checkout ROCKNIX на теге 20261001 (по умолчанию ../rocknix-20261001 или задать ROCKNIX_DIR)
#    - статический aarch64 busybox в work/busybox-aarch64-static
./build-alioth-kernel.sh

# 2. Извлеките подписанные firmware-блобы из СВОЕГО телефона (modem_a + vendor_a):
scripts/extract-alioth-firmware.sh <modem-dir> <vendor-dir> work/alioth-fw

# 3. Извлеките deploy-каталог rootfs Armada 20261109 из образа Armada:
#    (каталог, где etc/os-release содержит ID=armada)
sudo losetup -fP --show armada-20261109.img   # p3 - корень btrfs
sudo mkdir -p /mnt/armada && sudo mount -o ro /dev/loopXp3 /mnt/armada
#    Например: /mnt/armada/ostree/deploy/default/deploy/<hash>.0

# 4. Соберите boot-образ и userdata.img с rootfs Armada и overlay для alioth:
ALIOTH_FW_DIR=work/alioth-fw ./make-steamos-alioth.sh --install \
  --from-rootfs /mnt/armada/ostree/deploy/default/deploy/<hash>.0
```

Результат: `work/steamos-alioth/boot.img` и
`work/steamos-alioth/userdata.img`.

### Установка / прошивка

> [!WARNING]
> **Это стирает `userdata` (Android `/data`, приложения, фото и всё остальное)
> и очищает оба раздела `dtbo`.** После этого Android больше не загрузится.
> Сделайте резервные копии. Прошивайте только `boot_a` и `userdata`; никогда не
> пишите в `abl_a`/`abl_b`, `xbl_a`/`xbl_b`, `super`, `modem*` и разделы
> загрузчика. Восстановление - `volume-down + power` в fastboot (EDL 9008 -
> крайний случай).

```bash
fastboot erase dtbo_a
fastboot erase dtbo_b
fastboot flash boot_a work/steamos-alioth/boot.img
fastboot flash userdata work/steamos-alioth/userdata.img
fastboot --set-active=a
fastboot reboot
```

После первой загрузки включите сервис FEX guest OS, если он замаскирован:

```bash
systemctl unmask armada-guestos.service
systemctl enable --now armada-guestos.service
```

`alioth-firstboot` расширяет корневую файловую систему до конца `userdata` и
отмечает активный слот successful; `alioth-mark-slot-successful.service`
повторяет отметку GPT при последующих загрузках.

Обновление только ядра/модулей на работающей системе, собранной с `ALIOTH_SSH_PUBKEY`:

```bash
./make-steamos-alioth.sh --kernel-only
scripts/alioth-selfflash-boot.sh work/steamos-alioth/boot-debug.img --slot _a --reboot
# или только модули:
scripts/alioth-push-modules.sh
```

### Предупреждения по безопасности

- **Firmware-блобы**: `a650_zap.mbn` (zap shader для GPU) и `adsp.mbn`
  (ADSP/звук) нужно извлекать из **своего** телефона (`modem_a` и `vendor_a`).
  Qualcomm TrustZone отвергает generic-signed блобы: результат - чёрный экран
  (ошибка инициализации GPU) или отсутствие звука. Никогда не коммитьте и не
  распространяйте эти файлы.
- **Динамик**: **не** проверяйте динамики CS35L41 на полной громкости и никогда
  не запускайте `speaker-test -D hw:0,0` напрямую. Это обходит ограничения
  усиления PipeWire/UCM; синус на полной шкале может сжечь катушку. Используйте
  только штатный безопасный тест:
  ```bash
  scripts/alioth-speaker-test.sh    # только PipeWire, розовый шум, максимум 5 с, уровень <= 1.0
  ```
- **Разделы**: не трогайте `super`, `abl_*`, `xbl_*`, `modem_*` и загрузчик.
  Ошибка здесь может потребовать восстановления только через EDL 9008.

### Известные проблемы

- **FEX + .NET 8 CoreCLR (нативная Linux-сборка Barotrauma)**: под FEX-2612.1
  игра стартует с
  `DOTNET_EnableWriteXorExecute=0 DOTNET_INTERNAL_ThreadSuspendInjection=0 %command%`,
  проходит загрузку контента и живёт больше 7 минут, но всё равно завершается с
  кодом `-1` (баг async-signal в FEX,
  [#5766](https://github.com/FEX-Emu/FEX/issues/5766),
  [#5810](https://github.com/FEX-Emu/FEX/issues/5810)). Без переменных выход
  примерно через 22 с. Windows-сборки под Proton не получают пользы от
  Unix-only настройки `ThreadSuspendInjection`.
- Нефатальные failed units: `bootc-generic-growpart`, `tuned`,
  `zz-dbg-shell`.
- Ошибки `cs35l41 ... -110` при инициализации звука; сам звук работает.
- Steam UI может не показывать Bluetooth-устройства до перезапуска Steam (или
  телефона); сам `hci0` поднят.
- Рабочий стол KDE Plasma: тачскрин там работает криво; нужна мышка (подхватывается сразу, клавиатура тоже работает, если подключить её к телефону).
- В `docs/alioth.md` остались исходные инженерные заметки порта ядра (часть
  разделов на китайском).

### Благодарности

- **ShouChenICU** - [SteamOSforAlioth](https://github.com/ShouChenICU/SteamOSforAlioth):
  порт mainline-ядра alioth, патчи, overlay и работа с загрузчиком/DTB, на которых
  построен этот форк.
- **Armada OS** - [armada-os/armada](https://github.com/armada-os/armada): ОС для
  ARM-консолей, rootfs со Steam/FEX/Proton и инфраструктура `armada-guestos`.
- **ROCKNIX** - [ROCKNIX/distribution](https://github.com/ROCKNIX/distribution):
  база ядра `7.2.8` и поддержка устройств SM8250.
- Upstream Linux kernel, Mesa/Turnip, PipeWire, WirePlumber, BlueZ и сообщества
  Armada / SteamOS.

### Лицензия

GPL-2.0 (см. [`LICENSE`](LICENSE)). Steam и SteamOS - товарные знаки Valve
Corporation. Armada - отдельный общественный проект; этот порт не аффилирован с
Valve, Xiaomi или мейнтейнерами Armada.
