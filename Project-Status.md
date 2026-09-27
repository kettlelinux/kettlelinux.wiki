What works, what is built but not yet tried on hardware, and what is still to do. `[x]` means verified on a Portal.

## Verified on hardware
- [x] Kernel 7.2.7 + 82 patches builds; Portal DTB with panel (ICNA3512), rsinput gamepad,
      HTR3212 LEDs, haptics, s2idle suspend patch set, SDR104 microSD, WCN7850 SID fix
- [x] Boots via U-Boot (systemd-boot/extlinux) and the ROCKNIX ABL path
- [x] Boot chain: ESP with `BOOTAA64.EFI` = steamcl (Valve's A/B chainloader, built for arm64) → each slot's GRUB;
      the ROCKNIX ABL's `\KERNEL` and U-Boot extlinux follow the newest slot
- [x] Firmware package: linux-firmware-qcom (a740/gmu/zap) + Portal ADSP/CDSP/topology blobs (`kettle-firmware-odin2portal`)
- [x] Plasma 6.2.5 desktop (SteamOS desktop mode), audio (UCM alias fix), display scale 1.5
- [x] Steam: Valve's arm64 client + own handheld Game Mode session (gamescope DRM), steamos-manager switching
- [x] Boots straight into Game Mode (`/etc/sddm.conf.d/zz-holo-autologin.conf`); "Start up in" (Game
      Mode or Desktop) on both Welcome pages sets steamos-manager's default login mode
- [x] Game Mode power button (Valve's `steamos-powerbuttond`: its hwdb already matches `pmic_pwrkey`)
- [x] InputPlumber (Steam Deck controller emulation for the rsinput pad): `packages/inputplumber` (0.81.0 from
      source) with `40-kettle-odin2portal.yaml` (Deck target; the button below the right stick is Quick Access),
      run by Game Mode only (`kettle-inputplumber.service`) so the desktop controller keeps the raw pad;
      `kettle-qam-button` remains as a fallback
- [x] Desktop mode: plasma-keyboard on-screen keyboard (KWin input method) and gamepad mouse mode ([[Desktop Mode]])
- [x] Desktop welcome: Kettle Welcome hub and Gaming Extras from Flathub
- [x] Game Mode plugins ([[Game Mode Plugins]]): Decky Loader with Frame Generation (kettle-framegen) and
      Upscaling (gamescope FSR 1/SGSR 1; SGSR 2, Arm ASR, FSR 2.2 via OptiScaler)
- [x] Power: kettle-powerd (TDP budget, profiles, GPU clock, fan control via steamos-manager remotes.d)
      + Power plugin (per-game fan curve, core parking), in Steam's own Performance panel, on the charger
      and on battery. No charge limit: the charger firmware doesn't support it
- [x] Desktop Mode Power applet (system tray: profile, TDP, GPU clock, fan, CPU cores)
- [x] Suspend: s2idle (wake sources, rsinput/Wi-Fi/panel resume); drain 6% over 8 hours idle (about 0.75% per hour),
      about 2% per hour with a game suspended
- [x] Mirror the pinned deckard repos locally (Valve prunes snapshots; the hotfix repo isn't a snapshot at all): `scripts/mirror-repos.sh`

## Built, not yet tested on hardware
- [ ] Image updates: A/B btrfs rootfs + RAUC with our own keyring/compatible (`kettle-aarch64`), SteamOS partition
      layout, read-only root, update bundles and server tree (`publish-update.sh`); internal installs use the same
      layout ([docs/UPDATES.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/UPDATES.md))
- [ ] Games outside Steam ([[Games Outside Steam]]): ARM64EC Wine + FEX + DXVK/vkd3d-proton, Lutris, Heroic

## To do
- [ ] Package the kernel ourselves (inputplumber + AYN mapping, firmware, gamescope and the ALSA UCM for
      `AYN-Odin2` (`kettle-ucm-odin2portal`) are already our own packages)
