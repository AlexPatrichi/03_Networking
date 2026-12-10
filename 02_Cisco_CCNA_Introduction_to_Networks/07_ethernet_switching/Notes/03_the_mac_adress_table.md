# 🌐 7.3 The MAC Address Table

**Cisco Networking Academy | Solent University**

**Course:** CCNA: Introduction to Networks  
**Module:** 07 - Ethernet Switching  
**Focus Area:** MAC Address Tables, Switch Learning, Frame Forwarding and Filtering

## 🎯 Objective

- Understand how Ethernet switches use MAC addresses to forward frames.
- Understand how switches learn MAC addresses and build their MAC address tables.
- Understand how switches decide whether to forward, flood or filter Ethernet frames.

## 🧠 7.3.1 Switch Fundamentals

An Ethernet switch operates at Layer 2 (Data Link Layer) and uses MAC addresses to determine where to forward Ethernet frames.

To do this, the switch maintains a **MAC Address Table**, also known as a **CAM (Content Addressable Memory) Table**.

**Practical Example:**

Imagine we have four PCs (A, B, C and D) connected to a switch that has already learned their MAC addresses and stored them in its MAC address table.

![Switch MAC Address Table](../Images/03-Switch-MAC-Address-Table.png)

⚡ The switch builds its MAC address table automatically as devices communicate on the network.

When the switch receives an Ethernet frame, it checks the source MAC address. If the address is not already in the table, the switch adds it along with the port through which the frame was received.

This allows the switch to know where to forward future frames intended for that device.

Now, imagine PC A wants to send data to PC C.

When the switch receives the Ethernet frame, it checks the destination MAC address (`00:60:2F:00:00:03`) against its MAC address table.

The switch finds that PC C can be reached through port Fa0/3 and forwards the frame only through that port.

Unlike a hub, which repeats incoming signals through all other ports, a switch uses its MAC address table to make forwarding decisions.

⚡ A Layer 2 switch makes forwarding decisions based on MAC addresses, not IP addresses.

## 🧠 7.3.2 Switch Learning and Forwarding

When a switch receives an Ethernet frame, it examines both the source and destination MAC addresses.

- **Source MAC Address = Learning.**
- **Destination MAC Address = Forwarding.**

### Learning (Source MAC Address)

Every incoming Ethernet frame provides an opportunity for the switch to learn new information.

The switch examines the source MAC address of the incoming frame.

- **New MAC Address:** If the address is not in the MAC address table, the switch adds it along with the port through which the frame was received.
- **Existing MAC Address:** If the address is already in the table, the switch refreshes its ageing timer.
- **Different Port:** If the device has moved to another port, the switch updates the port associated with that MAC address.

⚡ If the switch does not receive another frame from that source MAC address within a certain period (typically 5 minutes on Cisco switches), the dynamic entry is removed from the MAC address table.

⚡The ageing timer helps keep the MAC address table up to date and prevents unused entries from occupying memory.

### Forwarding (Destination MAC Address)

The switch checks the destination MAC address against its MAC address table.

- **Known Unicast:** If the destination MAC address is in the table, the switch forwards the frame through the corresponding port.
- **Unknown Unicast:** If the destination MAC address is not in the table, the switch forwards a copy through all other forwarding ports within the same VLAN. This is known as **Flooding**.

**Practical Example:**

Imagine PC A wants to communicate with PC C and already knows its MAC address, but the switch's MAC address table is empty.

1. PC A sends an Ethernet frame to PC C.
2. The switch learns PC A's MAC address and associates it with port Fa0/1.
3. The switch does not know PC C's MAC address, so it **floods** the frame.
4. PC C accepts the frame, while PC B and PC D discard it.
5. When PC C replies, the switch learns its MAC address and associates it with port Fa0/3.
6. The switch already knows PC A's MAC address, so it forwards the reply only through port Fa0/1.

The switch now knows where both devices can be reached and can forward future frames between them without flooding.

⚡ A switch learns from the source MAC address and makes forwarding decisions based on the destination MAC address.

## 🧠 7.3.3 Filtering Frames

**Filtering** is how a switch prevents Ethernet frames from being unnecessarily forwarded through other ports.

Once a switch has learned the destination MAC address, it can filter Ethernet frames and forward them directly through the appropriate port instead of flooding them through all other ports.

**Practical Example:**

Continuing from our previous example, PC A and PC C have already exchanged Ethernet frames, and both MAC addresses are now stored in the switch's MAC address table.

If PC A sends another frame to PC C, the switch refreshes PC A's ageing timer and forwards the frame only through port Fa0/3.

No unnecessary traffic is sent to PC B or PC D.

If the destination MAC address is associated with the same port through which the frame was received, the switch filters the frame without forwarding it.
- This is because communication between the devices is already being handled elsewhere in the network, and there is no need for this switch to participate.

⚡ Frame filtering reduces unnecessary network traffic and improves network efficiency.

## 📌 Key Concepts to Remember

- A Layer 2 switch uses a MAC address table (CAM table) to make forwarding decisions.
- The MAC address table associates MAC addresses with switch ports.
- **Source MAC Address = Learning.**
- **Destination MAC Address = Forwarding.**
- A switch automatically learns new MAC addresses and updates existing entries.
- Dynamic MAC address entries expire if they are not refreshed within the ageing period (typically 300 seconds).
- Known unicast frames are forwarded through the appropriate port.
- Unknown unicast frames are flooded through all other forwarding ports within the same VLAN.
- Multiple MAC addresses can be associated with the same switch port.
- Frame filtering reduces unnecessary network traffic and improves network efficiency.

## 🔐 Security Relevance

Understanding how switches learn MAC addresses is important for identifying and preventing Layer 2 attacks.

- **MAC Address Flooding:** An attacker sends frames with many different source MAC addresses to exhaust the switch's MAC address table. This can cause increased unknown unicast flooding and potentially expose network traffic.
- **MAC Spoofing:** An attacker uses another device's MAC address, potentially misleading the switch and redirecting network traffic.
- **Port Security:** A Cisco switch security feature that can restrict which MAC addresses, or how many MAC addresses, are allowed on a switch port.
- **Network Monitoring:** Monitoring the MAC address table can help identify unexpected devices, unusual MAC address changes and suspicious network activity.

⚡ A MAC address table helps a switch forward traffic efficiently, but it does not verify the identity of a device.