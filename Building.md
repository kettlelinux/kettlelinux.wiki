Kettle Linux is built on an x86_64 Linux host without root. aarch64 packages are built in a user namespace with qemu binfmt. See [[Repository Layout]] for what each script does.

```sh
scripts/build-kernel.sh      # ~3 min on 32 cores; builds every device's device tree
scripts/build-packages.sh    # our own packages (packages/*/PKGBUILD) -> out/repo/aarch64
scripts/mirror-repos.sh      # once: freeze Valve's repos locally (~2 GB); later builds use it
scripts/build-image.sh       # reads WIFI_SSID/WIFI_PSK/SSH_PUBKEY/KETTLE_UPDATE_URL from local.env (gitignored)
```

**Which device:** `KETTLE_DEVICE=<name>` picks a directory under `device/` (`odin2portal`, the
default, `thor` or `rp5`); it can also go in `local.env`. Each build is for one device:
`out/kettle-BUILDID-<device>.{img,raucb,castr}`. The Thor needs a few more packages built first
(its firmware, audio profile and Plasma Mobile), listed in
[docs/THOR.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/THOR.md#building), and the RP5 its U-Boot,
firmware and audio profile, in [docs/RP5.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/RP5.md#building).

**Valve's packages** come from three repos in `image/pacman.conf`: a fixed Arch snapshot
(`core`, `extra`) and deckard's hotfix repo (`release/0.5.x`), which Valve updates in place.
`scripts/mirror-repos.sh` freezes them, so they only change when we refresh the mirror. Before a
release:
```sh
scripts/check-valve-updates.sh     # what Valve changed that our builds use, and newer release lines
scripts/mirror-repos.sh --refresh  # take the changes, then rebuild
```
The check marks packages we build ourselves `[ours]` (our repo comes first, so Valve's update
waits until our PKGBUILD moves to it) and Valve's kernels and bootloaders `[ignored]`. A refresh
keeps the database it replaces as `cache/mirror/<repo>/<repo>.db.<date>`; copying it back over
`<repo>.db` undoes the refresh.

**Releasing** (for each device):
```sh
KETTLE_RELEASE=1 KETTLE_DEVICE=<device> KETTLE_BUILD_ID=YYYYMMDD.N scripts/build-image.sh
scripts/publish-update.sh out/kettle-BUILDID-<device>.raucb   # add it to the update server tree
scripts/upload-update.sh                                       # upload the updates
scripts/upload-image.sh out/kettle-BUILDID-<device>.img.xz    # the SD card image, for kettlelinux.org
```
Every build ID is used once, across all devices: the update server tool refuses a second release
with the same build ID even for another device, so the Portal, the Thor and the RP5 get e.g. `.3`, `.4` and `.5`.
`KETTLE_CRASH_URL` (in `local.env`) gives the image the Crash Reports plugin's Share button; `upload-image.sh` announces
each new image on Discord when `KETTLE_DISCORD_WEBHOOK` is set.
`KETTLE_RELEASE=1` leaves out `local.env`'s Wi-Fi, SSH key and password and turns SSH off by
default. The website shows each device's newest image with its release notes,
`releases/<device>/<buildid>.md`.

Updates work like SteamOS's: whole-image A/B updates, signed, installed by Steam's own
*Check for updates* — see [docs/UPDATES.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/UPDATES.md).
Flashing and the hardware checklist: [docs/TESTING.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/TESTING.md).
Installing to the internal storage next to Android (Kettle Installer), with backup and
restore: [docs/INTERNAL-INSTALL.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/INTERNAL-INSTALL.md).
Adding a device: [docs/PORTING.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/PORTING.md).
