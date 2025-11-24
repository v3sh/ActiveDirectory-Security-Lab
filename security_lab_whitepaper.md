# **Master Laboratory Manual: Active Directory Security & Vulnerability Management**

**Author:** Vignesh Ravichandran **Role:** Offensive Security Researcher & Security Analyst **Environment:** Hypervisor-based Virtual Network (VirtualBox)

---

## **Module 1: Infrastructure & Virtualization**

### **1.1 Concepts & Terminology**

* **Hypervisor (Type 2):** Software (VirtualBox) that creates "virtual hardware" on your physical computer. It allows you to run Windows and Linux simultaneously without rebooting.  
* **ISO Image:** A digital file representing a CD/DVD. We use these to install operating systems into the virtual machines.  
* **NAT Network:** A specific networking mode where the Hypervisor acts as a router. It creates a private sub-network (like `10.0.2.0/24`) for the VMs. This isolates dangerous lab traffic from your home Wi-Fi but still allows the VMs to access the internet via your host machine.

### **1.2 Detailed Execution: Network Construction**

**Goal:** Create the digital "wires" that connect our future servers and attackers.

1. Open **VirtualBox**.  
2. Navigate to **File** \> **Tools** \> **Network Manager**.  
3. Click the **Create** button.  
   * *Action:* A new entry named `NatNetwork` appears.  
4. **Configuration:**  
   * **IPv4 Prefix:** Ensure it is `10.0.2.0/24`.  
   * **DHCP:** Uncheck **Enable DHCP Server**.  
   * *Why?* We want to force ourselves to manually assign IP addresses. This builds muscle memory for network engineering.  
5. Click **Apply**.

---

## **Module 2: The Identity Backbone (Windows Server)**

### **2.1 Concepts & Terminology**

* **Domain Controller (DC):** The most critical server in an enterprise. It holds the database (`ntds.dit`) of all usernames and passwords. If you hack the DC, you own the company.  
* **Forest:** The top-level container for a company's network identity. We will name ours `lab.local`.  
* **DNS (Domain Name System):** The phonebook of the internet. In Active Directory, computers find the DC by asking DNS. Therefore, the DC *must* also be the DNS server.

### **2.2 Detailed Execution: Building the DC**

#### **Step A: Virtual Hardware Creation**

1. Click **New** in VirtualBox. Name: `DC01`.  
2. **ISO:** Select your **Windows Server 2022** ISO.  
3. **Crucial Step:** Check **Skip Unattended Installation**. (We want to configure it manually).  
4. **Hardware:** 2 CPUs, 4GB RAM.  
5. **Network:** Right-click the new VM \> **Settings** \> **Network**. Change "Attached to" to **NAT Network**. Select `NatNetwork`.

#### **Step B: OS Installation**

1. Start the VM.  
2. **Selection:** Choose "Windows Server 2022 Standard Evaluation (**Desktop Experience**)".  
   * *Why?* If you miss "Desktop Experience," you get a command-line only server (Core), which is too advanced for this lab.  
3. Install and set the Administrator password to `Password123!`.

#### **Step C: Network Configuration (Static IP)**

