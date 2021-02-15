This manual will cover the option to attach a local Active Directory (AD) to your desktop.studio so VMs created via desktop.studio are automatically joined to your local Domain. This guide is directed twoards Windows based local Active Directories.

The following topics will be covered:
1. Prerequisites
2. Installing the "AD Connector" Service
3. Creating DS_TenantAdmin Group
4. Changing DNS
5. Configuring desktop.studio

# 1. Prerequisites
### Onboarding via Azure Marketplace
Before you can start to attach your local domain to your desktop.studio setup, you first need to onboard your Microsoft Azure Tenant using the **"no Domain"**  option. Please go to [Manual for Onboarding](https://github.com/DesktopStudio/application/wiki/Manual-for-Onboarding) for more details on this.

### VPN
To be able to join VMs running on Microsoft Azure to your local Domain you need to setup a VPN (virtual private network) between the Azure Vnet (virtual network) and the local network where your domain sits. [Here](https://docs.microsoft.com/en-us/azure/vpn-gateway/tutorial-site-to-site-portal) you can find more information.

### Machine with access to your local Active Directory
For desktop.studio to access your local domain, it is necessary to install a service called "AD Connector" on a **machine with direct access to your local Active Directory**. The machine needs to running Windows Server 2016 or newer or Windows 10. You can also directly use the machine on which your Active Directory is running. The desktop.studio backend will have to communicate with this service via the internet, so this machine has to reachable through public IP and/or FQDN. The public IP of the desktop.studio backend is 185.249.70.32 and it will communicate with the service using port 16401. You have to **configure the Network Security Group or create a NAT rule so 185.249.70.32 can access portal 16401 on this machine**. 

### Certificate
In order for the "AD Connector" service to communicate with the desktop.studio backend, it needs to use a certificate. If you do not have a certificate ready, you can also use a self-signed certificate. However, we do not recommend this, since it makes you more vulnarable to man-in-the-middle attacks. The certificate can also be changed at a later date. Generally we recommend the use of a **public SSL certificate on an external DNS name**. This certificate needs to be embeded in the machine where the "AD Connector" service will be installed.

### Dedicated Organisational Unit
desktop.studio needs two organisational units (OUs) within your local AD: 
* **OU for desktop.studio user rights management**: The rights management for users within desktop.studio is configured via a dedicated OU. For this purpos, we recommend creating a separate OU specific for desktop.studio. 
* **OU for computer objects of desktop.studio**: In addition you need to have an OU ready, where the computer objects created in desktop.studio are joined. This can be an already existing OU (where you might already have other computer objects), but should be seperate from the OU used for desktop.studio rights management.

### Service User
The "AD Connector" service has to be operated by a service user, which is part of your local Active Directory and also responsible for managaing certain tasks within the above mentioned OUs. The user requires the following rights:
* **Administrator rights** on the machine where the "AD Connector" service will be running
* Right to create, delete and change **Group Objects** in the OU for desktop.studio user rights management
* Right to join and delete **Computer Objects** in the OU for computer objects of desktop.studio

### Sync local AD with Azure AD (optional)
Once your local AD is connect to desktop.studio you can still chose to use your Azure Active Directory to authenticate within the desktop.studio App, even though the VMs create in desktop.studio are joined to your local domain. The upside of this is, that you can use any multi factor authentication or other restrictions you have set for your Azure Tenant also for desktop.studio. The downside is, that only user which exist in your Azure Active Directory as well as your local Domain, may be used for desktop.studio. To make sure this works smoothly we recommend using a [sync from your local AD to your Azure AD](https://docs.microsoft.com/en-us/microsoft-365/enterprise/set-up-directory-synchronization?view=o365-worldwide). 

# 2. Installing the "AD Connector" Service
Once all prequisites are met, you can install the "AD Connector" service on the prepared machine. Please follow theses steps:
1. Create a new folder on your OS drive called "C:\DesktopStudio"
2. Download the desktop.studio "AD Connector" service [here](https://desktopstudiopublic.blob.core.windows.net/adconnector/adConnector.zip)
3. Unblock the "adConnector.zip" file (Right click the file -> "Properties" -> "General" -> "Security" -> Check the "Unblock" box -> "Apply")
4. Unpack the "adConnector.zip" directly into the "C:\DesktopStudio" folder, so the path to the "ADConnector.exe" file is "C:\DesktopStudio\ADConnector.exe"
5. Run "cd C:\DesktopStudio"
6. Open Powershell ISE as Administrator and open the "Installer.ps1" script
7. Define the input for the "Installer.ps1" script using all variables below. 
   * APIKey: generate a random key (for example using https://www.guidgenerator.com/). It has to be between 20 and 50 characters and may only consist of numbers and letters. Make sure to save this key, as you will need it again later
   * domainName: Name of your internal root domain (i.e. "example.com")
   * globalDomainOU: Name of your global domain organisational unit (i.e. "DC=example,DC=com")
   * groupDomainOU: Distinguished Name of the OU you definied for desktop.studio user rights management (i.e. "OU=Azure-Groups-desktopstudio,OU=Azure-Groups,OU=Azure,DC=example,DC=com")
   * tenantPrefix: Define the prefix used for AD groups created by the "AD Connector" service. We generally recommend "DS_"
   * userDomainOU: If you want to be able to to create new users via desktop.studio, you can enter the OU where these users should be created. If you do not plan on using this feature, you can also just enter the same input as for "groupDomainOU".
   * certHash: Certificate Hash of the prepared certificate. If there are spaces in your certificate hash remove them before entering the into the code.
   * allDomains: If you have several child domains, enter all of them here (i.e. "test.example.com;ast.example.com;example.com"). If you just have one domain, just reenter the input from "domainName"

    Your command should look something like this: 
```
.\Installer.ps1 -APIKey "5778003b60d74e4591ae27a8d06ebaee" -domainName "example.com" -globaldDomainOU "DC=example,DC=com" -groupDomainOU "OU=Azure-Groups-desktopstudio,OU=Azure-Groups,OU=Azure,DC=example,DC=com" -tenantPrefix "DS_" -userDomainOU "OU=Azure-Groups-desktopstudio,OU=Azure-Groups,OU=Azure,DC=example,DC=com" -certHash "1544f0e896b15cb38788342d7e516c8ada5ee784" -allDomains "test.example.com;ast.example.com;example.com"
```
8. Execute the command. If you encounter an error, try fixing it or contact your desktop.studio representative for help. Only continue once you were able to run the script without encountering an error within Powershell.
9. Open "Services" (C:\Windows\System32\services.msc). You should now see a service called "ADConnectorDS", which is currently "Log On As" "Local System". Change the user for this service to your prepared Service User (Right click -> "Properties" -> "Log On" -> activate "This account" and enter username and password of the Service User -> "Apply").
10. Restart the "ADConnectorDS" service (Right click -> "Restart")

# 3. Creating DS_TenantAdmin Group
When attaching a local AD to desktop.studio the user management within desktop.studio is managed via AD groups which are automatically created in the **OU for desktop.studio user rights management**. There is only on group you have to manually create in order to define global administartors for your desktop.studio tenant. 

Go to your local Active Directory and navigate to the OU you earlier defined for desktop.studio rights management. Here create a security group called "DS_TenantAdmin". Finally add one or more users to this group, who you want to have global administrator rights for your desktop.studio tenant. 

This is the only right in desktop.studio you have define directly in your local AD. All other rights can be definied by logging into desktop.studio using your global administrator account.

# 4. Changing DNS
