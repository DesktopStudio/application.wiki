## Introduction
As desktop.studio is administering and optimizing the resources within the customers own Microsoft tenant, it needs to have certain rights within the customers tenant. This document shall give an overview of the application's functionality and reasoning for why it needs which rights. 

## General Overview
All the customer's resources are located within the customer's tenant and therefore under his full control. All rights are assinged on the resource level based on group memberships within the AAD (Azure Active Directory). Every Resource created by desktop.studio has the prefix "ds_". "Farms" within the desktop.studio app correspond to recource groups in Azure.

![](https://www.lucidchart.com/publicSegments/view/d10818d0-7377-4e5a-96d6-da732b944938/image.png)

## Authentification flow

![](https://www.lucidchart.com/publicSegments/view/e9e88568-f6a7-4197-9907-b0e3c91e295b/image.png)

## Azure Active Directory Rights Needed
|Name|Type|Description|Why do we need it|Required|
|---|---|---|---|---|
|Directory.Read.All|Application|Allows the app to read data in your organization's directory, such as users, groups and apps, without a signed-in user.|Needed to list all [group memberships](https://docs.microsoft.com/en-us/graph/api/group-list-transitivememberof?view=graph-rest-1.0&tabs=http) of a user.|Yes|
|Group.ReadWrite.All|Application|Allows the app to create groups, read and update group memberships, and delete groups. Also allows the app to read and write calendar, conversations, files, and other group content for all groups. All of these operations can be performed by the app without a signed-in user.|Needed to add new users to existing groups. Also for every new recource group/farm the user creates in desktop.studio, the app will create an AAD group. If the recource group/farm is deleted, the AAD group is also deleted.|Yes|
|openid|Delegated|Allows users to sign in to the app with their work or school accounts and allows the app to see basic user profile information.|Needed for user login.|Yes|
|User.Read.All|Delegated|Allows the app to read the full set of profile properties, reports, and managers of other users in your organization, on behalf of the signed-in user.|Needed to list all users and assign farm-permissions within desktop.studio. This also allows the app to get the user details during login.|Yes|
|User.ReadWrite.All|Application|Allows the app to read and write the full set of profile properties, group membership, reports and managers of other users in your organization, without a signed-in user. Also allows the app to create and delete non-administrative users. Does not allow reset of user passwords.|Needed to be able to create/change/delete users via the desktop.studio app.|No|
|AppRoleAssignment. ReadWrite.All|Application|Allows the app to assign a user or a group to an application. Role assingments may be created, read, updated, and deleted.|Needed to assing virtual machine login roles on resource group level for AAD joined machines (instead of Azure AD Domain Services). [Klick here for more info.](https://docs.microsoft.com/en-us/graph/api/resources/approleassignment?view=graph-rest-beta)|Yes|

For a more details on these rights visit [Azure permission reference](https://docs.microsoft.com/en-us/graph/permissions-reference).

## Subscribtion Rights Needed
desktop.studio needs **Contributor Rights** on the Azure subscribtion containing the resources desktop.studio administers. It is recommende to create a new subscrition for desktop.studio, which makes it possible to keep already existing subscribtions, which desktop.studio does not need to access to, separte. Alternatively it is possible to give desktop.studio the rights to an already existing subscribtion to create the the necessary resources there. 
![](https://www.lucidchart.com/publicSegments/view/3e27811b-6c97-4f51-bb11-3ac6848c3ce9/image.png)
[Klick here for more info.](https://docs.microsoft.com/en-us/azure/role-based-access-control/overview)

## Tenant onboarding
### Application Registration
**Step 1:** Go to "App registartion" in your Azure portal and klick on "New registration".
![](https://www.lucidchart.com/publicSegments/view/e8eaea43-b5cf-4543-8216-c76610cdd17b/image.png)

**Step 2:** Enter "desktop.studio" as user-facing display name, select the Single Tenant option under Account type and enter "https://app.desktop.studio" as the Redirect URI.
![](https://www.lucidchart.com/publicSegments/view/10c771ff-b932-459d-b68c-f08c2e45e040/image.png)

**Step 3:** Click on "Certificates & secrets", press "New client secret", enter "desktop.studio" as description and select that the secret should never expire. Then click "Add".
![](https://www.lucidchart.com/publicSegments/view/56ff4a35-f1b4-4a72-aa72-663d2c2040e5/image.png)

**Step 4:** Make sure to save the secrets value somewhere else. This needs to be forwarded to desktop.studio. The value can only be accessed druing the registration processes!
![](https://www.lucidchart.com/publicSegments/view/6e8903cf-7bd0-4677-85a5-652584ed583b/image.png)

**Step 5:** Click on "API permissions" and select "Add a permission". All required Permissions can be found in the "Microsoft Graph". Add all permissions required under "Azure Active Directory Rights Needed" as mentioned earlier on this page. Make sure to chose correctly between "Delegated permissions" and "Application permissions" exactly as stated under "Azure Active Directory Rights Needed".
![](https://www.lucidchart.com/publicSegments/view/b9f33afe-7ff5-49f3-9636-a1f9d5860dcd/image.png)
The permissions overview has to look like this, once you are finished:
![](https://www.lucidchart.com/publicSegments/view/158e347f-e81e-4073-955e-407f292c2416/image.png)

### Subscription Rights
**Step 1:** Go to "Subscrptions" in your Azure portal and click on the subscription you would like to have the desktop.studio resources allocated to. 
![](https://www.lucidchart.com/publicSegments/view/1439814e-9dd7-4d6b-a4a2-d156350a89b4/image.png)

**Step 2:** Click on "Access control", press "Add" under "Add role assingment". Then write "Contributor" under "Role", "desktop.studio" under "Select" and then select the desktop.studio application which you just created before under "Application Registration". Now press "Save".
![](https://www.lucidchart.com/publicSegments/view/834e8183-0b25-4e69-821f-80d722e8abb4/image.png)

### Details needed by desktop.studio

Please send the following information to onboarding@desktop.studio:

**1. Company Name:** Your company name, as registered for your Azure account.

**2. Prefix:** Your azure tenant prefix, which you chose for all your resources.

**3. Tenant ID:** The ID of your Azure tenant. This can be found for example under "App registration" --> "desktop.studio".
![](https://www.lucidchart.com/publicSegments/view/5d4a3776-3078-4a70-b362-2b4ee81560ce/image.png)

**4. Application ID:** The ID of the desktop.studio app in your tenant. This can also be found for example under "App registration" -> "desktop.studio".
![](https://www.lucidchart.com/publicSegments/view/cd1e9f37-f859-4c91-8a80-97dce17c9d93/image.png)

**5. Application Secret:** The application secret, which you saved before under "Application Registration" in step 4.

**6. Subscription ID:** The ID of the Azure subscribtion the desktop.studio resources will be allocated to. Can be found under "Subscriptions" in your Azure portal.
![](https://www.lucidchart.com/publicSegments/view/3e5a946b-2c80-45f1-bb62-ae60a77d47ff/image.png)

**7. Main Domain:** Your main domain for your Azure tenant. (Usually the part after the "@" of your admin email address)

**8. Allowed Domains (optional):** List all other domains, which should have access to desktop.studio services.

**9. AADS Domain (optional):** This information is required, if you have Azure AD Domain Services active and the desktop.studio resources are joined to it (instead of directly to the AAD). Your "Azure AD Domain Services" can be found in your Azure portal.
![](https://www.lucidchart.com/publicSegments/view/b52d0fcf-f0e0-4e6f-b8f9-ada2f8e2c8e2/image.png)

**10. Locations:** Chose all server locations, which you want to have available in desktop.studio. When creating a new farm in desktop.studio, you will have only those locations available to chose from. You can find a list of all possible Microsoft server locations [here](https://docs.microsoft.com/en-us/dotnet/api/microsoft.azure.documents.locationnames?view=azure-dotnet). Please note that desktop.studio requires the exact region namen listed under "Fields".

**11. Virtual Network Resource Group:** The name of your Virtual Network Resource Group in Azure. Please note, that every Location chosen under point 10 needs a seperate Virtual Network Resource Group. Please note that this name is case sensitive (there is a clear difference between small and capital letters). This information can be found in your Azure portal under "Virtual networks".
![](https://www.lucidchart.com/publicSegments/view/2aabcd30-2b39-4137-9b1a-e73929bc5039/image.png)

**12. Virtual Network Name:** The name of your Virtual Network. Please note that this name is case sensitive (there is a clear difference between small and capital letters). This information can be found in your Azure portal under "Virtual networks".
![](https://www.lucidchart.com/publicSegments/view/dc3e7c60-1c4f-43a3-aa7b-83cb19476d53/image.png)

**13. Subnet Name:** The name of the Subnet of your Virtual Network Resource Group in Azure. If you have more then one Virtual Network Resource Group you will have to send all Subnet names to desktop.studio. Please note that this name is case sensitive (there is a clear difference between small and capital letters). This information can be found when entering your Virtual Network Resource Group and clicking on "Subnets".
![](https://www.lucidchart.com/publicSegments/view/63a065d7-897b-443e-aecc-7b53b2dfa812/image.png)

