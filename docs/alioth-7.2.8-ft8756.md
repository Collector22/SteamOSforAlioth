# POCO F3 (alioth) Armada OS — kernel 7.2.8 + working FT8756 touchscreen

Armada OS (`20261109.dfed5d6`) on top of the alioth kernel/boot port from
[`ShouChenICU/SteamOSforAlioth`](https://github.com/ShouChenICU/SteamOSforAlioth)
(commit `73c85e1`). Tested on a Xiaomi POCO F3 (alioth, SM8250) with kernel
`7.2.8-sm8250-steamos`.

[Русская версия](alioth-7.2.8-ft8756.ru.md)

## What this branch changes

| Area | Change |
|---|---|
| Touchscreen DTS | `touchscreen-size-x = <1080>;` and `touchscreen-size-y = <2400>;` on the FT8756 node (`external-and-mods/kernel-sm8250/dts/sm8250-xiaomi-alioth.dts`) |
| Kernel config | `CONFIG_TOUCHSCREEN_FT8756=m` so touch fixes can be rebuilt/reloaded without flashing a new boot image |
| Kernel patches | `0029-input-ft8756-do-not-drop-every-point-on-a-zero-max-size.patch` and `0030-input-ft8756-use-the-vendor-frame-length-and-level-irq.patch` |
| Module options | `etc/modprobe.d/ft8756.conf`: `options ft8756 ignore_id=1` (the panel reports an unknown chip ID) |
| Module autoload | `etc/modules-load.d/ft8756.conf`: `ft8756` |
| Slot fallback safety | `alioth-mark-slot-successful.service` installed and enabled for `multi-user.target` |
| Bluetooth | `/etc/bluetooth/main.conf`: `AutoEnable=true` |
| FEX guest OS | enable `armada-guestos.service` after first boot (see below) |
| Game tuning | `alioth-game-tune.service` enabled for `multi-user.target`: switches CPU (policies 0/4/7) and GPU governors to `performance` while a Steam game scope exists, and restores the governor of the current `armada-powerd` profile on exit |

> Patch numbering note: upstream already uses `0027-asoc-qcom-*` and
> `0028-drm-msm-*`; the two FT8756 patches were renamed to `0029`/`0030` so
> every patch in `patches/` has a unique prefix.

The FT8756 driver on this unit needs both the frame-format/IRQ fixes
(level-low IRQ, vendor 62-byte payload, proper release on `point_num = 0`)
and the `ignore_id` flag. Without `touchscreen-size-x/y` the input core
leaves `max_x`/`max_y` at zero and every point is rejected by the bounds
check.

## Release assets

See the **Releases** page of this repository:

- `boot-7.2.8-sm8250-steamos-ft8756.img` — the boot image that was booted
  on the test device (SHA-256
  `3bbea281046429b59ea7874726cd4a2a6e19ac8b1d05abc1201fb2ce969e1b53`).
  It contains the 7.2.8 kernel, DTB and the minimal initramfs; it uses the
  generic-signed `a650_zap.mbn`/`adsp.mbn` from ROCKNIX, **not** the blobs
  extracted from a specific phone.
- `SHA256SUMS`

**Important:** the boot image alone does not update the touchscreen driver,
because `ft8756.ko` lives in the rootfs
(`/usr/lib/modules/7.2.8-sm8250-steamos/kernel/drivers/input/touchscreen/ft8756.ko`).
Build the kernel and modules from this branch and install them into the
rootfs (the normal `./build-alioth-kernel.sh` +
`ALIOTH_FW_DIR=... ./make-steamos-alioth.sh --install` flow), or copy the
matching `ft8756.ko` from your build.

## Build and install

The general flow is unchanged from the upstream README:

```bash
git clone -b alioth-7.2.8-ft8756 https://github.com/Collector22/SteamOSforAlioth
cd SteamOSforAlioth

# 1. Kernel + DTB + modules + initramfs
./build-alioth-kernel.sh

# 2. Signed firmware blobs from YOUR OWN phone
scripts/extract-alioth-firmware.sh <modem-dir> <vendor-dir> work/alioth-fw

# 3. Extract the Armada 20261109 rootfs deploy directory (contains etc/os-release with ID=armada)
#    from the Armada image (partition 3 is btrfs); pass that directory as --from-rootfs.

# 4. Assemble the image with the Armada rootfs + alioth overlay
ALIOTH_FW_DIR=work/alioth-fw ./make-steamos-alioth.sh --install \
  --from-rootfs /path/to/armada/ostree/deploy/default/deploy/<hash>.0
```

Follow the upstream README / `docs/alioth.md` for host prerequisites
(`docker`/`podman`, `dtc`, static aarch64 busybox, ROCKNIX checkout) and
flashing. Never flash `abl_a/b`, `xbl_a/b`, `super` or the modem/bootloader
partitions.

After first boot (or if the armada image has it masked):

```bash
systemctl unmask armada-guestos.service
systemctl enable --now armada-guestos.service
```

This mounts `/usr/share/guestos/fex-mesa` where Steam's FEX compat tool
expects the x86 guest rootfs.

## Verified test device state

- POCO F3 (alioth), bootloader unlocked, `ab1693a80e71497eab5bdce7ebcbb7e3`
  boot slot `boot_a` marked successful (`alioth-mark-slot-successful.service`
  enabled/active).
- Kernel `7.2.8-sm8250-steamos` built 2026-12-27 19:29:27 MSK,
  `CONFIG_TOUCHSCREEN_FT8756=m`, `ft8756.ignore_id=1` active.
- Touchscreen `ft8756` works on the 1080×2400 panel.
- Audio works through `wireplumber.service` + `pipewire-pulse`; do **not**
  test the top earpiece/speaker at full volume or with
  `speaker-test -D hw:0,0` — the CS35L41 amplifier lacks DSP protection at
  full gain and the speaker can be damaged.
- Wi-Fi (QCA6390/ath11k) works; Bluetooth controller `hci0` is up with
  `AutoEnable=true`, but Steam UI may not list Bluetooth devices until
  Steam (or the phone) is restarted.
- `armada-guestos.service` unmasked, enabled and active.
- Waydroid (Android 13, Vanilla) runs full-screen 2400x1080 in Steam Game Mode
  via the **Waydroid** shortcut (`/usr/local/bin/waydroid-gamemode` -> `cage`
  on Gamescope's Xwayland `DISPLAY=:1`); touch (including swipe gestures via
  `persist.waydroid.fake_touch = *`) and audio work, and
  `waydroid-container.service`, `armada-waydroid-input.service` and
  `inputplumber.service` are enabled.

## Known issues

1. **FEX + .NET 8 CoreCLR (Barotrauma, native Linux build):** does not run
   reliably under `FEX-2612.1`
   (`89de358992ff7d14a789010f320d067866d9697d`). With Steam launch options
   `DOTNET_EnableWriteXorExecute=0 DOTNET_INTERNAL_ThreadSuspendInjection=0 %command%`
   the game passed content loading (downloaded `serverblacklist.xml` and
   news images) and stayed alive for >7 minutes, then exited with code `-1`
   at 00:55:54 (launched 00:48:34). Without the variables it exited after
   ~22 s. Both variables are applied (checked in `/proc/<pid>/environ`).
   This is the FEX async-signal/CoreCLR bug
   ([FEX-Emu/FEX#5766](https://github.com/FEX-Emu/FEX/issues/5766),
   [#5810](https://github.com/FEX-Emu/FEX/issues/5810)); the workaround only
   delays the crash. Windows builds under Wine/Proton do not benefit from
   `DOTNET_INTERNAL_ThreadSuspendInjection` (Unix-only setting). No upstream
   fix existed as of 2026-12-28; FEX-2612.1 is the latest release.
2. **Non-fatal failed units:** `bootc-generic-growpart`, `tuned`,
   `zz-dbg-shell`.
3. **CS35L41 errors:** `cs35l41 ... -110` messages during audio bring-up;
   audio itself works.
4. **Bluetooth in Steam UI:** see above; not a kernel regression.
5. **KDE Plasma desktop:** the touchscreen behaves poorly in Plasma, so the desktop is usable only with a mouse. A mouse is picked up immediately, and a keyboard connected to the phone works too.

## Credits and license

This fork inherits the upstream project's GPL-2.0 license (`LICENSE`) and
all credits of [`ShouChenICU/SteamOSforAlioth`](https://github.com/ShouChenICU/SteamOSforAlioth),
[armada-os/armada](https://github.com/armada-os/armada), ROCKNIX and the mainline Linux kernel. Our added patches,
overlay files and documentation are released under the same GPL-2.0 terms.
No Steam binaries, rootfs images, or signed phone-specific firmware blobs
are included in this repository.
