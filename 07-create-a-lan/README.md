# Lab 07 – Create a LAN

**Tool:** Cisco Packet Tracer · **Course:** Networking Basics (Cisco Networking Academy) · **Result:** ✅ Activity completed

## Scenario

A new branch office is opening and I was asked to build its LAN. The router and switch were already configured. My job was to power on the devices, cable everything to the correct ports, configure IPv4 addressing on the end devices (DHCP for the PCs, static for the printer), and verify local and Internet connectivity.

## Topology

**Before:** devices powered off and not connected.

![Initial topology](screenshots/01-topology-initial.png)

**After:** all links up.

![Connected topology](screenshots/03-topology-connected.png)

### Connections

| Device | Port | Connected to | Port |
|---|---|---|---|
| Office Router | G0/0 | ISP1 (Internet cloud) | G0/0 |
| Office Router | G0/1 | Switch | G0/1 |
| Admin PC | FastEthernet0 | Switch | F0/1 |
| Manager PC | FastEthernet0 | Switch | F0/2 |
| Printer | FastEthernet0 | Switch | F0/24 |

### Addressing

| Device | Method | IPv4 | Mask | Gateway | MAC |
|---|---|---|---|---|---|
| Admin PC | DHCP | 192.168.1.2 | 255.255.255.0 | 192.168.1.1 | 0060.5C88.4291 |
| Manager PC | DHCP | 192.168.1.3 | 255.255.255.0 | 192.168.1.1 | — |
| Printer | Static | 192.168.1.100 | 255.255.255.0 | — (not needed) | 00D0.97E3.7797 |
| www.cisco.pt | Static | 209.165.200.225 | — | — | — |

## Part 1: Connect the network

### Power on the devices

The end devices and the Office Router start **powered off**. I turned each one on from the **Physical** tab (the green LED shows the device is on). The switch model has no power button.

![Power on](screenshots/02-power-on.png)

### Cabling

I used **copper straight-through** cables following the connection table. Before moving to IP configuration, I ran the activity checker to confirm that every cable was on the right port (**Cabling 4/4, Physical 1/1, Power 4/4**). This way, any cabling mistake would show up before it could be confused with an addressing problem.

## Part 2: Configure IPv4 addressing

### PCs: DHCP

The Office Router runs a DHCP server for the branch LAN. Both PCs were set to **DHCP** and received an address, mask, default gateway and DNS server automatically.

![PC DHCP](screenshots/04-pc-dhcp.png)

The two PCs got **different IP addresses** (each host needs a unique identifier) but the **same mask and gateway**, because they are on the same network and leave it through the same router.

### Printer: static IP

Printers and servers are usually configured **manually**: other devices reach them by IP address, so the address must not change.

![Printer static IP](screenshots/05-printer-static.png)

The printer only talks to local hosts, so it does not need a default gateway. If it did, it would use **192.168.1.1**, the same gateway the PCs received from DHCP (the Office Router's LAN interface).

## Part 3: Verify connectivity

### Local: PC → Printer

![Ping printer](screenshots/06-ping-printer.png)

4/4 replies with **TTL=128** (unchanged), so the traffic stayed inside the LAN with no router in the path.

### Internet: by IP and by URL

![Browser by IP](screenshots/07-browser-ip.png)
![Browser by URL](screenshots/08-browser-url.png)

- **By IP** (`209.165.200.225`): tests routing from the LAN to the Internet.
- **By URL** (`www.cisco.pt`): tests routing **and DNS** name resolution.

If the IP worked but the URL did not, the problem would be **DNS**: the server is unreachable, or the DNS address configured on the host is missing or wrong.

## Part 4: Host information commands

### ipconfig /all

![ipconfig /all](screenshots/09-ipconfig-all.png)

Compared with `ipconfig`, the `/all` option also shows the **physical (MAC) address**, the **DHCP server** that leased the address (192.168.1.1) and the **DNS servers** (209.165.200.225).

### tracert

![tracert](screenshots/10-tracert.png)

| Hop | Address | What it is |
|---|---|---|
| 1 | 192.168.1.1 | Office Router (branch default gateway) |
| 2 | 209.165.200.233 | ISP router, inside the Internet cloud |
| 3 | 209.165.200.225 | www.cisco.pt (destination) |

Two routers are crossed on the way to the server. Each one is identified by the IP address of the interface that received the packet.

![Results](screenshots/11-results.png)

## Key takeaways

- **Order matters when building a network:** power → cabling → addressing → verification. Checking the cabling first meant that any later failure could only be an addressing problem.
- **DHCP for user devices, static IPs for shared resources** (printers, servers) whose address other devices depend on.
- **Testing by IP and by URL separates two problems:** routing and DNS.
- **SOC perspective:** `ipconfig /all` links a host's **IP, MAC and DHCP server**, which helps identify which machine held an address during an incident. `tracert` shows the real path that traffic takes, which is useful for spotting unexpected hops. Static, documented addresses for printers and servers also make it easier to notice a device that shows up where it should not.

## Files

- `create-a-lan-lab.pka`: the completed Packet Tracer activity
- `screenshots/`: evidence for each step
