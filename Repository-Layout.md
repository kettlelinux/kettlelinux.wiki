Where things live in the [kettlelinux repository](https://github.com/kettlelinux/kettlelinux). Paths are relative to the repository root.

| Path | What |
|---|---|
| `kernel/kernel.conf` | pinned kernel.org source (7.2.7 + sha256) |
| `kernel/patches/` | ordered patch stack — provenance in `kernel/patches/README.md` |
| `kernel/dts/` | QCS8550 device trees (ROCKNIX / Teguh Sobirin): the Odin 2 family, the Thor, and others not yet ported to |
| `kernel/config/` | `base.config` (ROCKNIX SM8550) + `steamos.config` fragment; `generated.config` is the result |
| `scripts/build-kernel.sh` | fetch, patch (`--fuzz=0`), config (asserts every fragment option survived), LLVM cross-build → `out/kernel/` |
| `scripts/refresh-patches.sh` | rebase the stack's context onto a new pinned kernel |
| `scripts/mirror-repos.sh` | freeze Valve's deckard repos into `cache/mirror/` (what our builds use, or `--full`); builds install from it once it exists, or from `KETTLE_MIRROR=<url>` |
| `scripts/build-image.sh` | rootless release build for one device (`KETTLE_DEVICE`): deckard packages via pacman in a user namespace (qemu binfmt) → system image, SD card image (SteamOS A/B layout) and signed update bundle, `out/kettle-BUILDID-<device>.{img,raucb,castr}` |
| `scripts/publish-update.sh` | add a build to the update server tree (`out/update-server`, static files, one update variant per device) with Valve's own server tool |
| `scripts/upload-update.sh`, `scripts/upload-image.sh` | upload the update tree, and a release's SD card image with its notes, to the bucket behind updates.kettlelinux.org |
| `releases/<device>/` | each release's notes, shown on kettlelinux.org under the device's download |
| `site/` | kettlelinux.org, published to GitHub Pages from `main` |
| `docs/` | install, updates, testing, internal install, the Thor, adding a device |
| `scripts/mkbootimg.py` | Android boot.img v0 writer (byte-identical to AOSP mkbootimg for our args) |
| `image/` | `pacman.conf` (deckard `mash-20240428.1` + `release-0.4` hotfixes), `packages.txt` |
| `device/common/overlay/` | files every image gets: sessions, Kettle's scripts, s2idle, first-boot grow, sshd |
| `device/<device>/` | what only that device's image gets: `device.conf` (name, device tree, update compatible, gamepad settings; also installed as `/usr/lib/kettle/device.conf`), `packages.txt`, `overlay/` (Game Mode's screen setup, desktop screen layout, Steam's device file); see [docs/PORTING.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/PORTING.md) |
| `scripts/build-packages.sh` | rootless makepkg in an aarch64 chroot → local `[kettle]` repo (installed ahead of Valve's); downloaded sources are kept in `cache/src/<name>/` and reused |
| `scripts/push-kernel.sh` | install out/kernel into the running slot of a device over SSH (development) |
| `packages/` | our PKGBUILDs: `steamos-efi` + `steamos-customizations-kettle` (Valve's SteamOS A/B update system, built for arm64: [docs/UPDATES.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/UPDATES.md)), `inputplumber` (Steam Deck controller emulation), `kettle-firmware-ayn` → `kettle-firmware-odin2portal`/`-thor` (ROCKNIX extra-firmware DSPs, amp, topology, WCN7850 + linux-firmware GPU/BT, pinned), `kettle-ucm-ayn` → `kettle-ucm-odin2portal`/`-thor` (ALSA UCM), `kscreen` (Display Settings, absent from all deckard snapshots), `mangohud` (Valve's deckard build + Portal sensors for the Steam performance overlay), `plasma-keyboard` (desktop on-screen keyboard), `plymouth` + `kettle-branding` (boot splash, Steam startup movie, Plasma splash), `decky-loader` + `kettle-decky-plugins` + `kettle-framegen` + `optiscaler-arm64ec` (+ build-only `directx-shader-compiler`) + `gamescope` (SGSR 1) ([[Game Mode Plugins]]), `kettle-power` + `kettle-power-applet` (power, clocks and fan behind Steam's Performance panel, the Power plugin and the desktop's Power applet: [[Power, Clocks and Fan|Power-Clocks-and-Fan]]), `kettle-welcome` (Desktop Mode welcome and hub: [[Desktop Mode]]), `kettle-firefox-desktop` (menu entry, icons and default-browser setting for Valve's bare `firefox`, and its launcher for hardware video decoding; the taskbar's "Install Chromium" placeholder is left out via `NoExtract`), `ffmpeg-v4l2` (Raspberry Pi's FFmpeg, for Firefox's hardware video decoding), `kettle-lepton` + `apkeep` ([[Android Games]]), `plasma-pa` + `plasma-nm` + `kinfocenter` + `plasma-systemmonitor` + `pulseaudio-qt` + `networkmanager-qt` + `modemmanager-qt` (Plasma 6.2.5 apps in place of deckard's 6.0.4), `plasma-mobile` + `plasma-nano` + `bluez-qt` + `kwin` + `kettle-decky-screens` (the Thor's bottom screen in Game Mode), `wine` + `fex-emu-wine` + `dxvk` + `vkd3d-proton` + `winetricks` + `cabextract` + `lutris` + `heroic-games-launcher` ([[Games Outside Steam]]) |
| `tools/` | `bc` shim; `qemu-aarch64-static` (extracted from Arch's package, not installed) |
