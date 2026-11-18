# Installation

You need:

- the two images from [Releases](https://github.com/nunnun/openwrt-nec-um310r/releases): `…-initramfs-factory.bin` and `…-squashfs-sysupgrade.bin` (check them against `sha256sums`). If you want Tailscale, take `…-tailscale-squashfs-sysupgrade.bin` instead of `…-squashfs-sysupgrade.bin` (see [Features](Features#tailscale-image))
- a computer with an Ethernet cable, set to get its address by DHCP
- the login for the stock web UI

The whole process takes about 15 minutes. Do not unplug the router while an image is being written.

## 1. Upload the factory image from the stock firmware

1. Log in to the stock web UI.
2. Open *Maintenance → Firmware* and upload `…-initramfs-factory.bin`.
3. The stock firmware writes it (about 40 seconds) and reboots.

The factory image is a small OpenWrt that runs **from RAM**. It has no LTE; it only exists to get you to step 3. Nothing you change in it is kept.

## 2. Connect and back up the flash

1. Plug your computer into the **`LAN2`** jack. (`LAN1`/`WAN` is the OpenWrt WAN port.)
2. Open http://192.168.1.1. User `root`, no password.
3. Go to *System → Backup / Flash Firmware*. Under **Save mtdblock contents**, download **every** mtdblock in the list, one after another.

Keep these files somewhere safe and private:

- `firmware` is needed to [go back to the stock firmware](Recovery-and-Back-to-Stock). This project does not distribute the stock firmware, so nobody else can give it to you.
- `art` holds the Wi-Fi calibration and MAC addresses of **your** unit.

## 3. Flash the sysupgrade image

1. Still in *System → Backup / Flash Firmware*, under **Flash new firmware image**, choose `…-squashfs-sysupgrade.bin` (or `…-tailscale-squashfs-sysupgrade.bin`).
2. **Untick "Keep settings"**, then continue.
3. The router writes the image and reboots (a few minutes). The ALM LED is red while it writes.

## 4. First boot

- On the first boot the LTE card, which the stock firmware keeps in its own mode, is switched to MBIM mode once. This adds about half a minute. After that, ModemManager connects on its own.
- Open http://192.168.1.1 again and:
  1. set a root password: *System → Administration*
  2. check the APN: *Network → Interfaces → WWAN → Edit*. The default is `povo.jp`; see [[LTE and SMS|LTE-and-SMS]] for other SIMs.
  3. optionally turn on Wi-Fi: *Network → Wireless* (it is off by default, as in every OpenWrt image)
     - before enabling it, set the country: *Network → Wireless → Edit → Advanced Settings → Country Code* → **JP - Japan**. The unit's calibration data carries no country, so without this OpenWrt uses the US rules (channels 12 and 13 unavailable). Leave the transmit power at its default. See the [[FAQ]] ("Which Wi-Fi country should I set?").
- *Network → LTE* shows the signal and the SIM's SMS messages.

The LuCI language follows your browser; English and Japanese are included (*System → System → Language and Style* to fix it).

## Updating

Download a newer `…-squashfs-sysupgrade.bin` (or `…-tailscale-squashfs-sysupgrade.bin`) and flash it in *System → Backup / Flash Firmware*. Settings can be kept. You can switch between the plain and the Tailscale image this way too.

Note: these images are built by this project, so OpenWrt's online upgrade tools (Attended Sysupgrade, `owut`) do not apply.
