The Retroid Pocket 5 is Kettle's first device with a Snapdragon 865 (SM8250, Adreno 650); the Portal and the Thor have a Snapdragon 8 Gen 2. It runs the same system, with its own kernel support, firmware, audio profile, controller profile and power settings. The first public test build is **20261001.5**: download the RP5's image (`kettle-<build>-rp5.img.xz`) from [kettlelinux.org](https://kettlelinux.org). Another device's image doesn't work on an RP5, nor the other way round.

## Installing
The RP5 starts Kettle from the SD card through a U-Boot, not through a bootloader swap as on the AYN devices. Neither way needs a bootloader unlock:
- **Retroid's U-Boot**, flashed once to the `loader` partition from a computer in fastboot mode (`fastboot flash loader u-boot-rp5.img`, the file is on the card's KETTLE partition). It keeps the A/B fallback for updates.
- **ROCKNIX's ABL**, if you already have it for ROCKNIX, Batocera or Knulli. No A/B fallback there.

The step-by-step guide is [INSTALL-RP5.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/INSTALL-RP5.md). On Windows, if `fastboot devices` lists nothing, install Google's USB driver: the steps are on [[AYN U-Boot]] and are the same for the RP5.

**Two screens exist.** Newer RP5s have a Visionox panel instead of the CH13726A, and nothing can tell them apart before the panel's driver runs: the wrong one leaves the screen black. If yours stays black, put an empty file named `visionox` on the card's KETTLE partition from a computer, and Kettle starts with the Visionox's devicetree.

## What's different
- **Controls**: the pad appears to Steam as a Steam Deck controller; the button below the right stick is Quick Access. The face buttons are labelled Nintendo-style, as on the [[AYN Thor]], and the desktop's controls ([[Desktop Mode]]) go by the labels.
- **GPU overclock**: Steam's manual GPU clock goes up to 750 MHz, per game, with ACD (the GPU's own voltage droop control). Automatic clocks stay at the stock 587 MHz. In Cleared Hot on a charging RP5, 750 MHz gave about 37 fps against 33 at 587 MHz, at 80 C.
- **Updates**: the RP5 has its own update stream; Steam's *Check for updates* only offers RP5 builds.

## Tested and not yet tested
Checked on an RP5 (CH13726A panel): starting from the SD card through U-Boot, the screen, GPU and Vulkan, the gamepad, touchscreen, speakers, Wi-Fi, Bluetooth, the microSD card at full speed (SDR104), and the GPU's memory bandwidth votes and overclock in a game.

Not tested yet: a Visionox RP5, starting from ROCKNIX's ABL, installing to the internal storage, sleep, rumble, headphones and DisplayPort audio, and the power settings on battery. The charger reports implausibly low input currents.

The details are in [docs/RP5.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/RP5.md).
