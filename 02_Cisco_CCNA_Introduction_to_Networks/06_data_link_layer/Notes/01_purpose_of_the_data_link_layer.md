# 🌐 6.1 Purpose of the Data Link Layer

**Cisco Networking Academy | Solent University**

**Course:** CCNA: Introduction to Networks  
**Module:** 06 - Data Link Layer  
**Focus Area:** Data Link Layer Functions, Frame Encapsulation, LLC and MAC Sublayers, Media Access and Data Link Standards

## 🎯 Objective

Understand the purpose and functions of the Data Link Layer, how it encapsulates network layer packets into frames, controls access to network media, and uses standardised protocols to enable communication across network links.

## 🧠 6.1.1 The Data Link Layer

The **Data Link Layer (Layer 2)** of the OSI model is responsible for transferring data in the form of frames between devices across a network link, using wired or wireless transmission media.

It provides an interface between the **Network Layer (Layer 3)** and the **Physical Layer (Layer 1)**, preparing network layer data for transmission over the physical network.

It is responsible for **network interface card (NIC)**, and the network interface card communications. 
> NOTE: The upper layer protocols, such as IPv4 and IPv6, are completely unaware of the type of media used to forward the data.

### Main Functions

| Function | Description |
|---|---|
| Frame Encapsulation | Encapsulates network layer packets into frames. |
| Physical Addressing | Uses link-layer addresses, such as MAC addresses in Ethernet networks. |
| Media Access Control | Determines how devices access the network media. |
| Error Detection | Detects errors that may occur during frame transmission. |
| Protocol Identification | Identifies the network layer protocol carried within a frame. |

### Relationship Between OSI Layers

| OSI Layer | Layer Name | PDU | Function |
|---|---|---|---|
| Layer 3 | Network | Packet | Logical addressing and routing |
| Layer 2 | Data Link | Frame | Framing and local link delivery |
| Layer 1 | Physical | Bits | Transmission of bits through network media |

### Data Encapsulation

When data is transmitted, the Data Link Layer receives a packet from the Network Layer and encapsulates it by adding a frame header and, depending on the protocol, a trailer before passing it to the Physical Layer.

The Physical Layer transmits the bits as electrical, optical or wireless signals.

> **NOTE:** The Data Link Layer is responsible for communication across an individual network link, while the Network Layer is responsible for delivering packets across interconnected networks.

## 🧠 6.1.2 IEEE 802 LAN/MAN Data Link Sublayers

The **IEEE 802** standards defines networking technologies used in **Local Area Networks (LANs)** and **Metropolitan Area Networks (MANs)**, including Ethernet and wireless LANs.

IEEE 802 divides the Data Link Layer into two sublayers:

- **Logical Link Control (LLC)** – Handles communication with Network Layer protocols.
- **Media Access Control (MAC)** – Handles framing, addressing and access to the Physical Layer (network media).

### Logical Link Control (LLC)

The **LLC sublayer** provides communication between the Network Layer and the MAC sublayer.

It allows different Network Layer protocols, such as IPv4 and IPv6, to use the same networking technology without needing to understand how the physical media operates.

### Media Access Control (MAC)

The **MAC sublayer** prepares frames for transmission and manages access to the network media.

Its main responsibilities include:

- **Framing:** Encapsulates data into frames.
- **Addressing:** Adds source and destination MAC addresses.
- **Error Detection:** Checks whether a frame has been corrupted.
- **Media Access:** Controls how and when devices can transmit data.

### Practical Example

Imagine a computer sending an IPv4 packet through an Ethernet connection.

1. **Network Layer (Layer 3):** Prepares the IPv4 packet and passes it to the Data Link Layer.
2. **LLC Sublayer:** Communicates with the Network Layer, receives the packet and passes it to the MAC sublayer.
3. **MAC Sublayer:** Receives the data, prepares the Ethernet frame by adding source and destination MAC addresses and error-detection information, and passes it to the Physical Layer.
4. **Physical Layer (Layer 1):** Transmits the frame as bits through the physical network media.

