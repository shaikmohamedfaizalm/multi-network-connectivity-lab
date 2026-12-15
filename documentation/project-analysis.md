# Project Analysis — Multi-Network Connectivity Lab

## Source
Primary source: `original-evidence.pdf` (2 pages). Analysis is limited to the visible topology and Windows screenshots.

## Project identification
The evidence depicts a multi-network connectivity simulation with a left-side LAN, an ACT-labelled intermediate network, and a right-side LAN. Windows virtual machines are used to inspect IP settings, ping `8.8.8.8`, and open the Google homepage.

## Topology components visible
- Left LAN: two PC icons, a switch labelled `SW`, and router labelled `HO-EDGE`.
- Intermediate: `ACT FiberNet` / `IAP` network.
- Right LAN: router labelled `DC-EDGE`, a switch labelled `SW`, and endpoints labelled `VPC1` and `VPC2`.

## IP labels visible in topology
- Left PC labels: `10.0.0.10`, `10.0.0.20`
- HO-EDGE: `10.0.0.1`, `20.0.0.1`
- ACT side: `20.0.0.2`, `30.0.0.1`
- DC-EDGE: `30.0.0.2`, `192.168.1.1`
- VPC1: `192.168.1.10`
- VPC2: `192.168.1.20`

## Windows client details
Page 1:
- IP: `10.0.0.2`
- Mask: `255.0.0.0`
- Gateway: `10.0.0.1`
- Ping: 4 sent, 3 received, 1 lost (25% loss), average 2 ms.

Page 2:
- IP: `10.0.0.3`
- Mask: `255.0.0.0`
- Gateway: `10.0.0.1`
- Ping: 4 sent, 4 received, 0 lost (0% loss), average 2 ms.

Both pages also show a Google homepage in a browser.

## Commands visible
```cmd
ipconfig
ping 8.8.8.8
```

## Confirmed concepts
IPv4 addressing, subnet mask, default gateway, routers, switches, Windows networking, ICMP ping, packet loss analysis, browser-based website access, QEMU virtual-machine environment.

## Not evidenced
No router CLI configuration, routing table, NAT, DHCP, VLAN, routing protocol, DNS server setting, or subnet mask for all topology links is shown.

## Evidence discrepancy
The topology labels left-side PCs as `10.0.0.10` and `10.0.0.20`, while the Windows screenshots show `10.0.0.2` and `10.0.0.3`. The PDF does not explain whether these represent different clients or different stages. Keep this discrepancy visible in the portfolio.
