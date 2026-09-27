Kettle ships Decky Loader with its own plugins. Every enhancement is off by default and turned on per game.

Decky Loader runs natively (system Python, `plugin_loader.service`) with its self-updater
patched out; our plugins sit in `/usr/share/decky/plugins` and are linked into
`~/homebrew/plugins`. Both are per game: a game picker at the top of each Quick Access panel
starts on the running game and lists every installed game, so a game can be set up before
it is launched. Settings are kept when a game is turned off.

- **Frame Generation** (`packages/kettle-framegen`, ours; Proton ARM64 games use the native
  Vulkan loader, so an aarch64 Vulkan layer covers them). It runs on the game's own VkDevice.
  Each presented frame is copied to a history, a luma pyramid gives block motion between it
  and the previous frame (coarse to fine, vectors centred between the two frames), and 1–3
  in-between frames are warped from both, each pixel choosing between neighbouring block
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

  On/off, multiplier 2–4×, flow scale (0.5 by default: 0.8 doubles the motion cost on the
  Adreno 740 for no visible gain), V-Sync (FIFO) pacing, swapchain image count, gamescope WSI
  bypass. Settings live in the plugin's `games.json`. Multiplier and flow scale apply live.
  The base frame rate is capped
  per game inside the renderer (`DXVK_CONFIG` `dxgi/d3d9.maxFrameRate`, `VKD3D_FRAME_RATE`):
  Steam's own limiter is enforced by gamescope on every presented frame, generated ones
  included, so it halves the real frame rate. The default, **Auto**, measures each game: our
  mangoapp (`packages/mangohud` 0005) writes the focused app's frame rate to
  `$XDG_RUNTIME_DIR/kettle-fps`, the plugin divides it by the multiplier while the layer is
  loaded, and after each session picks the highest evenly paced cap the game held (refresh a
  multiple of cap × multiplier: 60/30/20/15 at 2× on 120 Hz), probing one step up when it sat
  at its cap and not retrying steps it couldn't hold. 3×/4× from a ~30 fps base warp visibly,
  so the multiplier stays the user's choice. (An lsfg-vk engine, needing the user's own
  Lossless Scaling, was dropped once this one outdid it; the plugin clears the launch options
  it wrote.)
- **Upscaling**: two layers, both per game.
  - **gamescope (any game)**: render resolution (Steam's per-game resolution override) plus
    Steam's scaling filter and sharpness for the running game. Our `packages/gamescope`
    rebuilds deckard's gamescope (same commit, e383171f) with Valve's SGSR 1 backport from
    3.16.29, so Steam's "Sharp" runs Qualcomm's Snapdragon GSR 1 followed by RCAS; our 0009
    adds `gamescopectl steam_sharp_filter fsr|sgsr|…` to choose what Sharp runs (default sgsr).
    Built, not yet run on the device.
  - **OptiScaler (DX11/DX12 games with DLSS, FSR 2+ or XeSS)**: the game's upscaler inputs go
    to a temporal upscaler chosen in the panel: **SGSR 2** (Qualcomm, tuned for Adreno; the
    default), **Arm ASR** (Arm's FSR 2.2-derived mobile upscaler, balanced or quality preset)
    or **FSR 2.2**. Upstream OptiScaler is x86-64 and its Detours hooks fault on Proton ARM64's
    ARM64EC dxgi/DXVK/winevulkan (Skyrim SE), so `packages/optiscaler-arm64ec` builds the
    [Sloptiscaler](https://github.com/justradical/Sloptiscaler) fork as an ARM64EC DLL
    (llvm-mingw), which runs natively inside the FEX-emulated game. Our patches: 0001 guards
    SGSR 2's kernel weight sum, which cancelled to ~0 at some sub-pixel phases and showed as
    vertical strips of black/white pixels moving with each frame while turning; 0002 handles
    display-resolution motion vectors (UE's DLSS plugin default); 0003/0004 add Arm ASR with a
    D3D12 backend for its API and DXIL built from its HLSL (ASR 25.06's performance preset is
    broken upstream, so the panel offers balanced and quality); 0005 builds FSR 2.2.1's DX12
    shaders with Linux dxc instead of AMD's compiler under Wine. dxc comes from
    `packages/directx-shader-compiler` (build-time only; built with CMake's own flags, since
    with makepkg's it segfaults). Tested with Deep Rock Galactic (DX12, DLSS through
    Streamline, NVIDIA spoofing on): SGSR 2 1279×720 → 1920×1080 at DLSS Quality, ~2.2 ms/frame
    GPU (~13% of a 60 fps frame). ASR and FSR 2.2 are built, not yet run on the device. DX11
    games use the 11-on-12 bridge; Vulkan games always get SGSR 2 (the Vulkan SGSR 2 shaders are
    precompiled SPIR-V without 0001/0002, and untested). FSR 3.1+ and XeSS are loaded from
    AMD's/Intel's own DLLs at runtime, which aren't shipped. Turning it on copies OptiScaler
    into the game's folder (game folder and proxy DLL name are chosen in the panel, `dxgi.dll`
    by default) and adds `WINEDLLOVERRIDES=<proxy>=n,b` to its launch options; turning it off
    removes both and restores any file it moved aside. It can't stay in the folder while off,
    since Proton sets dxgi/d3d12 to native and would load it. The game's `OptiScaler.ini`
    (upscaler, render scale, RCAS sharpening, NVIDIA spoofing so games offer DLSS, overlay key)
    is parked in the plugin's settings while the game is off.
  - **AMD FSR 3.1** (optional component, downloaded on request by the Welcome plugin from
    AMD's FidelityFX SDK v2.3.0, pinned sha256): AMD's signed x86-64 DLLs load fine next to the
    ARM64EC OptiScaler under FEX, adding **FSR 3.1** to the upscaler list and **FSR frame
    generation** (from the upscaler's inputs, with optional HUDFix, or the game's own FSR 3 FG).
    The DLLs are copied into a game's folder only while its settings use them. In Deep Rock
    Galactic, FSR 3.1 cost ~3.9 ms/frame more than SGSR 2 and looked the same; its frame
    generation ran (FfxApi FG 3.1.6) but felt choppy, so the Frame Generation plugin remains
    the recommended way to generate frames.
- **Welcome**: a full-screen page that opens once, on the first Game Mode boot (a tour of
  Kettle, Game Mode and the desktop mode controls), then stays reachable from its Quick
  Access panel. Its Welcome tab has **Start up in**: Game Mode (the default) or Desktop,
  steamos-manager's default login mode (`steamosctl`, on the user's session bus). Its setup checklist offers optional components: software that can't be
  shipped in the image, listed
  in `welcome/components.json` with its upstream URL and a pinned sha256, downloaded only when
  the user asks, verified, and unpacked to `~/.local/share/kettle/components/<id>`. The list is
  empty for now; an entry belongs there only when the component can't be built and shipped
  cleanly and a legitimate upstream download exists.
  It also applies game fixes (`welcome/src/fixes.ts`): launch options a game needs to run here
  at all, added once to a game in the library (recorded in the plugin's `fixes.json`, so
  removing one keeps it off). **DOOM Eternal**: its idTechLauncher refuses non-NVIDIA/AMD/Intel
  GPUs ("GPU Validation Failed"), so a `bash -c` wrapper swaps it for `DOOMEternalx64vk.exe`
  in `%command%`; the game itself runs on the Adreno.

Licensing: kettle-framegen and the plugins are ours (BSD-3-Clause).

