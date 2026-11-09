# Features

## What works

| Area | Status |
|---|---|
| Ethernet (2 ports), Wi-Fi 2.4 GHz | works |
| LTE, IPv4 + IPv6 | works, through ModemManager (MBIM). The LTE /64 is passed on to the LAN, so LAN clients get IPv6 too |
| SMS | list / send / delete in LuCI |
| LTE signal details | band, EARFCN, PCI, TAC / cell, RSRP / RSRQ / RSSI, operator, IMEI |
| Automatic LTE recovery | reconnects, restarts ModemManager, power-cycles a hung card |
| Front panel LEDs | ANT / COM / ALM behave like the stock firmware, see [[LEDs and Buttons|LEDs-and-Buttons]] |
| External hardware watchdog | armed at boot; resets the board if the system hangs |
| RTC | time is kept across reboots without network; NTP updates it |
| sysupgrade | works, settings can be kept |
| LuCI | English and Japanese |

## What is in the image

On top of a standard OpenWrt with LuCI:

- **ModemManager** and *luci-proto-modemmanager*: the LTE connection (`wwan` interface)
- **um310r-modem**: a helper next to ModemManager. It reads the LTE details, drives the LEDs, watches the connection and recovers it, and handles SMS. It provides the `um310r` ubus object and the `um310r-modem` command.
- **luci-app-um310r**: the *Network → LTE* page
- **watchcat** (*Services → Watchcat*): with its defaults, reboots after 6 hours without a reply from 8.8.8.8. This is a last resort on top of the LTE recovery; change or remove it as you like.
- the *Software* page (apk) to add packages

## Network layout

| Interface | What | Firewall zone |
|---|---|---|
| `lan` | `LAN2` jack + Wi-Fi, 192.168.1.1/24, DHCP server | lan |
| `wan`, `wan6` | `LAN1`/`WAN` jack, DHCP client | wan |
| `wwan` | LTE (ModemManager) | wan |

## Command line

SSH to `root@192.168.1.1`.

    um310r-modem status          # LTE details as shown in LuCI
    um310r-modem sms-list
    um310r-modem sms-send <number> <text>
    um310r-modem sms-del <id|all>
    mmcli -m any                 # ModemManager's view of the modem
    ubus call um310r status

## Adding packages

Userspace packages from the OpenWrt snapshot repository install normally with apk or the *Software* page. **Kernel modules (`kmod-…`) usually do not install**, because this image's kernel is not the one the official repository was built against. If you need a kernel module, [[build|Building]] an image with it.
