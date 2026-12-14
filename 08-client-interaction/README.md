# Lab 08 – Client Interaction (DNS + HTTP)

**Tool:** Cisco Packet Tracer · **Course:** Networking Basics (Cisco Networking Academy) · **Result:** ✅ Activity completed

## Scenario

A PC is connected directly to a server that provides two services: **DNS** and a **web server (HTTP)**. In Simulation mode, I traced what happens when a user types a URL in the browser: first the name is resolved to an IP address, then the web page is requested and delivered.

## Topology

![Topology](screenshots/01-topology.png)

| Device | IPv4 | MAC | Role |
|---|---|---|---|
| PC | 192.168.1.1 | 00D0.FF57.B11A | Client (web browser) |
| Server | 192.168.1.2 | 0001.97AB.0AEA | DNS server + web server |

The PC and the server are connected with a **crossover cable** (dashed line), because there is no switch between them.

## Step 1: Filter the Event List

![Event filters](screenshots/02-event-filters.png)

I set the Event List to show **only DNS and HTTP**. Without the filter, ARP and TCP events hide the conversation I want to study. This works the same way as a display filter in Wireshark or a query in a SIEM: remove the noise first.

## Step 2: Request the page and run the simulation

I opened `www.example.com` in the PC's browser and ran the simulation.

![Event list](screenshots/03-event-list.png)

| Time | From → To | Protocol | What happens |
|---|---|---|---|
| 0.003 | PC → Server | DNS | "What is the IP address of www.example.com?" |
| 0.004 | Server → PC | DNS | "It is 192.168.1.2" |
| 0.008 | PC → Server | HTTP | "Send me the web page" |
| 0.009 | Server → PC | HTTP | The page is delivered |

**DNS always comes first**: the browser only has a name, and packets need an IP address.

![Web page loaded](screenshots/04-web-page.png)

## Step 3: Inside the packets

### DNS query (PC → Server)

![DNS query](screenshots/05-dns-query.png)

| Layer | Content |
|---|---|
| 7 – Application | DNS |
| 4 – Transport | **UDP**, src port 1025 → dst port **53** |
| 3 – Network | 192.168.1.1 → 192.168.1.2 |
| 2 – Data link | 00D0.FF57.B11A → 0001.97AB.0AEA |

In the reply (Out Layers), the ports and addresses are **swapped** (53 → 1025). This is how the answer gets back to the right application on the PC.

### DNS response (Server → PC)

![DNS response](screenshots/06-dns-response.png)

- **QR: 1**: this packet is a response (a query has QR: 0).
- **ANCOUNT: 1**: the server returned one answer.
- **Answer:** `www.example.com` → **192.168.1.2**, the server itself.
- **TTL: 86400**: the PC may cache this answer for 24 hours.

### HTTP request (PC → Server)

![HTTP request](screenshots/07-http-request.png)

| Layer | Content |
|---|---|
| 7 – Application | HTTP |
| 4 – Transport | **TCP**, src port 1025 → dst port **80** |
| 3 – Network | 192.168.1.1 → 192.168.1.2 |

### HTTP response (Server → PC)

![HTTP response](screenshots/08-http-response.png)

The **Out Layers are empty**: the PC is the final destination. It moves the data up to Layer 7 and hands the page to the browser, without forwarding anything.

![Results](screenshots/09-results.png)

## DNS vs. HTTP

| | DNS | HTTP |
|---|---|---|
| Layer 7 protocol | DNS | HTTP |
| Transport | **UDP** | **TCP** |
| Server port | **53** | **80** |
| Why | A short, fast question and answer, so no connection setup is needed | The page must arrive complete and in order, so it needs TCP's reliability |

The TCP handshake that comes before the HTTP request does not appear here because the filter only shows DNS and HTTP. [Lab 09](../09-observe-web-requests/) looks at that part.

## Key takeaways

- **Name resolution comes before any connection.** If DNS fails, the page does not load, even when the web server is working (see Lab 01, where an unresolved name was the problem).
- **Each application uses a known port** (DNS 53/UDP, HTTP 80/TCP), and the client uses a temporary port (1025) that is swapped in the reply.
- **UDP or TCP depends on what the application needs:** speed for DNS, reliability for web pages.
- **SOC perspective:** DNS logs are one of the richest data sources in a SOC. Almost every connection starts with a DNS query, so they show which domains a host tried to reach, even before any HTTP traffic. Unusual patterns, such as very low TTLs (fast flux), many queries to random-looking domains (DGA malware) or very long subdomains (DNS tunnelling), are common detection points. Plain HTTP on port 80 is also unencrypted, so anyone on the path can read the page; in production it should be HTTPS (443).

## Files

- `client-interaction-lab.pka`: the Packet Tracer activity
- `screenshots/`: evidence for each step
