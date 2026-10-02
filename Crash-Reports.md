Kettle keeps a report whenever a game or part of the system crashes, on every device. Nothing leaves the device unless you share a report.

## In Game Mode
- A game's crash, or one of Game Mode's own parts (gamescope, Steam, the GPU), shows a notification.
- **Quick Access > Crash Reports** lists the reports. Each opens on its own page: what crashed, the game it belongs to, and the Kettle build.
- **Share…** asks first, then uploads the report and shows a link and a QR code. Scan it with your phone: the report's page has **Report on GitHub**, which opens a new issue with the report's facts and link filled in.
- Reports can be deleted one by one, or all at once.

## What's caught
- A program killed by a crash (a segfault, an abort): its stack trace, through systemd-coredump.
- A Windows game crashing in Wine (`wine: Unhandled exception`), or losing the GPU (`VK_ERROR_DEVICE_LOST`), from the game's output. These make no core dump.
- A GPU hang or a firmware crash: the driver's device dump.

Every report also has the system journal and kernel log from around the crash, and the versions of Kettle, the kernel and its packages. They are kept in `/var/log/kettle-crash`, the newest 50, so they survive updates.

## What sharing sends
The report is cleaned on the device before it's uploaded:
- your home folder's path, Steam IDs, the Steam account and profile names signed in, MAC and IP addresses, and the hostname
- journal lines about networks, nearby devices and logins
- the environment, except the graphics, Proton, Wine, FEX and Steam settings that matter for a game's crash

Core files and device dumps never leave the device, and only the end of each log is sent. Shared reports are on [crash.kettlelinux.org](https://crash.kettlelinux.org) for 90 days, readable by anyone with the link, and not listed or indexed.

How it works, and the server's setup: [docs/CRASH-REPORTS.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/CRASH-REPORTS.md).
