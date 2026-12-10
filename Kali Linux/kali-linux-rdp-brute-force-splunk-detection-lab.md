# Kali Linux RDP Brute Force Attack & SIEM Detection Lab

## Project Introduction

This project demonstrates a simulated **Remote Desktop Protocol (RDP) Brute Force attack** within an isolated Active Directory virtual lab environment, paired with **SIEM (Security Information and Event Management) log analysis** using Splunk.

The primary objective is twofold:

1. **Offensive Simulation (Red Team):** Understand how attackers use automated credential-stuffing/dictionary tools (`Crowbar`) and wordlists (`rockyou.txt`) to compromise weak or predictable passwords over RDP.
2. **Defensive Monitoring (Blue Team):** Observe the digital footprint left behind by such an attack in Windows Security Event Logs (such as Event ID `4624` and `4776`) and learn how to query and detect unauthorized access attempts using Splunk.

> **⚠️ DISCLAIMER:** *This guide is strictly for educational purposes within an isolated, authorized lab environment. Never attempt these techniques against systems you do not own or have explicit written permission to test.*

---

## Prerequisites & Lab Safety

* **Virtualization Software:** Oracle VirtualBox (with sufficient host RAM; consider reducing VM RAM allocations to `3072 MB` if host resources are constrained).
* **Lab Machines:**
  * Kali Linux (Attacker)
  * Windows Server / Domain Controller (`ADDC01` / `mydfir.local`)
  * Windows 11 Client (Target Machine at `192.168.10.100`)
  * Splunk Enterprise Server (SIEM at `192.168.10.10`)
* **Safety Measures:**
  * **Snapshot all virtual machines** before beginning so you can easily revert to a clean state.
  * **Disable Shared Clipboard and Shared Folders** between your host machine and the VMs to prevent accidental cross-contamination or host damage.

---

## Phase 1: Kali Linux Setup & Network Configuration

### 1. Download and Import Kali Linux

