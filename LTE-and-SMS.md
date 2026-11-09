# LTE and SMS

## How the connection works

- The LTE card (AM Telecom AMM570) runs in **MBIM** mode. **ModemManager** owns it and brings up the `wwan` interface (netifd protocol `modemmanager`).
- The stock firmware puts the card into its own (ACM) mode on every boot. When OpenWrt sees the card in that mode, it switches it to MBIM once, which takes about half a minute. This happens on the first boot after installing, and again if you ever run the stock firmware in between.
- IPv4 and IPv6 are both requested (`ipv4v6`). The /64 from the LTE network is reused on the LAN (there is no prefix delegation on mobile networks), so LAN clients get global IPv6 addresses.

## APN and SIM settings

*Network → Interfaces → WWAN → Edit*

| Option | Default | Notes |
|---|---|---|
| APN | `povo.jp` | set the APN of your SIM |
| IP type | IPv4/IPv6 | use IPv4 only if your provider has no IPv6 |
| Authentication, user, password | none | if your provider needs them |
| PIN | empty | for a SIM with a PIN |

*Save & Apply* reconnects. Only a povo SIM (KDDI network) has been tested so far; reports with other SIMs are welcome.

## The LTE page

*Network → LTE* shows (signal every 10 seconds, messages every minute):

- registration (home / roaming / searching), operator, band, PCI, TAC and cell ID
- RSRP, RSRQ, RSSI and the signal level (from "no service" to "excellent", the same scale as the ANT LED)
- IMEI and the card's firmware version
- the SMS messages on the SIM, with sender, time and text, and how full the SIM storage is

The page reads everything from the `um310r` ubus object; it has no settings of its own.

## SMS

- **Receiving:** incoming messages are stored **on the SIM** (the test SIM has 20 slots). The page shows how many slots are in use. Delete old messages: when the SIM is full, new messages are rejected by the network.
- **Sending:** *Network → LTE → Send SMS* (1 to 70 characters), or `um310r-modem sms-send <number> <text>`. The carrier may charge for each message.
- **Deleting:** per message, or all, in the page; `um310r-modem sms-del <id|all>` on the command line.
- The work is done by ModemManager (`mmcli`); forwarding SMS to e-mail or chat can be built on top with existing tools.

## Automatic recovery

`um310r-modem` checks the connection every 10 seconds and steps in when something is stuck:

| Situation | What it does |
|---|---|
| registered on the network, but `wwan` stays down | `ifup wwan` |
| ModemManager has lost the modem, or the data session no longer matches the network's | restarts ModemManager (with a clean MBIM open / close) and reconnects |
| the card no longer answers | power-cycles the card |

Pauses between attempts grow from 1 minute to 15 minutes while the problem continues. Watchcat (see [[Features]]) reboots the router as a last resort.

## Data usage and other tools

Traffic counters, data caps and SMS forwarding are not built in. Standard OpenWrt packages cover them (for example `luci-app-nlbwmon` or `vnstat` for traffic).
