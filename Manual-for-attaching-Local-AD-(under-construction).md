This manual will cover the option to attach a local Active Directory to desktop.studio so VMs created via desktop.studio are automatically joined to your local Domain.

The following topics will be covered:
1. Prerequisites

# 1. Prerequisites
### Onboarding via Azure Marketplace
Before you can start to attach your local domain to your desktop.studio setup, you first need to onboard your Microsoft Azure Tenant using the **"no Domain"**  option. Please go to [Manual for Onboarding](https://github.com/DesktopStudio/application/wiki/Manual-for-Onboarding) for more details on this.

### Machine with access to your local Active Directory
For desktop.studio to access your local domain, it is necessary to install a service called "AD Connector" on a machine with direct access to your local Active Directory. You can also directly use the machine on which your Active Directory is running. The desktop.studio backend will have to communicate with this service via the internet, so this machine has to reachable through public IP and/or FQDN. The public IP of the desktop.studio backend is 185.249.70.32 and it will communicate with the service using port 16401. You have to configure the Network Security Group or create a NAT rule so 185.249.70.32 can access portal 16401 on this machine. 

### Certificate
In order for the "AD Connector" service to communicate with the desktop.studio backend, it needs to use a certificate. If you do not have a certificate ready, you can also use a self-signed certificate. However, we do not recommend this, since it makes you more vulnarable to man-in-the-middle attacks. The certificate can also be changed at a later date. Generally we recommend the use of a public SSL certificate on an external DNS name. This certificate needs to be embeded in the machine where the "AD Connector" service will be installed.

### Service User

