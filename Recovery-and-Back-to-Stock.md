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

OpenWrt uses both stock firmware slots, so going back needs **your own backup of the `firmware` mtdblock** from [[Installation]] step 2. This project does not distribute any stock firmware.

From OpenWrt, copy the backup to `/tmp` (for example with `scp`), then:

    mtd -r write /tmp/<your firmware backup> firmware

If the stock firmware then does not boot, set the slot it was installed in from U-Boot: `setenv activeregion 1` (or `2`) and `saveenv`, then `reset`.

The stock firmware switches the LTE card back to its own mode by itself.
