How Kettle's boot splash, Steam startup movie and Plasma splash are built.

`plymouth` (built by us; no deckard snapshot has it) shows `kettle-plymouth-theme` from early
boot until SDDM starts the session, and again at shutdown: a copper kettle on black with steam
rising from the spout and a progress line under the name. There is no initramfs, so it starts
from the root file system (`plymouth-start.service`). The art is SVG in
`packages/kettle-branding/art`, rendered at build time. The default boot entry uses
`quiet splash`; the **verbose boot** entry (extlinux and systemd-boot menus) shows kernel and
systemd messages instead. The ABL's `\KERNEL` always boots with the splash.

Steam then plays `kettle-steam-startup` in place of its own startup movie: the same picture
building up again, with a boil and a chime, then a fade into Game Mode. It is rendered from
the same art at build time (`render-startup.py`: SVG frames, VP9 + Opus like Valve's movies),
and `run-steam` copies it to `config/uioverrides/movies/steam_os_startup.webm`, the override
Steam checks first. A movie chosen in Settings > Customization > Startup Movie still wins.

Desktop Mode starts with `kettle-plasma-splash`, the same picture as a Plasma (KSplash) QML
scene whose progress line follows Plasma's startup. Plasma puts the global theme's splash
(Valve's Vapor has none) in `~/.config/kdedefaults`, ahead of `/etc/xdg`, so a session env
script (`/etc/xdg/plasma-workspace/env/kettle-splash.sh`) writes it into the user's own
`ksplashrc` when there is none; a splash picked in System Settings > Splash Screen is kept.

Our `plymouth` does not load a gamma table (`packages/plymouth/0001-drm-leave-gamma-alone.patch`):
on the Portal's display controller the table outlives plymouth, and KWin's page flips then
never complete (black screen, "Pageflip timed out").

