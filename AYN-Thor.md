The AYN Thor has the same SoC as the Odin 2 Portal (Snapdragon 8 Gen 2), so Kettle on the Thor is the same system, set up for its two screens, lid and controls. The current public test build is **20261001.4**: download it from [kettlelinux.org](https://kettlelinux.org) (the Thor's image, `kettle-<build>-thor.img.xz`) and follow the [install guide](https://github.com/kettlelinux/kettlelinux/blob/main/docs/INSTALL.md). The Portal's image doesn't work on a Thor, nor the other way round. If the Thor's U-Boot no longer starts, [[AYN U-Boot]] has a download to put it back.

## The two screens
- **Game Mode**: Steam runs on the top screen. The bottom screen shows the **Performance app** and runs a touch shell of its own (Plasma Mobile's), for a browser, a guide or a chat next to a game. Its touches never reach Steam, and touching it keeps the top screen from dimming.
- **Device Settings > Screens** (Quick Access) turns the bottom screen off or on (remembered across restarts) and sets its brightness. Steam's own brightness slider sets the top screen's. When Steam dims the screen for idleness, both screens dim together.
- **Desktop Mode** uses both screens, the bottom one centred under the top one, each touchscreen on its own screen.

## The Performance app
Always open on the bottom screen in Game Mode, and reopened if it's closed or crashes. Its four tabs are along its bottom edge:

| <img src="https://raw.githubusercontent.com/kettlelinux/kettlelinux/main/packages/kettle-decky-plugins/welcome/assets/thor-stats.jpg" width="200" alt="Stats tab"> | <img src="https://raw.githubusercontent.com/kettlelinux/kettlelinux/main/packages/kettle-decky-plugins/welcome/assets/thor-trackpad.jpg" width="200" alt="Trackpad tab"> | <img src="https://raw.githubusercontent.com/kettlelinux/kettlelinux/main/packages/kettle-decky-plugins/welcome/assets/thor-keyboard.jpg" width="200" alt="Keyboard tab"> | <img src="https://raw.githubusercontent.com/kettlelinux/kettlelinux/main/packages/kettle-decky-plugins/welcome/assets/thor-settings.jpg" width="200" alt="Settings tab"> |
|:-:|:-:|:-:|:-:|
| Stats | Trackpad | Keyboard | Settings |

- **Stats**: the game's frame rate, frame time, 1% low and a frame-time graph of the last 10 seconds (with the rate before frame generation when it's on), power draw against the TDP limit, battery and time left, CPU load and clocks, GPU clock and load, temperatures, fan, memory, and the performance profile. The overlay doesn't need to be on.
- **Trackpad**: the bottom screen as a mouse for the top one, over Steam and the game. One finger moves the pointer, a tap clicks (two fingers: right click), two fingers scroll, and Left and Right buttons along the bottom stay down while touched.
- **Keyboard**: a US PC keyboard, Esc and F1-F12 to the arrow keys. Keys are down while touched, so they hold in games; Shift, Ctrl and Alt latch for the next key.
- **Settings**: the top screen's refresh rate (all games', and the running game's own), the bottom screen's brightness and 30 Hz, the trackpad's speed, Steam's performance profile, TDP limit and GPU clock, Auto TDP and the fan and CPU settings of Game Settings' Perf tab (for the running game or all games), and charging (charge limit, charge speed). They are the same settings Quick Access has: a change on either side shows on the other.

## Controls
- The pad appears to Steam as a Steam Deck controller, as on the Portal. The **AYN key** opens Steam's Quick Access menu.
- The **power button** in Game Mode: a short press sleeps and wakes, a long press opens Steam's power menu.
- **The lid**: closing it sleeps, also right after a wake-up, and a sleeping Thor stays asleep until the lid opens.
- The Thor's face buttons are labelled Nintendo-style (A on the right, B at the bottom). The desktop's gamepad controls ([[Desktop Mode]]) go by the labels, so A is still left click and B right click.

## Updates
The Thor has its own update stream: Steam's *Check for updates* only offers Thor builds, and a Portal update can't be installed on a Thor.

## Tested and not yet tested
Checked on a Thor: starting from the SD card through U-Boot, both screens and touchscreens, the speakers and microphone, Wi-Fi, Bluetooth hardware, the controls, the TDP limit and fan, suspend and resume, and hardware video in Firefox.

Not tested yet: starting from the ROCKNIX ABL (whether its menu offers a Thor), headphones, and power on battery (the Thor uses the Portal's power limits for now). The microSD card runs in its slower mode (about 13 MB/s) until the faster one has been tried on a Thor.

The details, and the full list of what is still to check, are in [docs/THOR.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/THOR.md).
