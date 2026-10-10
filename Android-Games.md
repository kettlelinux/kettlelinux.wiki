Kettle runs Android games in Steam through **Lepton**, the Android compatibility layer Valve made for the Steam Frame. An Android game added to Steam is set to the compatibility tool **Lepton (Kettle)** and plays in Game Mode like any other game, with the built-in controls (Steam Input's virtual gamepad is passed into Android).

## Adding games
In Game Mode, Quick Access > **Game Stores** > **Android games** adds an APK file or a game from
F-Droid. In Desktop Mode, open **Kettle Welcome**, then **Android**:
- **Add an APK file** you already have. `.xapk` and `.apks` bundles work too: their split APKs and OBB data are installed together.
- **Search F-Droid** and add a game from there.
- **Google Play** (optional, off until you sign in): sign in with a Google account in Firefox, then search and download games. This uses [apkeep](https://github.com/EFForg/apkeep), a downloader Google doesn't support, and Google may restrict accounts it finds using one, so a second Google account is the safer choice.

You can also right-click an APK in the Files app (Dolphin) and choose **Add to Steam as Android game**. The same page lists the games you have added and removes them (the Steam shortcut, the game's files, its saves and its container).

The first Android game asks Steam to download Lepton (app 3029110). Kettle uses Steam's copy of Valve's Android image as it is; it doesn't ship one.

## What doesn't work
- Android's status and navigation bars show, and can cover buttons in some games.
- Games that need Google Play services, or buy things through Google Play inside the game.
- Games made only for x86, or for Android 12 and newer (Lepton runs Android 11).

## How it works
`packages/kettle-lepton` builds Valve's public launcher (`compat_tool`) with Kettle's patches: the 2D window by default (there is no headset), Steam Input's gamepads passed in, split APKs, and launcher activities declared as `<activity-alias>`. The game runs in a rootless podman container on Valve's Android image, drawn by gamescope as a window (gamescope 0010 brings it to the front). `kettle-android-games` does the adding, listing and removing, from the command line too:

```
kettle-android-games add FILE          kettle-android-games list
kettle-android-games remove PACKAGE    kettle-android-games fdroid-search TEXT
kettle-android-games play-search TEXT  kettle-android-games play-add APP
```

Steam must be running: shortcuts are added through the Steam client.
