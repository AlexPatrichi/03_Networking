# 🌐 7.1 Ethernet Frames

**Cisco Networking Academy | Solent University**

**Course:** CCNA: Introduction to Networks  
**Module:** 07 - Ethernet Switching  
**Focus Area:** Ethernet Encapsulation, Data Link Sublayers, MAC Sublayer and Ethernet Frame Structure

## 🎯 Objective

Understand how Ethernet encapsulates data for transmission, explore the responsibilities of the LLC and MAC sublayers, and identify the structure and purpose of Ethernet frame fields.

## 🧠 7.1.1 Ethernet Encapsulation

**Ethernet** is one of the most widely used networking technologies in wired LANs.

Ethernet supports speeds from 10 Mbps to 100 Gbps and beyond.

Ethernet operates at two layers of the OSI model:

- **Layer 1 – Physical Layer:** Defines transmission methods, signalling, network media and physical connections.
- **Layer 2 – Data Link Layer:** Defines frame structure, MAC addressing, media access and error detection.

Ethernet is standardised by the **IEEE 802.3** family of standards, supporting different transmission speeds and network media, including copper and fibre-optic cables.

### Ethernet Encapsulation

Ethernet encapsulates a Layer 3 packet by adding an Ethernet header and trailer, creating an Ethernet frame for transmission across the network.

> **Remember:** Ethernet is defined by Physical Layer and the Data Link Layer protocols.

## 🧠 7.1.2 Data Link Sublayers

The IEEE 802 LAN/MAN protocols, including Ethernet, divide the Data Link Layer into two sublayers:

- **Logical Link Control (LLC)**
- **Media Access Control (MAC)**

### Logical Link Control (LLC) - IEEE 802.2

The LLC sublayer provides communication between the Data Link Layer and the Network Layer.

Its main responsibility is to identify which Network Layer protocol is being used, such as IPv4 or IPv6, allowing different protocols to use the same network medium.

### Media Access Control (MAC) - IEEE 802.3, 802.11, 802.15

The MAC sublayer is responsible for data encapsulation and controlling access to the network medium.

It handles Ethernet frame structure, MAC addressing and error detection.

![LLC and MAC sublayers and their relationship with IEEE 802 networking standards](../Images/01-Data-Link-Sublayers-IEEE-Standards.png)

### LLC vs MAC

| Feature | LLC | MAC |
|---|---|---|
| Full Name | Logical Link Control | Media Access Control |
| Communication | Upper layers | Physical Layer |
| Main Responsibility | Protocol identification | Data encapsulation and media access |
| Standard | IEEE 802.2 (historically) | IEEE 802.3 (Ethernet) |

> **Remember:** LLC communicates with the upper layers, while MAC prepares frames and manages access to the network medium.

## 🧠 7.1.3 MAC Sublayer

The **MAC (Media Access Control) sublayer** is the lower sublayer of the Data Link Layer and is responsible for two main functions:

- **Data Encapsulation**
- **Media Access Control**

### Data Encapsulation

The MAC sublayer prepares data for transmission by performing three main functions:

| Function | Description |
|---|---|
| Ethernet Framing | Encapsulates the Layer 3 packet into an Ethernet frame. |
| Ethernet Addressing | Adds source and destination MAC addresses to identify devices on the local network. |
| Ethernet Error Detection | Uses the Frame Check Sequence (FCS) to detect errors during transmission. |

### Media Access Control

The MAC sublayer manages how devices access the network medium and works with the Physical Layer to transmit and receive frames.

- **Traditional Ethernet:** Uses half-duplex communication and CSMA/CD to manage access to a shared medium.
- **Modern Switched Ethernet:** Typically uses full-duplex communication, eliminating collisions and the need for CSMA/CD.

![MAC sublayer responsibilities](../Images/01-MAC-Sublayer-Responsibilities.png)

> **Remember:** The MAC sublayer prepares the frame, provides physical addressing and error detection, and manages access to the network medium.

