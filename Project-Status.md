What works, what is built but not yet tried on hardware, and what is still to do. `[x]` means verified on a Portal.

- [x] Kernel 7.2.7 + 82 patches builds; Portal DTB with panel (ICNA3512), rsinput gamepad,
      HTR3212 LEDs, haptics, s2idle suspend patch set, SDR104 microSD, WCN7850 SID fix.
- [x] Boots on hardware via U-Boot (systemd-boot/extlinux) and the ROCKNIX ABL path
- [x] Plasma 6.2.5 desktop (SteamOS desktop mode), audio (UCM alias fix), display scale 1.5
- [x] Steam: Valve's arm64 client + own handheld Game Mode session (gamescope DRM), steamos-manager switching
- [ ] Boots straight into Game Mode (`/etc/sddm.conf.d/zz-holo-autologin.conf`); "Start up in" (Game
      Mode or Desktop) on both Welcome pages sets steamos-manager's default login mode — untested on hardware
- [x] Desktop mode: plasma-keyboard on-screen keyboard (KWin input method) and gamepad mouse mode ([[Desktop Mode]])
- [ ] Desktop welcome (Kettle Welcome hub, Gaming Extras from Flathub) and games outside Steam (ARM64EC Wine + FEX + DXVK/vkd3d-proton, Lutris, Heroic) — built, untested on hardware
- [ ] Game Mode plugins: Decky Loader with Frame Generation (kettle-framegen) and Upscaling (gamescope FSR 1/SGSR 1; SGSR 2, Arm ASR, FSR 2.2 via OptiScaler) — SGSR 2 validated in Deep Rock Galactic, the rest built
- [ ] InputPlumber (Steam Deck controller emulation for the rsinput pad): `packages/inputplumber` (0.81.0 from
      source) with `40-kettle-odin2portal.yaml` (Deck target; the button below the right stick is Quick Access),
      run by Game Mode only (`kettle-inputplumber.service`) so the desktop controller keeps the raw pad;
      `kettle-qam-button` remains as a fallback — built, untested on hardware
- [ ] Boot chain: ESP with `BOOTAA64.EFI` = steamcl (Valve's A/B chainloader, built for arm64) → each slot's GRUB;
      the ROCKNIX ABL's `\KERNEL` and U-Boot extlinux follow the newest slot — built, untested on hardware
- [x] Firmware package: linux-firmware-qcom (a740/gmu/zap) + Portal ADSP/CDSP/topology blobs (`kettle-firmware-odin2portal`)
- [x] Mirror the pinned deckard repos locally (Valve prunes snapshots; the hotfix repo isn't a snapshot at all): `scripts/mirror-repos.sh`
- [ ] Own packages: kernel. Done: inputplumber + AYN mapping, firmware, gamescope, ALSA UCM for `AYN-Odin2`
      (`kettle-ucm-odin2portal`), Game Mode power button (Valve's `steamos-powerbuttond`: its hwdb already
      matches `pmic_pwrkey`; runs with Game Mode, untested on hardware)
- [ ] Power: kettle-powerd (TDP budget, profiles, GPU clock, charge limit, fan control via
      steamos-manager remotes.d) + Power plugin (per-game fan curve, core parking). On hardware:
      profiles, GPU clock, fan modes, core parking and the TDP budget (stress-ng 9.2 W held at
      5 W on the charger) work through steamos-manager; not yet checked in Steam's own UI or on
      battery. No charge limit: the charger firmware doesn't support it
- [ ] Desktop Mode Power applet (system tray: profile, TDP, GPU clock, fan, CPU cores) — built,
      tested against kettle-powerd on a fake sysfs, untested on hardware
- [ ] Suspend: s2idle validation on hardware (wake sources, rsinput/Wi-Fi/panel resume, drain)
- [ ] Image: A/B btrfs rootfs + RAUC with our own keyring/compatible (`kettle-aarch64`), SteamOS partition layout,
      read-only root, update bundles and server tree (`publish-update.sh`); internal installs use the same layout —
      built, untested on hardware; no update server yet ([docs/UPDATES.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/UPDATES.md))

