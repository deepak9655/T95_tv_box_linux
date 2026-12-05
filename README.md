# T95 Plus (RK3566) — reversible microSD Linux boot

Goal: use a microSD card as a self-contained Linux system for local development/deployment, while leaving the Android/TV software on the box's internal eMMC untouched. With the card removed, the box should boot its original TV software.

## Important: identify the exact board first

“T95” is a product name used for multiple, incompatible TV boxes. Cortex-A55 + Mali-G52 points to a Rockchip RK3566-family device (often sold as the **T95 Plus**), but does not prove the SoC, board revision, RAM layout, Wi-Fi chip, or bootloader behavior. Do not flash an image or bootloader based on the product name alone. A wrong device tree or bootloader can leave the box unbootable.

The intended safe design is **SD-only**: bootloader and Linux files stay on the card; no installer, firmware updater, or command writes to eMMC/SPI. This repository currently contains no device-specific image or flashing utility. Do not run generic “install to eMMC” instructions.

## Collect the board identity (no changes to the box)

If Android Debug Bridge (ADB) is available, enable USB debugging and connect from a computer. These are read-only queries:

```sh
adb devices
adb shell getprop ro.product.model
adb shell getprop ro.board.platform
adb shell getprop ro.hardware
adb shell cat /proc/device-tree/model
adb shell cat /proc/cpuinfo
adb shell cat /proc/meminfo
```

Also record the exact label on the underside, Android version, RAM/eMMC capacity, whether the microSD slot is present, and (if known) board revision. Do not share serial numbers or Wi-Fi MAC addresses. If ADB is unavailable, photos of the device label and board (only if you are comfortable opening it) can help; do not open a powered device.

## Reversible boot concept

1. Confirm the exact RK3566 board and its SD boot method from board-specific evidence.
2. Select a Linux image with a matching device tree and kernel support for that board. Validate its published checksum and write it to a spare microSD card using a trusted imaging tool. Image-writing erases the **selected card**; check the target device carefully.
3. Boot from the card using the documented method for this exact revision. Never accept prompts to install to internal storage, update the bootloader, or repartition eMMC.
4. Verify Linux can boot and that networking/storage work before using it for deployments. Keep deployment data on the card or external storage and maintain backups.
5. Shut down Linux cleanly and remove the card. The original Android/TV system should boot from eMMC if the stock bootloader prefers eMMC when no bootable card is present.

That last behavior is not guaranteed for every T95 variant. A card-only Linux setup is reversible only if the stock boot chain supports booting from SD without changing internal boot firmware. Until that is confirmed, do not modify eMMC, SPI flash, recovery partitions, or bootloader settings.

## Current status

No device-specific boot image has been selected or tested yet. The next step is to confirm the exact model/board and bootloader behavior; then this repository can document or build a matching SD image and provide a tested, card-only setup procedure.
