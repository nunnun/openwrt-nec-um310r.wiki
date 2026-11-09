# FAQ and Known Limitations

## Known limitations

- **The factory image has no LTE.** It only exists to get from the stock firmware to the sysupgrade image.
- **Kernel modules from the official OpenWrt repository usually do not install** (different kernel build). Userspace packages install fine. Build your own image if you need a kernel module.
- **Only a povo SIM (KDDI network) has been tested.** Other SIMs should work with the right APN; reports are welcome.
- **Going back to the stock firmware has not been tested yet.** It needs your own backup or an official firmware file from NEC (see [[Recovery and Back to Stock|Recovery-and-Back-to-Stock]]).
- **Temperature sensors:** the raw values in `/sys/class/hwmon` are half the real temperature (the exact sensor chip is not known yet). The ALM LED takes this into account.
- Wi-Fi is 2.4 GHz only (hardware).

## FAQ

**Which Ethernet jack is which?**
`LAN2` is the LAN (192.168.1.1). `LAN1` (also printed `WAN`) is OpenWrt's WAN port and gets an address by DHCP, so the router also works behind another router without LTE.

**LTE does not connect.**
Check *Network → LTE*: if it says "Not registered" or "Searching", the problem is the signal or the SIM; if it says "Registered" but the connection stays down, check the APN under *Network → Interfaces → WWAN*. `logread -e ModemManager -e um310r` shows what happened.

**Which Wi-Fi country should I set?**
In Japan, **JP**. The country is not stored in the unit's calibration data (`art`), and the image does not set one, so a fresh install uses the US rules: channels 1–11, channels 12–13 unavailable. Set it before you turn Wi-Fi on, in *Network → Wireless → Edit → Advanced Settings → Country Code*, or from the shell:

    uci set wireless.radio0.country='JP'
    uci commit wireless
    wifi

Keep the transmit power at its default, and use only the antennas supplied with the unit (or ones NEC specifies): Japanese radio law does not allow other antennas on this device.

**Which LTE bands does it support?**
Bands 1 (2.1 GHz), 8 (900 MHz), 18 and 19 (800 MHz), according to NEC's specifications. Connect both LTE antennas: `ANT1` is the main one, `ANT2` the sub.

**Can I lock the LTE band?**
Not from the image. The card picks the band itself, which has worked well in testing.

**The reset button erased my settings.**
On OpenWrt, holding the button for 5 seconds or more is a factory reset; on the stock firmware it was a reboot. See [[LEDs and Buttons|LEDs-and-Buttons]].

**Why are there two LTE programs, ModemManager and um310r-modem?**
ModemManager does the standard work (connection, SMS). um310r-modem adds what is specific to this router: the ANT/COM LEDs, the detailed signal values, the switch of the card to MBIM mode, and recovery when the card or ModemManager gets stuck.

**Will this be in official OpenWrt?**
The device support is being prepared for upstream OpenWrt. An official image would contain the basic LTE connection, but not the LTE page, SMS or LED helper from this project.

**Does this include anything from the stock firmware?**
No. Nothing from NEC's firmware is included or distributed; the hardware details were worked out on a real unit.
