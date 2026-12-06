# Configuring Splunk Universal Forwarder & Sysmon on Windows 11

## Introduction
This guide outlines the step-by-step process for configuring a **Splunk Universal Forwarder** on a Windows 11 target machine to collect and transmit critical endpoint telemetry—specifically Windows Event Logs (Application, Security, System) and Sysmon operational logs—to a centralized **Splunk Enterprise Server**. Additionally, it covers essential service permission adjustments, server-side index creation, listener configuration, and disk space troubleshooting on the Ubuntu-based Splunk server.

---

## Prerequisites
* **Splunk Enterprise Server** (Ubuntu VM) and **Target Machine** (Windows 11 VM) must be powered on and networked together simultaneously.
* **Splunk Universal Forwarder** and **Sysmon** must already be installed on the Windows 11 target machine.

---

## Step 1: Configure Data Inputs on the Target Machine
To specify which logs the forwarder should monitor and send to the Splunk Server, you need to create a local `inputs.conf` file. Modifying files in the `local` directory ensures your custom settings override the default configurations without being overwritten during updates.

1. Navigate to the default configuration directory:
   ```text
   C:\Program Files\SplunkUniversalForwarder\etc\system\default
   ```
2. Copy the `inputs.conf` file and paste it into the local configuration directory:
   ```text
   C:\Program Files\SplunkUniversalForwarder\etc\system\local
   ```
3. Open **Notepad as Administrator**, then open the newly pasted `inputs.conf` file inside the `local` folder.
4. Erase all existing contents in the file and paste the following configuration stanza:
   ```ini
   [WinEventLog://Application]
   index = endpoint
   disabled = false

   [WinEventLog://Security]
   index = endpoint
   disabled = false

   [WinEventLog://System]
   index = endpoint
   disabled = false

   [WinEventLog://Microsoft-Windows-Sysmon/Operational]
   index = endpoint
   disabled = false
   renderXml = true
   source = XmlWinEventLog:Microsoft-Windows-Sysmon/Operational
   ```
   > **Note:** Setting `renderXml = true` for Sysmon ensures logs are formatted cleanly in XML, making field extraction much more reliable in Splunk.
5. Save the file (`Ctrl + S`) inside `C:\Program Files\SplunkUniversalForwarder\etc\system\local`.

---

## Step 2: Adjust Service Permissions & Restart Forwarder
By default, the Splunk Forwarder runs under a restricted virtual account (`NT SERVICE\SplunkForwarder`), which often lacks the necessary privileges to read Security and Sysmon event logs. Elevating the service to run as the **Local System** account resolves this, and restarting the service applies your new `inputs.conf` changes.

1. Open the Windows Start menu, search for **Services**, and select **Run as administrator**.
2. Locate **SplunkForwarder** in the services list (verify its status is *Running* and its Log On As column currently shows *NT SERVICE...*).
3. Double-click **SplunkForwarder** to open its Properties window, then navigate to the **Log On** tab.
4. Select the **Local System account** radio button and click **OK**. *(Verify the "Log On As" column updates to `Local System`.)*
5. Scroll down the Services list to locate **Sysmon** and confirm that its status is **Running**.
6. Right-click **SplunkForwarder** and select **Restart** to apply the new configuration and permission changes.

---

## Step 3: Access the Splunk Web Portal & Troubleshoot Storage
Next, log into the Splunk Enterprise web interface to configure data reception.

1. Open a browser on the target machine and navigate to your Splunk Server portal (e.g., `http://192.168.10.10:8000`).
2. Log in using your Splunk Server administrator credentials.

### Troubleshooting: `Cant save login-info.cfg` Error
If you encounter a **`Cant save login-info.cfg`** error upon logging in, your Ubuntu Splunk Server has run out of root disk space (`100%` full). Follow these steps on the Ubuntu server terminal to resolve it:

1. Check disk usage across filesystems:
   ```bash
   df -h
   ```
2. Clear cached package files and vacuum old systemd journal logs (older than 2 days) to free up immediate space:
   ```bash
   sudo apt clean && sudo journalctl --vacuum-time=2d
   ```
3. Check if there is unallocated free space in your Logical Volume Manager (LVM) volume group:
   ```bash
   sudo vgs
   ```
4. If `VFree` shows available space (e.g., `13.47g`), extend the root logical volume and resize the filesystem to utilize 100% of the free space:
   ```bash
   sudo lvextend -l +100%FREE /dev/mapper/ubuntu--vg-ubuntu--lv && sudo resize2fs /dev/mapper/ubuntu--vg-ubuntu--lv
   ```
   *(If there is no free LVM space, power off the VM and increase the virtual disk size via VirtualBox Manager before extending the partition.)*

---

## Step 4: Create the Target Index on Splunk Server
Because your `inputs.conf` routes incoming logs to an index named `endpoint`, you must create this index on the Splunk Server so it knows where to store the data.

1. In the Splunk Web Portal, navigate to **Settings** > **DATA** > **Indexes**.
2. Check if an index named `endpoint` already exists. If not, click **New Index** in the top-right corner.
3. Enter `endpoint` in the **Name** field, leave the remaining fields at their default values, and click **Save**.

---

## Step 5: Enable the Receiving Port
To allow the Splunk Enterprise Server to accept incoming traffic from the Windows Universal Forwarder, you must open the standard Splunk receiving port (`9997`).

1. Navigate to **Settings** > **DATA** > **Forwarding and receiving**.
2. Under the *Receive data* section, click **Configure receiving**.
3. Click **New Receiving Port**.
4. Enter `9997` in the **Listen on this port** field and click **Save**.

---

## Step 6: Verify Data Ingestion
Finally, confirm that logs from the Windows 11 target machine are actively arriving and being indexed.

1. Return to the Splunk homepage and open the **Search & Reporting** app.
2. In the search bar, run the following Search Processing Language (SPL) query:
   ```spl
   index=endpoint
   ```
3. Verify that events appear in the timeline and that your target machine's hostname (e.g., `Target`) is listed under the **host** field on the left sidebar.