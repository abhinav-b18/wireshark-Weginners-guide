# Lab 3: Detect a Port Scan

**Goal:** Run a scan against your own lab machine and recognize its pattern in Wireshark.

> **Only scan machines you own or have written permission to test.** Use a home lab such as a Kali VM scanning another VM of yours.

## Setup
- Attacker: Kali Linux VM
- Target: another VM in your lab (for example, `192.168.56.101`)
- Run Wireshark on the target (or on the attacker's lab interface)

## Steps
1. Start a capture on the lab interface.
2. From the attacker, run a SYN scan:
   ```bash
   nmap -sS 192.168.56.101
   ```
3. Stop the capture.
4. Apply the filter to see scan probes:
   ```
   tcp.flags.syn == 1 && tcp.flags.ack == 0
   ```
5. Apply this to see closed ports replying:
   ```
   tcp.flags.reset == 1
   ```
6. Open **Statistics > Conversations > TCP** and sort by packets.

## What a scan looks like
- One source IP sending SYN packets to **many different destination ports**
- Very short connections (a few packets each)
- Closed ports answer with **RST, ACK**
- Open ports answer with **SYN, ACK**, then the scanner sends RST (it never completes the handshake in a SYN scan)

## Questions
1. How many unique destination ports were probed?
2. Which ports replied with SYN-ACK (open)?
3. How fast were the packets sent? (Check the Time column.)
4. How would you write a SIEM or Splunk alert for many SYNs from one source?

## Takeaway
Port scans have a clear signature: many ports, one source, short time. Spotting it in packets helps you write detections.
