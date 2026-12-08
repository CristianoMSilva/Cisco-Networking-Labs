# Lab 06 – Observe Traffic Flow in a Routed Network

**Tool:** Cisco Packet Tracer · **Course:** Networking Basics (Cisco Networking Academy) · **Result:** ✅ Lab objectives demonstrated

## Scenario

XYZ LLC, a growing startup, runs about 150 devices on a **single IPv4 network** shared by every department, and network delays are getting worse. In this lab I built a demo for a redesign proposal: first I showed how ARP broadcasts flood the whole flat LAN, then I re-cabled each department switch to its own router interface and showed how routing keeps broadcasts inside each department.

## Part 1: Traffic flow in a flat (non-routed) LAN

![Flat LAN topology](screenshots/01-topology-flat-lan.png)

The three department switches (Accounting, Finance, Sales) are chained together, and only Accounting connects to the **Edge** router. All hosts share **192.168.1.0/24**.

| Host | IPv4 | MAC |
|---|---|---|
| Sales 1 | 192.168.1.4 | 0060.70EC.83C3 |
| Sales 2 | 192.168.1.6 | 00E0.8FA9.B373 |

### Step 1: Clear the ARP cache

![ARP cache empty](screenshots/02-arp-cache-empty.png)

With an empty ARP cache, Sales 2 has no way to know Sales 1's MAC address, so it **must** send an ARP request first. This broadcast is what the lab is about.

### Step 2: Ping Sales 1 from Sales 2 (Simulation mode)

**ARP request (opcode 1):**

![ARP broadcast](screenshots/03-arp-broadcast-flat.png)

| Field | Value |
|---|---|
| Destination MAC | **FFFF.FFFF.FFFF** (broadcast) |
| Source MAC / IP | 00E0.8FA9.B373 / 192.168.1.6 (Sales 2) |
| Target MAC / IP | 0000.0000.0000 (unknown) / 192.168.1.4 (Sales 1) |

**Who received it:**

![ARP flood in flat LAN](screenshots/04-arp-flood-flat.png)

A ping between **two hosts in the same department** reached Finance 1, Finance 2, Accounting 1, Accounting 2, the Edge router and all three switches. Every one of those devices had to receive and process a frame that had nothing to do with them.

**ARP reply (opcode 2)** and the **ICMP Echo Request (type 8)**:

![ARP reply](screenshots/05-arp-reply.png)
![ICMP echo request](screenshots/06-icmp-echo-request.png)

Sales 1 answered with a **unicast** ARP reply, sent straight to Sales 2's MAC. After that, Sales 2 sent the ping to **0060.70EC.83C3** (Sales 1) and no longer used FFFF.FFFF.FFFF.

## Part 2: Reconfigure the network for routing between LANs

I moved the switch-to-switch links so that each department switch connects to its own **Edge** interface. Then I ran `ipconfig /renew` on the Finance and Sales hosts to get new addresses from the router's DHCP server.

![Routed topology](screenshots/07-topology-routed.png)

| Department | Network | Gateway (Edge) | Edge interface |
|---|---|---|---|
| Accounting | 192.168.1.0/24 | 192.168.1.1 | (unchanged) |
| Finance | 192.168.2.0/24 | 192.168.2.1 | GigabitEthernet1/0 |
| Sales | 192.168.3.0/24 | 192.168.3.1 | GigabitEthernet2/0 |

![Finance renew](screenshots/08-ipconfig-renew-finance.png)
![Sales renew](screenshots/09-ipconfig-renew-sales.png)

New addresses: Finance 1 `192.168.2.2`, Finance 2 `192.168.2.3`, Sales 1 `192.168.3.2`, Sales 2 `192.168.3.3`.

## Part 3: Traffic flow in the routed network

### Ping Sales 1 from Sales 2 again

![ARP broadcast in routed network](screenshots/10-arp-broadcast-routed.png)

This time the ARP broadcast reached only **Sales 1** and the **Edge interface on the Sales LAN**.

| | Flat LAN (Part 1) | Routed network (Part 3) |
|---|---|---|
| Devices reached by the ARP broadcast | Sales 1, Finance 1 & 2, Accounting 1 & 2, Edge, all 3 switches | Sales 1, Edge (Sales interface), Sales switch |
| Broadcast domain | The whole company | One department |

### Ping the Web Server (remote destination)

![Ping web server](screenshots/11-ping-web-server.png)

For a destination outside its network (209.165.200.112), Sales 2 used ARP to find the **gateway** (Edge), then sent the ICMP packet Edge → ISP → Web Server. The broadcast still stayed inside the Sales LAN.

## Problems I ran into

1. **No ARP in the first routed test.** My first capture in Part 3 showed only ICMP packets and no ARP request. The ICMP sequence number (9) showed that earlier pings had already run, so Sales 2 had learned Sales 1's MAC again. I cleared the cache (`arp -d`), checked it with `arp -a`, reset the simulation and captured again. **Lesson:** an observation is only valid if the starting state is controlled.
2. **Cable on the wrong router port.** The activity checker flagged the Finance link. I reconnected the Finance switch to **Edge GigabitEthernet1/0**.
3. **Checker vs. working network.** After the fix, Finance 2 still showed as "Incorrect" in the activity checker, even though it had a valid DHCP lease (`192.168.2.3/24`, gateway `192.168.2.1`). The network behaves as expected, so I documented the result with captures instead of the checker screen.

## Key takeaways

- **A flat network is one big broadcast domain.** Every ARP request reaches every device, and with 150 hosts that wastes bandwidth and CPU on devices that are not involved.
- **Routers do not forward broadcasts.** Splitting the company into separate IPv4 networks (one per department) keeps broadcast traffic local and improves efficiency.
- **ARP request = broadcast, ARP reply = unicast.** Once the MAC is known, traffic goes directly to the destination.
- **SOC perspective:** separate networks also **limit what an attacker can see and reach**. ARP spoofing and broadcast-based reconnaissance only work inside the same broadcast domain, so segmentation shrinks the blast radius of a compromised host. Clear per-department subnets also make logs easier to read: an IP address immediately tells you which department a host belongs to.

## Files

- `traffic-flow-routed-network-lab.pka`: the Packet Tracer activity
- `screenshots/`: evidence for each step
