Welcome to the Kettle Linux wiki. Kettle Linux is a SteamOS-like distro for the AYN Odin 2 Portal and Thor, the Retroid Pocket 5 and Nova, and the KONKR Pocket FIT Elite. The [README](https://github.com/kettlelinux/kettlelinux#readme) gives an overview; these pages have the details. Downloads and release notes for each device are on [kettlelinux.org](https://kettlelinux.org).

**Devices**
- AYN Odin 2 Portal: the device Kettle started on
- [[AYN Thor]]: two screens; public test builds since 20260929.3
- [[AYN U-Boot]]: download AYN's U-Boot for the Portal and Thor, if the `loader` partition was erased
- [[Retroid Pocket 5]]: Snapdragon 865; first public test build 20261001.5
- [[Retroid Pocket Nova]]: the Portal's chip in a 4:3 handheld; first public test build 20261016.25
- [[KONKR Pocket FIT Elite]]: Snapdragon 8 Elite; first public test build 20261016.24

Each device gets its own image and its own updates, built from the same sources.

**Using Kettle**
- [[Desktop Mode]]: the desktop in Game Mode, gamepad controls, Kettle Welcome, Gaming Extras, Battle.net, Firefox
- [[Game Mode Plugins]]: Game Settings (frame generation, upscaling), Device Settings (lights, gyro, diagnostics), the Welcome tour
- [[Power, Clocks and Fan|Power-Clocks-and-Fan]]: TDP, profiles, GPU clock, fan curves, charge limit and speed, the Power applet
- [[Game Stores]]: Epic Games, GOG, Amazon Games and Battle.net in Game Mode, Flathub and Android games
- [[Games Outside Steam]]: ARM64EC Wine, FEX, DXVK/vkd3d-proton, Lutris, Heroic
- [[Android Games]]: Android games in Steam through Lepton
- [[Crash Reports]]: what's recorded when something crashes, and sharing a report
- [[Native ARM64 Games]]: running .NET games' own code on ARM64 instead of under FEX
- [[Suspend]]

**Building and developing**
- [[Building]]
- [[Repository Layout]]
- [[Project Status]]
- [[Boot Splash and Branding|Boot-Splash-and-Branding]]

**In the repository**
- [Installing](https://github.com/kettlelinux/kettlelinux/blob/main/docs/INSTALL.md): the bootloader, writing the card, first start (Portal and Thor); [the RP5's guide](https://github.com/kettlelinux/kettlelinux/blob/main/docs/INSTALL-RP5.md)
- [System updates](https://github.com/kettlelinux/kettlelinux/blob/main/docs/UPDATES.md): A/B image updates, disk layout, update server, publishing releases
- [Testing](https://github.com/kettlelinux/kettlelinux/blob/main/docs/TESTING.md): flashing and the hardware checklist
- [Internal install](https://github.com/kettlelinux/kettlelinux/blob/main/docs/INTERNAL-INSTALL.md): installing next to Android, backup and restore
- [Game Settings and the game database](https://github.com/kettlelinux/kettlelinux/blob/main/docs/GAME-DATABASE.md)
- [Native games](https://github.com/kettlelinux/kettlelinux/blob/main/docs/NATIVE-GAMES.md)
- [AYN Thor](https://github.com/kettlelinux/kettlelinux/blob/main/docs/THOR.md): what differs from the Portal, what has been checked on hardware
- [Retroid Pocket 5](https://github.com/kettlelinux/kettlelinux/blob/main/docs/RP5.md): the SM8250 port, what has been checked on hardware
- [Crash reports](https://github.com/kettlelinux/kettlelinux/blob/main/docs/CRASH-REPORTS.md): what's caught and shared, the report server
- [Adding a device](https://github.com/kettlelinux/kettlelinux/blob/main/docs/PORTING.md): what is shared, what is per device, and the steps for a new one
- [Kernel patch stack](https://github.com/kettlelinux/kettlelinux/blob/main/kernel/patches/README.md): where every patch comes from
