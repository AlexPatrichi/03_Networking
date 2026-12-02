# 🌐 6.3 Data Link Frame

**Cisco Networking Academy | Solent University**

**Course:** CCNA: Introduction to Networks  
**Module:** 06 - Data Link Layer  
**Focus Area:** Frame Structure, Frame Fields, Layer 2 Addressing, LAN and WAN Frames

## 🎯 Objective

Understand the structure and purpose of Data Link Layer frames, identify their main fields, and explore how Layer 2 addressing and different frame formats enable communication across LANs and WANs.

## 🧠 6.3.1 The Frame

A **frame** is the Protocol Data Unit (PDU) of the Data Link Layer (Layer 2).

The Data Link Layer encapsulates a Layer 3 packet by adding a header and a trailer, preparing it for transmission across the network medium.

### Basic Frame Structure

The data link protocol is responsible for NIC-to-NIC communications within the same network.

The structure and size of a frame depend on the Data Link Layer protocol being used and the network technology.

A frame consists of three main parts:

| Component | Purpose |
|---|---|
| Header | Contains addressing and control information. |
| Data (Payload) | Contains the encapsulated Layer 3 packet. |
| Trailer | Typically contains error detection information. |

> **Remember:** The Data Link Layer encapsulates packets into frames, while the Physical Layer transmits them as bits.

![Visualising frame encapsulation](../Images/03-Frame-Encapsulation.png)

## 🧠 6.3.2 Frame Fields

A Data Link Layer frame contains different fields that provide information required for communication between network devices.

### Common Frame Fields

| Field | Purpose |
|---|---|
| Frame Start | Identifies the beginning of a frame. |
| Addressing | Identifies the source and destination devices on the media. |
| Type | Identifies the encapsulated Layer 3 protocol, such as IPv4 or IPv6. |
| Control | Provides additional communication control information. |
| Data | Contains the encapsulated Layer 3 packet (payload). |
| Error Detection | Determines whether the frame has been corrupted during transmission. |
| Stop | Identifies the end of a frame. |

![Ilustrative frame structure](../Images/03-Generic-Data-Link-Frame.png)

> NOTE: Not all Data Link Layer protocols use the same frame structure. The fields depend on the protocol and network technology being used.

### Frame Check Sequence (FCS)

The **Frame Check Sequence (FCS)** is an error detection field located in the frame trailer.

The sending device uses a mathematical calculation called a **Cyclic Redundancy Check (CRC)** to generate a value stored in the FCS field.

The receiving device performs the same calculation and compares the results.

- If the values match, no transmission error is detected.
- If the values do not match, the corrupted frame is discarded.

> **Remember:** The FCS detects transmission errors but does not correct them.

## 🧠 6.3.3 Layer 2 Addresses

Layer 2 addresses, also known as **physical addresses**, are used to deliver frames between devices on the same local network link.

In Ethernet and Wi-Fi networks, these addresses are called **MAC (Media Access Control) addresses**.

A frame typically contains two addresses:

- **Source MAC Address:** Identifies the device sending the frame.
- **Destination MAC Address:** Identifies the intended receiving device on the local link.

### Layer 2 vs Layer 3 Addresses

| Feature | Layer 2 | Layer 3 |
|---|---|---|
| Address | MAC address | IP address |
| PDU | Frame | Packet |
| Address type | Physical | Logical |
| Purpose | Local delivery | End-to-end delivery |
| Across routers | Addresses change at each routed hop | Addresses generally remain unchanged |

Ethernet and IP headers store their addresses in a different order.
- Layer 2 (Ethernet): Destination → Source.
- Layer 3 (IP): Source → Destination.

![Illustration of the Layer 2 (MAC) and Layer 3 (IP) address field order within an Ethernet frame.](../Images/03-Layer-2-and-Layer-3-Address-Order.png.png)

### Communication Across Different Networks

When a packet travels across multiple networks, each router removes the incoming frame and encapsulates the packet into a new frame appropriate for the outgoing link.

The Layer 2 addresses change at each routed hop, while the source and destination IP addresses generally remain unchanged, except when technologies such as NAT are used.

> **Remember:** MAC addresses are used for local delivery, while IP addresses are used for end-to-end delivery.

## 🧠 6.3.4 LAN and WAN Frames

Data Link Layer protocols use different frame formats depending on the network technology, physical medium, topology and media access requirements.

### Common Data Link Layer Protocols

| Protocol | Full Name | Common Use |
|---|---|---|
| Ethernet (802.3) | Ethernet | Wired LANs |
| Wi-Fi (802.11) | Wireless LAN | Wireless LANs |
| PPP | Point-to-Point Protocol | Point-to-point WAN connections |
| HDLC | High-Level Data Link Control | Serial WAN connections |
| Frame Relay | Frame Relay | Legacy WAN connections |

Each protocol defines its own frame structure, addressing requirements and media access rules.

### LAN and WAN Frame Differences

LAN protocols such as Ethernet and Wi-Fi use MAC addresses to identify devices on the local network.

Point-to-point WAN protocols, such as PPP, do not require individual MAC addresses because only two endpoints share the link.

### Frame Encapsulation Across Networks

When a packet travels between networks using different Data Link Layer protocols, routers remove the incoming frame and encapsulate the packet into a new frame suitable for the outgoing network.

**Example:** An IP packet may travel inside an Ethernet frame, then a PPP frame, and finally another Ethernet frame.

![Frame Encapsulation Across Networks](../Images/03-Frame-Encapsulation-Across-Networks.png)

> **Remember:** The frame format may change as a packet travels across different networks, but its source and destination IP addresses generally remain unchanged.

## 📌 Key Concepts to Remember

- **Frame:** The Protocol Data Unit (PDU) of the Data Link Layer.
- **Frame Structure:** Header, Data (Payload) and Trailer.
- **CRC:** A mathematical calculation used to detect transmission errors.
- **FCS:** A field that stores the calculated CRC value.
- **Layer 2 Addresses:** Used for local delivery between network devices.
- **Layer 3 Addresses:** Used for end-to-end delivery across networks.
- **Re-encapsulation:** Routers remove incoming frames and create new frames for outgoing links.
- **Frame Formats:** Different Data Link Layer protocols use different frame structures.

## 🔐 Security Relevance

Understanding frame structure and Layer 2 addressing helps identify vulnerabilities and attacks at the Data Link Layer.

- **MAC Spoofing:** Attackers modify their MAC address to impersonate another network device.
- **Frame Manipulation:** Attackers modify or create frames to interfere with network communication.
- **Traffic Interception:** Unprotected network traffic may be captured and analysed by unauthorised devices.
- **Error Detection:** CRC and FCS help detect corrupted frames but do not protect against intentional modification.

> **NOTE:** Error detection is not a security mechanism. A valid FCS does not guarantee that a frame is authentic, secure or trustworthy.