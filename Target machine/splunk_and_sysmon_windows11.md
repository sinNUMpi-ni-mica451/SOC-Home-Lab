# Splunk Universal Forwarder and Sysmon Setup on Windows 11

## Project Overview
This project documents the deployment and configuration of a Windows 11 endpoint within a virtualized cybersecurity lab environment. The objective is to establish centralized log collection and advanced endpoint telemetry by connecting a Windows 11 target machine to an Ubuntu-based Splunk Enterprise SIEM server (`192.168.10.10`). 

By deploying **Microsoft Sysmon** (System Monitor) with a modular configuration alongside the **Splunk Universal Forwarder**, this setup captures granular system activities—such as process creation, network connections, and registry modifications and forwards them to Splunk for real-time monitoring, threat hunting, and incident response.

---

## Phase 1: Windows 11 Virtual Machine Provisioning
Before installing monitoring agents, a dedicated Windows 11 target virtual machine must be prepared in Oracle VirtualBox.

1. **Create the Virtual Machine:**
   * Open VirtualBox and create a new VM named `Windows 11`.
   * Point the ISO Image path to your Windows 11 installation media (`Windows11_Client_x64...iso`).
   * Ensure **Proceed with Unattended Installation** is unchecked so you can manually configure local accounts and privacy settings.
2. **Allocate Virtual Hardware:**
   * Assign **4096 MB (4 GB)** of Base Memory and **3 CPUs** to ensure smooth OS and agent performance.
   * Keep **Use EFI** checked (required for Windows 11).
3. **Configure Virtual Storage:**
   * Create a new VirtualBox Disk Image (`.vdi`) with a dynamically allocated size of **80.00 GB**.
4. **Initial OS Setup (OOBE):**
   * During the Windows 11 setup wizard, create a local administrator account named `TargetAdmin` (select domain join/local account options rather than a Microsoft online account).
   * Toggle **off** all telemetry and privacy settings (e.g., Personalized offers, location, diagnostic data) to reduce background noise in your lab logs.

---

## Phase 2: Network Configuration
To ensure reliable communication between the Windows 11 target and the Splunk server without DHCP lease changes or IP conflicts, assign a static IPv4 address.

1. Open **Network Connections** (`ncpa.cpl`) on the Windows 11 VM, right-click the active Ethernet adapter, and select **Properties**.
2. Select **Internet Protocol Version 4 (TCP/IPv4)** and click **Properties**.
3. Configure the static network parameters:
   * **IP address:** `192.168.10.100`
   * **Subnet mask:** `255.255.255.0`
   * **Default gateway:** `192.168.10.1`
   * **Preferred DNS server:** `8.8.8.8`
4. Click **OK** to apply the settings.

---

## Phase 3: Verifying & Troubleshooting Splunk Server Connectivity
Before installing the forwarder, verify that the Windows 11 endpoint can reach the Splunk Enterprise web interface (`192.168.10.10:8000`).

1. **Test via Browser:**
   * Open a web browser on Windows 11 and navigate to `192.168.10.10:8000`.
   * *Troubleshooting:* If the browser displays `ERR_CONNECTION_REFUSED` ("can't reach this page"), verify network connectivity in PowerShell:
     ```powershell
     Test-NetConnection -ComputerName 192.168.10.10 -Port 8000
     ```
   * If `PingSucceeded` is `True` but `TcpTestSucceeded` is `False`, the network path is healthy, meaning the Splunk service is either stopped or blocked by a firewall on the server.
2. **Start Splunk & Configure Firewall (On the Ubuntu Splunk Server):**
   * Check the Splunk daemon status:
     ```bash
     sudo /opt/splunk/bin/splunk status
     ```
   * If `splunkd` is not running, start the service:
     ```bash
     sudo /opt/splunk/bin/splunk start
     ```
   * Verify that Splunk is actively listening on port `8000`:
     ```bash
     sudo ss -tulnp | grep :8000
     ```
   * Allow incoming traffic on port `8000` through the Uncomplicated Firewall (`ufw`) and enable Splunk to start automatically on boot:
     ```bash
     sudo ufw allow 8000/tcp
     sudo /opt/splunk/bin/splunk enable boot-start
     ```
