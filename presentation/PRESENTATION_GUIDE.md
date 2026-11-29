# Presentation Guide & Viva Defense Companion
## Small Hotel Management Local Area Network
**Subject:** Computer Networks and Communications (CS-304)  
**Simulation Technology:** Cisco Packet Tracer 9.0.1  
**Deliverable File:** [`Small_Hotel_Management_Network_Presentation.pptx`](file:///d:/cisco/Small_Hotel_Management_Network_Presentation.pptx)  
**Topology Asset:** [`Hotel_Network_Topology.png`](file:///d:/cisco/Hotel_Network_Topology.png)

---

## Presentation Overview & Timing Strategy

| Phase | Slides | Target Time | Key Objective |
| :--- | :--- | :--- | :--- |
| **Introduction** | Slides 1–4 | ~2 Minutes | Set the problem context, departmental workflow requirements, and intentional engineering scope. |
| **Architecture & Design** | Slides 5–7 | ~3 Minutes | Present the Extended Star topology, device inventory, and static IPv4 addressing scheme. |
| **Implementation & Evidence** | Slides 8–12 | ~3 Minutes | Detail router/switch IOS configs, FTP server setup, 5-stage file sharing workflow, and 10/10 test results. |
| **Security, Future Scope & Viva** | Slides 13–15 | ~2 Minutes | Discuss constraints realistically (flat subnet, plaintext FTP), propose modular upgrades, and conclude. |
| **Total Duration** | **15 Slides** | **~8 to 10 Mins** | Balanced, professional engineering defense suitable for college project evaluation. |

---

## Slide-by-Slide Defense Guide & Viva Script

---

### Slide 1: Title Slide

* **Title:** SMALL HOTEL MANAGEMENT LOCAL AREA NETWORK
* **Subtitle:** Design, Configuration, and Simulation Using Cisco Packet Tracer 9.0.1
* **Slide Metadata Box:**
  * Project Category: Practical Network Implementation & Simulation
  * Network Architecture: Extended Star Topology | Flat Single Subnet (`192.168.1.0/24`)
  * Centralized Services: Centralized FTP Document Sharing (Port 21)
  * Department: Department of Computer Engineering
  * Academic Year: 2026–2027
  * Evaluation: Final Computer Networks Practical & Technical Viva
* **Visual Asset:** High-resolution preview of `Hotel_Network_Topology.png` on the right half.

#### Spoken Viva Script (Speaker Notes)
> *"Good morning, respected professors and evaluation committee members. Today, I am presenting our Computer Networks capstone engineering project: 'Design, Configuration, and Simulation of a Small Hotel Management Local Area Network' using Cisco Packet Tracer 9.0.1.*
> 
> *In small-to-midsize hospitality establishments, inter-departmental coordination often falters due to disconnected computing resources and manual data transfer. Our project implements a robust, centralized Extended Star network that connects four core operational departments—Reception, Administration, Restaurant, and Guest Services—and establishes a centralized FTP repository for instant document exchange.*
> 
> *Over the next ten minutes, I will walk you through the network architecture, addressing scheme, Cisco IOS device configurations, practical file-sharing workflows, and our comprehensive 10-point quality assurance test matrix."*

#### Viva Anticipated Questions
* **Q: Why did you choose Cisco Packet Tracer 9.0.1 instead of GNS3 or EVE-NG?**  
  *Answer:* Packet Tracer 9.0.1 natively models end-to-end Cisco Catalyst Layer-2 switches, ISR routers, and embedded host daemons like FTP/HTTP with zero hypervisor overhead. It allows rigorous verification of Ethernet switching, IOS commands, and application-layer client-server transactions within an easily auditable environment.

---

### Slide 2: Project Overview & Operational Context

* **Left Card (The Hospitality Environment & Departmental Silos):**
  * Describes the 4 operating departments: Reception (check-ins, room keys), Administration (auditing, reports), Restaurant (menus, kitchen orders), Guest Services (concierge, luggage).
  * Highlights the operational bottleneck of un-networked silos relying on paper slips, phone calls, or USB thumb drives.
* **Right Card (Core Project Engineering Objectives):**
  * 1. Departmental Computer Connectivity (8 PCs across 4 departments).
  * 2. Hierarchical Switching Infrastructure (Extended Star Topology).
  * 3. Deterministic Static IPv4 Addressing (`192.168.1.0/24`).
  * 4. Centralized FTP Document Sharing (Port 21).
  * 5. Comprehensive Verification & QA Testing.
* **Bottom Banner:** `Data Flow: [ 4 Hotel Departments ] —> [ Departmental Switches ] —> [ Core Switch ] —> [ Central FTP Server & Router ]`

#### Spoken Viva Script (Speaker Notes)
> *"To understand the necessity of this network, consider the day-to-day operations of a boutique hotel. A guest registers at the Reception front desk, orders dinner from the Restaurant, requests luggage handling from Guest Services, and finalizes billing with Hotel Administration.*
> 
> *In many independent hotels, these departments operate in total isolation. Staff share guest folios and dining bills using printed paper slips or USB thumb drives, causing billing disputes and delayed check-outs. Our primary engineering goal is to unify these four departments into a centralized network that enables instant, structured digital document exchange."*

---

### Slide 3: Problem Statement: Before vs. After Network Implementation

* **Left Card (Existing Challenges - Before LAN):**
  * Disconnected Departmental Computers (isolated PCs).
  * Manual Document Transfer (paper notes, USB flash drives, lost files).
  * Information Asymmetry in Restaurant (kitchen cannot verify room numbers/guest status).
  * No Centralized Storage Repository (files scattered across local hard drives).
  * Inefficient Communication Workflow (staff running between desks).
* **Right Card (Proposed LAN Architecture - After LAN):**
  * Unified Switching Infrastructure (4 departmental switches aggregated to core).
  * Centralized FTP Document Sharing (dedicated server on Port 21).
  * Instant Inter-Departmental Reachability (sub-millisecond wire-speed switching).
  * Deterministic Static IP Addressing (zero lease expirations, known host mappings).
  * Streamlined Hotel Operations (instant upload and retrieval across departments).
* **Bottom Banner:** *"Core Value: The network transforms an error-prone, paper-heavy hotel into an agile, interconnected digital establishment."*

#### Spoken Viva Script (Speaker Notes)
> *"This slide highlights the operational contrast before and after our network deployment. Previously, guest records resided strictly on local hard drives. If Administration needed the daily check-in manifest, a staff member had to walk a USB flash drive across the building, introducing latency and security vulnerabilities.*
> 
> *Our implemented architecture replaces this manual friction with a high-speed switching infrastructure. Staff upload operational documents directly to a centralized server, making critical files accessible across departments in fractions of a second."*

---

### Slide 4: Project Objectives & Technical Scope Constraints

* **Left Card (Primary Engineering Scope):**
  * Physical Devices: 1 Cisco 2911 Router, 5 Cisco Catalyst 2960 Switches, 8 Workstations, 1 Central Server (15 primary devices).
  * Extended Star Topology with hierarchical distribution.
  * Single flat subnet: `192.168.1.0/24`.
  * Default Gateway: Cisco 2911 `G0/0` (`192.168.1.1/24`).
  * Switch Aggregation: `Fa0/1–Fa0/4` on Main Switch connecting to departmental uplinks (`Gi0/1`).
  * Dedicated FTP Service on `192.168.1.10`.
* **Right Card (Intentional Implementation Constraints Table):**
  * Topology: Extended Star (Modular scalability & fault isolation).
  * IP Assignment: Static / Manual (Eliminates lease overhead, deterministic tracking).
  * DHCP Protocol: Disabled (Strict requirement, prevents rogue DHCP attacks).
  * VLAN Segmentation: Not Implemented (Single Layer-2 broadcast domain keeps project simple & viva-focused).
  * DNS Resolution: Not Implemented (Direct IP addressing reduces protocol overhead).
  * Wireless (WLAN): Not Implemented (Wired copper Ethernet provides maximum reliability).
  * File Sharing: Centralized FTP (Standard RFC 959 client-server protocol).
* **Callout:** *"Important: These exclusions are intentional project constraints, not missing features."*

#### Spoken Viva Script (Speaker Notes)
> *"A critical aspect of sound network engineering is defining technical boundaries. In this project, we intentionally implemented a flat, single-subnet architecture (`192.168.1.0/24`) with static IP addressing and disabled DHCP.*
> 
> *We want to emphasize to the evaluation committee that the absence of dynamic DHCP, VLAN trunking, or DNS resolution is not an oversight—these were deliberate design choices to guarantee deterministic, predictable device addressing and prioritize the core switching and FTP document-sharing mechanics."*

#### Viva Anticipated Questions
* **Q: Why didn't you implement VLANs for each department?**  
  *Answer:* In a small boutique hotel with only 8 PCs and 1 server, a flat Class C subnet (`/24`) offers 254 usable host addresses, keeping broadcast traffic negligible while eliminating router CPU overhead from inter-VLAN routing (Router-on-a-Stick). All departmental frames switch directly at Layer 2 wire speed. However, as noted in our Future Scope, VLAN segmentation (802.1Q) is the natural next step for scaling to larger hotels.

---

### Slide 5: Proposed Hotel Network Architecture (Topology)

* **Left Half:** Full-bleed rendering of the actual Cisco Packet Tracer topology diagram ([`Hotel_Network_Topology.png`](file:///d:/cisco/Hotel_Network_Topology.png)).
  * Shows `HOTEL-ROUTER`, `HOTEL-MAIN-SW`, `HOTEL-FTP-SERVER`, and 4 departmental switches (`RECEPTION-SW`, `ADMIN-SW`, `RESTAURANT-SW`, `GUESTSERVICES-SW`), each with 2 PCs.
* **Right Card (Architectural Breakdown):**
  * Extended Star Topology: Departmental access switches act as leaf nodes connected to a central backbone switch.
  * Central Infrastructure: Router (`192.168.1.1`), Core Switch (`HOTEL-MAIN-SW`), Central FTP Server (`192.168.1.10`).
  * Departmental Distribution: Reception (2 PCs), Admin (2 PCs), Restaurant (2 PCs), Guest Services (2 PCs).
  * Data Flow Path: `Workstation —> Dept Switch —> Main Switch —> Destination PC / FTP Server`.
  * Cabling Standard: 14 Copper Straight-Through cables (`100Base-TX` / `1000Base-T`).

#### Spoken Viva Script (Speaker Notes)
> *"Slide 5 illustrates our actual network topology as designed and implemented in Cisco Packet Tracer. We selected an Extended Star Topology over a basic bus or ring.*
> 
> *In this architecture, each department has its own Cisco Catalyst 2960 access switch connecting two local employee PCs. Each departmental switch connects via a dedicated uplink cable to the central HOTEL-MAIN-SW core switch. The core switch directly aggregates the Cisco 2911 router and the centralized HOTEL-FTP-SERVER.*
> 
> *The key advantage of this design is fault domain isolation: if a switch or cable in the Restaurant fails, only that department is affected. The Reception, Administration, and Guest Services switches continue operating seamlessly through the core switch."*

#### Viva Anticipated Questions
* **Q: Why use straight-through cables between switches and PCs, and what about switch-to-switch?**  
  *Answer:* Different device types (PC to Switch, Switch to Router) use standard straight-through Ethernet cables. In modern Cisco Catalyst 2960 switches, Auto-MDIX (Automatic Medium-Dependent Interface Crossover) automatically detects and corrects cable pinouts, allowing straight-through cables for switch-to-switch uplinks seamlessly.

---

### Slide 6: Network Components & Infrastructure Inventory

* **Left Card (Hardware Inventory Table):**
  * Router: Cisco 2911 ISR (1 Unit) — LAN Default Gateway (`192.168.1.1`); off-subnet routing.
  * Backbone Switch: Cisco Catalyst 2960-24TT (1 Unit) — Core distribution layer; aggregates departmental switches & FTP server.
  * Access Switches: Cisco Catalyst 2960-24TT (4 Units) — Departmental access layer (Reception, Admin, Restaurant, Guest Services).
  * Employee Workstations: Generic PC-PT (8 Units) — Front desk, accounting, kitchen, concierge terminals.
  * Centralized Server: Generic Server-PT (1 Unit) — Central FTP document repository (`192.168.1.10`).
  * Auxiliary Rack Unit: Power Distribution Device (1 Unit) — Auxiliary simulation rack PDU (distinguished from active networking nodes).
  * Physical Cabling: Copper Straight-Through (14 Runs) — `100Base-TX` / `1000Base-T` transmission media.
  * Metric Summary: **15 Primary Active Network Devices** + 1 Auxiliary Simulation PDU.
* **Right Card (Software & Simulation Environment):**
  * Platform: Cisco Packet Tracer Version 9.0.1 (Build 0048).
  * Router OS: Cisco IOS Software (`C2900-UNIVERSALK9-M Version 15.1`).
  * Switch OS: Cisco Catalyst IOS Software (`C2960-LANBASEK9-M Version 12.2`).
  * Host OS: Packet Tracer Desktop OS simulation with Command Prompt, IP Config, Text Editor, and FTP client CLI.
  * Service Daemons: Embedded Cisco Server FTP Daemon (RFC 959) on TCP Port 21.

#### Spoken Viva Script (Speaker Notes)
> *"This table summarizes our complete physical and simulated hardware inventory. The network consists of exactly 15 primary active networking devices: one Cisco 2911 Integrated Services Router, five Cisco Catalyst 2960 24-port switches, eight employee workstations, and one dedicated server.*
> 
> *In our Packet Tracer workspace, you will also notice an auxiliary Power Distribution Unit inside the equipment rack. We have explicitly distinguished this auxiliary simulation component from our 15 active networking nodes to maintain absolute technical precision.*
> 
> *All devices run genuine simulated Cisco IOS operating systems—IOS 15.1 on the router and IOS 12.2 LAN Base on the Catalyst switches."*

---

### Slide 7: IPv4 Addressing Scheme & Allocation Schedule

* **Top Banner (Subnet Specification):**
  * Subnet: `192.168.1.0 /24` (Class C Private Network - RFC 1918)
  * Subnet Mask: `255.255.255.0` | Wildcard: `0.0.0.255` | Usable Hosts: `192.168.1.1` to `192.168.1.254` | Broadcast: `192.168.1.255` | Gateway: `192.168.1.1`
* **Left Card (Department-Wise Static IP Address Allocation Table):**
  * `HOTEL-ROUTER` -> Server Room -> `192.168.1.1` (Gateway) -> Static
  * `HOTEL-FTP-SERVER` -> Server Room -> `192.168.1.10` (GW: `192.168.1.1`) -> Static
  * `Reception-PC1` -> Front Desk Terminal 1 -> `192.168.1.101` (GW: `192.168.1.1`) -> Static
  * `Reception-PC2` -> Front Desk Terminal 2 -> `192.168.1.102` (GW: `192.168.1.1`) -> Static
  * `Admin-PC1` -> Manager Office Desk -> `192.168.1.103` (GW: `192.168.1.1`) -> Static
  * `Admin-PC2` -> Accounts Office Desk -> `192.168.1.104` (GW: `192.168.1.1`) -> Static
  * `Restaurant-PC1` -> Kitchen Order Terminal -> `192.168.1.105` (GW: `192.168.1.1`) -> Static
  * `Restaurant-PC2` -> Dining Cashier Counter -> `192.168.1.106` (GW: `192.168.1.1`) -> Static
  * `GuestServices-PC1` -> Concierge Desk Terminal -> `192.168.1.107` (GW: `192.168.1.1`) -> Static
  * `GuestServices-PC2` -> Housekeeping / Bell Desk -> `192.168.1.108` (GW: `192.168.1.1`) -> Static
* **Right Card (Why Static IP Addressing?):**
  * Deterministic Network Mapping: Every device has a fixed, permanent IP address for monitoring.
  * Eliminates DHCP Failures: No reliance on lease renewals, broadcast requests, or pool depletion.
  * Enhanced Security Baseline: Prevents unauthorized hosts from receiving dynamic IP addresses on empty ports.
  * Simplified Audit Trails: Server access logs immediately pinpoint the originating PC.

#### Spoken Viva Script (Speaker Notes)
> *"Our addressing design uses the standard RFC 1918 private IPv4 block 192.168.1.0 with a 24-bit subnet mask. The default gateway is established at 192.168.1.1 on the router's GigabitEthernet0/0 interface, while our centralized FTP server is assigned 192.168.1.10.*
> 
> *For employee workstations, we created a structured numbering plan starting at .101. Reception occupies .101 and .102; Administration uses .103 and .104; Restaurant uses .105 and .106; and Guest Services uses .107 and .108.*
> 
> *By utilizing static manual configuration rather than dynamic DHCP, we eliminate protocol broadcast overhead, prevent DHCP starvation attacks, and guarantee that any file uploaded to the FTP server can be definitively traced back to the specific physical workstation."*

---

### Slide 8: Router & Switch Configuration Details

* **Left Card (HOTEL-ROUTER - Cisco 2911 ISR):**
  * Hostname: `HOTEL-ROUTER` (identifies central gateway).
  * Interface `G0/0`: Configured with `192.168.1.1 255.255.255.0` and enabled via `no shutdown`.
  * Administrative Security: `enable secret cisco123` (salted MD5 hash) and `service password-encryption`.
  * Port Hardening: Unused interfaces (`G0/1`, `G0/2`) administratively disabled (`shutdown`).
  * Console Line: `line con 0` protected with password and `logging synchronous`.
* **Right Card (Cisco Catalyst 2960 Switches - x5):**
  * Hostnames: `HOTEL-MAIN-SW`, `RECEPTION-SW`, `ADMIN-SW`, `RESTAURANT-SW`, `GUESTSERVICES-SW`.
  * Uplink Interfaces: Departmental switches connect via `G0/1` to Main Switch ports `Fa0/1` through `Fa0/4`.
  * Workstation Ports: `Fa0/1` and `Fa0/2` on access switches connect PCs in access mode.
  * In-Band Management SVI: Configured on default `interface Vlan1` (`192.168.1.2` through `.6`).
  * Clarification: `Vlan1` is strictly for switch management SVI; separate departmental VLANs and 802.1Q trunking were intentionally omitted per project rules.
* **Bottom Panel:** High-resolution Cisco IOS console screenshot showing `show ip interface brief`, `G0/0` status `up/up`, and successful router ping to `192.168.1.10` with 100% success rate.

#### Spoken Viva Script (Speaker Notes)
> *"On Slide 8, we review the Cisco IOS device configurations. On the Cisco 2911 router, interface GigabitEthernet0/0 was configured with IP address 192.168.1.1 and activated using 'no shutdown'. Security hardening includes an encrypted enable secret using MD5 hashing, console password authentication, and administrative shutdown of unused interfaces G0/1 and G0/2.*
> 
> *For our five Catalyst 2960 switches, each departmental switch uses GigabitEthernet0/1 as a high-speed uplink to FastEthernet ports 0/1 through 0/4 on HOTEL-MAIN-SW. We assigned in-band management IP addresses to interface VLAN 1 on each switch.*
> 
> *Please note an important technical distinction: VLAN 1 is used strictly as the default Cisco management SVI. We have not configured departmental VLANs or 802.1Q trunking—all ports operate in a single common broadcast domain."*

---

### Slide 9: Centralized Document Sharing Using FTP

* **Left Card (Central Server Technical Setup):**
  * Hostname: `HOTEL-FTP-SERVER`
  * IP Address: `192.168.1.10` | Mask: `255.255.255.0` | GW: `192.168.1.1`
  * Physical Port: Connected directly to `HOTEL-MAIN-SW` port `Fa0/10`.
  * Protocol & Ports: RFC 959 File Transfer Protocol. Control channel operates on TCP Port 21; active data transfers operate on TCP Port 20.
  * Purpose: Replaces USB thumb drives and paper slips with a centralized digital repository accessible to all authorized departments.
  * Scope Clarification: This is an authentic simulated document-sharing repository; it is not a commercial reservation or payment application.
* **Right Card (Employee Accounts & Pre-Loaded Documents Table):**
  * `admin` -> Administration -> `R W D N L` -> Audits financial turnover & daily operations reports.
  * `reception` -> Front Desk -> `R W D N L` -> Uploads guest registration slips & booking records.
  * `restaurant` -> F&B / Kitchen -> `R W D N L` -> Publishes daily food menus & kitchen order counts.
  * `guest` -> Guest Services -> `R W D N L` -> Retrieves in-house guest schedules & dining menus.
  * `cisco` -> Lab Administrator -> `R W D N L` -> Master verification account for testing & audits.
  * Pre-Loaded Documents: `Guest_Information.txt`, `Hotel_Booking_Records.txt`, `Restaurant_Menu.txt`, `Daily_Reports.txt`.
* **Bottom Banner:** `Permission Legend: R = Read (Download) | W = Write (Upload) | D = Delete | N = Rename | L = List Directory`

#### Spoken Viva Script (Speaker Notes)
> *"Slide 9 examines our centralized document-sharing server. Connected directly to FastEthernet0/10 on the core switch, HOTEL-FTP-SERVER runs a dedicated FTP daemon listening on TCP Port 21.*
> 
> *To simulate realistic hotel workflows, we established five individual user accounts corresponding to each operational role: reception, admin, restaurant, guest, and an administrative cisco account. We also pre-loaded four baseline operational text documents into the server root: Guest_Information.txt, Hotel_Booking_Records.txt, Restaurant_Menu.txt, and Daily_Reports.txt.*
> 
> *Each account has defined Read, Write, Delete, Rename, and List permissions, allowing staff to upload new notices and retrieve existing logs without manual intervention."*

---

### Slide 10: End-to-End Workflow Demonstration

* **Subtitle:** Scenario: Reception Department Uploads a Document & Administration Department Downloads It
* **5-Stage Horizontal Process:**
  * **Stage 1: Document Creation**
    * Node: `RECEPTION-PC1` (`192.168.1.101`)
    * Action: Front desk employee creates `VIP_Notice.txt` in Text Editor and saves it locally.
  * **Stage 2: FTP Connection**
    * Action: Reception employee launches CLI, runs `ftp 192.168.1.10`, and authenticates as `reception`.
  * **Stage 3: Document Upload**
    * Command: `put VIP_Notice.txt`
    * Details: Server streams binary data over TCP Port 20, responds with `226 Transfer complete`. File stored on server.
  * **Stage 4: Admin Access**
    * Node: `ADMIN-PC1` (`192.168.1.103`)
    * Action: General Manager connects to `ftp 192.168.1.10`, logs in as `admin`, and runs `dir` to verify file presence.
  * **Stage 5: Document Download**
    * Command: `get VIP_Notice.txt`
    * Details: File transferred to Admin-PC1 local storage. Manager opens document in Text Editor. Workflow complete!
* **Bottom Banner:** *"Result: Documents created at Reception become instantly available to Administration across the LAN. Zero paper, zero flash drives."*

#### Spoken Viva Script (Speaker Notes)
> *"To demonstrate the practical business value of our network, Slide 10 walks through our primary end-to-end operational scenario.*
> 
> *Step 1: An employee at Reception-PC1 creates a VIP_Notice.txt file detailing an incoming dignitary.*
> *Step 2: The employee opens the Command Prompt and establishes an FTP session to 192.168.1.10, authenticating with the reception credentials.*
> *Step 3: Using the 'put VIP_Notice.txt' command, the file is transmitted over the network and saved to the central server.*
> *Step 4: Moments later, the General Manager at Admin-PC1 logs into the FTP server with the admin account and executes 'dir', confirming the new file is available.*
> *Step 5: The Manager runs 'get VIP_Notice.txt' to pull the document directly to their local machine.*
> 
> *This entire transaction takes seconds, requires zero physical paperwork or flash drives, and operates entirely over our switched infrastructure."*

---

### Slide 11: Network Verification & Testing Results

* **Left Card (10-Point Quality Assurance Test Matrix Table):**
  * TC-01: Default Gateway Reachability (`All 8 PCs -> HOTEL-ROUTER 192.168.1.1`) -> ICMP Echo -> **PASSED (100%)**
  * TC-02: Central FTP Server Reachability (`All 8 PCs -> HOTEL-FTP-SERVER 192.168.1.10`) -> ICMP Echo -> **PASSED (100%)**
  * TC-03: Reception to Admin Ping (`Reception-PC1 -> Admin-PC1 192.168.1.103`) -> ICMP Echo -> **PASSED (<1ms)**
  * TC-04: Admin to Restaurant Ping (`Admin-PC1 -> Restaurant-PC1 192.168.1.105`) -> ICMP Echo -> **PASSED (<1ms)**
  * TC-05: Guest Services to Reception (`GuestServices-PC1 -> Reception-PC1 .101`) -> ICMP Echo -> **PASSED (<1ms)**
  * TC-06: FTP Service Authentication (`Multiple PCs -> 192.168.1.10 5 Accounts`) -> TCP 21 -> **PASSED (Code 230)**
  * TC-07: Sample Document Upload (`Reception-PC1 -> FTP Server 'put'`) -> FTP Data -> **PASSED (Code 226)**
  * TC-08: Cross-Dept Document Download (`Admin-PC1 -> FTP Server 'get'`) -> FTP Data -> **PASSED (Code 226)**
  * TC-09: Save & Reopen File Integrity (`Packet Tracer 9.0.1 -> .pkt Workspace`) -> Native PT -> **PASSED (No Error)**
  * TC-10: Configuration Persistence Audit (`NVRAM & Startup Configuration Check`) -> Cisco IOS -> **PASSED (Retained)**
* **Right Card (Testing Summary Metrics):**
  * **10 / 10 Tests Passed:** 100% compliance with all project verification requirements.
  * **0% Packet Loss:** Zero packet drops observed across departmental boundaries in steady state.
  * **< 1 ms Latency:** Ultra-fast Layer-2 local wire-speed switching across all access switches.
  * **100% Persistent:** All static IP settings, Cisco IOS running-configs, and FTP accounts remain fully intact upon save/reopen.

#### Spoken Viva Script (Speaker Notes)
> *"Slide 11 presents our formal Quality Assurance Test Matrix. In engineering projects, implementation is only as good as its verification. We executed 10 rigorous test cases across connectivity, application services, and configuration persistence.*
> 
> *Tests 1 through 5 verified ICMP Echo reachability: every PC achieved 100% ping success to the default gateway, the central FTP server, and peer workstations in other departments with zero packet loss and sub-millisecond latency.*
> 
> *Tests 6 through 8 verified application-layer functionality: FTP user authentication succeeded with Code 230, and file transfers using 'put' and 'get' completed with Code 226.*
> 
> *Finally, Tests 9 and 10 verified configuration persistence: after saving the project and executing 'copy running-config startup-config' on the router and switches, the file reopens in Packet Tracer with 100% of configurations intact."*

---

### Slide 12: Actual Network Simulation Evidence

* **Left Card (1. PC IP Configuration & Router Ping Verification):**
  * Genuine terminal screenshot of `Reception-PC1` executing `ipconfig` showing IP `192.168.1.101`, Subnet Mask `255.255.255.0`, Default Gateway `192.168.1.1`, and DHCP Disabled.
  * Followed by `ping 192.168.1.1` showing 4 packets transmitted, 4 received, 0% loss, and round-trip time `< 1ms`.
  * Caption: *"Observed Evidence: Reception-PC1 (192.168.1.101) verifying static IP configuration via 'ipconfig' and issuing ICMP ping to default gateway 192.168.1.1. Result: 4/4 replies received, 0% packet loss, time < 1ms."*
* **Right Card (2. FTP Login, File Upload & Directory Listing):**
  * Genuine terminal screenshot of `Reception-PC1` executing `ftp 192.168.1.10`.
  * Login prompt accepting username `reception` and password.
  * Code `230 User logged in`.
  * Command `put VIP_Notice.txt` -> `226 Transfer complete` (78 bytes sent in 0.01 seconds).
  * Command `dir` displaying `Guest_Information.txt`, `Hotel_Booking_Records.txt`, `Restaurant_Menu.txt`, `Daily_Reports.txt`, and newly uploaded `VIP_Notice.txt`.
  * Caption: *"Observed Evidence: Reception-PC1 connecting to 192.168.1.10, authenticating with employee credentials ('reception'), uploading VIP_Notice.txt, and issuing 'dir' confirming file presence on server."*

#### Spoken Viva Script (Speaker Notes)
> *"Here on Slide 12, we present genuine simulation terminal evidence captured directly from Cisco Packet Tracer. On the left, you can see Reception-PC1 executing 'ipconfig', confirming its static IP 192.168.1.101 and disabled DHCP, followed by a flawless 4-packet ICMP ping to the router at 192.168.1.1.*
> 
> *On the right is the active FTP session from the same PC. It shows the connection to 192.168.1.10, successful authentication with return code 230, the 'put VIP_Notice.txt' command resulting in return code 226 transfer complete, and the subsequent 'dir' command showing VIP_Notice.txt listed alongside the pre-loaded hotel files.*
> 
> *These screenshots confirm that our network is fully operational and functional, not just a theoretical drawing."*

---

### Slide 13: Security Considerations & Implementation Constraints

* **Left Card (Implemented Administrative Controls):**
  * Role-Based User Authentication: Individual departmental accounts (`admin`, `reception`, `restaurant`, `guest`) prevent anonymous file tampering.
  * Encrypted Privileged EXEC Password: Cisco IOS `enable secret cisco123` uses salted MD5 hashing to protect privileged executive mode.
  * Configuration Password Encryption: `service password-encryption` obfuscates plaintext passwords across Cisco running-configuration files.
  * Unused Physical Port Hardening: Unused router interfaces (`G0/1`, `G0/2`) are administratively shut down to prevent unauthorized connections.
  * Static Addressing Baseline: Disabling DHCP eliminates rogue DHCP server injection (DHCP spoofing and starvation attacks).
* **Right Card (Current Constraints & Architectural Limitations):**
  * Flat Layer-2 Broadcast Domain: All departments reside in a single subnet (`192.168.1.0/24`); broadcast frames propagate to all access switch ports.
  * Absence of VLAN Segmentation: Without 802.1Q VLANs, traffic isolation between guest services and confidential management computers is not enforced.
  * Plaintext Protocol Transmission: Standard RFC 959 FTP transmits user credentials and data packets in cleartext (unencrypted across the wire).
  * Manual IP Scalability Limits: Static addressing requires manual configuration on every host, which becomes labor-intensive in larger hotels.
  * Isolated Simulation Scope: No external Internet or WAN connection is demonstrated; operations are strictly contained within the hotel LAN.

#### Spoken Viva Script (Speaker Notes)
> *"Every candid engineering analysis must acknowledge security controls alongside architectural limitations. On the left, we highlight the controls we successfully implemented: encrypted Cisco IOS enable secrets, console password protections, unused port shutdown, and authenticated FTP logins.*
> 
> *On the right, we objectively document the constraints of our current design. Because this is an entry-level implementation, we utilize a flat broadcast domain and standard RFC 959 FTP. Standard FTP sends credentials in cleartext over port 21 without TLS/SSL encryption, and our flat subnet lacks VLAN segmentation between guest services and managerial accounting.*
> 
> *Recognizing these trade-offs demonstrates our practical understanding of where basic network implementations end and enterprise security begins."*

#### Viva Anticipated Questions
* **Q: Is plain FTP secure for hotel financial records?**  
  *Answer:* No, RFC 959 FTP transmits authentication passwords and file contents in plaintext. In a production enterprise hotel, plain FTP would be replaced by SFTP (SSH File Transfer Protocol running over TCP Port 22) or FTPS (FTP over TLS/SSL), which encrypt both credentials and data in transit. In this simulation, plain FTP was chosen to demonstrate the fundamental client-server file exchange mechanism.

---

### Slide 14: Possible Future Improvements (Future Scope)

* **Grid Card 1: Departmental VLAN Segmentation (802.1Q)**
  * Implement isolated virtual LANs (VLAN 10 Reception, VLAN 20 Admin, VLAN 30 Restaurant, VLAN 40 Guests) with 802.1Q trunking to eliminate broadcast propagation and isolate guest traffic from accounting.
* **Grid Card 2: Secure File Transfer Protocols (SFTP / FTPS)**
  * Transition from plaintext FTP to SSH File Transfer Protocol (SFTP Port 22) or FTP over TLS (FTPS Port 990) to cryptographically safeguard guest personal records and revenue turnover reports in transit.
* **Grid Card 3: Access Control Lists (ACLs) & Firewall**
  * Deploy standard and extended IP Access Control Lists on the router or deploy a Cisco ASA firewall to block Guest Services or Restaurant workstations from accessing management servers and finance archives.
* **Grid Card 4: Automated DHCP Pools & Wireless LAN (WLC)**
  * Configure Cisco IOS DHCP pools with static reservations for servers/printers, and integrate a Cisco Wireless LAN Controller (WLC) with Lightweight APs to provide segmented guest Wi-Fi coverage.
* **Bottom Banner:** *"Scalability Vision: Upgrades transform this foundational boutique hotel LAN into a multi-branch enterprise hospitality network."*

#### Spoken Viva Script (Speaker Notes)
> *"Slide 14 outlines our roadmap for upgrading this foundational architecture into an enterprise-grade hospitality network.*
> 
> *First, we would introduce IEEE 802.1Q VLAN segmentation, assigning each department to its own VLAN and implementing inter-VLAN routing with Access Control Lists to restrict access to financial records.*
> *Second, we would replace plaintext FTP with SFTP over SSH Port 22 or FTPS.*
> *Third, we would deploy a Cisco Wireless LAN Controller with Lightweight Access Points, providing captive-portal Wi-Fi for guests that is strictly isolated from hotel management.*
> *Finally, we could implement Cisco IOS DHCP pools with IP reservations to simplify scaling across dozens of guest rooms and additional banquet switches."*

---

### Slide 15: Project Summary & Concluding Remarks

* **Left Card (Key Project Achievements & Takeaways):**
  * Functional Implementation: Successfully designed, configured, and tested a complete Local Area Network for a small hotel in Cisco Packet Tracer 9.0.1.
  * Robust Extended Star Topology: Unified 4 operating departments through dedicated departmental switches and a central aggregation core switch.
  * Deterministic Static IP Architecture: Manually configured `192.168.1.0/24` subnet provided predictable, collision-free device communication without DHCP dependencies.
  * Centralized FTP File Sharing: Verified real-time operational document exchange (Guest manifests, booking logs, menus, daily reports) across departmental boundaries.
  * Rigorous Practical Verification: 100% of quality assurance tests passed, confirming Layer-2 switching efficiency, default gateway reachability, and persistent configuration.
* **Right Card (THANK YOU / Viva Closing):**
  * **THANK YOU**
  * **Questions & Technical Discussion**
  * *"The working Cisco Packet Tracer simulation (.pkt) is open and ready for live demonstration."*
* **Bottom Banner:** *"A centralized network makes communication and document sharing between hotel departments simpler, faster and more organized."*

#### Spoken Viva Script (Speaker Notes)
> *"In conclusion, this project successfully bridges the gap between networking theory and practical implementation. By deploying an Extended Star topology, configuring Cisco Catalyst switches and ISR routers, and establishing a centralized FTP server, we have demonstrated how a small hotel can eliminate paper-based inefficiencies and communicate effectively.*
> 
> *Every device, interface, and user account was methodically configured and verified with a 100% pass rate across all test cases. The project file opens cleanly in Cisco Packet Tracer 9.0.1 and is ready for live demonstration.*
> 
> *Thank you for your time, attention, and guidance. We now welcome any questions or discussion."*

---

## Technical Viva Master Cheat Sheet

| Question Category | Frequently Asked Question | Recommended Engineering Answer |
| :--- | :--- | :--- |
| **Topology** | Why Extended Star rather than Mesh or Ring? | A Full Mesh requires $n(n-1)/2$ links (105 cables for 15 nodes), which is cost-prohibitive. A Ring or Bus topology has single points of failure. The Extended Star balances cost, simplicity, and fault isolation: each department is an isolated star branch aggregating to the core switch. |
| **Switching** | How do PCs in different departments communicate without router intervention? | Because all PCs and the server reside on the same Class C subnet (`192.168.1.0/24`), inter-departmental traffic is switched at Layer 2 based on MAC address tables. ARP resolves MAC addresses, and switches forward frames via MAC lookup without touching the Layer 3 router. |
| **Routing** | What is the purpose of the Cisco 2911 router if traffic is in the same subnet? | The router interface `G0/0` (`192.168.1.1`) acts as the Default Gateway. While intra-subnet local traffic switches at Layer 2, any packet destined outside the local network (such as future WAN links to branch hotels or Internet connectivity) is forwarded to the default gateway. |
| **Addressing** | What is the network ID, broadcast address, and usable host count? | Network ID: `192.168.1.0`. Broadcast: `192.168.1.255`. Subnet Mask: `255.255.255.0` (`/24`). Usable hosts: $2^8 - 2 = 254$ addresses (`192.168.1.1` to `192.168.1.254`). |
| **Application** | Which ports does FTP utilize, and why two ports? | FTP (RFC 959) uses two separate TCP connections: **TCP Port 21** is the Control connection (used for authentication, commands like `USER`, `PASS`, `LIST`, `RETR`, and server status codes). **TCP Port 20** is the Data connection (used for transmitting raw file streams during `put` and `get` operations). |
| **Persistence** | How did you ensure configurations survive power cycles in Packet Tracer? | On the router and switches, we executed `copy running-config startup-config` (or `write memory`), saving the active RAM configuration to non-volatile NVRAM. On the PCs, static IP parameters are automatically committed to the Packet Tracer `.pkt` XML node definitions. |