* Navigate to [kali.org](https://www.kali.org/) and download the pre-built **VirtualBox Virtual Machine** image.
* Extract (unzip) the downloaded archive to your preferred directory.
* Open the extracted folder and double-click the blue cube `.vbox` file (`kali-linux-2026.3-virtualbox-amd64`). This will automatically import and configure the VM inside VirtualBox.
* Start the Kali VM and log in using the default credentials:
  * **Username:** `kali`
  * **Password:** `kali`

### 2. Configure a Static IP Address

To ensure reliable communication within the internal lab subnet (`192.168.10.0/24`), assign Kali a static IP:

1. Right-click the **Network icon** in the upper-right panel and select **Edit Connections**.
2. Double-click **Wired connection 1** and navigate to the **IPv4 Settings** tab.
3. Change the **Method** dropdown from *Automatic (DHCP)* to **Manual**.
4. Click **Add** and enter the following network parameters:
   * **Address:** `192.168.10.250`
   * **Netmask:** `24` (equivalent to `255.255.255.0`)
   * **Gateway:** `192.168.10.1`
   * **DNS servers:** `8.8.8.8`
5. Click **Save** and close the network window.

### 3. Verify Network Configuration & Connectivity

Open a terminal (Right-click Desktop $\rightarrow$ **Open Terminal Here**) and run:

```bash
ip a
```

* **Troubleshooting Tip:** If `eth0` still displays an old DHCP lease (e.g., `192.168.10.8`), click the top-right network icon, select **Disconnect**, and then click **Wired connection 1** to reconnect and apply the static IP (`192.168.10.250`).

Test both external internet access and internal lab connectivity (press `Ctrl + C` to stop the ping commands):

```bash
# Test internet and DNS resolution
ping google.com

# Test internal connectivity to the Splunk server
ping 192.168.10.10
```

### 4. Update Repositories & Create Project Workspace

Ensure your package lists and system tools are up to date, then create a dedicated folder for your attack files:

```bash
sudo apt update && sudo apt upgrade -y
mkdir ~/Desktop/ad-project
```

---

## Phase 2: Preparing Brute Force Tools & Wordlists

### 1. Install Crowbar

**Crowbar** is a brute-forcing tool designed to support protocols that are not always straightforward to attack with standard tools, including OpenVPN, SSH keys, VNC, and **Remote Desktop Protocol (RDP)**.

```bash
sudo apt-get install -y crowbar
```

*(You can run `crowbar -h` to view all available flags and supported protocols.)*

### 2. Extract and Customize the `rockyou.txt` Wordlist

Kali includes `rockyou.txt`, a famous compilation of millions of real-world leaked passwords, compressed by default to save space.

1. Navigate to the wordlists directory and decompress the archive:

   ```bash
   cd /usr/share/wordlists/
   sudo gunzip rockyou.txt.gz
   ```
2. Copy the extracted wordlist to your project directory and navigate there:

   ```bash
   cp rockyou.txt ~/Desktop/ad-project/
   cd ~/Desktop/ad-project
   ```
3. Using the full 14-million-line wordlist against RDP would take hours or days and create massive network noise. Extract the top 20 most common passwords into a smaller, manageable test file:

   ```bash
   head -n 20 rockyou.txt > passwords.txt
   ```
4. Open `passwords.txt` in a text editor to append custom target passwords (such as `P@ssw0rd!` and later the actual lab user password):

   ```bash
   nano passwords.txt
   ```

   *(To save and exit in `nano`, press `Ctrl + X`, type `Y`, and press `Enter`.)*

---

## Phase 3: Configuring the Windows Target Machine

*(Tip: You may temporarily pause or shut down Kali while configuring the Windows VMs to conserve host memory.)*

1. Power on the **Windows Server (Domain Controller)** and the **Windows 11 Target Machine**.
2. On the Windows 11 target machine, navigate to **Settings** $\rightarrow$ **System** $\rightarrow$ **About** $\rightarrow$ **Advanced system settings**.
3. When prompted by User Account Control (UAC), authenticate with local administrator credentials (`.\Target-Admin`).
4. In the **System Properties** window, go to the **Remote** tab:
   * Under *Remote Desktop*, select **Allow remote connections to this computer**.
   * Keep *Network Level Authentication (NLA)* checked.
5. Click **Select Users...** $\rightarrow$ **Add...** to authorize specific Active Directory domain users to connect via RDP.
6. Type `MOxford` (and optionally `JSmith`), click **Check Names** to resolve them against the `mydfir.local` domain, and click **OK** through all windows, followed by **Apply**.

---

## Phase 4: Executing the RDP Brute Force Attack

Power on all lab virtual machines (Kali, Windows Server, Windows 11 Target, and Splunk Server).

### 1. Initial Attack Attempt (Baseline Test)

Navigate to your project directory in Kali and run Crowbar against the target Windows 11 IP (`192.168.10.100`):

```bash
cd ~/Desktop/ad-project
crowbar -b rdp -u MOxford -C passwords.txt -s 192.168.10.100/32
```

#### Command Breakdown:

* `-b rdp`: Specifies the target service/protocol (Remote Desktop Protocol).
* `-u MOxford`: Specifies the single target username.
* `-C passwords.txt`: Points to the custom wordlist file containing candidate passwords.
* `-s 192.168.10.100/32`: Specifies the target server IP address using CIDR notation.
  * **Why `/32`?** An IPv4 address consists of $32\text{ bits}$ (four $8\text{-bit}$ octets). A `/32` subnet mask (`255.255.255.255`) locks all $32\text{ bits}$ of the address, instructing Crowbar to target **only that single, exact host** rather than scanning a range of IP addresses.

**Result:** Crowbar tests the passwords over port `3389` and returns `No results found...`. Because dictionary attacks rely entirely on pre-existing lists rather than guessing random characters, the attack fails if the target's password is not in `passwords.txt`.

### 2. Adding the Target Password & Re-running the Attack

1. Edit `passwords.txt` (`nano passwords.txt`) and add the user's actual password (`MO#add11`) to the list, then save the file.
2. Execute the Crowbar command again:

   ```bash
   crowbar -b rdp -u MOxford -C passwords.txt -s 192.168.10.100/32
   ```

**Result:** Crowbar rapidly iterates through the list and outputs: `RDP-SUCCESS : 192.168.10.100:3389 - MOxford:MO#add11`

*Key Takeaway:* This demonstrates why enforcing strong, complex, and non-dictionary passwords—alongside account lockout policies—is critical to defending against credential attacks.

---

## Phase 5: Threat Hunting & Log Analysis in Splunk

Even when a brute force attack succeeds, it generates high-volume telemetry across Windows endpoints and Domain Controllers.

1. Open a browser and access the Splunk web interface at `http://192.168.10.10:8000`.
2. In the **Search & Reporting** app, query the endpoint index for activity related to the compromised user (`MOxford`) over the last 15 minutes:

   ```spl
   index=endpoint MOxford
   ```
3. Inspect the **Interesting Fields** sidebar on the left and click on **`EventCode`** to examine the types of Windows Security events generated during the attack window:
   * **Event ID `4624` (Successful Logon):** Confirms when the attacker successfully authenticated into the system. Expanding this event reveals critical forensic artifacts:
     * **Account Name:** `MOxford` (`MYDFIR.LOCAL`)
     * **Source Workstation:** `kali` (identifies the attacking machine's hostname)
     * **Logon Type:** Indicates how the logon occurred (e.g., Network / RemoteInteractive RDP).
   * **Event ID `4634` (Account Logoff):** Shows the session terminating immediately after Crowbar verified the valid credentials and disconnected.
   * **Event ID `4776` (Credential Validation):** Logged by the Domain Controller (`ADDC01`) when validating the user's NTLM credentials during the authentication attempts.
4. Refine your Splunk query to isolate only successful logons for the compromised account:

   ```spl
   index=endpoint MOxford EventCode=4624
   ```
5. Click **Show all 71 lines** on a `4624` event to perform a full forensic review of the source IP address, logon process, and authentication package used during the breach.