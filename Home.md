Welcome to the Kettle Linux wiki. Kettle Linux is a SteamOS-like distro for the AYN Odin 2 Portal and the AYN Thor. The [README](https://github.com/kettlelinux/kettlelinux#readme) gives an overview; these pages have the details. Downloads and release notes for each device are on [kettlelinux.org](https://kettlelinux.org).

**Devices**
- AYN Odin 2 Portal: the device Kettle started on
- [[AYN Thor]]: two screens; first public test build 20260929.3

Each device gets its own image and its own updates, built from the same sources.

**Using Kettle**
- [[Desktop Mode]]: gamepad controls, Kettle Welcome, Gaming Extras, Firefox
- [[Game Mode Plugins]]: Frame Generation, Upscaling, Welcome
- [[Power, Clocks and Fan|Power-Clocks-and-Fan]]: TDP, profiles, GPU clock, fan curves, the Power applet
- [[Games Outside Steam]]: ARM64EC Wine, FEX, DXVK/vkd3d-proton, Lutris, Heroic
- [[Android Games]]: Android games in Steam through Lepton
- [[Suspend]]

**Building and developing**
- [[Building]]
- [[Repository Layout]]
- [[Project Status]]
- [[Boot Splash and Branding|Boot-Splash-and-Branding]]

**In the repository**
- [Installing](https://github.com/kettlelinux/kettlelinux/blob/main/docs/INSTALL.md): the bootloader, writing the card, first start (both devices)
- [System updates](https://github.com/kettlelinux/kettlelinux/blob/main/docs/UPDATES.md): A/B image updates, disk layout, update server, publishing releases
- [Testing](https://github.com/kettlelinux/kettlelinux/blob/main/docs/TESTING.md): flashing and the hardware checklist
- [Internal install](https://github.com/kettlelinux/kettlelinux/blob/main/docs/INTERNAL-INSTALL.md): installing next to Android, backup and restore
- [AYN Thor](https://github.com/kettlelinux/kettlelinux/blob/main/docs/THOR.md): what differs from the Portal, what has been checked on hardware
- [Adding a device](https://github.com/kettlelinux/kettlelinux/blob/main/docs/PORTING.md): what is shared, what is per device, and the steps for a new one
- [Kernel patch stack](https://github.com/kettlelinux/kettlelinux/blob/main/kernel/patches/README.md): where every patch comes from
