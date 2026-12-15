# Lab 12 – Troubleshooting with ipconfig

**Tool:** Cisco Packet Tracer · **Course:** Networking Basics (Cisco Networking Academy) · **Result:** ✅ Activity completed

## Scenario

A small business owner reports that **one of the four office PCs cannot reach the Internet**. The PCs use static IPv4 addressing on **192.168.1.0/24** and should reach the web server **www.cisco.pka**. Using only `ipconfig /all`, I had to find which PC was misconfigured, fix it and verify the fix.

## Topology

![Topology](screenshots/01-topology.png)

PC1 and PC2 connect over **Wi-Fi**, and PC3 and PC4 are **wired** to the Wireless Router, which connects to the Internet.

## Part 1: Collect the evidence

I ran `ipconfig /all` on every PC and compared the results. When one machine fails and the others work, the fastest way to find the fault is to **compare against the working ones**.

![PC1](screenshots/02-pc1-ipconfig.png)
![PC2](screenshots/03-pc2-ipconfig.png)
![PC3](screenshots/04-pc3-ipconfig.png)
![PC4](screenshots/05-pc4-ipconfig.png)

| PC | IPv4 | Mask | Gateway | DNS | DHCP server |
|---|---|---|---|---|---|
| PC1 | 192.168.**1**.101 | 255.255.255.0 | 192.168.1.1 | 192.15.2.5 | 192.168.1.1 |
| **PC2** | **192.168.10.102** | 255.255.255.0 | 192.168.1.1 | 192.15.2.5 | 0.0.0.0 |
| PC3 | 192.168.**1**.103 | 255.255.255.0 | 192.168.1.1 | 192.15.2.5 | 0.0.0.0 |
| PC4 | 192.168.**1**.104 | 255.255.255.0 | 192.168.1.1 | 192.15.2.5 | 0.0.0.0 |

### Diagnosis

With a **/24 mask**, the first three octets identify the network. PC2 is on **192.168.10.0/24**, while its gateway (192.168.1.1) and every other PC are on **192.168.1.0/24**. PC2 cannot reach a gateway outside its own network, so it has no way out of the LAN. The cause is a **typo** (an extra `0`).

PC1 caught my attention at first because it shows a DHCP server (192.168.1.1) while the others don't. That only means PC1 received its address **dynamically**, and the address it got is valid. A difference is not always a fault.

## Part 2: Fix and verify

### First fix: the IP address

In **Desktop → IP Configuration**, I changed PC2's address to **192.168.1.102**, following the pattern of the other PCs.

![Fix IP](screenshots/06-fix-ip.png)

### The page still did not load

![Page not loading](screenshots/07-page-not-loading.png)

Running `ipconfig /all` again showed why:

![Gateway and DNS missing](screenshots/08-gateway-dns-missing.png)

While editing the IP, the **default gateway and DNS server had been reset to 0.0.0.0**. With no gateway, PC2 could not leave the LAN, and with no DNS it could not resolve `www.cisco.pka`.

### Second fix: gateway and DNS

I set **Default Gateway = 192.168.1.1** and **DNS Server = 192.15.2.5**, then verified again:

![Fix verified](screenshots/09-fix-verified.png)

![Web page](screenshots/10-web-page.png)

![Results](screenshots/11-results.png)

## Problems I ran into

1. **Wrong first guess.** I first pointed to PC2 without evidence, then switched to PC1 because of its DHCP server field. Building the comparison table settled it: PC2 was the only host outside 192.168.1.0/24.
2. **A fix that created a new problem.** Correcting the IP left the gateway and DNS empty. Re-running `ipconfig /all` after the change, instead of assuming it worked, revealed the second fault.

## Key takeaways

- **Compare a failing host with working ones.** The odd value stands out quickly in a table.
- **Know what each field means.** With a /24 mask, IP and gateway must share the first three octets.
- **Verify after every change**, all fields, not only the one you edited. A fix can introduce a new fault.
- **Fix, test, investigate again:** troubleshooting is a loop, not a single step.
- **SOC perspective:** `ipconfig /all` is a first-response command. It gives the host's IP, MAC, gateway, DNS and DHCP server in one view. A host with an **unexpected gateway or DNS server** is also a classic sign of compromise (for example, malware or a rogue DHCP server redirecting traffic), so comparing a host's settings against the known baseline is useful well beyond simple misconfigurations.

## Files

- `ipconfig-troubleshooting-lab.pka`: the Packet Tracer activity
- `screenshots/`: evidence for each step
