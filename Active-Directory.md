# Overview
![](https://www.lucidchart.com/publicSegments/view/70acc1b3-3f8b-402c-acb9-809924776299/image.png)

# Active Directory Operation Modes
desktop.studio can be run in multiple different configruation regarding Active Directory. If the users are located in a local Active Directory, a AD Connect Service is required.
The following Modes are available:
* Azure Active Directory Domain Services
* Azure Active Directory
* Local Domain
* No Domain

## Mode: Azure Active Directory Domain Services
With the exception of Windows 10 and Windows Server 2019, all Operating Systems require Kerberos to join an Active Directory Domain. As Azure Active Directory does not provide Kerberos, an additional Azure PaaS Service is needed. This so called Active Directory Domain Services (ADDS) offers Kerberos. 
### Pro
All Machines can be active directory joined.
### Contra
The AADS Service causes additional costs.
### Requirements
* The virtual Network provided to desktop.studio needs be able to reach the Domain Controllers
* desktop.studio needs the credentials of an Account which has the permission to join Machines to ADDS.
* If there is an AD Connect, Password Hash Synchronization needs to be enabled. [Tutorial: Enable password synchronization in Azure Active Directory Domain Services for hybrid environments](https://docs.microsoft.com/en-us/azure/active-directory-domain-services/tutorial-configure-password-hash-sync#enable-synchronization-of-password-hashes)
### Effects
All Machines are automatically AD joined.

## Mode: Azure Active Directory
Windows 10 and Windows 2019 Operating Systems are capable of joining the Azure Active Directory directly. In this mode, all other Operating Systems are not domain joined and are configured similar to the _No Domain_ option.
### Pro
No additional configuration needed.
### Contra
* Only applicable for Win 10 and Win 2019
* AAD joined devices can only be accessed by a local device which is AAD joined as well.
###  Requirements
none
### Effects
Windows 10 and Windows 2019 Operating Systems are AAD joined.

## Mode: Local Domain
If present, a local AD may be used.
### Pro
All Machines can be AD joined without the need of any additional services.
### Contra
* Additional configruation is needed.
* Cloud and on premise resources are not completly separated anymore.
### Requirements
* The virtual Network provided to desktop.studio needs be able to reach the Domain Controllers (Site to Site VPN).
* desktop.studio needs the credentials of an Account which has the permission to join Machines to AD.
### Effects
All Machines are automatically AD joined.

## Mode: No Domain
If the Machines are not Domain Joined, during the VM provisioning process, desktop.studio creates a local superuser. Any user who connects to the Machine is automatically logged in with the superuser account.
### Pro
No additional configuration needed.
### Contra
* Every user is logged in with the same account.
* It is not possible to connect multiple users to the same VM at the same time.
### Requirements
None
### Effects
Any user who connects to the Machine is automatically logged in with the superuser account.