## 🧠 7.1.4 Ethernet Frame Fields

An Ethernet frame contains several fields that provide addressing, protocol identification, data encapsulation and error detection.

### Ethernet Frame Size

The minimum Ethernet frame size is **64 bytes** and the expected maximum is **1518 bytes**.

- **Runt Frames**: Frames smaller than 64 bytes, which may result from collisions or transmission errors.
- **Giant Frames**: Frames larger than the maximum frame size supported by the receiving device.

⚡Frames outside the supported size limits are discarded by the receiving device.

If the payload is smaller than **46 bytes**, Ethernet automatically adds extra filler bytes (padding) to reach the minimum required frame size.

![Padding Example](../Images/01-Padding-Example.png)

The minimum frame size was originally required to ensure reliable collision detection in half-duplex Ethernet networks using CSMA/CD. Modern full-duplex Ethernet retains this requirement.

Ethernet frames can exceed **1518 bytes** when supported by the network equipment:

- **Baby Giant Frames:** Frames slightly larger than the standard maximum.
- **Jumbo Frames:** Significantly larger Ethernet frames, typically supporting a payload of around 9000 bytes.

Support for larger frames depends on the capabilities and configuration of switches and NICs.

### Ethernet Frame Structure

| Field | Size | Purpose |
|---|---|---|
| Preamble | 7 bytes | Synchronises the receiving device with the incoming transmission. |
| Start Frame Delimiter (SFD) | 1 byte | Indicates the beginning of the Ethernet frame. |
| Destination MAC Address | 6 bytes | Identifies the intended receiving network interface. |
| Source MAC Address | 6 bytes | Identifies the sending network interface. |
| Type/Length | 2 bytes | Identifies the encapsulated protocol or indicates the payload length. |
| Data and Padding | 46–1500 bytes | Contains the encapsulated data and padding when required. |
| Frame Check Sequence (FCS) | 4 bytes | Detects errors using a CRC calculation. |

⚡The Preamble and Start Frame Delimiter are not included when calculating the Ethernet frame size.

![Illustration of Ethernet frame fields, their order, sizes and structure.](../Images/01-Ethernet-Frame-Structure.png)

> **Remember:** A standard untagged Ethernet frame is between 64 and 1518 bytes, excluding the Preamble and SFD.

## 📌 Key Concepts to Remember

- Ethernet operates at the Physical Layer (Layer 1) and Data Link Layer (Layer 2).
- Ethernet is primarily standardised by IEEE 802.3.
- The Data Link Layer is divided into two sublayers: LLC and MAC.
- LLC provides communication with the upper layers and supports protocol identification.
- MAC is responsible for data encapsulation and media access control.
- Traditional half-duplex Ethernet uses CSMA/CD, while modern full-duplex Ethernet eliminates collisions.
- A standard untagged Ethernet frame is between **64 and 1518 bytes**.
- Padding is added when the payload is smaller than 46 bytes.
- The Preamble and SFD are not included in the Ethernet frame size.
- The FCS uses CRC to detect transmission errors.
- Baby Giant and Jumbo frames require support from the network equipment.

## 🔐 Security Relevance

Understanding Ethernet frame structure and MAC addressing is essential for identifying and preventing Layer 2 attacks.

| Security Threat | Description |
|---|---|
| MAC Spoofing | An attacker changes their MAC address to impersonate another network device. |
| MAC Flooding | An attacker floods a switch with frames containing numerous source MAC addresses to overwhelm its MAC address table. |
| Frame Manipulation | An attacker modifies or crafts Ethernet frames for malicious purposes. |
| Network Sniffing | An attacker captures Ethernet frames to inspect network traffic and potentially obtain sensitive information. |

⚡ Although the FCS detects transmission errors, it does not provide encryption, authentication or protection against intentional frame manipulation.

Security mechanisms such as port security, network segmentation and encryption help reduce these risks.

