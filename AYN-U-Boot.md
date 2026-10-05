The AYN Odin 2 Portal and the AYN Thor ship with AYN's U-Boot in their `loader` partition, next to Android's bootloader. Kettle starts through it: set fastboot mode's default boot to **Loader**, as the [install guide](https://github.com/kettlelinux/kettlelinux/blob/main/docs/INSTALL.md) describes. You don't need to download anything for that.

If the `loader` partition was erased or overwritten (by another distro's installer, for example), you can put AYN's U-Boot back.

## Download

**[u-boot-ayn.img](https://github.com/kettlelinux/kettlelinux/releases/download/u-boot-ayn-2025.01rc2.r231/u-boot-ayn.img)** (660 KiB, for the Portal and the Thor)

SHA-256: `6d7f0c9a165653c85bd0cf565309d946b7c487fb22b9bec2b92a90f313a7fbac` ([release page](https://github.com/kettlelinux/kettlelinux/releases/tag/u-boot-ayn-2025.01rc2.r231))

Every Kettle card has the same file too, on the drive called **KETTLE**.

## Putting it back

1. Install Google's **fastboot** on a computer: [SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools) (Windows, macOS, Linux; on Linux also your package manager, e.g. `sudo apt install fastboot`).
2. Put the device in fastboot mode and connect it to the computer by USB. `fastboot devices` should list it.

   **On Windows**, if `fastboot devices` lists nothing, Windows needs Google's USB driver (Windows Update sometimes installs one by itself):
   1. Download the [Google USB Driver](https://developer.android.com/studio/run/win-usb) and extract the zip.
   2. With the device in fastboot mode and plugged in, open **Device Manager**. Right-click the device (usually **Android** under *Other devices*, with a yellow mark) and choose **Update driver**.
   3. Choose **Browse my computer for drivers**, then **Let me pick from a list of available drivers on my computer** (don't enter a folder on that screen: Windows may not match the driver to the device by itself).
   4. In the list of device types, select **Show All Devices** and click **Next**. Click **Have Disk**, then **Browse**, and select `android_winusb.inf` from the extracted folder.
   5. Pick **Android Bootloader Interface** and accept the warning. `fastboot devices` should now list the device.

   You don't need a Qualcomm driver (QDLoader / 9008): that is for EDL mode, which these steps don't use.
3. Try it without writing anything:
   ```sh
   fastboot boot u-boot-ayn.img
   ```
   The device starts U-Boot, which starts Kettle from the card.
4. If that worked, go back into fastboot mode and write it for good:
   ```sh
   fastboot flash loader u-boot-ayn.img
   ```
   This writes only the `loader` partition; Android and its data are not touched. Then set the default boot to Loader.

## Where it comes from

Built from AYN's own source, [AYNTechnologies/u-boot](https://github.com/AYNTechnologies/u-boot) at commit [`5698f9a`](https://github.com/AYNTechnologies/u-boot/commit/5698f9a3520107d6fd0cf5440db8fba0a477b0c7) (branch `ayn-sm8550`), the version AYN ships on both devices, with AYN's recipe: [`packages/u-boot-ayn`](https://github.com/kettlelinux/kettlelinux/blob/main/packages/u-boot-ayn/PKGBUILD). U-Boot is GPL-2.0-or-later.

The Retroid Pocket 5 uses a different U-Boot (`u-boot-rp5.img`): see [[Retroid Pocket 5]].
