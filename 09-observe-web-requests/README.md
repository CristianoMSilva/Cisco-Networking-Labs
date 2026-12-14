# Lab 09 – Observe Web Requests (TCP + HTTP)

**Tool:** Cisco Packet Tracer · **Course:** Networking Basics (Cisco Networking Academy) · **Result:** ✅ Activity completed

## Scenario

An external client reaches a web server across the Internet. In this lab I checked name resolution and connectivity, opened the website, compared the page in the browser with the HTML file on the server, and then used a **complex PDU** in Simulation mode to see all the TCP traffic behind a single web request.

This lab continues [Lab 08](../08-client-interaction/), which showed DNS → HTTP but filtered out TCP.

## Topology

![Topology](screenshots/01-topology.png)

| Device | Role |
|---|---|
| External Client | Web client (browser) |
| DNS Server | Resolves `ciscolearn.web.com` |
| Remote / Local | Routers inside the Internet cloud |
| ciscolearn.web.com | Web server – **172.16.15.200** |
| test.web.com | Second web server (not used in this lab) |

## Part 1: Verify connectivity by name

![Ping by URL](screenshots/02-ping-url.png)

`ping ciscolearn.web.com` returned **172.16.15.200**, so two things were confirmed at once: the **DNS server resolved the name** and the **web server is reachable**.

- **First request timed out:** normal on the first attempt, while the devices along the path resolve MAC addresses with ARP.
- **TTL=126:** the reply started at 128, so it crossed **2 routers** (Remote and Local).

## Part 2: Open the website

![Web page](screenshots/03-web-page.png)

The page itself summarizes the process: the name is resolved by DNS, then the browser uses the IP address and **port 80** to request the page over **HTTP**.

## Part 3: The HTML behind the page

On the server: **Services → HTTP → index.html (edit)**.

![HTML code](screenshots/04-html-code.png)

The server does not send a "finished page". It sends **text with markup**, and the **browser renders it**:

| HTML | Result in the browser |
|---|---|
| `<b>bolding</b>` | **bold** text |
| `<i>italics</i>` | *italic* text |
| `<u>underlining</u>` | underlined text |
| `<font color='red'>` | red text |
| `<H1>`, `<H2>`, `<H3>` | headings of decreasing size |

**Something I noticed:** the last line, `<H3><center>And many other things</center><H3>`, opens a second `<H3>` instead of closing it with `</H3>`. The browser forgives the error and the page looks normal, but the markup is invalid.

## Part 4: TCP traffic behind one web request

### Complex PDU

Event filters: **TCP and HTTP** only. I created an HTTP complex PDU from the External Client to the web server:

![Complex PDU](screenshots/05-complex-pdu.png)

| Setting | Value |
|---|---|
| Application | HTTP |
| Destination | 172.16.15.200, port 80 |
| Starting source port | 1000 |
| TTL | 32 (default) |
| Simulation | Periodic, every 120 s |

### Event list

![Event list](screenshots/06-event-list.png)

The events show the real path of each segment: **External Client → RemoteSwitch → Remote → Local → WebSwitch → ciscolearn.web.com**, and back.

- **0.001 – 0.010:** a full round trip of **TCP-only** segments (client → server → client) before the client sends anything else. This is the start of the **TCP three-way handshake** (SYN, SYN-ACK).
- **From 0.010:** the client creates new segments, which complete the handshake (ACK) and carry the HTTP request. Packet Tracer shows them as TCP, because HTTP travels **inside** TCP.

### Buffer full

![Buffer full](screenshots/07-buffer-full.png)

With the request repeating every 120 s, the event buffer was **full by 480 s** (4 cycles), all to fetch one small page. Every request adds connection setup, acknowledgements and teardown, multiplied by every hop on the path. That is the **overhead** of a reliable, connection-oriented protocol.

![Results](screenshots/08-results.png)

## Key takeaways

- **DNS, then TCP, then HTTP:** a web request needs name resolution, a TCP connection and only then the HTTP exchange.
- **The server sends HTML, and the browser draws the page.** Errors in the markup can go unnoticed because browsers are forgiving.
- **TCP's reliability has a cost:** handshakes and ACKs generate many more packets than the data itself. UDP (used by DNS in Lab 08) avoids that cost when reliability is not essential.
- **SOC perspective:** the three-way handshake is the base of many detections. A flood of SYNs with no completed handshake points to a **SYN flood (DoS)**, and many SYNs to different ports from one source point to a **port scan**. Seeing the full TCP flow (not just HTTP) is also how analysts confirm whether a connection was actually established. Finally, this page is served over plain **HTTP on port 80**, so its content travels unencrypted; production sites should use **HTTPS (443)**.

## Files

- `observe-web-requests-lab.pka`: the Packet Tracer activity
- `screenshots/`: evidence for each step
