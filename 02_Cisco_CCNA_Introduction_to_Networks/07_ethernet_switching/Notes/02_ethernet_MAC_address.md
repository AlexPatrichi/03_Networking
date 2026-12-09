# 🌐 7.2 Ethernet MAC Address

**Cisco Networking Academy | Solent University**

**Course:** CCNA: Introduction to Networks
**Module:** 07 - Ethernet Switching
**Focus Area:** MAC Address Structure, Ethernet Addressing, Unicast, Broadcast and Multicast Communication

## 🎯 Objective

- Understand the structure and purpose of Ethernet MAC addresses.
- Understand how devices use them for local network communication.
- Understand the differences between unicast, broadcast and multicast MAC addresses.

## 🧠 7.2.1 MAC Address and Hexadecimal

An Ethernet MAC (Media Access Control) address is a **48-bit (6-byte)** address represented using **12 hexadecimal digits**.

Hexadecimal provides a shorter and more readable representation of binary values.

- 1 hexadecimal digit = 4 bits.
- 2 hexadecimal digits = 8 bits (1 byte).
- 12 hexadecimal digits = 48 bits (6 bytes).

![Illustration of a 48-bit MAC address represented by 6 bytes and 12 hexadecimal digits.](../Images/02-MAC-Address-Structure.png)

### MAC Address Representation

MAC addresses can be displayed in different formats depending on the operating system or network equipment.

| Format | Example |
|---|---|
| Colon-separated | `00:1A:2B:3C:4D:5E` |
| Hyphen-separated | `00-1A-2B-3C-4D-5E` |
| Cisco notation | `001A.2B3C.4D5E` |
| Without separators | `001A2B3C4D5E` |

⚡ Although the formatting is different, all four examples represent the same MAC address.

### Binary vs Hexadecimal

| Representation | MAC Address |
|---|---|
| Binary | `00000000 00011010 00101011 00111100 01001101 01011110` |
| Hexadecimal | `00:1A:2B:3C:4D:5E` |

⚡ Hexadecimal uses the digits 0–9 and the letters A–F. Therefore, a 48-bit Ethernet MAC address can be expressed using only 12 hexadecimal values.

> **Remember:** An Ethernet MAC address contains 48 bits, 6 bytes or 12 hexadecimal digits.

## 🧠 7.2.2 Ethernet MAC Address

An Ethernet MAC address is a Layer 2 address used to identify a network interface and support communication across the local network.

⚡ Manufacturer-assigned MAC addresses are designed to be **globally unique**

### MAC Address Structure

A traditional manufacturer-assigned Ethernet MAC address consists of two parts:

1. Organisationally Unique Identifier (OUI)

The first 24 bits (3 bytes) of a traditional manufacturer-assigned MAC address represent the **Organisationally Unique Identifier (OUI)**, assigned by the IEEE to identify an organisation.

2. Device Identifier 

Once a manufacturer has been assigned an OUI, it uses the remaining 24 bits (3 bytes) to assign a unique identifier to each network interface it produces.

![llustration of a traditional 48-bit Ethernet MAC address divided into a 24-bit OUI and a 24-bit device identifier.](../Images/02-MAC-Address-OUI-and-Device-Identifier.png)

**Practical Example:**
When Cisco needs to assign a unique MAC address to new devices.
The IEEE has assigned CISCO a **OUI of 00-60-2F**.

| OUI | Device Identifier |	MAC Address | 
|---|---|---|
| `00:60:2F` | `00:00:01` | `00:60:2F:00:00:01` |
| `00:60:2F` | `00:00:02` | `00:60:2F:00:00:02` |
| `00:60:2F` | `00:00:03` | `00:60:2F:00:00:03` |

⚡ A manufacturer with a 24-bit OUI-based address block has 2²⁴ (16,777,216) possible address combinations.

### Burned-In Address (BIA)

Now, the MAC address assigned by the manufacturer is usually stored in the network interface's non-volatile memory and is commonly referred to as a **Burned-In Address (BIA)**.

When the computer boots up, the NIC copies its MAC address from ROM into RAM.

Although the original MAC address is assigned by the manufacturer, the MAC address used by the device can be changed through software.

