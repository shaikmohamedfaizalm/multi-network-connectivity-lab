# Multi-Network Connectivity and Internet Access Simulation

## Project Overview

This repository documents a hands-on network simulation based on the supplied two-page evidence PDF. The topology shows a left-side LAN, an intermediate ACT-labelled network, and a right-side LAN connected through edge routers and switches. Windows virtual-machine screenshots show client IP configuration, ICMP ping tests to `8.8.8.8`, and Google homepage access in a browser.

**Project classification:** Hands-on network simulation / practice lab.  
**Environment visible in evidence:** QEMU Windows virtual machines and a network topology diagram.

> This repository documents only what is visible in the supplied evidence. It does not claim a production deployment or undocumented router features.

## Objectives

- Read and understand a multi-network topology.
- Identify visible routers, switches, endpoints, and IP address labels.
- Inspect Windows client IP configuration.
- Test IP connectivity using `ping`.
- Review packet loss and response statistics.
- Verify browser access to a website.

## Network Topology

The topology image is available at [`topology/network-topology.png`](topology/network-topology.png).

The diagram visually contains:
- Left-side LAN with two PC endpoints, a switch, and an edge router labelled `HO-EDGE`.
- An intermediate network labelled `ACT FiberNet` / `IAP`.
- Right-side LAN with an edge router labelled `DC-EDGE`, a switch, and two VPC endpoints.
- A connection between the two edge-router sides through the intermediate network.

## Visible IP Addressing

| Device / network label | IP address shown |
|---|---:|
| Left PC 1 | `10.0.0.10` |
| Left PC 2 | `10.0.0.20` |
| HO-EDGE LAN side | `10.0.0.1` |
| HO-EDGE to ACT side | `20.0.0.1` |
| ACT-facing side | `20.0.0.2` |
| ACT-facing side | `30.0.0.1` |
| DC-EDGE ACT-facing side | `30.0.0.2` |
| DC-EDGE LAN side | `192.168.1.1` |
| Right-side VPC1 | `192.168.1.10` |
| Right-side VPC2 | `192.168.1.20` |

The topology image shows these addresses, but does not provide readable subnet masks for every network. Do not infer masks or prefixes for those links from this table.

## Windows Client IP Configuration

The Windows command-prompt screenshot on page 1 shows:
- IP address: `10.0.0.2`
- Subnet mask: `255.0.0.0`
- Default gateway: `10.0.0.1`

The Windows command-prompt screenshot on page 2 shows:
- IP address: `10.0.0.3`
- Subnet mask: `255.0.0.0`
- Default gateway: `10.0.0.1`

These client addresses differ from the two endpoint labels (`10.0.0.10` and `10.0.0.20`) in the topology. The supplied evidence does not explain whether these are separate test clients, alternative addressing, or different stages of the lab. This discrepancy is retained rather than silently reconciled.

## Technologies and Concepts Visible

- QEMU virtual-machine environment
- Windows client operating system
- IPv4 addressing and subnet mask
- Default gateway
- Routers and switches
- TCP/IP networking
- ICMP echo testing using `ping`
- Public IP destination `8.8.8.8`
- Web browser access

The evidence does not confirm DHCP, NAT, static routes, dynamic routing protocols, VLANs, or router configuration commands.

## Implementation / Evidence Summary

1. Review the network topology and identify the visible network segments and devices.
2. Inspect the Windows client network configuration using `ipconfig`.
3. Test connectivity to `8.8.8.8` using `ping 8.8.8.8`.
4. Review the ping statistics for packet delivery and loss.
5. Open the Google homepage in the browser as a separate website-access check.

## Commands Visible in Evidence

```cmd
ipconfig
ping 8.8.8.8
```

## Verification Results

| Test | Evidence | Result |
|---|---|---|
| Client 1 ping | Page 1 | 3 received / 4 sent; 25% loss |
| Client 2 ping | Page 2 | 4 received / 4 sent; 0% loss |
| Browser access | Pages 1 and 2 | Google homepage visible |

The first ping test had one lost packet. The second test received all four replies. The browser screenshots show the Google homepage loaded in the displayed virtual-machine sessions.

A ping to `8.8.8.8` tests IP reachability to that destination; it does not by itself verify DNS name resolution. The browser screenshot is separate evidence of website access.

## Screenshots

### Network topology
![Network topology](topology/network-topology.png)

### Client 1 IP configuration and ping
![Client 1 verification](screenshots/client-01-ipconfig-ping.png)

### Client 2 IP configuration and ping
![Client 2 verification](screenshots/client-02-ipconfig-ping.png)

### Browser access
![Client 1 Google access](screenshots/client-01-google-access.png)

![Client 2 Google access](screenshots/client-02-google-access.png)

## Learning Outcomes

- Interpreting a multi-network topology.
- Recognizing edge routers, switches, and endpoint devices.
- Understanding IPv4 address, subnet mask, and default gateway fields.
- Using Windows `ipconfig` to inspect network settings.
- Using ICMP ping to test IP connectivity.
- Reading sent, received, lost, and round-trip time statistics.
- Performing a separate browser-based website access check.

## Evidence Limitations / Items Not Confirmed

- Router CLI configurations are not present in the supplied PDF.
- Routing table output and route configuration are not shown.
- NAT configuration is not shown.
- DHCP configuration or lease details are not shown.
- DNS server configuration is not shown.
- Subnet masks for all topology links are not shown.
- The topology endpoint labels and Windows test-client addresses do not fully match; the evidence does not explain the relationship.
- The exact cause of the first client's 25% ping loss is not established.

## Suggested Future Improvements (Not Claimed as Completed)

- Add router configuration exports and routing-table screenshots.
- Record subnet masks/prefix lengths for every routed link.
- Document the relationship between topology endpoint labels and the two Windows test clients.
- Repeat ping tests and record results over multiple runs.
- Add a hostname-based DNS test, such as `ping google.com`, if DNS verification is part of the lab.
- Add end-to-end tests between the left and right LAN endpoints.

## Repository Structure

```text
multi-network-connectivity-lab/
├── README.md
├── topology/
│   └── network-topology.png
├── screenshots/
│   ├── client-01-ipconfig-ping.png
│   ├── client-02-ipconfig-ping.png
│   ├── client-01-google-access.png
│   └── client-02-google-access.png
├── configuration/
│   └── README.md
└── documentation/
    ├── original-evidence.pdf
    ├── project-analysis.md
    └── verification-results.md
```
