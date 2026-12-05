# T95 Plus RK3566 — Linux from microSD, stock Android preserved

The target is the **Rockchip RK3566 BOX DEMO V10** variant (8 GB RAM, Android 11, `arm64-v8a`). The goal is to run Linux from a removable microSD for local development/deployment, without removing or modifying Android on internal eMMC. Ideally, removing the card restores normal TV-box startup.

## Important finding: plug-and-play SD boot is not established

Reports for this model family describe a U-Boot boot order that prefers eMMC; at least one owner needed a serial console and a manual U-Boot command to start Linux from external storage. That is not equivalent to safe automatic SD boot, and the reported process included later eMMC changes that must **not** be copied. Related RK3566 box reports also warn that peripheral support varies (including Ethernet).

So this project does **not** yet provide a boot image or claim that simply inserting a card will boot Linux. A matching kernel/DTB is only part of the problem: the stock boot chain must also select SD without changing internal firmware. Read [the boot research and safety plan](docs/boot-research.md) before attempting anything.

## Non-negotiable safety rules

- Do not flash or update U-Boot, SPI, or eMMC; do not repartition, wipe, or install Linux to internal storage.
- Do not run generic TV-box “burning” tools or an eMMC installer.
- Treat recovery/update buttons and menus as potentially destructive. Do not select update, wipe, factory reset, or install.
- If a documented, non-destructive SD boot method is not available, stop rather than changing persistent boot settings.
- If investigating UART, identify the correct pins first, use 3.3 V TTL (not RS-232), and never connect UART VCC.

## Current status and next step

Board family and RAM size are known. Community reports give useful leads, but there is no verified image, DTB, SD boot trigger, network-device support, or Android fallback test for this exact unit. First establish a documented, non-destructive SD boot path. Then select and validate an image/DTB on the card and test peripherals before using the box for deployment. See [docs/boot-research.md](docs/boot-research.md).
