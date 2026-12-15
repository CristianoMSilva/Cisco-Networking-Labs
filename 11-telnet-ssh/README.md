# Lab 11 – Use Telnet and SSH

**Tool:** Cisco Packet Tracer · **Course:** Networking Basics (Cisco Networking Academy) · **Result:** ✅ Activity completed

## Scenario

An administrator needs remote access to the **HQ** router across the Internet. The router is hardened to **refuse Telnet** and accept only **SSH**. I verified connectivity first, tried both protocols, and then captured the SSH session in Simulation mode to compare it with the clear-text FTP login from [Lab 10](../10-ftp-services/).

## Topology

![Topology](screenshots/01-topology.png)

| Device | Interface | IPv4 |
|---|---|---|
| HQ | G0/0/1 | 64.100.1.1 / 255.255.255.0 |
| PC0 | NIC | DHCP (192.168.1.11) |
| PC1 | NIC | DHCP |

Path seen in Simulation mode: **PC0 → Switch → R2 → HQ**.

## Part 1: Verify connectivity

### IP address from DHCP

![ipconfig /all](screenshots/02-ipconfig.png)

`ipconfig /all` (not plain `ipconfig`) shows where the address came from:

| Field | Value |
|---|---|
| IPv4 address | 192.168.1.11 / 255.255.255.0 |
| Default gateway | 192.168.1.1 |
| **DHCP server** | **192.168.1.1** |
| MAC | 0001.C79A.30C1 |
| DNS | 0.0.0.0 (none), so HQ is reached by IP address |

### Ping HQ

![Ping HQ](screenshots/03-ping-hq.png)

3 of 4 replies (the first timeout is ARP resolution along the path). Cisco routers reply with TTL 255, and the reply arrived with **TTL 253**, so it crossed **2 routers**.

Testing the network (Layer 3) **before** testing remote access (Layer 7) means that any failure in Part 2 cannot be a routing problem.

## Part 2: Remote access

### Telnet (port 23): refused

![Telnet refused](screenshots/04-telnet-refused.png)

- `Trying 64.100.1.1 ...Open`: the TCP connection reached port 23, so the network is fine.
- `Connection to 64.100.1.1 closed by foreign host`: **HQ itself closed the session**. Its remote-access (VTY) lines accept only SSH, which in Cisco IOS is the `transport input ssh` setting.

### SSH (port 22): accepted

![SSH login](screenshots/05-ssh-login.png)

`ssh -l admin 64.100.1.1` (`-l` = login user), password `class`. The prompt **`HQ#`** means I am on the router in **privileged EXEC mode** (`#`), with full administrative access. User mode would show `HQ>`.

## Extra: SSH vs. FTP on the wire

In Simulation mode, with the event filter set to **SSH only**, I logged in again and inspected the packets from PC0 to HQ.

![SSH simulation](screenshots/06-ssh-simulation.png)

![SSH encrypted data](screenshots/07-ssh-encrypted.png)

| Lab 10 – FTP login | Lab 11 – SSH login |
|---|---|
| `FTP Command: PASS` / `FTP Argument: class` | `ENCRYPTED DATA` |
| Anyone capturing traffic can read the password | Only the fact that a session exists is visible: no credentials, no commands |

![Results](screenshots/08-results.png)

## Key takeaways

- **Troubleshoot by layers:** IP address → ping → application. A successful ping before the Telnet/SSH tests separated "network problem" from "access problem".
- **Telnet and SSH give the same access**, but Telnet sends everything in clear text, while SSH encrypts credentials and commands.
- **Hardening works at the device:** the router refused Telnet even though the network path was open (`Open` → `closed by foreign host`).
- **SOC perspective:**
  - **Telnet (23) should be disabled** on network devices, and allowed traffic should be **SSH (22) only**. Port 23 activity in a network is worth an alert.
  - **Administrative sessions must be logged:** who logged in, from which IP and when. A `#` prompt means full control of the device.
  - **Encryption hides content, not metadata.** Analysts can still see that PC0 opened an SSH session to HQ, at what time and for how long. Repeated failed SSH logins remain a brute-force indicator.

## Files

- `telnet-ssh-lab.pka`: the Packet Tracer activity
- `screenshots/`: evidence for each step
