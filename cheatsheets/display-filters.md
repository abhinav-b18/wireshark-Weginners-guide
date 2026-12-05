# Display Filters Cheat Sheet

Display filters are applied **after** capture, in the green filter bar.

## Operators
| Operator | Meaning |
|----------|---------|
| `==` | equals |
| `!=` | not equals |
| `&&` or `and` | both conditions |
| `\|\|` or `or` | either condition |
| `!` or `not` | negate |
| `contains` | field contains a string |
| `matches` | regex match |

## By address
| Goal | Filter |
|------|--------|
| Any packet to or from a host | `ip.addr == 192.168.1.10` |
| Source only | `ip.src == 192.168.1.10` |
| Destination only | `ip.dst == 192.168.1.10` |
| Subnet | `ip.addr == 192.168.1.0/24` |
| MAC address | `eth.addr == aa:bb:cc:dd:ee:ff` |

## By protocol
| Goal | Filter |
|------|--------|
| HTTP | `http` |
| HTTP requests | `http.request` |
| HTTP POST | `http.request.method == "POST"` |
| DNS | `dns` |
| DNS queries for a name | `dns.qry.name contains "example"` |
| TLS handshake | `tls.handshake` |
| ARP | `arp` |
| ICMP (ping) | `icmp` |
| DHCP | `dhcp` |
| FTP | `ftp` |

## By port
| Goal | Filter |
|------|--------|
| Port 80 | `tcp.port == 80` |
| Port 443 | `tcp.port == 443` |
| UDP 53 | `udp.port == 53` |

## TCP analysis
| Goal | Filter |
|------|--------|
| SYN packets (connection starts) | `tcp.flags.syn == 1 && tcp.flags.ack == 0` |
| SYN-ACK | `tcp.flags.syn == 1 && tcp.flags.ack == 1` |
| Resets | `tcp.flags.reset == 1` |
| Retransmissions | `tcp.analysis.retransmission` |
| Any TCP problem | `tcp.analysis.flags` |
| One conversation | `tcp.stream == 0` |

## Content search
| Goal | Filter |
|------|--------|
| Packets containing a string | `frame contains "password"` |
| Large packets | `frame.len > 1000` |

## Tips
- A green filter bar means the syntax is valid, red means invalid.
- Right-click a field in the packet details and choose **Apply as Filter** to build filters without typing.
