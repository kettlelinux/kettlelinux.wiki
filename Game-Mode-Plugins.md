Kettle ships Decky Loader with its own plugins, all in Quick Access under the plug icon: **Game
Settings**, **Game Stores** ([[Game Stores]]), **Device Settings**, **Crash Reports**
([[Crash Reports]]) and **Welcome**. Every game enhancement is off by default and turned on per
game.

| Game Settings | Device Settings | Quick Access |
|:-:|:-:|:-:|
| <img src="https://raw.githubusercontent.com/kettlelinux/kettlelinux/main/packages/kettle-decky-plugins/welcome/assets/gs-compat.jpg" alt="Game Settings' Compat tab" width="220"> | <img src="https://raw.githubusercontent.com/kettlelinux/kettlelinux/main/packages/kettle-decky-plugins/welcome/assets/ds-power.jpg" alt="Device Settings' Power tab" width="220"> | <img src="https://raw.githubusercontent.com/kettlelinux/kettlelinux/main/packages/kettle-decky-plugins/welcome/assets/plugins.jpg" alt="The Quick Access plugin list" width="220"> |

- **Game Settings** is everything set per game, a tab each under a game picker that starts on
  the running game and lists every installed game, so a game can be set up before it's launched:
  **Compat**, **Perf** (fan, CPU, Auto TDP and the game's own refresh rate: see
  [[Power, Clocks and Fan|Power-Clocks-and-Fan]]), **Upscale**, **Frame Gen**, and **Extras**,
  which isn't per game: GE-Proton, Proton-CachyOS and AMD FSR 3.1. **All games** in the picker
  edits the defaults. Settings are kept when a game is turned off. Frame Generation and Upscaling
  were plugins of their own up to 1.12.0-35; their settings stay in those plugins' settings
  folders (`~/homebrew/settings/kettle-framegen`, `kettle-upscaling`).
