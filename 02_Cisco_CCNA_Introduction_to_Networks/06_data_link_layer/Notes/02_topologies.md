# 🌐 6.2 Topologies

**Cisco Networking Academy | Solent University**

**Course:** CCNA: Introduction to Networks  
**Module:** 06 - Data Link Layer
**Focus Area:** Physical and Logical Topologies, WAN and LAN Topologies, Duplex Communication, Media Access Control Methods, CSMA/CD and CSMA/CA

## 🎯 Objective

Understand how network devices are physically and logically connected, explore different WAN and LAN topologies, and understand how devices communicate and access shared or dedicated network media.

## 🧠 6.2.1 Physical and Logical Topologies

A **network topology** describes how network devices are connected and how data flows between them.

There are two types of network topology:

- **Physical Topology:** Describes how network devices are physically connected.
- **Logical Topology:** Describes how data flows between network devices, regardless of their physical connections.

### Physical Topology

The physical topology represents the actual layout of a network, including network devices, cables and wireless connections.

It answers the question: **How are the devices connected?**

### Logical Topology

The logical topology represents how devices communicate and how data travels through the network.

It answers the question: **How does data flow between the devices?**

![Physical vs Logical Network Topology](../Images/02-Physical-vs-Logical-Topology.png)

> **Remember:** Physical topology describes how a network is connected, while logical topology describes how communication takes place.

## 🧠 6.2.2 WAN Topologies

A **Wide Area Network (WAN)** connects networks across large geographical areas, allowing communication between different locations, such as company headquarters, branch offices and data centres.

There are three common physical WAN topologies:

- **Point-to-Point**
- **Hub-and-Spoke**
- **Mesh**

> NOTE: Point-to-Point, Hub-and-Spoke and Mesh are common WAN topologies but are not exclusive to WANs. Network topologies describe the arrangement of network connections, regardless of geographical size. Similar arrangements can also be found in LANs.

### Point-to-Point Topology

A **Point-to-Point topology** provides a direct communication link between two locations.

It is the simplest WAN topology, as only two endpoints are connected through a physical or logical link.

**Example:** A company headquarters connected to a branch office through a leased line.

![Point-to-Point Topology](../Images/02-Point-to-Point-Topology.png)

### Hub-and-Spoke Topology

A **Hub-and-Spoke topology** connects multiple remote locations (spokes) to a central location (hub).

Communication between branch offices typically passes through the central hub.

**Example:** A company with multiple branch offices connected to its headquarters.

⚡The main disadvantage is that the central hub can become a single point of failure.
⚡Hub-and-Spoke topology looks very similar to a **star topology**.

![BlueHub and Spoke Network Diagram](../Images/02-BlueHub-and-Spoke-Topology.png)

### Mesh Topology

A **Mesh topology** connects locations through multiple communication links, providing alternative paths for data transmission.

There are two types of mesh topology:

- **Full Mesh:** Every location has a direct connection to every other location.
![Full Mesh Network Diagram](../Images/02-Full-Mesh-Network-Diagram.png)

- **Partial Mesh:** Only selected locations have direct connections to multiple other locations.
![Partial Mesh Network Diagram](../Images/02-Partial-Mesh-Network-Diagram.png)

Mesh topologies provide greater redundancy and reliability but require more connections, increasing cost and complexity.

> **Remember:** Point-to-Point connects two locations, Hub-and-Spoke connects multiple locations through a central hub, and Mesh provides multiple communication paths.

## 🧠 6.2.3 LAN Topologies

A **LAN topology** describes how network devices are connected within a Local Area Network.

### Common Physical LAN Topologies

| Topology | Description | Main Disadvantage |
|---|---|---|
| Star | All devices connect to a central device, typically a switch. | Central device failure affects connected devices. |
| Extended Star | Multiple star networks are interconnected through switches. | Failure of a central switch can affect multiple network segments. |
| Bus | All devices share a single backbone cable. | Backbone failure affects the entire network. |
| Ring | Each device connects to two neighbouring devices, forming a closed loop. | A single link failure can disrupt a basic ring network. |

Modern Ethernet LANs typically use **Star** or **Extended Star** topologies because they are scalable, reliable and easy to troubleshoot, while Bus and Ring topologies are primarily associated with legacy networking technologies.

## 🧠 6.2.4 Half and Full Duplex Communication

**Duplex communication** describes how data can be transmitted and received between two network devices.

### Half-Duplex Communication

Devices can transmit and receive data, but **not simultaneously**. Only one device can successfully transmit at a time on the shared medium.

**Examples:** 
Walkie-talkies, traditional hub-based Ethernet and typical Wi-Fi communication on a shared channel.

### Full-Duplex Communication

