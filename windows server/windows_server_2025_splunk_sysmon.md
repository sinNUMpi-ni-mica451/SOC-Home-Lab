# Windows Server 2025: Virtual Machine Setup, Splunk, and Sysmon Integration

## Project Introduction
This project documents the deployment and configuration of a **Windows Server 2025** virtual machine within a home lab environment (using Oracle VirtualBox) and its integration into a centralized Security Information and Event Management (SIEM) system. By installing **Sysmon (System Monitor)** and the **Splunk Universal Forwarder**, this setup enables real-time endpoint telemetry collection, allowing security analysts to monitor system activity, detect anomalies, and ingest granular Windows event logs into Splunk for centralized analysis.

---

## Step-by-Step Guide

### 1. Create the Windows Server 2025 Virtual Machine
1. Open VirtualBox and click **New** to launch the virtual machine creation wizard.
2. **Name and Operating System:**
   * **VM Name:** `Windows Server`
   * **VM Folder:** Select your designated lab directory (e.g., `C:\ADDLAB\Virtual Machines\Windows Server`).
   * **ISO Image:** Browse and select the Windows Server 2025 Evaluation ISO (`26100.32230...SERVER_EVAL_x64FRE_en-us.iso`).
   * **OS Edition:** Ensure `Windows Server 2025 Standard Evaluation` is selected, and leave *Proceed with Unattended Installation* unchecked so you can manually configure the setup options.
3. **Specify Virtual Hardware:**
   * **Base Memory:** Allocate `4096 MB` (4 GB) of RAM.
   * **Number of CPUs:** Initially set to `1 CPU` (Note: this will be adjusted later for stability).
   * **Boot Options:** Ensure **Use EFI** is checked to support modern OS boot requirements.
4. **Virtual Hard Disk:** Allocate `50.0 GB` of virtual disk space and click **Finish**.

### 2. Configure Network Settings
To ensure the Windows Server can communicate with other lab machines (such as your Splunk server and Windows 11 target) while maintaining internet access:
1. Open the VM's **Settings** and navigate to the **Network** tab.
2. Under **Adapter 1**, verify that **Enable Network Adapter** is checked.
3. Set **Attached to:** `NAT Network`.
4. Select your pre-configured lab network under **Name** (e.g., `AD-Project`) and click **OK**.

### 3. Install Windows Server 2025
1. Start the virtual machine to boot from the attached ISO image.
2. **Select Image:** Choose **Windows Server 2025 Standard Evaluation (Desktop Experience)** to install the full graphical user interface (GUI), then click **Next**.
3. **Select Installation Location:** Highlight `Disk 0 Unallocated Space (50.0 GB)` and click **Next** to begin copying files. The VM will restart several times during this process.
4. **Customize Settings:** Once the installation completes, set a strong password for the built-in `Administrator` account and click **Finish**.
5. **Privacy Settings:** On the diagnostic data prompt, select **Required only** and click **Accept**.

### 4. Troubleshoot Performance & Adjust CPU Allocation
If the virtual machine experiences crashes, freezes, or severe sluggishness during initial setup due to resource bottlenecks:
1. Power off the virtual machine.
2. Navigate to **Settings > System > Processor**.
3. Increase the **Number of CPUs** from `1` to `3` (ensuring the slider stays within the green recommended zone) and keep the **Processing Cap** at `100%`.
4. Click **OK** and boot the machine back up.

### 5. Change PC name 
This is optional but we change PC name to make it easier to remember and configure.
1. Go to **Settings> System> Rename**
2. Restart PC after rename.

### 6. Verify and Configure Network IP Addressing
Confirm that the server has received the expected IP address within your NAT Network subnet:
1. Open **PowerShell** as Administrator and run the following command:
   ```powershell
   ipconfig
   ```
2. Verify the output. In this environment, the server automatically received `192.168.10.7` with a subnet mask of `255.255.255.0` and a default gateway of `192.168.10.1`.
3. **Optional (Manual Configuration):** If your VM did not receive the correct IP automatically via DHCP, open **Network Connections > Ethernet Properties > Internet Protocol Version 4 (TCP/IPv4) Properties** and configure a static IP manually:
   * **IP address:** `192.168.10.7`
   * **Subnet mask:** `255.255.255.0`
   * **Default gateway:** `10.0.2.2` *(or your specific NAT network gateway, e.g., `192.168.10.1`)*
   * **Preferred DNS server:** `8.8.8.8`

### 7. Install and Configure Sysmon & Splunk Universal Forwarder
With the operating system and network ready, install Sysmon (using a robust configuration file like SwiftOnSecurity) and the Splunk Universal Forwarder to ship logs to your Splunk indexer.
* The installation and configuration steps on Windows Server 2025 are identical to the Windows 11 endpoint setup.
* Follow the previous guide here:
    - <a href = "https://github.com/sinNUMpi-ni-mica451/SOC-Home-Lab/blob/main/Target%20machine/splunk_and_sysmon_windows11.md"> Windows 11 Splunk & Sysmon Guide part 1 </a>
    - <a href = "https://github.com/sinNUMpi-ni-mica451/SOC-Home-Lab/blob/main/Target%20machine/splunk_universal_forwarder_sysmon_configuration_guide.md"> Windows 11 Splunk & Sysmon Guide part 2 </a>

> **Note:** Because the `endpoint` index and Splunk receiving port (`9997`) were already configured on the Splunk Enterprise server during the Windows 11 setup, you can **skip** those server-side steps and proceed directly to verifying log ingestion.

### 8. Verify Log Ingestion in Splunk
1. Log into your **Splunk Web** interface and open the **Search & Reporting** app.
2. Run the following search query:
   ```spl
   index=endpoint
   ```
3. Check the **host** field in the left-hand sidebar under *Interesting Fields*. You should now see **2 Values** reporting events into Splunk:
   * `Target` (your previously configured Windows 11 endpoint)
   * `WIN-SFQRJI8CGIV` (your newly deployed Windows Server 2025 VM)