This allows techniques such as: 

- **MAC Address Randomisation:**  A device uses a randomly generated MAC address instead of its original MAC address (BIA) to improve privacy and reduce tracking.

**Practical Example:** A smartphone can use different MAC addresses when connecting to different Wi-Fi networks, making it more difficult to track the device across locations.

- **MAC Spoofing:** A device uses a different MAC address, for example, to impersonate another device on the network.

⚡ Changing the MAC address through software does not normally change the original Burned-In Address.

> **Remember:** In the traditional MAC address structure, the first 24 bits identify the organisation, while the remaining 24 bits identify the individual network interface.

> ⚡Any device that is the source or destination of an Ethernet frame, will have an Ethernet NIC and therefore, a MAC Address. This includes workstations, servers, printers, mobile devices, and routers.

## 🧠 7.2.3 Frame Processing

When a network interface receives an Ethernet frame, it examines the destination MAC address, and compares it with the MAC address stored in RAM to determine whether the frame is intended for it or not.

**Practical Example:**
Imagine PC A sends an Ethernet frame to PC B using the destination MAC address `00:60:2F:00:00:02`.

If both PC B and PC C receive a copy of the frame, the following process takes place:

1. Both NICs receive the Ethernet frame.
2. The FCS is used to check for transmission errors. If an error is detected, the frame is discarded.
3. Both NICs examine the destination MAC address to determine whether the frame is intended for them.
4. **PC B (`00:60:2F:00:00:02`):** The MAC address matches, so the frame is accepted. The Ethernet header and trailer are removed, and the encapsulated data is passed to the appropriate upper-layer protocol.
5. **PC C (`00:60:2F:00:00:03`):** The MAC address does not match, so the frame is discarded.

### Accepted MAC Addresses

A **destination MAC address** can identify:

- **Unicast:** A single network interface within a LAN.
- **Broadcast:** All devices within the local broadcast domain.
- **Multicast:** A specific group of devices within the local network.

Although each network interface has its own individual MAC address, it can also recognise special MAC addresses used for broadcast and multicast communication.

**Practical Example:**

Imagine we have four PCs connected to the same LAN, and PC A sends an Ethernet frame.

Depending on who PC A wants to communicate with, it uses a different destination MAC address.

| Destination MAC Address | Type | Intended Recipients |
|---|---|---|
| `00:60:2F:00:00:02` | Unicast | PC B only. |
| `FF:FF:FF:FF:FF:FF` | Broadcast | All other PCs. |
| `01:00:5E:01:02:03` | Multicast | PCs listening to that multicast group. |

⚡ This means that a NIC can accept an Ethernet frame even when the destination MAC address is different from its own.

> **Remember:** The destination MAC address helps the receiving device determine whether to accept or discard an Ethernet frame.

## 🧠 7.2.4 Unicast MAC Address

A **Unicast MAC Address** is used when one device wants to communicate with another specific device on the network. This is known as **One-to-One communication**.

**Practical Example:**

Imagine we have four PCs (A, B, C and D) connected to the same LAN.

![Unicast MAC Address Communication](../Images/02-Unicast-MAC-Address.png)

PC A wants to send data to PC C. It creates an Ethernet frame using:
- **Source MAC Address:** `00:60:2F:00:00:01` (PC A).
- **Destination MAC Address:** `00:60:2F:00:00:03` (PC C).

Even though there are four PCs on the network, the frame is intended only for PC C.

If PC A knows the IP address of PC C but does not know its MAC address, it can use:
- **ARP (Address Resolution Protocol):** For IPv4.
- **ND (Neighbour Discovery):** For IPv6.

These mechanisms help PC A discover the MAC address of PC C before sending the data.

⚡ The source MAC address of an Ethernet frame is always a unicast address.

## 🧠 7.2.5 Broadcast MAC Address

A **Broadcast MAC Address** is used when a device wants to communicate with all devices within the local broadcast domain. This is known as **One-to-All communication**

Ethernet uses a special destination MAC address `FF:FF:FF:FF:FF:FF` for broadcast communication, with all 48 bits set to 1.

**Practical Example:**

