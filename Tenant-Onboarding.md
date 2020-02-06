## Introduction
As desktop.studio is administering and optimizing the resources within the customers own Microsoft tenant, it needs to have certain rights within the customers tenant. This document shall give an overview of the application's functionality and reasoning for why it needs which rights. 

## General Overview
All the customer's resources are located within the customer's tenant and therefore under his full control. All rights are assinged on the resource level based on group memberships within the AAD (Azure Active Directory). Every Recourse which is created by desktop.studio has the prefix "ds_". "Farms" within the desktop.studio app correspond to recource groups in Azure.

![](https://www.lucidchart.com/publicSegments/view/d10818d0-7377-4e5a-96d6-da732b944938/image.png)

## Authentification flow

![](https://www.lucidchart.com/publicSegments/view/e9e88568-f6a7-4197-9907-b0e3c91e295b/image.png)

## Rights needed
|Name|Right type|Type|Description|Why do we need it|Required|
|---|---|---|---|---|---|
|Directory.Read.All|Azure Active Directory|Application|Allows the app to read data in your organization's directory, such as users, groups and apps.|Needed to list all [group memberships](https://docs.microsoft.com/en-us/graph/api/group-list-transitivememberof?view=graph-rest-1.0&tabs=http) of a user.|Yes|
|Group.ReadWrite.All|Azure Active Directory|Application|Allows the app to create groups and read all group properties and memberships on behalf of the signed-in user.|Needed so we can add new users to existing groups. Also for every recource group/farm, desktop.studio will create an AAD group. If you delete the recource group again, the AAD group will also be deleted.|Yes|
|openid|Azure Active Directory|Delegated|Allows users to sign in to the app with their work or school accounts and allows the app to see basic user profile information.|Needed for user login.|Yes|
|User.Read.All|Azure Active Directory|Delegated|Allows the app to read the full set of profile properties, reports, and managers of other users in your organization, on behalf of the signed-in user.|Needed so desktop.studio can list all users and asign permissions. This also allows us to get the user details during login.|Yes|
|User.ReadWrite.All|Azure Active Directory|Application|Allows the app to create and delete users as well as reset user passwords on behalf of the signed-in user.|This is only needed if you want to be able to create/change/delete users via the desktop.studio app.|No|
|AppRoleAssignment.ReadWrite.All|Azure Active Directory|Application|Allows the app to assign a user or a group to an application. Role assingments may be created, read, updated, and deleted.|Needed if a virtual machine is joined directly to AAD instead of Azure AD Domain Service. Also we need this to assign specific roles to users or groups. [Klick here for more info.](https://docs.microsoft.com/en-us/graph/api/resources/approleassignment?view=graph-rest-beta)|Yes|

For a more details on these rights visit [Azure permission reference](https://docs.microsoft.com/en-us/graph/permissions-reference).

## Tenant configuration
