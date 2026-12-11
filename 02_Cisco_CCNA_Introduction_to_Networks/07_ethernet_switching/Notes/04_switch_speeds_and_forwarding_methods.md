# 🌐 7.4 Switch Speeds and Forwarding Methods

**Cisco Networking Academy | Solent University**

**Course:** CCNA: Introduction to Networks  
**Module:** 07 - Ethernet Switching  
**Focus Area:** Frame Forwarding Methods, Memory Buffering, Duplex, Speed Settings and Auto-MDIX

## 🎯 Objective

- Understand the different frame forwarding methods used by Ethernet switches.
- Understand the differences between store-and-forward and cut-through switching.
- Understand how switches use memory buffering to manage network traffic.
- Understand Ethernet speed, duplex settings and auto-negotiation.
- Understand how Auto-MDIX automatically detects and adjusts Ethernet cable connections.

## 🧠 7.4.1 Frame Forwarding Methods on Cisco Switches

Cisco switches use two main methods to forward Ethernet frames:

### Store-and-Forward Switching

The switch receives the entire Ethernet frame and checks it for errors before forwarding it.

![Store-and-Forward Switching Diagram.](../Images/04-Store-and-Forward-Switching.png)

It uses the FCS (Frame Check Sequence) field to perform a CRC (Cyclic Redundancy Check) and detect transmission errors.

☑️ If the frame passes the error check, the switch can forward it through the appropriate port.
❌ If an error is detected, the switch discards the frame.

This method allows switches to support connections operating at different speeds by temporarily storing frames in memory.

Discarding frames with errors reduces the amount of bandwidth consumed by corrupt data.

### Cut-Through Switching

The switch starts forwarding the Ethernet frame before it has been completely received.

![Cut-Through Switching Diagram.](../Images/04-Cut-Through-Switching.png)

Once the switch has read the destination MAC address and determined the outgoing port, it can begin forwarding the frame.

This reduces latency but may allow corrupted frames to be forwarded because the FCS field has not yet been received.

> Latency is the delay experienced when data travels through a network.

⚡ Store-and-forward switching prioritises error checking, while cut-through switching prioritises low latency.

### Real-World Applications

**Store-and-Forward Switching** is commonly used in office, university and enterprise networks, where reliable communication and error detection are more important than achieving the lowest possible latency.

**Cut-Through Switching** is used in specialised high-performance networks, such as data centres and high-frequency trading environments, where even very small delays can affect performance.

The choice of forwarding method depends on the network requirements and the capabilities of the switch.

## 🧠 7.4.2 Cut-Through Switching

There are two variations of cut-through switching:

### Fast-Forward Switching

The switch starts forwarding the Ethernet frame as soon as it has read the destination MAC address and determined the outgoing port.

- Provides the lowest forwarding latency.
- May forward corrupted or incomplete frames.

### Fragment-Free Switching

The switch waits until the first 64 bytes of the Ethernet frame have been received before forwarding it.

Since 64 bytes is the minimum valid Ethernet frame size, this method prevents short collision fragments from being forwarded.

- Provides slightly higher latency than Fast-Forward switching.
- Filters collision fragments but may still forward corrupted frames.

![Frame Forwarding Methods Comparison](../Images/04-Forwarding-Methods-Comparison.png)

⚡ Fast-Forward prioritises low latency, Fragment-Free provides a compromise, and Store-and-Forward prioritises error detection.

## 🧠 7.4.3 Memory Buffering on Switches

Memory buffering is the process of temporarily storing Ethernet frames in the switch's memory until they can be forwarded.

A switch cannot always forward an Ethernet frame immediately. Sometimes, the outgoing port is busy transmitting another frame or operates at a slower speed than the incoming port.

**Practical example:**

Imagine PC A is connected to a switch at 1 Gbps, while PC C is connected at 100 Mbps.
Incoming frames can arrive faster than the outgoing port can transmit them.

![Memory Buffering on Switches.](../Images/04-Memory-Buffering-on-Switches.png)

The switch temporarily stores the excess frames in its buffer and forwards them as the slower port becomes available.

However, memory is limited. If the buffer becomes full, additional incoming frames may be dropped.

There are two main memory buffering methods:

### Port-Based Memory Buffering

Frames are stored in queues associated with individual switch ports.

- Each port has its own dedicated buffer.
- A frame waiting for a busy outgoing port may delay other frames in the same queue.
- A port's buffer may become full even when other ports have available memory.

![Port-Based Memory Buffering.](../Images/04-Port-Based-Memory-Buffering.png)

### Shared Memory Buffering

All switch ports share a common memory pool.

- Memory is dynamically allocated based on demand.
- Busy ports can use more of the available memory.
- Makes more efficient use of the switch's memory.

![Shared Memory Buffering](../Images/04-Shared-Memory-Buffering.png)

⚡ Memory buffering helps manage temporary network congestion and differences in port speeds.

## 🧠 7.4.4 Duplex and Speed Settings

