# IP ADDRESSING PLAN & SUBNET ALLOCATION SPECIFICATION

**Project Title:** Small Hotel Management Local Area Network  
**Simulation Platform:** Cisco Packet Tracer 9.0.1  
**Document Code:** IP-PLAN-HOTEL-2026-V1  
**Architecture:** Single Flat Subnet / Extended Star Topology  

---

## 1. Network Subnet Summary & Specifications

The hotel local area network uses a single, non-overlapping Class C private IP network block under RFC 1918 specifications. DHCP is explicitly disabled across all devices; every interface is manually configured with a static IPv4 address, subnet mask, and default gateway.

| Parameter | Value | Technical Explanation |
| :--- | :--- | :--- |
| **Network Address** | `192.168.1.0` | Identifies the hotel LAN wire network. |
| **Subnet Mask** | `255.255.255.0` | Class C default subnet mask (24 contiguous network bits). |
| **CIDR Notation** | `/24` | 24 bits allocated for Network ID, 8 bits for Host ID. |
| **Wildcard Mask** | `0.0.0.255` | Inverse mask used for access control and routing protocols. |
| **Binary Subnet Mask** | `11111111.11111111.11111111.00000000` | 24 bits ON, 8 bits OFF ($2^8 = 256$ total addresses). |
| **Total IP Addresses** | `256` | $2^{32 - 24} = 2^8 = 256$. |
| **Usable Host Addresses** | `254` | Excludes Network Address (`.0`) and Broadcast Address (`.255`). |
| **First Usable Address** | `192.168.1.1` | Assigned to Default Gateway (`HOTEL-ROUTER` GigabitEthernet0/0). |
| **Last Usable Address** | `192.168.1.254` | Highest available static address in the subnet. |
| **Broadcast Address** | `192.168.1.255` | Directed Layer 3 broadcast address for the entire hotel LAN. |
| **Default Gateway** | `192.168.1.1` | Next-hop exit interface for all hosts on the LAN. |
| **DNS Server** | *None* | DNS disabled as per project specifications. |
| **DHCP Service** | *Disabled* | Strictly manual/static IP assignment for high deterministic stability. |

---

## 2. Logical Address Pool Segmentation

To maintain organized, deterministic network administration, the `192.168.1.0/24` address space is divided into logical blocks:

```
+--------------------------------------------------------------------------------------------------+
|                                192.168.1.0/24 Subnet Address Space                               |
+-------------------+--------------------+------------------------+--------------------------------+
| 192.168.1.1 - .9  | 192.168.1.10 - .99 | 192.168.1.101 - .108   | 192.168.1.109 - .254           |
| Network Infra     | Central Servers    | Department PCs         | Future Expansion               |
| (Router/Switches) | (FTP Server)       | (Static Workstations)  | (IP Phones, Printers, PoS)     |
+-------------------+--------------------+------------------------+--------------------------------+
```

---

## 3. Master IP Allocation Table

The following master table lists all 14 active network nodes, their hardware types, physical interfaces, assigned IP parameters, and cabling destinations:

| Device Name | Device Type | Location / Department | Interface | IP Address | Subnet Mask | Default Gateway | Assignment | Connected To | Cable Type |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **HOTEL-ROUTER** | Cisco 2911 ISR | Server Room / Rack 1 | `GigabitEthernet0/0` | `192.168.1.1` | `255.255.255.0` | *N/A (Is Gateway)* | Static | `HOTEL-MAIN-SW` G0/1 | Copper Straight |
| **HOTEL-MAIN-SW** | Cisco Catalyst 2960 | Server Room / Core | `Vlan1` (Mgmt) | `192.168.1.2` | `255.255.255.0` | `192.168.1.1` | Static | Central Core | Internal Backplane |
| **RECEPTION-SW** | Cisco Catalyst 2960 | Reception Desk | `Vlan1` (Mgmt) | `192.168.1.3` | `255.255.255.0` | `192.168.1.1` | Static | `HOTEL-MAIN-SW` Fa0/1 | Copper Straight |
| **ADMIN-SW** | Cisco Catalyst 2960 | Admin Office | `Vlan1` (Mgmt) | `192.168.1.4` | `255.255.255.0` | `192.168.1.1` | Static | `HOTEL-MAIN-SW` Fa0/2 | Copper Straight |
| **RESTAURANT-SW** | Cisco Catalyst 2960 | Restaurant Front Counter | `Vlan1` (Mgmt) | `192.168.1.5` | `255.255.255.0` | `192.168.1.1` | Static | `HOTEL-MAIN-SW` Fa0/3 | Copper Straight |
| **GUESTSERVICES-SW** | Cisco Catalyst 2960 | Concierge Desk | `Vlan1` (Mgmt) | `192.168.1.6` | `255.255.255.0` | `192.168.1.1` | Static | `HOTEL-MAIN-SW` Fa0/4 | Copper Straight |
| **HOTEL-FTP-SERVER** | Server-PT (Generic) | Server Room / Rack 1 | `FastEthernet0` | `192.168.1.10` | `255.255.255.0` | `192.168.1.1` | Static | `HOTEL-MAIN-SW` Fa0/10 | Copper Straight |
| **Reception-PC1** | PC-PT (Generic) | Front Desk Station 1 | `FastEthernet0` | `192.168.1.101` | `255.255.255.0` | `192.168.1.1` | Static | `RECEPTION-SW` Fa0/1 | Copper Straight |
| **Reception-PC2** | PC-PT (Generic) | Front Desk Station 2 | `FastEthernet0` | `192.168.1.102` | `255.255.255.0` | `192.168.1.1` | Static | `RECEPTION-SW` Fa0/2 | Copper Straight |
| **Admin-PC1** | PC-PT (Generic) | Manager Office Desk | `FastEthernet0` | `192.168.1.103` | `255.255.255.0` | `192.168.1.1` | Static | `ADMIN-SW` Fa0/1 | Copper Straight |
| **Admin-PC2** | PC-PT (Generic) | Accounts Office Desk | `FastEthernet0` | `192.168.1.104` | `255.255.255.0` | `192.168.1.1` | Static | `ADMIN-SW` Fa0/2 | Copper Straight |
| **Restaurant-PC1** | PC-PT (Generic) | Kitchen Order Station | `FastEthernet0` | `192.168.1.105` | `255.255.255.0` | `192.168.1.1` | Static | `RESTAURANT-SW` Fa0/1 | Copper Straight |
| **Restaurant-PC2** | PC-PT (Generic) | Dining Billing Counter | `FastEthernet0` | `192.168.1.106` | `255.255.255.0` | `192.168.1.1` | Static | `RESTAURANT-SW` Fa0/2 | Copper Straight |
| **GuestServices-PC1**| PC-PT (Generic) | Concierge Terminal 1 | `FastEthernet0` | `192.168.1.107` | `255.255.255.0` | `192.168.1.1` | Static | `GUESTSERVICES-SW` Fa0/1 | Copper Straight |
| **GuestServices-PC2**| PC-PT (Generic) | Luggage / Tour Desk | `FastEthernet0` | `192.168.1.108` | `255.255.255.0` | `192.168.1.1` | Static | `GUESTSERVICES-SW` Fa0/2 | Copper Straight |

---

## 4. Department-Wise Breakdown

### 4.1. Network Core & Infrastructure
- **HOTEL-ROUTER (192.168.1.1):** Serves as the default gateway for all packets leaving the hotel subnet or destined for future external uplinks/WAN. Configured on physical interface `GigabitEthernet0/0`.
- **HOTEL-FTP-SERVER (192.168.1.10):** Direct high-speed 100 Mbps uplink into the core switch. Hosts all shared documents and authenticates hotel personnel accounts.

### 4.2. Reception Department
- **Subnet Allocation:** `192.168.1.101` and `192.168.1.102`
- **Purpose:** Used for guest check-in, guest check-out, room allocation, and uploading guest data files (`Guest_Information.txt`, `Hotel_Booking_Records.txt`) to the central FTP server.

### 4.3. Administration Department
- **Subnet Allocation:** `192.168.1.103` and `192.168.1.104`
- **Purpose:** Hotel manager and accounting stations. Accesses financial summaries, audits guest records, and downloads daily management reports (`Daily_Reports.txt`, `Hotel_Booking_Records.txt`).

### 4.4. Restaurant Department
- **Subnet Allocation:** `192.168.1.105` and `192.168.1.106`
- **Purpose:** Point-of-Sale (PoS) and kitchen order coordination. Uploads daily culinary menus (`Restaurant_Menu.txt`) and queries guest room numbers for dining charge billings.

### 4.5. Guest Services Department
- **Subnet Allocation:** `192.168.1.107` and `192.168.1.108`
- **Purpose:** Concierge, bell desk, housekeeping coordination, and local tour booking. Downloads `Guest_Information.txt` and `Restaurant_Menu.txt` to assist in-house guests.

---

## 5. Verification Commands for IP Verification

To verify IP settings from any PC in Cisco Packet Tracer:

```cmd
PC> ipconfig /all

FastEthernet0 Connection:
   IP Address................: 192.168.1.101
   Subnet Mask...............: 255.255.255.0
   Default Gateway...........: 192.168.1.1
   DHCP Server...............: 0.0.0.0
   DNS Server................: 0.0.0.0
```

To test Layer 3 reachability:

```cmd
PC> ping 192.168.1.1       (Ping Router Gateway)
PC> ping 192.168.1.10      (Ping Central FTP Server)
PC> ping 192.168.1.103     (Ping Admin Workstation)
```
