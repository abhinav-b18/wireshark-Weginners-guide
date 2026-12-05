# Lab 1: Capture HTTP Traffic

**Goal:** Capture an unencrypted HTTP request and read it in Wireshark.

**Requirements:** Wireshark, a browser, and permission to capture on your own machine.

## Steps
1. Start a capture on your active interface.
2. Apply the display filter: `http`
3. In a browser, visit an HTTP (not HTTPS) test site, for example `http://neverssl.com`.
4. Stop the capture.
5. Find the `GET /` packet and click it.
6. Expand **Hypertext Transfer Protocol** in the packet details.

## What to observe
- Request method, host and `User-Agent` header
- The server's `HTTP/1.1 200 OK` response
- The page content is visible in plain text

## Questions
1. Which headers did your browser send?
2. What is the server software (see the `Server` header)?
3. Why is this readable, while HTTPS traffic is not?

## Takeaway
HTTP sends everything in clear text. Anyone on the network path can read it, which is why HTTPS (TLS) matters.

## Screenshot
Add your own screenshot here: `![HTTP capture](../screenshots/http.png)`
