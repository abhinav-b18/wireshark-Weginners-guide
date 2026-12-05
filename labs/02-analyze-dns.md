# Lab 2: Analyze DNS

**Goal:** See how a domain name is resolved to an IP address.

## Steps
1. Start a capture and apply the filter: `dns`
2. In a terminal run:
   ```bash
   nslookup example.com
   ```
   (or `dig example.com` on Linux/macOS)
3. Stop the capture.
4. Click the DNS query, then the matching response.

## What to observe
- Query type (`A` for IPv4, `AAAA` for IPv6)
- Transaction ID, which matches in query and response
- The answer section containing the IP address and TTL
- Transport: normally UDP port 53

## Extra filters
- `dns.qry.name contains "example"`
- `dns.flags.rcode != 0` (failed lookups, such as NXDOMAIN)

## Questions
1. Which DNS server answered you?
2. What is the TTL of the answer?
3. What happens when you look up a domain that does not exist?

## Takeaway
DNS is usually unencrypted, so it reveals which sites a device visits. This is why DNS over HTTPS (DoH) exists, and why DNS logs are valuable in SOC investigations.
