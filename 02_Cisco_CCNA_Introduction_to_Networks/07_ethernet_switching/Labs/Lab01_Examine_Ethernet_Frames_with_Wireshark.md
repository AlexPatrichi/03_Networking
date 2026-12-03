# Lab: Use Wireshark to Examine Ethernet Frames

**Cisco Networking Academy | Solent University**

**Course:** CCNA: Introduction to Networks  
**Platform:** Wireshark & Microsoft Windows  
**Focus Area:** Ethernet II Frames, MAC Addressing, ARP & ICMP

## 🎯 Objective

Examine Ethernet II frames and understand the relationship between MAC and IP addresses when communicating with local and remote devices.

## 🧪 Lab Implementation

Identified the active network interface and its configuration using `ipconfig /all` in Windows Command Prompt.

Started a Wireshark capture on the wireless network interface and applied the display filter `arp or icmp`.

Generated network traffic by pinging the default gateway and a remote host.

> **Note:** Personal network identifiers and raw packet captures have been omitted for privacy and security reasons.

### Part 1: Ethernet II Frame Analysis

Expanded the Ethernet II section of a captured ICMP packet to examine its header fields.

| Header Field | Size | Captured Information |
|---|---|---|
| Destination MAC | 6 bytes | Router MAC address |
| Source MAC | 6 bytes | PC NIC MAC address |
| EtherType | 2 bytes | IPv4 (0x0800) |

The captured packet was 74 bytes long, with a 14-byte Ethernet II header.

IPv4 and ICMP information was displayed separately in Wireshark. The preamble and FCS were not visible in the capture.

### Part 2: ARP Traffic Analysis

Applied the `arp` display filter to examine ARP traffic.

ARP allows devices to discover the MAC address associated with an IPv4 address on the local network.

| ARP Message | Delivery Method | EtherType |
|---|---|---|
| ARP Request | Broadcast | 0x0806 |
| ARP Reply | Normally unicast | 0x0806 |

When the MAC address of the default gateway is not already known, the PC broadcasts an ARP request before sending traffic to a remote network.

### Part 3: Local and Remote Traffic Analysis

Generated remote ICMP traffic using:

`ping -4 www.cisco.com`

The captured Ethernet frame contained the MAC address of the local router, even though the destination IPv4 address belonged to a remote host.

The following table illustrates the expected addressing behaviour when pinging a local gateway and a remote host.

| Field | Local Ping | Remote Ping |
|---|---|---|
| Source MAC | PC NIC | PC NIC |
| Destination MAC | Default gateway | Default gateway |
| Source IPv4 | PC | PC |
| Destination IPv4 | Default gateway | Remote host |
| EtherType | 0x0800 | 0x0800 |

**Key Finding:** The destination MAC address identifies the next hop on the local network, while the destination IP address identifies the final destination.

## 🧰 Tools Used

- Wireshark
- Windows Command Prompt
- `ipconfig /all`
- `ping`

## 🔐 Security Relevance

ARP does not provide built-in authentication, making it vulnerable to ARP spoofing attacks.

Wireshark can help investigate suspicious ARP messages and unexpected IP-to-MAC address mappings.

## 📌 Lessons Learned

- Identified Ethernet II header fields in captured network traffic.
- Distinguished between ARP and IPv4 traffic using EtherType.
- Understood the relationship between Layer 2 addressing and Layer 3 routing.
- Recognised that Ethernet MAC addresses are used for local delivery, while IP addresses support communication across networks.