Devices can transmit and receive data **simultaneously**, allowing communication in both directions at the same time.

**Examples:** 
Telephone conversations and modern switched Ethernet connections.

> **Remember:** Half-duplex allows devices to take turns transmitting, while full-duplex allows devices to transmit and receive at the same time.

## 🧠 6.2.5 Access Control Methods

Ethernet LANs and WLANs are examples of **multiaccess networks**.

A **multiaccess network** is a network that can have two or more end devices attempting to access the network simultaneously.

**Media Access Control methods** determine how and when devices can transmit data over a shared network medium.

There are two main methods for shared media:

1. **Contention-Based Access**

Devices operating in half-duplex mode on a shared medium compete for access to the network medium. They check whether the medium is available before transmitting.

- **CSMA/CD:** Used in traditional half-duplex Ethernet networks.
- **CSMA/CA:** Used in wireless networks (Wi-Fi).

2. **Controlled Access**

Devices take organised turns transmitting data. Only the device with permission can transmit.

**Example:** Token Ring, where only the device holding a special frame called a token is allowed to transmit.

> **NOTE:** Modern switched Ethernet networks typically operate in full-duplex mode and do not require contention-based access methods such as CSMA/CD.

## 🧠 6.2.6 Contention-Based Access - CSMA/CD

**Carrier Sense Multiple Access with Collision Detection (CSMA/CD)** is an access control method used in traditional half-duplex Ethernet networks.

Its purpose is to detect and handle collisions when multiple devices attempt to transmit simultaneously.

### How CSMA/CD Works

1. A device listens to the network medium.
2. If the medium is busy, the device waits.
3. If the medium is available, the device starts transmitting.
4. If a collision occurs, the transmitting devices detect it, send a jam signal and stop transmitting.
5. The data sent by both devices will be corrupted and will need to be resent.
6. Each device waits for a random period before attempting to transmit again.

**Practical Example:** Imagine two people starting to speak at the same time. Both notice the interruption, stop speaking and wait before trying again.

## 🧠 6.2.7 Contention-Based Access - CSMA/CA

**Carrier Sense Multiple Access with Collision Avoidance (CSMA/CA)** is an access control method used in wireless networks (Wi-Fi).

Unlike traditional Ethernet, in wireless environments it may not be possible for a device to detect a collision. Therefore, they attempt to avoid collisions before transmitting.

### How CSMA/CA Works

1. A device listens to the wireless channel.
2. If the channel is busy, the device waits.
3. Each device that transmits includes the time duration that it needs for the transmission.
4. When permitted, the device transmits the frame.
5. For normal unicast data frames, the receiving device sends an acknowledgement (ACK) to confirm successful reception.

If the expected acknowledgement is not received, the sending device can attempt to transmit again.

**Practical Example:** Imagine a group conversation where people listen and wait before speaking to reduce the chance of interrupting each other.


> **Remember:**
>
> - **CSMA/CD:** Detect → Stop → Wait → Retry.
> - **CSMA/CA:** Listen → Wait → Transmit → Acknowledge.
>
> CSMA/CD deals with collisions after they occur, while CSMA/CA attempts to prevent them before they occur. Neither method guarantees that collisions will never happen.

## 📌 Key Concepts to Remember

- **Physical Topology:** Describes how network devices are physically connected.
- **Logical Topology:** Describes how data flows between network devices.
- **WAN Topologies:** Point-to-Point, Hub-and-Spoke and Mesh.
- **LAN Topologies:** Star, Extended Star, Bus and Ring.
- **Half-Duplex:** Devices transmit and receive, but not simultaneously.
- **Full-Duplex:** Devices transmit and receive simultaneously.
- **Contention-Based Access:** Devices compete for access to a shared medium.
- **Controlled Access:** Devices take organised turns transmitting.
- **CSMA/CD:** Detects and handles collisions in traditional half-duplex Ethernet.
- **CSMA/CA:** Attempts to avoid collisions in wireless networks.

## 🔐 Security Relevance

Understanding network topologies and media access control methods helps identify network vulnerabilities and improve network availability.

- **Single Point of Failure:** Central devices in Star and Hub-and-Spoke topologies can become critical targets or points of failure.
- **Redundancy:** Mesh topologies provide alternative communication paths, improving network resilience.
- **Shared Media:** Shared network media can increase exposure to traffic interception and intentional disruption.
- **Wireless Security:** Wireless networks are vulnerable to eavesdropping, interference and jamming.
- **Denial-of-Service (DoS):** Attackers may disrupt network availability by overwhelming network devices or shared communication channels.

> **NOTE:** CSMA/CD and CSMA/CA manage media access and collisions. They are not security mechanisms and do not provide encryption or authentication.