- **Device Settings** is the device's own settings, a tab each: **Power** (charge limit and
  speed, the all-games refresh rate), **Lights**, **Gyro** (where kettle-motion is installed),
  **Screens** (the Thor's bottom screen) and **System** (the start-up mode, the SSH server, reset),
  and a **Diagnostics** window with the live readout and everything about the device. It replaced
  the Power, Lights, Gyro and Screens plugins.

Decky Loader runs natively (system Python, `plugin_loader.service`) with its self-updater
patched out; our plugins sit in `/usr/share/decky/plugins` and are linked into
`/home/.kettle/decky/plugins`. That folder, where Decky's store installs plugins too, belongs
to root and is outside the home directory: Decky runs whatever is in it (as root, if a plugin
asks), and Game Mode's reset, SSH and bootloader actions trust Decky's plugins, so nothing
running as the user may add one. Each plugin's settings, data and logs stay in `~/homebrew`.

Game Mode can't ask for a password, so turning SSH on, erasing everything (Device Settings or
Steam's Factory Reset) and updating the ROCKNIX ABL wait instead for **Volume Up and Volume Down
held together for a second**, within 30 seconds; Device Settings shows a notification saying so,
and the desktop's Reset Kettle window too. Root checks the device's own buttons
(`/usr/lib/kettle/confirm-keys`), which no program running as the user can press in its place,
whereas a dialog could be clicked by one. From a terminal, `sudo` asks for the password instead.

- **Frame Gen** (Game Settings' tab; `packages/kettle-framegen`, ours; Proton ARM64 games use the native
  Vulkan loader, so an aarch64 Vulkan layer covers them). It runs on the game's own VkDevice.
  Each presented frame is copied to a history, a luma pyramid gives block motion between it
  and the previous frame (coarse to fine, vectors centred between the two frames), and one
  in-between frame is warped from both, each pixel choosing between neighbouring block
  vectors and zero by how well a three-pixel strip matches (keeps motion edges and HUDs
  clean), then presented ahead of the real one with FIFO. On a scene cut (most blocks
  unmatched) the generated frames are the nearer real frame instead of a blend. Loaded only
  with `KETTLE_FG=1` in the game's launch options; settings in
  `~/.config/kettle-framegen/<appid>.conf`, reread live, including `stats = 1` (GPU time per
  stage in the game's log) and `dump = <dir>` (saves the next previous/generated/current
  frames; `KETTLE_FG_STATS=1` and `KETTLE_FG_DUMP=<dir>` do the same at launch). Tested with
  Skyrim SE (60 fps base, 120 shown at 2×, 1.95 ms of GPU per rendered frame at 1280×720 with
  flow scale 0.5) and Deep Rock Galactic, and on a desktop RADV GPU (Vulkan validation and
  sync validation clean, 8- and 10-bit swapchains).

  The HUD is held where the scene shows through it, and HUD content that slides (a compass,
  for one) follows its own motion rather than the scene's.

  It always generates 2×, because the layer shows each generated frame and the real one back
  to back with FIFO, so pacing is only even at refresh = 2 × base. The tab offers as base frame
  rates half of each refresh rate the panel has, 25 fps and up (Portal 25, 30, 60, 72, 82;
  Thor 30, 60), 30 by default, and holds that refresh rate while the game runs (Frame Gen's
  rate, else the game's own, else the all-games one; the Perf tab's per-game rate is locked
  while Frame Gen is on). The display holds the game to its base rate, so no DXVK/vkd3d frame
  cap is written (ones older versions wrote are cleared). Also: flow scale (0.5 by default:
  0.8 doubles the motion cost on the Adreno 740 for no visible gain), swapchain image count,
  gamescope WSI bypass. Settings live in `games.json` (in `kettle-framegen`'s settings folder);
  older ones carry over (a cap the panel has becomes its rate, anything else the nearest rate
  below). Turned off while a game runs, it writes multiplier 1, since the layer is loaded at
  launch. The multiplier setting, the automatic cap and its sampler, the V-Sync pacing toggle
  and Low latency are gone: Low latency made Deep Rock Galactic stutter (the previous frame
  still waiting at 41-50% of presents).
  (An lsfg-vk engine, needing the user's own
  Lossless Scaling, was dropped once this one outdid it; the plugin clears the launch options
  it wrote.)
- **Upscale** (Game Settings' tab): two layers, both per game.
  - **gamescope (any game)**: render resolution (Steam's per-game resolution override) plus
    Steam's scaling filter and sharpness for the running game. Our `packages/gamescope`
    rebuilds deckard's gamescope (same commit, e383171f) with Valve's SGSR 1 backport from
    3.16.29, so Steam's "Sharp" runs Qualcomm's Snapdragon GSR 1 followed by RCAS; our 0009
    adds `gamescopectl steam_sharp_filter fsr|sgsr|…` to choose what Sharp runs (default sgsr).
    Verified on the Portal.
  - **OptiScaler (DX11/DX12 games with DLSS, FSR 2+ or XeSS)**: the game's upscaler inputs go
    to a temporal upscaler chosen in the tab: **SGSR 2** (Qualcomm, tuned for Adreno; the
    default), **Arm ASR** (Arm's FSR 2.2-derived mobile upscaler, balanced or quality preset)
    or **FSR 2.2**. Upstream OptiScaler is x86-64 and its Detours hooks fault on Proton ARM64's
    ARM64EC dxgi/DXVK/winevulkan (Skyrim SE), so `packages/optiscaler-arm64ec` builds the
    [Sloptiscaler](https://github.com/justradical/Sloptiscaler) fork as an ARM64EC DLL
    (llvm-mingw), which runs natively inside the FEX-emulated game. Our patches: 0001 guards
    SGSR 2's kernel weight sum, which cancelled to ~0 at some sub-pixel phases and showed as
    vertical strips of black/white pixels moving with each frame while turning; 0002 handles
    display-resolution motion vectors (UE's DLSS plugin default); 0003/0004 add Arm ASR with a
    D3D12 backend for its API and DXIL built from its HLSL (ASR 25.06's performance preset is
    broken upstream, so the tab offers balanced and quality); 0005 builds FSR 2.2.1's DX12
    shaders with Linux dxc instead of AMD's compiler under Wine. dxc comes from
    `packages/directx-shader-compiler` (build-time only; built with CMake's own flags, since
    with makepkg's it segfaults). Tested with Deep Rock Galactic (DX12, DLSS through
    Streamline, NVIDIA spoofing on): SGSR 2 1279×720 → 1920×1080 at DLSS Quality, ~2.2 ms/frame
    GPU (~13% of a 60 fps frame). ASR and FSR 2.2 are verified on the Portal too. DX11
    games use the 11-on-12 bridge; Vulkan games always get SGSR 2 (the Vulkan SGSR 2 shaders are
    precompiled SPIR-V without 0001/0002, and untested). FSR 3.1+ and XeSS are loaded from
    AMD's/Intel's own DLLs at runtime, which aren't shipped. Turning it on copies OptiScaler
    into the game's folder (game folder and proxy DLL name are chosen in the tab, `dxgi.dll`
    by default) and adds `WINEDLLOVERRIDES=<proxy>=n,b` to its launch options; turning it off
    removes both and restores any file it moved aside. It can't stay in the folder while off,
    since Proton sets dxgi/d3d12 to native and would load it. The game's `OptiScaler.ini`
    (upscaler, render scale, RCAS sharpening, NVIDIA spoofing so games offer DLSS, overlay key)
    is parked in `kettle-upscaling`'s settings folder while the game is off.
  - **AMD FSR 3.1** (optional component, downloaded on request from Game Settings' Extras tab, from
    AMD's FidelityFX SDK v2.3.0, pinned sha256): AMD's signed x86-64 DLLs load fine next to the
    ARM64EC OptiScaler under FEX, adding **FSR 3.1** to the upscaler list and **FSR frame
    generation** (from the upscaler's inputs, with optional HUDFix, or the game's own FSR 3 FG).
    The DLLs are copied into a game's folder only while its settings use them. In Deep Rock
    Galactic, FSR 3.1 cost ~3.9 ms/frame more than SGSR 2 and looked the same; its frame
    generation ran (FfxApi FG 3.1.6) but felt choppy, so the Frame Gen tab remains
    the recommended way to generate frames.
- **Compat** (Game Settings' first tab): per-game compatibility settings, so a game can be got running without
  typing launch options. For the selected game: the Proton version; presets (FEX fastest /
  safer / most accurate, DirectX 11 and 12 GPU checks, GPU hangs); every FEX, DXVK, vkd3d,
  Turnip and Proton option in one catalog; custom variables and DLL overrides; saved profiles to
  reuse on other games; and Kettle's own game fixes, shown and undoable. It only takes out the
  launch options it wrote, and puts back what was there before.
  - **Engine**: what the game is built on (Unity, Unreal, Source, Godot, GameMaker, RPG Maker,
    .NET and more), Windows or native Linux build, and Easy Anti-Cheat / BattlEye, found from the
    files in its install folder. FEX settings that suit the engine are suggested, applied only
    when the player picks Apply.
  - **Run natively on ARM64**, for the Linux builds of FNA, XNA, MonoGame and .NET games: the
    game's own code runs on ARM64 instead of its x86-64 build under FEX ([[Native ARM64 Games]]).
  - **The game database** (games.kettlelinux.org): settings that worked can be shared after 5
    minutes of play with them, and other players apply them and vote. **Use verified settings
    automatically** (off by default) applies the best verified entry for this device type to
    games the player hasn't changed.
  Details: [docs/GAME-DATABASE.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/GAME-DATABASE.md).
- **Lights** (Device Settings' tab): the RGB rings around the sticks on all three devices, and the Portal's light by
  the power button (`kettle-ledd`, `packages/kettle-leds`). Sticks: off, a color for both or each,
  the battery level (red to green, pulsing while charging, blinking at 10% or below), breathe or
  rainbow, with brightness and speed. Power light (Portal): the battery level, charging, a color
  or off. They run in Desktop Mode too; asleep, the stick rings turn off and the power light dims
  to 1%.
- **Welcome**: a full-screen tour that opens once, on the first Game Mode boot, then stays
  reachable from its Quick Access panel: a page per part of Kettle (Quick Access, Game Settings'
  tabs, Upscaling, Frame Gen, Game Stores, Device Settings, the desktop), each with screenshots
  taken on an Odin 2 Portal (`welcome/assets`, imported into the bundle and served by Decky from
  `dist/assets`), buttons that open it, and a Next button. A page about a plugin the device
  doesn't have isn't shown. The Desktop page covers both the desktop in Game Mode (the library's
  Desktop entry, which Welcome adds once per device) and Desktop Mode.
  It also applies game fixes (`welcome/src/fixes.ts`): launch options a game needs to run here
  at all, added once to a game in the library (recorded in the plugin's `fixes.json`, so
  removing one keeps it off). **DOOM Eternal**: its idTechLauncher refuses non-NVIDIA/AMD/Intel
  GPUs ("GPU Validation Failed"), so a `bash -c` wrapper swaps it for `DOOMEternalx64vk.exe`
  in `%command%`; the game itself runs on the Adreno.
  What Welcome used to do itself moved to the plugin it belongs with: the start-up mode, SSH and
  reset to Device Settings' System tab; Gaming Extras' Flathub apps, Battle.net and Android games
  to Game Stores; the Protons and optional components (`components.json`, pinned sha256,
  unpacked to `~/.local/share/kettle/components/<id>`) to Game Settings' Extras tab.

  <img src="https://raw.githubusercontent.com/kettlelinux/kettlelinux/main/packages/kettle-decky-plugins/welcome/assets/gs-upscale.jpg" alt="Game Settings' Upscale tab" width="220"> <img src="https://raw.githubusercontent.com/kettlelinux/kettlelinux/main/packages/kettle-decky-plugins/welcome/assets/gs-framegen.jpg" alt="Game Settings' Frame Gen tab" width="220"> <img src="https://raw.githubusercontent.com/kettlelinux/kettlelinux/main/packages/kettle-decky-plugins/welcome/assets/ds-lights.jpg" alt="Device Settings' Lights tab" width="220">

Licensing: kettle-framegen and the plugins are ours (BSD-3-Clause).

