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
Application Registration
Details for desktop.studio
- Admin RG
- virtual Network
- AADS (if applicable)

