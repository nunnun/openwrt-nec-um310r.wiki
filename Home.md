# OpenWrt for the NEC uM310R

Unofficial OpenWrt for the **NEC uM310R** LTE router. Not affiliated with NEC or AM Telecom. This project does not contain or distribute any NEC software.

> **Use at your own risk.** Installing third-party firmware can brick the device and voids any warranty. Read [[Installation]] completely before you start, and keep the flash backup it asks for.

## Pages

- [[Installation]]: from the stock firmware to OpenWrt, and updates
- [[Features]]: what works, and where to find it
- [[LTE and SMS|LTE-and-SMS]]: APN, ModemManager, signal page, SMS
- [[LEDs and Buttons|LEDs-and-Buttons]]: front panel, reset button, DIP switches
- [[Recovery and Back to Stock|Recovery-and-Back-to-Stock]]
- [[Building]]: build the images yourself
- [[FAQ and Known Limitations|FAQ]]
- [[日本語ガイド|Japanese-Guide]] (Japanese)

## Downloads

Images are on the [Releases](https://github.com/nunnun/openwrt-nec-um310r/releases) page.

| File | Use |
|---|---|
| `…-initramfs-factory.bin` | first install only, uploaded from the **stock** web UI |
| `…-squashfs-sysupgrade.bin` | the firmware itself, flashed from OpenWrt |
| `…-tailscale-squashfs-sysupgrade.bin` | the same with [Tailscale](Features#tailscale-image) (releases after v0.2.0); less flash left for settings and packages |
| `….manifest` | list of packages in the image |
| `BUILDINFO`, `sha256sums` | source commit, checksums |

Releases marked *pre-release* have not been flashed to a device in exactly that form yet.

## Hardware

| | |
|---|---|
| SoC | Qualcomm Atheros AR9344 (MIPS 74Kc) |
| Flash / RAM | 16 MiB SPI NOR / 128 MiB |
| Wi-Fi | 2.4 GHz 802.11b/g/n (radio in the SoC), channels 1–13, one external antenna connector |
| Ethernet | 2 RJ45: `LAN1` (also printed `WAN`) and `LAN2`, 100 Mbit/s |
| LTE | AM Telecom AMM570 (Qualcomm MDM9207, LTE Cat.4) on internal USB; bands 1, 8, 18, 19; two external antennas (`ANT1` main, `ANT2` sub) |
| Other | external hardware watchdog, Epson RX-8010SJ RTC, 2 temperature sensors, ANT / COM / ALM LEDs, reset button, 4-way DIP switch |
| Serial | internal header, 115200 8N1 (U-Boot and Linux console) |
| Power | DC 12–24 V (AC adapter supplied), 10 W or less; operating temperature −20 to +60 °C |

## Source

- Device support and build: branch [`nec-um310r`](https://github.com/nunnun/openwrt-nec-um310r/tree/nec-um310r) (OpenWrt main plus a few commits, rebuilt weekly against the latest OpenWrt main)
- The device support is meant to go upstream into OpenWrt; the LTE helper and the LuCI LTE page stay in a separate package feed.
