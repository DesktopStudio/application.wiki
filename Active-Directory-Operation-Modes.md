desktop.studio can be run in multiple different configruation regarding Active Directory:
## Azure Active Directory Domain Services
With the exception of Windows 10 and Windows Server 2019, all Operating Systems require Kerberos to join an Active Directory Domain. As Azure Active Directory does not provide Kerberos, an additional Azure PaaS Service is needed. This so called Active Directory Domain Services (ADDS) offers Kerberos. 
### Pro
### Contra
The AADS Service causes additional costs of around $100.
### Requirements
* The virtual Network provided to desktop.studio needs be able to reach the Domain Controllers
* desktop.studio needs the credentials of an Account which has the permission to join Machines to ADDS.
## Azure Active Directory
## Local Domain
## No Domain