1. Log in. Open **Server Manager** \> **Local Server**.  
2. Click the Ethernet link (e.g., `Ethernet0`). Right-click the adapter \> **Properties**.  
3. Select **IPv4** \> **Properties**.  
4. **Set Static IP:**  
   * **IP:** `10.0.2.5` (This serves as the Anchor for the whole network).  
   * **Subnet:** `255.255.255.0`  
   * **Gateway:** `10.0.2.1` (VirtualBox's router).  
   * **DNS:** `127.0.0.1` (Loopback).  
   * *Why Loopback?* Because *this* server will be the DNS server. It should ask itself for answers.

#### **Step D: Promotion to Domain Controller**

1. In **Server Manager**, click **Manage** \> **Add Roles and Features**.  
2. Click Next until "Server Roles." Check **Active Directory Domain Services**. Click **Add Features**.  
3. Click **Install**. Wait.  
4. **The Promotion:** Click the **Yellow Flag** notification icon (top right). Click **Promote this server to a domain controller**.  
5. Select **Add a new forest**. Root Domain Name: `lab.local`.  
6. Click Next through defaults and **Install**. The server will reboot.  
   * *Analysis:* During this reboot, Windows transforms from a standalone server into the "Boss" of the network.

---

## **Module 3: The Victim Client (Windows 11\)**

### **3.1 Concepts & Terminology**

* **Domain Join:** The process of linking a regular computer to the Domain Controller. Once joined, you can log in with domain credentials (`lab\Administrator`) instead of just local ones.

### **3.2 Detailed Execution: Client Setup**

#### **Step A: Installation**

1. Create a VM named `Win11_Client`. Use the **Windows 11 Enterprise** ISO.  
2. Set Network to **NAT Network**. Install Windows.

#### **Step B: The DNS Pointer (Crucial)**

1. Log in. Go to **Network Settings** \> **Ethernet** \> **IP Assignment**.  
2. **Set Static IP:**  
   * **IP:** `10.0.2.10`  
   * **DNS Server:** `10.0.2.5`  
   * *Why?* If we don't point DNS to `10.0.2.5`, this computer cannot find `lab.local`.

#### **Step C: Joining the Domain**

1. Right-click Start \> **System** \> **Domain or Workgroup**.  
2. Click **Change**. Select **Domain**. Type `lab.local`.  
3. **Authentication:** It asks for permission. Enter `Administrator` / `Password123!`.  
4. Result: "Welcome to the lab.local domain." Restart.

---

## **Module 4: The Attacker (Kali Linux Networking)**

### **4.1 Concepts & Terminology**

* **DHCP vs. Static:** DHCP is automatic IP assignment. In our lab, DHCP failed (the "Roadblock"). We switched to Static to manually define our identity.  
* **DNS Resolution:** Translating `google.com` to `142.250.x.x`. Without this, you cannot browse the web.

### **4.2 Detailed Execution: Fixing the "Network Unreachable"**

#### **Step A: Stop the Automation**

Open Terminal. Run:  
Bash  
sudo systemctl stop NetworkManager  
sudo systemctl disable NetworkManager

1.   
   * *Why?* This service was fighting our manual changes. We killed it.

#### **Step B: Manual Configuration**

1. Edit the network file: `sudo nano /etc/network/interfaces`.

Add:  
Bash  
allow-hotplug eth0  
iface eth0 inet static  
address 10.0.2.50  
netmask 255.255.255.0  
gateway 10.0.2.1

2.   
3. Start the networking service: `sudo systemctl start networking` and `sudo ifup eth0`.

#### **Step C: Fixing DNS**

1. Edit resolver: `sudo nano /etc/resolv.conf`.  
2. Add: `nameserver 8.8.8.8`.  
3. Test: `ping google.com`. Success.

---

## **Module 5: Offensive Operations (Red Team)**

### **5.1 Attack A: Kerberoasting**

**Concept:** In Active Directory, users request "Tickets" to access services (like SQL). These tickets are encrypted with the Service Account's password. If we ask for a ticket, the DC *gives* it to us. We can then try to crack that encryption offline to retrieve the password.

**Execution:**

1. **Prep:** On DC (`10.0.2.5`), create user `svc_sql`.  
2. **Vulnerabilize:** Run `setspn -A MSSQL/lab.local:1433 svc_sql`. This makes the account attackable.  
3. **Fix Time Skew:** Kali and DC clocks must match. On DC, sync time via Settings.

**The Attack (Kali):**  
Bash  
impacket-GetUserSPNs lab.local/Administrator:Password123\! \-dc-ip 10.0.2.5 \-request

4.   
5. **Result:** We stole the password hash (`$krb5tgs$...`).

### **5.2 Attack B: Lateral Movement**

**Concept:** Moving from one compromised machine to another. We use the stolen credentials to jump from Kali to the Windows Client.

**Execution:**

1. **Tool:** `impacket-smbexec`.  
   * *Why?* It executes commands over the SMB (File Sharing) protocol without uploading malware files, making it stealthy.

**The Command (with Zsh fix):**  
Bash  
impacket-smbexec 'lab.local/Administrator:Password123\!@10.0.2.10'

2.   
3. **Result:** A remote shell (`C:\Windows\system32>`) appears. We now own the client.

---

## **Module 6: Defensive Operations (Blue Team Audit)**

### **6.1 Concepts & Terminology**

* **Vulnerability Management:** The continuous cycle of finding, prioritizing, and fixing software bugs.  
* **Credentialed Scan:** Logging into a machine to check internal files (Registry/DLLs). This is the "Gold Standard" of auditing.  
* **Defense in Depth:** The idea that multiple layers of security (Firewall \+ Services \+ Policies) protect a system.

![Image of Vulnerability Management Lifecycle][image1]  
Shutterstock

### **6.2 Detailed Execution: The "Auth: Fail" Troubleshooting**

**The Problem:** Nessus failed to log in. We had to peel back Windows security layers one by one on the **Windows Client (`10.0.2.10`)**.

#### **Step A: Network Layer**

* **Action:** Turn **OFF** Windows Defender Firewall.  
* **Why:** To open Port 445 (SMB) so Nessus can connect.

#### **Step B: Application Layer**

* **Action:** Set **Remote Registry** service to **Automatic/Start**.  
* **Why:** Nessus needs this service to read the list of installed software.

#### **Step C: Authorization Layer (UAC Bypass)**

* **Action:** `reg add HKLM\...\System /v LocalAccountTokenFilterPolicy /d 1 /f`  
* **Why:** This tells Windows, "Do not strip administrative privileges from network logins." Without this, we are Admin in name only.

#### **Step D: Protocol Layer (NTLM)**

* **Action:** `gpedit.msc` \> Restrict NTLM Incoming \> **Disable**.  
* **Why:** Nessus uses NTLM authentication. If Windows blocks NTLM, Nessus cannot log in.

### **6.3 The Final Audit**

1. **Install Vulnerability:** We installed an old version of **7-Zip** (v18.06) on the client.  
2. **Run Scan:** Launched Nessus "Credentialed Scan."  
3. **Result:** Nessus authenticated (**Auth: PASS**) and flagged 7-Zip as a **Critical Vulnerability (CVSS 9.8)**.  
4. **Analysis:** We prioritized this for immediate patching because a 9.8 score means it is remotely exploitable with no user interaction.

---

## **7\. Final Conclusion**

By completing this lab, we did not just "run tools." We engineered an entire enterprise network, debugged protocol-level conflicts (Kerberos Time Skew, NTLM Blocking), and successfully executed both Red Team attacks and Blue Team audits. This provides the practical foundation required for a role in Security Operations.