Duplex and speed (bandwidth) settings determine how devices communicate over an Ethernet connection.

⚡ Speed and duplex are two of the most basic settings on a switch port.

### Duplex Settings

There are two duplex modes:

- **Half-Duplex:** Devices can send and receive data, but not at the same time. Collisions can occur, requiring CSMA/CD.
- **Full-Duplex:** Devices can send and receive data simultaneously. Collisions do not occur, so CSMA/CD is not required.

![Duplex Settings Visualisation.](../Images/04-Duplex-Settings.png)

⚡ Modern switched Ethernet networks typically operate in full-duplex mode.

### Speed Settings

Speed determines  how fast data can be transmitted over a network connection.

Common Ethernet speeds include:

- **Ethernet:** 10 Mbps.
- **Fast Ethernet:** 100 Mbps.
- **Gigabit Ethernet:** 1 Gbps.
- **10 Gigabit Ethernet:** 10 Gbps.

### Auto-Negotiation

Auto-negotiation allows two connected devices to automatically agree on the best mutually supported speed and duplex settings.

**Practical Example:**
A PC supports 1 Gbps, but the switch port only supports 100 Mbps. Through auto-negotiation, both devices establish a connection at 100 Mbps.

![Auto-Negotiation](../Images/04-Auto-Negotiation.png)

### Duplex Mismatch

A duplex mismatch occurs when one device operates in full-duplex mode while the other operates in half-duplex mode.

**Practical Example:**
Imagine a switch operating in full-duplex and a PC operating in half-duplex:

- Switch (Full-Duplex): "I can transmit whenever I need to, even while receiving data."
- PC (Half-Duplex): "I need to wait until the connection is free before transmitting."

The problem occurs when the PC is already transmitting and the switch starts transmitting at the same time.

The PC detects a collision, stops transmitting and waits before trying again. Meanwhile, the switch continues transmitting because it operates in full-duplex mode and does not use collision detection.

This can cause collisions, frame errors, frame loss and poor network performance.

⚡ Both ends of an Ethernet connection should use matching speed and duplex settings.

## 🧠 7.4.5 Auto-MDIX

Auto-MDIX (Automatic Medium-Dependent Interface Crossover) allows an Ethernet port to automatically detect and adjust to the cable wiring being used.

Traditionally, connecting Ethernet devices required the correct cable type:

- **Straight-Through Cable:** Used to connect different types of devices, such as a PC to a switch.
- **Crossover Cable:** Used to connect similar types of devices, such as a switch to another switch.

With Auto-MDIX feature enabled, the switch automatically detects the type of cable attached to the port and configures the interfaces accordingly.

**Practical Example:**

Imagine connecting two switches using a straight-through cable instead of a crossover cable.

Without Auto-MDIX, the connection may not work. With Auto-MDIX enabled, the port automatically adjusts to the cable wiring, allowing the switches to communicate.

⚡ Auto-MDIX eliminates the need to manually select between straight-through and crossover Ethernet cables.
⚡ Auto-MDIX is enabled by default on many modern Cisco switches. However, it is good practice to use the correct cable type rather than rely on this feature, as it may be disabled or unsupported.

## 📌 Key Concepts to Remember

- Store-and-Forward switching receives the entire frame and checks it for errors before forwarding.
- Cut-Through switching starts forwarding before the entire frame has been received, reducing latency.
- Fast-Forward switching starts forwarding after reading the destination MAC address and determining the outgoing port.
- Fragment-Free switching waits for the first 64 bytes to avoid forwarding short collision fragments.
- Memory buffering temporarily stores frames until they can be forwarded.
- Port-Based Memory Buffering uses individual port buffers, while Shared Memory Buffering uses a common memory pool.
- Half-Duplex allows communication in one direction at a time.
- Full-Duplex allows simultaneous communication in both directions.
- Auto-Negotiation automatically determines compatible speed and duplex settings.
- A duplex mismatch can cause frame errors, frame loss and poor network performance.
- Auto-MDIX automatically adjusts Ethernet port wiring, allowing either straight-through or crossover cables to be used.

## 🔐 Security Relevance

Understanding switch forwarding methods and port settings helps identify network vulnerabilities and maintain network availability.

- **Corrupted Frames:** Store-and-Forward switching prevents frames with detected transmission errors from being forwarded. However, CRC error checking does not protect against intentional data manipulation.
- **Denial-of-Service (DoS):** Excessive network traffic can exhaust switch memory buffers, causing frame loss and disrupting legitimate communication.
- **Duplex Mismatch:** Incorrect duplex settings can cause network performance problems and disrupt communication.
- **Network Monitoring:** Monitoring CRC errors, collisions and dropped frames can help identify faulty connections, configuration issues or unusual network activity.
- **Physical Security:** Auto-MDIX simplifies device connections but does not prevent unauthorised devices from connecting to the network. Unused switch ports should be disabled.

⚡ Correct switch configuration and network monitoring help maintain network performance, reliability and availability.