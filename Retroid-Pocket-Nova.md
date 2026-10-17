The Retroid Pocket Nova has the Odin 2 Portal's chip (QCS8550, Snapdragon 8 Gen 2, Adreno 740) in Retroid's 4:3 handheld. It runs the same system as the Portal, with its own devicetree, firmware, audio profile, controller profile and power settings. The first public test build is **20261016.25**: download the Nova's image (`kettle-<build>-rpnova.img.xz`) from [kettlelinux.org](https://kettlelinux.org). Another device's image doesn't work on a Nova, nor the other way round.

## Installing
There is no U-Boot for Retroid's SM8550 devices, so the Nova starts Kettle from the SD card through **ROCKNIX's ABL** in place of Retroid's bootloader, as ROCKNIX does. The ABL starts steamcl, so updates keep their A/B fallback. Installing the ABL from Android needs root, which Retroid's own Android build doesn't have; a Nova that already runs ROCKNIX's ABL (for ROCKNIX, Batocera or Knulli) is ready. Once Kettle runs, `kettle-abl-update` keeps the ABL up to date, and `--restore-stock` puts Retroid's bootloader back from the copy it saved.

How it boots, in detail: [docs/RPNOVA.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/RPNOVA.md).

## What's different
- **Screen**: 4:3, 60 or 120 Hz. Steam's UI is laid out at a Steam Deck's pixel density.
- **Controls**: one Steam Deck controller in Steam, with the back paddles; the face buttons go by their labels (Nintendo-style).
- **Gyro and battery profile**: the Nova's sensors and its battery profile live in its own ADSP firmware, which can't ship in the image. On the first start, `kettle-adsp-firmware` copies it from the Nova's Android and starts the ADSP with it (the Odin 2's firmware is the fallback, without the gyro).
- **Charging**: Steam's charge limit and Device Settings' charge speeds (Fast 7 A, Balanced 3 A, Slow 1.5 A), as on the Portal.
- **Updates**: the Nova has its own update stream.

## Tested and not yet tested
Checked on a Nova: starting from the SD card and from the internal storage, A/B updates, the screen, touch and brightness, speakers, the stick lights, Wi-Fi and Bluetooth, every button, the gyro in a game, charging with the charge limit and speeds, the fan, the performance profiles, and deep sleep (the chip reaches its lowest power state and wakes cleanly).

Not tested yet: the headphone jack and microphone, the lowest brightness levels, the TDP range under a game (a placeholder for now), and the battery over a full discharge. The speakers use the Odin 2's amplifier tuning.
