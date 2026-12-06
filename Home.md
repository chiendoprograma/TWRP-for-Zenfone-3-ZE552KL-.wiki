# TWRP for ASUS Zenfone 3 (ZE552KL / Z012D)

This wiki explains how to install and use the TWRP image in this repository.

> **Note:** newer TWRP builds for this device had problems (too large, no boot, or no `/data` decryption), so the stock **TWRP 3.1.0** image is the working version.

## Quick links

- [Download (Releases)](https://github.com/chiendoprograma/TWRP-for-Zenfone-3-ZE552KL-/releases)
- [README](https://github.com/chiendoprograma/TWRP-for-Zenfone-3-ZE552KL-#readme)
- [Report a result or a problem (Issues)](https://github.com/chiendoprograma/TWRP-for-Zenfone-3-ZE552KL-/issues)

## Before you start

- Device: ASUS Zenfone 3 **ZE552KL** (`ASUS_Z012D`). Other variants are untested.
- The bootloader must be **unlocked**.
- You need `adb` and `fastboot` from [Android platform-tools](https://developer.android.com/tools/releases/platform-tools).
- Back up your data first.

## Install

1. Download `twrp-3.1.0-ze552kl.img` from the Releases page.
2. Check the checksum. On Windows:

   ```
   certutil -hashfile twrp-3.1.0-ze552kl.img SHA256
   ```

   It must be `0716bb1fa63676decd309c5b8e82d3cf3def76df760fa0c29bb4e20bbbb50832`.
3. Back up your current recovery (from inside your current recovery, which gives root over ADB):

   ```
   adb shell dd if=/dev/block/bootdevice/by-name/recovery of=/sdcard/recovery_backup.img
   adb pull /sdcard/recovery_backup.img
   ```

4. Flash the new one:

   ```
   adb reboot bootloader
   fastboot flash recovery twrp-3.1.0-ze552kl.img
   fastboot reboot recovery
   ```

To try it without flashing, use `fastboot boot twrp-3.1.0-ze552kl.img` instead of the flash command.

## Go back to your previous recovery

```
fastboot flash recovery recovery_backup.img
```

## Troubleshooting

| Problem | What to try |
| --- | --- |
| `fastboot` times out or the transfer fails | Use a short data cable on a direct USB 2.0 port (no hub). Try an older platform-tools release, for example r33.0.3. |
| `Permission denied` on the `dd` command | You are in Android, not in recovery. Reboot to recovery first. |
| The phone falls back to fastboot | Flash your backup and make sure you used the image from this repository. |
| Windows does not see the phone in fastboot | Install or update the ADB/fastboot USB driver in Device Manager. |

## FAQ

**Does it decrypt `/data`?**
The image ships the Qualcomm hardware-crypto pieces intended for that, but it depends on how your ROM encrypted the data. Please report your result in Issues.

**Why not a newer TWRP?**
The newer builds that were tried had problems. The details are in the README and in the issue tracker.

**Who built this image?**
The build properties inside the image show it was built by `shakalaca` on 12 March 2017. This repository only redistributes it unmodified.

## Experimental newer build

The repository also contains an unfinished device tree and a GitHub Actions workflow for building a newer TWRP. See the README for its status. It is not recommended for daily use.