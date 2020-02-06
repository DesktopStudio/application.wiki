desktop.studio can be run in multiple different configruation regarding Active Directory:
## Azure Active Directory Domain Services
With the exception of Windows 10 and Windows Server 2019, all Operating Systems require Kerberos to join an Active Directory Domain. As Azure Active Directory does not provide Kerberos, an additional Azure PaaS Service is needed. This so called Active Directory Domain Services (ADDS) offers Kerberos. 
### Pro
All Machines can be active directory joined.
### Contra
The AADS Service causes additional costs.
### Requirements
* The virtual Network provided to desktop.studio needs be able to reach the Domain Controllers
* desktop.studio needs the credentials of an Account which has the permission to join Machines to ADDS.
### Effects
All Machines are automatically AD joined.

## Azure Active Directory
Windows 10 and Windows 2019 Operating Systems are capable of joining the Azure Active Directory directly. In this mode, all other Operating Systems are not domain joined and are configured similar to the _No Domain_ option.
### Pro
No additional configuration needed.
### Contra
* Only applicable for Win 10 and Win 2019
* AAD joined devices can only be accessed by a local device which is AAD joined as well.
###  Requirements
none
### Effects
Windows 10 and Windows 2019 Operating Systems are AAD joined. All others are not Domain Joined

## Local Domain


## No Domain