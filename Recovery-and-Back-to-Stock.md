# Recovery and Back to Stock

## Failsafe mode

If a configuration change locks you out:

- **Serial console** (internal header, 115200 8N1): when the console shows the failsafe prompt during boot, press `f` and Enter.

In failsafe mode, the router is at 192.168.1.1 on `LAN2` with SSH and no password. Run `firstboot` to erase the settings, or fix them by hand, then `reboot`.

Entering failsafe with the reset button has not been tried on this device yet.

## Booting an image from RAM (U-Boot)

The stock U-Boot can always load an image over the network, even if the flash content is broken:

1. Connect the serial console. Press any key within 4 seconds of power-on to stop U-Boot.
2. Give your computer the address **192.168.1.10** and run a TFTP server on it, with the file `openwrt-ath79-generic-nec_um310r-initramfs-kernel.bin` (see [[Building]]; the release only has the factory version of it).
3. Plug the computer into `LAN2`, then in U-Boot:

       tftpboot 0x82000000 openwrt-ath79-generic-nec_um310r-initramfs-kernel.bin
       bootm 0x82000000

OpenWrt then runs from RAM, and you can flash the sysupgrade image from it as in [[Installation]] step 3.

## Back to the stock firmware (not yet tested)

OpenWrt uses both stock firmware slots. To go back you need one of these:

- **your own backup of the `firmware` mtdblock** from [[Installation]] step 2, or
- **an official uM310R firmware file from NEC** (for example `um310r_v105_k4ah.bin`; NEC Magnus Communications provides these to its customers). This project does not distribute any stock firmware.

### With your own backup

From OpenWrt, copy the backup to `/tmp` (for example with `scp`), then:

    mtd -r write /tmp/<your firmware backup> firmware

If the stock firmware then does not boot, set the slot it was installed in from U-Boot: `setenv activeregion 1` (or `2`) and `saveenv`, then `reset`.

### With an official firmware file

The official file is a small header followed by one slot image. Have the serial console connected the first time you try this.

1. On your computer, check the file with the tool from the build branch:

       python3 nec-um310r/tools/mkum310r_factory.py --check um310r_v105_k4ah.bin

   It must print exactly **one** block, `devname='/dev/mtdblock/4' offset=0x0`, and then `OK`. Do not continue with a file that has more blocks (other blocks would be boot loader data).
2. Cut off the 96-byte header:

       dd if=um310r_v105_k4ah.bin of=stock.bin bs=96 skip=1

   `stock.bin` must be exactly 96 bytes smaller than the original file.
3. Copy `stock.bin` to `/tmp` on the router and write it to the start of the firmware partition (slot 1):

       mtd -r write /tmp/stock.bin firmware

OpenWrt keeps U-Boot on slot 1 (`activeregion=1`), so the router then starts the stock firmware. Stock settings that were there before OpenWrt come back, because OpenWrt never writes the stock configuration partitions. Slot 2 still holds leftover OpenWrt data; the next firmware update made from the stock web interface goes there.

### Before and after

Before you go back, set all four DIP switches to OFF with the power off (see [[LEDs and Buttons|LEDs-and-Buttons]]): with all of them ON, the stock firmware resets its settings at power-on.

The stock firmware switches the LTE card back to its own mode by itself.
