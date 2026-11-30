# Velocity OS

A custom Android system image, branded **Velocity OS** with **INFINITE** branding on the boot animation.

> Fill in the `TODO` items below with your own details before sharing.

## Overview

Velocity OS is an Android-based operating system distributed as a flashable system image.

- **Base:** TODO (Android version, e.g. Android 14)
- **Type:** TODO (GSI / device-specific ROM)
- **Image format:** raw ext4 system image, compressed as `.img.xz`
- **Layout:** system-as-root (`system`, `vendor`, `product`, `system_ext`, `apex`, and so on)
- **Maintainer:** TODO

## Features

- TODO: list your main features here
- Custom boot animation (`bootanimation.zip`) with the Velocity OS and INFINITE branding
- TODO: custom apps, fonts, themes, tweaks

## Boot animation

- Replaces the stock Android logo and wordmark
- Shows the Velocity OS branding and the text **INFINITE**
- Installed at `system/media/bootanimation.zip`

## Build notes

This release was edited as a folder and repacked into an image on an Android phone, using Termux and Debian (proot-distro).

1. Extract the image: `debugfs -R "rdump / out" system.img`
2. Edit the files in `out/`
3. Pack the folder into a tar: `tar -cpf Velocity.tar -C out .`
4. Rebuild the image:
   ```
   mke2fs -t ext4 -O ^has_journal -m 0 -L / -d out velocity_repacked.img <size>M
   ```
5. Check it: `e2fsck -fn velocity_repacked.img`
6. Compress it: `xz -T0 -6 -k velocity_repacked.img`

## Known limitations

- Repacking from a folder does **not** keep SELinux labels. If the system bootloops, boot with permissive SELinux or edit the image directly with `debugfs -w`.
- Folder copies on phone storage lose symlinks, so keep releases as `.tar` or `.img`.

## Installation

> Flashing can wipe data and may brick a device. Back up first and keep the stock firmware.

1. Unlock the bootloader.
2. Extract the file: `xz -d velocity_repacked.img.xz`
3. Flash the system image (via fastboot, or DSU on supported devices).
4. Wipe data if required (a factory reset is often needed when switching ROMs).
5. Reboot.

## Credits

- TODO: your name or team
- Android Open Source Project
- Community tools: Termux, proot-distro, e2fsprogs

## Changelog

| Version | Date | Changes |
|---------|------|---------|
| TODO | 2026-11-30 | Initial release, repacked image |
