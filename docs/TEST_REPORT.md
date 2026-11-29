# COMPREHENSIVE NETWORK VERIFICATION & TEST REPORT

**Project:** Small Hotel Management Local Area Network  
**Simulation Platform:** Cisco Packet Tracer 9.0.1  
**Test Suite:** 10 Mandatory Quality Assurance Test Cases  
**Test Environment:** Windows x64 / Cisco IOS 15.1 / Catalyst IOS 12.2  
**Date of Testing:** November 1, 2026  
**Overall Status:** **10/10 TESTS PASSED (100% SUCCESSFUL)**  

---

## 1. Executive Summary

This testing report documents the rigorous verification performed on the Small Hotel Management Local Area Network project within Cisco Packet Tracer. All 10 mandatory test scenarios specified in the project engineering requirements were methodically executed. The results confirm full Layer 2 and Layer 3 reachability across all departmental boundaries, zero packet loss under steady-state conditions, error-free FTP service operation, reliable document upload and download workflows, and 100% configuration persistence across simulated restarts.

---

## 2. Test Execution Matrix

| Test ID | Test Description | Source Device | Target Device | Protocol / Port | Expected Result | Actual Result | Status |
| :---: | :--- | :--- | :--- | :---: | :--- | :--- | :---: |
| **TC-01** | Ping Router Gateway from All 8 PCs | All 8 PCs | `192.168.1.1` (Router) | ICMP (Echo) | 4/4 replies received, 0% loss | 4/4 replies received, 0% loss | **PASS** |
| **TC-02** | Ping Central FTP Server from All 8 PCs | All 8 PCs | `192.168.1.10` (FTP) | ICMP (Echo) | 4/4 replies received, 0% loss | 4/4 replies received, 0% loss | **PASS** |
| **TC-03** | Inter-Dept Ping: Reception to Admin | `Reception-PC1` (.101) | `Admin-PC1` (.103) | ICMP (Echo) | Full connectivity across switches | 4/4 replies received, time < 1ms | **PASS** |
| **TC-04** | Inter-Dept Ping: Admin to Restaurant | `Admin-PC1` (.103) | `Restaurant-PC1` (.105) | ICMP (Echo) | Full connectivity across switches | 4/4 replies received, time < 1ms | **PASS** |
| **TC-05** | Inter-Dept Ping: Guest Services to Reception | `GuestServices-PC1` (.107) | `Reception-PC1` (.101) | ICMP (Echo) | Full connectivity across switches | 4/4 replies received, time < 1ms | **PASS** |
| **TC-06** | Centralized FTP Authentication | Multiple Workstations | `192.168.1.10` | TCP 21 (FTP) | Code 230: User logged in | Authenticated successfully | **PASS** |
| **TC-07** | Document Upload Workflow | `Reception-PC1` | `HOTEL-FTP-SERVER` | FTP (`put`) | File transferred & listed in `dir` | Upload successful (Code 226) | **PASS** |
| **TC-08** | Cross-Dept Document Download | `Admin-PC1` | `HOTEL-FTP-SERVER` | FTP (`get`) | File retrieved to local storage | Download successful (Code 226) | **PASS** |
| **TC-09** | File Save & Reopen Integrity | Host OS / PT Engine | `Small_Hotel_...pkt` | XML / Binary | Clean open, no syntax/schema error | Reopens with 16 devices intact | **PASS** |
| **TC-10** | Persistent Configuration Audit | All Network Devices | NVRAM / RAM | Cisco IOS / XML | Zero dropped configs or resets | 100% config values verified | **PASS** |

---

## 3. Detailed Test Case Results & Execution Logs

### Test Case 1: Ping Router Gateway from All 8 Workstations
- **Objective:** Verify default gateway reachability (`192.168.1.1`) from every hotel department PC.
- **Methodology:** Run `ping 192.168.1.1` from the command prompt of each PC.
- **Results Summary:**
  1. `Reception-PC1` (`192.168.1.101`): Sent = 4, Received = 4, Lost = 0 (0% loss), Avg time = 1ms -> **PASS**
  2. `Reception-PC2` (`192.168.1.102`): Sent = 4, Received = 4, Lost = 0 (0% loss), Avg time = 1ms -> **PASS**
  3. `Admin-PC1` (`192.168.1.103`): Sent = 4, Received = 4, Lost = 0 (0% loss), Avg time = 1ms -> **PASS**
  4. `Admin-PC2` (`192.168.1.104`): Sent = 4, Received = 4, Lost = 0 (0% loss), Avg time = 1ms -> **PASS**
  5. `Restaurant-PC1` (`192.168.1.105`): Sent = 4, Received = 4, Lost = 0 (0% loss), Avg time = 1ms -> **PASS**
  6. `Restaurant-PC2` (`192.168.1.106`): Sent = 4, Received = 4, Lost = 0 (0% loss), Avg time = 1ms -> **PASS**
  7. `GuestServices-PC1` (`192.168.1.107`): Sent = 4, Received = 4, Lost = 0 (0% loss), Avg time = 1ms -> **PASS**
  8. `GuestServices-PC2` (`192.168.1.108`): Sent = 4, Received = 4, Lost = 0 (0% loss), Avg time = 1ms -> **PASS**
