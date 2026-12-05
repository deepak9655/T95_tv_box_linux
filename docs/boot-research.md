# RK3566 BOX DEMO V10 boot research

**Scope:** T95 Plus / `RK3566 BOX DEMO V10`, 8 GB RAM, Android 11. The objective is a Linux microSD boot with the stock Android/eMMC installation unchanged.

## What current evidence says

An owner of the same reported T95 Plus 8 GB / 64 GB eMMC model documented booting an Armbian Station M2-derived image after using a USB-to-TTL serial console, interrupting U-Boot, and manually invoking its USB boot command. Their report says the boot targets preferred eMMC, and describes subsequent experiments that damaged/restored Android storage. This is **not** a safe plug-in-the-card recipe, and their later modifications must not be copied.

Source: [Armbian forum — T95 Plus 8GB RAM 64GB EMMC results](https://forum.armbian.com/topic/22816-t95-plus-8gb-ram-64gb-emmc-results-so-far/)

Other RK3566 TV-box reports are mixed: a MiniArch RK3566 image reportedly boots HDMI/USB on a related `BOX DEMO V10` device, but Ethernet did not work; that is not proof of compatibility with this exact T95 Plus or its peripherals.

Source: [MiniArch issue — RK3566 X98k Pro / BOX DEMO V10](https://github.com/warpme/miniarch/issues/102)

## Consequence

We cannot responsibly promise “insert card = Linux; remove card = TV” yet. The existing reports do **not** establish that the stock bootloader automatically selects microSD, or that Android fallback remains intact. They instead warn that the boot order can favor eMMC and that serial/U-Boot intervention may be required. Do not erase/repartition eMMC, flash U-Boot, change persistent environment, use Rockchip flashing tools, or run an eMMC installer.

## Safe progress plan

1. **Keep internal storage untouched.** First save any irreplaceable files from Android. Do not attempt a firmware flash or bootloader update.
2. **Determine the SD boot behavior without writing firmware.** A report says the reset/update button may enter Android recovery on a related model, but that is not proof of a boot-from-SD option. Only use a recovery menu item if its exact label and documented effect clearly say boot/run from external SD; do not choose update, wipe, factory reset, or install.
3. **If no documented SD boot exists, stop before bootloader changes.** A one-time U-Boot console boot might be possible, but it requires identifying the board's UART pins/voltage and understanding the exact environment. UART is 3.3 V TTL, not RS-232; never connect its VCC pin. Do not type commands that write variables, partitions, or flash.
4. **Choose software only after confirming boot path and matching DTB.** Obtain a backup of the exact Android DTB/firmware through a read-only method, or use a DTB proven for this exact board revision. A similar board DTB may fail HDMI, networking, memory sizing, or boot.
5. **Test networking before deployment use.** Ethernet and Wi-Fi support varies across vendor images and board revisions. Related MiniArch feedback reports Ethernet not working, so plan to validate the actual NIC and Wi-Fi chipset before relying on it.
6. **Verify rollback.** Only after Linux has cleanly booted from SD without changing internal storage, shut down, remove SD, and verify Android boots normally.

## What is deliberately not included

There is no image-writing script, bootloader-flashing command, partitioning recipe, or prebuilt image here. Image writing and firmware operations have high risk of targeting internal storage or breaking Android, and the evidence available is insufficient to provide a safe, exact command sequence for this box.
