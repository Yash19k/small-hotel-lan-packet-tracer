# SMALL HOTEL MANAGEMENT NETWORK USING CISCO PACKET TRACER

[![Packet Tracer 9.0.1](https://img.shields.io/badge/Cisco_Packet_Tracer-9.0.1-005073?logo=cisco&logoColor=white)](https://www.netacad.com/courses/packet-tracer)
[![Network Topology](https://img.shields.io/badge/Topology-Extended_Star-10B981)](#-network-topology)
[![IP Addressing](https://img.shields.io/badge/Subnet-192.168.1.0%2F24-3B82F6)](#-ip-addressing-summary)
[![Status](https://img.shields.io/badge/Verification-100%25_Passed-brightgreen)](#-testing-and-verification-summary)


> **Course:** Computer Networks & Communications (CS-304) &nbsp;|&nbsp; **Author:** Yash Vijay Kshatriya (Batch C5)

<p align="center">
  <img src="assets/network-topology.png" alt="Small Hotel LAN topology in Cisco Packet Tracer" width="900">
</p>
---

## 📌 Project Overview

This repository contains the complete, working implementation of a **Small Hotel Management Local Area Network (LAN)** designed and simulated in **Cisco Packet Tracer 9.0.1**.

The project resolves inter-departmental data isolation in a hotel environment by interconnecting four core departments—**Reception**, **Hotel Administration**, **Restaurant**, and **Guest Services**—over a centralized, high-performance LAN. In addition to peer-to-peer departmental communication, a dedicated **Centralized FTP Server** enables real-time document sharing for guest records, reservation logs, restaurant menus, and daily revenue reports.

The project strictly follows academic and practical networking constraints:
- **Extended Star Topology** (1 Central Switch + 4 Departmental Switches + 1 Router).
- **100% Static IPv4 Addressing** on `192.168.1.0/24` (No DHCP).
- **Dedicated Centralized FTP Service** with departmental user accounts and pre-loaded files.
- **Flat Single Broadcast Domain** (No VLANs, No DNS, No external complex services).


---

## 📂 Repository Structure

| Path | Description |
| :--- | :--- |
| [`packet-tracer/Small_Hotel_Management_System.pkt`](packet-tracer/Small_Hotel_Management_System.pkt) | **Main deliverable:** the working Cisco Packet Tracer 9.0.1 project file. |
| [`configs/router-config.txt`](configs/router-config.txt) | Copy-paste ready Cisco IOS commands for `HOTEL-ROUTER` (Cisco 2911). |
| [`configs/switch-config.txt`](configs/switch-config.txt) | Copy-paste ready Cisco IOS commands for all five Catalyst 2960 switches. |
| [`docs/PROJECT_DOCUMENTATION.md`](docs/PROJECT_DOCUMENTATION.md) | Full technical report: problem, design, devices, configuration, security, future scope. |
| [`docs/IP_ADDRESSING_PLAN.md`](docs/IP_ADDRESSING_PLAN.md) | IPv4 subnet plan, CIDR calculations and address allocation table. |
| [`docs/FTP_CONFIGURATION.md`](docs/FTP_CONFIGURATION.md) | FTP server accounts, permission matrix, hosted files and demo steps. |
| [`docs/TEST_REPORT.md`](docs/TEST_REPORT.md) | Verification report covering all 10 test cases. |
| [`presentation/Small_Hotel_Management_Network_Presentation_15_slides.pptx`](presentation/Small_Hotel_Management_Network_Presentation_15_slides.pptx) | Detailed 15-slide presentation. |
| [`presentation/Small_Hotel_Management_LAN_9_slides.pptx`](presentation/Small_Hotel_Management_LAN_9_slides.pptx) | Short 9-slide presentation. |
| [`presentation/PRESENTATION_GUIDE.md`](presentation/PRESENTATION_GUIDE.md) | Slide-by-slide speaker notes and expected questions. |
| [`assets/`](assets/) | Topology diagram and CLI / ping / FTP evidence screenshots. |

> **Note:** All passwords in this project (`cisco123`, `recep123`, `admin123`, ...) are lab-only credentials for the Packet Tracer simulation.

---

## 🖼️ Presentation Preview

| | | |
| :---: | :---: | :---: |
| ![Slide 1](presentation/slides/slide-01.jpg) | ![Slide 2](presentation/slides/slide-02.jpg) | ![Slide 3](presentation/slides/slide-03.jpg) |
| ![Slide 4](presentation/slides/slide-04.jpg) | ![Slide 5](presentation/slides/slide-05.jpg) | ![Slide 6](presentation/slides/slide-06.jpg) |

<details>
<summary>Show all 15 slides</summary>

![Slide 1](presentation/slides/slide-01.jpg)

![Slide 2](presentation/slides/slide-02.jpg)

![Slide 3](presentation/slides/slide-03.jpg)

![Slide 4](presentation/slides/slide-04.jpg)

![Slide 5](presentation/slides/slide-05.jpg)

![Slide 6](presentation/slides/slide-06.jpg)

![Slide 7](presentation/slides/slide-07.jpg)

![Slide 8](presentation/slides/slide-08.jpg)

![Slide 9](presentation/slides/slide-09.jpg)

![Slide 10](presentation/slides/slide-10.jpg)

![Slide 11](presentation/slides/slide-11.jpg)

![Slide 12](presentation/slides/slide-12.jpg)

![Slide 13](presentation/slides/slide-13.jpg)

![Slide 14](presentation/slides/slide-14.jpg)

![Slide 15](presentation/slides/slide-15.jpg)

</details>

## 🌐 Network Topology

The network follows an **Extended Star Topology**. The central distribution switch connects the router, the central server, and the four departmental switches:

```
                            +--------------------+
                            |    HOTEL-ROUTER    |
                            |    (Cisco 2911)    |
                            |   192.168.1.1/24   |
                            +---------+----------+
                                      | GigabitEthernet0/0
                                      | (Copper Straight-Through)
                                      | GigabitEthernet0/1
                            +---------+----------+
                            |   HOTEL-MAIN-SW    |
                            | (Catalyst 2960-24) |
                            +----+----+----+---+-+
                                 |    |    |   |  FastEthernet0/10
                                 |    |    |   +-----------------------+
                                 |    |    |                           |
            +--------------------+    |    +--------------------+      |
            |                         |                         |      v
            v                         v                         v   +--------------------+
   +-----------------+       +-----------------+       +-----------------+   |  HOTEL-FTP-SERVER  |
   |  RECEPTION-SW   |       |    ADMIN-SW     |       |  RESTAURANT-SW  |   | (Central Document) |
   | (Catalyst 2960) |       | (Catalyst 2960) |       | (Catalyst 2960) |   |    192.168.1.10    |
   +---+---------+---+       +---+---------+---+       +---+---------+---+   +--------------------+
       |         |               |         |               |         |                 |
       |Fa0/1    |Fa0/2          |Fa0/1    |Fa0/2          |Fa0/1    |Fa0/2            |
       v         v               v         v               v         v                 |
   [Rec-PC1] [Rec-PC2]       [Adm-PC1] [Adm-PC2]       [Res-PC1] [Res-PC2]             |
     .101      .102            .103      .104            .105      .106                |
                                                                                       |
                                           Fa0/4 -> G0/1                               |
                                           +-------------------------------------------+
                                           | (From HOTEL-MAIN-SW)
                                           v
                                  +-----------------+
                                  |GUESTSERVICES-SW |
                                  | (Catalyst 2960) |
                                  +---+---------+---+
                                      |Fa0/1    |Fa0/2
                                      v         v
                                  [Gst-PC1] [Gst-PC2]
                                    .107      .108
```

---

## 📋 IP Addressing Summary

| Device Identifier | Role / Department | Interface | IPv4 Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`HOTEL-ROUTER`** | Central Gateway | `GigabitEthernet0/0` | `192.168.1.1` | `255.255.255.0` | *N/A* |
| **`HOTEL-MAIN-SW`** | Central Core Switch | `Vlan1` (Mgmt) | `192.168.1.2` | `255.255.255.0` | `192.168.1.1` |
| **`RECEPTION-SW`** | Reception Switch | `Vlan1` (Mgmt) | `192.168.1.3` | `255.255.255.0` | `192.168.1.1` |
| **`ADMIN-SW`** | Administration Switch| `Vlan1` (Mgmt) | `192.168.1.4` | `255.255.255.0` | `192.168.1.1` |
| **`RESTAURANT-SW`** | Restaurant Switch | `Vlan1` (Mgmt) | `192.168.1.5` | `255.255.255.0` | `192.168.1.1` |
| **`GUESTSERVICES-SW`**| Guest Services Switch| `Vlan1` (Mgmt) | `192.168.1.6` | `255.255.255.0` | `192.168.1.1` |
| **`HOTEL-FTP-SERVER`**| Central Document Share| `FastEthernet0` | `192.168.1.10` | `255.255.255.0` | `192.168.1.1` |
| **`Reception-PC1`** | Reception Desk 1 | `FastEthernet0` | `192.168.1.101` | `255.255.255.0` | `192.168.1.1` |
| **`Reception-PC2`** | Reception Desk 2 | `FastEthernet0` | `192.168.1.102` | `255.255.255.0` | `192.168.1.1` |
| **`Admin-PC1`** | Hotel Manager Desk | `FastEthernet0` | `192.168.1.103` | `255.255.255.0` | `192.168.1.1` |
| **`Admin-PC2`** | Accounts Office | `FastEthernet0` | `192.168.1.104` | `255.255.255.0` | `192.168.1.1` |
| **`Restaurant-PC1`**| Kitchen Order Desk | `FastEthernet0` | `192.168.1.105` | `255.255.255.0` | `192.168.1.1` |
| **`Restaurant-PC2`**| Dining Billing Counter | `FastEthernet0` | `192.168.1.106` | `255.255.255.0` | `192.168.1.1` |
| **`GuestServices-PC1`**| Concierge Station 1 | `FastEthernet0` | `192.168.1.107` | `255.255.255.0` | `192.168.1.1` |
| **`GuestServices-PC2`**| Housekeeping / Bell Desk| `FastEthernet0` | `192.168.1.108` | `255.255.255.0` | `192.168.1.1` |

---

## 🚀 Quick-Start Demonstration Guide

### How to Open and Run the Project
1. Launch **Cisco Packet Tracer** on your computer.
2. Click **File -> Open** (or press `Ctrl + O`).
3. Browse to and select [`packet-tracer/Small_Hotel_Management_System.pkt`](packet-tracer/Small_Hotel_Management_System.pkt) from this repository (requires Packet Tracer 9.0.1 or later).
4. The workspace will load showing the complete network topology with all 16 devices and green link indicators.
5. If any switch port LEDs appear amber initially, click the **Fast Forward Time** button (or press `Alt + Shift + T`) twice to immediately transition Spanning Tree ports to Forwarding mode (`green`).

### Demonstrating Feature 1 & 2: PC IP Verification
1. Click on **Reception-PC1**.
2. Go to the **Desktop** tab -> Click **Command Prompt**.
3. Type:
   ```cmd
   ipconfig
   ```
4. Verify that IP is `192.168.1.101`, Subnet Mask is `255.255.255.0`, and Gateway is `192.168.1.1`. Notice DHCP is disabled.

### Demonstrating Feature 3 & 5: Inter-Departmental Pings
From the **Reception-PC1** Command Prompt:
```cmd
ping 192.168.1.1       (Ping Router Gateway - Verifies default gateway reachability)
ping 192.168.1.10      (Ping Central FTP Server - Verifies server connection)
ping 192.168.1.103     (Ping Admin-PC1 - Verifies inter-departmental communication)
ping 192.168.1.105     (Ping Restaurant-PC1 - Verifies restaurant connectivity)
```
All pings will succeed with 0% packet loss.

### Demonstrating Feature 4: Centralized FTP File Sharing
1. On **Reception-PC1**, connect to the FTP server:
   ```cmd
   ftp 192.168.1.10
   ```
2. Log in with Username: `reception` and Password: `recep123`.
3. List the hosted documents:
   ```cmd
   dir
   ```
4. Download the current room records:
   ```cmd
   get Hotel_Booking_Records.txt
   quit
   ```
5. On **Admin-PC1**, connect to `ftp 192.168.1.10` using `admin` / `admin123` and download `Daily_Reports.txt` or upload audited revenue files using `put`.


---

## ✅ Verification Evidence

| Router CLI | Ping Test | FTP Transfer |
| :---: | :---: | :---: |
| ![Router CLI](assets/cli_router_evidence.png) | ![Ping test](assets/terminal_ping_evidence.png) | ![FTP transfer](assets/terminal_ftp_evidence.png) |

Full results are in [`docs/TEST_REPORT.md`](docs/TEST_REPORT.md).
---

## 🎓 Viva Questions & Answers

20 common technical questions about this project:

### Q1: What topology is used in this project and why?
**Answer:** The project uses an **Extended Star (Hierarchical Tree) Topology**. Individual departmental access switches connect workstation PCs locally and aggregate traffic back to a central core switch (`HOTEL-MAIN-SW`), which links to the default gateway router and centralized FTP server. This provides fault isolation (a departmental switch failure does not drop other departments), modular scalability, and simplified cable management.

### Q2: Why did you configure static IP addresses instead of using DHCP?
**Answer:** Static addressing was chosen to meet the project's strict requirement for deterministic stability and security. In small critical hospitality environments, static IPs prevent IP lease expirations, prevent rogue DHCP server injection attacks, simplify audit trails in network logs, and guarantee known IP endpoints for servers and management workstations.

### Q3: What is the subnet mask and CIDR notation used?
**Answer:** The subnet mask is `255.255.255.0`, which corresponds to CIDR notation `/24`. This allocates 24 contiguous bits for the Network ID and 8 bits for the Host ID, providing $2^8 = 256$ total IPv4 addresses and 254 usable host addresses (`.1` to `.254`).

### Q4: What is the role of the default gateway (`192.168.1.1`)?
**Answer:** The default gateway is the Layer 3 interface on the router (`GigabitEthernet0/0`). When a PC needs to send a packet to an IP address outside its local subnet (e.g., to the Internet or another remote hotel branch), it forwards the frame to the default gateway's MAC address for routing.

### Q5: What type of Ethernet cable was used to connect PCs to switches and switches to the router?
**Answer:** **Copper Straight-Through Ethernet Cables** (100Base-TX and 1000Base-T). Straight-through cables connect unlike devices (e.g., PC-to-Switch and Switch-to-Router). Modern Cisco Catalyst switches also support Auto-MDIX to automatically detect and correct cable pinouts.

### Q6: How does the FTP server facilitate hotel operations?
**Answer:** FTP (File Transfer Protocol) operates over TCP Port 21 (control) and Port 20 (data). It provides a centralized, secure digital repository where Reception can upload guest arrival notices, Restaurant can publish daily menus, and Administration can audit booking records without physical USB drives or paper slips.

### Q7: Why are there no VLANs in this project?
**Answer:** Per project design instructions, the network is deliberately engineered as a flat Layer 2 network within a single broadcast domain. This keeps the network simple, realistic, easy to understand for basic-to-intermediate networking demonstrations, and minimizes configuration complexity during a viva.

### Q8: What happens at the Layer 2 level when `Reception-PC1` pings `Admin-PC1`?
**Answer:** 
1. `Reception-PC1` checks its subnet mask and determines `192.168.1.103` is on the local subnet.
2. If the MAC address is not in its ARP cache, `Reception-PC1` broadcasts an ARP request (`Who has 192.168.1.103?`).
3. `RECEPTION-SW` floods the broadcast out all ports; `HOTEL-MAIN-SW` receives it and forwards it to `ADMIN-SW`.
4. `Admin-PC1` replies with a unicast ARP reply containing its MAC address.
5. All switches record the MAC addresses in their MAC Address Tables.
6. `Reception-PC1` encapsulates the ICMP Echo Request in an Ethernet frame with `Admin-PC1`'s destination MAC address and transmits it.

### Q9: What is the command to view the MAC address table on a Cisco Catalyst switch?
**Answer:** `show mac address-table`. It displays learned MAC addresses, their corresponding VLANs (VLAN 1 in our network), and the physical egress ports.

### Q10: What is the purpose of Spanning Tree Protocol (STP) on these switches?
**Answer:** STP (IEEE 802.1D / Cisco PVST+) prevents Layer 2 switching loops and broadcast storms. If multiple redundant physical paths are accidentally plugged between switches, STP blocks redundant ports to maintain a loop-free tree topology.

### Q11: What is the purpose of the `no shutdown` command on the router interface?
**Answer:** Cisco router interfaces are administratively disabled (`shutdown`) by default for security. The `no shutdown` command powers on the interface hardware and brings its line protocol to the `up` state.

### Q12: Why did you administratively shut down GigabitEthernet0/1 and 0/2 on the router?
**Answer:** It is a Cisco security best practice to shut down all unused physical ports to prevent unauthorized physical connections by intruders into the router.

### Q13: What is the difference between `enable password` and `enable secret`?
**Answer:** `enable password` stores the privileged EXEC password in plain text or using a weak Type 7 reversible cipher. `enable secret` uses a cryptographic, salted MD5 or SHA-256 hash (Type 5/Type 8) that cannot be reverse-engineered from the configuration file.

### Q14: What is the difference between TCP and UDP, and which one does FTP use?
**Answer:** TCP is a connection-oriented, reliable protocol that uses a three-way handshake, sequence numbers, and acknowledgments. UDP is connectionless and best-effort. FTP uses **TCP** (Port 21 for commands and Port 20 for data) to guarantee that hotel documents are transferred without corruption or missing packets.

### Q15: How does the hotel staff authenticate on the FTP server?
**Answer:** When connecting via `ftp 192.168.1.10`, the client initiates a TCP connection. The server requests credentials via RFC 959 commands `USER` and `PASS`. Users provide departmental logins (`reception`, `admin`, `restaurant`, `guest`, `cisco`) which grant specific Read, Write, Delete, Rename, and List permissions.

### Q16: How do you verify the running configuration of a Cisco device?
**Answer:** Use the command `show running-config` in Privileged EXEC Mode (`Router#` or `Switch#`).

### Q17: How is configuration saved so it survives a power reboot?
**Answer:** By copying the active configuration from volatile RAM to non-volatile NVRAM using:
`copy running-config startup-config` or `write memory`.

### Q18: What is a broadcast domain versus a collision domain?
**Answer:** 
- **Collision Domain:** A physical network segment where packets can collide (every port on a switch is its own collision domain in full duplex).
- **Broadcast Domain:** The group of all devices that receive a Layer 2 broadcast frame. Since this network has no VLANs and all switches are bridged together, the entire LAN is in a single broadcast domain bounded by the router.

### Q19: If an employee types `ping 192.168.1.255`, what happens?
**Answer:** `192.168.1.255` is the directed subnet broadcast address. All active hosts on the `192.168.1.0/24` subnet receive the ICMP echo request and can reply.

### Q20: How would you scale this hotel network if it expanded to 500 guest rooms?
**Answer:**
1. Upgrade the subnet mask to `/22` (`255.255.252.0`) to provide 1022 usable IP addresses.
2. Implement IEEE 802.1Q VLANs to isolate guest traffic from internal hotel administration.
3. Configure DHCP pools on the router or a dedicated server with lease durations for guest rooms.
4. Deploy Access Control Lists (ACLs) to block guest VLANs from accessing administrative servers.

---

---

## 👤 Author

**Yash Vijay Kshatriya** (Batch C5)
Computer Networks & Communications (CS-304) practical project.
