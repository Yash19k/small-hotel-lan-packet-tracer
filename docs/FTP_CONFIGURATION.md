# CENTRALIZED FTP SERVER CONFIGURATION & DEMONSTRATION GUIDE

**Project Title:** Small Hotel Management Local Area Network  
**Service:** Centralized File Transfer Protocol (FTP) Document Sharing  
**Server Hostname:** `HOTEL-FTP-SERVER`  
**IP Address:** `192.168.1.10` | **Subnet:** `255.255.255.0` | **Gateway:** `192.168.1.1`  
**Cabling:** Connected via Copper Straight-Through to `HOTEL-MAIN-SW` Port `FastEthernet0/10`  

---

## 1. Overview of Centralized Document Sharing

In a traditional un-networked hotel, departments (Reception, Administration, Restaurant, Guest Services) operate as isolated data silos. Guest check-in slips, meal vouchers, and daily booking audits are transferred using paper records or flash drives. This leads to delayed billing, lost bookings, and administrative inefficiency.

The **Centralized Hotel FTP Server** solves this problem by providing an always-on, high-speed document repository accessible by all departmental workstations over the common LAN.

```
       [ Reception Desk ]                         [ Administration Office ]
         (192.168.1.101)                               (192.168.1.103)
                \                                             /
                 \                                           /
                  v                                         v
            (ftp> put Guest_Info.txt)              (ftp> get Guest_Info.txt)
                     \                                   /
                      +--> [ CENTRAL FTP SERVER ] <-----+
                              (192.168.1.10)
                               Port 21 (FTP)
                                     ^
                                     |
                          (ftp> put Menu.txt)
                                     |
                           [ Restaurant Counter ]
                              (192.168.1.105)
```

---

## 2. FTP User Account Database & Permissions

The FTP service is configured with individual departmental credentials. Each account possesses specific file permissions to read, write, delete, rename, and list files:

| Username | Password | Department / Role | Permissions | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`admin`** | `admin123` | Hotel Administration | **`R W D N L`** | Full administrative rights (Read, Write, Delete, Rename, List). |
| **`reception`** | `recep123` | Front Desk Reception | **`R W D N L`** | Upload guest check-in slips, view bookings, list files. |
| **`restaurant`**| `rest123` | Kitchen & Restaurant | **`R W D N L`** | Upload food menus, order sheets, and daily restaurant sales. |
| **`guest`** | `guest123` | Guest Services & Concierge | **`R W D N L`** | Download guest profiles and restaurant menus for in-house guests.|
| **`cisco`** | `cisco` | Master Cisco Lab Admin | **`R W D N L`** | Default Packet Tracer verification account. |

*Permission Key:*  
- **R (Read):** Allows downloading files (`get <filename>`).  
- **W (Write):** Allows uploading files (`put <filename>`).  
- **D (Delete):** Allows deleting files (`delete <filename>`).  
- **N (Rename):** Allows renaming existing files.  
- **L (List):** Allows viewing directory listings (`dir`).  

---

## 3. Pre-loaded Hotel Documents

The server comes pre-populated with four essential hotel operational text files:

### 3.1. `Guest_Information.txt`
```text
=====================================================
       GRAND HORIZON HOTEL - GUEST INFORMATION
=====================================================
GUEST ID : GH-2026-0891
NAME     : Alexander Wright
ROOM NO  : 304 (Deluxe Suite)
CHECK-IN : 2026-11-01 14:00
CHECK-OUT: 2026-11-05 11:00
CONTACT  : +1-555-019-2834
STATUS   : CHECKED-IN
SPECIAL  : Non-smoking room, high floor, extra pillow.
=====================================================
```

### 3.2. `Hotel_Booking_Records.txt`
```text
=====================================================
       HOTEL BOOKING & RESERVATION MASTER LOG
=====================================================
DATE       | BOOKING ID | GUEST NAME      | ROOM | NIGHTS
2026-11-01 | BK-1002    | Sarah Jenkins   | 102  | 3
2026-11-01 | BK-1003    | Michael Chang   | 205  | 1
2026-11-01 | BK-1004    | Elena Rostova   | 410  | 5
2026-11-01 | BK-1005    | David Miller    | 304  | 4
TOTAL OCCUPANCY RATE: 87.5%
=====================================================
```

### 3.3. `Restaurant_Menu.txt`
```text
=====================================================
     LA ROTISSERIE - HOTEL RESTAURANT DAILY MENU
=====================================================
[APPETIZERS]
- Truffle Mushroom Soup ................ $14.00
- Mediterranean Bruschetta .............. $12.00

[MAIN COURSES]
- Grilled Atlantic Salmon ............... $28.50
- Prime Aged Ribeye Steak (10oz) ........ $34.00
- Wild Mushroom Risotto ................. $22.00

[DESSERTS & BEVERAGES]
- Classic Tiramisu ...................... $10.00
- Artisanal Espresso .................... $ 4.50
=====================================================
```

