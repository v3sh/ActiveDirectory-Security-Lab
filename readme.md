# **🔐 Active Directory Security Lab: Red Team and Blue Team Operations**

This project documents the design, deployment, attack simulation, and vulnerability management of a standalone Windows Active Directory (AD) environment. It demonstrates foundational skills in network engineering, offensive security (Kerberoasting, Lateral Movement), and defensive auditing (Credentialed Scanning).

Author: Vignesh Ravichandran  
Role: Security Analyst  
Environment: VirtualBox, Windows Server 2022 (DC), Windows 11 (Client), Kali Linux

## **1\. Project Overview & Architecture**

The lab environment was constructed on a private NAT Network (10.0.2.0/24) to simulate a secure, isolated enterprise network.

| Component | IP Address | Role | Key Function |
| :---- | :---- | :---- | :---- |
| **DC01** | 10.0.2.5 | Domain Controller | Hosts the lab.local domain and DNS services. |
| **Win11\_Client** | 10.0.2.10 | Domain Member | Target for lateral movement and blue team auditing. |
| **Kali Linux** | 10.0.2.50 | Attacker Machine | Used for penetration testing tools (impacket suite, nmap). |

## **2\. Technical Challenges & Solutions**

The most critical aspect of this lab was **troubleshooting protocol and policy conflicts**—a real-world security engineering skill.

| Challenge | Module | Root Cause | Solution Demonstrated |
| :---- | :---- | :---- | :---- |
| **Kerberos Time Skew** | Offensive | Kali's clock was desynced from the DC, causing TGS tickets to be rejected. | Manually synchronized Windows Server time to an external NTP source. |
| **Nessus Authentication Fail** | Defensive | Windows 11's default UAC and NTLM policy silently blocked the authenticated scan login. | Disabled NTLM restrictions via gpedit.msc and set the LocalAccountTokenFilterPolicy registry key. |
| **Lateral Movement Evasion** | Offensive | Antivirus blocked the creation of a remote service (psexec technique). | Pivoted to impacket-smbexec, a stealthier technique using temporary batch files to bypass EDR/AV service monitoring. |

## **3\. Offensive Operations (Red Team)**

### **Kerberoasting Attack**

1. A service account (svc\_sql) was created and assigned an SPN.  
2. Used impacket-GetUserSPNs to request and capture the TGS ticket, which is encrypted with the service account's NTLM password hash.  
3. The hash was successfully extracted for offline cracking (proving access to the hash).  
   * **Command:** impacket-GetUserSPNs lab.local/User:Password123\! \-request

### **Lateral Movement**

1. Used the compromised Administrator credentials.  
2. Executed remote commands on the client machine via the SMB protocol.  
3. A remote shell was established on the Windows 11 client.  
   * **Command:** impacket-smbexec 'lab.local/Administrator:Password123\!@10.0.2.10'

## **4\. Defensive Operations (Blue Team)**

### **Credentialed Vulnerability Audit**

1. **Preparation:** Systematically disabled UAC token filtering and NTLM restrictions on the target client to enable a **credentialed scan** (the gold standard for auditing).  
2. **Vulnerability:** Installed an outdated version of VLC Media Player and 7 Zip.  
3. **Scanning:** Launched a Credentialed Scan using **Tenable Nessus**.  
4. **Result:** The scan successfully authenticated (Auth: PASS) and flagged the vulnerable software as a **Critical** finding (CVSS 9.8), demonstrating the ability to accurately prioritize patches.

## **📄 Documentation**

For a full, step-by-step breakdown of the network construction, command execution, and deep analysis of all protocols and policies, please see the complete technical whitepaper:

* [**security\_lab\_whitepaper.md**](https://www.google.com/search?q=security_lab_whitepaper.md) (The full lab report)

## **📸 Screenshots**

See the Screenshots/ directory for visual proof of:

* Static IP configurations.  
* The Domain Join process.  
* Successful hash extraction (Kerberoasting).  
* The remote shell (smbexec).  
* The final Nessus scan result (Auth: PASS and Critical Finding).