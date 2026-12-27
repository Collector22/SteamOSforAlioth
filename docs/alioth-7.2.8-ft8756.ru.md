# POCO F3 (alioth): Armada OS, ядро 7.2.8 + рабочий тачскрин FT8756

Armada OS (`20261109.dfed5d6`) на базе порта ядра/загрузки alioth от
[`ShouChenICU/SteamOSforAlioth`](https://github.com/ShouChenICU/SteamOSforAlioth)
(коммит `73c85e1`). Проверено на Xiaomi POCO F3 (alioth, SM8250) с ядром
`7.2.8-sm8250-steamos`.

[English version](alioth-7.2.8-ft8756.md)

## Что изменено в этой ветке

| Область | Изменение |
|---|---|
| DTS тачскрина | `touchscreen-size-x = <1080>;` и `touchscreen-size-y = <2400>;` в узле FT8756 (`external-and-mods/kernel-sm8250/dts/sm8250-xiaomi-alioth.dts`) |
| Конфиг ядра | `CONFIG_TOUCHSCREEN_FT8756=m` — модуль можно пересобрать и перезагрузить без прошивки нового boot-образа |
| Патчи ядра | `0029-input-ft8756-do-not-drop-every-point-on-a-zero-max-size.patch`, `0030-input-ft8756-use-the-vendor-frame-length-and-level-irq.patch` |
| Параметры модуля | `etc/modprobe.d/ft8756.conf`: `options ft8756 ignore_id=1` (контроллер отдаёт неизвестный chip ID) |
| Автозагрузка модуля | `etc/modules-load.d/ft8756.conf`: `ft8756` |
| Защита от отката слота | `alioth-mark-slot-successful.service` установлен и включён в `multi-user.target` |
| Bluetooth | `/etc/bluetooth/main.conf`: `AutoEnable=true` |
| FEX guest OS | после первой загрузки включить `armada-guestos.service` (см. ниже) |
| Игровой тюнинг | `alioth-game-tune.service` включён в `multi-user.target`: пока существует Steam-игровой scope, переключает CPU (политики 0/4/7) и GPU governor на `performance`, а после выхода восстанавливает governor текущего профиля `armada-powerd` |

> Нумерация патчей: в upstream уже заняты `0027-asoc-qcom-*` и
> `0028-drm-msm-*`, поэтому два патча FT8756 переименованы в `0029`/`0030`,
> чтобы у всех файлов в `patches/` был уникальный номер.

Драйверу FT8756 на этом экземпляре нужны и исправления формата кадра/IRQ
(level-low прерывание, 62-байтный payload, корректное освобождение слота при
`point_num = 0`), и флаг `ignore_id`. Без `touchscreen-size-x/y` input core
оставляет `max_x`/`max_y` нулевыми, и каждая точка отбрасывается проверкой
границ.

## Файлы релиза

В разделе **Releases** этого репозитория:

- `boot-7.2.8-sm8250-steamos-ft8756.img` — boot-образ, с которого
  загружалось тестовое устройство (SHA-256
  `3bbea281046429b59ea7874726cd4a2a6e19ac8b1d05abc1201fb2ce969e1b53`).
  Внутри ядро 7.2.8, DTB и минимальный initramfs; используются
  generic-signed `a650_zap.mbn`/`adsp.mbn` из ROCKNIX, **не** блобы,
  вытащенные из конкретного телефона.
- `SHA256SUMS`

**Важно:** одного boot-образа недостаточно для обновления драйвера
тачскрина — `ft8756.ko` лежит в rootfs
(`/usr/lib/modules/7.2.8-sm8250-steamos/kernel/drivers/input/touchscreen/ft8756.ko`).
Соберите ядро и модули из этой ветки и установите их в rootfs (штатный путь
`./build-alioth-kernel.sh` +
`ALIOTH_FW_DIR=... ./make-steamos-alioth.sh --install`) либо скопируйте
подходящий `ft8756.ko` из своей сборки.

## Сборка и установка

Общий процесс не меняется относительно upstream README:

```bash
git clone -b alioth-7.2.8-ft8756 https://github.com/Collector22/SteamOSforAlioth
cd SteamOSforAlioth

# 1. Ядро + DTB + модули + initramfs
./build-alioth-kernel.sh

# 2. Подписанные блобы из СВОЕГО телефона
scripts/extract-alioth-firmware.sh <modem-dir> <vendor-dir> work/alioth-fw

# 3. Извлеките deploy-каталог rootfs Armada 20261109 (содержит etc/os-release с ID=armada)
#    из образа Armada (раздел 3 - btrfs); передайте этот каталог в --from-rootfs.

# 4. Сборка образа с rootfs Armada + overlay для alioth
ALIOTH_FW_DIR=work/alioth-fw ./make-steamos-alioth.sh --install \
  --from-rootfs /path/to/armada/ostree/deploy/default/deploy/<hash>.0
```

Предварительные требования хоста (`docker`/`podman`, `dtc`, статический
aarch64 busybox, checkout ROCKNIX) и инструкции по прошивке — в upstream
README и `docs/alioth.md`. Не прошивать `abl_a/b`, `xbl_a/b`, `super`,
загрузчик/модем.

После первой загрузки (или если в armada-образе сервис замаскирован):

```bash
systemctl unmask armada-guestos.service
systemctl enable --now armada-guestos.service
```

Сервис монтирует `/usr/share/guestos/fex-mesa` туда, где его ожидает
FEX compat tool из Steam.

## Проверенное состояние тестового устройства

- POCO F3 (alioth), загрузчик разблокирован, слот `boot_a` отмечен
  successful (`alioth-mark-slot-successful.service` enabled/active).
- Ядро `7.2.8-sm8250-steamos` собрано 2026-12-27 19:29:27 MSK,
  `CONFIG_TOUCHSCREEN_FT8756=m`, активен `ft8756.ignore_id=1`.
- Тачскрин `ft8756` работает на панели 1080×2400.
- Звук работает через `wireplumber.service` + `pipewire-pulse`; **не**
  проверять верхний/разговорный динамик на полной громкости и не запускать
  `speaker-test -D hw:0,0` — усилитель CS35L41 без DSP-защиты на полной
  громкости может повредить динамик.
- Wi-Fi (QCA6390/ath11k) работает; Bluetooth-адаптер `hci0` поднят с
  `AutoEnable=true`, но Steam UI может не показывать Bluetooth-устройства до
  перезапуска Steam (или телефона).
- `armada-guestos.service` размаскирован, включён и активен.
- Waydroid (Android 13, Vanilla) работает полноэкранно 2400x1080 в Steam Game
  Mode через ярлык **Waydroid** (`/usr/local/bin/waydroid-gamemode` -> `cage`
  на Xwayland `DISPLAY=:1` внутри Gamescope); работают тачскрин (включая
  свайпы через `persist.waydroid.fake_touch = *`) и звук, а
  `waydroid-container.service`, `armada-waydroid-input.service` и
  `inputplumber.service` включены.

## Известные проблемы

1. **FEX + .NET 8 CoreCLR (Barotrauma, нативная Linux-сборка):** не
   работает стабильно под `FEX-2612.1`
   (`89de358992ff7d14a789010f320d067866d9697d`). С параметрами запуска Steam
   `DOTNET_EnableWriteXorExecute=0 DOTNET_INTERNAL_ThreadSuspendInjection=0 %command%`
   игра прошла загрузку контента (скачала `serverblacklist.xml` и картинки
   новостей) и прожила больше 7 минут, но завершилась с кодом `-1` в
   00:55:54 (запуск в 00:48:34). Без переменных — выход через ~22 с. Обе
   переменные реально присутствуют в `/proc/<pid>/environ`. Это баг
   async-signal/CoreCLR в FEX
   ([FEX-Emu/FEX#5766](https://github.com/FEX-Emu/FEX/issues/5766),
   [#5810](https://github.com/FEX-Emu/FEX/issues/5810)); воркэраунд лишь
   откладывает падение. Windows-сборка под Wine/Proton не получает пользы
   от `DOTNET_INTERNAL_ThreadSuspendInjection` (Unix-only опция). На
   2026-12-28 исправления в upstream нет; FEX-2612.1 — последний релиз.
2. **Нефатальные failed units:** `bootc-generic-growpart`, `tuned`,
   `zz-dbg-shell`.
3. **Ошибки CS35L41:** сообщения `cs35l41 ... -110` при инициализации аудио;
   сам звук работает.
4. **Bluetooth в Steam UI:** см. выше; это не регрессия ядра.
5. **Рабочий стол KDE Plasma:** тачскрин в Plasma работает криво, поэтому рабочий стол используется только с мышкой. Мышка подхватывается сразу, клавиатура тоже работает, если подключить её к телефону.

## Благодарности и лицензия

Форк наследует лицензию GPL-2.0 upstream-проекта (`LICENSE`) и все credits
[`ShouChenICU/SteamOSforAlioth`](https://github.com/ShouChenICU/SteamOSforAlioth),
[armada-os/armada](https://github.com/armada-os/armada), ROCKNIX и mainline Linux. Наши патчи, overlay-файлы и
документация распространяются на тех же условиях GPL-2.0. В репозиторий не
включены бинарники Steam, образы rootfs или подписанные firmware-блобы
конкретного телефона.
