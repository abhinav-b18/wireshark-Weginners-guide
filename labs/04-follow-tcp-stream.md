# Lab 4: Follow a TCP Stream

**Goal:** Reassemble a whole conversation between two hosts.

## Steps
1. Capture while visiting `http://neverssl.com` (HTTP is readable).
2. Apply the filter: `http`
3. Right-click any HTTP packet and choose **Follow > TCP Stream**.
4. Red text is data sent by the client, blue is data from the server.
5. Close the window; the filter changes to `tcp.stream eq N`.

## Also try
- **Statistics > Conversations**: who talked to whom, and how much
- **Statistics > Protocol Hierarchy**: share of each protocol in the capture
- **File > Export Objects > HTTP**: list files transferred over HTTP

## Understanding the TCP handshake
In the unfiltered stream you will see the three-way handshake at the start:
1. `SYN` from client
2. `SYN, ACK` from server
3. `ACK` from client

and a `FIN` / `ACK` exchange at the end.

## Questions
1. How many packets were in the stream?
2. What was the TCP handshake round-trip time?
3. Which objects were exported from HTTP?

## Takeaway
Following a stream turns thousands of packets into a readable conversation. It is a core skill for incident analysis.
