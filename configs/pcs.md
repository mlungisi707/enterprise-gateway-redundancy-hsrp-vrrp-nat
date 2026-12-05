# End user PCs

The three PCs are Windows desktops. They were set to static addresses in the
PC's **Services** tab, **Network** page, with the IPv4 mode switched from DHCP to Static.
DHCP is not used in this lab, so a PC left on DHCP only gets a `169.254.x.x` address.

| PC | Port | IPv4 address | Subnet mask | Default gateway | DNS |
|---|---|---|---|---|---|
| PC-A | F0 to Core-Switch Fa0/1 | `192.168.1.10` | `255.255.255.0` | `192.168.1.1` | empty |
| PC-B | F0 to Core-Switch Fa0/2 | `192.168.1.11` | `255.255.255.0` | `192.168.1.1` | empty |
| PC-C | F0 to Core-Switch Fa0/3 | `192.168.1.12` | `255.255.255.0` | `192.168.1.1` | empty |

The default gateway is the **virtual IP**, not a router address. The same
setting works for HSRP and for VRRP.

## Commands used on the PCs (Command Prompt)

```text
ipconfig | findstr /i "IPv4 Subnet Gateway"
ping -n 4 8.8.8.8 | find "TTL"
arp -a | find "ac-01"          (HSRP virtual MAC 00-00-0c-07-ac-01)
arp -a | find "00-00-"         (VRRP virtual MAC 00-00-5e-00-01-01)
ping -t -w 1000 8.8.8.8        (timing tests, each lost packet is about 1 second)
```

## Simulator quirk

When no gateway answers, Windows prints `Destination host unreachable` from the
PC's own address and still reports `0% loss`, because it counts those replies
as received.
