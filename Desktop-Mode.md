Desktop Mode is Valve's Plasma desktop from SteamOS, with a few additions so it works on a handheld.

## Gamepad controls
`kettle-desktop-controller` (user service, Plasma session only) grabs the gamepad and
drives the pointer and keyboard through uinput. Hold **Select+Start** to toggle it off, e.g.
for a game started from the desktop, and again to turn it back on.

| Input | Action | Input | Action |
|---|---|---|---|
| left stick | pointer | right stick | scroll (both axes) |
| A / R2 | left click (hold to drag) | B / L2 | right click |
| R1 (held) | precise pointer | R3 | middle click |
| X / Home | on-screen keyboard | Y | Enter |
| D-pad | arrow keys | L1 | Escape |
| Start | application menu | Select | Overview |

Buttons go by their labels: on the [[AYN Thor]], whose face buttons are labelled
Nintendo-style (A on the right, B at the bottom), A is still left click and B right click. Each
device's layout is `FACE_BUTTONS` in its `device.conf`.

The on-screen keyboard also pops up by itself whenever a text field gets focus
(`KWIN_IM_SHOW_ALWAYS=1`), and from the keyboard icon in the system tray.

## Firefox
Firefox plays video on the SoC's hardware video decoder (H.264, HEVC, VP9 and AV1, YouTube
included), which uses far less CPU and battery than decoding in software. That needs Firefox
started through Kettle's launcher, which its menu entry and `firefox` on the command line both
use; `/usr/lib/firefox/firefox` started directly decodes in software. `about:support`'s Media
section shows what it uses. How it works:
[docs/THOR.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/THOR.md#firefoxs-hardware-video-decoding).

## Kettle Welcome and Gaming Extras
`kettle-welcome` is our own Kirigami app (`packages/kettle-welcome/src`), the desktop's welcome
window and a hub to come back to: it opens on a user's first desktop login
(`/etc/xdg/autostart`, `--autostart`; the "Show this window every time the desktop starts"
switch makes that every login, `~/.config/kettle-welcomerc`), and from the application menu as
**Kettle Welcome**. A second start raises the open window (`--page <name>` picks the page).
Pages, in a sidebar:
- **Welcome**: get started (Wi-Fi, change the password, gaming apps, install to internal
  storage), then the other pages and Return to Game Mode, and **Start up in**: Game Mode or
  Desktop (`steamosctl set-default-login-mode`)
- **Setup**: System Settings modules in their own windows (`kcmshell6`): password and account
  (`kcm_users`; the password starts as `kettle`, which also guards SSH and sudo), Wi-Fi,
  display, sound, power, game controllers, on-screen keyboard, language, date and time,
  appearance, all settings; and an **SSH server** switch (`systemctl enable/disable --now
  sshd`, authorized through the desktop's polkit password dialog) that shows the `ssh` command
  with this device's addresses. Release images start with SSH off.
- **Controls**: the gamepad controls above, the on-screen keyboard, Return to Game Mode
- **Games**: Heroic, Lutris and Steam; adding their games to Game Mode; how Windows games run
- **Gaming Extras**: optional apps, ticked and installed from Flathub for the user only
  (`flatpak --user`, no password). `welcome-flatpak` runs the installs as a transient systemd
  user unit, so they finish even if the window is closed. Also in the menu as **Gaming Extras**
  (`kettle-welcome --page extras`).
- **Android**: add Android games to Steam, list and remove them ([[Android Games]])
- **System**: Kettle Installer (internal storage), Discover, System Monitor, battery, about

`kettle-welcome --screenshot DIR` saves every page as `DIR/<page>.png` and quits (for checking
layouts, e.g. offscreen in the build chroot).

Gaming Extras lists only apps with an aarch64 build on Flathub. RetroArch, Moonlight, BoilR
and Ludusavi start ticked:

| Group | Apps |
|---|---|
| Steam helpers and tools | BoilR, Ludusavi, ProtonUp-Qt, SGDBoop, AntiMicroX, GOverlay, Flatseal, Warehouse |
| Emulators | RetroArch, Dolphin, PPSSPP, Azahar, melonDS, Ryujinx, RPCS3, xemu, Flycast, Rosalie's Mupen GUI, mGBA, MAME, ScummVM, DOSBox Staging |
| Streaming and more | Moonlight, Chiaki4deck, Prism Launcher, Vesktop |

x86-only on Flathub, so left out: PCSX2, DuckStation, Cemu, shadPS4, RetroDECK, Bottles,
Protontricks, Discord, OBS, Parsec.

