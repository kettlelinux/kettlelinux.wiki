The KONKR Pocket FIT Elite is Kettle's first device with a Snapdragon 8 Elite (SM8750: Oryon CPU cores, Adreno 830). It runs the same system as the other devices, with its own kernel support, firmware, audio profile, controller profile and power settings. The first public test build is **20261016.24**: download its image (`kettle-<build>-pocketfitelite.img.xz`) from [kettlelinux.org](https://kettlelinux.org). Another device's image doesn't work on it, nor the other way round.

## Installing
There is no U-Boot for SM8750, so the Pocket FIT Elite starts Kettle from the SD card through **ROCKNIX's SM8750 ABL** in place of the stock bootloader, as ROCKNIX does. The units seen so far come with their bootloader unlocked, and the stock Android has a root helper, which installing the ABL needs. Back up the stock ABL first. The ABL starts steamcl, so updates keep their A/B fallback.

How it boots, in detail: [docs/POCKETFITELITE.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/POCKETFITELITE.md).

## What's different
- **Performance**: about 1.8× an Odin 2 Portal in a GPU-bound game (The Witcher 3 at 720p, about 55 fps against 30) and about 1.6× across all CPU cores. "Use all 8 CPU cores" in Game Settings lets a game use every core.
- **Screen**: 1080x1920, 60, 90, 120 or 144 Hz.
- **Controls**: the gamepad MCU and the system buttons as one Steam Deck controller in Steam.
- **Sleep**: deep sleep at about 14 mA.
- **Charging**: Steam's charge limit and Device Settings' charge speeds.
- **Updates**: its own update stream.

## Tested and not yet tested
Checked on a unit: starting from the SD card and from the internal storage, the screen and touch, the Adreno 830 with Turnip Vulkan, the controls, speakers, Wi-Fi and Bluetooth, the fan, charging with the charge limit and speeds, sleep (20 of 20 cycles, and overnight), and A/B updates.

Known issues: the Wi-Fi now and then stops answering after a boot or a wake (a restart brings it back), and there is no gyro or rumble yet. Not tested yet: the stick lights, the headphone jack, DisplayPort out and its audio, and Desktop Mode's screen rotation.
