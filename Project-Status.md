What works, what is built but not yet tried on hardware, and what is still to do. `[x]` means verified on a Portal; the Thor and the Retroid Pocket 5 have their own sections.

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
- [x] Game Stores plugin ([[Game Stores]]): Epic, GOG and Amazon sign-in, install, update and play from Steam;
      cloud saves and DLC for Epic and GOG (tested on the Portal with one game per store)
- [x] Power: kettle-powerd (TDP budget, profiles, GPU clock, fan control via steamos-manager remotes.d)
      + per-game fan curve and core parking (Game Settings' Perf tab), in Steam's own Performance panel, on the charger
      and on battery. Charge limit and charge speed on the Portal, Thor and RP5, held by kettle-powerd
- [x] Desktop Mode Power applet (system tray: profile, TDP, GPU clock, fan, CPU cores)
- [x] Suspend: s2idle (wake sources, rsinput/Wi-Fi/panel resume); under 1 W draw idle (6% battery over 8 hours),
      about 2 W with a game suspended
- [x] Android games in Steam through Lepton ([[Android Games]]): APK files, F-Droid, opt-in Google Play
- [x] Plasma 6.2.5 volume and network applets, System Monitor and Info Center (deckard shipped 6.0.4, or
      builds that didn't start)
- [x] Image updates: a signed bundle installs into the other slot and boots, with slot fallback
      (`rauc install` over SSH on an internal install, 20260929.1); Steam's *Check for updates* installed the
      published 20260929.2 and 20261001.1 on an internal install
- [x] Mirror the pinned deckard repos locally (Valve prunes snapshots; the hotfix repo isn't a snapshot at all): `scripts/mirror-repos.sh`
- [x] Valve's deckard hotfix line 0.5.x (20261009.3-5): WirePlumber 0.5.18, turnip drirc for UE5, gamescope 3.16.30;
      `scripts/check-valve-updates.sh` reports what Valve changes after the mirror
- [x] A740 GPU freeze (GMU timeouts): kernel 1350/1351, verified on the Portal; in 20261009.3-4
- [x] Gyro and accelerometer for Steam Input on the Portal and Thor (hexagonrpcd, libssc, kettle-motion); in 20261009.3-4
- [x] 20261011.1-3: Frame Gen always 2× at a held refresh rate, games at LOW GPU priority (Steam's UI smooth in game),
      Amethyst Mod Manager and Game Stores' Installed tab, the Portal without its 50 Hz "100 Hz" mode, the RP5's
      charge_now/charge_full (MangoHud battery time); tested on all three devices

## Built, not yet tested on hardware
- [ ] Firefox hardware video decoding (iris: H.264, HEVC, VP9, AV1) through `ffmpeg-v4l2`: checked on a Thor,
      which has the same decoder, not yet on a Portal
- [ ] Crash reports ([[Crash Reports]]): kettle-crashd, Quick Access > Crash Reports, sharing to crash.kettlelinux.org
- [ ] microSD libraries: a card put in is mounted and added to Steam as a library
- [x] Steam UI at 60 Hz with no game open, and 60 Hz under a 30/60 fps cap (gamescope 0019-0021): Steam UI idle
      1.58 -> 1.45 W; the boot GPU bus vote dropped once the GMU votes (1.8 -> 1.62 W); USB controller runtime PM
- [x] Lights (Device Settings) and kettle-ledd: stick rings and the Portal's power button light (modes, charging; sleep checked for the power light)
- [x] AYN's U-Boot in the loader partition (`u-boot-ayn`)
- [ ] Game Settings ([[Game Mode Plugins]]) and the game database: checked on a Thor; engine detection, FEX
      suggestions, verified settings applied automatically
- [ ] Native ARM64 games ([[Native ARM64 Games]]): Terraria on Mono and Stardew Valley on .NET, checked on a Thor
- [ ] Games outside Steam ([[Games Outside Steam]]): ARM64EC Wine + FEX + DXVK/vkd3d-proton, Lutris, Heroic

## AYN Thor
Same SoC and software as the Portal; its own device tree, firmware, audio profile, controller
profile, power description and update stream ([[AYN Thor]], [docs/THOR.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/THOR.md)).
- [x] Boots from SD through U-Boot's EFI; every device found (both panels and touchscreens, gamepad, AYN key,
      lid switch, LEDs, haptics, fan, battery, Wi-Fi, Bluetooth, ADSP/CDSP, turnip Vulkan)
- [x] Touch mapped to each panel's orientation; speaker path and internal mic; Steam's device (steamos-manager)
- [x] Controller (InputPlumber, Deck target, AYN key); TDP limit on the charger; kernel fan curve
- [x] Suspend: staged test and a 5-cycle `systemctl suspend` soak
- [x] Firefox hardware video decoding: H.264, VP9 and AV1 files, YouTube in VP9 and AV1
- [x] Each touchscreen on its own screen in the desktop
- [x] Internal install (running on one)
- [ ] The bottom screen in Game Mode: leased to its own gamescope with Plasma Mobile's shell and the Performance app;
      Device Settings > Screens
- [ ] ROCKNIX ABL boot, faster microSD mode (SDR104), lid and power button by hand, headphones, power on battery

## Retroid Pocket 5
Snapdragon 865 (SM8250): the first device on another SoC, with its own kernel patches (`21-sm8250`) and config
fragment, U-Boot, firmware, audio profile, controller profile and power description
([[Retroid Pocket 5]], [docs/RP5.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/RP5.md)).
- [x] Boots from SD through Retroid's U-Boot (`fastboot boot`); display (CH13726A), GPU and Vulkan (Adreno 650), gamepad,
      touchscreen, speakers, Wi-Fi, Bluetooth, microSD at SDR104
- [x] GPU DDR bandwidth votes, and the GPU overclock to 750 MHz with ACD, in a game
- [ ] A Visionox unit and the `visionox` marker file; ROCKNIX's ABL; internal install; sleep; rumble; headphones and
      DisplayPort audio; power on battery; charger readings

## Retroid Pocket Nova
- [x] Boots from SD and internal storage through ROCKNIX's ABL; A/B updates; screen, touch, brightness, speakers,
      stick lights, Wi-Fi, Bluetooth, every button, the gyro (its own ADSP firmware, copied from Android), charge
      limit and speeds, fan, profiles, deep sleep (20261016.4-6); first public build 20261016.25
- [ ] Headphones and microphone, lowest brightness, the TDP range under a game, a full discharge on its battery profile

## KONKR Pocket FIT Elite
- [x] Boots from SD and internal storage through ROCKNIX's SM8750 ABL; A/B updates; screen, touch, Adreno 830
      (Turnip), controls, speakers, Wi-Fi, Bluetooth, fan, charge limit and speeds, sleep (20/20, overnight) and deep
      sleep at 14 mA (20261015-16); first public build 20261016.24
- [ ] The intermittent WCN7860 loss, gyro (ADSP Sensor Core), haptics, stick lights, headphones, DisplayPort audio

## Multiple devices
- [x] One set of sources, one image per device: `device/<name>/` holds what is only that device's (settings,
      overlay, packages); shared scripts read the device's settings instead of checking which device they run on
      ([docs/PORTING.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/PORTING.md))
- [x] Separate update streams (RAUC compatible and update variant per device) and per-device downloads
- [x] Devices on different SoCs from one kernel build (SM8550 and SM8250 patch directories and config fragments)

## To do
- [ ] Package the kernel ourselves (inputplumber + AYN mapping, firmware, gamescope and the ALSA UCM for
      `AYN-Odin2` (`kettle-ucm-odin2portal`) are already our own packages)
