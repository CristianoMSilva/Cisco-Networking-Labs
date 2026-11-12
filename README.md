# Lab 05 – Identify MAC and IP Addresses

**Tool:** Cisco Packet Tracer · **Course:** Networking Basics (Cisco Networking Academy) · **Result:** ✅ Activity completed

## Scenario

In this lab I followed ICMP packets hop by hop in Simulation mode and checked the Layer 2 (MAC) and Layer 3 (IPv4) addresses at each point. The goal was to see how addressing behaves when the destination is **local** and when it is **remote** (across a router and a wireless access point).

## Topology

![Topology](screenshots/01-topology-router-interfaces.png)

| Device | Interface | IPv4 | MAC |
|---|---|---|---|
| Router | Fa1/0 (wired LAN side) | 172.16.31.1/24 | 00D0.BA8E.741A |
| Router | Fa0/0 (wireless LAN side) | 10.10.10.1/24 | 00D0.588C.2401 |
| Host | NIC | 172.16.31.3 | 0060.7036.2849 |
| Host | NIC | 172.16.31.2 | 000C.85CC.1DA7 |
| Laptop | Wireless NIC | 10.10.10.2 | 0060.2F84.4AB6 |
| Access Point | — | — | 0050.0FAB.6C82 |

## Part 1: Local communication (172.16.31.3 → 172.16.31.2)

| Device | Src MAC | Dst MAC | Src IP | Dst IP | ICMP |
|---|---|---|---|---|---|
| 172.16.31.3 (out) | 0060.7036.2849 | 000C.85CC.1DA7 | 172.16.31.3 | 172.16.31.2 | Echo Request (8) |
| 172.16.31.2 (out) | 000C.85CC.1DA7 | 0060.7036.2849 | 172.16.31.2 | 172.16.31.3 | Echo Reply (0) |

![Local request](screenshots/02-local-request.png)
![Local reply](screenshots/03-local-reply.png)

The destination is on the same network, so the frame goes **straight to the other host's MAC**, with no gateway involved. In the reply, the source and destination addresses are reversed.

## Part 2: Remote communication (172.16.31.3 → 10.10.10.2)

| Device | Src MAC | Dst MAC | Src IP | Dst IP | TTL |
|---|---|---|---|---|---|
| 172.16.31.3 (out) | 0060.7036.2849 | **00D0.BA8E.741A** (Router Fa1/0) | 172.16.31.3 | 10.10.10.2 | 128 |
| Switch 2 | unchanged | unchanged | — | — | — |
| Router (in) | 0060.7036.2849 | 00D0.BA8E.741A | 172.16.31.3 | 10.10.10.2 | 128 |
| Router (out) | **00D0.588C.2401** (Router Fa0/0) | **0060.2F84.4AB6** (laptop) | 172.16.31.3 | 10.10.10.2 | **127** |
| Switch 1 / Access Point | unchanged addressing | | — | — | — |

![Remote request](screenshots/04-remote-request-source.png)
![Router inbound](screenshots/05-router-inbound.png)
![Router outbound](screenshots/06-router-outbound.png)

**What changed at the router:**
- **Both MAC addresses were replaced.** The router took the packet out of the incoming frame and built a new frame for the next network.
- **The IP addresses did not change.** They stay the same from source to destination.
- **TTL dropped from 128 to 127**, one hop through a router.
- At the source, the destination MAC was already the **router's** (the default gateway), not the laptop's. The host knew the destination was remote, so it used ARP to resolve the **gateway** address.

### Bonus: the 802.11 wireless frame

The reply from the laptop (10.10.10.2 → 172.16.31.3, Echo Reply) leaves as an **802.11 frame with three MAC addresses** instead of Ethernet's two:

| 802.11 field | MAC | Role |
|---|---|---|
| Address 1 (receiver) | 0050.0FAB.6C82 | Access Point (next hop over the air) |
| Address 2 (transmitter) | 0060.2F84.4AB6 | Laptop 10.10.10.2 |
| Address 3 (destination) | 00D0.588C.2401 | Router Fa0/0 (gateway) |

![802.11 frame](screenshots/07-wireless-80211-reply.png)

The access point translates between 802.11 (air) and Ethernet (cable) but **does not change the IP addressing**.

![Results](screenshots/08-results.png)

## Key takeaways

- **IP addresses are end-to-end; MAC addresses are hop-by-hop.** Every router rewrites the Layer 2 header.
- **For a remote destination, the first frame is addressed to the gateway's MAC.** ARP resolves the gateway, not the final host.
- **Switches and access points do not change addressing.** A switch forwards by destination MAC, and an AP converts 802.11 to and from Ethernet.
- **SOC perspective:** in a packet capture, the MAC addresses only tell you about the **last hop** (often just "the router"). To identify the real endpoints, rely on the **IP addresses**, and correlate MAC addresses only inside the same LAN segment, for example with switch MAC tables or DHCP logs. Unexpected MAC–IP pairs on a LAN can point to **ARP spoofing**.

## Files

- `mac-ip-addresses-lab.pka`: the completed Packet Tracer activity
- `screenshots/`: evidence for each step
