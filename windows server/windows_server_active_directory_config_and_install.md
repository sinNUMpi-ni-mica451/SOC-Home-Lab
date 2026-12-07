# Install and Configure Windows Server Active Directory

## Project Overview
This project demonstrates the deployment and basic configuration of **Active Directory Domain Services (AD DS)** on a Windows Server environment (Windows Server 2025). Active Directory is a centralized directory service used by organizations to manage network resources, authenticate users, and enforce security policies. In this lab, we install the AD DS role, promote the server to a Domain Controller by creating a new forest (`mydfir.local`), and structure the directory using Organizational Units (OUs) and user accounts for different departments.

---

## Part 1: Install Active Directory Domain Services (AD DS)

### 1. Open the Add Roles and Features Wizard
* **Action:** Open **Server Manager**, navigate to the top-right menu, and select **Manage** > **Add Roles and Features**.
* **Explanation:** Server Manager is the central console for managing Windows Server roles. Launching this wizard allows you to install the necessary binaries and administrative tools required for Active Directory.

### 2. Review Prerequisites
* **Action:** On the *Before you begin* screen, click **Next**.
* **Explanation:** This screen outlines essential prerequisites—such as ensuring the Administrator account has a strong password, static IP addresses are configured, and the latest security updates are installed—before modifying server roles.

### 3. Select Installation Type
* **Action:** Choose **Role-based or feature-based installation** and click **Next**.
* **Explanation:** This option configures a single server by adding roles, role services, and features directly to the local operating system, rather than deploying a Remote Desktop Services (VDI) infrastructure.

### 4. Select Destination Server
* **Action:** Ensure **Select a server from the server pool** is chosen, highlight your target server (`WIN-SFQRJI8CGIV` / `192.168.10.7`), and click **Next**.
* **Explanation:** In environments with multiple servers managed from one console, this step confirms which specific machine will host the new role.

### 5. Select Server Roles
* **Action:** Check the box for **Active Directory Domain Services**. When prompted by the pop-up window to add required management tools, click **Add Features**, then click **Next**.
* **Explanation:** Selecting AD DS installs the core directory database engine along with Remote Server Administration Tools (RSAT) like Group Policy Management and the Active Directory Administrative Center.

### 6. Complete Role Installation
* **Action:** Click **Next** through the *Features* and *AD DS* informational screens, then click **Install** on the confirmation screen. Wait for the installation to finish.
* **Explanation:** Windows copies the necessary role files onto the server. Note that installing the role only puts the software on the machine; the server is not yet functioning as a Domain Controller.

---

## Part 2: Promote the Server to a Domain Controller

### 1. Launch the Configuration Wizard
* **Action:** Once the feature installation succeeds, click **Promote this server to a domain controller** (accessible directly from the installation results window or via the yellow exclamation mark notification flag in Server Manager).
* **Explanation:** Promotion transitions the standalone server into an authoritative Domain Controller capable of authenticating users and storing directory data.

### 2. Configure Deployment Settings
* **Action:** Select **Add a new forest**, enter your **Root domain name** (e.g., `mydfir.local`), and click **Next**.
* **Explanation:** Because this is the first Domain Controller in a brand-new environment, you must create a new forest (the top-level container in Active Directory) and define its root domain name.

### 3. Set Domain Controller Options
* **Action:** Leave the **Forest functional level** and **Domain functional level** at their defaults (`Windows Server 2025`), ensure **Domain Name System (DNS) server** and **Global Catalog (GC)** are checked, enter a strong **Directory Services Restore Mode (DSRM)** password, and click **Next**.
* **Explanation:** Functional levels determine which advanced AD features are available. DNS is required for devices on the network to locate the Domain Controller, and the DSRM password is a critical recovery password used if the Active Directory database ever needs to be repaired offline.

### 4. Configure DNS Options
* **Action:** Ignore the yellow warning regarding DNS delegation and click **Next**.
* **Explanation:** This warning appears because `mydfir.local` is a brand-new internal domain without an authoritative parent DNS zone on the internet. For an isolated or internal lab network, no action is needed.

### 5. Review and Install
* **Action:** Click **Next** through *Additional Options* (NetBIOS name), *Paths* (database/log file locations), and *Review Options*. Once the **Prerequisites Check** passes with a green checkmark, click **Install**.
* **Explanation:** The server will validate all settings, configure DNS and Active Directory databases, and **automatically reboot** to finalize the promotion process.

---

## Part 3: Organize the Directory and Add Users

### 1. Open Active Directory Users and Computers (ADUC)
* **Action:** After logging back into the server, open **Server Manager** > **Tools** > **Active Directory Users and Computers**.
* **Explanation:** ADUC is the primary management console used by system administrators to create, modify, and organize domain objects such as users, computers, and groups.

### 2. Explore Default Containers
* **Action:** Expand your domain (`mydfir.local`) and click on the **Builtin** folder to view default security groups (e.g., *Administrators*).
* **Explanation:** Active Directory comes pre-populated with default containers and security groups that define baseline permissions across the domain. Double-clicking any group allows you to inspect its description, scope, and members.

### 3. Create Organizational Units (OUs)
* **Action:** Right-click on `mydfir.local`, select **New** > **Organizational Unit**, name it `IT`, and click **OK**. Repeat this process to create a second OU named `HR`.
* **Explanation:** Organizational Units act like folders within Active Directory. In real-world environments, administrators use OUs to mirror company departments, making it easier to delegate administrative control and apply specific Group Policy Objects (GPOs) to different teams. *(Note: Leaving "Protect container from accidental deletion" checked is a best practice).*

### 4. Create Department Users
* **Action:** 
  1. Right-click the **IT** OU and select **New** > **User**.
  2. Enter the user's details (e.g., First name: `Minerva`, Initials: `I`, Last name: `Oxford`, User logon name: `MOxford`) and click **Next**.
  3. Set a strong password, configure password options as needed, click **Next**, and click **Finish**.
  4. Repeat these steps inside the **HR** OU to create a second user (e.g., `James A. Smith` with logon name `JSmith`).
* **Explanation:** Placing user accounts directly inside their respective departmental OUs keeps the directory structured and ensures users automatically inherit any policies assigned to their department.

---

## Future Expansion
This initial setup establishes a functional domain with two departments (`IT` and `HR`) and two user accounts. Future iterations of this lab can expand upon this foundation by:
* Adding more departments and user accounts.
* Creating Security Groups to manage file share and application permissions.
* Joining client machines (e.g., Windows 10/11 workstations) to the `mydfir.local` domain.
* Implementing Group Policy Objects (GPOs) to enforce security baselines and desktop configurations.