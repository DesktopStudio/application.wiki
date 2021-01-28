This guide is directed twoards administrators wanting to onboard a new tenant from Microsoft Azure, Amazon AWS or Google Cloud to desktop.studio.  

The following topics will be covered:  
[1. Microsoft Azure](https://github.com/DesktopStudio/application/wiki/Manual-for-Onboarding#1-microsoft-azure)  
&nbsp;&nbsp;[1.1 Prerequisites](https://github.com/DesktopStudio/application/wiki/Manual-for-Onboarding#11-prerequisites)  
&nbsp;&nbsp;[1.2 Choosing the Domain Type](https://github.com/DesktopStudio/application/wiki/Manual-for-Onboarding#12-choosing-the-domain-type)  
&nbsp;&nbsp;[1.3 desktop.studio Service & Onboarding Process](https://github.com/DesktopStudio/application/wiki/Manual-for-Onboarding#13-desktopstudio-service--onboarding-process)  
[2. Amazon AWS](https://github.com/DesktopStudio/application/wiki/Manual-for-Onboarding#2-amazon-aws)  
[3. Google Cloud](https://github.com/DesktopStudio/application/wiki/Manual-for-Onboarding#3-google-cloud)  

# 1. Microsoft Azure
## 1.1 Prerequisites  
To make sure you are to add a new Microsoft Azure tenant to desktop.studio you need 3 things:
* A Microsoft Tenant with a Azure Active Directory attached to it
* A Microsoft Azure Subscription on said Tenant
* An Admin User, who is Tenant Admin for the Tenant and has Owner Rights on the Subscription

### Microsoft Tenant with Azure Active Directory & Azure Subscription
If you do not have a Microsoft Tenant with an Azure Subscribtion yet, you get one from your ISV (Independent Software Vendor) or directly from Microsoft if you have a Microsoft EA (Enterprise Agreement). Check out [azure.microsoft.com](azure.microsoft.com) for more information.

### Check if your Admin User has the correct permissions
Before starting the onboarding process for desktop.studio it is vital to make sure, that the user you are using for the onboarding has the necessary permissions. First confirm the user is a global administrator for the Azure tenant. To do this, login in to the [portal.azure.com](Azure portal) and go to "Azure Active Directory".
![1](https://app.lucidchart.com/publicSegments/view/18ba03ec-42cf-46f6-b0a1-e876411d00ec/image.png)
Klick on "Users".
![2](https://app.lucidchart.com/publicSegments/view/a89b75ef-dcb2-42a4-a49a-e14aba152724/image.png)
Klick on the user you want to use for the onboarding process.
![3](https://app.lucidchart.com/publicSegments/view/11839d82-9baa-4c24-84e8-0128a7c05e81/image.png)
Klick on "Assigned roles".
![4](https://app.lucidchart.com/publicSegments/view/4630c600-5e6a-4cf1-b615-419e4e11fed0/image.png)
Make sure one of the roles assigned to the user is "Global administrator". If this is not the case, contact your Azure Admin.  
Second confirm the user has Owner Rights for the Azure Subscription you want onboard. Go to "Subscriptions" inside the Azure portal.
![5](https://app.lucidchart.com/publicSegments/view/d7e4eb49-bc4b-4123-a9b3-c779fd7eda4f/image.png)
Select the subscription you want to add to desktop.studio, klick on "Access control" and select "Role assignments". This is where you should be able to find your User under the role of "Owner". If this is not the case, again contact your Azure Admin
![6](https://app.lucidchart.com/publicSegments/view/4333e92a-64d1-41af-8e88-d8d2f1a9034d/image.png)
Once you made sure, that your user has Global administrator rights in the Microsoft Tenant and Owner rights for the Azure Subscriptions, continue to the next step.

### Other potential Issues
If you picked up a fresh Azure subscribtion for your desktop.studio onboarding and have not defined any specific policies yet, there should not be othe issues to consider. However, if you restricted specific actions within your Azure subscribtion due to your company policies these might become obstacles for the functionalities of desktop.studio. Generally, desktop.studio will need to create and administor Resource Groups and Groups and Users in your Azure Active Directory. If for example there is a restriction, that Resource Groups in your Subscribtion can only be created, when using specific Tags, desktop.studio might not be able to create Resource Groups due to this limitation an will fail. If in doubt, please contact your desktop.studio representative. Usually manual workarounds can be implemented to avoid these problems. 

## 1.2 Choosing the Domain Type
Before you can start the onboarding process you need to decide which type of domain you want to use for virtual machines in desktop.studio. Please note that this choice only affects how you connect to VMs setup via desktop.studio and not how you login to the desktop.studio App. You will have to selcet your choice when going though the onboarding process in 1.3. When setting up a desktop.studio tenant with Microsoft Azure there are 4 possibilities:
* No Domain
* Azure Active Directory
* Azure AD Domain Services (recommended)
* Local Domain 
  
Below you will find a quick summery of each option.  

### No Domain
Choosing "No Domain" simply means that VMs setup via desktop.studio will not be automatically joined to a domain. All user will be connect to the machines via desktop.studio as the default adminstartor account called "superadmin". Additional user can only be added manually on the VMs themselves and to connect to the VM with a different user, the RDP file has to be downloaded from desktop.studio (Workplace settings --> download RDP file). For multi user environments this would be very time-consuming administrators and a sub optimal user expirance. This is why we only recommend choosing this option, if there will be only a single user working with desktop.studio.

### Azure Active Directory
Joining the VMs directly to the Azure Active Directory looks like an administrator friendly and cost-efficient solution at first glance, since you are able to simply use all users from your Azure Active Directory. However there is one massive downside when using the Azure AD as a domain: Only devices, which are [joined to your Azure AD](https://docs.microsoft.com/en-us/azure/active-directory/user-help/user-help-join-device-on-network) are able to connect to VMs in desktop.studio. This reduces user flexibility and renders "bring your own device" basically impossible, which is generally considered as one of the strong sides of using desktop.studio and the public cloud.

### Azure AD Domain Services
If you want to profit from the upside of beeing able to simply use all users from the Azure AD without the downside of only beeing able to use devices joined to the Azure AD, using the Azure AD Domain Services is the right choice for you. The Azure AD Domain Services will be automatically synced with your Azure AD, making it possible for your users to use the same account for Office 365, the desktop.studio APP and also to connect to all virtual machines within desktop.studio. Also, if you user AADDS as a domain, your users will be able to connect from any device capable of running Microsoft RDP to the virtual machines. The only drawback is, that existing user from the Azure AD have to change their password for the sync to transfer it to the Azure AD Domain Services. Overall we consider this the most flexible and user friendly option.

### Local Domain
In general, it is feasable to use a local Active Directory together with Microsoft Azure by [syncing your local AD with the Azure AD](https://docs.microsoft.com/en-us/azure/architecture/reference-architectures/identity/azure-ad). In this case we again recommend using the Azure AD Domain Services as an onboarding option and things will work as described before, with the only difference being, that you will have a three-way-sync between your local AD, the Azure AD and the Azure AD Domain Services. The only downside of this is, that your User Primary Name (UPN) might differ between your local AD and the Azure AD, leading to additional user athetication efferot whenever you want to access local resources from an Azure VM or vice versa. If you want to fully avoid this or generally preffer to have the Azrue VMs joined to your local domain it is feasable to do this, but it takes some additional manual actions. Please go to [our Manual for attaching Local AD](https://github.com/DesktopStudio/application/wiki/Manual-for-attaching-Local-AD-(under-construction)) for more details.

## 1.3 desktop.studio Service & Onboarding Process    
In this step we will add the Enterprise application to your Azure tenant in charge of linking it with desktop.studio. Login to the [portal.azure.com](Azure portal) and go to the Azure "Marketplace".
![7](https://app.lucidchart.com/publicSegments/view/a42ae845-6917-420d-9370-780cd4b9ff28/image.png)
Search the Azure Marketplace for "desktop.studio" and select the desktop.studio app.
![8](https://app.lucidchart.com/publicSegments/view/d2fbdf75-adbd-4d53-8b5b-63a6f05d83a8/image.png)
Select your preferred pricing plan and click "Set up + subscribe". For more information about desktop.studio pricing visit [desktop.studio/pricing](desktop.studio/pricing).
![9](https://app.lucidchart.com/publicSegments/view/e1ea5745-987a-4c46-a47a-096762967ecd/image.png)
Choose the subscription you want use for desktop.studio, enter a name for the service and click "Review + subscribe".
![10](https://app.lucidchart.com/publicSegments/view/17b6f036-d42d-4ec1-960e-757e59fc18eb/image.png)
Click "Subscribe".
![11](https://app.lucidchart.com/publicSegments/view/15d54740-b129-4164-8a37-e79cfcbdf4d3/image.png)
Wait for Azure to configure your SaaS subscription. This usually takes about a minute.
![12](https://app.lucidchart.com/publicSegments/view/2eeb5a69-a381-4a2f-bea1-5080db4ecf8d/image.png)
Once this process is finished, click "Configure account now".
![13](https://app.lucidchart.com/publicSegments/view/3eb80368-b3f5-4078-8a89-37ba0dbe9bf6/image.png)
This will open a new browser tab with the desktop.studio onboarding site. Here enter the admin user, you want to use for the onboarding process (see step 1.1 Perquisites) and click "Login".
![14](https://app.lucidchart.com/publicSegments/view/e4b828a9-36ac-4563-9c2d-af7a0a501df0/image.png)
You might have to login again using the Microsoft credentials. Afterwards you are presented with the permission request for the desktop.studio onboarding process. Mark "Constant on behalf of your organization" and click "Accept".
![15](https://app.lucidchart.com/publicSegments/view/4481bd3a-4041-4f2d-8758-482000c09f67/image.png)
You are forwarded once again to the onboarding process. Here click on "Enable Application!" and then on "Open consent window!".
![16](https://app.lucidchart.com/publicSegments/view/7a3991a6-871f-443a-8ba0-0b14885fa6c6/image.png)
You will once again have to select the correct admin user account.
![17](https://app.lucidchart.com/publicSegments/view/41bcbbdb-87b7-4cf7-8e33-f6d4368f8162/image.png)
Now you reach the permission request for the desktop.studio Service itself. Click "Accept".
![18](https://app.lucidchart.com/publicSegments/view/7831a758-b212-4910-811e-10020b191915/image.png)
You can close this browser tab and return to the tab of the onboarding process. It should automatically refresh until the onboarding process has registered that the permission request was accepted. Once the state is set to "granted", click "Next".
![19](https://app.lucidchart.com/publicSegments/view/bb0715f0-f2c1-40b6-b159-60d4a99b90e6/image.png)
Next up you have to choose the Setup Type. If the Azure subscription you want to deploy desktop.studio onto is new and does not include resources yet, choose "New Setup". If you have existing Azure resources like virtual machines or and Azure AD Domain Service in this subscription, you can choose "Integration" to integrate existing resources on this subscription into desktop.studio. Select the "Setup Type" and click "Next".
![20](https://app.lucidchart.com/publicSegments/view/1ad6b5b5-9795-415c-a29f-fd02340bcd0b/image.png)
Select the Azure subscription you want to use for desktop.studio.
![21](https://app.lucidchart.com/publicSegments/view/db74d089-df7a-48b1-87ae-dfa44a311803/image.png)
Under "Select Domain Type" choose the type of domain you want to use for virtual machines in desktop.studio. For an optimized experience we recommend using "Azure AD Domain Services". For more information on this topic check out 1.4 Choosing your Domain Type. Sleet your preferred "Domain Type" and click "Next".
![22](https://app.lucidchart.com/publicSegments/view/1e86e1de-5083-4f54-8c1a-30365ec68783/image.png)
desktop.studio provides administrators with the option of creating new user account from with the desktop.studio App. Under "Choose your primary Domain" you can decide domain these newly created users have. Creating user from within desktop.studio is completely optional though and you can keep administering your users via the Azure Active Directory instead. All your Azure AD User (except guest users) automatically gain access to desktop.studio.
Select your "Main Domain" and click "Next".
![23](https://app.lucidchart.com/publicSegments/view/49989192-a7fd-4813-83bc-1da0b3b977fc/image.png)
Next up you have to select a first Microsoft Azure Datacentre Location to add to your desktop.studio tenant. When choosing a data centre location two factors have to be considered:
* Latency: The further the distance between your client PC and the data centre the higher the potential latency you experience on your virtual machines.
* Availability of virtual machine: not every Azure data centre offers the same virtual machines. For example while you might be tempted to choose a Swiss data centre location, if your company is located in Switzerland due to latency reasons, Azure data centres in Switzerland do not offer VMs with GPUs attached to them. So the closest Azure centre with GPU enabled VMs is located in West Europe.  

You can find more info about Azure datacentre locations under [azure.microsoft.com/global-infrastructure/geographies](azure.microsoft.com/global-infrastructure/geographies). You are able to add additional Azure datacentre locations after onboarding. Choose your preferred "Location" and click "Next".
![24](https://app.lucidchart.com/publicSegments/view/85f1c764-3eac-4233-bbce-7bf6296572f7/image.png)
Under "Define virtual Network" you can choose the local IP range for the virtual network, which will be used by desktop.studio VMs. In case you have a local company network, which you may want to connect to desktop.studio via a VPN (virtual private network), we recommend selecting a different IP range for desktop.studio to avoid overlapping IPs. Select an "IP Range" and click "Next".
![25](https://app.lucidchart.com/publicSegments/view/80628d73-9e15-4bb2-92b4-2a4dabe3dfe0/image.png)
Finally you have to enter an email address where you will receive an email with the login credentials of your desktop.studio tenant admin user, once the onboarding process is finished. This mail address will also be used to send you critical information (i.e. potential maintenance windows, etc.) about the desktop.studio environment. Though can change this email address again inside desktop.studio at a later point. This is also where you have the possibility to enter a voucher code if you have one. Enter the "email" and click "Setup desktop.studio!".
![26](https://app.lucidchart.com/publicSegments/view/37465732-8d7c-4603-adbc-c1a99b82a9cf/image.png)
Now the automized onboarding process will start an setup all necessary resources within your Azure subscription for desktop.studio. For an onboarding including an Azure AD Domain Services, this usually takes about 2 to 3 hours. Once the onboarding process is finished, you will receive a confirmation email with the login credentials for your desktop.studio superadmin user. Please refer to the superadmin manual for more information.

# 2. Amazon AWS
Coming soon!

# 3. Google Cloud
Coming soon!