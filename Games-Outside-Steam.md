How Windows games from Lutris, Heroic or plain `wine` run on the Portal's arm64 CPU.

Windows games outside Steam run the way Proton ARM64 runs them inside Steam: an ARM64EC Wine
with FEX's emulator DLLs translating the x86 code in-process, with no x86 root file system.
- `wine`: Hangover's Wine 11.16 (wine-11.16 + the WoW64 thread-suspend and address-space
  patches Proton ARM64 carries). FEX is the default emulator for both x86-64
  (`libarm64ecfex.dll`, env `HODLL64`) and 32-bit x86 (`libwow64fex.dll`, env `HODLL`;
  Hangover's default is box64's wowbox64, which we don't ship). Prefixes are always 64-bit;
  `/usr/bin/wine64` links to `wine` for Lutris.
- Direct3D: `dxvk` 3.1.1 (D3D 8/9/10/11 and dxgi) and `vkd3d-proton` 3.0.1 (D3D 12), built as
  ARM64EC (x86-64 games; runs natively inside the FEX-emulated process) and i686 (32-bit
  games), as in Proton ARM64. They are build inputs, not image packages: the `wine` package
  installs them in place of Wine's own d3d8/d3d9/d3d10core/d3d11/dxgi/d3d12/d3d12core, stamped
  as Wine builtins, so every prefix (Lutris, Heroic, winetricks, plain `wine`) renders through
  Vulkan on turnip with no per-prefix setup. DirectDraw and D3D 1-7 stay on wined3d. DXVK's
  usual knobs apply (`DXVK_HUD`, `DXVK_CONFIG_FILE`, `VKD3D_CONFIG`, ...).
- `fex-emu-wine`: FEX-2609.1's `libarm64ecfex.dll`/`libwow64fex.dll` (+ Unix side) as Wine
  builtins, and Proton ARM64's FEX defaults in `/usr/share/fex-emu/Config.json` (override in
  `~/.config/fex-emu/Config.json`, per game in `AppConfig/<Game.exe>.json`, or `FEX_*`).
- `lutris` 0.5.22: patched (`0001`) so that on aarch64, which Lutris has no Wine builds for,
  it defaults to the system Wine instead of GE-Proton through umu, and ignores x86 Wine
  versions pinned by install scripts. New users get no Lutris runtime and the system Wine and
  winetricks, with Lutris's own (downloaded, x86) DXVK/VKD3D/nvapi off so they don't replace
  ours in the prefix (`/etc/skel/.local/share/lutris`). python-moddb is not packaged (optional; only
  ModDB-hosted downloads need it).
- `heroic-games-launcher` 2.22.3: built from source for arm64 (Heroic publishes no Linux arm64
  build), with legendary, gogdl and nile built from source and `vulkan-helper` rebuilt in place
  of the committed binary; Electron is upstream's arm64 release (Chromium isn't practical to
  build). New users default to the system Wine, with Heroic's downloaded x86 DXVK/VKD3D and
  anti-cheat runtimes off (`/etc/skel/.config/heroic/config.json`). comet (GOG Galaxy online
  features) is not included.
- `winetricks`, `cabextract`: for both launchers.

