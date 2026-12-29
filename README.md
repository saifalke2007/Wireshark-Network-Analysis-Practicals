# Wireshark Network Traffic Analysis

## Overview

This repository contains practical exercises performed using Wireshark for network traffic capture and packet analysis.

Wireshark is a network protocol analyzer used to capture and inspect packets travelling across a network. These practicals demonstrate different network protocols and their communication.

## Objectives

- Understand network traffic and packet analysis.
- Capture live network packets.
- Identify different network protocols.
- Analyze packet headers and network communication.
- Learn to use Wireshark display filters.

## Practicals Covered

### 1. Live Network Traffic Capture

Captured live network packets using the active Wi-Fi interface and observed source address, destination address, protocol, length and packet information.

### 2. DNS Traffic Analysis

Command: nslookup example.com

Display Filter: dns

Observed DNS queries and responses and identified domain name resolution.

### 3. TCP Traffic Analysis

Command: curl http://example.com

Display Filters: tcp

tcp.flags.syn == 1

Analyzed TCP packets, port numbers, sequence numbers, acknowledgement numbers and SYN flags.

### 4. HTTP Traffic Analysis

Website: http://neverssl.com

Display Filter: http

Observed HTTP GET requests and server responses.

### 5. ICMP Traffic Analysis

Command: ping 8.8.8.8

Display Filter: icmp

Analyzed ICMP Echo Request and Echo Reply packets.

### 6. ARP Traffic Analysis

Display Filter: arp

Observed ARP requests and replies used for IP-to-MAC address resolution.

### 7. UDP Traffic Analysis

Command: nslookup example.com

Display Filters: udp

udp.port == 53

Analyzed UDP packets and inspected source and destination port numbers.

## Tools Used

- Wireshark
- Windows Command Prompt
- Network Protocols: DNS, TCP, HTTP, ICMP, ARP and UDP

## Repository Structure

wireshark-network-analysis-practicals/

- README.md
- Wireshark_Practical_Report.pdf

## Learning Outcomes

- Learned live network packet capturing.
- Understood common network protocols.
- Analyzed DNS queries and responses.
- Studied TCP communication.
- Inspected HTTP requests and responses.
- Observed ICMP and ARP packets.
- Understood UDP communication.
- Practiced Wireshark display filters.

## Conclusion

These practical exercises provided hands-on experience with Wireshark and helped develop an understanding of network communication, packet capturing and protocol analysis.

Project Category: Cybersecurity / Computer Networks

Tool: Wireshark
