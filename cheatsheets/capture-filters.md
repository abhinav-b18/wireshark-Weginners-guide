# Capture Filters Cheat Sheet

Capture filters use **BPF syntax** and are set **before** capture starts (Capture > Capture Filters, or the field on the interface selection screen). They limit what is recorded at all, which saves disk space.

| Goal | Filter |
|------|--------|
| One host | `host 192.168.1.10` |
| Source host | `src host 192.168.1.10` |
| Destination host | `dst host 192.168.1.10` |
| Subnet | `net 192.168.1.0/24` |
| Port 80 | `port 80` |
| Port range | `portrange 1-1024` |
| TCP only | `tcp` |
| UDP only | `udp` |
| DNS | `port 53` |
| Web traffic | `tcp port 80 or tcp port 443` |
| Not SSH | `not port 22` |
| ICMP | `icmp` |
| Host and port | `host 192.168.1.10 and port 443` |

## Capture vs display filters

| | Capture filter | Display filter |
|---|---|---|
| When | Before capture | After capture |
| Syntax | BPF (`host 10.0.0.1`) | Wireshark (`ip.addr == 10.0.0.1`) |
| Effect | Packets are never saved | Packets are only hidden |
