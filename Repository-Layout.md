Where things live in the [kettlelinux repository](https://github.com/kettlelinux/kettlelinux). Paths are relative to the repository root.

| Path | What |
|---|---|
| `kernel/kernel.conf` | pinned kernel.org source (7.2.7 + sha256) |
| `kernel/patches/` | ordered patch stack — provenance in `kernel/patches/README.md` |
| `kernel/dts/` | Odin 2 family device trees (ROCKNIX / Teguh Sobirin) |
| `kernel/config/` | `base.config` (ROCKNIX SM8550) + `steamos.config` fragment; `generated.config` is the result |
| `scripts/build-kernel.sh` | fetch, patch (`--fuzz=0`), config (asserts every fragment option survived), LLVM cross-build → `out/kernel/` |
| `scripts/refresh-patches.sh` | rebase the stack's context onto a new pinned kernel |
| `scripts/mirror-repos.sh` | freeze Valve's deckard repos into `cache/mirror/` (what our builds use, or `--full`); builds install from it once it exists, or from `KETTLE_MIRROR=<url>` |
| `scripts/build-image.sh` | rootless release build: deckard packages via pacman in a user namespace (qemu binfmt) → system image, SD card image (SteamOS A/B layout) and signed update bundle, `out/kettle-BUILDID-odin2portal.{img,raucb,castr}` |
| `scripts/publish-update.sh` | add a build to the update server tree (`out/update-server`, static files) with Valve's own server tool |
| `scripts/mkbootimg.py` | Android boot.img v0 writer (byte-identical to AOSP mkbootimg for our args) |
| `image/` | `pacman.conf` (deckard `mash-20240428.1` + `release-0.4` hotfixes), `packages.txt` |
| `device/odin2portal/` | rootfs overlay (s2idle, power key, first-boot grow, sshd) |
| `scripts/build-packages.sh` | rootless makepkg in an aarch64 chroot → local `[kettle]` repo (installed ahead of Valve's); downloaded sources are kept in `cache/src/<name>/` and reused |
| `scripts/push-kernel.sh` | install out/kernel into the running slot of a Portal over SSH (development) |
| `packages/` | our PKGBUILDs: `steamos-efi` + `steamos-customizations-kettle` (Valve's SteamOS A/B update system, built for arm64: [docs/UPDATES.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/UPDATES.md)), `inputplumber` (Steam Deck controller emulation), `kettle-firmware-odin2portal` (ROCKNIX extra-firmware DSPs, amp, topology, WCN7850 + linux-firmware GPU/BT, pinned), `kettle-ucm-odin2portal` (ALSA UCM for `AYN-Odin2`), `kscreen` (Display Settings, absent from all deckard snapshots), `mangohud` (Valve's deckard build + Portal sensors for the Steam performance overlay), `plasma-keyboard` (desktop on-screen keyboard), `plymouth` + `kettle-branding` (boot splash, Steam startup movie, Plasma splash), `decky-loader` + `kettle-decky-plugins` + `kettle-framegen` + `optiscaler-arm64ec` (+ build-only `directx-shader-compiler`) + `gamescope` (SGSR 1) ([[Game Mode Plugins]]), `kettle-power` + `kettle-power-applet` (power, clocks and fan behind Steam's Performance panel, the Power plugin and the desktop's Power applet: [[Power, Clocks and Fan|Power-Clocks-and-Fan]]), `kettle-welcome` (Desktop Mode welcome and hub: [[Desktop Mode]]), `kettle-firefox-desktop` (menu entry, icons and default-browser setting for Valve's bare `firefox`; the taskbar's "Install Chromium" placeholder is left out via `NoExtract`), `wine` + `fex-emu-wine` + `dxvk` + `vkd3d-proton` + `winetricks` + `cabextract` + `lutris` + `heroic-games-launcher` ([[Games Outside Steam]]) |
| `tools/` | `bc` shim; `qemu-aarch64-static` (extracted from Arch's package, not installed) |
