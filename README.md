# SOC-Home-Lab

# Active Directory & Splunk DFIR Home Lab

A simulated enterprise network built to practice **Digital Forensics & Incident Response (DFIR)**, **SOC monitoring**, and **detection engineering**. This lab demonstrates end-to-end attack simulation, endpoint telemetry collection via Sysmon, and centralized log analysis in Splunk.

---

## 📋 Table of Contents
## 1. <a href="splunk server/splunk_server_setup.md"> Setup a splunk server </a>
## 2. <a href="Target machine/splunk_and_sysmon_windows11.md">Setup splunk and sysmon on Target Machine </a>
## 3. <a href="Target machine/splunk_universal_forwarder_sysmon_configuration_guide.md"> Configure Splunk Universal Forwarder & Sysmon on Target Machine </a>
## 4. <a href="windows server/windows_server_2025_splunk_sysmon.md"> Setup splunk and sysmon on Windows Server </a> 
## 5. <a href="windows server/windows_server_active_directory_config_and_install.md"> Install and configure Active Directory on Windows Server </a>
## 6. <a href="Target machine/join_target_machine_to_windows_server_2025.md"> Join Target Machine to Windows Server Domain </a>
## 7. <a href="Kali Linux/kali-linux-rdp-brute-force-splunk-detection-lab.md"> Brute force attack using Kali Linux </a> 
---

## 🏗 Architecture Overview

<a href ="Active Directory.drawio.png"> Network Architecture Diagram </a>


The environment operates on an isolated internal subnet (`192.168.10.0/24`) routed through a virtual switch and gateway to simulate a corporate Active Directory domain (**My DFIR**).

* **Telemetry Flow:** Endpoint activity on the Windows machines is enriched using **Sysmon** and shipped in real time to the **Splunk Enterprise** server via the **Splunk Universal Forwarder**.
* **Adversary Simulation:** An attacker node (**Kali Linux**) resides on the same subnet to execute reconnaissance, credential access, and lateral movement techniques.

---

## 🖥 Network & Host Specifications

* **Domain:** `My DFIR`
* **Subnet:** `192.168.10.0/24`

| Host / Component | OS / Platform | IP Address | Role & Installed Tools |
| :--- | :--- | :--- | :--- |
| **Domain Controller**(ADDC01) | Windows Server | `192.168.10.7` | Active Directory Domain Services (AD DS), DNS, Splunk Universal Forwarder |
| **SIEM Server** (Splunk) | Linux  | `192.168.10.10` | Splunk Enterprise (Indexer & Search Head) |
| **Client Workstation** (Target) | Windows 11 | `DHCP` | Domain-joined endpoint, Sysmon, Splunk Universal Forwarder |
| **Attacker Machine**(Kali) | Kali Linux | `192.168.10.250` | Red team / adversary simulation tools (Nmap, Impacket, Metasploit, etc.) |

---

## ⚙️ Lab Setup & Configuration

### 1. Active Directory & Endpoint Setup
* Configured Windows Server as the Domain Controller for `My DFIR` and joined the Windows 11 workstation to the domain.
* Deployed **Sysmon** on Windows hosts using a customized configuration (e.g., SwiftOnSecurity / Olaf Hartong) to capture granular process creation, network connections, and registry modifications.

### 2. Splunk SIEM & Log Ingestion
* Installed **Splunk Enterprise** on `192.168.10.10` and configured receiving on port `9997`.
* Installed the **Splunk Universal Forwarder** on the Windows 11 client and Domain Controller.
* Configured `inputs.conf` to forward `WinEventLog:Security`, `WinEventLog:System`, `WinEventLog:Application`, and `Microsoft-Windows-Sysmon/Operational` logs.

---

## 🎯 Attack Scenarios & Detections

### Scenario 1: Brute Force / Password Spraying
* **Technique:** MITRE ATT&CK T1110 (Brute Force)
* **Execution:** Simulated failed login attempts against domain accounts from `192.168.10.250`.
* **Detection (SPL):**
```spl
index=windows EventCode=4625 
| stats count by TargetUserName, IpAddress, WorkstationName 
| where count > 5
```

### Scenario 2: Suspicious Process Execution (Encoded PowerShell)
* **Technique:** MITRE ATT&CK T1059.001 (PowerShell)
* **Execution:** Executed an obfuscated payload on the Windows 11 client.
* **Detection (SPL):**
```spl
index=sysmon EventCode=1 Image="*\\powershell.exe" CommandLine="*-enc*"
| table _time, host, User, ParentImage, CommandLine
```



---

## 💡 Key Takeaways
* Gained hands-on experience deploying and configuring a centralized SIEM pipeline from scratch.
* Learned how to tune Sysmon configurations to balance visibility against log noise.
* Developed practical skills translating MITRE ATT&CK techniques into actionable Splunk SPL detection queries.

