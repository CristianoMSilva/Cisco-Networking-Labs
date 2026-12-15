# Lab 13 – Troubleshooting with ping

**Tool:** Cisco Packet Tracer · **Course:** Networking Basics (Cisco Networking Academy) · **Result:** ✅ Activity completed

## Scenario

A small business owner reports that **some users cannot open a website**. All PCs use static IPv4 addressing. Using `ping` (by name and by IP address), I had to find the affected PC, isolate the cause, fix it and verify the fix.

This lab follows [Lab 12](../12-ipconfig-troubleshooting/), which used `ipconfig` to find a wrong IP address. Here the IP settings are correct, and the fault is in name resolution.

## Topology

![Topology](screenshots/01-topology.png)

PC1 and PC2 connect over **Wi-Fi**, and PC3 and PC4 are **wired** to the Wireless Router, which connects to the Internet and the web server **www.cisco.pka**.

## Part 1: Scope the problem

I opened `www.cisco.pka` in every PC's browser. Only **PC2** failed.

![PC1 browser OK](screenshots/02-pc1-browser-ok.png)
![PC2 browser fail](screenshots/03-pc2-browser-fail.png)

## Parts 2–4: Isolate the cause with ping

| Test | Host | Result | What it tells me |
|---|---|---|---|
| `ping www.cisco.pka` | PC2 | **could not find host** | The name was never translated into an IP address |
| `ping www.cisco.pka` | PC1 | Replies from **192.15.2.10** (TTL 127, 1 router) | The server's IP address, and DNS works for PC1 |
| `ping 192.15.2.10` | PC2 | **4/4 replies** | PC2's IP, gateway and route to the server are fine |

![PC2 ping by name](screenshots/04-pc2-ping-name.png)
![PC1 ping by name](screenshots/05-pc1-ping-name.png)
![PC2 ping by IP](screenshots/06-pc2-ping-ip.png)

**Conclusion:** PC2 reaches the server **by IP but not by name**, so the network works and the problem is **DNS**. Pinging by IP address is what separates "no connectivity" from "no name resolution".

## Part 5: Compare the DNS settings

![PC1 DNS](screenshots/07-pc1-dns.png)
![PC2 DNS](screenshots/08-pc2-dns.png)

| PC | IPv4 | Gateway | DNS server |
|---|---|---|---|
| PC1 (working) | 192.168.1.101 | 192.168.1.1 | **192.15.2.5** |
| PC2 (failing) | 192.168.1.102 | 192.168.1.1 | **191.15.2.5** |

PC2's DNS server differs by **one digit in the first octet**. It was sending its "what is the IP of www.cisco.pka?" questions to an address where no DNS server exists, so it never got an answer.

## Part 6: Fix and verify

**Before:**

![Before fix](screenshots/09-before-fix.png)

**After:** I changed the DNS server to **192.15.2.5** and checked that the IP, mask and gateway were still filled in (a lesson from Lab 12, where editing one field reset others).

![After fix](screenshots/10-after-fix.png)

![Web page](screenshots/11-web-page.png)

![Results](screenshots/12-results.png)

## Key takeaways

- **Scope first:** test all hosts to learn whether the problem affects one PC, some or all.
- **Ping by name, then by IP:** if the IP works and the name does not, the network is fine and the fault is DNS. If both fail, look lower (IP, gateway, cabling).
- **Read the error message:** "could not find host" happens *before* any packet is sent; it is a resolution failure, not a timeout.
- **Compare with a working host:** a single wrong digit is easy to miss without a side-by-side comparison.
- **SOC perspective:** the DNS server setting decides who answers "where is this site?" for a host. A host pointing to an **unexpected DNS server** may be misconfigured, as here, or **hijacked by malware or a rogue DHCP server**, which can send users to fake sites (pharming) without any visible error. Checking the configured DNS server against the approved baseline is a quick and valuable step in endpoint investigations.

## Files

- `ping-troubleshooting-lab.pka`: the Packet Tracer activity
- `screenshots/`: evidence for each step
