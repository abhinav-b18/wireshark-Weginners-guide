# Wireshark Guide

A practical, beginner-friendly guide to **Wireshark**, the free and open-source network protocol analyzer.

## Download
Always download Wireshark from the official site only:
https://www.wireshark.org/download.html

This repository does **not** contain the Wireshark installer.

## What's inside

| Folder | Content |
|--------|---------|
| `installation/` | Install steps for Windows, Linux and macOS |
| `cheatsheets/` | Display filter and capture filter cheat sheets |
| `labs/` | Hands-on labs: HTTP, DNS, port scan detection, TCP streams |
| `sample-captures/` | Notes on where to get / how to share `.pcap` files |

## Quick start
1. Install Wireshark (see `installation/`).
2. Open Wireshark and select your network interface (Wi-Fi, Ethernet, `eth0`, `lo`).
3. Click the blue shark-fin icon to start capturing.
4. Type a display filter such as `http` or `dns` in the filter bar and press Enter.
5. Click the red square to stop, then **File > Save** to keep the capture.

## Quick filters

| Goal | Filter |
|------|--------|
| Only HTTP | `http` |
| Only DNS | `dns` |
| Specific host | `ip.addr == 192.168.1.10` |
| Specific port | `tcp.port == 443` |
| TCP SYN (no ACK) | `tcp.flags.syn == 1 && tcp.flags.ack == 0` |
| Exclude ARP and DNS | `!(arp \|\| dns)` |

## Labs
1. [Capture HTTP traffic](labs/01-capture-http-traffic.md)
2. [Analyze DNS](labs/02-analyze-dns.md)
3. [Detect a port scan](labs/03-detect-port-scan.md)
4. [Follow a TCP stream](labs/04-follow-tcp-stream.md)

## Legal and ethical use
Only capture traffic on networks and devices you **own** or have **written permission** to monitor. Capturing other people's traffic without authorization may be illegal.

## License
This guide is released under the MIT License (see `LICENSE`). Wireshark itself is licensed under GPL-2.0-or-later.
