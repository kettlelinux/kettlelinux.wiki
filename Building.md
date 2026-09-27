Kettle Linux is built on an x86_64 Linux host without root. aarch64 packages are built in a user namespace with qemu binfmt. See [[Repository Layout]] for what each script does.

```sh
scripts/build-kernel.sh      # ~3 min on 32 cores
scripts/build-packages.sh    # our own packages (packages/*/PKGBUILD) -> out/repo/aarch64
scripts/mirror-repos.sh      # once: freeze Valve's repos locally (~2 GB); later builds use it
scripts/build-image.sh       # reads WIFI_SSID/WIFI_PSK/SSH_PUBKEY/KETTLE_UPDATE_URL from local.env (gitignored)
scripts/publish-update.sh out/kettle-BUILDID-odin2portal.raucb   # to release it as an update
```
Updates work like SteamOS's: whole-image A/B updates, signed, installed by Steam's own
*Check for updates* — see [docs/UPDATES.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/UPDATES.md).
Flashing and the hardware checklist: [docs/TESTING.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/TESTING.md).
Installing to the internal storage next to Android (Kettle Installer), with backup and
restore: [docs/INTERNAL-INSTALL.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/INTERNAL-INSTALL.md).

