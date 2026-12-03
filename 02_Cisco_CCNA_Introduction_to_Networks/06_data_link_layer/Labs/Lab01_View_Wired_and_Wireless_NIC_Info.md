# Lab: View Wired and Wireless NIC Information

**Cisco Networking Academy | Solent University**

**Course:** CCNA: Introduction to Networks  
**Platform:** Microsoft Windows  
**Focus Area:** Network Interface Cards (NICs), Ethernet, Wi-Fi & Network Troubleshooting

## 🎯 Objective

Identify and examine the wired and wireless network interface cards (NICs) available on a Windows PC.

Explore network adapter configurations, connection properties and security settings, and investigate how enabling and disabling network adapters affects network connectivity.

## 🧪 Lab Implementation

### Part 1: Identify and Work with PC NICs

Identify the NIC types in the PC that you are using. Explore different ways to extract
information about these NICs and how to activate and deactivate them.

#### Step 1: Identify Available Network Adapters

Opened the Control Panel and navigated to:

**Network and Internet → Network and Sharing Centre → Change adapter settings**

Examined the available network adapters and their current connection status.

| Network Adapter | Type | Status |
|---|---|---|
| Intel Wireless-AC 9560 | Wireless | Connected |
| Realtek Gaming GbE | Wired Ethernet | Network cable unplugged |
| Bluetooth Network Connection | Wireless PAN | Not connected |

![Identify Available Network Adapters](../Images/Lab01-Identify-Available-Network-Adapters.png)

**Observation:** The PC has both wired and wireless network interface cards. The Wi-Fi adapter is currently providing Internet connectivity, while the Ethernet adapter is enabled but physically disconnected.

#### Step 2: Examine the Wireless NIC

Right-clicked the Wi-Fi adapter and selected **Status** to examine the wireless connection properties, including connection speed, duration and signal quality.

Opened **Network Connection Details** to identify the following information:

- Physical address (MAC address)
- IPv4 and IPv6 addresses
- Subnet mask
- Default gateway
- DHCP server
- DNS servers

Opened Windows Command Prompt and executed `ipconfig /all` to compare the network configuration displayed in the graphical interface with the command-line output.

Accessed **Wireless Properties → Security** to examine the security and encryption settings of the wireless connection.

![Wireless NIC Connection Status](../Images/Lab01-Wireless-Nic-Status.png)

**Observation:** Windows provides both graphical and command-line tools to examine network adapter information and troubleshoot connectivity.

> **Note:** Personal network identifiers and security credentials have been omitted from this documentation for privacy and security reasons.

#### Step 3: Examine the Wired NIC

The PC can establish a wired connection to the local network by connecting its Ethernet NIC to one of the router's LAN ports using a straight-through Ethernet cable.

To examine the wired connection, navigate to **Network Connections → Ethernet → Status**.

The **Network Connection Details** window provides information about the Ethernet adapter, including its MAC address, IP addresses, subnet mask, default gateway, DHCP server and DNS servers.

The same information can be accessed through Windows Command Prompt using `ipconfig /all`.

**Observation:** The wired and wireless NICs have their own MAC addresses and can be assigned separate IP addresses, even when connected to the same local network.

### Part 2: Identify and Use the System Tray Network Icons

Explore how Windows displays network connectivity status and provides access to network settings.

#### Step 1: Examine the Network Icon

Accessed the network icon in the Windows system tray to view the current wireless connection and available Wi-Fi networks.

Disabled and re-enabled the wireless NIC through the Network Connections window.

**Observation:** Disabling the wireless NIC prevents the PC from detecting and connecting to wireless networks. Re-enabling the adapter restores wireless functionality.

#### Step 2: Identify and Troubleshoot Network Connectivity Issues

Examined how Windows indicates different network connection states through the system tray:

- **Wi-Fi icon:** Connected to a wireless network.
- **Ethernet icon:** Connected to a wired network.
- **Globe icon:** No Internet connectivity.

Windows provides built-in network troubleshooting tools to help identify and resolve connectivity issues.

**Observation:** Checking the network adapter status is one of the first steps when troubleshooting network connectivity.

## 🧰 Tools Used

- Microsoft Windows
- Network and Sharing Centre
- Network Connections (`ncpa.cpl`)
- Windows Command Prompt (`ipconfig /all`)
- Windows Network Troubleshooter

## 🔐 Security Relevance

- Identifying network adapters helps detect unexpected network interfaces.
- Disabling unused network adapters can reduce unnecessary network exposure.
- Examining wireless security settings helps verify the authentication and encryption methods used.
- Network identifiers and security credentials should be protected when sharing technical documentation.

## 📌 Lessons Learned

- Identified wired and wireless network adapters and their connection status.
- Examined network configurations using graphical and command-line tools.
- Understood that each NIC has its own MAC address and can be assigned a separate IP address.
- Recognised how enabling and disabling network adapters affects connectivity.

## 💭 Reflection

**Why would you activate more than one NIC on a PC?**

Multiple NICs allow a PC to connect to different networks simultaneously, provide alternative network connections and support network redundancy.