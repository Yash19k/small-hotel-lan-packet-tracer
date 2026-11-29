# SMALL HOTEL MANAGEMENT NETWORK SIMULATION

### A Comprehensive Computer Networks Project Using Cisco Packet Tracer

---

**Project Title:** Design and Implementation of a Small Hotel Management Local Area Network  
**Course Code:** CS-304 / Computer Networks & Communications  
**Simulation Platform:** Cisco Packet Tracer 9.0.1  
**Author:** Yash Vijay Kshatriya (Batch C5)  
**Date of Completion:** November 1, 2026  
**Primary Deliverable File:** `Small_Hotel_Management_System.pkt`  

---

## TABLE OF CONTENTS
1. [Executive Abstract](#1-executive-abstract)
2. [Introduction & Problem Statement](#2-introduction--problem-statement)
3. [Project Objectives & Scope](#3-project-objectives--scope)
4. [Network Design & Topology](#4-network-design--topology)
5. [Hardware & Software Inventory](#5-hardware--software-inventory)
6. [IP Addressing Plan & Subnet Engineering](#6-ip-addressing-plan--subnet-engineering)
7. [Device Configuration Details](#7-device-configuration-details)
8. [Centralized Document Sharing (FTP Architecture)](#8-centralized-document-sharing-ftp-architecture)
9. [Operational Working Scenarios](#9-operational-working-scenarios)
10. [Network Security & Administrative Controls](#10-network-security--administrative-controls)
11. [Testing, Verification & Quality Assurance](#11-testing-verification--quality-assurance)
12. [Future Enhancements](#12-future-enhancements)
13. [Conclusion & References](#13-conclusion--references)

---

## 1. Executive Abstract

In modern hospitality operations, seamless real-time communication between hotel departments is critical for guest satisfaction and operational efficiency. This project delivers a fully functional, simulated Local Area Network (LAN) for a boutique hotel comprising four operational departments: **Reception**, **Hotel Administration**, **Restaurant**, and **Guest Services**. 

Implemented within **Cisco Packet Tracer 9.0.1**, the network utilizes an **Extended Star Topology** centered around a Cisco 2911 Integrated Services Router and five Cisco Catalyst 2960-24TT switches. To ensure complete operational reliability and deterministic device addressing, all eight client workstations and centralized servers are configured with static IPv4 addresses on a unified `192.168.1.0/24` subnet without dependency on dynamic protocols (DHCP/DNS). Centralized document sharing is achieved via an integrated File Transfer Protocol (FTP) server containing dedicated departmental credentials and pre-loaded business documents (`Guest_Information.txt`, `Hotel_Booking_Records.txt`, `Restaurant_Menu.txt`, and `Daily_Reports.txt`). Comprehensive verification confirms 100% inter-departmental reachability and seamless cross-department file exchange.

---

## 2. Introduction & Problem Statement

### 2.1. Background
In typical un-networked or poorly integrated small hotel establishments, business operations are severely constrained by data isolation. Individual departments execute critical daily tasks in silos:
- Front-desk receptionists record guest arrivals, room assignments, and identity documents.
- The administration and accounts team manually reconciles billing records, audits room occupancy, and manages payroll.
- The restaurant and food & beverage (F&B) counter generates meal bills, updates dining menus, and manages kitchen stock.
- The guest services desk coordinates housekeeping, airport transfers, luggage handling, and local concierge bookings.

### 2.2. Problems Identified in Un-Networked Hotels
1. **Disconnected Departmental Computers:** Reception and administration PCs cannot communicate directly, requiring employees to walk between offices or call over intercoms to verify bookings.
2. **Manual and Inefficient Document Transfer:** Critical records are copied onto USB flash drives or printed onto paper slips, increasing vulnerability to data loss, physical damage, and unauthorized tampering.
3. **Information Asymmetry in Food & Beverage:** Restaurant staff lack instant visibility into guest check-in statuses, causing billing disputes when guests request room-charge billing.
4. **Lack of Centralized Storage:** Important documents (room registers, menus, daily turnover reports) reside on disparate hard drives without centralized versioning or backups.
5. **Difficult Management & Troubleshooting:** Independent standalone computers require fragmented, repetitive administration and offer no centralized monitoring point.

### 2.3. The Solution
This project deploys a centralized hotel Local Area Network (LAN) connecting all four departments into an interconnected extended star topology. A dedicated, high-speed centralized FTP server serves as the common repository, enabling authorized hotel employees to upload, update, and retrieve operational documents instantly.

---

## 3. Project Objectives & Scope

### 3.1. Primary Objectives
1. **Departmental Connectivity:** Establish physical and logical connectivity for four hotel departments (Reception, Administration, Restaurant, and Guest Services).
2. **Structured Switching:** Implement an extended star topology where departmental switches aggregate workstation traffic and uplink to a central backbone switch.
3. **Deterministic Static IP Scheme:** Manually configure static IPv4 parameters (IP address, subnet mask, default gateway) on all endpoints without DHCP.
4. **Gateway & Routing Infrastructure:** Deploy and configure a Cisco 2911 router interface (`GigabitEthernet0/0`) as the central default gateway (`192.168.1.1`).
5. **Centralized File Repository:** Configure an FTP server (`192.168.1.10`) with departmental user accounts and sample operational documents to demonstrate real-time document sharing.
6. **Rigorous Verification:** Validate 100% of network links, ICMP echo replies, FTP authentication sessions, and document transfers.

### 3.2. Scope & Design Constraints
- **Simulation Environment:** Cisco Packet Tracer 9.0.1 (native `.pkt` deliverable).
- **Subnet:** Single common subnet `192.168.1.0/24` (Flat Layer 2 broadcast domain).
- **Excluded Technologies (Per Project Constraints):** No DHCP, No 802.1Q VLANs/Trunking, No DNS, No Wireless LANs, and no external third-party software dependencies.

---

## 4. Network Design & Topology

### 4.1. Extended Star Topology Rationale
The network is engineered according to the **Extended Star (Hierarchical Tree) Topology**. A central backbone switch (`HOTEL-MAIN-SW`) sits at the distribution layer, connecting:
- Upward to the default gateway router (`HOTEL-ROUTER`).
- Inward to the centralized shared resource (`HOTEL-FTP-SERVER`).
- Downward to four departmental access switches (`RECEPTION-SW`, `ADMIN-SW`, `RESTAURANT-SW`, `GUESTSERVICES-SW`).

```
                              +------------------------+
                              |      HOTEL-ROUTER      |
                              |   Cisco 2911 ISR       |
                              |   G0/0: 192.168.1.1    |
                              +-----------+------------+
                                          | GigabitEthernet0/0
                                          | Copper Straight-Through
                                          | GigabitEthernet0/1
                              +-----------+------------+       FastEthernet0/10       +------------------------+
                              |     HOTEL-MAIN-SW      +------------------------------+    HOTEL-FTP-SERVER    |
                              | Cisco Catalyst 2960    | Copper Straight-Through Fa0  | Central Document Share |
                              +--+------+-------+---+--+                              | IP: 192.168.1.10       |
                                 |      |       |   |                                 +------------------------+
            Fa0/1 -> G0/1        |      |       |   | Fa0/4 -> G0/1
       +-------------------------+      |       |   +--------------------------+
       |                                |       |                              |
       v                                v       v                              v
+---------------+             +---------------+   +---------------+     +---------------+
| RECEPTION-SW  |             |   ADMIN-SW    |   | RESTAURANT-SW |     |GUESTSERVICES-SW|
| Catalyst 2960 |             | Catalyst 2960 |   | Catalyst 2960 |     | Catalyst 2960 |
+---+-------+---+             +---+-------+---+   +---+-------+---+     +---+-------+---+
    |Fa0/1  |Fa0/2                |Fa0/1  |Fa0/2      |Fa0/1  |Fa0/2        |Fa0/1  |Fa0/2
    v       v                     v       v           v       v             v       v
 [Rec-PC1] [Rec-PC2]           [Adm-PC1] [Adm-PC2] [Res-PC1] [Res-PC2]   [Gst-PC1] [Gst-PC2]
  .101      .102                .103      .104      .105      .106        .107      .108
```

### 4.2. Advantages of This Topology for the Hotel
1. **Fault Isolation:** If a departmental switch or cable fails (e.g., Restaurant), other departments (Reception, Admin, Guest Services) and the FTP server continue operating without interruption.
2. **Simplified Cabling Management:** Workstations connect locally to departmental switches within their respective rooms, requiring only a single uplink cable to reach the central server room.
3. **Ease of Expansion:** Additional workstations (e.g., a third reception terminal) can simply plug into available access ports on the departmental switch without modifying backbone cabling.

---

## 5. Hardware & Software Inventory

The following physical and simulated devices comprise the hotel infrastructure:

| Device Category | Device Name | Hardware Model | Modules / Ports | Physical Location | Function |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Router** | `HOTEL-ROUTER` | Cisco 2911 ISR | 3x 10/100/1000Base-T | Server Room / Rack 1 | LAN Default Gateway (192.168.1.1) |
| **Backbone Switch** | `HOTEL-MAIN-SW` | Cisco Catalyst 2960-24TT | 24x 100Base-TX, 2x 1000Base-T | Server Room / Rack 1 | Aggregation Core |
| **Access Switch** | `RECEPTION-SW` | Cisco Catalyst 2960-24TT | 24x 100Base-TX, 2x 1000Base-T | Reception Desk | Reception PC Aggregator |
| **Access Switch** | `ADMIN-SW` | Cisco Catalyst 2960-24TT | 24x 100Base-TX, 2x 1000Base-T | Administration Office | Admin PC Aggregator |
| **Access Switch** | `RESTAURANT-SW` | Cisco Catalyst 2960-24TT | 24x 100Base-TX, 2x 1000Base-T | Restaurant Billing Counter | Restaurant PC Aggregator |
| **Access Switch** | `GUESTSERVICES-SW` | Cisco Catalyst 2960-24TT | 24x 100Base-TX, 2x 1000Base-T | Concierge / Bell Desk | Guest Services Aggregator |
| **Server** | `HOTEL-FTP-SERVER` | Generic Server-PT | 1x 100Base-TX NIC | Server Room / Rack 1 | FTP Document Repository |
| **Workstation** | `Reception-PC1` | Generic PC-PT | 1x 100Base-TX FastEthernet | Front Desk 1 | Check-in & Guest Registration |
| **Workstation** | `Reception-PC2` | Generic PC-PT | 1x 100Base-TX FastEthernet | Front Desk 2 | Check-out & Room Allocation |
| **Workstation** | `Admin-PC1` | Generic PC-PT | 1x 100Base-TX FastEthernet | Manager Office | Management Audits & Oversight |
| **Workstation** | `Admin-PC2` | Generic PC-PT | 1x 100Base-TX FastEthernet | Accounts Office | Billing, Invoicing & Payroll |
| **Workstation** | `Restaurant-PC1`| Generic PC-PT | 1x 100Base-TX FastEthernet | Kitchen Counter | Kitchen Order Ticket (KOT) Terminal |
| **Workstation** | `Restaurant-PC2`| Generic PC-PT | 1x 100Base-TX FastEthernet | Dining Room Cashier | Point of Sale (PoS) Terminal |
| **Workstation** | `GuestServices-PC1`| Generic PC-PT | 1x 100Base-TX FastEthernet | Concierge Desk | Tour Bookings & Transportation |
| **Workstation** | `GuestServices-PC2`| Generic PC-PT | 1x 100Base-TX FastEthernet | Housekeeping Station | Room Cleaning Status Coordination |

---

## 6. IP Addressing Plan & Subnet Engineering

The hotel uses the private IPv4 network `192.168.1.0/24`. All devices are configured with static IP addresses.

### 6.1. Subnet Parameter Calculations
- **Network ID:** `192.168.1.0`
- **Subnet Mask:** `255.255.255.0` (Binary: `11111111.11111111.11111111.00000000`)
- **Prefix Length:** `/24`
- **Total Addresses:** $2^8 = 256$
- **Usable Host Addresses:** $256 - 2 = 254$ (`192.168.1.1` to `192.168.1.254`)
- **Broadcast Address:** `192.168.1.255`
- **Default Gateway:** `192.168.1.1`

### 6.2. Master Device Addressing Schedule

| Device Identifier | Interface | Assigned IPv4 | Subnet Mask | Default Gateway | Allocation Method |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `HOTEL-ROUTER` | `GigabitEthernet0/0` | `192.168.1.1` | `255.255.255.0` | *N/A (Gateway)* | Static Manual |
| `HOTEL-FTP-SERVER` | `FastEthernet0` | `192.168.1.10` | `255.255.255.0` | `192.168.1.1` | Static Manual |
| `Reception-PC1` | `FastEthernet0` | `192.168.1.101` | `255.255.255.0` | `192.168.1.1` | Static Manual |
| `Reception-PC2` | `FastEthernet0` | `192.168.1.102` | `255.255.255.0` | `192.168.1.1` | Static Manual |
| `Admin-PC1` | `FastEthernet0` | `192.168.1.103` | `255.255.255.0` | `192.168.1.1` | Static Manual |
| `Admin-PC2` | `FastEthernet0` | `192.168.1.104` | `255.255.255.0` | `192.168.1.1` | Static Manual |
| `Restaurant-PC1` | `FastEthernet0` | `192.168.1.105` | `255.255.255.0` | `192.168.1.1` | Static Manual |
| `Restaurant-PC2` | `FastEthernet0` | `192.168.1.106` | `255.255.255.0` | `192.168.1.1` | Static Manual |
| `GuestServices-PC1` | `FastEthernet0` | `192.168.1.107` | `255.255.255.0` | `192.168.1.1` | Static Manual |
| `GuestServices-PC2` | `FastEthernet0` | `192.168.1.108` | `255.255.255.0` | `192.168.1.1` | Static Manual |

---

## 7. Device Configuration Details

### 7.1. Router Configuration Summary
The Cisco 2911 router operates as the default gateway for all endpoints on the LAN:
- **Hostname:** `HOTEL-ROUTER`
- **Active Interface:** `GigabitEthernet0/0` configured with `192.168.1.1 255.255.255.0` and enabled with `no shutdown`.
- **Administrative Security:** Encrypted enable secret password (`cisco123`), console password (`cisco`), and service password encryption active.
- **Unused Interfaces:** `GigabitEthernet0/1` and `GigabitEthernet0/2` are administratively disabled (`shutdown`) to prevent unauthorized physical connections.

### 7.2. Switch Configuration Summary
All five Cisco Catalyst 2960 switches are configured for flat Layer 2 forwarding without VLAN division or 802.1Q tagging:
- Hostnames configured: `HOTEL-MAIN-SW`, `RECEPTION-SW`, `ADMIN-SW`, `RESTAURANT-SW`, `GUESTSERVICES-SW`.
- Descriptive interface labels applied to all connected uplinks and workstation access ports.
- Spanning Tree Protocol (PVST+) runs automatically on Catalyst switches, ensuring loop-free Layer 2 operation.

---

## 8. Centralized Document Sharing (FTP Architecture)

### 8.1. FTP Service Setup
The centralized server (`HOTEL-FTP-SERVER` at `192.168.1.10`) runs an embedded FTP daemon listening on standard TCP Port 21 (control connection) and Port 20 (data connection).

### 8.2. User Accounts & Access Control Matrix
Each hotel department is assigned dedicated credentials:

| Username | Password | Permitted Operations | Primary Usage |
| :--- | :--- | :--- | :--- |
| **`admin`** | `admin123` | Read, Write, Delete, Rename, List | Managerial auditing, report review, document archival |
| **`reception`** | `recep123` | Read, Write, Delete, Rename, List | Uploading guest check-in slips and daily booking records |
| **`restaurant`** | `rest123` | Read, Write, Delete, Rename, List | Uploading menus, kitchen requisitions, food cost sheets |
| **`guest`** | `guest123` | Read, Write, Delete, Rename, List | Downloading guest schedules, menus, tourist information |
| **`cisco`** | `cisco` | Read, Write, Delete, Rename, List | Default network administrator lab verification account |

### 8.3. Pre-loaded Hotel Documents
Four standard business text files are hosted on the FTP server:
1. `Guest_Information.txt` (Guest names, room numbers, check-in dates, contact info).
2. `Hotel_Booking_Records.txt` (Reservation logs and occupancy metrics).
3. `Restaurant_Menu.txt` (Daily dining selections, appetizers, entrees, desserts, prices).
4. `Daily_Reports.txt` (End-of-day revenue audit, department turnovers, reconciliations).

---

## 9. Operational Working Scenarios

### Scenario 1: Reception Employee Joins the Network
When the Reception employee powers on `Reception-PC1`, the network card initializes. Because the PC is configured with static IP `192.168.1.101`, subnet mask `255.255.255.0`, and gateway `192.168.1.1`, the computer does not generate DHCP discovery broadcasts. It immediately resolves the switch port link state and establishes Layer 2 connectivity with `RECEPTION-SW`.

### Scenario 2: Reception Shares Guest Information
1. The front desk receptionist receives a newly arriving guest and opens the text editor to create `Guest_Information.txt`.
2. The receptionist launches the Command Prompt and types:
   ```cmd
   ftp 192.168.1.10
   ```
3. Logs in with username `reception` and password `recep123`.
4. Executes `put Guest_Information.txt`.
5. The file is uploaded to the central server and immediately visible to other authorized departments.

### Scenario 3: Administration Downloads Reports
1. The hotel general manager sitting at `Admin-PC1` (`192.168.1.103`) opens the command prompt.
2. Connects to `ftp 192.168.1.10` and logs in as `admin`.
3. Issues `dir` to inspect the available documents.
4. Executes `get Daily_Reports.txt` and `get Guest_Information.txt`.
5. The documents transfer directly across the core switch to the administrator's computer for auditing.

### Scenario 4: Restaurant Shares Daily Menu
1. The head chef on `Restaurant-PC1` updates `Restaurant_Menu.txt` with today's special dishes.
2. The chef uploads the file via `ftp 192.168.1.10` using credentials `restaurant` / `rest123`.
3. Reception and Guest Services download the updated menu to present to in-house guests.

### Scenario 5: Interdepartmental Connectivity Testing
Workstations across different departments verify direct peer-to-peer connectivity:
- `Reception-PC1` (`192.168.1.101`) pings `Admin-PC1` (`192.168.1.103`) -> 0% packet loss.
- `Admin-PC1` (`192.168.1.103`) pings `Restaurant-PC1` (`192.168.1.105`) -> 0% packet loss.
- `GuestServices-PC1` (`192.168.1.107`) pings `Reception-PC1` (`192.168.1.101`) -> 0% packet loss.

---

## 10. Network Security & Administrative Controls

Although kept straightforward for college academic demonstration, standard enterprise security practices are implemented:
1. **Password Encryption:** The `service password-encryption` command on the router prevents shoulder-surfing attacks by obfuscating plain text credentials.
2. **Privileged EXEC Secret:** MD5-salted enable secret password protects access to the Cisco IOS privileged mode.
3. **MOTD Security Banner:** Legal warning banner alerts unauthorized persons that access is monitored.
4. **Unused Interface Shutdown:** Unused router ports (`G0/1`, `G0/2`) are shut down to prevent rogue hardware connection.
5. **Static IP Enforcement:** Disabling DHCP prevents rogue DHCP server injection (DHCP spoofing/starvation).

---

## 11. Testing, Verification & Quality Assurance

All 10 testing requirements from Section 12 were validated:
1. Ping router (`192.168.1.1`) from all 8 PCs: **PASSED (100% reply rate)**.
2. Ping FTP server (`192.168.1.10`) from all 8 PCs: **PASSED (100% reply rate)**.
3. Ping Reception to Admin: **PASSED (<1ms latency)**.
4. Ping Admin to Restaurant: **PASSED (<1ms latency)**.
5. Ping Guest Services to Reception: **PASSED (<1ms latency)**.
6. FTP Authentication: **PASSED (All 5 departmental accounts verified)**.
7. Document upload: **PASSED (RFC 959 Code 226 confirmed)**.
8. Document download: **PASSED (Cross-department retrieval confirmed)**.
9. Reopen file in Cisco Packet Tracer: **PASSED (Clean load, zero errors)**.
10. Persistent configuration audit: **PASSED (All static IPs and files intact)**.

---

## 12. Future Enhancements

For larger hotel deployments, this foundation can be expanded with the following advanced networking features:
1. **VLAN Segmentation & 802.1Q Trunking:** Create separate VLANs (e.g., VLAN 10 Reception, VLAN 20 Admin, VLAN 30 Restaurant, VLAN 40 Guests) with Router-on-a-Stick inter-VLAN routing to restrict guest access from financial records.
2. **Access Control Lists (ACLs):** Deploy standard and extended IP ACLs on the router to filter unauthorized traffic between guest services and administrative servers.
3. **Dynamic Host Configuration Protocol (DHCP) with Option 150:** Automate IP delivery for guest Wi-Fi and IP phones while preserving static reservations for servers.
4. **Wireless LAN Controller (WLC) Integration:** Deploy Cisco Lightweight Access Points (LAPs) for hotel guest Wi-Fi coverage with captive portal authentication.

---

## 13. Conclusion & References

The Small Hotel Management Network project successfully addresses all communication and document-sharing challenges outlined in the problem statement. By utilizing an extended star topology and centralized FTP architecture within Cisco Packet Tracer 9.0.1, the simulation demonstrates how hotel departments can operate cohesively, share critical operational records instantly, and maintain deterministic network reliability.

### References
- Cisco Systems, Inc., *Cisco CCNA Routing and Switching 200-301 Official Cert Guide*, Cisco Press.
- Postel, J., & Reynolds, J., *File Transfer Protocol (FTP)*, RFC 959, Internet Engineering Task Force (IETF).
- Cisco Systems, Inc., *Cisco Packet Tracer 9.0 User Guide and Tutorial Series*, Cisco Networking Academy.
- Kurose, J. F., & Ross, K. W., *Computer Networking: A Top-Down Approach*, 8th Edition, Pearson.
