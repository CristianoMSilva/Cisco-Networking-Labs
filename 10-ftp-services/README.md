# Lab 10 – Use FTP Services

**Tool:** Cisco Packet Tracer · **Course:** Networking Basics (Cisco Networking Academy) · **Result:** ✅ Activity completed

## Scenario

A home PC connects through a wireless router and the Internet to an FTP server. I went through the full life cycle of a file on the server (**upload → rename → download → delete**) from the PC's command line. As an extra, I captured the login in Simulation mode to show that **FTP sends the password in clear text**.

## Topology

![Topology](screenshots/01-topology.png)

| Device | Address |
|---|---|
| PC | Home LAN, behind the Wireless Router |
| FTP Server (ftp.pka) | 209.165.200.226 / 255.255.255.224 |

Path seen in Simulation mode: **PC → Wireless Router → Router0 → Switch0 → FTP Server**.

FTP uses **port 21** for commands (login, list, rename) and **port 20** for data (the file itself).

## Part 1: Upload a file

### The local file

![Local files](screenshots/02-local-files.png)

`sampleFile.txt`, **26 bytes**. The 12/31/1969 date is the Unix epoch (1 Jan 1970) adjusted for the time zone, which means the file has no real timestamp.

### Login

![FTP login](screenshots/03-ftp-login.png)

The server answers every step with a **3-digit reply code**:

| Code | Message | Meaning |
|---|---|---|
| 220 | Welcome to PT Ftp server | Service ready |
| 331 | Username ok, need password | User accepted, password required |
| 230 | Logged in | Login successful |
| 221 | Service closing control connection | Session closed (seen on `quit`) |

The first digit gives the result type: **2xx** = success, **3xx** = more information needed, **5xx** = error. After login, the prompt changes from `C:\>` to `ftp>`, so commands now run against the server.

### put

![Upload](screenshots/04-upload.png)

`put sampleFile.txt` sent the file. A second `dir` lists it as item 33 with the **same 26 bytes**. The other files on the server are **Cisco IOS images** for routers and switches, which is a real use of FTP/TFTP servers: storing firmware and configuration backups.

## Part 2: Download and clean up

### rename

![Rename](screenshots/05-rename.png)

`rename sampleFile.txt sampleFile_FTP.txt` changed the name directly on the server, without downloading the file.

### get

![Download](screenshots/06-download.png)

`get sampleFile_FTP.txt`, then `quit` and `dir` on the PC: there are now **2 files (52 bytes)**, the original and the copy that came from the server.

### delete

![Delete](screenshots/07-delete.png)

`delete sampleFile_FTP.txt` removed the file, and `dir` confirms the list ends at item 32 again. The server is back to its original state.

**Problem I ran into:** in my first attempt I logged in, listed the commands and quit without running `delete`, so the file was still there. Checking the result with `dir` after every change caught it.

## Extra: the password travels in clear text

In Simulation mode, with the event filter set to **FTP only**, I logged in again and inspected the packets going from the PC to the server.

![FTP simulation](screenshots/08-ftp-simulation.png)

![Password in clear text](screenshots/09-ftp-password-plaintext.png)

The FTP command is **`PASS`** and its argument is **`class`**: the password is readable by anyone who captures traffic on the path. The username (`USER student`) travels the same way.

![Results](screenshots/10-results.png)

## Key takeaways

- **FTP basics:** `put` (upload), `get` (download), `rename`, `delete`, `dir`, `quit`. Port 21 for control and port 20 for data.
- **Reply codes make the protocol readable:** 2xx success, 3xx more information needed, 5xx error.
- **Verify every change:** a quick `dir` after each command confirmed every step and caught the missing `delete`.
- **SOC perspective:**
  - **FTP has no encryption.** Credentials and files can be captured with a sniffer such as Wireshark, as this lab shows. Production systems should use **SFTP** (over SSH, port 22) or **FTPS** (FTP over TLS).
  - **Repeated `530 Login incorrect` replies** from one source are a classic sign of a **brute-force attack** against the service.
  - **Servers that store firmware and configuration backups are high-value targets.** Access to them should be restricted and logged, including uploads, deletions and renames.

## Files

- `ftp-services-lab.pka`: the Packet Tracer activity
- `screenshots/`: evidence for each step
