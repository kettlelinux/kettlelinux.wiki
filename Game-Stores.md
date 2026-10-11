The Game Stores plugin puts Epic Games, GOG and Amazon Games into Game Mode: sign in to a store,
browse your games, install one, and play it from the Steam library like any other game, without
going to the desktop. It also adds **Battle.net** to Steam (with Proton-CachyOS, as the desktop's
Kettle Welcome does), browses and installs **Flathub**'s ARM64 apps by category (games and their
genres, emulators, audio and video, utilities and more; RetroArch comes pointed at the aarch64
cores), and adds **Android** games from F-Droid or an APK file ([[Android Games]]). It's in Quick
Access > Game Stores.

<img src="https://raw.githubusercontent.com/kettlelinux/kettlelinux/main/packages/kettle-decky-plugins/welcome/assets/stores.jpg" alt="The Game Stores window" width="720">

- **Signing in**: each store's login page opens in Steam's own browser, with the on-screen
  keyboard and any captcha the store asks for.
- **Installing**: install, update and uninstall, one job at a time, to `~/Games/Heroic` or to an
  SD card or USB drive chosen under Downloads (its free space is shown before anything is put on
  it). Epic and GOG games come with the DLC you own.
- **Playing**: each installed game is added to Steam as a shortcut that runs with Proton, through
  `kettle-store-run`, which adds the store's launch arguments (Epic's login). GOG games get their
  install script and redistributables run first, as GOG Galaxy does.
- **Cloud saves** (Epic and GOG): newer saves are downloaded before the game starts and new ones
  uploaded after it exits. On by default; Cloud saves under Downloads turns it off.
- **Per-game settings**: the games show in Game Settings (all its tabs) like Steam games. The game database (shared settings, votes) is off for them, as their Steam
  appids are only this device's.
- **Shared with Heroic**: the plugin uses Heroic's store tools (legendary, gogdl and nile, built
  for ARM64) and Heroic's config, so desktop Heroic sees the same sign-ins and installed games.

- **Installed** (tab and Quick Access button): everything installed through Game Stores, with
  its size, Update (and Update all) and Uninstall; Android games too where Lepton is installed.
- **Mod Manager** (tab and Quick Access button): adds Amethyst Mod Manager (MO2-style: Nexus
  Collections, Wabbajack lists, LOOT, about 100 games; finds games in Steam, Heroic and Lutris)
  to Steam once, as the nested desktop with the app started in it, and starts it. Built from
  source (`packages/amethyst-mod-manager`, with libloot and our PySide6 6.8.0).
- **Flathub apps that aren't games** open in the nested desktop, with the desktop's controller
  layout; an app's page has an "Open in the desktop" toggle.

How it works, file by file, and what isn't done yet:
[docs/GAME-STORES.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/GAME-STORES.md).