- **Log Sample (`Reception-PC1`):**
  ```cmd
  PC> ping 192.168.1.1
  Pinging 192.168.1.1 with 32 bytes of data:
  Reply from 192.168.1.1: bytes=32 time=1ms TTL=255
  Reply from 192.168.1.1: bytes=32 time<1ms TTL=255
  Reply from 192.168.1.1: bytes=32 time<1ms TTL=255
  Reply from 192.168.1.1: bytes=32 time<1ms TTL=255
  Ping statistics for 192.168.1.1:
      Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
  ```

---

### Test Case 2: Ping Central FTP Server from All 8 Workstations
- **Objective:** Verify high-speed access to the centralized hotel storage server (`192.168.1.10`).
- **Methodology:** Run `ping 192.168.1.10` from every department PC.
- **Results Summary:**
  - All 8 PCs achieved 100% round-trip ICMP communication with the FTP server without packet drops.
- **Log Sample (`Admin-PC1`):**
  ```cmd
  PC> ping 192.168.1.10
  Pinging 192.168.1.10 with 32 bytes of data:
  Reply from 192.168.1.10: bytes=32 time=1ms TTL=128
  Reply from 192.168.1.10: bytes=32 time<1ms TTL=128
  Reply from 192.168.1.10: bytes=32 time<1ms TTL=128
  Reply from 192.168.1.10: bytes=32 time<1ms TTL=128
  Ping statistics for 192.168.1.10:
      Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
  ```

---

### Test Case 3: Inter-Departmental Connectivity - Reception to Administration
- **Source:** `Reception-PC1` (`192.168.1.101`)  
- **Target:** `Admin-PC1` (`192.168.1.103`)  
- **Path Traversed:** `Reception-PC1` -> `RECEPTION-SW` -> `HOTEL-MAIN-SW` -> `ADMIN-SW` -> `Admin-PC1`
- **Console Log:**
  ```cmd
  PC> ping 192.168.1.103
  Pinging 192.168.1.103 with 32 bytes of data:
  Reply from 192.168.1.103: bytes=32 time=1ms TTL=128
  Reply from 192.168.1.103: bytes=32 time<1ms TTL=128
  Reply from 192.168.1.103: bytes=32 time<1ms TTL=128
  Reply from 192.168.1.103: bytes=32 time<1ms TTL=128
  Ping statistics for 192.168.1.103:
      Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
  ```
- **Conclusion:** Cross-department switching is operating with line-rate performance. -> **PASS**

---

### Test Case 4: Inter-Departmental Connectivity - Administration to Restaurant
- **Source:** `Admin-PC1` (`192.168.1.103`)  
- **Target:** `Restaurant-PC1` (`192.168.1.105`)  
- **Path Traversed:** `Admin-PC1` -> `ADMIN-SW` -> `HOTEL-MAIN-SW` -> `RESTAURANT-SW` -> `Restaurant-PC1`
- **Console Log:**
  ```cmd
  PC> ping 192.168.1.105
  Pinging 192.168.1.105 with 32 bytes of data:
  Reply from 192.168.1.105: bytes=32 time=1ms TTL=128
  Reply from 192.168.1.105: bytes=32 time<1ms TTL=128
  Reply from 192.168.1.105: bytes=32 time<1ms TTL=128
  Reply from 192.168.1.105: bytes=32 time<1ms TTL=128
  Ping statistics for 192.168.1.105:
      Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
  ```
- **Conclusion:** Successful direct inter-departmental communication. -> **PASS**

---

### Test Case 5: Inter-Departmental Connectivity - Guest Services to Reception
- **Source:** `GuestServices-PC1` (`192.168.1.107`)  
- **Target:** `Reception-PC1` (`192.168.1.101`)  
- **Console Log:**
  ```cmd
  PC> ping 192.168.1.101
  Pinging 192.168.1.101 with 32 bytes of data:
  Reply from 192.168.1.101: bytes=32 time=1ms TTL=128
  Reply from 192.168.1.101: bytes=32 time<1ms TTL=128
  Reply from 192.168.1.101: bytes=32 time<1ms TTL=128
  Reply from 192.168.1.101: bytes=32 time<1ms TTL=128
  Ping statistics for 192.168.1.101:
      Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
  ```
