# Splunk Enterprise Server Setup 

## Project Overview
This project documents the deployment and configuration of a **Splunk Enterprise** server within a simulated Active Directory (AD) and Digital Forensics and Incident Response (DFIR) home lab environment (`My DFIR`). The primary goal of this setup is to establish a centralized Security Information and Event Management (SIEM) system capable of ingesting, indexing, and analyzing security logs from endpoints (such as Windows 11 clients via Splunk Universal Forwarder and Sysmon) and Active Directory domain controllers to detect and investigate simulated cyberattacks.

### Lab Network Topology
* **Domain:** My DFIR
* **Subnet:** `192.168.10.0/24` (NAT Network: `AD-Project`)
* **Splunk Server (Ubuntu):** `192.168.10.10`
* **Active Directory Domain Controller:** `192.168.10.7`
* **Attacker Machine (Kali Linux):** `192.168.10.250`
* **Endpoint (Windows 11):** DHCP (Configured with Sysmon & Splunk Universal Forwarder)

---

## Step-by-Step Configuration

### 1. Virtual Machine Creation (VirtualBox)
Create a dedicated virtual machine to host the Ubuntu Server OS that will run Splunk Enterprise.
* **Name & OS:** Set the VM name to `Splunk`, select `Linux` as the OS, `Ubuntu (64-bit)` as the version, and attach the `ubuntu-26.04.1-live-server-amd64.iso` image. (Leave *Unattended Installation* unchecked).
* **Hardware Allocation:** Assign **4096 MB (4 GB)** of Base Memory and **2 CPUs** to ensure smooth indexing and search performance.
* **Virtual Hard Disk:** Create a new dynamically allocated **VDI** disk with a capacity of **30.00 GB**.

### 2. VirtualBox Network Configuration
Configure an isolated NAT Network so all lab machines can communicate with each other while maintaining internet access for updates.
1. Open VirtualBox **Network Manager** and create a new NAT Network named `AD-Project` with the IPv4 prefix `192.168.10.0/24` and **DHCP enabled**.
2. Open the `Splunk` VM **Settings > Network > Adapter 1**, enable the adapter, attach it to **NAT Network**, and select `AD-Project`. Note the generated MAC address (e.g., `0800278CD372`) for static IP binding.

### 3. Initial OS Update
Once Ubuntu Server is installed and booted, update the local package index and upgrade existing packages to ensure system security and stability:
```bash
sudo apt update && sudo apt upgrade
```

### 4. Static IP Configuration via Netplan
Assign a static IP address (`192.168.10.10`) so log forwarders always have a consistent destination IP to send telemetry to.
1. Open the Netplan configuration file (use `Tab` to autocomplete the filename):
   ```bash
   sudo nano /etc/netplan/00-installer-config.yaml
   ```
2. Configure the YAML file with strict indentation (spaces, **no tabs**):
   ```yaml
   network:
     version: 2
     ethernets:
       enp0s3:
         dhcp4: false
         dhcp6: false
         addresses: [192.168.10.10/24]
         nameservers:
           addresses: [8.8.8.8]
         routes:
           - to: default
             via: 192.168.10.1
         match:
           macaddress: 08:00:27:8c:d3:72
         set-name: enp0s3
   ```
   *(Note: Ensure there are no extra dots in IP addresses, trailing spaces, or brackets around the `via` gateway IP).*
 ```
Spaces:
0 spaces: network:
2 spaces: version: 2
2 spaces: ethernets:
4 spaces: enp0s3:
6 spaces: dhcp4: false
6 spaces: dhcp6: false
6 spaces: addresses: [192.168.10.10/24] (make sure to delete the extra dot in 192..168)
6 spaces: nameservers:
8 spaces: addresses: (delete the red spaces at the end)
6 spaces: routes:
8 spaces: - to: default (add a space between - and to)
10 spaces: via: 192.168.10.1 (delete the [ and ] brackets)
6 spaces: match:
8 spaces: macaddress: 08:00:27:8c:d3:72
6 spaces: set-name: enp0s3
 ```

4. Apply the configuration (`sudo netplan apply`) and verify the IP assignment and external connectivity:
   ```bash
   ip a
   ping google.com
   ```

### 5. Installing VirtualBox Guest Additions & Mounting Shared Folders
To easily transfer the Splunk `.deb` installation package from the host machine to the Ubuntu VM, set up VirtualBox Guest Additions and a Shared Folder.
1. Install the Guest Additions utilities on the guest OS:
   ```bash
   sudo apt-get install virtualbox-guest-utils
   ```
   *(Note: Installing `virtualbox-guest-additions-iso` alone only downloads the ISO; `virtualbox-guest-utils` installs the required kernel modules and creates the `vboxsf` user group).*
2. In VirtualBox **Settings > Shared Folders**, add the host folder (`C:\ADDLAB`) and check **Auto-mount**.
3. Reboot the VM to load the new kernel modules:
   ```bash
   sudo reboot
   ```
4. Add your user account (`mixdfir`) to the `vboxsf` group to grant permission to access shared folders:
   ```bash
   sudo adduser mixdfir vboxsf
   ```
5. Create a local mount directory and manually mount the shared folder with your user ID (`uid=1000`):
   ```bash
   mkdir share
   sudo mount -t vboxsf -o uid=1000 ADDLAB ~/share
   ```
6. Verify the contents of the mounted directory:
   ```bash
   ls -la ~/share
   ```

### 6. Installing Splunk Enterprise
Navigate to the mounted shared directory and install the Splunk Debian package:
```bash
cd ~/share
sudo dpkg -i splunk-10.6.2.5-b07ce3b48d58-linux-amd64.deb
```
Wait for the installation to complete. Splunk will automatically install to `/opt/splunk` and create a dedicated `splunk` system user.

### 7. Initializing Splunk & Enabling Boot-Start
Run Splunk as the dedicated `splunk` user for security best practices, accept the license agreement, and configure it to start automatically on boot.
1. Switch to the `splunk` user shell and navigate to the `bin` directory:
   ```bash
   cd /opt/splunk
   sudo -u splunk bash
   cd bin
   ```
2. Start Splunk for the first time:
   ```bash
   ./splunk start
   ```
   * Type `y` to agree to the license terms.
   * Create an administrator username (e.g., `mixdfir`) and password when prompted.
3. Exit the `splunk` user shell back to your `sudo`-privileged account:
   ```bash
   exit
   ```
4. Navigate to `/opt/splunk/bin` and enable the boot-start init script so Splunk launches automatically whenever the server restarts:
   ```bash
   cd /opt/splunk/bin
   sudo ./splunk enable boot-start -user splunk
   ```
   Once you see `Init script is configured to run at boot`, your Splunk server setup is complete and accessible via web browser at `http://192.168.10.10:8000`.
