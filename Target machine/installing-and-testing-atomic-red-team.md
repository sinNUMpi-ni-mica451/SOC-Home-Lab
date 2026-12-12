# Installing and Testing Atomic Red Team

## Introduction

**Atomic Red Team™** is an open-source library of simple, focused, and portable adversary emulation tests mapped directly to the **MITRE ATT&CK®** framework. Developed by Red Canary, it allows security teams to quickly test their endpoint detection and response (EDR) tools, SIEM alerts, and overall defensive posture against real-world attacker techniques in a controlled environment.

This guide walks through preparing a Windows environment, installing the `Invoke-AtomicRedTeam` execution framework, running a simulated persistence attack (`T1136.001`), and verifying the generated telemetry in Splunk.

---

## Step-by-Step Guide

### Step 1: Configure PowerShell Execution Policy

Open **Windows PowerShell** as an **Administrator** and adjust the execution policy to allow local and downloaded scripts to run without restriction for the current user.

```powershell
Set-ExecutionPolicy Bypass -Scope CurrentUser
```

*(Note: In the screenshot, `Set-ExecutionPolicy Bypass CurrentUser` is executed, which sets the policy to `Bypass` for the `CurrentUser` scope).*

---

### Step 2: Add a Windows Defender Exclusion

Because Atomic Red Team contains scripts and payloads that mimic real malware behaviors, Windows Defender (Microsoft Defender Antivirus) will immediately quarantine or block the files during installation and execution.

1. Open **Windows Security** and navigate to **Virus & threat protection**.
2. Under *Virus & threat protection settings*, click **Manage settings**.
3. Scroll down to the **Exclusions** section and click **Add or remove exclusions**.
4. Click **+ Add an exclusion** and select **Folder**.
5. Select **Local Disk (`C:`)** (or specifically `C:\AtomicRedTeam` once created) to prevent Defender from interfering with the test environment.

---

### Step 3: Install Invoke-AtomicRedTeam and Atomics

Run the following PowerShell one-liner to download and execute the official installation script from GitHub. The `-getAtomics` flag ensures that the full library of test definitions and payloads is downloaded alongside the execution module.

```powershell
IEX (IWR 'https://raw.githubusercontent.com/redcanaryco/invoke-atomicredteam/master/install-atomicredteam.ps1' -UseBasicParsing); Install-AtomicRedTeam -getAtomics
```

---

### Step 4: Verify the Installation Directory

Once the installation completes, verify that the files have been properly downloaded to your system:

1. Open **File Explorer** and navigate to `Local Disk (C:)`.
2. Open the newly created **`AtomicRedTeam`** folder.
3. Inside, open the **`atomics`** directory. You will see hundreds of folders named after specific MITRE ATT&CK technique IDs (e.g., `T1001.002`, `T1003`, `T1003.001`), each containing YAML test definitions and supporting scripts.

---

### Step 5: Select a MITRE ATT&CK Technique to Test

To choose a test, cross-reference the folder names with the [MITRE ATT&CK Matrix for Enterprise](https://attack.mitre.org).

For this walkthrough, we select **`T1136.001`**:

* **Tactic:** Persistence
* **Technique:** Create Account (`T1136`)
* **Sub-Technique:** Local Account (`T1136.001`) — *Adversaries may create a local account to maintain access to victim systems.*

---

### Step 6: Import the Atomic Red Team Module

Before running any tests, ensure your PowerShell session has the execution policy bypassed for the active process and import the `Invoke-AtomicRedTeam` PowerShell module into memory:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force
Import-Module "C:\AtomicRedTeam\invoke-atomicredteam\Invoke-AtomicRedTeam.psd1" -Force
```

---

### Step 7: Execute the Atomic Test

Trigger all associated atomic tests for sub-technique `T1136.001` using the `Invoke-AtomicTest` cmdlet:

```powershell
Invoke-AtomicTest T1136.001
```

**What happens during execution:**

* **Test `T1136.001-4` (Command Prompt):** Attempts to create a user via `net user`, which may fail (`Exit code: 2`) if the default test password does not meet the local Windows password complexity policy.
* **Test `T1136.001-5` (PowerShell):** Successfully creates a local user named `T1136.001_PowerShell` (`Exit code: 0`).
* **Test `T1136.001-8` / `T1136.001-9` (.NET / Admin User):** Creates a new local user named **`NewLocalUser`**, adds it to the local **`Administrators`** group, displays the account details, and automatically cleans up (deletes) the user afterward.

---

### Step 8: Validate Detection in SIEM (Splunk)

Finally, verify that your endpoint logging and SIEM ingestion successfully captured the simulated attack:

1. Open **Splunk** and navigate to **Search & Reporting**.
2. Query your endpoint index for the artifact created during the test:

   ```spl
   index=endpoint NewLocalUser
   ```
3. Review the returned `WinEventLog:Security` events (such as Windows Event ID `4720` for user account creation and `4732` for adding a member to a security-enabled local group). Confirming these logs appear proves your telemetry pipeline is properly monitoring local account persistence techniques.