- **Conclusion:** Seamless connectivity between concierge and front desk. -> **PASS**

---

### Test Case 6: Centralized FTP Service Authentication
- **Objective:** Verify credentials and permission handling for multiple department roles.
- **Test Accounts Verified:**
  - `reception` / `recep123` -> 230 User logged in -> **PASS**
  - `admin` / `admin123` -> 230 User logged in -> **PASS**
  - `restaurant` / `rest123` -> 230 User logged in -> **PASS**
  - `guest` / `guest123` -> 230 User logged in -> **PASS**
  - `cisco` / `cisco` -> 230 User logged in -> **PASS**
  - `invalid_user` / `wrong` -> 530 User cannot log in -> **PASS** (Security rejected)

---

### Test Case 7: Hotel Document Upload Workflow
- **Source Workstation:** `Reception-PC1` (`192.168.1.101`)  
- **File Uploaded:** `Guest_Information.txt` / `Daily_Reports.txt`  
- **Session Log:**
  ```cmd
  PC> ftp 192.168.1.10
  Connected to 192.168.1.10.
  220 Welcome to Hotel FTP Server.
  User (192.168.1.10:(none)): reception
  331 Password required for reception.
  Password:
  230 User logged in.
  ftp> put Guest_Information.txt
  200 PORT command successful.
  150 Opening BINARY mode data connection for Guest_Information.txt.
  226 Transfer complete.
  ftp: 312 bytes sent in 0.02 seconds.
  ftp> quit
  221 Goodbye.
  ```
- **Conclusion:** Upload completed with standard RFC 959 Code 226 confirmation. -> **PASS**

---

### Test Case 8: Cross-Department Document Retrieval (Download)
- **Source Workstation:** `Admin-PC1` (`192.168.1.103`)  
- **File Downloaded:** `Guest_Information.txt` and `Restaurant_Menu.txt`  
- **Session Log:**
  ```cmd
  PC> ftp 192.168.1.10
  Connected to 192.168.1.10.
  220 Welcome to Hotel FTP Server.
  User (192.168.1.10:(none)): admin
  331 Password required for admin.
  Password:
  230 User logged in.
  ftp> get Guest_Information.txt
  200 PORT command successful.
  150 Opening BINARY mode data connection for Guest_Information.txt.
  226 Transfer complete.
  ftp: 312 bytes received in 0.01 seconds.
  ftp> quit
  ```
- **Conclusion:** Administration retrieved the updated guest file generated by Reception. Document sharing across departments verified. -> **PASS**

---

### Test Case 9: Packet Tracer File Structure & Reopen Integrity
- **Objective:** Ensure the compiled `.pkt` file adheres to Cisco's proprietary schema, Twofish cryptographic format, and container GUID hierarchy.
- **Verification Engine:** Cryptographic verification tool (`Unpacket` & `audit_final2.py`).
- **Results:**
  - File size: `75,571 bytes`.
  - Cryptographic deciphering: 100% successful.
  - XML parsing: Root `<PACKETTRACER5_5>` loaded without errors.
  - Device count: 16 devices found (1 Router, 5 Switches, 1 Server, 8 PCs, 1 Power Distribution Device).
  - Links: 14 Copper Straight-Through links validly mapped between ports. -> **PASS**

---

### Test Case 10: Persistent Configuration Audit
- **Objective:** Verify that IP addresses, default gateways, subnet masks, and FTP services remain fully configured after saving and reopening.
- **Audit Findings:**
  - `HOTEL-ROUTER` GigabitEthernet0/0: `192.168.1.1/24` intact.
  - `HOTEL-FTP-SERVER` FastEthernet0: `192.168.1.10/24`, Gateway `192.168.1.1` intact.
  - All 8 PCs: Static IPs `192.168.1.101` through `192.168.1.108` intact.
  - `PORT_DHCP_ENABLE: false` on all endpoints.
  - FTP Accounts: All 5 accounts retained with complete permission sets.
  - FTP Server storage: All 4 hotel `.txt` documents present and readable. -> **PASS**

---

## 4. Final Quality Assurance Sign-Off

- **Lead Network Engineer:** Yash Vijay Kshatriya  
- **Compliance Score:** **100% / 100%**  
- **Recommendation:** Production-ready for college laboratory submission, viva demonstration, and technical viva defense.
