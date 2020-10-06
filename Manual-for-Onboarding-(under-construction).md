This guide is directed twoards administrators wanting to onboard a new tenant from Microsoft Azure, Amazon AWS or Google Cloud to desktop.studio.  

The following topics will be covered:  
1. Microsoft Azure  
1.1 Prerequisites  
1.2 Adding the desktop.studio Service  
1.3 The Onboarding Process  
1.4 Choosing your Domain Type  
2. Amazon AWS  
3. Google Cloud  

# 1. Microsoft Azure
## 1.1 Prerequisites  
To make sure you are to add a new Microsoft Azure tenant to desktop.studio you need 3 things:
* A Microsoft Tenant with a Azure Active Directory attached to it
* A Microsoft Azure Subscribtion on said Tenant
* An Admin User, who is Tenant Admin for the Tenant and has Owner Rights on the Subscribtion

### Microsoft Tenant with Azure Active Directory & Azure Subscribtion
If you do not have a Microsoft Tenant with an Azure Subscribtion yet, you get one from your ISV (Independant Software Vendor) or directly from Microsoft if you have a Microsft EA (Enterprise Agreement). Check out [azure.microsoft.com](azure.microsoft.com) for more information.

### Check if your Admin User has the correct permissions
Before starting the onboarding process for desktop.studio it is vitaly to make sure, that the user you are using for the onboarding has the necessary permissions. First confirm the user is a global administrator for the Azure tenant. To do this, login in to the [portal.azure.com](Azure portal) and go to "Azure Active Directory".
![1](https://app.lucidchart.com/publicSegments/view/18ba03ec-42cf-46f6-b0a1-e876411d00ec/image.png)
Klick on "Users".
![2](https://app.lucidchart.com/publicSegments/view/a89b75ef-dcb2-42a4-a49a-e14aba152724/image.png)
Klick on the user you want to use for the onboarding process.
![3](https://app.lucidchart.com/publicSegments/view/11839d82-9baa-4c24-84e8-0128a7c05e81/image.png)
Klick on "Assigned roles".
![4](https://app.lucidchart.com/publicSegments/view/4630c600-5e6a-4cf1-b615-419e4e11fed0/image.png)
Make sure one of the roles asigned to the user is "Global administrator". If this is not the case, contact your Azure Admin.  
Second confirm the user has Owner Rights for the Azure Subscribtion you want onboard. Go to "Subscribtions" inside the Azure portal.
![5](https://app.lucidchart.com/publicSegments/view/d7e4eb49-bc4b-4123-a9b3-c779fd7eda4f/image.png)
Select the subscribtion you want to add to desktop.studio, klick on "Access control" and select "Role assignments". This is where you should be able to find your User under the role of "Owner". If this is not the case, again contact your Azure Admin
![6](https://app.lucidchart.com/publicSegments/view/4333e92a-64d1-41af-8e88-d8d2f1a9034d/image.png)


# 2. Amazon AWS
Coming soon!

# 2. Google Cloud
Coming soon!

