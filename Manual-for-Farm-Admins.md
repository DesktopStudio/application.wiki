This manual describes the functionality of the desktop.studio App from the prespective of a Farm Administrator. It will show you how to administer your virtual workplace with desktop.studio. If you are looking for a manual about the standard functionalities of desktop.studio, like e.g. logging in or starting an connecting to a virtual machine, please check out the [User-Manual](https://github.com/DesktopStudio/application/wiki/Manual-for-Users). If you are a Tenant Administartor 

The following topics will be covered:
1. Creating a Virtual Machine
2. Creating a Predefined Service Machine
3. Creating a High Performance Cluster

## 1. Creating a Virtual Machine
Join the Farm, where you want to create a new virtual machine.
![5](https://app.lucidchart.com/publicSegments/view/fe931e36-3621-4aec-84fd-a588cdf4ca11/image.png)
In case there is no VM yet in this Farm, you have two option to create a new one. Either klick on "Add new resource" or klick the little plus sign in the upper right corner. If there already exists a VM in this Farm, only the second option remains.
![6](https://app.lucidchart.com/publicSegments/view/2d7fc9cf-9290-4059-a468-ac9bd542c0c6/image.png)
You are forwarded to the "Add new Resources" screen. Here you can chose the type of VM you want to create. To create a regular virtual machine, choose "Virtual Desktop". The other two options are explained later in this manual.
![7](https://app.lucidchart.com/publicSegments/view/ea90f34a-1624-4e74-9d96-3150598bee36/image.png)
Click "Next". You are forwarded to the Applications section. Here you can decide if you want to have any of the pre-packaged applications automatically installed on your new VM. In case you don't want any apps pre-installed and want to install all your programms manually, click "Skip & install applications later...". If you want to add an application, first decide if you want to create a Window or a Linux VM. 
![8](https://app.lucidchart.com/publicSegments/view/e8284b9b-6a21-4bfc-9d81-459b69a1b0dc/image.png)
Then click on "Add applications". You are presented with a list of all pre-packaged applications, which can deployed via desktop.studio. If you want to know more about an application, click on its name an a description usally including the version number or other information appears below. To search for a specific application, either use the search bar at the top or the arrows at the bottom right.
![9](https://app.lucidchart.com/publicSegments/view/72055a00-1d40-4250-8d96-8a456b9bb6c8/image.png)
Once you find your desired application, click on "Select".
![10](https://app.lucidchart.com/publicSegments/view/871218d3-5f04-4780-b606-ffd2225d48d4/image.png)
If you chose an application, which requires you to enter specific setings, these will appear in the next window. Define the required settings and click "Install Applications".
![11](https://app.lucidchart.com/publicSegments/view/afac59da-0559-4877-828a-2264d5318366/image.png)
Your chosen application will now show up under "Applications to install". In case you made a mistake adding this application, you can also remove it again by using the red "X" to right of it. You may now add more applications or click "Next" if you are satisfied with your selection.
![12](https://app.lucidchart.com/publicSegments/view/a42f5826-6828-4ae9-9f9e-07f5e0bdcd51/image.png)
You are now forwarded to the "Sizing" screen, where you choose, which kind of virtual machine you want to create. If you chose to add applications before, you are given some recommendations depending on the apps you plan on running on your new VM. In this case, you can also choose who many people should be able to work simultaeously on this VM and the list of recommendations will adjust accordingly. desktop.studio If the "Select" button of a VM is greyed out, it means that you currently do not have enough quota available in your tenant to deploy another of this type of machine. To apply for more quota contact cloud provider or your partner managing your cloud subscribtion. 
![13](https://app.lucidchart.com/publicSegments/view/64330c49-0dfc-445e-b3ec-e9c7e72ce50d/image.png)
Once you defined the number of people working simultaineously on the VM and settled on a machine you have enough quota for, click "Select".
![14](https://app.lucidchart.com/publicSegments/view/74c65e1b-59cd-48a1-a1b4-bf45ebfdec40/image.png)
Alternatively you can also ignore recommendations by clicking "All" and using the "Advanced Search" to look thorough all possible VMs.
![15](https://app.lucidchart.com/publicSegments/view/d2432a64-7972-4fef-a4be-e800fd22308e/image.png)
After selecting a VM-type, you get to the "Resource Spcifics" screen, where you first need to define a name for your VM. Secondly you have to choose the operating system. 
![16](https://app.lucidchart.com/publicSegments/view/cb6d68e7-e0b4-4c38-9315-05508c9cdceb/image.png)
If you selected to install Windows application on your VM prior, you will only be given Windows operating systems as a choice. Otherwise Linux choices will show up too. For a regular workstation you probably want to deploy Windows 10 so your choice is between "single user" or "multi user". Choose "Windows 10 multi user" if you want to have more then one person working simultaneously on this machine. If you choose "Windows 10 single user" it not possible to have more then one user session at a time.
![17](https://app.lucidchart.com/publicSegments/view/79c97c88-6706-4de2-a148-bde5a907394f/image.png)
At last, you can chose to add additional disk space. This might be interesting in case you want to create a standalone VM without access to a centralized data share. Note, that this additional storage will show up as separate unpartioned disk in Windows. So you will need to manually partion it and it is not part of the OS-disk. To change the size of the OS-disk which has a standard of 127GB, please contact your cloud administrator. Once you decided about additional disk space click "Create" to create your new VM.
![18](https://app.lucidchart.com/publicSegments/view/34b5a679-df37-4254-adb6-43fcf51db8c8/image.png)
The new VM will now show up in your Farm with the "VM is added" status. It usually takes around 20-30 minutes to set up. This time may increase sginificantly if you chose to deploy many large applications via desktop.studio on this VM.
![19](https://app.lucidchart.com/publicSegments/view/192cce10-e60b-4f61-b683-092369f17c8b/image.png)

