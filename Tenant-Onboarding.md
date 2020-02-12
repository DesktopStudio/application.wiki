# Application Registration
**Step 1:** Go to "App registartion" in your Azure portal and klick on "New registration".
![](https://www.lucidchart.com/publicSegments/view/e8eaea43-b5cf-4543-8216-c76610cdd17b/image.png)

**Step 2:** Enter "desktop.studio" as user-facing display name, select the Single Tenant option under Account type and enter "https://app.desktop.studio" as the Redirect URI. Click on "Register".
![](https://www.lucidchart.com/publicSegments/view/10c771ff-b932-459d-b68c-f08c2e45e040/image.png)

**Step 3:** Click on "Certificates & secrets", press "New client secret", enter "desktop.studio" as description and select that the secret should never expire. Then click "Add".
![](https://www.lucidchart.com/publicSegments/view/56ff4a35-f1b4-4a72-aa72-663d2c2040e5/image.png)

**Step 4:** Make sure to save the secrets value somewhere else. This needs to be forwarded to desktop.studio. The value can only be accessed druing the registration processes!
![](https://www.lucidchart.com/publicSegments/view/6e8903cf-7bd0-4677-85a5-652584ed583b/image.png)

**Step 5:** Click on "API permissions" and select "Add a permission". All required Permissions can be found in the "Microsoft Graph". Add all permissions required under "Rights Management" -> "Azure Active Directory Rights Needed". Make sure to chose correctly between "Delegated permissions" and "Application permissions" exactly as stated under "Azure Active Directory Rights Needed".
![](https://www.lucidchart.com/publicSegments/view/b9f33afe-7ff5-49f3-9636-a1f9d5860dcd/image.png)
The permissions overview has to look like this, once you are finished:
![](https://www.lucidchart.com/publicSegments/view/158e347f-e81e-4073-955e-407f292c2416/image.png)

# Subscription Rights
**Step 1:** Go to "Subscrptions" in your Azure portal and click on the subscription you would like to have the desktop.studio resources allocated to. 
![](https://www.lucidchart.com/publicSegments/view/1439814e-9dd7-4d6b-a4a2-d156350a89b4/image.png)

**Step 2:** Click on "Access control", press "Add" under "Add role assingment". Then write "Contributor" under "Role", "desktop.studio" under "Select" and then select the desktop.studio application which you just created before under "Application Registration". Now press "Save".
![](https://www.lucidchart.com/publicSegments/view/834e8183-0b25-4e69-821f-80d722e8abb4/image.png)

# Register Compute in Subscription
To be able to setup virtual machines in the subscription, the subscription must be registered to `Microsoft.Compute`. Press `register` under Subscription -> Resource Providers -> Microsoft.Compute

![](https://www.lucidchart.com/publicSegments/view/7f3942b6-250d-46f1-9c2f-81ea1a8ca148/image.png)

# Details needed by desktop.studio
**1. Company Name:** The company name, as registered for your Azure account.

**2. Prefix (optional):** Chose a custom prefix which is used for all desktop.studio resources in Azure. This helps to easily identify these resources. The standard prefix used is "ds_".

**3. Tenant ID:** The ID of the Azure tenant. This can be found under "App registration" -> "desktop.studio".
![](https://www.lucidchart.com/publicSegments/view/5d4a3776-3078-4a70-b362-2b4ee81560ce/image.png)

**4. Application ID:** The ID of the desktop.studio app in your tenant. This can be found under "App registration" -> "desktop.studio".
![](https://www.lucidchart.com/publicSegments/view/cd1e9f37-f859-4c91-8a80-97dce17c9d93/image.png)

**5. Application Secret:** The application secret, which was saved before under "Application Registration" in step 4.
![](https://www.lucidchart.com/publicSegments/view/6e8903cf-7bd0-4677-85a5-652584ed583b/image.png)

**6. Subscription ID:** Provide the ID of the Azure subscribtion, which the desktop.studio resources will be allocated to. Can be found under "Subscriptions" in the Azure portal.
![](https://www.lucidchart.com/publicSegments/view/3e5a946b-2c80-45f1-bb62-ae60a77d47ff/image.png)

**7. Allowed Domains:** List all domains, which should have access to desktop.studio services.

**8. AADS Domain (optional):** This information is required, if Azure AD Domain Services is active and the desktop.studio resources are joined to it (instead of directly to the AAD). "Azure AD Domain Services" can be found in the Azure portal.
![](https://www.lucidchart.com/publicSegments/view/b52d0fcf-f0e0-4e6f-b8f9-ada2f8e2c8e2/image.png)

**9. Locations:** List all data center locations, which should be available inside desktop.studio. When creating a new farm in desktop.studio, users will have only these locations available to chose from. A list of all possible Microsoft data center locations can be found [here](https://docs.microsoft.com/en-us/dotnet/api/microsoft.azure.documents.locationnames?view=azure-dotnet). Please note that desktop.studio requires the exact region namen listed under "Fields".

**10. Virtual Network Resource Group:** The name of the Virtual Network Resource Group in Azure used for desktop.studio. Every Location chosen under point 9 needs a seperate Virtual Network Resource Group. _Please note that this name is case sensitive (there is a clear difference between small and capital letters)!_ This information can be found in the Azure portal under "Virtual networks".
![](https://www.lucidchart.com/publicSegments/view/2aabcd30-2b39-4137-9b1a-e73929bc5039/image.png)

**11. Virtual Network Name:** The name of the Virtual Network within the Virtual Network Resource Group. _Please note that this name is case sensitive (there is a clear difference between small and capital letters)!_ This information can be found in your Azure portal under "Virtual networks".
![](https://www.lucidchart.com/publicSegments/view/dc3e7c60-1c4f-43a3-aa7b-83cb19476d53/image.png)

**12. Subnet Name:** The name of the Subnet of the Virtual Network in Azure. If there are more then one Virtual Network  desktop.studio requires all Subnets used. _Please note that this name is case sensitive (there is a clear difference between small and capital letters)!_ This information can be found when entering the Virtual Network Resource Group and clicking on "Subnets".
![](https://www.lucidchart.com/publicSegments/view/63a065d7-897b-443e-aecc-7b53b2dfa812/image.png)
