# Join Target Machine to Windows Server 2025

## Project Overview
This guide documents a critical phase in building an enterprise Active Directory (AD) lab environment: joining a Windows 11 client workstation (`Target`) to a Windows Server 2025 Domain Controller (`MYDFIR.LOCAL`). Connecting client machines to a centralized domain enables administrators to manage user authentication, enforce Group Policy Objects (GPOs), and simulate real-world enterprise network operations and security monitoring.

---

## Step-by-Step Instructions

### 1. Access System Properties
* **Action:** On your Windows 11 target machine, navigate to **Settings** > **System** > **About**, and click on **Advanced system settings** under the *Related links* section.
* **Explanation:** This opens the classic *System Properties* control panel window, which houses the configuration options for changing the computer's network identification and domain membership.

### 2. Navigate to Computer Name Settings
* **Action:** In the *System Properties* dialog box, select the **Computer Name** tab at the top, then click the **Change...** button.
* **Explanation:** By default, a standalone Windows installation belongs to a local `WORKGROUP`. Clicking *Change...* allows you to transition the machine from a decentralized workgroup to a centralized Active Directory domain.

### 3. Enter the Target Domain Name
* **Action:** Under the *Member of* section, select the **Domain** radio button, enter your domain name (`MYDFIR.LOCAL`), and click **OK**.
* **Explanation:** This instructs Windows to search the local network for the Active Directory Domain Controller (AD DC) responsible for the `MYDFIR.LOCAL` domain.

### 4. Troubleshoot DNS Resolution (If Applicable)
* **Action:** If you encounter an error stating *"An Active Directory Domain Controller (AD DC) for the domain 'MYDFIR.LOCAL' could not be contacted,"* press **Win + R**, type `ncpa.cpl`, and press **Enter** to open Network Connections. Right-click your active network adapter, select **Properties**, double-click **Internet Protocol Version 4 (TCP/IPv4)**, and set the **Preferred DNS server** to your Windows Server's static IP address (e.g., `192.168.10.7`). Click **OK** to save, then return to the *Computer Name/Domain Changes* window and click **OK** again.
* **Explanation:** Active Directory relies heavily on DNS to locate Domain Controllers. If the client machine is pointing to an external DNS (like a home router or public DNS), it will not know how to resolve internal `.local` domain names. Pointing the Preferred DNS directly to the Domain Controller resolves this issue.

### 5. Authenticate with Domain Credentials
* **Action:** When the *Windows Security* prompt appears, enter the credentials of an account authorized to join computers to the domain (for this lab, use `administrator` and its corresponding password), then click **OK**.
* **Explanation:** Joining a machine to a domain creates a new computer object in Active Directory. Windows requires authentication to verify that you have the necessary permissions to modify the directory. *(Note: In a production environment, it is best practice to delegate this privilege to a custom security group rather than using the built-in Domain Administrator account).*

### 6. Confirm Domain Membership and Restart
* **Action:** Once you see the *"Welcome to the MYDFIR.LOCAL domain"* confirmation box, click **OK**. Click **OK** on the subsequent restart prompt, close the *System Properties* window, and click **Restart Now**.
* **Explanation:** A system reboot is mandatory to apply the new security identifiers (SIDs), initialize Group Policy processing, and load the domain login screen.

### 7. Verify by Logging in with a Domain Account
* **Action:** After the system restarts, select **Other user** in the bottom-left corner of the login screen. Verify that the prompt reads **Sign in to: MYDFIR**, then log in using a previously created domain user account (e.g., `MOxford` for Minerva I. Oxford).
* **Explanation:** Successfully authenticating with a domain user account—which does not exist locally on the Windows 11 machine—confirms that the workstation is properly communicating with the Windows Server 2025 Domain Controller and that Active Directory authentication is fully operational.