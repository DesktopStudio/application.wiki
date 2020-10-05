This manual describes the functionality of the desktop.studio App from the prespective of a Farm Administrator. It will show you how to administer your virtual workplace with desktop.studio. If you are looking for a manual about the standard functionalities of desktop.studio, like e.g. logging in or starting an connecting to a virtual machine, please check out the [User-Manual](https://github.com/DesktopStudio/application/wiki/Manual-for-Users). If you are a Tenant Administartor 

The following topics will be covered:
[1. Creating a Virtual Machine](https://github.com/DesktopStudio/application/wiki/Manual-for-Farm-Admins-(under-construction)#1-creating-a-virtual-machine)
2. Managing a Virtual Machine
3. Creating and Administrating a Predefined Service Machine
4. Storage Administartion and User Access
5. Creating a High Performance Cluster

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

## 2. Managing a Virtual Machine
Once your VM is created you have several options to monitor and managed your machine via desktop.studio.
### Start & Connect
The dauflt tab shown for each VM is "Start & Connect". Here you can start, stop and connect to the VM (check out the [User-Manual](https://github.com/DesktopStudio/application/wiki/Manual-for-Users) for more info) and also see the current status of the VM in bottom right corner.
![20](https://app.lucidchart.com/publicSegments/view/230cb8b5-1cc0-4680-8ff6-04869f439794/image.png)
### Connected users
In the "Connected users" tab, you can find some basic short term statistics about the running time of the VM and about connect users. The tab also shows the number of currently connected users, their user names and their current status. As a Farm Administrator you have the option to open a support session with each connected user (please check out "Support Connected Users" later in this manual) or disconnect a current user session by clicking the red "X" next the user name. Be carefull with this option, as it will end the user session and all un-saved progress of this user will be lost.
![21](https://app.lucidchart.com/publicSegments/view/bf7d2530-bb73-4247-aae6-8d72d6c80d6e/image.png)
### Manage applications
All applications, which were installed via desktop.studio on this VM, are shown here. As Farm Administrator you have the option to add additional applications from the desktop.studio app library (see "Creating a Virtual Machine" earlier in this manual for more info). Please note that the VM must be started for applications to be installed via desktop.studio and we highly recommend to have no active user sessions during deployment, to avoid complications with the installation. You can also remove application from the list of installed applications by clicking the red "X" next to the application name. THIS WILL NOT DE-INSTALL THE APPLICATION! It is only meant in case you manually deinstalled an application on the VM and want to re-deploy it via desktop.studio.
![22](https://app.lucidchart.com/publicSegments/view/ec0548a6-bf66-4957-9a59-a08821c9ae28/image.png)
### Manage hardware
The "Manage hardware" tab shows you the name of the spcific VM, its hardware specifications and information about the storage type the VM utilizes. If available for this VM, you also have the option to change the hardware within the range given by the public cloud provider for this farm (i.e. Microsoft Azure lets you change hardware of a VM within the same VM family/series). To do this, the VM has to be deallocated (= shut down). Simply choose the desiered new hardware specs from the dropdown menu and press the "Save Changes" botton.
![23](https://app.lucidchart.com/publicSegments/view/3c742eee-9235-42d6-bf73-3727620eab8f/image.png)
### Manage shutdown timers
In the "Manage shutdown timers" tab, you find all available shut down timers for this machine. To activate one of them, set the switch next to it to "ON", specify the time and klick the "Save Changes" botton. The "No user online" shutdown timer will shut down the VM automatically if no user is online on the machine for the spcified amount of time. The "Disconnected users" shutdown timer will shut down the VM automatically if no active user session has been on the machine for the sleceted time. The "CPU usage-based" shutdown timer will shutdown the VM, if no user session is active on the machine and its CPU usage has been constantly under the definded threshold for the defined amount of time. This can be helpfull when runnin CPU based simulations. The "Idel Users" logodd timer, will automatically end user sessions, where no user input was registered for the specified amount of time.
![24](https://app.lucidchart.com/publicSegments/view/7d3542c9-85f6-4b43-adfc-7887dfcdb0d9/image.png)
### Workplace settings
The last tab, "Workplace settings", gives you the option to add a description to your VM, which would be visible in the "Start & Connect" tab. Otherwise, it shows generall information about the VM and gives you the option to disable FsLogix user profiles for this VM, if you have it generally enabled (otherwise this can be ignored). Most importantly this tab gives you the option to delete the VM by clicking the "Delete VM" botton.
![25](https://app.lucidchart.com/publicSegments/view/8480cf51-7993-466b-af38-620aa243e954/image.png)

## 3. Creating and Administrating a Predefined Service Machine
### Creating a Predefined Service Machine
Just like in a regular local network, you might want use a service or storage machine for your virtual network in desktop.studio to cover tasks like providing a centralized storage share for your VMs and/or using a license server, etc. desktop.studio gives you the option to setup a "Predefined Service Machine", which enables you to administer your storage share via the desktop.studio app. Generally we recommend to setup a service VM in a separte Farm, since user access is handled on farm level. This provides you with the possibility to only grant access to administors to connect to the service VM, since regular users usually do not need to access it. To create a predefiniend service VM, join the farm you want create a service VM in. 
![26](https://app.lucidchart.com/publicSegments/view/07f47495-b6bb-4ade-8ca4-17ad3453dad8/image.png)
Klick on "New Resource".
![27](https://app.lucidchart.com/publicSegments/view/1107bd80-a6d1-47e0-b748-bc5876cd7926/image.png)
Select "Predefined Service" and klick on "Next".
![28](https://app.lucidchart.com/publicSegments/view/f078fc5b-4d0d-424c-9809-f14dacde6a17/image.png)
Under "Select your Service" choose "Service VM with Storage". Other options are application specific and will not be covered in this guide. Provide a name for your service VM and choose the "Data Disk Size". Note that in Microsoft Azure the throughput of the disk depends on its size. Finally select the "VM Performance". Depending on your choice a the performance of your service VM will differ and so will the cost per hour. This can be espcially significant for service VMs, as you might want to have it running 24/7 to always guarantee access to the storage for your users. In most cases "Medium" performance will be completly adequate. Once you are happy with your selection, klick "Create".
![29](https://app.lucidchart.com/publicSegments/view/89b41b10-ccaa-4c44-8895-50513c4429e5/image.png)
### Administrating the Storage on your Predefined Service VM
The main difference between a regular VM and a predefined service VM in desktop.studio is the "Storage Settings" tab. Here you can create a new storage share on the data disk of your service VM by giving it a name, selecting a drive letter which will be used to map the share to selected VMs afterwards and klicking the "Create new Storage" botton.
![30](https://app.lucidchart.com/publicSegments/view/e936c8ec-a731-4233-b504-71486522a4e2/image.png)