3. **Access the Web UI:**
   * Return to the Windows 11 browser and explicitly navigate to **`http://192.168.10.10:8000`** (using `http://` instead of `https://` avoids `ERR_SSL_PROTOCOL_ERROR` on default Splunk installations).
   * Log in using your Splunk administrator credentials.

---

## Phase 4: Installing the Splunk Universal Forwarder
The Splunk Universal Forwarder is a lightweight agent responsible for collecting logs from the Windows 11 machine and shipping them to the Splunk indexer.

1. **Download the Installer:**
   * On the Windows 11 VM, visit the [Splunk Universal Forwarder Download Page](https://www.splunk.com/en_us/download.html) and download the **Windows 64-bit `.msi`** installer.
   * *Alternative:* If internet access is restricted in your isolated lab network, download the `.msi` on your host machine and transfer it via a VirtualBox Shared Folder (e.g., `\\VBoxSvr\splunk_forwarder`).
    * <a href = "https://github.com/sinNUMpi-ni-mica451/System-Administration/blob/main/Extras/virtualbox_shared_folder_guide.md"> View my shared folder guide </a>
   
2. **Run the Setup Wizard:**
   * Launch the `.msi` installer and check the box to **Accept the License Agreement**.
   * Ensure **An on-premises Splunk Enterprise instance** is selected, then click **Next**.
3. **Create Forwarder Credentials:**
   * Enter an administrator username (e.g., `admin`) and set a strong password (or check **Generate random password**). Click **Next**.
4. **Configure Deployment & Receiving Indexer:**
   * **Deployment Server:** Leave blank and click **Next** (optional for small lab environments).
   * **Receiving Indexer:** Enter the Splunk server's IP address and default receiving port:
     * **Hostname or IP:** `192.168.10.10`
     * **Port:** `9997`
5. **Complete Installation:**
   * Click **Next**, then click **Install** to complete the agent deployment. *(Note: Ensure port `9997` is also enabled for receiving inside Splunk Web under **Settings > Forwarding and receiving > Configure receiving**).*

---

## Phase 5: Installing & Configuring Sysmon
Standard Windows Event Logs often lack the deep visibility required to detect sophisticated attacks. Installing Sysmon with a community-maintained configuration provides rich, high-signal telemetry.

1. **Download Sysmon:**
   * Navigate to the [Microsoft Sysinternals Sysmon page](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) and download the `Sysmon.zip` archive.
   * Extract the contents of the zip file to a dedicated folder (e.g., `C:\Users\Target-Admin\Downloads\Sysmon`).
2. **Download a Modular Configuration File:**
   * Search for or navigate to Olaf Hartong's [sysmon-modular GitHub repository](https://github.com/olafhartong/sysmon-modular).
   * Download the **Balanced** profile (`sysmonconfig.xml`), which provides comprehensive threat detection coverage without generating excessive noise or archiving deleted files. Place this file in your `Downloads` directory.
3. **Install Sysmon via PowerShell:**
   * Open **Windows PowerShell as Administrator**.
   * Navigate to the extracted Sysmon folder:
     ```powershell
     cd C:\Users\Target-Admin\Downloads\Sysmon
     ```
   * Install Sysmon using the `-i` flag and point it to your downloaded XML configuration file:
     ```powershell
     .\Sysmon.exe -i ..\sysmonconfig.xml
     ```
   * Click **Agree** on the Sysinternals License Agreement pop-up (or append `-accepteula` to the command to bypass the prompt).
4. **Verify Installation:**
   * Confirm the terminal outputs `Sysmon installed.`, `SysmonDrv installed.`, and `Sysmon started.`. Sysmon is now actively logging detailed system events to `Applications and Services Logs > Microsoft > Windows > Sysmon > Operational` in Windows Event Viewer.