PC A wants to send a message to all the other PCs. Instead of using the individual MAC address of each PC, it creates an Ethernet frame using:

- **Source MAC Address:** `00:60:2F:00:00:01` (PC A).
- **Destination MAC Address:** `FF:FF:FF:FF:FF:FF` (Broadcast).

![Broadcast MAC Address Communication](../Images/02-Broadcast-MAC-Address.png)

Both switches and end devices recognise this special address:
- When the switch receives the broadcast frame, it forwards a copy through all other forwarding ports within the same broadcast domain.
- PC B,C and D recognise the broadcast address and accept the valid frame, even though the destination MAC address does not match their own.

⚡ A common example of broadcast communication is an ARP request, where a device asks all other devices on the LAN which one has a specific IPv4 address.

⚡ Routers also recognise the broadcast MAC address `FF:FF:FF:FF:FF:FF `and they do not forward Ethernet broadcast frames to other networks.

## 🧠 7.2.6 Multicast MAC Address

A **Multicast MAC Address** allows a device to communicate with a specific group of devices.
This is known as **One-to-Group communication**

Instead of sending a separate frame to each device, the sending device uses a multicast MAC address as the destination MAC address.

### Multicast MAC Address Structure

Multicast MAC addresses used for IP communication have reserved prefixes depending on the IP version.

| IP Version | MAC Address Prefix | Example |
|---|---|---|
| IPv4 | `01:00:5E` | `01:00:5E:01:02:03` |
| IPv6 | `33:33` | `33:33:00:00:00:01` |

Network devices identify a group MAC address by checking the last binary bit of the first byte, known as the **I/G (Individual/Group) bit**.

- `0` = Unicast (Individual address).
- `1` = Multicast or Broadcast (Group address).

For example, `01` in IPv4 multicast and `33` in IPv6 multicast both have their last binary bit set to `1`.

**Practical Example:**

PC B and PC D are listening to the same multicast group, while PC C is not part of that group.

PC A wants to send data to this group. To do this, it creates an Ethernet frame using:

- **Source MAC Address:** `00:60:2F:00:00:01` (PC A).
- **Destination MAC Address:** `01:00:5E:01:02:03` (Multicast).

PC B and PC D recognise the multicast MAC address they are listening to and accept the valid frame.

PC C is not listening to that multicast address, so it normally discards the frame if it receives a copy.

![Multicast MAC Address Communication](../Images/02-Multicast-MAC-Address.png)

⚡ The switch forwards the frame like a broadcast, but the end devices process it as multicast. 

## 📌 Key Concepts to Remember

- An Ethernet MAC address is a Layer 2 address containing 48 bits, 6 bytes or 12 hexadecimal digits.
- A traditional manufacturer-assigned MAC address consists of a 24-bit OUI and a 24-bit device identifier.
- The Burned-In Address (BIA) is the original MAC address assigned by the manufacturer.
- A MAC address used by a device can be changed through software.
- The destination MAC address helps determine whether a device should accept or discard an Ethernet frame.
- The source MAC address is always a unicast address.
- The I/G bit identifies whether a MAC address is an individual or group address.

| Communication Type | Purpose | Destination MAC Address |
|---|---|---|
| Unicast | One-to-One | Individual MAC address |
| Broadcast | One-to-All | `FF:FF:FF:FF:FF:FF` |
| Multicast | One-to-Group | Multicast MAC address |

## 🔐 Security Relevance

Understanding MAC addresses is important for identifying devices, analysing network traffic and recognising suspicious activity within a local network.

- **MAC Spoofing:** An attacker can change their MAC address to impersonate another device.
- **MAC Randomisation:** Helps protect user privacy by making devices more difficult to track across different networks.
- **MAC Address Filtering:** Can restrict network access based on MAC addresses, but can be bypassed through MAC spoofing.
- **Broadcast Storms:** Excessive broadcast traffic can consume network resources and disrupt normal communication.
- **Network Traffic Analysis:** Examining source and destination MAC addresses using tools such as Wireshark helps identify communication patterns and unusual network activity.

⚡ A MAC address identifies a network interface, but it should not be treated as proof of a device's identity.