> **Remember:** Think of LLC and MAC as two departments within the Data Link Layer. LLC handles communication with the Network Layer, while MAC prepares the data for transmission and communicates with the Physical Layer.

## 🧠 6.1.3 Providing Access to Media

The **Data Link Layer** provides access to the network media, allowing devices to communicate using different networking technologies, such as Ethernet and Wi-Fi.

A packet travelling from a source device to a destination device may pass through multiple networks, each using different physical media and Data Link Layer protocols.

### Communication Across Multiple Networks

As a packet travels across interconnected networks, each router performs the following operations:

1. Receives a frame from the incoming network.
2. De-encapsulates the frame to extract the IP packet.
3. Examines the destination IP address to determine the next path.
4. Encapsulates the packet into a new frame appropriate for the outgoing network.
5. Forwards the new frame towards the destination.

This process is repeated at each router until the packet reaches its destination network.

### Practical Example

Imagine a laptop connected to a wireless network communicating with a remote server.

| Network Link | Data Link Protocol | Physical Media |
|---|---|---|
| Laptop → Wireless Router | Wi-Fi (IEEE 802.11) | Radio waves |
| Wireless Router → ISP Router | Ethernet (IEEE 802.3) | Copper cable |
| ISP Router → Remote Router | Ethernet (IEEE 802.3) | Fibre-optic cable |
| Remote Router → Server | Ethernet (IEEE 802.3) | Copper cable |

Although the packet travels through different transmission media, the Network Layer does not need to understand how each type of media operates.

> **Remember:** Routers remove the incoming frame and encapsulate the packet into a new frame suitable for the next network link.

## 🧠 6.1.4 Data Link Standards

Data Link Layer standards define how devices organise data into frames, use link-layer addressing and access the network media.

These standards ensure **interoperability**, allowing networking devices from different manufacturers to communicate using common rules.

### Standards Organisations

Several international and national organisations contribute to the development of Data Link Layer standards.

| Organisation | Full Name |
|---|---|
| IEEE | Institute of Electrical and Electronics Engineers |
| ITU | International Telecommunication Union |
| ISO | International Organization for Standardization |
| ANSI | American National Standards Institute |

### Why Are Standards Important?

- Ensure compatibility between devices from different manufacturers.
- Define common rules for framing, addressing and media access.
- Support consistent communication across different networking technologies.
- Allow networks to be expanded without depending on a single manufacturer.

> **Remember:** Standards provide a common set of rules that allow networking devices to communicate regardless of their manufacturer.

## 📌 Key Concepts to Remember

- The Data Link Layer is Layer 2 of the OSI model, and its PDU is the **frame**.
- It provides an interface between the Network Layer and the Physical Layer.
- Its main functions include framing, physical addressing, media access control, error detection and protocol identification.
- The IEEE 802 architectural model divides Layer 2 into two sublayers: **LLC and MAC**.
- LLC handles communication with upper-layer protocols.
- MAC handles frame preparation, addressing and access to the network media.
- Routers de-encapsulate and re-encapsulate packets at each routed hop.
- Upper-layer protocols operate independently of the underlying transmission media.
- Data Link Layer standards ensure interoperability between networking devices.

## 🔐 Security Relevance

Understanding the Data Link Layer is essential for identifying and preventing attacks within local networks.

| Security Threat | Description | Mitigation |
|---|---|---|
| MAC Spoofing | An attacker changes their MAC address to impersonate another device. | Network access control and IEEE 802.1X authentication. |
| MAC Flooding | An attacker overwhelms a switch's MAC address table. | Switch port security. |
| ARP Spoofing | An attacker sends false ARP messages to redirect local IPv4 traffic. | Dynamic ARP Inspection (DAI). |
| Unauthorised Network Access | An unauthorised device connects to a wired or wireless network. | Port-based authentication, disabling unused ports and secure Wi-Fi authentication. |

The Data Link Layer also provides error-detection mechanisms, such as the **Frame Check Sequence (FCS)**, to detect corrupted frames during transmission.

> **NOTE:** Error detection is not a security mechanism against deliberate manipulation. FCS detects transmission errors but does not provide encryption, authentication or cryptographic integrity protection.
