## Introduction
As desktop.studio is administering and optimizing the resources within the customers own Microsoft tenant, it needs to have certain rights within the customers tenant. This document shall give an overview of the application's functionality and reasoning for why it needs which rights. 

## General Overview
All the customer's resources are located within the customer's tenant and therefore under his full control.

![](https://www.lucidchart.com/publicSegments/view/d10818d0-7377-4e5a-96d6-da732b944938/image.png)

## Authentification flow

![](https://www.lucidchart.com/publicSegments/view/e9e88568-f6a7-4197-9907-b0e3c91e295b/image.png)

## Rights needed
|Name|Right type|Type|Description|Why do we need it|
|---|---|---|---|---|
|AppRoleAssignment.ReadWrite.All|Azure Active Directory|Application|Bla|Bla|
|Directory.Read.All|Azure Active Directory|Application|Bla|Bla|
|Group.ReadWrite.All|Azure Active Directory|Application|Bla|Bla|
|openid|Azure Active Directory|Delegated|Bla|Bla|
|User.Read|Azure Active Directory|Delegated|Bla|Bla|
|User.ReadWrite.All|Azure Active Directory|Application|Bla|Bla|

## Tenant configuration