### 3.4. `Daily_Reports.txt`
```text
=====================================================
      HOTEL DAILY OPERATIONS & REVENUE REPORT
=====================================================
REPORTING DATE: 2026-11-01
SHIFT         : MORNING & AFTERNOON AUDIT

1. RECEPTION:
   - Check-ins processed: 18
   - Check-outs processed: 14
   - Walk-in inquiries: 6

2. RESTAURANT:
   - Breakfast covers: 64
   - Lunch covers: 42
   - Total F&B Sales: $3,420.00

3. ADMINISTRATION SUMMARY:
   - Daily Revenue Total: $12,850.00
   - Outstanding Accounts: $0.00
   - Audit Status: RECONCILED & BALANCED
=====================================================
```

---

## 4. Step-by-Step Live Viva Demonstration Procedure

Follow these exact steps inside Cisco Packet Tracer to demonstrate the centralized file-sharing feature during your college viva examination.

### Step 4.1: Test Ping Connectivity to FTP Server
1. Click on **Reception-PC1** (Front Desk).
2. Open the **Desktop** tab -> Click **Command Prompt**.
3. Verify network reachability to the FTP server:
   ```cmd
   PC> ping 192.168.1.10
   ```
4. Output shows `Reply from 192.168.1.10: bytes=32 time<1ms TTL=128` (4 received, 0 lost).

---

### Step 4.2: Upload a File from Reception
1. On **Reception-PC1**, open the **Text Editor** application under the **Desktop** tab.
2. Type the following sample content:
   ```text
   VIP Guest Arrival Notice:
   Ambassador VIP arriving at 17:00. Prepare Presidential Suite 501.
   ```
3. Click **File -> Save As**, and name the file `VIP_Notice.txt`.
4. Open the **Command Prompt** on **Reception-PC1** and connect to the FTP server:
   ```cmd
   PC> ftp 192.168.1.10
   Connected to 192.168.1.10.
   220 Welcome to Hotel FTP Server.
   User (192.168.1.10:(none)): reception
   331 Password required for reception.
   Password: recep123
   230 User logged in.
   ```
5. Upload the document to the server:
   ```cmd
   ftp> put VIP_Notice.txt
   200 PORT command successful.
   150 Opening BINARY mode data connection for VIP_Notice.txt.
   226 Transfer complete.
   ftp: 78 bytes sent in 0.01 seconds.
   ```
6. Verify that the file is visible in the server's directory listing:
   ```cmd
   ftp> dir
   200 PORT command successful.
   150 Opening ASCII mode data connection for file list.
   Guest_Information.txt
   Hotel_Booking_Records.txt
   Restaurant_Menu.txt
   Daily_Reports.txt
   VIP_Notice.txt
   226 Transfer complete.
   ftp> quit
   221 Goodbye.
   ```

---

### Step 4.3: Download and Inspect the File from Administration
1. Click on **Admin-PC1** (Manager Desk).
2. Open **Desktop** tab -> Click **Command Prompt**.
3. Connect to the FTP server using administrative credentials:
   ```cmd
   PC> ftp 192.168.1.10
   Connected to 192.168.1.10.
   220 Welcome to Hotel FTP Server.
   User (192.168.1.10:(none)): admin
   331 Password required for admin.
   Password: admin123
   230 User logged in.
   ```
4. Download the newly uploaded VIP notice and the daily report:
   ```cmd
   ftp> get VIP_Notice.txt
   200 PORT command successful.
   150 Opening BINARY mode data connection for VIP_Notice.txt.
   226 Transfer complete.

   ftp> get Daily_Reports.txt
   200 PORT command successful.
   150 Opening BINARY mode data connection for Daily_Reports.txt.
   226 Transfer complete.
   ftp> quit
   ```
5. View the downloaded file on Admin-PC1's local drive:
   ```cmd
   PC> dir
   VIP_Notice.txt
   Daily_Reports.txt
   ```
   Or open **Text Editor** on Admin-PC1 and open `VIP_Notice.txt` to read the notice.

---

## 5. FTP Command Quick Reference Table

| Command | Syntax | Action in Packet Tracer |
| :--- | :--- | :--- |
| **`ftp`** | `ftp 192.168.1.10` | Establishes a TCP control connection to the FTP server on Port 21. |
| **`dir`** | `dir` | Displays the list of all files stored on the remote server. |
| **`get`** | `get <filename>` | Downloads a file from the FTP server to the local PC filesystem. |
| **`put`** | `put <filename>` | Uploads a local file from the PC to the centralized FTP server. |
| **`delete`**| `delete <filename>` | Deletes an authorized file from the FTP server. |
| **`quit`** | `quit` | Closes the FTP session and returns to the PC command prompt. |
