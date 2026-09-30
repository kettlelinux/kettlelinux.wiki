The AYN Thor has the same SoC as the Odin 2 Portal (Snapdragon 8 Gen 2), so Kettle on the Thor is the same system, set up for its two screens, lid and controls. The first public test build is **20260929.3**: download it from [kettlelinux.org](https://kettlelinux.org) (the Thor's image, `kettle-<build>-thor.img.xz`) and follow the [install guide](https://github.com/kettlelinux/kettlelinux/blob/main/docs/INSTALL.md). The Portal's image doesn't work on a Thor, nor the other way round.

## The two screens
- **Game Mode**: Steam runs on the top screen. The bottom screen runs a touch shell of its own (Plasma Mobile's), for a browser, a guide or a chat next to a game. Its touches never reach Steam, and touching it keeps the top screen from dimming.
- **Quick Access > Screens** turns the bottom screen off or on (remembered across restarts) and sets its brightness. Steam's own brightness slider sets the top screen's. When Steam dims the screen for idleness, both screens dim together.
- **Desktop Mode** uses both screens, the bottom one centred under the top one, each touchscreen on its own screen.

## Controls
- The pad appears to Steam as a Steam Deck controller, as on the Portal. The **AYN key** opens Steam's Quick Access menu.
- The Thor's face buttons are labelled Nintendo-style (A on the right, B at the bottom). The desktop's gamepad controls ([[Desktop Mode]]) go by the labels, so A is still left click and B right click.

## Updates
The Thor has its own update stream: Steam's *Check for updates* only offers Thor builds, and a Portal update can't be installed on a Thor.

## Tested and not yet tested
Checked on a Thor: starting from the SD card through U-Boot, both screens and touchscreens, the speakers and microphone, Wi-Fi, Bluetooth hardware, the controls, the TDP limit and fan, suspend and resume, and hardware video in Firefox.

Not tested yet: starting from the ROCKNIX ABL (whether its menu offers a Thor), the Kettle Installer (internal storage), headphones, the lid, and power on battery (the Thor uses the Portal's power limits for now). The microSD card runs in its slower mode (about 13 MB/s) until the faster one has been tried on a Thor.

The details, and the full list of what is still to check, are in [docs/THOR.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/THOR.md).
