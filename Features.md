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
| Tailscale | in the Tailscale image only, see below |

## What is in the image

On top of a standard OpenWrt with LuCI:

- **ModemManager** and *luci-proto-modemmanager*: the LTE connection (`wwan` interface)
- **um310r-modem**: a helper next to ModemManager. It reads the LTE details, drives the LEDs, watches the connection and recovers it, and handles SMS. It provides the `um310r` ubus object and the `um310r-modem` command.
- **luci-app-um310r**: the *Network → LTE* page
- **watchcat** (*Services → Watchcat*): with its defaults, reboots after 6 hours without a reply from 8.8.8.8. This is a last resort on top of the LTE recovery; change or remove it as you like.
- the *Software* page (apk) to add packages

## Tailscale image

Releases after v0.2.0 have a second sysupgrade image, `…-tailscale-squashfs-sysupgrade.bin`, with **tailscale-tiny**: Tailscale built with a reduced feature set so that it fits the flash. It keeps kernel TUN routing (nftables), NAT traversal, subnet routes and exit nodes (use and advertise), MagicDNS and UPnP/NAT-PMP; it leaves out Tailscale SSH, Serve/Funnel, Taildrop, userspace networking, Tailnet Lock and the web client.

| | plain image | Tailscale image |
|---|---|---|
| Flash left for settings and packages | about 5.5 MB | about 1.5 MB |
| RAM used by Tailscale | – | about 25 MB (about 35 MB stays available) |

Tailscale is installed but not set up. To reach the router's SSH and LuCI over Tailscale:

```sh
tailscale up            # open the printed URL to log in
uci set network.tailscale=interface
uci set network.tailscale.proto='none'
uci set network.tailscale.device='tailscale0'
uci add firewall zone
uci set firewall.@zone[-1].name='tailscale'
uci set firewall.@zone[-1].network='tailscale'
uci set firewall.@zone[-1].input='ACCEPT'
uci set firewall.@zone[-1].output='ACCEPT'
uci set firewall.@zone[-1].forward='REJECT'
uci commit
/etc/init.d/network reload; /etc/init.d/firewall reload
/etc/init.d/tailscale restart   # netifd drops tailscale0's address when the interface is first added
```

This gives access to the router only; add forwardings and `tailscale up --advertise-routes=…` if the LAN behind it should be reachable too. Do not put large files in `/tmp` on this image: `/tmp` is RAM, and with Tailscale running about 40 MB there make the router stall.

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
